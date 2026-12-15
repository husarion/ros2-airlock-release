# Answer everyday questions with the toolbox

The toolbox answers the questions you ask a running wall: what is crossing right now, why a topic is not arriving, what a config change would do, what happened at 14:02, and how to start a new wall. Each tool reads the files the halves already write (status, ledger, history, config) and prints text, or JSON with `--format json`. Start with `trace` when a topic is missing:

```bash
source /opt/ros/jazzy/setup.bash
ros2 airlock trace /chatter
```

```text
trace /chatter (topic)
  ok  name        carried by an exact entry of embedded -> application (/etc/airlock/embedded.yaml)
  ok  entry       live
  ok  peer        both halves connected
  ok  source      1 publisher(s) in the embedded world
  FAIL demand      lazy, nothing subscribes

/chatter is lazy and nothing subscribes to /robot/chatter in the application world, so nothing crosses yet; it activates on the first subscriber of /robot/chatter
```

Every tool is both `ros2 airlock <tool>` and `ros2 run ros2_airlock airlock <tool>`. Like [learn](learn-your-allowlist.md), the tools find a half's file from a running `airlock_half` (or take `-c <file>`, once for each half's file where a tool reads both), and they must run as the halves' user, because `ipc.dir` is private to it: uid 10001 in the default image, root where the halves run `--user 0`. Inside a half's container that is `docker exec -it <container> bash -lc 'source /opt/ros/jazzy/setup.bash && ros2 airlock <tool>'`. To read copies of the files from another machine, pass `--status <world>=<file>` and `--ledger <world>=<file>`. A tool that needs something an older half does not write says which half lacks it.

## `trace`: why isn't my topic arriving?

`trace <name>` follows one topic or service across the wall hop by hop: the name and the entry that carries it, the peer session, the publishers in the source world, demand in the destination world, the lane on both halves, the destination's subscribers and any QoS mismatch they counted. It stops at the first hop that fails and ends with one sentence: what is wrong and what to change. The exit code is 0 when the name crosses and 1 otherwise. Common endings:

```text
/odometry/filtered (nav_msgs/msg/Odometry) is seen in the embedded world and no entry or glob carries it; add it: {topic: /odometry/filtered, type: nav_msgs/msg/Odometry} to embedded.yaml's export.topics and application.yaml's import.topics
```

```text
/odom is in neither world's ledger; closest: "/odometry/filtered" (nav_msgs/msg/Odometry); check the spelling, or start its publisher
```

```text
/chatter crosses, but it arrives in the application world as /robot/chatter; subscribe to (or call) /robot/chatter there
```

Other endings name an `exclude:` item that removes the name from a glob, a hidden or reserved name no glob matches, an entry that expired or waits for a synchronised clock, a refused lane and the rule it needs, a cap that is dropping and the key to raise. `trace` and `airlock doctor` print the same sentences, from the cause table the engine ships (`share/ros2_airlock/causes.yaml`). [Debug a silent topic](debug-a-silent-topic.md) explains each state in depth.

## Did you mean

When an exact entry has matched nothing for a while and the ledger holds a similar name, the tools say so. `ros2 airlock check --live -c application.yaml` lists these hints for every entry, `airlock doctor` prints them as information (they never change its verdict), and `trace` prints them on a name that is in neither world:

```text
  did you mean: /odometry/filtered (nav_msgs/msg/Odometry)
```

## `top`: what is crossing right now?

```bash
ros2 airlock top
```

```text
LANE                  DIR             CLASS   STATE           RATE         BW     FRAME   AGE P50   AGE P99      GAP  DROPS
/robot/chatter        embedded->application    normal  flowing         10.0    120 B/s      12 B     0.4ms     0.9ms    101ms  -

pair  embedded: healthy, cpu 0.5%, rss 36.9 MiB, epoch 848ef817f7665165 | application: healthy, cpu 0.3%, rss 26.6 MiB, epoch 848ef817f7665165
class application: control 0 lanes p99 - gap - capped 0, normal 1 lanes p99 0.9ms gap 101ms capped 0, bulk 0 lanes p99 - gap - capped 0
```

One row per lane: direction, class, state, rate and bandwidth from the counter deltas, the largest frame seen, the delivery age p50 and p99 (how old a sample is when the destination world sees it), the largest gap between two samples in the last 5 s, and drops by cause (`cap` is the bulk byte cap, see [Keep camera traffic away from tf](bounded-bulk-lanes.md)). The footer shows each half's health, CPU and memory, a line per half for each class, and, for a half whose config has an `api:` block, `api: N conn, samples S/s, calls C/min, refused R` (the host request socket's connections, request rates and refusals; see [Read and call the robot from the host](read-and-call-from-the-host.md)). Against a half older than 1.25.0 the age columns show its forwarding delay instead, marked `*`. It refreshes at the status cadence (5 s) until Ctrl-C. `--sort rate|bw|frame|drops|p50|p99|gap|class|state|lane` picks the order, `--class control|normal|bulk` shows one class, `--once` prints one snapshot and exits, and `--format json` prints one snapshot per line.

## `api`: what does this wall carry right now?

```bash
ros2 airlock api
```

```text
DIR           KIND     EXPOSED             SOURCE         TYPE                       CLASS    STATE       CHANNEL   RATE      CAPS                      CARRIED BY                   EVIDENCE
embedded->application  topic    /robot/chatter      /chatter       std_msgs/msg/String        normal   flowing     -         10 Hz     <= 4.0 KiB                exact (embedded.yaml)        both
embedded->application  service  /robot/hw/fan       /hw/fan        std_srvs/srv/Trigger       control  advertised  released  -         req 1.0 KiB, resp 4.0 KiB glob /hw/** (embedded.yaml)  both

complete | embedded->application: 2 items, 1 glob
```

One row per topic, service and action, sorted by direction and name: the name on both sides, the type, the lane's class, the lane state, the service channel (`released` until the first call, then `armed`), the rate, the caps and the entry that carries it, an exact one or a glob with its file. With a glob in the file the config no longer lists what is bridged, so this is the page to read. Since 1.26.0 the `host read` column marks a topic the host sampled through the half's socket within the last status period, and every `api.local` name of a half is a row of its own carried by `local`, with that half's evidence alone (`embedded->host`): the host can reach it, the wall never carries it. It is built only from the halves' status files and the running config: it starts no ROS participant and opens no socket. The status of a protected world's half is the authority (with both worlds protected, the half the lane writes into); a row that only the other half's status vouches for reads `unverified`, its evidence column carries a `*` and its names are printed in quotes. With no protected world no half outranks the other and nothing is marked.

`--format json` prints the document of `schema/api.schema.json` (schema 3 since 1.33.0: `pair.files[]` names each half's own file and the epoch its half runs, and every item carries its `wire_name`, its negotiated terms in `effective` with `limited_by` per term on the `exporter`, the `importer` or `both`, and for a lane that does not carry its `reason_code` and `remedy_code`; schema 2 of 1.32.0 added `directions[].destination_protected`, which says whether a direction writes into a protected world), the one the Cockpit's live API page relays. `--direction embedded->application` and `--kind topic|service|action` filter, `--all` also lists config entries that carry nothing right now (`unmatched`), and `--single-sample` reads once and prints no rates (by default it waits for the next status write, up to three intervals, and takes the rate from the counters). The exit code is 0 when the picture is complete, 3 when it is not: one half has written no status for 15 s or is missing (the other half's rows are printed with `evidence: <world>_only`, for example `embedded_only`), names were left out because a glob hit `max_lanes`, or rows were dropped as malformed. It is 2 when nothing can be read, when the file on disk is no longer the one the halves run (edit and reload first), or when a status file carries no lane carriers (an engine older than 1.24.0 wrote none; a supported pair always does). On 2 and 3 the JSON is still printed, with `complete: false` and the reasons in `problems[]`.

## `check --dry-run`: what would this change do?

Before you reload a changed config, ask the halves what they would do with it:

```bash
ros2 airlock check --dry-run next.yaml -c application.yaml
```

```text
dry run of next.yaml:
  [application] recreated destination embedded->application /robot/chatter (terms) [decided at activation: type_hash, shm_budget, peer_typesupport]
  [application] entry changed topic /chatter (max_hz)
  [application] kept      2 lane(s) unchanged
  [application] kept      1 service lane(s) unchanged (calls in flight survive)
offline check: passes (airlock: <merged>/next.yaml is valid (schema 12, epoch ac0ea854c03f6019, 1 fragments))
```

The half whose file `-c` names runs its own reload planner (`airlock_half --plan`) against the lanes it runs now, and a change of one half's file is planned by that half alone, since the other half never reads it, so the plan is the one the reload will carry out: lanes added, removed, re-created with the setting that changed, and kept; service lanes the same way, each by its own settings (since 1.24.0 an unchanged service keeps its calls in flight across a reload, and an exact entry that takes over a name a wildcard carries, with the same type and caps, keeps it too); the entries whose outcome is only known at activation (a type mismatch, the shared-memory budget, a type the other half cannot load); a protected lane the change would drop, which the reload refuses; and from engine 1.30.0, per half, how the change is delivered (`delivery: application sighup, embedded none`: SIGHUP, a restart of that half, or nothing, by the restart-vs-reload matrix). The plan's `no_effect[]` lists every limit the change raises above what the other file states, which the stricter value keeps from taking effect. `-c` names the running config (the default is the one a running half uses). `learn --apply` and `open` show the same plan before they act.

The planner matches the entries of the file the half read to the lanes it holds, so that file and its fragments must still hash to the half's epoch. Plan a next file before it replaces the live one. Once the live file has been written again (a renderer that writes it in place), `airlock_half --plan` exits 4 and names the remedy: pass `--running <a copy of the file the half read>`, a copy kept before the write. The copy must hash to the half's epoch too; without one no plan can be made until the half runs the new file. The same holds for the fragments: once a fragment in the live `include_dir` has been written, pass `--running-include-dir <a copy of the directory the half read>` beside `--running` (1.33.0), and the next file's own fragments with `--include-dir <dir>`. A manager that changes a fragment therefore copies the live file and directory, writes the candidate into a private directory, plans, and only then writes the live directory and signals the half:

```bash
cp -a /etc/airlock/embedded.yaml /run/plan/running.yaml
cp -a /etc/airlock/embedded.d /run/plan/running.d
cp -a /etc/airlock/embedded.d /run/plan/next.d      # then write the changed fragment here
airlock_half --plan /etc/airlock/embedded.yaml --include-dir /run/plan/next.d \
  --status /run/airlock/status_embedded.json --running /run/plan/running.yaml --running-include-dir /run/plan/running.d
```

## `check --peer`: what will the two files carry?

```bash
ros2 airlock check embedded.yaml --peer application.yaml
ros2 airlock check embedded.yaml --peer application.yaml --peer-catalog peer_catalog.json
airlock_half --check -c embedded.yaml --peer application.yaml --peer-catalog peer_catalog.json
```

`check --peer` reads both halves' files and prints every lane they make, with the limits in force, and every finding of the pair, such as an import that nothing offers or a limit the other file narrows. It exits 0 for a clean pair, 1 for an error and 3 for warnings. When the other half runs another ROS 2 release, add `--peer-catalog` with that image's `share/ros2_airlock/type_catalog.json` (`docker cp <container>:/opt/ros2_airlock/share/ros2_airlock/type_catalog.json peer_catalog.json`). Each lane then gets a `definition:` line: `same`, `converted` (the definitions differ and a rule in `type_map.d/` converts the type), `needs_rule` or `unknown` (neither image knows the type). A `needs_rule` lane is also a warning naming `ros2 airlock rules init`, so the exit is 3: the half would refuse that lane when it activates. From 1.33.0 `airlock_half --check` takes the same flags and prints the same lines, so a hook that calls the engine directly gets the tool's answer. With `--format json` each `pair.lanes[]` row carries `definition` and `pair.peer_catalog` names the catalog ([check plan contract](check-plan-contract.md)).

## `open`, `close`, `lanes` and `reload`

```bash
ros2 airlock open /camera/color/image_raw -c application.yaml --for 10m
ros2 airlock close /camera/color/image_raw -c application.yaml
ros2 airlock lanes -c embedded.yaml -c application.yaml
ros2 airlock reload --pair -c embedded.yaml -c application.yaml
```

`open` writes a one-entry fragment, `80-open-<name>.yaml`, with the `import` entry for a name the other half offers into the file's include directory, and reloads that half; it is permanent unless `--for` gives it an `expires` deadline (30 s to 24 h). The half closes an expired lane by itself, with no tool alive, and it stays closed across restarts. `close` removes the fragment now; `close --expired` removes every fragment whose entries have all ended. `open --pair <file A> <file B>` writes the `export` entry and the `import` entry in one step, for a name neither file has yet. An `open` into a protected world needs `--i-know`. `lanes` prints every lane of the pair with who offers it, who accepts it, the limits in force and why a lane is not carrying; `reload` signals one half, or both with `--pair`, and prints one line a half. [Open a lane and reload a pair](open-a-lane.md) and [See what crosses](see-what-crosses.md) have the details.

`open` and `close` need a file with `include_dir`, a half on 1.33.0, and a synchronised clock on the robot for `--for` ([Let the airlock learn your allowlist](learn-your-allowlist.md) explains the clock). A file without `include_dir` is treated as managed by something else, and both refuse and name its `managed_by:`.

## `history`: what happened at 14:02?

```bash
ros2 airlock history --since 14:00
```

```text
2026-09-27 19:22:23 [embedded] peer_connected lane="" count=1 peer_world="application" proto_minor=10
2026-09-27 19:23:02 [embedded] lane_state lane="/chatter" count=1 role="tx" from="advertised" to="flowing"
2026-09-27 19:23:16 [embedded] trial_added entry_kind="topic" direction="embedded->application" name="/odometry/filtered" deadline="2026-09-27T19:25:15Z"
2026-09-27 19:23:16 [embedded] reload_applied epoch="87730946423c4af5"
2026-09-27 19:23:25 [embedded] trial_confirmed entry_kind="topic" direction="embedded->application" name="/odometry/filtered" deadline="2026-09-27T19:25:15Z"
```

Both halves record what changed: reloads applied and rejected, trials and temporary lanes, lane state changes, refusals, peer connects and disconnects, heal attempts and cap episodes. `history` merges both halves into one timeline. `--lane <name>` keeps one lane, `--since`/`--until` take `14:00`, `-10m` or an RFC 3339 time, and `--around <time>` shows five minutes either side and names the black-box recording that covers the moment, if recording was on.

The history lives next to the status files in `ipc.dir`, two files of at most 5000 events and 2 MiB each. When `ipc.dir` is on a tmpfs such as `/run`, the history is kept in RAM: it survives a half restart and not a reboot, and it never writes to an SD card. Events the other half can cause are merged per lane per kind per minute, and the newest 2000 of the halves' own events (reloads, trials, heal attempts) are always kept, so a misbehaving peer cannot flush them.

## `init`: start a new wall

```bash
ros2 airlock init --dir mywall --rmw rmw_fastrtps_cpp,rmw_cyclonedds_cpp --domain 21,22 \
  --topics /chatter:std_msgs/msg/String
ros2 airlock init --prove --dir mywall
```

```text
wrote mywall/compose.yaml, mywall/embedded.yaml, mywall/application.yaml and their include directories embedded.d/, application.d/
airlock check: passes (exit 0)
next: `docker compose up -d` in that directory, then `airlock init --prove --dir mywall` (or `airlock learn` once both halves run)
```

The two worlds are called `embedded` and `application` unless `--worlds <a>,<b>` names them; the names are only an example and mean nothing to the tool. `--protected <names>` says which worlds are protected (default the first; an empty list protects neither) and `--listener <name>` which half accepts the session (default the first). `--rmw` and `--domain` take one value per world, in the order of `--worlds`. Without them `init` asks for each world's RMW and domain. It writes a `compose.yaml` with both halves (services `airlock-<world>`, each started on its own file) in their worlds' environments (and a zenoh router when either world uses rmw_zenoh), one file per world with its own include directory, and the empty include directories. Each file offers its world's topics by a glob, `/**` with the `@ros-noise` exclude, and accepts nothing, so nothing crosses until a file accepts it; a protected world's `import` is an empty list under a comment that names `ros2 airlock open --pair`. `--topics` names exceptions that cross from the first world into the second at once: each becomes an exact `export` entry in the first file and an `import` entry, with a 64 KiB frame cap (`max_bytes`), in the second. The topic list can also come from `--from-topic-list <file>` (the output of `ros2 topic list -t`) or `--from-ledger <file>` (a running half's ledger). `--prove` runs both halves of the written files itself, on a private IPC directory, and proves that they load, connect and read healthy, that a probe publisher in each world shows up in the other half's offer catalog within 5 s, and, for a topic the files carry, that a message crossed. Run it where the airlock is installed (the deb, or inside the image). Then `docker compose up -d` in that directory starts the wall, and `ros2 airlock learn` or `ros2 airlock open` adds lanes once both halves run.

## `migrate`: split an older config into two files

```bash
ros2 airlock migrate airlock.yaml
```

An engine of 1.33.0 or later reads schema 12 only, one file per half, and refuses an older file, naming this command. `migrate` reads any schema from 1 to 11, takes it to schema 11 first, then splits it: each direction out of a world becomes that world's `export` block and the other world's `import` block. It writes `airlock.<world>.yaml` for each world beside your file, leaves your file untouched, checks the two as a pair and prints the commands that start each half on its own file. `--prove --before <document>` compares the lanes of the two files with the plan the 1.32.0 engine printed for the old one. [Move a config to schema 12](move-a-config-to-schema-12.md) lists what it writes and what it leaves to you.

## Run both halves from one command (`world.env`)

```yaml
  # in embedded.yaml
  world:
    name: embedded
    env: { ROS_DOMAIN_ID: "17" }
  # in application.yaml
  world:
    name: application
    env: { ROS_DOMAIN_ID: "18", RMW_IMPLEMENTATION: rmw_cyclonedds_cpp }
```

```bash
ros2 run ros2_airlock airlock embedded.yaml application.yaml   # or the directory that holds both
```

With no verb, `airlock` is a launcher for a machine without containers: it starts one `airlock_half` per file, each with your environment plus that file's `world.env` block, restarts a half that exits on its own with a backoff while the other keeps running, passes `SIGHUP` to both and stops both on `SIGTERM` or Ctrl-C. Only the launcher reads `env:`. A half started any other way, a container or a systemd unit, takes its world from its own process environment and ignores the block, so on a robot set the variables where you start each half.
