# Move a config to schema 12

From engine 1.33.0 every half of the airlock reads its own file. A pair is two files: the file of each world says what that world offers to the other (`export`) and what it takes from the other (`import`), and a lane exists when the file of the world that has the source offers it and the other world's file accepts it. This is config schema 12, the only one 1.33.0 reads. A schema 11 file, the one file both halves of 1.32.0 read, is refused when a half starts and by `airlock check`, with exit code 2 and the command that splits it:

```text
airlock: config invalid: airlock.yaml: schema 11 is one file for both halves; schema 12 is one file per half: run 'ros2 airlock migrate airlock.yaml' to write the two (1.33.0 §7, /opt/ros2_airlock/share/ros2_airlock/schema/MIGRATION.md)
```

## Split the file

Run it once per file, with a 1.33.0 image:

```bash
source /opt/ros/jazzy/setup.bash
ros2 airlock migrate airlock.yaml
```

`migrate` writes `airlock.<world>.yaml` for each of the two worlds beside your file and leaves your file as it is. `--out-dir <dir>` writes them elsewhere, `--names embedded=<file>,application=<file>` names them, and `--include-dirs` names the fragment directories (below). It reads every schema from 1 to 11: an older file is first taken to schema 11 as the sections further down describe, then split, in one run. It ends by checking the two files as a pair and printing how to start them:

```text
wrote /w/airlock.embedded.yaml (the half of 'embedded')
wrote /w/airlock.application.yaml (the half of 'application')
start the two halves, each on its own file:
  airlock_half -c /w/airlock.embedded.yaml
  airlock_half -c /w/airlock.application.yaml
or with the launcher: airlock /w/airlock.embedded.yaml /w/airlock.application.yaml
airlock check on the pair: clean (exit 0)
```

Pointing your two units, compose services or scripts at their new files is yours to do: each half now takes `-c <its own file>`. `--world <name>` may stay on a half's command line, and then it must equal the file's `world.name`.

## What the split does

The split is mechanical. A direction out of a world becomes that world's `export` block and the other world's `import` block, every key goes to the side that owns it, and a limit both halves share (`max_bytes`, `max_hz`, `max_bytes_per_s`, `class`, the service caps and timeouts) is written into both files with the value your file had, so the value in force is the same.

| In your schema 11 file | In the file of world X | In the file of the other world Y |
| -- | -- | -- |
| `worlds.X` and `worlds.Y`, each with its `api` block | `world: { name: X, ... }`, `peer: { name: Y }` | `world: { name: Y, ... }`, `peer: { name: X }` |
| `ipc`, `max_lanes`, `rt`, `forensics` and the other `airlock` keys | copied | copied |
| a direction from X to Y: its topics, services and actions | `export`, with the source's keys: `qos`, `qos_in`, the caps, `class`, `convert` | `import`, with the destination's keys: `rename`, `absolute`, `rename_prefix`, `activation`, `qos_out`, `deadman`, `finite`, `record`, the caps |
| that direction's `namespace`, `allow_open_inbound` |  | `import.namespace`, `import.allow_open_inbound` |
| that direction's `audit` | `export.audit`: the sending half writes the ring |  |
| that direction's `exclude` | `export.exclude` | `import.exclude` |
| that direction's `tf` | `export.tf` with the source's filter (`frames`, `frame_max_hz`) | `import.tf` with `namespaced`, `merged`, `shared_frames`, `frame_prefix`, `frame_rename` |
| a `qos` that set both ends | `qos` | `qos_out` with the same value |

The names stay what they were: the name a lane has between the halves, its wire name, is the source's name, so `migrate` writes no `export.namespace` and no `as:`, and an inbound entry such as `topic: /panther_1234/cmd_vel` with `rename: /cmd_vel` keeps both keys in the robot's file.

Four things in the result were not in your file, and `migrate` marks each with a `# migrate:` comment where it writes one:

- **A second fragment directory.** One `include_dir` cannot serve both halves, so the second world's file gets `<path>.<world>`, and every fragment is split into the two directories as its file is. `--include-dirs X=<dir>,Y=<dir>` chooses the paths.
- **`export.tf: {}`** where a direction carried tf with no source-side key, so the exporting file still offers `/tf` and `/tf_static`.
- **`max_matches`** on a service or action glob that a protected world serves and that had none. From schema 12 such a glob needs the bound, since the calls through it enter the protected world. `migrate` writes the number of glob slots your file left, divided by 5 for an action glob, at least 1. It is a cap `migrate` chose, not a bound the glob had: read it and set your own.
- **`ipc.listener`** where your file left it to its default, since both files must state it.

## Before and after

A schema 11 file:

```text
schema: 11
airlock:
  ipc: { dir: /run/airlock, listener: embedded, queue_depth: 2 }
  worlds:
    embedded:
      protected: true
      metrics: { bind: "127.0.0.1:9464" }
    application: { protected: false }
  directions:
    - from: embedded
      to: application
      namespace: /panther_1234
      exclude: ["@ros-noise", "@debug"]
      topics:
        - topic: /**
          max_hz: 100
        - topic: /robot_description
          activation: always
          max_bytes: 131072
          qos: { durability: transient_local }
        - topic: /camera/image_raw/compressed
          type: sensor_msgs/msg/CompressedImage
          max_bytes: 1048576
          class: bulk # migrate wrote this: its max_bytes is at or above the bulk threshold
          max_bytes_per_s: 4194304 # and the 4 MiB/s default cap, which the file never had
      services:
        - service: /controller_manager/list_controllers
          type: controller_manager_msgs/srv/ListControllers
          timeout_s: 5.0
          max_request_bytes: 1024
          max_response_bytes: 65536 # a list answers with more than its request; migrate wrote 10 MiB here, 64 KiB is plenty
    - from: application
      to: embedded
      topics:
        - topic: /panther_1234/cmd_vel
          rename: /cmd_vel
          type: geometry_msgs/msg/TwistStamped
          max_hz: 50
          max_bytes: 4096
```

`migrate` writes the robot's file, `airlock.embedded.yaml`:

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/husarion/ros2-airlock-release/main/schema/airlock.schema.json
schema: 12
airlock:
  world:
    name: embedded
    protected: true
    metrics: { bind: "127.0.0.1:9464" }
  peer: { name: application }
  ipc: { dir: /run/airlock, listener: embedded, queue_depth: 2 }
  export:
    exclude: ["@ros-noise", "@debug"]
    topics:
      - topic: /**
        max_hz: 100
      - topic: /robot_description
        max_bytes: 131072
        qos: { durability: transient_local }
      - topic: /camera/image_raw/compressed
        type: sensor_msgs/msg/CompressedImage
        max_bytes: 1048576
        class: bulk
        max_bytes_per_s: 4194304
    services:
      - service: /controller_manager/list_controllers
        type: controller_manager_msgs/srv/ListControllers
        timeout_s: 5.0
        max_request_bytes: 1024
        max_response_bytes: 65536
  import:
    topics:
      - topic: /panther_1234/cmd_vel
        rename: /cmd_vel
        type: geometry_msgs/msg/TwistStamped
        max_hz: 50
        max_bytes: 4096
```

and the application world's file, `airlock.application.yaml`:

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/husarion/ros2-airlock-release/main/schema/airlock.schema.json
schema: 12
airlock:
  world: { name: application, protected: false }
  peer: { name: embedded }
  ipc: { dir: /run/airlock, listener: embedded, queue_depth: 2 }
  export:
    topics:
      - topic: /panther_1234/cmd_vel
        type: geometry_msgs/msg/TwistStamped
        max_hz: 50
        max_bytes: 4096
  import:
    namespace: /panther_1234
    exclude: ["@ros-noise", "@debug"]
    topics:
      - topic: /**
        max_hz: 100
      - topic: /robot_description
        activation: always
        max_bytes: 131072
        qos_out: { durability: transient_local }
      - topic: /camera/image_raw/compressed
        type: sensor_msgs/msg/CompressedImage
        max_bytes: 1048576
        class: bulk
        max_bytes_per_s: 4194304
    services:
      - service: /controller_manager/list_controllers
        type: controller_manager_msgs/srv/ListControllers
        timeout_s: 5.0
        max_request_bytes: 1024
        max_response_bytes: 65536
```

The first line, which `migrate` does not write, points your editor at the config schema, so it completes the keys and marks a wrong one while you type. That URL always serves the newest release's schema. The schema of one release is the `airlock.schema-<version>.json` file on its release page, and the same file is inside the image at `/opt/ros2_airlock/share/ros2_airlock/schema/airlock.schema.json`:

```bash
id=$(docker create husarion/ros2-airlock:1.33.0-jazzy)
docker cp "$id:/opt/ros2_airlock/share/ros2_airlock/schema/airlock.schema.json" - | tar -xO > airlock.schema.json
docker rm "$id"
```

## Prove the split

`migrate --prove` compares what your schema 11 file carried with what the two new files carry, without starting a half. It needs the plan the 1.32.0 engine printed for your old file, which only a 1.32.0 image can make; `migrate --prove` without it prints the command and exits 2:

```bash
released=husarion/ros2-airlock   # the 1.32.0 image, the last that reads schema 11
docker run --rm --network none -v "$PWD:/c:ro" "$released:1.32.0-jazzy" \
  ros2 airlock check /c/airlock.yaml --plan --format json > airlock.before.json
ros2 airlock migrate airlock.yaml --prove --before airlock.before.json
```

It prints `proved: <n> lanes cross before and after, the same names, types, caps and classes`, or one `differs:` line for each lane that changed, and exits 0 only on the first.

## What changes when it runs

A migrated pair carries the lanes your file carried. What changes is how the two halves relate:

- **A reload is one half's.** Each half re-reads only its own file, on `SIGHUP` or at start, and applies it at once. A change you make to one file reloads that half only; the other half takes no signal. `ros2 airlock reload -c <file>` signals one half and waits for its answer; `ros2 airlock reload --pair -c <file A> -c <file B>` signals both. A `SIGHUP` to one half no longer makes the other re-read its file.
- **No shared epoch.** Each half's `config_epoch` is the hash of its own file and fragments. Two halves on different epochs is the normal state, and nothing waits, stops or reports over it.
- **A limit both files state is the stricter of the two.** Edit the limit in both files, or in the one that sets the lower value: `ros2 airlock lanes` shows the value in force and `limited_by`, which file set it.
- **Two files can disagree.** A type one file names differently from the other is refused on that lane (`type_mismatch`), naming both files' entries in `check --peer` and the peer's statement in a running half's status. A lane one file accepts and the other does not offer reads `not_offered` on the importer and `offered` on the exporter.

The status file is schema 4, `airlock_half --plan` prints plan schema 3, and the host socket gains the `offers` operation ([Status, health and the stable API](status-and-health-reference.md)).

## Both halves move together

A 1.33.0 half refuses a 1.32.0 peer at the start of the session, by its config schema (`config_schema` in its status, its log and `airlock doctor`, naming both schemas and both engine versions); neither half exits, and nothing crosses until both run 1.33.0. Upgrade both halves and split the file in one step. To go back to 1.32.0, keep your schema 11 file: `migrate` left it untouched, and a 1.32.0 half reads it as before.

## Fragments in the include directory

With `include_dir: <dir>`, a half reads every `*.yaml` in that directory, in byte-wise name order, after its own file. A fragment holds `schema: 12` and `airlock: { export: {...}, import: {...} }` and nothing else, and adds entries to the half's file: it never re-declares an entry the file or an earlier fragment already declares. At most 256 fragments of 1 MiB each. A fragment that cannot be merged, because it does not parse, holds an invalid key, re-declares an entry, breaks a rule of the merged file (its shared-memory budget, for one), or is a symlink, writable by others or owned by another user, is skipped whole and the half runs without it. Its status lists every fragment with `state: merged` or `skipped`, and for a skipped one `refused` with the reason (`parse`, `invalid`, `redeclares`, `merged`, `file` or `directory`) and the loader's message; the log has one WARN for it and `airlock doctor` reports `config.fragment_refused`. A fragment that cannot be merged and arrives by `SIGHUP` refuses that reload instead, and the running config stays.

## From an older schema

The rest of this page is the history of the moves before schema 12, which `migrate` makes in the same run for an older file before it splits it. A schema 8 to 10 file gains its version line and `protected` on both worlds: `true` on the world `ipc.listener` names (the first world when the key is absent), `false` on the other. Schema 11 added `protected` and `inbound_bytes_per_s` per world, and schema 10 the optional `security: required | off | any`, which `migrate` never writes; add one when you mean it (`off` on the embedded world keeps a stray `ROS_SECURITY_*` variable from making the embedded half blind, and `required` on a secured application world makes a missing identity a refusal by id instead of an open world).

### From schema 8: the version line

Schema 9 means everything schema 8 meant. On a schema 8 file `migrate` changes the `schema:` line of the file and of every fragment and nothing else, and writes no `# migrate:` comment. The two numbers exist so that a half can tell its peer which file format it reads: a 1.26.0 half refuses a peer that reads another one at once and by name (`config_schema` in its status and in `airlock doctor`), instead of running for 30 seconds on two different files.

### From schema 1 to 7: what schema 8 changed

The rest of this page is for a file older than schema 8. `migrate` makes these changes and the version-line change in the same run.

Schema 8 gives every topic lane a class, `control`, `normal` or `bulk`, and gives `bulk` lanes a byte cap of 4 MiB/s by default. A camera or point cloud entry that flowed at its publisher's full rate under schema 7 is now shaped to that cap, and it runs on its own thread after the control traffic. [Keep camera traffic away from tf](bounded-bulk-lanes.md) explains the classes, the cap and how to read them in the status. Because this changes what an existing file does, the new file says it explicitly.

### What `migrate` writes for an older file

- `schema: 12` and the split above, in the two files and in every fragment.
- `protected` on both worlds of the base file: `true` on the world `ipc.listener` names (the first world when the key is absent), `false` on the other.
- `class: bulk` and `max_bytes_per_s: 4194304` on every exact topic entry that schema 8 classes as bulk, each with a `# migrate:` comment saying why. An entry is bulk when it sets `max_bytes` to 256 KiB or more, or when it sets no `max_bytes` and its type is an image, a point cloud, a disparity image, an occupancy grid or a theora packet (the list is `share/ros2_airlock/bulk_types.yaml`, and your own `bulk_types.d/` beside the config adds to it). An image entry with a `max_bytes` below 256 KiB stays normal and gets nothing. `migrate` lists every such entry. Raise the cap on the ones that need more, or set `max_bytes_per_s: 0` to lift it.
- From a schema 1 to 6 file only: an explicit `max_response_bytes` on every service and action entry that has none, with a `# migrate:` comment saying why. Before schema 7 every service reserved a fixed 10 MiB response channel. Since schema 7 the channel is sized from the entry, and an entry without the key gets its request cap, which is too small for a service that answers with a list. So `migrate` writes the largest response the running halves have seen, rounded up to a power of two, when it can read their status files (`--status robot=<file>` or `--ipc-dir`); otherwise 10 MiB when the file's budget can afford it, and 64 KiB when it cannot. Check the value against what your service really returns. A schema 7 file already has the right default and gets nothing here.
- From a schema 1 to 6 file only: a higher `airlock.max_lanes` with a comment, when the file names more entries than the old value allows (an action counts as five lanes).

### What it cannot write for you

- **A class for a glob.** A glob entry has no type in the file, so each lane it carries is classed when the lane starts, by the type it finds. `migrate` leaves globs alone; `airlock check --plan` prints `class: per-lane` for them and `ros2 airlock top` shows each lane's class while it runs.
- **Whether a bulk-typed entry really is bulk.** A small image that carries a command, such as a light pattern, is bulk by its type. Write `class: normal` on such an entry if it must not wait behind camera traffic.
- **Caps on topics.** Every exact entry's shared memory is reserved when a half starts (see below), and a topic without `max_bytes` reserves 10 MiB per slot. `migrate` lists such topics by cost and leaves the cap to you; the status file's `max_frame_bytes` on a running lane says what the topic really sends, and `migrate --status` prints it for a bulk entry without `max_bytes`.
- **A type on an entry into a protected world.** Every topic, service and action entry into the protected world names its `type`, and a topic glob into it lists `types: [...]`. `migrate` names the entries that lack one; it never guesses.
- **Durability**, from a file older than schema 6. An outbound lane is volatile unless its entry says `qos: { durability: transient_local }`. Before schema 6 a lane copied the durability of the publisher it found. Add the key to every lane that must latch, such as `/robot_description`, an e-stop state or a map.
- **Globs**, from a file older than schema 6. `*` matches within one name segment and a segment that is exactly `**` matches one or more whole segments. Before schema 6, `/*` matched everything. `migrate` names every glob whose reach changes; write `/**` where you meant everything.

## Shared memory is reserved when a half starts

Every channel of an exact entry is reserved when a half's file loads, each half for its own entries and against its own `ipc.shm_budget`: `(cap + 24) x (queue_depth + 3)` bytes for a topic and `(cap + 32) x (max(queue_depth, max_inflight) + 3)` for each of a service's request and response channels, plus a fixed cost per channel that `ros2 run ros2_airlock airlock_half --constants` prints. `airlock check` prints the total as a note, with the largest entries. A file whose reservation is larger than `ipc.shm_budget` is refused with exit code 2 and the entries named, largest first; lower their caps or `queue_depth`, or share them through a glob, which is admitted while it runs and never reserved. A half also refuses to start when the reservation is larger than its host's `/dev/shm`. Docker gives a container 64 MiB of `/dev/shm` by default, so in Docker give the halves a larger one (`docker run --shm-size=1g`, or `shm_size: 1gb` on the container that owns the shared IPC namespace in compose); the refusal prints both numbers and the size to ask for.

`airlock.max_lanes` counts every lane one half holds, an action as five, and the exact entries are counted first. A file whose exact entries alone need more lanes than `max_lanes` is refused.

### Keys schema 8 added

| Key | Where | What it does |
| -- | -- | -- |
| `class` | topic entry | `control`, `normal` or `bulk`, over the rules. Not on a service or action entry, which is always `control` |
| `max_bytes_per_s` | topic entry | The lane's byte cap per second, 0 for none, else at least 65536. Default: `airlock.bulk_max_bytes_per_s` on a bulk lane, no cap on the others |
| `bulk_max_bytes_per_s` | `airlock` | The cap of every bulk lane that sets none, default 4194304 (4 MiB/s) |
| `bulk_threshold_bytes` | `airlock` | An explicit `max_bytes` at or above it makes an entry bulk (below it, normal, whatever the type), and a normal lane whose sample is larger becomes bulk while it runs; default 262144 (256 KiB) |
| `bulk_threads` | `airlock` | The threads that serve bulk lanes, 1 to 8, default 1; a change needs a restart |

The keys schema 7 added (`max_response_bytes`, `service_idle_s`, service and action globs, `topic:`/`service:`/`action:` prefixes on an `exclude` item) and the ones schema 6 added (`exclude`, `allow_open_inbound`, `types`, `finite`, `allow_reserved`, `max_inflight`, `expires`, `include_dir`, `managed_by`, `min_peer_minor`, `metrics.allow_untrusted_bind`) keep their meaning. A reserved or hidden destination (`/clock`, `/rosout`, `/parameter_events`, a segment starting with `_`) needs `allow_reserved: true`; an `ipc.dir` or forensics directory owned by another user or readable by others is refused; a `/metrics` bind outside loopback on the connector half needs `metrics.allow_untrusted_bind: true`.
