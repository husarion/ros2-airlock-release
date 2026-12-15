# Expose a service

A service server in one world becomes callable from the other when the file of the world that hosts the server offers it under `export.services` and the other world's file accepts it under `import.services`. Here the robot's e-stop becomes callable from the application world. In the robot's file:

```yaml
  export:
    services:
      - service: /hardware/e_stop_trigger
        type: std_srvs/srv/Trigger
        timeout_s: 2.0
        max_request_bytes: 1024
```

and in the application world's file:

```yaml
  import:
    namespace: /my_robot
    services:
      - service: /hardware/e_stop_trigger
        type: std_srvs/srv/Trigger
```

```bash
# application world: call the robot's service on its namespaced name
ROS_DOMAIN_ID=18 ros2 service call /my_robot/hardware/e_stop_trigger std_srvs/srv/Trigger
```

The call crosses the wall, executes on the robot's real server, and the response comes back. Services one of the two files leaves out do not exist in the application world: `ros2 service list` there shows only what both files name.

## The rules services follow

**`export` means the server is here.** A service sits under `export` in the file of the world that serves it and under `import` in the file of the world that calls it. The requests enter the serving world, so a protected world's file must type every service it exports, and a service glob it exports must set `max_matches`. The robot's `import.services` would let it call servers of the application world, which the production profile leaves empty.

**Limits are agreed.** `timeout_s`, `max_inflight`, `max_request_bytes` and `max_response_bytes` may be stated in both files, and the lower value wins; the status row's `effective` and `limited_by` say which file set it.

**No call ever hangs.** `timeout_s` is the ceiling on every call. Upstream server down, peer half dead, entry removed by a reload, plain timeout: every failure path returns an error reply to the caller within bounded time. A dead server in the embedded world can never wedge the future of a caller in the application world.

**A reply the airlock had to invent says so, and you must read it.** ROS services carry no error channel, so a call the bridge could not complete comes back as a default-initialized response, for `std_srvs/srv/Trigger` that is `success=false`, which on its own is exactly what a server refusing looks like. So every invented reply puts the reason in the response's `message` field, prefixed `airlock:`, and says that the request WAS forwarded and may have been executed:

```text
response:
std_srvs.srv.Trigger_Response(success=False, message='airlock: TIMEOUT after 2.0 s waiting for the server's reply — the request was forwarded and MAY HAVE BEEN EXECUTED; this is not a refusal, verify the robot's state before retrying')
```

Treat that as "unknown", never as "no", this bit us on a real robot, where an e-stop trigger the caller was told had failed had in fact latched. Automation calling a safety service should check the `message` prefix (or the robot's actual state) before deciding a command did not take effect. The halves count these per service in `status_<world>.json` and `/metrics` (`airlock_service_timeouts_total`), and `airlock doctor` fails while any are recorded, a service that times out regularly needs a longer `timeout_s` or a faster server, not a caller that learns to ignore it.

**Rename an exposed name that would collide.** `rename: /localization/local/enable` on the application file's `import` entry changes only what the application world sees: the service appears as `namespace + rename` instead of `namespace + service` (schema 3). The robot's file never learns that name. Use it when the application side runs its own service under the robot's default name, an off-robot navigation stack with its own `localization/*` EKF services is the canonical case; the robot's become `/my_robot/localization/local/*` and stop colliding. The name in `service:`, the embedded world's, is untouched, and the names a file's `import` entries expose must be unique (two entries landing on one name fail validation).

**Calls in flight are bounded, and none is lost inside the bound.** `max_inflight` (default 8) is how many calls to one service may be open across the wall at once. A call past it gets an immediate reply whose `message` starts with `airlock: busy` and says the request was NOT forwarded, so it is safe to retry; both halves enforce the bound. Up to the bound, a burst of calls loses nothing, even when the robot's CPU stalls the bridge for a moment: each service's request and response channels hold `max(queue_depth, max_inflight)` messages, so a plain burst of ten calls at `queue_depth: 2` no longer loses one in about thirty-six. That memory has a price: a channel costs `(cap + 32) x (max(queue_depth, max_inflight) + 3)` bytes, so raise `max_inflight` only for a client that really keeps more calls open (a parameter dump, a reconfigure), and keep the caps small. The airlock's own service endpoints hold the same depth; your server's and your caller's do not: a node created with the default services QoS keeps only the last 10 requests (a server) or replies (a client) its executor has not taken yet, so a client that keeps more than 10 calls open, or a server that answers more than 10 at once, should be created with a deeper QoS history (`depth` at least `max_inflight`). A request that waited in the channel longer than the caller's `timeout_s` is skipped instead of run, because its caller already got the timeout reply; the halves count these as `dropped_stale` and `airlock doctor` mentions them as information.

**Requests and responses are bounded.** `max_request_bytes` rejects oversized requests before they cross, and `max_response_bytes` (schema 7) sizes the response channel and caps what a server may answer. It defaults to the request cap, which is too small for a service that returns a list, so state it on those: `max_response_bytes: 65536` on `list_controllers`, for instance. A response above the cap is dropped and the caller gets the timeout reply. Services are for commands and parameters, not bulk data; the shared-memory fast path is for topics.

**A service holds shared memory only while it is used.** A service's channels are created by its first call and released after `airlock.service_idle_s` (default 30 s, 0 to 3600, 0 for never) without a call and with nothing in flight, on both halves. Until then `airlock api` shows the channel as `released` and the service costs no memory and no thread. The price is a cold first call, which has to open the channels and, on the embedded side, create its client: about 55 to 90 ms to arm on a NUC, on top of the call itself, and the next call within the idle time is as fast as before. A service that must answer at once, such as an e-stop, should not wait for that: give the entry `protected: true` or a `timeout_s` under 0.5 s, and its channels are created at start and kept. Keep in mind that a caller on the fleet network can tell a cold call from a warm one, so it learns whether someone called a service within the last idle time; `service_idle_s: 0` or a pinned entry removes that.

**Reloading keeps services working.** A reload of a changed file, or a restart of one half against the other, does not drop a service whose settings did not change: its calls in flight survive, and `airlock check --dry-run` lists such lanes as kept. A changed cap, type or `max_inflight` re-creates that one service.

**Docker's `/dev/shm` must hold the standing set.** The channels of every exact entry are reserved when a half starts, and a half refuses to start when they do not fit in its `/dev/shm`, naming both sizes. Docker gives a container 64 MiB by default, so give the container that owns the shared IPC namespace more: `docker run --shm-size=1g`, or `shm_size: 1gb` in compose. Services found through a glob are not part of that set; they are admitted while the halves run, within `ipc.shm_budget`.

**The type's support library must be installed in both halves' containers.** Topics cross as raw bytes with no type code involved, but services convert between wire and in-memory representation at each world edge, which loads the type's support library at runtime. Standard ROS types ship with the image. For your own interface packages, extend the image with your interface debs (`FROM husarion/ros2-airlock` plus an `apt install` of your packages). A service whose typesupport is missing is skipped with a diagnostic, never fatal, and `airlock doctor` points at exactly this.

## Expose many services with a glob

A `service:` value with a `*` carries every service whose name matches, found while the halves run. `*` matches within one name segment and a segment that is exactly `**` matches one or more whole segments; a name with a hidden segment (one starting with `_`) never matches. An entry written for the same service name always wins over a glob, with its own settings:

```yaml
  export:
    services:
      - service: /controller_manager/*
        types: [controller_manager_msgs/srv/ListControllers, controller_manager_msgs/srv/SwitchController]
        max_matches: 20
        timeout_s: 5.0
        max_request_bytes: 1024
        max_response_bytes: 65536
```

The application file accepts the matches with a glob of its own under `import.services` (or by exact names). An action glob works the same way, under `actions` with `action:` and `types: [pkg/action/Name]`; it matches an action only when all five of its parts exist, and each match counts as five lanes.

- **No `type:`.** The type is read from the server. `types` limits which types the glob carries, and `max_matches` (1 to 65535) is the most names it carries at once. On an exported glob it counts the matches the other file accepted, and on an action glob each action is one match; `export.max_offers` (4096 by default) bounds how many it offers. Names past either bound, and names past `airlock.max_lanes`, are skipped and counted, never refused as a file; `ros2 airlock api` and `trace` say which.
- **The first matching glob in file order wins a name,** and `exclude:` removes names from globs. An item starts with `service:` or `action:` to apply to that kind only, so `exclude: ["service:/**/set_parameters"]` leaves topics alone; a bare item applies to every kind.
- **A glob cannot `rename`, but it can map a prefix.** A name crosses under the importing file's `import.namespace` as it is, unless the importing glob sets `rename_prefix: {strip, add}` (1.30.0). Where the other side expects bare names, as UGV OS's robot nodes do, the application file can offer its services without the robot's namespace with `export.namespace: /panther_1234`, so they cross under bare wire names; on the importing side `rename_prefix` maps a prefix the same way. [Namespace a robot](namespace-a-robot.md) has the rules.
- **A glob carries a name only once it can see every server behind it.** A matched service appears about a second after its server does. A name that two programs offer with different types is left out and named in the status, and so is a name whose server sits beside a client of another type, since the half cannot tell which type the server answers with. A half whose world mixes a Humble program into a Jazzy or Lyrical world cannot see node names (`ros2 airlock doctor` says `discovery.foreign_release`), so its globs carry nothing there: write exact entries for that world.
- **A glob costs nothing until a call.** An offer holds no lane slot and no memory, and a match's channels are reserved only when the service is called, so `airlock check` reports a glob as unbounded by the file and the live count comes from `airlock api`. Make sure the shared memory budget has room for the `max_matches` you ask for.
- **Inbound globs deserve care.** A glob in the robot's `import.services` exposes servers of the application world inside the embedded world, and any process in the application world can create a server whose name matches the pattern, so the airlock will expose it. The loader requires `types` and `max_matches` on it, and refuses a pattern without a literal segment unless its `import` block sets `allow_open_inbound: true`. Use an inbound glob only for a namespace nothing else in the application world may use.

## Actions

Actions work the same way, under `export.actions` in the serving world's file and `import.actions` in the calling world's. A Nav2 goal sent in the application world executes on the robot, with live feedback, status, and cancel:

```yaml
  export:
    actions:
      - action: /navigate_to_pose
        type: nav2_msgs/action/NavigateToPose
        timeout_s: 60.0
```

The airlock bridges the goal, result, and cancel services plus the feedback and status topics as one unit, and correlates goals across the wall by their UUID. Tools in the application world see a genuine action server on `/my_robot/navigate_to_pose`; Open-RMF fleet adapters work through it unmodified. Note that `timeout_s` bounds every bridged call of the action, and the result request completes only when the goal itself finishes, so set it longer than your longest expected goal. The Nav2 test configurations use 60 s. The feedback topic is lazy like any topic, and a goal that crosses the wall is demand on it for 5 s (engine 1.29.0): the lane starts activating as the goal crosses, so feedback the server publishes 500 ms or more after accepting the goal reaches the client even when the whole goal is shorter than a second. For a goal that lands within 2 s of the feedback lane's last deactivation, feedback published after that spacing ends plus 500 ms crosses: the embedded half applies at most one activation change per lane per 2 s, and applies a held one the moment the spacing ends. Feedback published in the first few hundred milliseconds can still be lost while the lane comes up, as on any lazy lane. Before 1.29.0 the lane activated only after the client's feedback subscription appeared, up to a second later, and a goal that finished inside that time delivered no feedback at all.
