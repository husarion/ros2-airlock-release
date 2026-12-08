# Harden — the airlock pattern

The airlock pattern is the production profile this project exists for: the robot's full API readable, a tiny enumerated command surface writable, everything else nonexistent, and evidence kept at the boundary. This is the whole shape, schema 11:

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/husarion/ros2-airlock-release/main/schema/airlock.schema.json
schema: 11
airlock:
  ipc: { dir: /run/airlock, listener: embedded, queue_depth: 2, shm_budget: 268435456 }
  forensics: { dir: /var/lib/airlock, bag_max_bytes: 268435456, bag_split_bytes: 67108864 }

  worlds:
    embedded:
      protected: true
      metrics: { bind: "127.0.0.1:9464" }   # protected side only; scrape locally, relay yourself
    application:
      protected: false
      diagnostics: false                    # no channel lists or drop counters for reconnaissance

  directions:
    # Outbound: the whole driver API, readable but lazy — data crosses only
    # for topics something in the fleet actually consumes.
    - from: embedded
      to: application
      namespace: /panther_1234
      topics:
        - topic: /**
          max_bytes: 10485760
          max_hz: 100
        - topic: /robot_description
          activation: always
          max_bytes: 1048576 # 1 MiB or more makes it a bulk lane, capped at 4 MiB/s: fine for a latched model
          qos: { durability: transient_local }
      tf: { namespaced: true, merged: true, shared_frames: [] }
      services:
        - service: /hardware/e_stop_trigger
          type: std_srvs/srv/Trigger
          timeout_s: 2.0
          max_request_bytes: 1024

    # Inbound: exact names, declared types, hard caps, full forensics.
    # Nothing else inbound exists.
    - from: application
      to: embedded
      namespace: ""
      audit: { ring_bytes: 16777216 }
      topics:
        - topic: /panther_1234/cmd_vel
          rename: /cmd_vel
          type: geometry_msgs/msg/TwistStamped
          qos: { reliability: best_effort, depth: 1 }
          max_hz: 50
          max_bytes: 4096
          record: true
          deadman:
            ms: 500
            hz: 10
            neutral: { twist: { linear: { x: 0.0 } } }
      services: []
```

This profile survived the incident it was designed against: 30 minutes of sustained flood in three attack variants, with the robot's sensor stream holding above 99% of its rate, the embedded world invisible throughout, and services still answering. That test is a repeatable gate in the release pipeline.

## The asymmetry, knob by knob

**Outbound is generous, inbound is enumerated.** The glob exposes the whole API but lazily: an unconsumed topic costs nothing, and preallocates nothing. Inbound entries are exact name plus declared type, so the writable surface is a list you can read aloud. Inbound `services` stays empty unless the robot genuinely needs to call outward. The halves add no control surface of their own: since 1.29.0 they answer no parameter service and publish no `/parameter_events` in either world.

**Every inbound entry is capped three ways.** `max_hz` decimation, `max_bytes` size cap, `depth: 1` queue. Enforced in the application half and enforced again in the embedded half, because the application half is the sacrificial component: a flood may saturate it, but what reaches the embedded side is bounded by the caps regardless.

**`diagnostics: false` on the untrusted side.** Channel lists, rates, and drop counters are reconnaissance data. The embedded half still publishes full diagnostics into the embedded world.

**Forensics keep evidence without becoming a target.** The `audit` ring is a bounded on-disk log of everything deny-by-default ever sees inbound: each admitted message's sender GID, every publisher that appeared on a denied name, over-cap drops. `record: true` keeps a size-bounded rosbag2 of exactly the bytes that entered the embedded world, post-enforcement, so the caps that protect the robot also bound the evidence. The `deadman` publishes the configured neutral payload at 10 Hz if the command stream dies more than 500 ms, and arms only after the first real command. One caveat: a deadman belongs on a command topic only when the consumer has no dead-source handling of its own. If the topic feeds a twist_mux input, the stream of neutral zeros keeps that source active and locks out lower-priority sources; let the mux's timeout do its job there. Mount `forensics.dir` on a persistent volume, not tmpfs.

**`metrics` binds on the protected side, on localhost.** Your on-robot agent scrapes and relays; no new listener opens toward the untrusted network.

**`shm_budget` caps transport memory.** A channel holds `(max_bytes + 24) x (queue_depth + 3)` bytes. The exact entries are reserved when the file loads, and a file whose exact entries do not fit the budget is refused naming them, so the glob above shares only what is left. A half also refuses to start when the reservation does not fit its host's `/dev/shm`; in Docker, give the container that owns the shared IPC namespace an explicit `shm_size`.

## When the application half misbehaves

The pattern treats the application half as sacrificial, so the embedded half does not trust it either. Its world is protected (`protected: true`), so its half checks everything the other half hands it (since 1.22.0; from 1.32.0 the defence follows `worlds.<name>.protected`, not which half binds the control socket with `ipc.listener`).

**Every message into the robot is validated.** Before a message from the application half is published into the embedded world, the embedded half copies it out of shared memory and parses it under its own definition of the type the entry declares. A message that does not parse, or that carries more than a few bytes of padding past its end, is dropped and counted as `dropped_invalid` on the lane. A message carrying a NaN or an infinity is dropped too (`dropped_nonfinite`), unless the entry sets `finite: false`. Validation proves the bytes are a well-formed message of that type, not that the values are sensible: a well-formed `cmd_vel` of 100 m/s passes, so keep the rate cap, the deadman and your controller's own limits. An inbound type the embedded half's image cannot describe is refused on its lane with the reason `unvalidatable` (`airlock check` names such types).

**Inbound lanes have a rate cap even when you set none.** An inbound topic without `max_hz` runs at most 1000 messages per second, with short bursts allowed, and all inbound topic lanes of a protected world share `worlds.<name>.inbound_bytes_per_s` (64 MiB/s by default). `max_hz: 0` removes the per-lane cap for a lane that really needs it. A service answers at most `max_inflight` calls at once (8 by default since 1.24.0); past that the caller gets an immediate reply whose `message` starts with `airlock: busy`.

**Misbehaviour is counted, and repeated misbehaviour is cut off.** Malformed frames, oversized frames, a type other than the configured one, a squatted shared-memory port, a flood of empty wakeups, invalid names and unknown activations on the control connection are each counted by kind, and each kind is logged at most once per 10 s. The 17th bad frame on one lane within 10 s pauses that lane (reason `peer_invalid`) and retries it after 1 s, doubling up to 60 s. The 65th control-plane violation within 10 s ends the connection; the embedded half then refuses the application half for 1 s, doubling up to 60 s, and resets after five clean minutes. During that backoff the embedded world keeps running untouched and health reads `dysfunctional` with the reason `peer_violations`. A connection from a half that speaks a control protocol older than 1.8 (engines before 1.24.0) is refused at its first message (`proto_minor`), whichever half listens; run the same image on both halves.

**Where to look.** `airlock doctor` prints `peer.violations` with the kinds, `peer.backoff` with the seconds left, `peer.cred` when the other half runs as a different uid (a refused connection), `peer.proto_minor` when it speaks an older protocol and `lane.inbound_invalid` for the dropped frames. The status file carries them under `peer` (`violations`, `session_ends`, `session_refusals`, `backoff_s`, `cred`), `/metrics` as `airlock_peer_violations_total{kind}`, and the embedded half keeps the last 256 records in `violations_embedded.jsonl` in the forensics directory, where a data flood that rotates the black box cannot evict them. None of these need a restart of the embedded half: fix or restart the application half.

**What it does not cover.** Both halves share one shared-memory root and one uid. A half that corrupts the shared-memory transport's own bookkeeping, rather than the messages in it, can still crash the embedded half; the separate containers and the supervisor's independent restart are the containment there. And a well-behaved application half still has full authority over every lane and service you allowed, within their caps: the airlock bounds what may cross, it does not decide who may send it. On an unsecured application world anyone who can reach the fleet domain may use what the allowlist exposes; the secured mode below narrows that to enrolled peers.

## Which worlds are protected

From 1.32.0 (config schema 11) each world says for itself whether its half defends it: `worlds.<name>.protected: true | false`. Everything in the section above is what a protected world's half does, and it does it whichever half binds the control socket. `ipc.listener` only says which half accepts the connection; the other half, which connects, is also the one that converts between ROS 2 releases. A world without the key is protected.

|  | What `airlock check` says | What it means |
| -- | -- | -- |
| The accepting half's world protected, the other not (this pattern, and UGV OS's render) | one line per world, `protected` or `not protected` | the shape above |
| Both protected | the same lines | each half checks what the other sends; every entry of both directions must name its type, and every glob must list its `types:` |
| Only the connecting half's world protected | the warning `protection.connector` (exit 3) | allowed, but that half's converter then reads data it does not trust, as do the type descriptions its peer sends it; protect the accepting half's world where you can choose |
| Neither | the note `protection.none` | nobody checks what crosses beyond each sending half's own caps |

**What protecting a world costs.** A protected world's half copies and parses every message into it, so on a lane with many or large messages it uses more CPU and keeps one more buffer of the lane's `max_bytes` while the lane is active. A NaN or an infinity is dropped unless the entry says `finite: false`: write that on any entry whose type carries one by design (a `LaserScan` reports out of range as infinity, a `BatteryState` an unmeasured value as NaN). A stream above 1000 messages a second needs `max_hz`, and a world whose topics together carry more than 64 MiB/s needs `inbound_bytes_per_s`. A hand-written file with no `protected` key protects both worlds and pays this in both directions; `ros2 airlock migrate` and `airlock init` write the key on both worlds.

**Changing `protected` on a running pair.** The half of the world whose key changed refuses the reload with `reload.world_protected_start_only`, because a lane keeps its checks for its whole life; the other half applies it. Send SIGHUP to the other half first, then restart the half whose key changed (or do both within 30 s). `airlock_half --plan` prints `restart` for that world and `sighup` for the other. In that order a protected half is never the one that has to restart.

**When the two halves run different files.** A protected half whose file on disk is the one it runs, or the one it has just accepted by a reload, stays up when its peer keeps running another file: it stays connected, reads `dysfunctional` with `config.epochs_diverged` and counts the violation `epoch_diverged` once every 45 s (the connecting half) or 60 s (the accepting half). A half whose file on disk matches neither stops after 30 s, protected or not, and a half of an unprotected world stops as before, the connecting half at 45 s and the accepting half at 60 s.

**A protected half that connects** also checks that the half it connects to runs as an allowed user, counts a peer that never greets it or stops reading, cuts off a peer that keeps misbehaving and retries it later on the same schedule, and stays up, retrying, when its peer speaks another protocol major. An unprotected half that accepts still checks who connects but no longer ends a session over the peer's violations.

## The secured mode

From engine 1.31.0 the application half can run secured: DDS-Security through SROS2 enclaves on Fast DDS and Cyclone DDS, or mutual TLS at a router on the robot on Zenoh. Add `security: required` to the application world and `security: "off"` to the embedded world, and the application half refuses to start unless its world is secured; peers without a certificate from the robot's CA see and command nothing, observers read, operators also command, and traffic to enrolled peers is encrypted. The embedded world, the embedded half and the hop between the halves do not change. What it covers and what it leaves to you, the keys, renewal, the on-site check and decommissioning: [Secure the application world](secure-a-world.md).

**What it costs.** These are the figures of the measurement before the build (M0 and M0b), on lynx-165f (a Raspberry Pi 4, airlock 1.29.0 secured by environment under sros2's default governance, Cyclone DDS on the application side, one enrolled subscriber reading nine telemetry topics at about 300 messages a second): the application half's CPU rose from 9.4 % to 14.1 % of one core; with no fleet peer it stayed at 1.3 %, and five enrolled peers present without a subscription read 1.6 %. The embedded half moved from 32.4 % to 33.9 % with the subscriber, inside the driver's own spread. One-way `/tf` latency read 3.5 ms at the median and 7.9 ms at p99 unsecured, 4.4 ms and 8.9 ms secured. Encryption costs per message and per byte, so a lane that carries many or large messages (a camera, a point cloud) costs more; no bulk lane has been measured secured yet.

**Failed authentication attempts.** The airlock does not see them, so it neither limits nor records them. Read from the middleware's own documentation and source: Fast DDS (the Jazzy line, 2.14) forgets a remote participant whose identity validation failed and validates it again at its next discovery announcement, with no failure counter and no limit per source; its only bound is the participant allocation limit. Cyclone DDS (0.10) runs each handshake with a 1 s resend and a 100 s overall timeout, compiled in, with no retry counter and no rate limit; a new participant from the same source starts a new handshake. The Zenoh router closes a link whose TLS handshake fails mutual authentication, and bounds links globally (60 s to accept, 10 000 pending, 10 000 sessions in rmw_zenoh's shipped router configuration), not per source. The robot image brings no host packet filter; limit who can reach the fleet domain with network controls you add (a router rule, a VLAN, a VPN).

## The deployment is half the pattern

Config bounds what crosses; deployment removes the embedded world from the network entirely.

- Run the embedded world with no network interface at all. In compose: an anchor container with `network_mode: none` and `ipc: shareable`, every embedded-world process joining it via `network_mode: service:<anchor>` and `ipc: service:<anchor>`. The application half joins the anchor's IPC namespace (that shared `/dev/shm` is the bridge) plus the real network.
- Use a shared-memory-only RMW profile in the embedded world, so no process of that world ever binds a socket, discovery included. The package ships the tuned profile at `share/ros2_airlock/profiles/local/fastdds_shm_only.xml`; point `FASTRTPS_DEFAULT_PROFILES_FILE` at it in every container of that world.
- Cap both halves' memory with cgroup limits (compose `mem_limit`) on top of the internal caps, and let the supervisor restart them; either half can be killed at any moment, in any order, and the pair re-converges.
- Set an explicit `shm_size` on the shared IPC namespace and keep `ipc.dir` short (it holds Unix sockets, which have a 108-byte path limit).
- Run both halves as one uid, each in its own container (its own PID namespace), and run nothing else in the embedded world as that uid. The image runs as user `airlock` (uid 10001) by default, and `/run/airlock` and `/var/lib/airlock` exist in it owned by 10001 with mode 0700, so a named volume mounted there starts private to the halves. `ipc.dir` and the forensics directory must not be writable by group or others (a half refuses to start, exit 2), and must be owned by the halves' uid with mode 0700 (refused otherwise).
- An embedded world whose own processes run as root over Fast DDS shared memory needs one more step. A participant must write into its peers' shared-memory segments, and a root process creates them `0644`, so an embedded half on uid 10001 with no capabilities sees only part of that world. Give that half `CAP_DAC_OVERRIDE` and `CAP_DAC_READ_SEARCH` in its effective set and keep it on 10001. With Podman, `User=10001` plus `AddCapability=CAP_DAC_OVERRIDE CAP_DAC_READ_SEARCH` in the quadlet does it. With Docker, `--cap-add` alone does not reach a non-root user's effective set: start the container as root and drop to 10001 with `setpriv --reuid=10001 --regid=10001 --clear-groups --inh-caps=+dac_override,+dac_read_search --ambient-caps=+dac_override,+dac_read_search`. The application half needs no capability at all: drop every one, set no-new-privileges and give it a read-only root with a tmpfs for `/tmp` and `ROS_LOG_DIR` pointing into it. Husarion UGV OS runs its halves this way from the release that ships engine 1.23.0. The status file shows what each half runs with (`process`: uid, gid, effective capabilities), and `airlock doctor` prints it. A half that cannot write the segments says so in its log and status (`world.shm_foreign_owner`, which `airlock doctor` prints with the remedy).
- Root stays an opt-in for a host that cannot grant a capability to a non-root container user: `docker run --user 0` or compose `user: "0"`, for both halves. A root half's `ipc.dir` volume must then be root's too: a named volume initialized from the image belongs to 10001, which is refused (chown it, or bind-mount a root-owned directory).
- Changing the halves' uid needs a clean slate. The transport keeps an owner-only node segment in `/dev/shm` (`iox2_node.<version>.global_mgmt`) after a clean stop, and its directory under `ipc.dir` belongs to the uid that made it. A half started as another uid while those remain refuses to start (exit 2) and names each file with its owner (`iox2.foreign_owner` in its log; `airlock doctor` names them too). Reboot, or, once no half and no other iceoryx2 program of the old uid is running, remove the files it names. A half holding the capabilities above could open those files anyway, and still refuses them: its peer holds none and could not, so both halves must use files their one uid owns.

Domain isolation, `ROS_AUTOMATIC_DISCOVERY_RANGE`, and receive-side RMW caps are accident prevention, not isolation: a peer on your domain can still flood the wire, and traffic on the wire steals CPU from the control loop before any cap applies. The airlock pattern is the topology where that traffic has no path to the robot at all.
