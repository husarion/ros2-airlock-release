# Status and health reference

Every half writes `status_<world>.json` in its `ipc.dir` every 5 seconds. This page is the human contract for the values in that file that a dashboard, a supervisor or a script branches on: `discovery.state`, the health verdict and its reasons, the lane states, and every other value list the file carries. The machine contract is `schema/status.schema.json` (status schema 4, from engine 1.33.0); a unit test holds every list on this page equal to the schema's and checks that every reason the engine writes appears here, so the page and the code cannot drift apart.

## The promise

- A value on this page is never removed or renamed within a major version of the engine.
- A new value is announced in the CHANGELOG one release before a consumer must handle it. Until then a consumer that meets a value it does not know should treat it as the least healthy reading of that field.
- New fields are additive under status schema 4. A field whose meaning changes gets a new name. Status schema 4 (engine 1.33.0, one config file per half) is the one break since schema 3: it removed `epoch`, `epoch_matched`, `reload.peer_requests`, `reload.last_peer_request`, the health code `config.epochs_diverged`, the violation kind `epoch_diverged`, the history kinds `divergence_held`, `divergence_deferred`, `peer_epoch_reread`, `peer_reload_requested` and `peer_reload`, the `epoch_matched` flag of the `peer_connected` history payload, the counters `control.skew_activations`, `control.skew_advertises`, `control.skew_deactivations` and `control.activations_withheld`, `tx[].dest`, and `exposed_as` on a serving `services` row. [Offers, acceptances and agreed terms](#offers-acceptances-and-agreed-terms-engine-1330) lists what it added. One exception, announced in the 1.26.0 CHANGELOG: the delivery-age fields and `max_gap_us` read null instead of 0 for a window without samples (below).
- The numbers a tool computes with (the budget formulas, the schemas, the protocol) are a separate contract: `airlock_half --constants`, described in [the constants contract](constants-contract.md).

## Discovery

`discovery.state` says what an empty or a full `tx` list means: whether this half can see the sources it is configured for.

```yaml
# status: discovery.state
- live
- watching
- blind
- empty
- n/a
```

| Value | Meaning |
| -- | -- |
| `live` | At least one configured source entry has been discovered in this half's world. |
| `watching` | Nothing configured has matched yet, and the half sees other nodes in its world: the lazy, healthy reading of an empty `tx`. |
| `blind` | Nothing matched and nobody is visible past the grace window, or a participant rebuild has not yet been cleared by evidence, and no cross-check has confirmed the world empty. The half rebuilds its participant on a ladder unless a cross-check rules that out; health reads `dysfunctional`, except in the two `unchecked` windows under Health below. |
| `empty` | (1.29.1) Nothing matched and nobody is stably visible past the grace window, and this half's own cross-check, a second participant that confirmed it joined this world, saw no other node in it. An empty world, not a fault: health reads `healthy` with a note, `blind_s` reads 0, `rebuild_suppressed` stays and the half never rebuilds. |
| `n/a` | A destination-only half: it has no source entries, so it has nothing to discover. |

**The empty world** (1.29.1). A half alone in its world reads `healthy` with `watching` through its blind grace, then `unchecked` until its first cross-check answers, then `healthy` with `empty` once that answer confirms the world empty. The grant needs a probe with verdict `ok` that saw no other node at all (`discovery.cross_check.foreign_nodes` 0) and that confirmed it joined this half's world: it saw one of this half's own topics, or this half's own node. It also needs `discovery.foreign_release_layout` false, `shm_discovery.state` not `closed` and `cross_check_s` above 0. Once `empty` stands, a later probe that saw only nodes this half saw itself while the probe ran keeps it (`foreign_nodes` can then be above 0), so a passer-by such as a `ros2 topic list` from another computer does not flip the grade. A node that becomes visible turns the state `watching` or `live` within a sweep and a write, the verdict staying `healthy`, and the next sweep that sees nobody reads `empty` again; a node that stays visible for 5 s ends the blind run and the grant with it. A probe that sees a node this half did not see (after a 5 s hold, in case this half is one sweep behind), finds the half deaf, fails or reads `newcomer_blind`, or a premise that stops holding, turns the half `blind` and `dysfunctional` at the next sweep. Because the cross-check backs off to `cross_check_s` in an empty world (`cross_check_cadence` `no_unseen`), a node this half cannot see is reported up to one `cross_check_s` after it appears: about five minutes by default and up to an hour on `rmw_zenoh_cpp`. For up to 5 s after a probe that saw a node this half did not, a document can carry `empty` beside a non-empty `cross_check.nodes_unseen` and the held `rebuild_suppressed` text, with no `health.reason`. `blind_s` reads 0 for as long as the grant stands, also while a visitor turns the state `watching` or `live`. A grant rests on the next probe answering: a probe still unanswered 20 s past its due moment turns the half `blind` and `dysfunctional` until it answers. A world in which this half sees publishers with no node name behind them (participants of another ROS 2 release, or a bare DDS one) is never graded `empty`, since a probe sees no node there either. A world on another domain, RMW or profile looks exactly like an empty one. Any half can read `empty`, an embedded half too: an embedded half whose embedded world has died (every node in it stopped) reads `healthy` with `empty` once its cross-check confirms nobody is left, where 1.29.0 read `dysfunctional`. To be alerted when a driver stack dies, alert on the embedded half's `discovery.state` reading `empty` (or on its lanes), not on its verdict. The api reply header's `discovery.state` reads `empty` too; a sample, a call or a goal in an empty world answers by what the world holds (`no_publisher`, `timeout`, `not_served`), never `blind`.

`discovery.last_poll_s` is the other half of the question: a stalled graph loop leaves it climbing while every other field still looks fresh.

`discovery.cross_check_s` is how often the half runs that second participant, in seconds: `recovery.cross_check_s` when the config sets it, otherwise the default of the half's RMW, 3600 on `rmw_zenoh_cpp` and 300 on every other, and `AIRLOCK_CROSS_CHECK_S` over both (0 means disabled). On Zenoh the default is an hour because each cross-check opens a Zenoh session, and zenoh-c 1.8.0 keeps about 25 KB of every session it closes, so at 300 s a half would grow by about 7 MB a day; at 3600 s that is about 0.6 MB. Set `cross_check_s` yourself to choose another cadence.

`discovery.cross_check_cadence` (1.29.1) is the schedule the cross-check runs on now. `discovery.cross_check_next_s` is the whole seconds until the next probe is requested, not answered: it reads 0 while a probe is requested, running, or answered and not yet applied (an answer is applied at the next 1 s sweep), and after a reload, which asks for a probe at once; it is `null` while the cross-check is disabled. It also reads 0 on a half that is due a probe and has nothing to ask about: its blind clock is not running, every exact rule has matched and no lane is carrying (the resting state of an idle lazy half). No probe is requested then (`cross_check.age_s` keeps growing and `cross_check_cadence` reads `first` or `routine`); the next one is requested at the first sweep that has something to ask about. Both are in the file from the half's first write.

```yaml
# status: discovery.cross_check_cadence
- first
- fast
- routine
- no_unseen
```

- `first`: no probe has answered yet. The first probe of the process comes at a fifth of `cross_check_s`, at least 20 s after start; while the half's blind clock runs (nobody visible in its world) it comes no later than `blind_grace_s` after start (20 s at least), so its answer lands about when the grace ends (60 s instead of 720 s on `rmw_zenoh_cpp`).
- `fast`: every `cross_check_fast_s`, after a probe found a fault and while the half's blind clock runs (nobody else visible in its world) until a probe has found the world empty.
- `routine`: every `cross_check_s`, the rest of the time.
- `no_unseen`: every `cross_check_s`, in a world a probe has found empty. A probe that joined the half's world and saw no other node in it starts it. Every later probe that saw no node this half did not see itself keeps it, so a passer-by both saw (a `ros2 topic list` from another computer) does not end it, and `discovery.cross_check.foreign_nodes` can then be above 0. A probe that sees a node this half did not see, finds the half deaf, fails or reads `newcomer_blind` ends it, and so does a node that stays visible for 5 s; the half is then back on `fast`. While it stands the half does not re-create its participant. An empty world costs 12 probes an hour at the default 300 s instead of about 52, and one an hour on `rmw_zenoh_cpp`. The price: a node this half cannot see is found up to one `cross_check_s` later, 300 s by default and up to an hour on Zenoh. For up to 5 s after a probe that saw a node this half did not, a document can carry `no_unseen` beside a non-empty `discovery.cross_check.nodes_unseen` and the `rebuild_suppressed` text that says the finding is held; the next sweep that still finds the node unseen ends it.

`discovery.cross_check.verdict` is the second participant's word on what the half's own participant misses:

```yaml
# status: discovery.cross_check.verdict
- ok
- deaf
- undelivered
- newcomer_blind
- error
- retired
```

`discovery.cross_check.unmatched` (1.31.0) lists the lanes of the last probe whose fresh reader never matched the lane's writer within 5 s. Their delivery was not judged, so they never read `undelivered`; doctor shows them as information (`half.cross_check_unmatched`). A lane is judged only from its reader's match: the reader has matched a publisher, on a lane into the world the probe also sees this half's own writer and has matched every publisher it sees, and on Jazzy and Lyrical this half's writer has matched one reader more than before the probe. Each judged lane then gets a whole 5 s window from that match. In a crowded domain (dozens of participants joining at once) a probe's reader can take longer than 5 s to match, which is normal.

`discovery.duplicate_node` (1.31.0) appears once this half's own node name (`/airlock_<world>`) has stood on more than one row of its world's node list for 30 s: `name`, `rows` (the rows beyond this half's own) and `since_s`. It is information only, with no WARN line, no history entry and no effect on health; doctor lists it as info. Each half's node is named after its world, so it is normal when the airlock pairs of several robots share a world's domain without a namespace: every UGV OS robot's application half is `/airlock_application`, and on a site whose robots share one fleet domain each application half sees the others. On one host it means another pair was started with the same world name, and tools that address a node by name then reach either half. Nothing crosses between the pairs either way. The extra rows count as foreign nodes (`foreign_nodes`), since another robot's half is a real node of the world, and the entry clears after five sweeps in a row without them.

`shm_discovery.state` reports the Fast DDS shared-memory discovery port of the world (`closed` is the world closed to newcomers):

```yaml
# status: shm_discovery.state
- ok
- closed
- unknown
- not_applicable
```

`shm_foreign_owner` appears when a half that does not run as root, in a Fast DDS world, finds files in `/dev/shm` that another uid owns and this half may not write. `segments` counts the shared-memory segments (`fastrtps_*`, `fastdds_*`): with them the half joins only part of a world whose participants run as `uid`. `port_mutexes` (1.29.0) counts the ports' named semaphores (`sem.fastrtps_port<N>_mutex`, or `sem.fastdds_*` on Lyrical) and `port_mutex_names` lists the first eight: the half cannot open those ports, and when the discovery port is among them it never joins its world. A port mutex is either a live world's of that uid or the leftover of a participant of that uid killed with SIGKILL, and the half cannot tell which, so its log line and `airlock doctor` (`world.shm_foreign_owner`) name both remedies: the capabilities or one uid for a live world, or, once every DDS process of that uid is gone (root included), `rm -f /dev/shm/sem.fastrtps_* /dev/shm/sem.fastdds_*`. The half never deletes these files itself. The 0-byte `*_port<N>_mutex_holder` files are not counted: the patched Fast DDS in the image creates one per port, never removes it and opens it read-only, so a holder this half may read blocks nothing. One it may not read (another uid's, created 0600 under a strict umask) shuts it out of that port and counts under `segments`. The half judges `/dev/shm` at start, on every rebuild and at most 60 s apart while it runs (1.29.1), so a root driver that starts or restarts after the half is named within about a minute, and a finding that clears leaves the status within the same bound. Its warning is logged when the finding appears or its `uid` changes, never on a count change alone, and an INFO line (`world.shm_foreign_owner: cleared: ...`) names the clearing. A half running as root, or on an RMW other than Fast DDS, never scans.

`rmw_profile_unsupported` appears when a half's process runs `rmw_cyclonedds_cpp` and the Cyclone profile its `CYCLONEDDS_URI` names sets `General/RedundantNetworking` true, which airlock does not support. Each row is `{setting, file, interfaces}`: the setting's path, the file that set it (`<inline>` for inline XML), and how many network interfaces the whole profile lists (its `General/Interfaces/NetworkInterface` entries, or the deprecated `General/NetworkInterfaceAddress` list; 0 when it lists none and Cyclone picks one). With more than one interface, Cyclone DDS 0.10.5 aborts a process using that profile on an assertion (`ddsi_wraddrset.c:488`) when another process on the same host reads a topic it writes, for example a `ros2 topic echo` in the application world's environment; the half's own cross-check probe does not trigger it (measured on 2026-11-11). With one, the setting does nothing useful. The half reads the profile once at start and logs one ERROR line naming the file; it works nothing around. Doctor names the field as `world.rmw_profile_unsupported` (a problem) even when the half is crash-looping and doctor runs in another shell, and `airlock check` warns `rmw.profile_unsupported` from its own environment. Remove the setting; `profiles/network/cyclonedds_two_interfaces.xml` shows how to reach two networks without it.

## Health

`health.verdict` is the engine's own roll-up of every rung, so a consumer reads one value instead of re-deriving the rules.

```yaml
# status: health.verdict
- healthy
- degraded
- dysfunctional
- unchecked
```

- `healthy`: nothing below applies.
- `degraded`: the wall works but is not converged or not as asked.
- `dysfunctional`: the wall is not carrying what it should.
- `unchecked` (1.29.1): a blind half (`discovery.state` `blind`) whose blindness is not yet a fault, and no other rung applies. Read it as pending: neither green nor red. Two windows:
  - its first cross-check of this blind run is pending, from the grace's end until the answer: `world '<world>' looks empty: its first cross-check is pending (within <n> s)`, `<n>` the seconds left of the window. It is bounded: past the probe's due moment plus 20 s with no answer, and after a participant rebuild in the same blind run, the half reads `dysfunctional` as below;
  - before the first `empty` grant, the standing cross-check saw only passing nodes, each of which this half saw too: `world '<world>' looks empty apart from passing nodes: waiting for a cross-check that sees nobody (no fault found)`. It has no bound of its own, since every node such a probe saw, this half saw too (a probe still unanswered 20 s past its due moment, or a participant rebuild in the same blind run, ends it in `dysfunctional`); the next probe that sees nobody grants `empty`, and one that sees a node this half did not, finds the half deaf, fails or reads `newcomer_blind` turns it `dysfunctional`.

A `healthy` verdict carries `health.reason` in one case (1.29.1): while `discovery.state` is `empty`, `world '<world>' is empty: a cross-check participant saw no other node in it (no fault)` when the standing probe saw nobody, or `world '<world>' is empty apart from passing nodes this half also saw (no fault)` when the grant is kept by a probe that saw passers-by, and none for up to 5 s after a probe that saw a node this half has not glimpsed yet (the hold above). None of the four 1.29.1 reasons contains the word "blind".

A non-healthy verdict carries `health.reason`, the first rung that applies in the order below. The reason is text for a person; where it names a lane, a service, a number or a peer, the angle brackets below stand for that part. Transients (the peer wait at start, a lane re-created on changed terms, an activation that takes seconds) pass through the lower verdicts honestly, so poll with a time budget rather than judging one snapshot.

### Dysfunctional, in rung order

01. The peer speaks too old a protocol: `proto_minor: the peer '<world>' speaks protocol 1.<minor>, below this half's floor 1.<floor> (ipc.min_peer_minor) — run the same image on both halves (protocol 1.8 only since 1.24.0)`. The `(ipc.min_peer_minor)` part appears only when the floor was raised in the config.
02. The peer runs another iceoryx2 pin: `transport_pin: the peer's engine version is unknown (no PEER_INFO); this build is engine <version> on iceoryx2 <pin>, whose pin floor is <floor>: run both halves on the same release; the other pin's leftovers under ipc.dir go with a reboot or the marker cleanup`, or `transport_pin: the peer runs engine '<version>', below the floor; this build is engine ...` with the same tail.
03. The two files disagree on the meeting point, or the peer is not the world this file names (1.33.0, code `peer.rendezvous_refused`): `session refused: <key> differs: <file> says <v1>, the peer states <v2>. Both files must say the same. fix: set <key> to one value in both files and restart both halves`, for `ipc.listener` and `max_lanes`; or `session refused: <file> expects the peer world '<peer.name>' and the peer says it is '<name>'. fix: correct peer.name in <file>, or start the half of '<peer.name>'`. Neither half exits, and the connecting half retries.
04. The peer reads another config schema (1.26.0): `config_schema: the peer '<world>' (engine '<version>') reads config schema <n>; this half reads <schema> (engine '<version>') — run the same release on both halves (a mixed pair is unsupported; 'ros2 airlock migrate' rewrites the file for the newer one)`. A peer before 1.26.0 states no schema, and `reads config schema <n>` then reads `states no config schema (an engine before 1.26.0)`; with no PEER_INFO inside 3 s of its HELLO, on an engine built without a transport pin, the peer part reads `(engine unknown) states no config schema (no PEER_INFO within 3 s)`. `peer.refused` reads `config_schema`, `peer.peer_info` holds the peer's engine and stated schema, and `airlock doctor` names it `peer.config_schema`.
05. `peer_violations: a session ended for peer violations and the connector is refused for <n> s more (peer.violations names the kinds)`. On a connector whose world is protected (1.32.0), which ended the session itself: `peer_violations: a session ended for peer violations and this half reconnects in <n> s (peer.violations names the kinds)`.
06. `control-plane peer not alive`.
07. A protected lane refused over its definition: `<n> lane(s) refused (<p> protected): <lane> [<type>] <reason> — <remedy>`.
08. `participant cannot read its world's discovery data: another ROS 2 release's layout (Humble vs Iron+) — <evidence>`. From 1.31.0, when the endpoint signature (publishers and no node name) stands while another uid holds a Fast DDS port mutex of this half's own domain (`shm_foreign_owner`), the reason names that instead (code `discovery.foreign_owner`): `participant cannot read its world's discovery data: <n> Fast DDS shared-memory segment(s) and <n> port mutex(es) of uid <uid> this half (uid <uid>) may not write (world.shm_foreign_owner), a world of another uid — <evidence>`.
09. `participant blind in its world`, extended with `: the world is closed to newcomers (world.closed, its shared-memory discovery port is full)` when that is the cause. From 1.29.1 an `empty` half skips this rung, and a blind half in an `unchecked` window above skips it too while no rung below applies.
10. The cross-check participant sees what this half does not: `participant deaf to <n> configured source topic(s) a cross-check participant can see (<names>)`, or `<n> lane(s) moving bytes that a cross-check participant receives nothing on (<names>)`.
11. `graph sweep stalled`.
12. A lane that is not carrying: `lane <name> <state>` (a degraded or stalled lane), `lane <name> had <n> send(s) refused by the transport — bytes were taken and never reached the peer, which no lane state can show because the state is derived from discovery, not from delivery`, `lane <name> drops every message it is handed: its frame rewriter is unavailable, so the rewrite fails closed and nothing crosses, however healthy the lane state reads`, `lane <name> had <n> message(s) refused by this world's rmw at publish: the bytes crossed the wall and were dropped on this side`, or a protected lane retired as in the degraded list below.
13. `protected service <name> is pinned and not armed past 15 s (service.pinned_unarmed)`.

The contract is the reason text and the order of the rungs, never a rung's number: 1.26.0 inserted `config_schema` as the third rung and the ones below it moved down by one; 1.33.0 inserted the rendezvous rung before it and removed `config epochs diverged`. Match a reason by its leading words (`config_schema:`, `transport_pin:`, `proto_minor:`), not by its position.

### Degraded, in rung order

1. A lane carrying stale data: `lane <name> is <n> ms behind in its own source reader — the world offers it faster than this half takes it, so it carries constantly stale data`, `lane <name> forwards data already <n> ms old — it is keeping up with its reader but what it delivers is stale, so a consumer sees the lag and no ingress counter shows it`, or `lane <name> has no working freshness instrument under <rmw> — ingress_wait cannot rise and forward_age is unusable, so staleness on this lane is unmeasured, not absent` (`<rmw>` reads `this rmw` when the implementation does not name itself).
2. An unprotected lane retired: `lane <name> retired (internal_error)` or `lane <name> retired (peer_invalid)`.
3. `service <name> is pinned and not armed past 15 s (service.pinned_unarmed)`.
4. `protected lane <name> is matching (the definitions differ; the owner is planning)`.
5. An unprotected lane refused over its definition: `<n> lane(s) refused (<p> protected): ...` as above.
6. `reload rejected: the file on disk is not what is running`.
7. The host request surface (1.26.0, a half whose world has an `api:` block): `api thread stopped (api.thread_stopped): <why>` while its thread waits for its restart, or `api socket not bound (api.socket_unbindable): <why>` while the half does not hold the socket (a live process holds the path, the path was unlinked or replaced, the directory is gone). The wall carries either way.
8. `rules rejected: <why>`.
9. `a lane is activating (awaiting the source's ACTIVATED)`.

### Reason codes (engine 1.30.0)

Beside `health.reason` the half writes `health.reason_code`, a stable code for the rung that set the reason. A tool keys on the code and shows the reason to a person: the phrases may gain words, a code never changes its meaning and is never reused. The code is `""` exactly when there is no reason. `monitor.health.reason_code` is the same value.

```yaml
# status: health.reason_code
- ""
- peer.minor_refused
- peer.pin_refused
- peer.schema_refused
- peer.rendezvous_refused
- peer.refused
- peer.not_alive
- definition.mismatch
- discovery.foreign_release
- discovery.foreign_owner
- discovery.blind
- discovery.deaf
- discovery.sweep_stalled
- lane.protected_failed
- lane.failed
- service.protected_unarmed
- lane.backlogged
- lane.internal_error
- service.unarmed
- lane.protected_matching
- definition.refused
- config.reload_rejected
- api.thread_stopped
- api.socket_unbindable
- rules.rejected
- lane.activating
- discovery.empty_pending
- discovery.empty_churn
- world.empty
- world.empty_passing
- security.window_passed
```

| Code | Verdict | Rung |
| -- | -- | -- |
| `peer.minor_refused` | dysfunctional | 1, the peer speaks too old a protocol (`proto_minor:`) |
| `peer.pin_refused` | dysfunctional | 2, another iceoryx2 pin (`transport_pin:`) |
| `peer.schema_refused` | dysfunctional | 3, another config schema (`config_schema:`) |
| `peer.rendezvous_refused` | dysfunctional | 3, 1.33.0: the two files state another rendezvous key (`ipc.listener`, `max_lanes`; `peer.refused_key` names it) or the peer is not this file's `peer.name` (`session refused:`) |
| `peer.refused` | dysfunctional | 4, the connector refused after peer violations (`peer_violations:`) |
| `peer.not_alive` | dysfunctional | 5, `control-plane peer not alive` |
| `definition.mismatch` | dysfunctional | 7, a protected lane refused over its definition |
| `discovery.foreign_release` | dysfunctional | 8, another ROS 2 release's discovery layout |
| `discovery.foreign_owner` | dysfunctional | 8, the same signature while another uid owns the world's shared memory (`world.shm_foreign_owner`, 1.31.0) |
| `discovery.blind` | dysfunctional | 9, `participant blind in its world` |
| `discovery.deaf` | dysfunctional | 10, a cross-check participant sees what this half does not |
| `discovery.sweep_stalled` | dysfunctional | 11, `graph sweep stalled` |
| `lane.protected_failed` | dysfunctional | 12, a lane that is not carrying, when the lane the phrase names is protected |
| `lane.failed` | dysfunctional | 12, the same, when that lane is not protected (engine 1.30.0's review fix; the phrase is the same) |
| `service.protected_unarmed` | dysfunctional | 13, a protected pinned service not armed |
| `lane.backlogged` | degraded | 1, a lane carrying stale data |
| `lane.internal_error` | degraded | 2, an unprotected lane retired |
| `service.unarmed` | degraded | 3, a pinned service not armed |
| `lane.protected_matching` | degraded | 4, a protected lane matching |
| `definition.refused` | degraded | 5, an unprotected lane refused over its definition |
| `config.reload_rejected` | degraded | 6, `reload rejected: ...` |
| `api.thread_stopped` | degraded | 7, the host request surface's thread stopped |
| `api.socket_unbindable` | degraded | 7, the half does not hold its api socket |
| `rules.rejected` | degraded | 8, `rules rejected: ...` |
| `lane.activating` | degraded | 9, `a lane is activating ...` |
| `discovery.empty_pending` | unchecked | the first cross-check of this blind run is pending |
| `discovery.empty_churn` | unchecked | only passing nodes seen, waiting for a cross-check that sees nobody |
| `world.empty` | healthy | `world '<world>' is empty: ...` |
| `world.empty_passing` | healthy | `world '<world>' is empty apart from passing nodes ...` |
| `security.window_passed` | the rungs' own | 1.31.0: this half's own certificate or permissions window has passed, and no rung gave a reason (otherwise the sentence follows that rung's reason) |

A refused reload leaves a `reload` block: `rejects` counts every refusal, and while the file on disk is refused `reason` says why in words, `rejected_epoch` names the refused file and `reason_code` (engine 1.33.0) names the refusal by its code:

```yaml
# status: reload.reason_code
- reload.config_invalid
- reload.restart_required
- reload.security_start_only
- reload.world_protected_start_only
- reload.api_socket
- reload.api_request
- reload.dev_shm
- reload.failed
```

| Value | Meaning |
| -- | -- |
| `reload.config_invalid` | The file does not load: a parse or validation error, an older schema. |
| `reload.restart_required` | The file changes a key that only a restart changes (`world.name`, `peer.name`, `max_lanes`, the IPC directory, a status directory). |
| `reload.security_start_only` | The file changes the `security` block, which is read at start only. |
| `reload.world_protected_start_only` | The file changes `world.protected`, which is read at start only. |
| `reload.api_socket` | The file moves the api socket into a directory the start-time rule refuses. |
| `reload.api_request` | A fixed api request, an `api.actions` entry or a goal constraint does not fit its type. |
| `reload.dev_shm` | The standing set of the new file does not fit this host's `/dev/shm`. |
| `reload.failed` | An error past the loaders; the running config stays. Report it. |

## Lanes

Each `tx` row is a lane this half takes from its world and sends through the wall; each `rx` row is one it receives and publishes into its world; each `services` row is one service lane in either role. Since 1.30.0 an `rx` row also carries `source`; from 1.33.0 it is the lane's wire name, the name the peer offers it under, and equals the row's `wire_name`.

```yaml
# status: tx[].state
- offered
- advertised
- flowing
- no_source
- degraded
- stalled
```

```yaml
# status: rx[].state
- not_offered
- advertised
- activating
- flowing
- no_source
- degraded
- stalled
- unverified
- expired
```

| State | Meaning |
| -- | -- |
| `offered` | (`tx`, 1.33.0) This half offers the lane and the peer's file has not accepted it; nothing is taken and no channel exists. |
| `not_offered` | (`rx`, 1.33.0) This half's file accepts the name and the peer does not offer it now: no exact entry of the peer's file names it and no source matches one of its globs. Nothing is created. |
| `advertised` | The lane exists and nobody asks for it; nothing is taken. |
| `activating` | A consumer asked; the source half has not confirmed yet. |
| `flowing` | Demanded and carrying. |
| `no_source` | Demanded, and the source world has no publisher for it. From 1.33.0 also an `rx` row whose name the peer offers by an exact entry that has no source yet (a standing offer). |
| `degraded` | Wanted and not carried as asked (a refusal, a retired lane, an unconfirmed activation past its grace). |
| `stalled` | Demanded, a source exists, and nothing moves. |
| `unverified` | The row rests on the peer's word only (the half of a protected world has not confirmed it). |
| `expired` | The entry's `expires` time has passed; the lane is closed. |

An `rx` row's `demanded` says whether a consumer in this world asks for the lane: a subscriber the last demand poll found (one poll a second), or the entry is `activation: always`. A lazy lane deactivates only after two polls in a row find no subscriber (engine 1.28.0, `lazy.deactivate_after_polls` in the [constants](constants-contract.md)), so for the one poll between them the row reads `demanded: false` while its `state` still says the lane flows. For that poll a listener does not grade the row `unverified` and it carries no `demanded_silent` reason, since both apply only to a demanded lane. A lane deactivates 1 to 2 s after its last subscriber leaves, and up to 2 s later while a host sample reader that has just been released is still matched. From 1.29.0 a host sample is demand on a lazy lane delivered into the half's world for its wait, and a retained lane's standing reader is standing demand, so `demanded` reads true for them too. A sample can therefore hold an unconfirmed lane past its 15 s activation grace: two samples back to back of a lane whose source half does not confirm the ACTIVATE leave the row `degraded` (an unconfirmed activation) and the half's health `dysfunctional`, as for any demanded lane the source does not carry; that is the honest verdict for a lane someone asked for.

The source half's own word for an `rx` lane, from its last report:

```yaml
# status: rx[].source_state
- carrying
- degraded
- stalled
- no_source
- idle
- unknown
```

A lane row's `reason`, when present, says why it is not carrying:

```yaml
# status: tx[].reason
- demanded_silent
- shm_budget
- fd_budget
- arm_rate
- wake_capacity
- open_failed
```

```yaml
# status: rx[].reason
- peer_invalid
- demanded_silent
- shm_budget
- fd_budget
- arm_rate
- wake_capacity
- open_failed
```

- `demanded_silent`: demanded, active past the 15 s activation grace and nothing taken for 10 s. A silent source is the world's business; the health does not change. Since 1.30.0 a destination tf row of a direction that sets `tf.frames` or `tf.frame_max_hz` never reads it: when every transform is filtered at the source nothing arrives, and the source's row (`tf_filter.filtered_msgs`) says why.
- `peer_invalid`: retired for peer violations; `retry_in_s` counts down the backoff.
- `shm_budget`, `fd_budget`, `arm_rate`, `wake_capacity`, `open_failed`: a glob lane whose activation the live admission refused; it is retried.

From engine 1.30.0 a row that carries `reason` also carries `reason_code`, the same code, so a tool reads one key on every row that has a reason: the `tx` and `rx` rows below, a `services` row this half refused (beside its `refused_reason`, or a server-side `definition: refused`) and a `type_hash_refused` row (its definition refusal code, which that row has carried since the cross-release work).

```yaml
# status: tx[].reason_code
- demanded_silent
- shm_budget
- fd_budget
- arm_rate
- wake_capacity
- open_failed
```

```yaml
# status: rx[].reason_code
- peer_invalid
- demanded_silent
- shm_budget
- fd_budget
- arm_rate
- wake_capacity
- open_failed
```

The lane refusal reasons that `type_hash_refused`, a service's `refused_reason`, the glob reports' `skipped[]` and the peer's refusals carry: `hash_missing`, `peer_too_old`, `description_timeout`, `unmappable`, `rules_required`, `convert_denied`, `too_large`, `graph_hash_mismatch`, `unvalidatable`, `server_gone`, `type_changed`, `glob_retired`, `excluded`, `expired`, `shm_budget`, `fd_budget`, `arm_rate`, `wake_capacity`, `exact` (a glob match whose source name an exact entry of the direction carries; the glob row's `exact` counts them, for topic globs from 1.30.1, for service and action globs since 1.24.0), `dest_taken`, `dest_invalid` (1.30.0: a glob match whose mapped name is no valid name, over 255 bytes, or an absolute glob onto the tf pair), `dest_server_exists`, `name_too_long` (1.33.0: a glob match whose lane's channel name would pass iceoryx2's 255 bytes, never offered), `slots`, `over_cap` (1.33.0: the serving half refused the caller half's acceptance of a served glob's match past the glob's `max_matches`; the serving glob row lists it as a `skipped_over_cap` item, and it is admitted once an accepted match goes), `type_mismatch`, `terms_missing`, `terms_stale`, `terms_mismatch` (1.33.0: the two files name different types; an ask before both halves' terms crossed, or computed from terms one half has since changed, both transient and re-asked; equal terms counters with different digests, a defect), `not_permitted` (1.31.0: on a secured world, a lane the half's signed grant does not cover; refused before its endpoint exists, `degraded` or `dysfunctional` by the protected rule as any refusal, doctor `security.lane_not_permitted`; it carries after render, sign, seal and install and a restart of that half; the other half's row shows the generic refusal).

### Offers, acceptances and agreed terms (engine 1.33.0)

From 1.33.0 each half reads only its own file, and a lane exists when the exporting half's file offers it and the importing half's file accepts it. The rows say which side of that a lane is on and what the two files agreed.

- **`wire_name`** on every `tx`, `rx` and `services` row: the name the lane has between the halves, the name the exporter offers it under. Two halves' rows are one lane when their `kind`, `wire_name` and part are equal: join them on that, never on a local name. A `tx` row keeps `topic`, the source's name in this world, and has no `dest` (the exporter does not know the importer's name). An `rx` row keeps `dest`, its name in this world. A serving `services` row has `service` and `wire_name` and no `exposed_as`; a calling row keeps `exposed_as`, its name in this world, and `source`, which equals `wire_name`.
- **A `type_hash_refused` row** names its lane by the wire name in `topic`, on both halves and under an import namespace too, with `part` on a service part and `action` (the action's wire name) on an action's part. A part that is refused because a sibling part is refused names that sibling in `field` as `<wire name>|<part>` (the part empty for a topic part) and in `remedy`. The one exception is a tf mode part: both modes cross under `/tf` or `/tf_static`, so the importing half's row names the mode part by its name in this world.
- **`effective`** on a row whose lane has both halves' terms: the value in force of each term both files may state, with `digest`, the hash of the agreed terms that also names the lane's channel. For a topic: `max_bytes`, `max_hz`, `max_bytes_per_s`, `class`, `convert`, `queue_depth`, `protected` and `relay_durability` (whether the relay re-delivers the source's latched samples; the importer's own publisher latches by its `qos_out`, which the row reports as before). For a service: `max_request_bytes`, `max_response_bytes`, `timeout_s`, `max_inflight`, `class`, `convert`, `queue_depth` and `protected`.
- **`limited_by`**, per term of `effective`: `own` (this half's file set the value in force), `peer` (the peer's did), `both` (both stated it) or `none` (neither side caps it). A value that `limited_by: peer` holds below what this file states is the stricter-value rule at work: raise it in the peer's file, or keep it. `airlock doctor` and `check --peer` call such a value `pair.narrowed`; when the narrowed value is in the protected world's file, it is a ceiling set above the operating value on purpose (a robot's base file), and the note says so and names no fix.
- **`peer_terms`**: what the peer stated for each term, marked `peer_asserted: true`; a numeric term is `{stated, value}`, and for a topic the peer's `bulk_threshold_bytes`, `bulk_max_bytes_per_s` and `bulk_type` (whether its bulk type list holds the lane's type). It shows a ceiling the peer's file sets before a change hits it.
- **`unmatched_s`** on a topic row that reads `offered` or `not_offered`: the connected seconds it has done so. Doctor reports a protected `import` entry that has read `not_offered` for more than 30 s as the note `lane.protected_unmatched`; it never changes the health, since a lane the other file leaves out is how an owner switches a built-in off.
- **`state: offered`** on every serving `services` row whose caller side has stated no terms in this session (a reconnect clears them, so an armed lane reads `offered` until they cross again); the key is absent once the peer's terms arrived and on every calling row. A pinned such row also reads `armed_wait: peer_terms`, `channel: advertised`, `pinned: true`: the lane arms when the peer's file accepts it. That is no fault and never `pinned_unarmed`, which is the calling side's.
- **`standing: true`** on the serving `services` row of an exact `export` entry whose server does not run yet (engine 1.33.0, the service form of a standing topic's `tx` row). An exact action has one such row per service part, each with `action` and `action_type`. The row has `service`, `wire_name`, `type`, `pinned`, `carrier` (kind `exact`), the entry's caps, the terms fields, `active: false`, `thread: null` and `channel: advertised`, and no counters, since no lane, client or channel exists. It reads `state: offered` until the peer's terms arrive and `state: no_source` after that. An importer of engine 1.33.0 states a service's terms only once an offer with a server has arrived, so between two 1.33.0 halves a standing row reads `offered` (and `armed_wait: peer_terms` when pinned), whether or not the peer's file imports it. `ros2 airlock lanes` and `airlock api` read such a row by one rule. The lane is not accepted (`accepted: false` in `lanes`, as `offers.accepted` and the catalog count it), since the exporter holds no terms of the importer's. Its state and reason come from the importer's file: a name the file imports, by an exact entry or by a glob that matches, reads `no_source` (it waits for its server); one the file's excludes hold reads `declined`; one it does not import reads `offered` with `not_accepted`. When the importer's file is not read here, the state is `offered`, the reason is null, and `lanes` adds a note that says the importer's answer is unknown. A pinned one the peer has not accepted also reads `armed_wait: peer_terms`, as above. Once the server appears the row is replaced by the discovered server's row, without `standing`. A tool that asks whether a server was discovered checks that `standing` is absent, not only that the row exists.
- **`deadman_kept: true`** on an `rx` row that reads `not_offered` while its entry's `deadman` keeps its publisher: once a sample was admitted in this run, the deadman outlives the lane, so the neutral command still goes out when the offer is withdrawn.
- **`offers`** at the top level, the exporter's count of what it offers: `exact` (its exact entries: topics, services and actions, an action counted once and its parts not counted apart), `standing` (those of them with no source yet; an action while one of its service parts has no server), `by_glob` (glob matches offered), `accepted` (offers the peer accepted; an action once the peer accepted its three service parts) and `dropped` (glob matches past `export.max_offers`). `by_glob` and `dropped` count topic glob matches only. The importer's `catalog.entries` counts each part of an action as an entry, so it reads four more per exact action than `exact` does. A glob match nobody accepted has no `tx` row; it is counted here and listed in the importer's catalog.
- **`catalog`** at the top level, the importer's offer catalog: `entries`, `truncated` (more offers arrived than `import.max_offers`), `complete` (false from a connect until the exporter's first round of offers has ended), `round_s` (how often the exporter re-announces an offer nobody accepted) and `seq`, a counter that moves when an entry is added, dropped, lapsed or changes terms, and never goes back. A reader that polls the status asks the host socket's `offers` again only when `seq` moves.
- **`control`** gains `stale_activations` (an ask or a terms frame for a name this file can produce and does not offer now, or that its previous file could for 35 s after its own reload: answered, never a violation), `terms_missing`, `terms_stale`, `terms_mismatch` and `terms_dropped` (the exporter's answers to asks without agreed terms), `offers_dropped`, `offers_lapsed` (catalog entries the exporter stopped renewing), `offers_unaccepted` (offers the peer accepted and then stopped accepting) and `offer_round_s`.
- **`peer`** gains `config_epoch` (the epoch the peer announced, as the peer states it, compared with nothing), `refused_key` (`ipc.listener` or `max_lanes` for a `rendezvous` refusal) and `peer_info_ignored` (a later PEER_INFO that tried to change a key judged at session start). `peer_world_protected` is the peer's own statement.
- **`metrics_bind`**: this half's `world.metrics.bind` and `untrusted_toward_protected_peer`, true when the bind is off loopback without `allow_untrusted_bind` while a connected peer states a protected world (doctor's `pair.metrics_untrusted_bind`).
- **`include_dir.fragments[]`** gains `state` (`merged` or `skipped`) and, for a skipped fragment, `refused` with `reason` (`parse`, `invalid`, `redeclares`, `merged`, `file` or `directory`) and `detail`, the loader's message. `include_dir.refused` counts them. A skipped fragment changes no health verdict; a consumer that writes fragments reads this after every start and every apply.
- **`config_epoch`** is the hash of this half's own file and its fragments. It moves when this half accepts a reload that changed them, a fragment-only change included, and on nothing the peer does.

The `capabilities` list gains `per_host_config` (one file a half, config schema 12), `offers` (the `catalog` block, and the host socket's `offers` operation where `api_socket` is listed) and `standing_offers` (every exact `export` entry is offered whether its source exists or not).

The lane refusal reasons gain `type_mismatch` (the two files name different types: on the row's `reason_code` and in the catalog entry's `refused`), and the violation kinds gain `terms` (a `LANE_TERMS` frame with a field out of range). The violation kind `reload_request` stays and counts a RELOAD_REQUEST frame a 1.32.0 peer would send; a 1.33.0 half sends none.

The tf pipeline (1.30.0, `docs/user/namespace-a-robot.md`). A source half's `/tf` and `/tf_static` rows of a direction that sets `tf.frames` or `tf.frame_max_hz` carry `tf_filter`: `frames` (the listed frames), `frame_max_hz`, `filtered` (transforms the frame filter dropped), `filtered_msgs` (messages filtered to nothing, never sent), `rate_dropped` (transforms the per-frame cap dropped), `unparsed` (messages the filter could not read, dropped), and with `frames` also `forwarded` (the kept frames whose transforms cross, the robot's own names, at most 64) with `forwarded_total`, `map_frames` (frames the parent map holds, at most 1024), `unlearned` (frames refused past that bound, forwarded only when listed) and, 30 s after the lanes first carried, `unseen` (listed frames no transform named; doctor `tf.frame_unseen`). A destination row whose frames the half rewrites (`rewrite: true`) carries `frame_prefix` (the prefix written) and `frames_renamed` (frame names its map changed); with `tf.frame_rename` also `rename_collision` (keys whose new name a frame of the robot already crosses under; doctor `tf.rename_collision`) and, 30 s after the rewritten lanes first carried, `rename_unseen` (keys no frame met; doctor `tf.rename_unseen`). None of them changes the health. The `capabilities` list holds `tf_frames` and `tf_rename` from 1.30.0 on.

A `tx` row's `dropped_take` counts takes from the source reader that failed with an error, and loans given back while the half unwound an error; a take that finds the reader empty is never one. An executor can wake for a sample that the previous wake's drain already took, or that a second executor thread took first, and since engine 1.30.0 that wake counts nothing. Up to 1.29.1 it counted one `dropped_take` each, about 2 to 5 % of `forwarded` on a loaded robot while the far side received every sample, so a `dropped_take` rate that falls after an upgrade to 1.30.0 is the fix, not a change in the robot.

### Class, cap and delivery

Every topic lane has a class (1.25.0). `control` lanes are served first and may run at real-time priority, `bulk` lanes last and under a byte cap.

```yaml
# status: tx[].class
- control
- normal
- bulk
```

```yaml
# status: rx[].class
- control
- normal
- bulk
```

```yaml
# status: tx[].class_reason
- explicit
- tf
- protected
- service
- type
- max_bytes
- observed
- default
```

```yaml
# status: rx[].class_reason
- explicit
- tf
- protected
- service
- type
- max_bytes
- observed
- default
```

The executor that takes a `tx` lane (`exc` for control and normal, `exb` the bulk executor), and whether a sample is held under the cap:

```yaml
# status: tx[].executor
- exc
- exb
```

```yaml
# status: tx[].cap_held
- 0
- 1
```

Since 1.30.2 a `tx` row also says whether a frame waits for its `max_hz` window to end. A frame that arrives inside the window is held, not dropped; a newer one replaces it (the replaced frame counts `dropped_rate`), and once the source has been quiet for 100 ms the held frame is sent, 100 to 200 ms after the window's end, so the newest frame of a burst always crosses. A source that keeps publishing never waits for that: its next arrival after the window end is forwarded. The lane holds one frame at a time, for the rate or for the byte cap:

```yaml
# status: tx[].rate_held
- 0
- 1
```

The numeric fields beside them: `cap_bytes_per_s`, `cap_fill`, `dropped_cap`, `dropped_cap_bytes`, `class_moves` on `tx` rows; `cap_bytes_per_s`, `cap_bound_bytes_per_s`, `dropped_cap`, `cap_exceeded`, `class_moves`, `delivery_age_p50_us`, `delivery_age_p99_us`, `delivery_age_max_us`, `delivery_age_samples` and `max_gap_us` on `rx` rows. A service row always reads `class: control`.

Since 1.26.0 a window that carried no sample says so by itself: `delivery_age_p50_us`, `delivery_age_p99_us` and `delivery_age_max_us` read null when `delivery_age_samples` is 0, and `max_gap_us` reads null when the window closed no interval (no sample, or the lane's first publish ever: a gap counts in the window of its second publish). Before 1.26.0 they read 0, which looked like a perfect window. `delivery_age_samples` is always an integer and is the field to branch on; a row without it comes from an engine before 1.25.0. The `classes` summary's `delivery_age_p99_us` and `max_gap_us` read null when no `rx` lane of the class carried a sample in the window (or closed an interval, for the gap); its `lanes`, `forwarded` and `dropped_cap` stay integers. `/metrics` leaves out a lane's `airlock_rx_delivery_age_us` and `airlock_rx_delivery_age_max_us` series in such a window, and its `airlock_rx_max_gap_us` series when no interval closed; `airlock_rx_forwarded_total` tells an idle lane. See [bounded bulk lanes](bounded-bulk-lanes.md).

### Real-time pumps

An `rx` row's `rt` is the destination pump's real-time state (1.25.0):

```yaml
# status: rx[].rt
- fifo:<n> # it runs at SCHED_FIFO priority n
- refused # the call was refused; process.rt says why
- ineligible:max_bytes # a control lane above airlock.rt.max_frame_bytes
- null # no airlock.rt in the file, or not a control lane
```

Beside it: `rt_batch` (the frames one wake may take), `rt_run_max_us` (the longest CPU time one wake took), `rt_frames_max` (the most frames taken between two waits), `rt_wakes` and `events_dropped` (records the pump's event ring could not hold; its violations are still counted). The half-wide record is `process.rt` (`requested`, `applied`, `reason`, `eligible_threads`, `applied_threads`, `error`, `rtprio_limit`). `applied` is null when no eligible pump runs. `reason` (1.27.1) is `not_requested`, `no_eligible_pump` (asked for, with no running control pump to apply it to: no control lane into this world, or every one idle), `applied`, `refused:<errno>` (`refused:EPERM`) or `partial`. `airlock doctor` reports a refusal as `process.rt_refused` and the `no_eligible_pump` case as the information `process.rt_no_eligible_pump`. See [threads and pinning](threads-and-pinning.md).

### Services

```yaml
# status: services[].role
- server_side
- caller_side
```

```yaml
# status: services[].channel
- released
- arming
- armed
- releasing
- advertised
- activating
- active
- draining
- none
```

The caller side runs `released`, `arming`, `armed`, `releasing`; the serving side `advertised`, `activating`, `active`, `draining`, `released`; an `api.local.services` row reads `none` (1.26.0: it has no channel). A caller-side row carries `last_arm_error` and `last_arm_error_age_s` while the last arm failed; the next successful arm clears both (1.25.0).

Since 1.33.0 a service lane opens on the terms both halves state, and both roles' rows name the lane by `wire_name` (a serving row has no `exposed_as` any more; a calling row keeps it as the name in its world). Once the peer's terms arrived a row carries `peer_terms`, and once both crossed `effective` and `limited_by`: the lower request and response caps, `timeout_s` (seconds), `max_inflight` and `queue_depth`, with the side that set each. A serving row whose caller side has not stated its terms reads `state: offered` (offered, not accepted: the serving half cannot tell a decline from an acceptance still to come), and a pinned one also `armed_wait: peer_terms`. That is no arm failure and changes no health verdict: an entry the peer does not import stays that way. A calling row carries the serving side's last terms answer to its ask while it stands:

```yaml
# status: services[].state
- offered
- no_source
```

A serving row has `state` only while the lane is not accepted or has no server. `offered`: the caller side has stated no terms in this session. `no_source`: only on a `standing` row (an exact entry whose server does not run yet) whose caller side has stated its terms. A calling row has no `state`.

```yaml
# status: services[].terms_refusal
- terms_missing
- terms_stale
- terms_mismatch
```

`terms_missing` and `terms_stale` are transient (the next poll asks again); `terms_mismatch` names a defect, and the serving half logs both digests.

```yaml
# status: services[].client
- none
- cached
- live
```

```yaml
# status: services[].origin
- wall
- local
```

Since 1.26.0 every serving row says where its calls come from: `wall` for a service the wall carries, with `local_calls` and `local_synthesized` counting the host's calls of that name through the api socket beside the wire's own `calls` and `errors`; `local` for an `api.local.services` name, a row with no channel and no carrier whose `calls`, `replies`, `timeouts` and `errors` are the host's.

```yaml
# status: services[].carrier.kind
- exact
- glob
```

### Where a lane comes from

```yaml
# status: tx[].provenance
- base
- concern
- overlay
```

```yaml
# status: rx[].provenance
- base
- concern
- overlay
```

```yaml
# status: services[].provenance
- base
- concern
- overlay
```

### QoS

```yaml
# status: tx[].qos_in.reliability
- reliable
- best_effort
```

```yaml
# status: tx[].qos_in.durability
- volatile
- transient_local
```

```yaml
# status: rx[].qos_out.reliability
- reliable
- best_effort
```

```yaml
# status: rx[].qos_out.durability
- volatile
- transient_local
```

## Threads

Every engine thread is listed in `threads` with its role (1.25.0). The main thread keeps the binary's name `airlock_half` and reads role `main`; a library's thread reads `foreign`; an engine thread whose name breaks the scheme reads `off_scheme`, which doctor reports.

```yaml
# status: threads[].role
- main
- sig
- initwd
- ctrlio
- exc
- exb
- heal
- deadman
- cap
- rx
- sd
- ss
- rebuild
- metrics
- blackbox
- audit
- history
- api
- flap
- foreign
- off_scheme
```

```yaml
# status: threads[].class
- control
- normal
- bulk
- null
```

## The host request surface

A half whose world's config carries an `api:` block serves a local socket for host tooling (1.26.0) and reports it under `api`: the configured `socket`, whether the half holds it (`bound`, and `bind_error` when it does not), the connections, the requests by operation, every refusal by its code, the graph replies served and cut at the size cap, the sample and call outcomes, the `api.local` names with their purpose, the surface's own service clients, `instance` (the half's start, the reply header's `instance`), the last uid refused at connect with its age, and its thread. `capabilities` holds `api_socket` while the block is configured. A consumer takes the socket's path from the config, never from this file.

```yaml
# status: api.thread
- running
- stopped
```

`stopped` is the thread waiting for its restart (after 1 s, doubling to 60 s; `restarts` counts them); `airlock doctor` reports it as `api.thread_stopped`, a socket the half does not hold as `api.socket_unbindable`, a uid refused in the last 5 minutes as `api.refused_uid`.

Every admitted uid has its own token buckets (1.27.0): a request is charged to the uid of its connection, so a tool running as one uid that spends its budget is refused `rate` while another uid (root's watchdog, say) is still served. `api.uids[]` lists every uid holding buckets now, in uid order: `connections` it holds, `tokens` (what its `graph`, `samples` and `calls` buckets hold now), `refused_rate` (the requests each bucket refused since it was created) and `idle_s` (the seconds since its last connection closed, null while it holds one). A uid that holds no connection for `api.uid_idle_drop_s` seconds (60, `--constants`) is dropped and starts full again at its next request. `api.refused.rate` still counts every rate refusal of the half; `/metrics` carries `airlock_api_rate_refused_total{uid,op}`.

The `sample` operation (1.26.0) counts every outcome under `api.samples`: `served` (and `truncated`, those of them cut at the reply cap), then one counter per error code (`no_publisher`, `timeout`, `invalid`, `not_carried`, `not_allowed`, `type_unsupported`, `size`, `blind`, `internal`), and `retained` (1.26.1, below). A refusal before the operation runs (`scope`, `busy`, `rate`, `invalid_request`) counts under `api.refused`. Each `tx` row carries `samples`, the host's samples of that lane served, `sample_errors`, the ones that failed by code (a code that never happened is absent), and `last_sample_age_s`, the seconds since the last one was served (null when never; `airlock api` shows a lane read within the last status period as `host_read`); a sample of a lane this world carries out never demands it or moves its `forwarded`. Since 1.27.0 a lane delivered INTO the half's world is sampled too, by its destination name in that world (the namespace and the rename applied), through a reader of the surface on that name, so it sees what the world's nodes see, the half's own publication included; its `rx` row carries the same `samples`, `sample_errors` and `last_sample_age_s`. From 1.29.0 a fresh sample of such a lane, when it is lazy, is demand for its wait (it wakes an idle lane, which goes idle two polls after the sample's reader is gone), and a retained lane's standing reader is standing demand; the host's action status reader is no demand. The reply's `demand` (`sample` when the sample's reader was the lane's only demand) and `activated_s` (the seconds from the request to the lane's activation, null when it was already carrying) say whether the sample woke the lane, and a timeout of a lane whose activation never confirmed reads `the lane is lazy and idle: this sample asked for it and the source did not confirm within <wait> s` (code `timeout`). `airlock doctor` reports `api.type_unsupported` when a sample asked for a type this image cannot describe. `/metrics` carries `airlock_api_samples_total{topic,outcome}` per carried name.

The `call` operation (1.26.0) counts every outcome under `api.calls`: `served` (the server answered), `synthesized` (the surface made the reply up and says why), `duplicate` (a retry answered from the ledger, executing nothing), then one counter per error code (`not_served`, `not_allowed`, `invalid_request`, `size`, `blind`, `type_unsupported`, `internal`). A refusal before the operation runs (`scope`, `inflight`, `rate`) counts under `api.refused`. `api.last_synthesized` names the newest synthesized reply (its service, reason, age and the count so far); `airlock doctor` reports one in the last 5 minutes as `api.call_synthesized`. The reasons, fixed:

```yaml
# status: api.last_synthesized.reason
- timeout
- no_client
- busy
- teardown
- response_over_cap
- send_failed
```

`timeout` was sent and may have executed; `no_client` (no server matched the surface's client), `busy` (an `api.local.services` entry over its own `max_inflight`) and `send_failed` were never sent; `teardown` (the half stopping, or the name no longer callable after a reload) may or may not have been sent, and the reply's `forwarded` says which; `response_over_cap` executed. `/metrics` carries `airlock_api_calls_total{service,origin,outcome}` and `airlock_api_call_ms{service,p}` (p50 and p99 of the last 64 replies).

```yaml
# status: api.local[].kind
- service
- topic
```

```yaml
# status: api.clients[].origin
- wall
- local
- action
```

```yaml
# status: api.clients[].state
- live
- cached
```

A lane listed in `api.retain` (1.26.1) has a standing reader the half keeps for its life, and a sample of it answers from the newest message that reader took (the reply carries `retained: true`) unless the request asks `fresh: true`. `api.samples.retained` counts the answers served that way (each one is in `served` too), and `api.retained[]` lists every retained lane in the order the config names them: `matched` and `publishers` (the reader's matched publishers), `last_receipt_age_s` (the newest message's receipt, null before the first), `samples` (the answers served from it), `readers_created` (one per creation: the first, a publisher of another durability or reliability joining, a participant rebuild), `takes` (engine 1.29.1: the messages its standing readers took, cumulative; `last_receipt_age_s` is whole seconds, so only `takes` tells a row kept current from a stale one), and its state:

```yaml
# status: api.retained[].state
- waiting
- none
- held
- blind
```

`waiting` has no reader yet: no publisher of the lane is discovered, or its type is not known yet. `none` has a reader and no message yet; a sample then waits for the first up to its `wait_s` and answers `no_publisher` or `timeout` when none comes, never an older value. `held` holds the newest message. `blind` is a reader a participant rebuild tore down that is not back yet; a sample answers `blind`. From 1.28.0 `api.retain` may also name an `api.local.topics` name, whose row reads the same way.

The api thread is event-driven from engine 1.29.1: it wakes for a connection, an operation's descriptor, a retained lane's message, a reload, a participant rebuild, a graph change that concerns a retained name, or the earliest deadline it holds, and at least once a second. `api.turns` counts its wakes and `api.retain_graph_queries` the graph questions it asked for the retained lanes' publishers (one per retained name with a known type, asked only on such a graph change, a reload, a rebuild or the 5 s resync), both cumulative. On an idle half on Jazzy or Lyrical `turns` grows by about 60 a minute and `retain_graph_queries` by about 12 a minute per retained name (engine 1.29.0 turned about 600 times and asked about 600 times per name a minute). While a goal or a call is in flight the thread turns every 100 ms. A retained lane's messages are drained at most every 100 ms with no watch open, so a busy retained lane adds about 600 turns a minute; on Humble, whose message wake is lossy, and for any reader whose rmw offers no wake, the retained lanes are drained on a 100 ms tick that asks the graph nothing, so `turns` grows by about 600 a minute there whenever a retained lane has a reader.

A watch (1.28.0) is a connection that streams the updates of retained lanes. Once its first line is read it no longer counts under `connections` (nor `peak_connections`, nor `airlock_api_connections`): it holds one of `api.max_watchers` instead, so `connections` counts request connections only. `api.requests.watch` counts the watch requests, `api.refused.watchers` the ones refused because every watch slot was taken. `api.watchers[]` lists every open watch: the peer's `uid`, the `names` it watches, the `updates`, `coalesced` takes and `keepalives` it was sent, and `since_s`, how long it has been open. `api.watch` holds the counters:

- `open`, the watches open now, and `opened`, every watch opened since the half started;
- `refused`, the watches refused at open by code: `not_watchable` (a name not in `api.retain`), `watchers` (every slot taken), `scope` (an `api.local` name for a uid with the wall's scope only), `invalid_request`, `rate` and `internal`;
- `updates`, the update lines sent, and `coalesced`, the takes they did not carry; `keepalives`;
- `stalled`, the watches closed because their client stopped reading (bytes left unread for 3 x `api.watch.keepalive_s`, the kernel's count of them), each one written to the audit file `api_<world>.jsonl` with `kind: watch`;
- `closed`, how every watch ended: `eof` (the client closed it), `stalled`, `size` (the client sent more than `api.max_request_bytes` without a newline, or more than 64 lines, or `api.max_request_bytes` of them, on the watch), `teardown` (the half stopped, or its `api:` block went) and `reload` (a reload took a watched name out of `api.retain`);
- `discarded_lines`, the request lines clients sent on an open watch, which the half reads and ignores;
- `last_stalled`, the newest stall (its `uid`, `names`, `age_s` and `count`), null when there was none; `airlock doctor` reports one in the last 5 minutes as `api.watch_stalled`.

`/metrics` carries `airlock_api_watchers` (the open watches) and `airlock_api_watch_updates_total{name}`, and `airlock_api_requests_total` an `op="watch"` series. The history ring records an `api_watch` event when a watch opens and when it closes, coalesced per uid per minute.

A host goal (1.28.0) is a connection whose first line is an `action_goal`: like a watch it leaves `connections` once that line is read and holds one of `api.max_goals` instead (`api.refused.goals` counts the goals refused because every slot was taken; `api.refused.goal_busy` the goals refused because their action already had one). `api.requests.action_goal` and `api.requests.action_cancel` count the requests. `api.actions[]` lists every action of `api.actions`, in its order: its `type`, `origin` (`wall` or `local`), `state` (`idle`; `active`, a host goal holds the action's one slot; `canceling`, the half asked its cancel; `recovering`, a goal a killed run left open is being cancelled at this start and no new goal is accepted until that is done), the active goal's `goal_id` and `owner_uid` (null when idle), and `goals`, every goal by outcome: `succeeded`, `aborted`, `canceled`, `timeout` (its `max_duration_s` ran out and the half cancelled it), `lost` (no server, or no status of it, for `lost_after_s`; or the server did not answer the goal or its cancel), `rejected`, `canceled_on_disconnect` (its client went and the cancel that caused ended it), `canceled_at_start`, `cancel_failed` (a cancel answered `rejected` or `unknown_goal`, or not answered within `timeout_s`; the goal stays tracked), and `send_failed` (a stopping half cancels its goals and leaves their audit trail open for the next start, so no outcome is counted for them). `api.goals` holds the counters:

- `open`, the goal streams open now, and `opened`, every goal the half went on to send since it started;
- `refused`, the goals refused at open by code: `goal_busy`, `not_allowed` (an unlisted action, a uid the entry does not admit, a fixed goal or a goal constraint), `invalid_request`, `rate`, `blind`, `type_unsupported` and `internal`;
- `duplicates`, the retried request ids answered with their first goal;
- `cancels`, the cancel requests the half sent (on a disconnect, a timeout, a host cancel, a stop, a rebuild, a start);
- `last_cancel_failed`, the newest cancel that failed (its `action`, `goal_id`, `reason` `rejected`, `unknown_goal`, `unanswered` or `no_server`, `age_s` and `count`), null when none did; `airlock doctor` reports one in the last 5 minutes as `api.action_cancel_failed`;
- `last_lost`, the newest goal lost (its `action`, `goal_id`, `cause`, `age_s` and `count`); `airlock doctor` reports one in the last 5 minutes as `api.action_lost`.

```yaml
# status: api.actions[].origin
- wall
- local
```

```yaml
# status: api.actions[].state
- idle
- active
- canceling
- recovering
```

```yaml
# status: api.goals.last_cancel_failed.reason
- rejected
- unknown_goal
- unanswered
- no_server
```

`api.clients[]` lists the half's client of each action's `_action/cancel_goal` with `origin: action`. Every goal writes to the audit file `api_<world>.jsonl` with `kind: action` (the call lines carry `kind: call` since 1.28.0): `goal_sent` before the goal leaves, `accepted`, `cancel_sent` with its reason, `cancel_response` with the server's return code, and `terminal` with the outcome; a half reads the file at its start and cancels every goal it shows sent and not ended. `/metrics` carries `airlock_api_action_active{action}` (1 while a host goal holds the action) and `airlock_api_action_goals_total{action,outcome}`, and `airlock_api_requests_total` the `op="action_goal"` and `op="action_cancel"` series. The history ring records an `api_action` event when a goal opens, is refused or ends, coalesced per action per minute.

## Adapters and readiness (engine 1.29.0)

A half with an `api:` block also writes two top-level lists. `extensions[]` has one row for every adapter its `api.adapters` declares and for every undeclared name a request stated in its `adapter` field (at most 16 of those). A row carries the name, the uid, the contract the adapter's newest request stated (`contract`, beside `contract_served`), the age of its last sign of life (`last_seen_s`: 0 while one of its connections is open, null if it never came), its requests and open connections, and its calls and goals by outcome. A sign of life is an open connection or a request, so an adapter that holds a watch open and asks rarely stays alive. An adapter that never came, or one that stopped, is a doctor warning and never changes the half's health.

```yaml
# status: extensions[].kind
- adapter
```

```yaml
# status: extensions[].state
- connected          # a connection bound to the name is open now
- idle               # it came this run and has no connection open now
- absent             # it never came this run
- contract_mismatch  # its newest request stated a host contract this half does not serve (refused `version`)
- uid_mismatch       # its newest request came from another uid than the declared one (refused `not_allowed`, audited)
```

Doctor reads the rows: `extension.absent` (WARN) names a declared adapter that never came, or whose name came from the wrong uid, with its purpose; `extension.stale` (WARN) one that has been `idle` for its `stale_s` (default 60); `extension.contract` (WARN) one whose newest request stated another contract, with both numbers; `api.adapter_unexpected` (INFO) a name nobody declared. The audit file `api_<world>.jsonl` names the adapter of every call, goal and stalled watch in `peer.adapter`, and a refused request from the wrong uid as a `kind: adapter` line.

`readiness[]` has one row per item of the readiness profile `api.readiness` names, empty without one. The half evaluates the profile at every status write from what it already holds: its own graph, its lane rows and the rates it measures on the lanes it carries or retains. It creates no reader and no demand, and the result gates nothing.

```yaml
# status: readiness[].kind
- topic
- service
- action
```

```yaml
# status: readiness[].state
- ok
- missing     # not in the graph, no publisher or server, or a carried lane reads no_source
- untyped     # present under another type
- slow        # a min_hz item measured below its rate
- idle        # a min_hz item on a carried lazy lane nobody demands: no rate to measure
- unmeasured  # a min_hz item on a name the half neither carries nor retains, no rate window yet, or over 10 Hz on a name only retained
```

Doctor warns `readiness.<profile>.<item>` for every row that is not `ok`, with the item's purpose and the `detail`. A profile that does not parse never takes the half down: the half runs without one (at start) or keeps the one it was running (on a reload), `readiness_error` says why, and doctor warns `readiness.profile_invalid`.

## The monitor block

`monitor` (1.29.0, `monitor_schema: 1`) gathers what a resource monitor plots into one object, so a monitor reads one block instead of walking the rows. It is a roll-up of the same status write: every figure is taken from a value the write serialises elsewhere in the file, the block is written last, and nothing of it runs on a lane's path. `/metrics` carries none of it (the rates are derivable there from the counters), and the history ring is unchanged. The block is additive under status schema 3 and not required: a consumer that reads it checks `monitor_schema` and treats an absent block as a pre-1.29.0 half.

Clocks. `monitor.ts_ns` is the top-level `ts_ns`, the same CLOCK_MONOTONIC reading; `monitor.wall_ns` is CLOCK_REALTIME read beside it, for a series kept in wall time. A rate below is the growth of a cumulative counter between this write and the half's previous write, divided by the interval between their `ts_ns`, so it is a rate over about 5 s (a write after a participant rebuild comes sooner, and its interval is the measured one). Every rate is null on a half's first write, since there is nothing to subtract.

- `world`: the half's world, as at the top level.
- `health`: the top-level `health` object copied, `verdict` and `reason` when there is one. The block's `health.verdict` takes the same values:

```yaml
# status: monitor.health.verdict
- healthy
- degraded
- dysfunctional
- unchecked
```

- `cpu_s`, `rss_kib`, `max_rss_kib`: the top-level fields, the same readings: the process's user plus system CPU seconds since start (getrusage), its resident memory now (`/proc/self/statm`) and its peak (`ru_maxrss`), in KiB.
- `threads_cpu_s`: CPU seconds per thread role, cumulative: each thread's user plus system time from `/proc/self/task/<tid>/stat` at this write, summed over the threads of `threads` by their role, so every key is a role of that list (the roles are under Threads, above). A thread that has exited is no longer counted, so a role's figure can fall when a pump ends; a monitor that wants a role's rate takes the difference of two writes and ignores a negative one.
- `shm`: the top-level `shm` block's `effective_budget`, `standing_bytes`, `live_bytes` and `peak_bytes` under the names `budget`, `standing`, `live` and `peak`, in bytes; `peak` is a cumulative maximum since start.
- `lanes`: `total` is the top-level `lanes.count` (topic lanes, service lanes and action parts); `active` counts the `tx` and `rx` rows whose state is `flowing` or `activating`; `unmet_demand` counts the `tx` and `rx` rows carrying reason `demanded_silent` (a lane someone demands whose source has sent nothing for 10 s).
- `rate_per_s`: per second between the two writes, summed over the `tx` and `rx` rows: `forwarded` frames, `bytes` (the rows' `bytes_forwarded`), and `dropped`, one rate per drop counter of the rows under the row's own name (`dropped_rate`, `dropped_size`, `dropped_loan`, `dropped_self`, `dropped_take`, `dropped_convert`, `send_failed`, `ingress_lost`, `dropped_cap`, `publish_failed`, `evicted`, `dropped_malformed`, `dropped_rewrite`, `dropped_invalid`, `dropped_nonfinite`; a name both a `tx` and an `rx` row carry is summed). `trailing_trimmed` is not there: it counts the trimmed bytes of a frame that was delivered, not a drop. `dropped_rate` is the count the min-period limiter dropped, so its rate is drops per second. A row first seen in this write, or whose counter went down (an entry recreated), counts from its next write, so a glob lane that appears or a reload cannot bend the sum. A frame that crosses the wall counts once on each half (in the source half's `tx` row and in the destination half's `rx` row), so a monitor that adds both halves' `forwarded` rates counts every frame twice.
- `worst`: the largest figure over the `rx` rows, each as `{value, lane}` with the row's `dest` (on a tie, one of them: the first offered), both null when no row has the figure:
  - `delivery_age_p99_us`: the rows' `delivery_age_p99_us`, the producer's take-complete stamp to the return of the destination publish, over the last closed 5 s window.
  - `bridge_latency_p99_us`: the rows' `peer_report.latency_p99_us`, the time from the frame's stamp on the source half to its handoff before the publish on this one, over the last window. Both halves read one host's CLOCK_MONOTONIC, so the difference needs no clock between worlds. It is not delivery age (it stops before the publish) and not end to end (it starts at the source half's take, not at the publisher).
  - `max_gap_us`: the rows' `max_gap_us`, the largest interval between two consecutive publishes in the last window.
  - `rt_run_max_us`: the rows' `rt_run_max_us`, the longest run of a pump per wake, cumulative per pump and reset when the lane reactivates (a new pump); a row whose pump has not woken has none.
- `api`: null when the half's world configures no `api:` block. Otherwise `requests_per_s` is the growth of `api.requests` per operation (`graph`, `sample`, `call`, `watch`, `action_goal`, `action_cancel`) per second between the two writes, and `watchers` the number of `api.watchers` rows, the watch streams open at this write.

## The rest of the file

Two booleans at the top level say which worlds are protected: `world_protected` is this half's own file's `world.protected` (a file without the key reads `true`), and `peer_world_protected` is what the peer stated about its world at session start (from 1.33.0; before, both came from the one shared file).

The peer refusal that stopped a session:

```yaml
# status: peer.refused
- proto_minor
- transport_pin
- config_schema
- rendezvous
- peer_world
- null
```

The inventory lists every topic and service the half's node sees in its world, its own included. Since 1.29.0 the half and its cross-check probe start without parameter services and without a `/parameter_events` publisher, so `inventory.services` carries no `/airlock_<world>/*parameters*` rows any more; the fields are unchanged.

The inventory's view of each topic in the world:

```yaml
# status: inventory.topics[].bridged
- none
- advertised
- activating
- flowing
- no_source
- degraded
- stalled
- unverified
- expired
```

Entries with an `expires` time:

```yaml
# status: expiring[].kind
- topic
- service
- action
```

```yaml
# status: expiring[].state
- live
- expires_clock_unsynced
- expires_clock_suspect
- expired
```

The ledger `learn` reads, and the directories the half writes:

```yaml
# status: ledger.trust
- unverified
- live
- frozen
```

```yaml
# status: dirs[].role
- ipc
- status
- forensics
```

`status` is where this half writes `status_<world>.json`: its world's `status_dir` when the config sets one (1.26.0), else `ipc.dir` (then its warnings are listed once, under `ipc`). `forensics` is the world's `forensics_dir` when set, else `forensics.dir`: the audit rings, the black box, the violation ring and the api audit file land there, and the history ring too when the world sets `forensics_dir` (else it stays in `ipc.dir`). A reader takes a half's status path from the config's `status_dir`, never from the other half's status.

`instance` (engine 1.30.0) names this run of the half: its start on the wall clock in nanoseconds, minted once per process. Every reply on the half's host socket carries the same `instance`, so a status file and a reply can be matched, and a new number means the half restarted. Judge a status file's freshness by `ts_ns` and `instance`, not by its mtime.

```yaml
# status: run
- running
- stopped
```

1.33.0 (status schema 4): an exporter's offer the peer has not accepted reads `offered`, and an importer's entry its peer does not offer now reads `not_offered` (`no_source` when the peer offers it by an exact entry whose source does not exist yet). A fragment of `include_dir` is `merged` or `skipped`; a skipped one names why:

```yaml
# status: include_dir.fragments[].state
- merged
- skipped
```

```yaml
# status: include_dir.fragments[].refused.reason
- parse
- invalid
- redeclares
- merged
- file
- directory
```

```yaml
# status: peer.refused_key
- ipc.listener
- max_lanes
- null
```

`run` (engine 1.31.0) and `pid` say whether the run the file describes is still alive. `pid` (since 1.22.0) is the half's process id in its own pid namespace (inside a container that is the container's number, often 1). `run` reads `running` in every periodic write and `stopped` once the half stopped in order (SIGTERM, SIGINT, the supervisor's stop, an exit after its rebuild budget, a secured Cyclone DDS half ending itself before its window ends, a half whose heal thread is stuck): the last write stays, with `run` turned to `stopped`, `security.state` turned from `secured` to `stopped` (a stopped half secures nothing), and `stop_reason` beside it, the id of the reason the half ended itself or null for any other stop. The ids: `security.expired` (exit 2, a secured Cyclone DDS half 5 s before its own window ends) and `recovery.heal_wedged` (engine 1.31.0, exit 1, Fast DDS and Cyclone DDS halves only: the thread that runs the self-check and the rebuilds sat inside one call into the middleware past its bound, 120 s by default and never below 30 s, counted only while the process runs, so a paused or frozen half is not ended by it; the restart is the cure). A half that is killed or aborts runs no code on the way out, so its file keeps `running` and stops changing.

`control.demand_lapsed` (engine 1.31.0) counts the lanes this half stopped carrying because the half on the other side that asked for them is gone. A lane carries only while the other half connected now asks for it: when the control session that asked ends (that half was stopped, crashed or restarted), the half connected next has 10 s to ask again, and with no half connected the same 10 s runs out. The history ring records each one as `demand_lapsed` with `asked_in_session`, `live_session` and `peer` (`alive` or `gone`), and the log says which lane stopped. A count that grows after the other half restarted is normal; a count that grows while both halves run means their control connection broke for more than 10 s. A half that starts deletes its previous run's file first and writes its own about a second after its participant is up, then every 5 s; so after a start that refuses there is a refusal file and no status file, and after a start that fails in another way there is neither.

A reader's rule. A status file describes a live half only when all of these hold:

1. The file exists and `run` is `running`. A file with no `run` field, written by an engine before 1.31.0, is judged by the next rule alone.
2. `ts_ns` is at most 15 s behind the reader's own CLOCK_MONOTONIC (`time.monotonic_ns()` in Python), read on the same host: the half writes every 5 s, so 15 s is three missed writes. CLOCK_MONOTONIC is the host's clock in every container, so a reader outside the half's container can compare it. Where the reader is on another host, use `monitor.wall_ns` against the wall clock instead and allow for the clocks' offset.
3. Where the reader shares the half's pid namespace, `pid` is alive.

Otherwise the file is the last word of a run that ended, and the supervisor's unit state and `refusal_<world>.json` say what happened. A status that fails the rule reports nothing about the half now: never print its `security.state` or its health as the half's.

## Security (engine 1.31.0)

Every status carries a `security` block (`docs/2026-11-14-SPEC-1.30.0.md` A4). `assert` is the world's `security` key (`required`, `off`, or `any` when the key is absent). `state` is `secured` (security configured and enforced, the participant created), `unverified` (configured, strategy not `Enforce`: the RMW may have fallen back to an open participant) or `unsecured`; `stopped` only in the last write of a run that stopped in order whose state read `secured` (engine 1.31.0: a stopped half secures nothing). On a secured half `mechanism` (`dds-security`, `zenoh-tls`), `identity_scope` (`participant`, `link`), `vendor` (the RMW every DDS peer of the world must run), `strategy`, `enclave` (the name, never a path), `subject`, `ca_fingerprint` (64 lower-case hex digits, equal to a bundle's `AIRLOCK_CA_FINGERPRINT`), `ca_id` (the CA's owner mark), `cert_not_after` and `permissions_not_after` (RFC 3339 UTC to the second), `crl`, `rendered_at`, `window_passed`, `grant_sha256` (the grant the running participant was created under: a sealed value that differs means restart this half), `router_endpoint` (on a zenoh world, the robot router's endpoint the session dials, `tls/localhost:<port>`; null on DDS), `netns` (this half's network namespace, `net:[<inode>]` from `/proc/self/ns/net`, on every half: doctor connects to `router_endpoint` only from the same namespace and otherwise prints `security.router_not_judged`), `subjects_known`, `peers_earliest_not_after` and `peers_expiring_soon` (enrolled peers ending within 14 days, re-read from `subjects.json` on SIGHUP). They are null on an unsecured half and wherever no airlock manifest supplies them. `failed` lists the start-refusal ids this half's last judgement failed: findings under `any`, and under `required` only after a suppressed rebuild or a passed window. `capabilities` holds `security`. `/metrics` carries `airlock_security_state` (0 unsecured, 1 unverified, 2 secured) and the two windows' ends.

```yaml
# status: discovery.rebuild_suppressed_by
- cross_check
- security
```

```yaml
# status: security.assert
- required
- "off"
- any
```

```yaml
# status: security.state
- secured
- unverified
- unsecured
- stopped
```

```yaml
# status: security.mechanism
- dds-security
- zenoh-tls
- null
```

```yaml
# status: security.identity_scope
- participant
- link
- null
```

A secured world that reads `empty` adds a second sentence to `health.reason`: peers without a certificate from the CA, on another DDS vendor, or enrolled before the CA was re-created are invisible there. When a running half's own window passes it keeps its participant and its lanes, stops the cross-check probe and the rebuild ladder (`discovery.rebuild_suppressed_by: security`), adds a sentence to `health.reason` (code `security.window_passed` when nothing else is wrong), and its next start refuses with `security.expired`. A secured Cyclone DDS half does not reach that state: it stops itself 5 s before its window ends, its last status `run: stopped` with `stop_reason` `security.expired`, the refusal file `security.expired` and exit 2, because Cyclone DDS would otherwise abort it at that moment. A reload that changes a world's `security` is refused in place by that world's own half (`reload refused: reload.security_start_only: ...`, and `last_reload_refusal` `{id, text, t}` in its status) and applied by the other half: restart that half and SIGHUP the other.

## The inbound audit ring (engine 1.31.0)

A half whose file has an `export.audit` block has an audit ring, `audit_<world>-to-<peer>.jsonl` (and its older half `.jsonl.1`, the two together within `ring_bytes`), written by that half into its forensics directory. The ring is the sending half's: what enters the robot is audited by the application half, from the application file. One JSON object per line; the format and the event ids are `schema/audit_record.schema.json`. The ring holds five record classes (`c`):

- `allowed`: a message the half admitted on an allowlisted topic, with the `topic`, the sender's `gid` and its `bytes`.
- `denied_discovery`: a publisher on a name the allowlist does not carry, once per endpoint, with its `topic`, `type`, `node` and `gid`.
- `overcap`: messages dropped over a size or rate cap, at most once a second per topic and cap, with the `cap` and the cumulative `count`.
- `call`: a request of a bridged service that a caller in this half's world sent, with the `service` as the caller named it, its `type` and the caller's `gid`.
- `goal`: a send-goal request (`op: send`) or a cancel request (`op: cancel`) of a bridged action that a client in this half's world sent, with the `action`, its `type`, the `gid` and the `goal_id`. A result request and feedback write nothing.

`call` and `goal` records are written by the half of the caller's world, so they need `export.audit` in the caller's world's file, whichever file serves the service or the action. On a robot whose services callable from the network are exported by the embedded file and whose application file has `export.audit` (the UGV OS layout, under its world names), the application half records every network caller's call and goal in `audit_application-to-embedded.jsonl`. A call or a goal sent through the host socket is not in the ring: it is a line of `api_<world>.jsonl` (`kind: call`, `kind: action`), with the caller's uid, pid and request id. The ring answers "what did a peer on the network send through the airlock", the api file "what did a program on this computer ask the half to do".

Every record carries the six fields IEC 62443-4-2 CR 2.8 asks for: the time `t` (wall clock, nanoseconds), the type `c`, the source (`gid`, with `subject` and `subject_source` where the half can name the sender; an `overcap` record counts drops from every sender of a topic, so its source is the half itself, `src: airlock_<world>`), the category `cat`, the event id `ev` and the result `res` (`allowed`, `refused`, or `unknown` for the one case below). The categories in use are `access_control` (an endpoint the allowlist refused), `request_errors` (a message, call or goal the half refused for its own bounds) and `control_system_events` (a message, call or goal the half admitted and forwarded). `backup_and_restore`, `configuration_changes` and `audit_log_events` are reserved: no record uses them yet. These fields are on the inbound ring only; the api file, the history ring and the violation ring keep their own shape.

| `ev` | `c` | `res` | what happened |
| -- | -- | -- | -- |
| `topic.allowed` | allowed | allowed | the message was admitted and forwarded |
| `topic.denied_discovery` | denied_discovery | refused | a publisher on a denied name was seen |
| `topic.overcap.size`, `topic.overcap.rate` | overcap | refused | messages over `max_bytes`, or over `max_hz`, were dropped |
| `call.forwarded` | call | allowed | the request crossed to the server (the server's own answer, an error included, is not recorded) |
| `goal.send`, `goal.cancel` | goal | allowed | the goal or the cancel crossed to the action server |
| `call.refused.torn_down`, `goal.refused.torn_down` | call, goal | refused | the service was torn down (a reload, a stop) before the request crossed |
| `call.refused.definition`, `goal.refused.definition` | call, goal | refused | the two halves hold definitions that were refused |
| `call.refused.matching`, `goal.refused.matching` | call, goal | refused | the definitions were still being matched |
| `call.refused.serialize`, `goal.refused.serialize` | call, goal | refused | serializing or converting the request failed, or memory ran out |
| `call.refused.oversize`, `goal.refused.oversize` | call, goal | refused | the request was over `max_request_bytes` (an action's send-goal request: over 65536 bytes) |
| `call.refused.busy`, `goal.refused.busy` | call, goal | refused | `max_inflight` calls were already in flight |
| `call.refused.arm`, `goal.refused.arm` | call, goal | refused | the lane's channels could not be opened for it, or it expired before they were |
| `call.unknown`, `goal.unknown` | call, goal | unknown | the half failed while taking the request and told the caller it cannot say whether it crossed |

Every refused call or goal was answered by the half itself and did not reach the robot. A forwarded one may have been executed.

On a secured DDS application world a record can name the sender's certificate, in `subject` (the enrolled peer's subject, for example `CN=/airlock/application/peers/operator/op1`) and `subject_source` (`guid`). That needs `ROS_SECURITY_ENABLE=true`, strategy `Enforce`, a governance that `seal` found to admit no unauthenticated participant, to enforce join access control and to protect RTPS messages for the world's domain, and a start whose security judgement found nothing wrong (see the `security` block above). The rule is that a record never names the wrong peer: where the half cannot be sure, neither field is written. A record is named only when its GID is the sender's own authenticated GUID and begins with the GUID prefix of a peer listed in the enclave's `subjects.json`. That holds for a message on Fast DDS (its writer's GUID) and for a denied endpoint on either vendor (the GUID discovery reported). A message on Cyclone DDS never carries a subject: its GID is a per-process handle, and no reading of the graph can tell which writer sent a sample. A call or a goal never carries a subject on either vendor, since its request header's GUID is the caller's own claim. A record of an unsecured, a Permissive or a Zenoh world never carries either field. Every record of a ring whose half names senders carries `subject_rule` (`guid` on Fast DDS, `denied_only` on Cyclone DDS), even when it names nobody. The prefix is a lookup key into your own `subjects.json`, not a proof on its own (the handshake is), and every process that runs with one enclave shares its subject: the field names a certificate, not a person. A peer enrolled while the half runs is named from the half's next SIGHUP, which re-reads `subjects.json`. `ros2 airlock security resolve <ring> --subjects <subjects.json>` fills `subject` into a new file, `<ring stem>.resolved.jsonl`, and never rewrites the ring. It fills only records that carry `subject_rule`, so nothing an unsecured run wrote is ever named. Within those it fills Fast DDS messages and denied endpoints whose GID is a GUID, never a call, a goal or a Cyclone message.

A reload that changes `export.audit.ring_bytes` or the forensics directory replaces the ring: the half closes the old ring once calls point at the new one, and a call or goal still on its way to the old ring is written to the new one. The old ring writes nothing after it is closed.

On UGV OS the audit ring lives in memory and ends at a reboot, and the support bundle does not collect it: copy the ring off the robot while it runs if you need to keep it.

## When a half refuses to start (engine 1.30.0)

A half that refuses to start on its host exits 2 and prints one line on stderr, `airlock: refused: <id>: <text>`, where `<text>` is the wording of 1.29.1 and `<id>` is stable:

| Id | The half refuses because |
| -- | -- |
| `host.dev_shm` | the standing set (every exact entry at its caps) does not fit this host's `/dev/shm` |
| `dirs.ipc` | `ipc.dir` cannot be created, is owned by another uid, or others may read or write it |
| `dirs.permissions` | a world's own `status_dir` or `forensics_dir` is not private to the half |
| `dirs.forensics` | the shared `forensics.dir` an audit ring or the black box needs cannot be used |
| `api.socket_dir` | the api socket's directory is missing, a symlink, another uid's or writable by others, or a symlink sits at the socket path |
| `transport.foreign_owner` | iceoryx2 files of another uid sit under `ipc.dir` (printed beside the FATAL log line) |
| `iox2.pin_leftover` | iceoryx2 files of another engine release sit under `ipc.dir` while a half of the instance may be alive (printed beside the FATAL log line) |
| `iox2.registry` | the iceoryx2 node registry on this host is broken and this half may not, or could not, repair it (printed beside the FATAL log line) |
| `ipc.dir_in_use` | (1.31.0) a live half holds this `ipc.dir` directory: a half of this same world (`half_<world>.lock` held; the text names its pid, uid, host, world and start time, the start time telling apart two holders that are pid 1 in their containers), a half of a world that is not this pair's (another pair in the directory), or, for the listener, a live control-plane listener (`control.lock` held, or a listener on `control.sock` that holds no lock, named by its pid and uid, or by its uid alone when it runs in another pid namespace). One directory is one pair's: give each pair its own `ipc.dir`. A dead half's lock never refuses (the kernel drops it with its holder), and a holder still exiting gets 5 s to let go, so a restart is never refused. Only another holder refuses: a lock the half cannot take for any other reason (a file system without flock, for one) is logged as a WARN and the half starts. For a second half of this same world no refusal file is written, since the running half owns that directory's files for the world. `airlock doctor` names it as `ipc.dir_in_use` from a live lock of a world its config does not name, and from a half's refusal file |

From engine 1.31.0 a world's `security` assertion adds the ids of the secured mode (`docs/2026-11-14-SPEC-1.30.0.md` §3 U4), judged before the half's `rclcpp::init` in this order, the first failure printed: `security.rmw_unsupported` (`required` on an RMW with no secured mode), `security.required_unsecured` (no `ROS_SECURITY_ENABLE=true`, keystore or enclave override; on zenoh no `ZENOH_SESSION_CONFIG_URI`), `security.required_permissive` (the strategy is not `Enforce`), `security.enclave_missing`, `security.enclave_location` (the enclave lies under the config's directory tree, `ipc.dir`, `forensics.dir`, a status or forensics directory or `/etc/husarion`), `security.enclave_permissions` (the private key is another uid's or has group or other bits), `security.ca_key_present` (another private key in the keystore), `security.manifest_missing`, `security.manifest_invalid`, `security.manifest_mismatch` (a file changed since `seal`), `security.domain_mismatch`, `security.not_yet_valid` (exit **5**, the one a clock sync cures), `security.expired`, `security.rmw_refused` (the RMW refused the secured participant, beside the FATAL line) and, on an `off` world, `security.off_but_configured`. Every other one exits 2. `airlock_half --check --security --world <w> -c <file>`, run in the half's environment (its uid, its environment file, its mounts with the keystore read-only), judges the same without starting and lists every failed id in `refusals[]` of `--format json`, in that order, with exit 2. An `any` world never refuses by its own judgement.

Before it exits, the half writes `refusal_<world>.json` into its status directory (its world's `status_dir`, else `ipc.dir`), whole and by rename ([schema](https://raw.githubusercontent.com/husarion/ros2-airlock-release/main/schema/refusal.schema.json)):

```json
{"refusal_schema":1,"id":"host.dev_shm","text":"the standing set (every exact entry at its caps) needs ...","t":"2026-11-19T22:15:03Z","exit":2}
```

The file is not written when the refused directory is the status directory itself (`dirs.ipc` with no `status_dir`, or a refused `status_dir`); stderr and the exit code are then the only record. Every start whose file loads and names its world removes an earlier refusal file first, so a later start that fails another way (exit 1) leaves none behind, and the file's `exit` is the code the half exited with. A file that does not load is not a host refusal: it keeps `airlock: config invalid: <text>` with its exit code (1 for a semantic error, 2 for a schema or parse error), writes no file and, since it names no status directory, removes none either; compare the file's `t` with the time of the start when that matters, and `airlock check --format json` carries the load error. Key on the id, never on the text.

## The reload plan (plan schema 3)

`airlock_half --plan <candidate> --status <status_<world>.json>` prints what a reload of this half onto the candidate file would do, as one JSON document (`schema/plan.schema.json`, schema 3 from engine 1.33.0). It speaks for this half's file and fragments only: a flow that changes both files asks each half for its plan.

- `delivery` is a map with two keys, this half's world first and then its peer's, each `none`, `sighup` or `restart`. This half's key follows what changed in its file: `sighup` for its offers, acceptances, terms, annotations and namespaces, `restart` for a removed or changed `protected` entry, `world.protected`, `world.security`, `status_dir`, `forensics_dir` or the world's environment. The peer's key is `restart` when `ipc.dir`, `ipc.listener` or `max_lanes` changes, since both files must state the same values and are read at start, and `none` otherwise: one half's file never asks the other for a signal. A flow that changed both files gives each world the stronger of its own key and the other plan's peer key, in the order `none`, `sighup`, `restart`. A missing plan from a half whose file changed means "no plan", never `none`.
- `verdict` is `apply`, `unchanged` or `refused` (with `refusal`), and `running_epoch`, `next_epoch` and `epoch_changed` say whether this half's `config_epoch` will move. A reader waits for exactly the halves whose epoch moves, and a half has taken its change when its `config_epoch` equals `next_epoch`, or refused it when its `reload.rejects` rose.
- `added`, `removed`, `recreated` and `kept` list this half's entries, each with `side` (`export` or `import`), `wire_name`, `depends_on_peer` (true on every row of a schema 12 half: the lane exists only if the peer's file has the counterpart) and `counterpart`: `present`, `absent`, or `unknown` when the half is down, has no session, or its host socket does not admit the reader. `counts.added`, `kept`, `recreated` and `removed` count entries, not lanes. A kept lane whose agreed terms would change reads `changed: ["terms"]` and is re-created.
- `no_effect[]` holds the terms the candidate raises above the peer's stated value, as rows `{kind, wire_name, part, term, own, peer}`: a change the stricter-value rule will not let through. The key is present only when the half runs and has a session; with the half down it is absent, never an empty list, so that "nothing narrowed" and "not known" differ.
- `counts.shm_standing_bytes` and `counts.shm_budget_bytes` put this half's standing shared memory under its own stated ceilings against its own `ipc.shm_budget`.

A service row keeps `role`, `source`, `carrier`, `verdict` and `refusal`; it has `destination` on the calling half's plan (the local name) and not on the serving half's, which cannot know it; `wire_name` is on both.
