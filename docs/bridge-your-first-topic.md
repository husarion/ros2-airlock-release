# Bridge your first topic

Write two short files, start two processes, and a topic crosses from an isolated world into yours. Each half of the airlock reads its own file: the embedded world's file says what that world offers, and the application world's file says what it takes. Save the first as `embedded.yaml`:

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
```

and the second as `application.yaml`:

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/husarion/ros2-airlock-release/main/schema/airlock.schema.json
schema: 12
airlock:
  world: { name: application, protected: false }
  peer: { name: embedded }
  ipc: { dir: /tmp/airlock, listener: embedded }
  import:
    namespace: /my_robot
    topics:
      - topic: /chatter
        type: std_msgs/msg/String
        max_bytes: 65536
        max_hz: 50
```

Then run one `airlock_half` per world, giving each the world's environment and its own file. Here the two worlds are just two domain IDs on one machine:

```bash
# terminal 1: the embedded half
ROS_DOMAIN_ID=17 ros2 run ros2_airlock airlock_half -c embedded.yaml

# terminal 2: the application half
ROS_DOMAIN_ID=18 ros2 run ros2_airlock airlock_half -c application.yaml

# terminal 3: a publisher in the embedded world
ROS_DOMAIN_ID=17 ros2 topic pub -r 2 /chatter std_msgs/String 'data: hello'

# terminal 4: subscribe in the application world
ROS_DOMAIN_ID=18 ros2 topic echo /my_robot/chatter std_msgs/msg/String
```

Terminal 4 prints `hello` twice a second. The message was published in domain 17, crossed the airlock's shared-memory transport, and was republished in domain 18 under the `/my_robot` namespace.

## What just happened

**The worlds live in the environment, not in the file.** Each half is an ordinary ROS 2 node in whatever world its process environment describes: `RMW_IMPLEMENTATION`, `ROS_DOMAIN_ID`, and the RMW's own config file (`FASTRTPS_DEFAULT_PROFILES_FILE`, `CYCLONEDDS_URI`, `ZENOH_SESSION_CONFIG_URI`). The example varies only the domain, but the two halves can run different RMW implementations entirely; every ordered pair of fastrtps, cyclonedds, and zenoh is tested. The config file never mentions any of this, which is why changing the fleet network's RMW is a restart of the application half and nothing else.

**Each half reads only its own file.** A lane exists when the file of the world that has the source offers it under `export` and the other world's file accepts it under `import`. Either file alone carries nothing. Where both files state a limit such as `max_bytes` or `max_hz`, the lower value wins. The two files must agree on the meeting point: `ipc.dir`, `ipc.listener` and `max_lanes` must be equal in both, or the session is refused naming the key. `ipc.dir` is where the halves meet: the control socket and the shared-memory channels live there. On one machine a shared path is enough; in containers, mount the same volume into both and share the IPC namespace (`ipc: service:<peer>` in compose).

**Every listed entry reserves its shared memory at start.** A topic costs `(max_bytes + 24) x (queue_depth + 3)` bytes plus a small fixed amount, and `airlock check` prints the total. A half refuses to start when the total does not fit its host's `/dev/shm`. Docker gives a container 64 MiB of it by default: set caps on your entries, as `max_bytes` does here, and give the container that owns the shared IPC namespace a larger `/dev/shm` when you need more (`docker run --shm-size=1g`, or `shm_size: 1gb` in compose).

**Only what you list exists.** Run `ROS_DOMAIN_ID=18 ros2 topic list` in the application world: you see `/my_robot/chatter` and the airlock's own node, and nothing else from the embedded world. `export` and `import` are deny-by-default allowlists, and a topic that one of them leaves out is absent from discovery in the other world.

**Data flows only while someone listens.** Stop terminal 4 and, 1 to 2 s later, the embedded half's subscription is torn down (the half checks for subscribers once a second and waits for two checks in a row to find none); the publisher in terminal 3 is back to zero matched subscribers and does no serialization work. The topic stays advertised in the application world the whole time. This lazy activation is the default; entries with latched data (`durability: transient_local`) should set `activation: always` so late joiners get history.

The `type` line is optional. Without it, the airlock discovers the type when a publisher appears, which is what glob entries like `/camera/*` rely on. With it, a publisher with a different type is rejected instead of bridged.

## Check the file before running it

```bash
ros2 run ros2_airlock airlock check embedded.yaml --peer application.yaml
```

One file proves only what its half offers and accepts, so `check --peer` reads both and prints the lanes the pair will carry, with the value of each limit and which file set it. Validation is strict and errors teach: unknown keys, an importer's key on an `export` entry, or an unbounded egress QoS are rejected with the rule and the fix, and a type the two files name differently is reported with both files and entries. Exit code 0 means valid, so scripts and deploy pipelines can gate on it. When both halves run, `ros2 airlock lanes` shows the same table from their status files.

## Next

[Add a command topic](add-a-command-topic.md) opens the other direction. [Namespace a robot](namespace-a-robot.md) covers prefixes and TF. If a topic doesn't flow, [Debug a silent topic](debug-a-silent-topic.md) has the ladder.
