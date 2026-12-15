# Secure a world

From engine 1.31.0 a half of the airlock can run secured, and from 1.32.0 either world of a pair can be secured, or both. In a secured world only peers holding a certificate from that world's CA can discover, read or command the robot's API through the airlock, and traffic between the half and those peers is encrypted. On Fast DDS and Cyclone DDS the mechanism is OMG DDS-Security through SROS2 enclaves; on Zenoh it is mutual TLS at a router on the robot, with access rules keyed on certificate names. The usual case, and the one this page describes, secures the world on the network (`application` in the examples) and leaves the world that stays on the robot's host (`embedded`) as it is: no certificate, no key, no change. [Secure both worlds](#secure-both-worlds) says what changes when both are secured.

Each half's file carries the `security` assertion of its own world. The robot's file:

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/husarion/ros2-airlock-release/main/schema/airlock.schema.json
schema: 12
airlock:
  world:
    name: embedded
    protected: true
    security: "off"       # the embedded world never carries security configuration
  peer: { name: application }
  ipc: { dir: /run/airlock, listener: embedded, queue_depth: 2 }
  export:
    topics:
      - topic: /battery_state
```

The application world's file, the one whose grant is rendered:

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/husarion/ros2-airlock-release/main/schema/airlock.schema.json
schema: 12
airlock:
  world:
    name: application
    protected: false
    security: required    # this half refuses to start unless its world is secured
  peer: { name: embedded }
  ipc: { dir: /run/airlock, listener: embedded, queue_depth: 2 }
  import:
    namespace: /panther_1234
    topics:
      - topic: /battery_state
```

This page says what the secured mode covers and what it leaves to you. The commands, the files and the order in which they run are in the security guide that ships with the package, `share/ros2_airlock/security/README.md` under the package prefix (`ros2 pkg prefix ros2_airlock`), with the reference unit of the secured Zenoh router beside it. Where this page names a verb, that guide has its flags.

## What the secured mode covers

- **Who can reach the API on the application side.** A DDS participant without a certificate from your CA, or with one from another CA, completes no handshake with the application half: it sees none of the bridged names, reads nothing and commands nothing. On Zenoh the robot's router refuses the TLS link of such a client.
- **Two roles.** An `observer` reads every topic under the secured world's `import.namespace`. An `operator` also publishes there and calls and serves every service and action there. A name outside the namespace is granted by its exact name. The roles are enforced by the middleware (the signed permissions documents on DDS, the router's rules on Zenoh), on top of the allowlist, which still bounds what crosses at all. The grant is rendered from the secured world's own file: its `export` sources and its `import` destinations.
- **Encryption in transit to enrolled peers.** On DDS the rendered governance signs every RTPS message and encrypts discovery, liveliness, submessages and payloads. On Zenoh each link is TLS with a certificate on both sides.
- **A start that cannot land open.** `security: required` makes the application half refuse to start, with an id (`airlock: refused: <id>: <text>`), unless its world is secured from files that `seal` recorded and that are unchanged. `security: off` makes a half refuse when security variables are present.
- **A record of the sender's certificate where the airlock can be sure of it.** See [Who did what](#who-did-what-a-certificate-or-a-uid-never-a-person).

## What it does not cover

Read each point before you rely on the secured mode.

- **People.** A certificate identifies a process holding a bundle, in one of two roles. Who sits at the keyboard is your login system's business. Every process started with one bundle carries the same identity.
- **The robot's web interface.** The web interface and its rosbridge run inside the embedded world. They are a second way into the robot, guarded by the robot's own login, and the secured mode does not touch them.
- **The robot's console on UGV OS.** The console reads the application world with no identity of its own, so under `required` it sees nothing of the application world.
- **Mixed DDS vendors.** Every DDS peer of a secured application world must use the DDS vendor of the airlock's application half. A secured Fast DDS participant and a secured Cyclone DDS participant did not authenticate each other in the tests behind this release (reported upstream). `airlock doctor` prints `security.single_vendor` as a reminder.
- **A sender's name on Zenoh.** Zenoh authenticates links. The robot's router knows each peer's certificate name, but the application half has one link, to the router, and sees only the router's. Audit records on a Zenoh world carry no subject. Enrolling or revoking a peer restarts the router, and a revoked name is removed from the router's rules.
- **The fleet domain's graph.** An observer sees the names and types of everything on the fleet domain, though no data outside the robot's namespace. A secured application half on Cyclone DDS adds one participant to that graph for its whole life, node `airlock_<world>_probe0`, with no topics, services or log output of its own: its periodic self-check runs there.
- **An unenrolled host on Cyclone DDS with ROS 2 Humble or Jazzy.** Those releases ship Cyclone DDS 0.10.5, whose security handshake code can break when a handshake times out after 100 s while other handshakes are in progress. A host with credentials from another CA (or an expired or revoked peer) that stays on the fleet domain while others come and go can cause that. The fixed code is upstream but in no 0.10.x release yet. When it happens, Cyclone DDS either aborts the application half (exit 134, or as a container's first process exit 133 on arm64 and 139 on amd64, since the kernel ignores the abort signal there and the C library ends the process with a trap instruction instead; its status file keeps reading `running` with a timestamp that stops advancing), or stops admitting new peers. In the second case the application half notices once its next self-check runs and has been stuck for two minutes (a watch on its own self-check thread, armed on Fast DDS and Cyclone DDS halves only; on Zenoh the self-check waits for its router instead). The self-check runs every 5 minutes while the application world reads empty, so in the worst case the half admits no new peer for about 7 minutes (the self-check interval plus `AIRLOCK_HEAL_WEDGE_S`), and during that time its status reports an empty, healthy application world. It happens only while an untrusted host floods the fleet domain with handshakes, it ends on its own, and a Cyclone DDS with the upstream fix removes it. The half then writes `run: stopped` with `stop_reason` `recovery.heal_wedged` and exits 1. Either way the supervisor's restart brings it back, so run the half with a restart policy, as UGV OS does. Peers already connected keep their lanes until then. An application half whose file imports nothing runs no self-check and does not notice: it keeps its connected peers but admits no new one until it restarts. Lyrical's Cyclone DDS 11.0.1 and Fast DDS are not affected.
- **One operator deceiving another.** An operator may publish on any name under the robot's namespace, the names the robot publishes included.
- **Revoking the application half's own certificate.** The script revokes peers only. A leaked key of the half stays usable until its certificate ends (10 years by default); the remedy is a new CA and a new bundle for every peer.
- **Revocation at other peers.** A revocation takes effect at the robot when the application half restarts; other peers keep accepting the certificate until their bundles are replaced. On Zenoh a revoked name is removed from the router's rules; there is no certificate revocation check.
- **The embedded world and the hop between the two halves.** Both stay on one host and in clear, by design.
- **Data at rest.** Audit rings, recordings, status files and keys are protected by file permissions only.
- **Keys in hardware.** Every key is a file. No key is held in a TPM or a hardware module.
- **Peer keys made away from their holder.** A peer's key is generated on the robot's host and travels in its bundle (see [Hand over a bundle](#hand-over-a-bundle)).
- **Changing keys without a restart.** A new identity of the half, a new CRL or a new grant takes effect when the application half restarts. Only the list of enrolled subjects is re-read on SIGHUP.
- **Failed authentication attempts.** The airlock neither limits nor records them: a failed handshake is not visible to it through the ROS 2 middleware interface. What each vendor does on its own is in the hardening page, and the robot image brings no host packet filter.
- **Audit records on a robot that keeps them in memory.** On UGV OS the audit ring lives in RAM and ends at a reboot.
- **Roles other than `operator` and `observer`.** The two roles are fixed; a deployer cannot define a third.
- **A record of tool actions.** `init`, `enroll`, `sign`, `bundle` and `revoke` write no audit record; your host's own logs are the record of who ran them.
- **Erasing keys and recorded data when a robot leaves service.** There is no erase command. [Decommission a robot](#decommission-a-robot) is the procedure.

Encryption costs CPU on lanes that carry many or large messages; the measured figures are in [Harden: the airlock pattern](harden-the-airlock-pattern.md#the-secured-mode).

## Which profile to run, and why the secured mode is opt-in

The recommended profile is the one in [Harden: the airlock pattern](harden-the-airlock-pattern.md), with `security: required` on the application world and `security: "off"` on the embedded world wherever anyone you do not control can reach the fleet network. Where the fleet network is a closed bench or a cable to one laptop, the unsecured pattern is the profile.

The secured mode is off by default because it cannot work until you have done three things only you can do: made a CA for the robot (or imported yours), enrolled every fleet peer, and carried each peer its bundle. A robot that started secured on its own would be invisible to every tool already on the fleet network, and every DDS peer would have to run the application half's vendor. A config without a `security` key reads as `any`, behaves as before, and `airlock check` notes, once for each world without the key, that the world asserts nothing (`security.assertion_absent`).

Use `required`, never `any`, on a secured world. With `required` a recovery lands secured: after a crash, a power loss or a changed file, an application half whose enclave is missing, edited, out of its window or not enforced refuses to start and stays down, while the embedded half and the embedded world keep running. With `any` the same half would start unsecured. When a secured apply fails, fix its cause and apply again; do not fall back to `security: off`.

## Secure both worlds

From 1.32.0 both worlds of a pair may say `security: required`, and no world is privileged. Each secured world then has its own CA directory, render directory, grant, keystore root and enrolled peers:

- **One CA per world.** `airlock-security-ca init` makes a CA directory for each secured world. The first `sign` records the render's world in it, and from then on `sign`, `bundle`, `revoke` and `verify` refuse another world's render or enclave with `security.ca_other_world`. A peer enrolled for one world holds a certificate the other world's participants do not trust, so it fails authentication there even on the same domain.
- **One keystore root per world,** mounted into that world's half only. A half refuses a keystore that holds any private key but its own (`security.ca_key_present`), so one root mounted into both halves refuses both.
- **The names carry the world.** The half is `/airlock/<world>`, a peer `/airlock/<world>/peers/<role>/<name>`, a secured Zenoh world's router `/airlock/<world>/router` with its files in `/var/lib/airlock-zenoh-router/<world>`. Each half's environment file sets `ROS_SECURITY_ENCLAVE_OVERRIDE=/airlock/<its world>`, and the half starts only on a sealed enclave whose role is `half` and whose name is its own world's; anything else is refused with `security.manifest_invalid`.
- **Render each world from its own file.** `ros2 airlock security render --world <world> -c <that world's file>` is required. Rendering a world whose file has no `import.namespace` (the usual shape of the embedded world) warns `security.render.namespace_root`: every peer's rights then cover the whole domain, because the roles assume a namespaced world.
- **Planning a grant.** `airlock_half --plan --grant` and `--check --grant` need `--world` when two worlds or none say `required`.
- **When `airlock` starts the halves itself**, your shell's `ROS_SECURITY_*` variables go only to the one world that says `required` or a written `any`; a world with no `security` key gets none and starts unsecured. They go to neither world when both ask for security: put each world's variables in its own `env`. A `required` DDS world whose `env` has none stops the launcher with exit 2.

Whether DDS-Security is useful on a world that is shared memory only has not been tested, and no test runs two secured Zenoh routers on one host.

## Moving from 1.31.0

A 1.31.0 secured half was `/airlock/fleet` and its peers `/airlock/peers/<role>/<name>`. A 1.32.0 half refuses a 1.31.0 enclave at start with `security.manifest_invalid`, and the 1.32.0 `airlock-security-ca` refuses a CA directory 1.31.0 made, naming a fresh `init`. For each secured world, in this order: `init` a new CA directory; `enroll` the peers again if the render directory is new; `render --world <world>`; `sign --live <keystore>/enclaves/airlock/<world>`; `seal`; `install`; set `ROS_SECURITY_ENCLAVE_OVERRIDE=/airlock/<world>`; if the world is not named `fleet`, delete the old `enclaves/airlock/fleet/` from the keystore (a half refuses a keystore that holds any private key but its own, `security.ca_key_present`); restart the half; then `bundle` every peer again, since their certificates came from the old CA.

## What the host and the site provide

| What | Who provides it | Notes |
| -- | -- | -- |
| Human login and who may use a bundle | the host's accounts, the robot's web interface, your identity system | the airlock has no login of its own |
| Registration: who may be enrolled, approved by whom, recorded where | the deployer | the script enrols whoever root on the robot's host names |
| Carrying a bundle to its peer | the deployer | [Hand over a bundle](#hand-over-a-bundle) |
| Placing the CA directory, the keystore and the router directory | the host integrator (UGV OS on Husarion robots) | the CA directory root-only and mounted into nothing; the keystore into the application half alone |
| A synchronised clock | the host (NTP) | `sign` refuses a default lifetime of 90 days or less on an unsynchronised clock |
| Restarting a half that exits | the supervisor (systemd, Quadlet, compose) | with `required` a refused half stays down until its cause is fixed |
| Network admission: who can reach the fleet domain, Wi-Fi, VLANs, VPN | the site and the robot's network | the robot image brings no host packet filter; the network controls this page mentions are ones you add (a router rule, a VLAN, a VPN) |
| Verifying images before they run | the deployer | [Verify the images](verify-images.md) |
| Backup and restore | the host | [What to back up](#what-to-back-up) |
| Erasing storage when the robot leaves service | the robot's operating system | [Decommission a robot](#decommission-a-robot) |
| Raising an alarm from the signals | your monitoring, or the robot interface | [What to watch](#what-to-watch) |
| Keeping audit records past a reboot | the host | copy the ring off the robot while it runs |
| Malicious-code protection on the robot | the robot's operating system | none is qualified with the airlock yet |

## Cryptography and keys

<!-- crypto_table.py: generated, do not edit; run python3 testbed/tools/crypto_table.py -->

The libraries each image carries, read from the images built on the shared ROS base 20261129 with fastdds-patched v8, not typed. The key types and lifetimes below are read from `airlock-security-ca` itself.

| ROS 2 release | OpenSSL | Fast DDS | Cyclone DDS | rmw_zenoh_cpp | zenoh-c | rustls, ring (in zenoh-c) |
| -- | -- | -- | -- | -- | -- | -- |
| Humble | 3.0.2 | 2.6.12 (husarion11) | 0.10.5 | 0.1.11 | 1.10.1 | 0.23.45, 0.17.14 |
| Jazzy | 3.0.13 | 2.14.7 (husarion11) | 0.10.5 | 0.2.13 | 1.10.1 | 0.23.45, 0.17.14 |
| Lyrical | 3.5.5 | 3.6.2 (husarion11) | 11.0.1 | 0.10.6 | 1.8.0 | 0.23.37, 0.17.14 |

| What | Algorithm and key | Lifetime by default | Made where | Kept where | Renewed or destroyed |
| -- | -- | -- | -- | -- | -- |
| The per-robot CA | ECDSA P-256 key, self-signed with ECDSA with SHA-256 | 3650 days (10 years) | on the robot's host, by `airlock-security-ca init` with the host's `openssl` | the CA directory, root only (0700, key 0600); never in a container or an image | never renewed by the script; destroyed with the CA directory (see Decommissioning) |
| An imported customer CA | only ECDSA P-256 with SHA-256 is tested and checks clean; `security check` reports another type (`ca key type`), warns `security.key_type` for a certificate of another type and exits 3, and no release test shows the middleware accepting one | the customer's | in the customer's PKI | the customer's PKI; the robot holds no CA key | the customer's procedure |
| The half's identity in a secured world (DDS and zenoh) | ECDSA P-256 key, certificate signed with ECDSA with SHA-256 | 3650 days (10 years) | on the robot's host, by `sign` | that half's live enclave only (its uid, key 0600) | `sign --rotate`; `install` deletes the old key with the old enclave |
| A DDS peer's identity | ECDSA P-256 key, certificate signed with ECDSA with SHA-256 | 825 days | on the robot's host, by `sign` | the peer's bundle (0600); `bundle` removes the key from the robot | `sign --renew <name>` and a new bundle; the old certificate stays valid until its end |
| A zenoh peer's identity | ECDSA P-256 key, client-only certificate signed with ECDSA with SHA-256 | 90 days | on the robot's host, by `sign` | the peer's bundle (0600); `bundle` removes the key from the robot | `sign --renew <name>` and a new bundle before the end; the router closes the link at the end |
| The zenoh router's identity | ECDSA P-256 key, server certificate signed with ECDSA with SHA-256 | 3650 days (10 years) | on the robot's host, by `sign` | the router directory (the router's uid, key 0600) | `sign --rotate`, with the half's |
| Governance and permissions documents (DDS) | S/MIME signed by the CA with SHA-256 | the half's permissions 3650 days (10 years), a peer's its identity's lifetime, each counted from the `sign` that signs it | on the robot's host, by `sign` | the enclave, beside the certificate | re-signed with a new end by every `sign` that changes them; the certificate keeps its own end |
| The certificate revocation list (DDS) | signed by the CA with SHA-256 | 3650 days (10 years) | on the robot's host, by `revoke` | the CA directory and the half's enclave | read by the half at its start only |
| DDS-Security session keys | per the DDS-Security built-in plugin's specification, not read from the vendors' sources: AES-GCM, and AES-GMAC where only signed; the rendered governance makes RTPS messages SIGN, discovery ENCRYPT, liveliness ENCRYPT, submessages ENCRYPT and payloads ENCRYPT; the key length is the vendor's default, airlock sets none | one participant's life | in the DDS library, from the image's OpenSSL (libcrypto), at each handshake | per the same specification, memory only, never written to disk | gone when the participant ends |
| Zenoh link keys | TLS by rustls with the ring provider, both sides presenting a certificate (mutual TLS) | one link's life | in zenoh-c, at each TLS handshake | per TLS, memory only; not read from zenoh-c's source | gone when the link closes |

Every window starts at 2020-01-01T00:00:00Z, so a robot that booted with a cold clock accepts its own identity, and ends at the moment of signing plus the lifetime. `--days`, `--not-before` and `--not-after` change it per `sign` run. Nothing here is a validated cryptographic module, and no key is held in hardware.

<!-- crypto_table.py: end -->

The airlock's own processes hold no session key. Per the DDS-Security specification and TLS, not read from the vendors' sources, the DDS library or zenoh-c derives it at each handshake from the certificate exchange and keeps it in memory for the life of the participant or the link. The engine itself does no cryptography; `seal` and `check` read certificates and call the image's `openssl` to verify chains and signatures.

## Certificate policy

**A per-robot CA** is what `airlock-security-ca init` makes, on the robot's host, in the first apply that turns the secured mode on: one CA directory for each secured world (see [Secure both worlds](#secure-both-worlds)). Nothing needs a CA before that, so a robot left unsecured carries no key. Its key never leaves the CA directory, which is root's and mounted into no container. One key serves as both the identity CA and the permissions CA. It signs the airlock's own identities only: the application half, the enrolled peers and, on Zenoh, the router. `ca_id` (`<model>:<serial>` on UGV OS) names the robot it belongs to, and the status carries it with the CA's fingerprint. Nothing running needs the CA: a half, a peer and the router keep working while the CA directory is unreachable. A CA that is made again is a new CA: every bundle must be exported again, and a peer notices through `AIRLOCK_CA_FINGERPRINT`, which its bundle sets and which no longer equals the robot status's `security.ca_fingerprint`.

**An imported customer CA** replaces it when your organisation runs its own PKI. You sign the application half's certificate and its documents in your PKI, the robot holds no CA key, and on the robot only `seal` and `install` run. Only ECDSA P-256 with SHA-256 is tested, and only it makes `ros2 airlock security check` exit 0. Check reports any other CA key type (`ca key type: ...`), warns `security.key_type` for a certificate of another type and exits 3, and no release test shows the middleware accepting one. Enrolment, revocation and lifetimes then follow your PKI's policy; the application half still reads a CRL only at its start.

**Registration is yours** in both cases: who may receive a bundle, who approves it, and where that is recorded.

## Accounts and identifiers

| Identity | Name | Made by | Changed by |
| -- | -- | -- | -- |
| The robot's CA | `ca_id`, and the CA's SHA-256 fingerprint | `init` | made again only (every bundle then changes) |
| The half of a secured world | `CN=/airlock/<world>`, here `CN=/airlock/application` | `sign` | `sign --rotate` |
| An enrolled peer | `CN=/airlock/<world>/peers/<role>/<name>` | `enroll`, then `sign` | `sign --renew <name>`, `revoke` |
| The Zenoh router of a secured world | `CN=/airlock/<world>/router`, with the names peers dial it by | `sign` | `sign --rotate` |
| A host-socket caller | its uid, listed in the `api` block | the host's accounts | a config reload |

Root on the robot's host runs the script; the half's uid runs the key-free verbs in a container. A peer's name is lower case, starts with a letter or a digit, and is unique per CA. Its certificate name, `/airlock/<world>/peers/<role>/<name>`, must fit X.509's 64 characters, so a name may be 39 characters less the world's length (28 for a world named `application`); `enroll` and `render` refuse a longer one with `security.name_too_long`. A revoked name is never accepted again, so a name is never reused. Across a fleet of robots with a CA each, a name is unique only within its robot; a fleet-wide naming scheme is yours, or comes with an imported CA.

The operations on a peer: **add** is `enroll`, `render`, `sign`, `seal`, `install` and `bundle`. On DDS the peer is admitted as soon as it holds its bundle; the application half's next SIGHUP only makes its audit records name the peer and its status count it. On Zenoh the peer is admitted when the router restarts on its new rules. **Renew** is `sign --renew` and a new bundle. **Change a role** is a revocation and a new enrolment under a new name. **Disable** and **remove** are one operation, `revoke`, which takes effect at the robot when the application half restarts. On Zenoh a revocation takes effect when the router restarts on its new rules. A revoked peer cannot be enabled again.

## Hand over a bundle

A bundle holds the peer's private key. `airlock-security-ca bundle` writes it as a 0600 tar.gz on the robot's host and deletes the key from the CA directory, so the robot keeps no copy.

1. Export the bundle on the robot's host as root and move it straight to the person or machine it is for, over a channel you already trust for secrets (for example `scp` to that host as the peer's own user). Never send it in clear by mail or chat, and never commit it.
2. Record who received which name.
3. On the peer, unpack it into a directory only the peer's user can read and source its environment there: `cd <bundle> && . ./airlock.env`. It sets the security variables, `ROS_DOMAIN_ID` and `RMW_IMPLEMENTATION`.
4. Compare `AIRLOCK_CA_FINGERPRINT` with the robot status's `security.ca_fingerprint`, read through a channel other than the one that carried the bundle.
5. On Zenoh, `ros2 airlock security check --enclave <unpacked bundle>` judges the unpacked files.
6. Delete every intermediate copy of the archive.

Give each person or service its own bundle if you need to tell them apart later.

## Renewal

| Identity | Default lifetime | Renew |
| -- | -- | -- |
| A DDS peer | 825 days | `sign --renew <name>`, then `bundle` again |
| A Zenoh peer | 90 days | the same, before the end: the router closes the peer's link at the end |
| The application half (and on Zenoh the router) | 10 years | `sign --rotate`, `seal`, `install`, restart the application half (and the router) |

`ros2 airlock security peers --render <render> --expiring 14` exits 1 when a peer ends within 14 days: run it from a timer on the robot's host and renew Zenoh peers on its signal. Doctor names the same condition `security.peer_expiry_soon`, and the status carries `peers_earliest_not_after` and `peers_expiring_soon`. A renewed peer gets a new key and certificate; its old certificate is not revoked and stays valid until its own end. The application half needs no restart for a peer's renewal, and no peer needs a new bundle when the application half's identity is renewed, since peers trust the CA. `sign --rotate` renews the application half's identity but revokes nothing: the old certificate stays valid until its end, and no verb revokes it.

## When a window ends, per middleware

Every certificate and permissions document has a window. What happens at its end differs by middleware:

| Whose window | Fast DDS | Cyclone DDS | Zenoh |
| -- | -- | -- | -- |
| A peer's, before it joins | not admitted | not admitted | the router refuses the link |
| A peer's, while it runs | not shown by the release tests: renew before the end | not shown by the release tests: renew before the end | the router closes its link within about 2 s |
| The application half's, while it runs | the half keeps running (the release tests do not show its lanes or new peers after the end), reads `security.window_passed`, and stops its cross-check probe and rebuilds | the half stops itself 5 s before the end: exit 2, its last status `run: stopped` with `stop_reason` `security.expired`, the refusal file `security.expired`. Cyclone DDS would otherwise abort it at that moment. If the clock jumps straight past the end, the half can still end with that abort once (exit 133) | the router closes the half's link within about 2 s; the half keeps running and reads `security.window_passed` |
| The application half's, at its next start | refuses `security.expired` (exit 2) | refuses `security.expired` (exit 2) | refuses `security.expired` (exit 2) |

The application half's window is 10 years by default, and doctor warns `security.expiry_soon` 30 days before it ends.

**An e-stop bridged to the network is not a safety function.** A Trigger service bridged to the network is a convenience: it needs the network, both halves, a valid certificate and, in the secured mode, an operator's bundle (an observer's call finds no server). Its reach ends with any of them. The robot's own emergency stop chain is the safety function.

## The deadman's fallback chain

What stops a robot whose command stream ends, in order:

1. An inbound command topic with a `deadman` ([Add a command topic](add-a-command-topic.md)): when the stream is silent for `deadman.ms`, the embedded half publishes the configured neutral payload at `deadman.hz` until commands resume. This covers a fleet peer that stops, a link that drops, an application half that dies, and on Zenoh a link the router closes at a certificate's end.
2. The embedded half itself stops: nothing is published, and the driver's own command timeout is what brings the robot to its predetermined state. Keep that timeout configured.
3. The robot's emergency stop chain, which no part of the airlock is in.

None of the three is a safety function of the airlock.

## Ports each middleware opens

The secured mode opens no port of its own on DDS: DDS-Security travels on the same RTPS ports. The DDS rows were read from one participant on domain 9 in the Jazzy and Lyrical images.

| Application world middleware | Listening on the fleet network |
| -- | -- |
| Fast DDS | UDP, the RTPS defaults for domain `d`: 7400 + 250·d (discovery, multicast), 7410 + 250·d + 2·i (discovery, unicast) and 7411 + 250·d + 2·i (data, unicast), `i` the participant's index on the host; also 7000 and a few ports the kernel picks; shared memory toward processes on the same host |
| Cyclone DDS | UDP, 7400 + 250·d and 7401 + 250·d (multicast), 7410 + 250·d + 2·i and 7411 + 250·d + 2·i (unicast), and a port the kernel picks |
| Zenoh, unsecured | the router `rmw_zenohd` on TCP 7447; each session listens on a loopback port the kernel picks |
| Zenoh, secured | the robot's router on TLS at the port you render (7447 by default); the application half and the peers are clients and listen on nothing |

The airlock adds none: the halves talk over a Unix socket and shared memory, the host request socket is a Unix socket, and `/metrics` opens only when a world's config sets `metrics.bind` (see [What to watch](#what-to-watch)). Check what a running application half opened with `ss -lntup` in its network namespace.

## A Zenoh application world

On Zenoh the robot runs a secured router beside the application half, from the reference unit that ships with the security guide. The router holds its own certificate (`CN=/airlock/<world>/router`, with every name peers dial it by), requires a certificate from each client, and enforces each peer's role with rules keyed on its certificate name. The application half and every peer are clients of that router: each session verifies the router's name, accepts traffic only on a link whose certificate is the router's, and has its link closed when either certificate's window ends.

What that means for you:

- Render with `--router-name` for every name a peer dials (host name, mDNS name, VPN name); an IPv6 address is not a dialled name, so dial a host name that resolves to it.
- Install the router's directory with `install --router-to`, restart the router after an install that changed it, and check it with `ros2 airlock security check --router <dir>`.
- A router restart drops and re-forms every session; the application half waits for the router and re-forms by itself, so it never needs a restart for that.
- With the router down, the application half reads an empty world; doctor, run in the application half's network namespace, prints `security.router_unreachable`.
- Zenoh peers live 90 days by default: put the `peers --expiring` timer in place before the first bundle leaves the robot.
- A client reconnecting in a loop with a refused certificate writes one log line of about 200 bytes per attempt at the reference unit's log level: keep the router's journal in RAM.
- Errors such as `Unknown id` in the router's log under the deny rules are undeclarations of what the rules dropped, not faults.

## Verify the secured mode on site

Run this once at acceptance and after every change of the CA, the allowlist or the enrolled peers. It is the procedure the release tests follow. Keep each result with the date.

1. **The robot.** `ros2 airlock security check --enclave <keystore>/enclaves/airlock/application --domain <d> -c application.yaml` in the application half's environment exits 0 (or 3, with warnings you have read). The application half's status reads `security.state: secured` and an empty `security.failed`. `airlock doctor` prints `security.state` with your CA's fingerprint. On Zenoh, `check --router <dir> --render <render>` passes too.
2. **An unenrolled peer.** From a fleet machine with no bundle, on the fleet domain, list the topics (`timeout -k 5 10 ros2 topic list --no-daemon`) and try to read a bridged topic. It sees none of the robot's names and reads nothing.
3. **A certificate from another CA.** A peer whose bundle came from another robot's CA gets the same nothing.
4. **An observer.** With an observer's bundle the peer reads the bridged topics. Its command does not reach the embedded world, its service call finds no server and its action goal is not accepted.
5. **An operator.** With an operator's bundle the command reaches the embedded world, and when the application file's `export` block has an `audit:` ring, the application half records it there (with the operator's certificate on Fast DDS).
6. **A revoked peer.** Revoke a test peer, apply, restart the application half (on Zenoh, also the router): that peer now reads and commands nothing, and enrolling its name again is refused.
7. **What leaves the robot.** On the application side, read `/rosout` with the observer's bundle while steps 2 and 3 run: no line names a file path, a uid, a certificate detail or a refusal id.

## Who did what: a certificate or a uid, never a person

The airlock can attribute an action to a certificate on the application side and to a uid on the host, never to a person.

- **On the application side.** On a secured Fast DDS world an inbound audit record of a message names the sender's certificate (`subject`, `subject_source: guid`); a publisher on a refused name is named on either DDS vendor. Where the airlock cannot be sure, it names nobody: a service call, an action goal, a message on Cyclone DDS and anything on Zenoh carry no subject. The format is in the [status and health reference](status-and-health-reference.md#the-inbound-audit-ring-engine-1310).
- **On the host.** Every request to the host socket is written with the caller's uid, pid and request id ([Read and call the robot from the host](read-and-call-from-the-host.md)).
- **Not attributable through the airlock:** a config edit followed by a reload (the host's logs know who edited the file), the tool actions listed above, and anything done by several processes or people that share one bundle or one host account.

## What never reaches the application world

A refusal is printed on the half's own stderr, kept in `refusal_<world>.json` beside its status file and in the status's `security.failed`, all on the robot's host. The application world receives none of it: the application half's `/rosout` and the replies the airlock makes up for a refused call carry no file path, no uid, no certificate detail and no refusal id, and the release tests read them to hold that. Set `diagnostics: false` on the application world so that channel lists and drop counters stay on the robot too ([Harden: the airlock pattern](harden-the-airlock-pattern.md)).

## What to watch

The airlock supplies these signals; raising an alarm is your monitoring's job.

- `security.state` in each half's status: anything but `secured` on a `required` world, and a non-empty `security.failed`, `security.window_passed: true`, or a `refusal_<world>.json` beside the status file.
- The windows: `security.cert_not_after`, `security.permissions_not_after`, `peers_earliest_not_after`, `peers_expiring_soon`, and the `peers --expiring` timer.
- Doctor's `security.*` ids: `security.expiry_soon`, `security.peer_expiry_soon`, `security.empty_secured` (a secured world that reads empty), `security.permissive`, `security.unmanaged`, `security.router_unreachable`, `security.lane_not_permitted`.
- Each lane's `dropped_*` counters as rates, `dropped_invalid` above all: a fleet peer sending what the embedded half refuses.
- The audit ring's own losses: `audit[].dropped` in the status and `airlock_audit_dropped_total` on `/metrics`.
- On `/metrics`, `airlock_security_state` (0 unsecured, 1 unverified, 2 secured) and the two windows' ends.

Bind `/metrics` to loopback (`metrics: { bind: "127.0.0.1:9464" }`) and let an agent on the robot scrape and relay it. It has no authentication, and a bind off loopback on the application half is refused unless `metrics.allow_untrusted_bind` is set. The status file and the host socket stay on the host.

Failed handshakes are not among the signals: the airlock cannot see them.

## Verify the images

Every image Husarion publishes, the SBOM attached to it and every static `airlock_api` binary are signed with one cosign key. Check the signature against Husarion's public key before a robot pulls a new release: [Verify the images](verify-images.md).

## What to back up

| Back up | Why | Never |
| -- | -- | -- |
| The CA directory (key, certificate, `ca_id`, the database and the CRL) | losing it means a new CA and a new bundle for every peer | into a shared or golden image: each robot's CA is its own |
| The render directory's `enrolment.json` and `revoked.json` | the enrolled and the revoked names |  |
| the secured world's own file (`application.yaml` here) | the allowlist the grants are rendered from |  |
| The application half's keystore with its manifest `airlock-security.json` and `subjects.json` (optional) | a lost one is replaced by `sign --live` with a fresh identity, and peers need no new bundle |  |

A backup of the CA directory is as sensitive as the CA: keep it encrypted and offline. After a restore, `airlock-security-ca verify` checks that the keystore was issued by the restored CA, `ros2 airlock security check` judges the keystore, and `airlock check` validates the config; none of them proves the config is the one you backed up, so compare it with your own copy.

## Decommission a robot

When a robot leaves service or changes hands:

1. Stop both halves (and on Zenoh the router).
2. Delete the application half's keystore, the staging and render directories, and on Zenoh the router directory.
3. Delete the CA directory. With an imported CA, revoke the application half's certificate in your PKI instead.
4. Delete the forensics directory (audit rings, recordings, the black box, history) and both status directories, after copying what you must keep.
5. Ask everyone who holds a bundle for this robot to delete it. A bundle from a per-robot CA is useless once the CA is gone; under an imported CA, revoke those peers in your PKI.
6. List the directories to confirm they are gone, and record the date.
7. When the storage itself leaves your control, erase it with the robot operating system's procedure: deleting files does not.
