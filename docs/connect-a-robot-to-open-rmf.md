# Connect a robot to Open-RMF

Open-RMF coordinates fleets: it schedules traffic, dispatches tasks and talks to doors and lifts. It never commands a robot itself. Each fleet joins through a fleet adapter, a node that reads the robot's pose and battery and sends it navigation goals. RMF and the adapter run in the application world, and the airlock carries the few names the adapter reads and writes across the wall. The engine has no RMF message type and no RMF setting, so the whole integration is config.

From 1.33.0 each half reads its own file (config schema 12): the robot's half says what it offers and what it accepts into the robot, and the application half says what it takes. This page covers a pair on one host. A pair across two hosts, with the robot's half on the robot and the other half on a site server, is planned for 1.34.0.

## On a Husarion robot (UGV OS)

On a Panther or a Lynx both halves run on the robot's built-in computer. Nav2, its localizer and the map tools run on the user computer, in the application world, under the robot's namespace. The goals an adapter sends go to that Nav2 and never cross the wall. What the adapter needs from the robot's world is its odometry tf, its battery and its e-stop state. All three already cross in Cockpit's default application file.

| The adapter needs | Where it is in the application world |
| -- | -- |
| the robot's pose in its map | a tf lookup from `<ns>/map` to `<ns>/base_link` on the global `/tf` |
| the state of charge | `/<ns>/battery/battery_status` (`sensor_msgs/msg/BatteryState`) |
| the e-stop state | `/<ns>/hardware/e_stop` (`std_msgs/msg/Bool`, latched) |
| somewhere to send goals | `/<ns>/navigate_to_pose`, served by Nav2 on the user computer |

### map to odom is on the global /tf, with prefixed frames

Map to odom is not on the namespaced `/<ns>/tf` on UGV OS. The application half puts the robot's odometry tree on the global `/tf` with every frame prefixed (`<ns>/odom`, `<ns>/base_link`), which is the merged tf form. Nav2 and its localizer use those prefixed frames and publish `<ns>/map` to `<ns>/odom` onto the same global `/tf`. The namespaced pair `/<ns>/tf` is the robot's tree with its frames untouched, and it has no map frame. So an adapter on UGV OS reads the global `/tf` and looks up `<ns>/map` to `<ns>/base_link`, and it sends goals in `<ns>/map`. This was read from UGV OS's launch files and Nav2 parameters, not observed on a running robot. Check it on yours with `ros2 run tf2_ros tf2_echo <ns>/map <ns>/base_link`.

### The files

The robot's half reads the image's base file, which ships with UGV OS and changes only with an image update, plus an owner fragment beside it that UGV OS renders from the settings behind Cockpit's admin password. Cockpit renders the application half's file. You write neither of them on a Husarion robot. Below is a trimmed copy of both with only the entries Open-RMF depends on:

```yaml
# A trimmed copy of the UGV OS embedded base: the entries Open-RMF relies on.
schema: 12
airlock:
  world: { name: embedded, protected: true }
  peer: { name: application }
  ipc: { dir: /run/airlock, listener: embedded, queue_depth: 2 }
  export:
    exclude: ["@ros-noise", "service:**/set_parameters*", "service:**/get_logger_levels", "service:**/set_logger_levels"]
    topics:
      - topic: /hardware/e_stop
        type: std_msgs/msg/Bool
        max_bytes: 65536
        class: control
        qos: { durability: transient_local }
      - topic: /battery/battery_status
        type: sensor_msgs/msg/BatteryState
        max_bytes: 65536
      - topic: /**
    services:
      - { service: /hardware/e_stop_trigger, type: std_srvs/srv/Trigger, timeout_s: 10.0, max_request_bytes: 1024, max_response_bytes: 65536, protected: true }
      - { service: /hardware/e_stop_reset, type: std_srvs/srv/Trigger, timeout_s: 10.0, max_request_bytes: 1024, max_response_bytes: 65536, protected: true }
      - { service: /**, max_matches: 64 }
    tf: {}
  import:
    topics:
      - topic: /autonomous/cmd_vel
        type: geometry_msgs/msg/TwistStamped
        class: control
        max_hz: 100
        max_bytes: 4096
        record: true
```

```yaml
# A trimmed copy of the application file Cockpit renders, for a robot named panther_1234.
schema: 12
airlock:
  world: { name: application, protected: false }
  peer: { name: embedded }
  ipc: { dir: /run/airlock, listener: embedded, queue_depth: 2 }
  export:
    namespace: /panther_1234
    topics:
      - topic: /panther_1234/autonomous/cmd_vel
        type: geometry_msgs/msg/TwistStamped
        max_hz: 50
        max_bytes: 4096
  import:
    namespace: /panther_1234
    exclude: ["service:/hardware/e_stop_reset"]
    topics:
      - { topic: /battery/battery_status, type: sensor_msgs/msg/BatteryState, max_bytes: 65536 }
      - { topic: /hardware/e_stop, type: std_msgs/msg/Bool, activation: always, qos_out: { durability: transient_local }, max_bytes: 65536, protected: true }
    services:
      - { service: /hardware/e_stop_trigger, type: std_srvs/srv/Trigger, timeout_s: 10.0, protected: true }
    tf: { namespaced: true, merged: true }
```

Nav2's velocity commands reach the driver as `/autonomous/cmd_vel`, one of the 13 topics the base accepts into the robot. Open-RMF itself sends nothing else into the robot: goals, cancels and the adapter's `localize` call all land on Nav2 and the localizer in the application world. So the owner fragment needs nothing for Open-RMF. If your adapter has to send something more into the robot's world, add it as an owner setting in Cockpit (behind the admin password). UGV OS renders the fragment entry that accepts it, and Cockpit adds the matching export to the application file.

### Who sends the goals

Husarion's fleet plan is that every goal reaches Nav2 through husarion-agent and the checks it makes before it sends one. An adapter that is a plain Nav2 action client in the application world sends its goals straight to Nav2, and those checks never see them. Choose the write path on purpose. The airlock carries the same lanes either way.

## On a third-party robot: the two-file preset

When navigation runs behind the wall, on the robot's own computer, the adapter's whole surface crosses the airlock. The preset is three files under `share/ros2_airlock/profiles/rmf/` of the install (`$(ros2 pkg prefix ros2_airlock)/share/ros2_airlock/profiles/rmf/` with the deb, `/opt/ros2_airlock/share/ros2_airlock/profiles/rmf/` in the image):

- `embedded.yaml`, the robot's half. Its world holds the driver, Nav2 (or anything that serves `nav2_msgs/action/NavigateToPose`) and the localizer. It offers raw `/tf` and `/tf_static`, `/battery_state` and the action `/navigate_to_pose`, and accepts nothing but that action's goals.
- `application.yaml`, the half next to RMF and the adapter. It takes all of that under one namespace per robot, `/panther_1234` in the file (change it to your robot's name, the one your adapter's fleet config lists under `robots:`).
- `readiness.yaml`, named by `application.yaml`: the three names the adapter needs, reported in the application half's status (`readiness[]`) and by doctor as `readiness.rmf.<item>`. It reports and never blocks anything.

The offer, in the robot's file:

```yaml
  export:
    topics:
      - { topic: /battery_state, type: sensor_msgs/msg/BatteryState, max_bytes: 4096 }
    actions:
      - { action: /navigate_to_pose, type: nav2_msgs/action/NavigateToPose, timeout_s: 60.0 }
    tf: {}
```

The acceptance, in the application file:

```yaml
  import:
    namespace: /panther_1234
    topics:
      - { topic: /battery_state, type: sensor_msgs/msg/BatteryState, max_hz: 1, max_bytes: 4096 }
    actions:
      - { action: /navigate_to_pose, type: nav2_msgs/action/NavigateToPose, timeout_s: 60.0 }
    tf: { namespaced: true }
```

The adapter then reads `/panther_1234/tf` with the robot's own frames (`map`, `odom`, `base_footprint`), reads `/panther_1234/battery_state` and sends goals to `/panther_1234/navigate_to_pose` with `frame_id: map`. Here map to odom comes from the localizer behind the wall, so it crosses with the rest of the robot's tree on the namespaced pair. Leave `merged` off in this topology. The files carry commented entries for a Nav2 docking server (`/dock_robot`), an e-stop state topic and an `/initialpose` the adapter publishes to localize the robot.

Check the pair, then start each half in its own world's environment. Both files meet in `ipc.dir`, `/run/airlock`: create it first, owned by the user the halves run as and private to it (the image has it already), or change `ipc.dir` in both files and the api socket's path in the application file.

```bash
P=$(ros2 pkg prefix ros2_airlock)/share/ros2_airlock/profiles/rmf
ros2 airlock check $P/application.yaml --peer $P/embedded.yaml
ros2 airlock lanes --files $P/embedded.yaml $P/application.yaml   # four lanes: the battery, the action, /tf, /tf_static
ros2 run ros2_airlock airlock_half -c $P/embedded.yaml            # in the robot's world
ros2 run ros2_airlock airlock_half -c $P/application.yaml         # in the application world, next to RMF
```

Copy the files before you edit them. A lane exists when the robot's file offers it and the application file accepts it, so a name you add needs an entry in both. `ros2 airlock open --pair` writes both entries for you.

## The e-stop and RMF's emergency signal

An adapter reads the latched e-stop state and reports a latched e-stop to RMF as an issue on the robot, never as `MODE_EMERGENCY`. It never calls the reset.

`rmf_fleet_msgs/EmergencySignal` is a building-wide alarm, and RMF answers it by sending every robot to a parking spot while the robot keeps moving. No preset and no engine feature routes that signal to the robot's e-stop. A site that wants robots frozen on an alarm can have its adapter call `/<ns>/hardware/e_stop_trigger`, which the application file imports by default on UGV OS. That is the site's decision, made in its adapter.

What keeps `e_stop_reset` off changed in 1.33.0. On 1.32.0 a built-in the owner switched off was taken out of the one shared file, so the robot's half held no lane for it. From 1.33.0 the robot's half always offers the reset, and what keeps it off is that the application file does not import it (UGV OS ships it off, and Cockpit's switch and admin password guard that file). The robot's half cannot see the application file. It offers the reset to whatever peer completes the session, so an application half that is compromised or rendered wrongly can call `e_stop_reset` whatever the owner's switch says, which on 1.32.0 it could not. The robot's half still enforces its own entry for the reset: the type, the caps, the validation of every request and `max_inflight`. The same holds for the topics that enter the robot, `/autonomous/cmd_vel` among them: switching one off stops the application file from exporting it, while the robot's base still accepts it. This was Husarion's choice for 1.33.0, and the release notes say the same.

## free_fleet

free_fleet is Open-RMF's adapter for Nav2 robots. Its robot side speaks Zenoh, not ROS 2: it expects one `zenoh-bridge-ros2dds` per robot, carrying the robot's name as the namespace, and it reads `<robot>/tf` with un-prefixed frames and prefixes them itself. The third-party preset gives it that shape. Run `zenohd` and a `zenoh-bridge-ros2dds` in the application world, and the bridge turns `/panther_1234/tf`, `/panther_1234/battery_state` and `/panther_1234/navigate_to_pose` into the keys free_fleet uses for a robot of that name. An application world on `rmw_zenoh_cpp` does not plug into that bridge, because the two use different Zenoh key formats. On UGV OS stock free_fleet finds no map frame on `/<ns>/tf` (see the tf section above), so it needs a relay that rebuilds a bare-frame tree, or a changed adapter. Husarion checks the third-party preset with a plain EasyFullControl adapter that reads the carried ROS 2 names, without free_fleet.
