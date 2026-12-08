# Add a command topic

Commands flow against the sensor stream: from the application world into the embedded world. Add a second direction to the config from [Bridge your first topic](bridge-your-first-topic.md):

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/husarion/ros2-airlock-release/main/schema/airlock.schema.json
schema: 11
airlock:
  ipc: { dir: /tmp/airlock, listener: embedded }
  worlds:
    embedded: { protected: true }
    application: { protected: false }
  directions:
    - from: embedded
      to: application
      namespace: /my_robot
      topics:
        - topic: /chatter
          type: std_msgs/msg/String
          max_bytes: 65536
          max_hz: 50

    - from: application
      to: embedded
      namespace: ""
      topics:
        - topic: /my_robot/cmd_vel
          rename: /cmd_vel
          type: geometry_msgs/msg/TwistStamped
          qos: { reliability: best_effort, depth: 1 }
          max_hz: 50
          max_bytes: 4096
```

Restart the halves (or send both `SIGHUP` for a live reload), then drive from the application world and watch the embedded world receive it:

```bash
# application world: publish a command on the robot's namespaced name
ROS_DOMAIN_ID=18 ros2 topic pub -r 5 /my_robot/cmd_vel geometry_msgs/msg/TwistStamped \
  '{twist: {linear: {x: 0.5}}}'

# embedded world: the driver's unnamespaced topic
ROS_DOMAIN_ID=17 ros2 topic echo /cmd_vel geometry_msgs/msg/TwistStamped
```

## Reading the entry

**Names are source-world names.** `topic:` is the name in the direction's `from` world. Participants in the application world publish on `/my_robot/cmd_vel` because that is the robot's public name out there; `rename: /cmd_vel` is what the robot's driver actually subscribes to. The inbound direction has `namespace: ""` because the embedded world is not namespaced.

**Exact name, declared type.** Globs are allowed everywhere, but on a direction facing a network you don't fully control, list commands individually with their type. The attack surface stays enumerable, and a publisher offering a different type on the name is rejected instead of forwarded.

**Caps are the contract.** `max_hz` decimates and keeps the newest frame of a burst (a frame inside the window waits for the window's end, and a newer one replaces it), `max_bytes` drops oversized messages, and both are enforced in the sending half and enforced again on receipt. `depth: 1` with `best_effort` is the right shape for a command stream: a stale command is worse than a dropped one, and nothing inbound can queue up behind a slow consumer. Unbounded reliable history is not expressible in the config at all. `max_hz` limits the lane, not each publisher: every publisher of the topic shares the one budget, so two command sources at 30 Hz on a lane capped at 50 Hz lose frames, and two sources publishing in phase can lose one of them entirely. Set `max_hz` for the sum of the sources, or give each source its own topic. The doctor names a lane where this happens as `lane.rate_shared`.

**One name, one direction.** The same topic name cannot appear in both directions; validation rejects it. That rule is what makes bridge loops structurally impossible.

If losing this command stream mid-motion matters, the production profile adds a `deadman` to the entry: the embedded half publishes a configured neutral payload (zero velocity) when the stream dies. That and the audit trail are covered in [Harden — the airlock pattern](harden-the-airlock-pattern.md).
