# Add a command topic

Commands flow against the sensor stream: from the application world into the embedded world. Each file gains the entry for its own side. The embedded world's file from [Bridge your first topic](bridge-your-first-topic.md) gains an `import` block, because the command enters that world:

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/husarion/ros2-airlock-release/main/schema/airlock.schema.json
schema: 12
airlock:
  world: { name: embedded, protected: true }
  peer: { name: application }
  ipc: { dir: /tmp/airlock, listener: embedded }
  export:
    topics:
      - topic: /chatter
        type: std_msgs/msg/String
        max_bytes: 65536
        max_hz: 50
  import:
    topics:
      - topic: /cmd_vel
        type: geometry_msgs/msg/TwistStamped
        qos_out: { reliability: best_effort, depth: 1 }
        max_hz: 50
        max_bytes: 4096
```

The application world's file gains an `export` block, because the command's publisher lives there:

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/husarion/ros2-airlock-release/main/schema/airlock.schema.json
schema: 12
airlock:
  world: { name: application, protected: false }
  peer: { name: embedded }
  ipc: { dir: /tmp/airlock, listener: embedded }
  export:
    namespace: /my_robot
    topics:
      - topic: /my_robot/cmd_vel
        type: geometry_msgs/msg/TwistStamped
        qos: { reliability: best_effort, depth: 1 }
        max_hz: 50
        max_bytes: 4096
  import:
    namespace: /my_robot
    topics:
      - topic: /chatter
        type: std_msgs/msg/String
        max_bytes: 65536
        max_hz: 50
```

Reload both halves with `ros2 airlock reload --pair -c embedded.yaml -c application.yaml` (it sends each half `SIGHUP` and prints one line a half), then drive from the application world and watch the embedded world receive it:

```bash
# application world: publish a command on the robot's namespaced name
ROS_DOMAIN_ID=18 ros2 topic pub -r 5 /my_robot/cmd_vel geometry_msgs/msg/TwistStamped \
  '{twist: {linear: {x: 0.5}}}'

# embedded world: the driver's unnamespaced topic
ROS_DOMAIN_ID=17 ros2 topic echo /cmd_vel geometry_msgs/msg/TwistStamped
```

## Reading the entry

**Three names, each set by one file.** Participants in the application world publish on `/my_robot/cmd_vel`, the robot's public name out there. The application file's `export.namespace: /my_robot` offers it to the peer without that prefix, so the lane's wire name, the name it has between the halves, is `/cmd_vel`. The embedded file accepts `/cmd_vel` and publishes it under that name, which is what the driver subscribes to. The robot's file never holds the robot's namespace, so the same embedded file works on every robot. An `import` entry can still map a wire name to another local name with `rename`, `absolute` or `rename_prefix`; those keys are the importer's and are never sent to the peer.

**Exact name, declared type.** Globs are allowed everywhere, but on a direction facing a network you don't fully control, list commands individually with their type. The attack surface stays enumerable, and a publisher offering a different type on the name is rejected instead of forwarded.

**Caps are the contract.** Both files state `max_hz` and `max_bytes` here, and where they differ the lower value wins; `ros2 airlock lanes` shows the value in force and which file set it (`limited_by`). The embedded file's value is a ceiling the application file can go below and never above. `max_hz` decimates and keeps the newest frame of a burst (a frame inside the window waits for the window's end, and a newer one replaces it), `max_bytes` drops oversized messages, and both are enforced in the sending half and enforced again on receipt. `depth: 1` with `best_effort` on both ends (`qos` is the application half's reader of the source, `qos_out` the embedded half's publisher) is the right shape for a command stream: a stale command is worse than a dropped one, and nothing inbound can queue up behind a slow consumer. Unbounded reliable history is not expressible in the config at all. `max_hz` limits the lane, not each publisher: every publisher of the topic shares the one budget, so two command sources at 30 Hz on a lane capped at 50 Hz lose frames, and two sources publishing in phase can lose one of them entirely. Set `max_hz` for the sum of the sources, or give each source its own topic. The doctor names a lane where this happens as `lane.rate_shared`.

**No loops.** A half never takes its own publisher as a source: it ignores its own publishers by their GID and drops samples that carry its own GID, so a name one file both imports and exports does not echo. For services and actions the rule is on names: a file that exports a service under the name one of its own `import` entries publishes is refused at load, and `check --peer` reports a cycle through both files' renames as `pair.loop`.

If losing this command stream mid-motion matters, the production profile adds a `deadman` to the entry: the embedded half publishes a configured neutral payload (zero velocity) when the stream dies. That and the audit trail are covered in [Harden: the airlock pattern](harden-the-airlock-pattern.md).
