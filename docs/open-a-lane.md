# Open a lane and reload a pair

A lane needs an entry in each half's file: the file of the world that has the source offers it, and the other world's file accepts it. When the other side already offers the name, as a file that exports by a glob does, one more lane is one `import` entry in your own file. `ros2 airlock open` writes it as a fragment of your file's include directory, so the file itself stays as its owner wrote it, and `ros2 airlock reload` makes the half read it.

Both commands need an `include_dir` in the file they write to; `open` refuses a file without one and names the key. A fragment is a file of the form below, read after the half's own file in name order:

```text
schema: 12
airlock:
  import:
    topics:
    - topic: /battery_state
      type: sensor_msgs/msg/BatteryState
```

## One side: the peer already offers the name

```bash
ros2 airlock graph --offered -c application.yaml --state offered   # what the robot offers and you do not take yet
ros2 airlock open /battery_state -c application.yaml
```

`open` asks the running half's catalog whether the peer offers the name, writes `80-open-<name>.yaml` with the `import` entry into the file's `include_dir`, and reloads that half. The entry is permanent; with `--for <duration>` (30 s to 24 h) it carries an `expires` time and the half closes the lane when it passes. `ros2 airlock close /battery_state -c application.yaml` removes the fragment and reloads; `close --expired` removes every fragment whose entries all expired.

When the peer does not offer the name, `open` changes nothing, exits non-zero and prints what is missing with the command that adds both sides:

```text
lane topic /cmd_vel: /etc/airlock/embedded.yaml:import.topics /cmd_vel accepts it and application does not offer it now. fix: ros2 airlock open /cmd_vel --pair /etc/airlock/embedded.yaml /etc/airlock/application.yaml; if the peer's file exports it by a glob, its source may not be running
```

When neither the peer's file, a status row nor a ledger can say whether the peer offers the name (no half runs, say), `open` writes the fragment and says so: the lane forms once the peer offers it.

An entry into a protected world needs `--i-know`, because it adds a way into that world, and must name its `type` (`--type`, or taken from the ledger). The fragment is that world's own file, so the rule that a world's own files are the only authority over what enters it still holds.

## Both sides: `open --pair`

A command into a robot, or any lane neither file has yet, needs an entry in each file. When you may write both files' include directories, one command writes both:

```bash
ros2 airlock open /cmd_vel --pair embedded.yaml application.yaml --from application \
  --type geometry_msgs/msg/TwistStamped --i-know --reload
```

```text
wrote application.d/80-open-cmd-vel-….yaml: export topic /cmd_vel as /cmd_vel; wrote embedded.d/80-open-cmd-vel-….yaml: import topic /cmd_vel as /cmd_vel; permanent. Next: ros2 airlock reload --pair -c embedded.yaml -c application.yaml
```

`--from` names the world that has the source (by default it is read from the ledgers). `open --pair` writes the `export` entry into that world's directory, unless its file already offers the name by an entry or a glob, and then says `<file> already offers <name> (<entry>)`; it writes the `import` entry into the other world's directory, typed when that world is protected. It checks the pair of files with both fragments first and writes both or neither. `--for` makes both expire; `--reload` runs `reload --pair` after writing. `close <name> --pair <file A> <file B>` removes both fragments.

## Reload

Each half reads only its own file and its fragments, at start and on `SIGHUP`, and applies a valid change at once. A change of one file is a reload of that half; the other half takes no signal. A `SIGHUP` to a half whose file and fragments did not change does nothing at all.

```bash
ros2 airlock reload -c application.yaml                              # one half
ros2 airlock reload --pair -c embedded.yaml -c application.yaml      # both
```

`reload` signals each half by the `pid` in its status file, waits up to 10 s (`--timeout`) until the half's `config_epoch` moves or its `reload.rejects` rises, and prints one line a half:

```text
application: applied, config_epoch 16f09433ae9469a -> 4c1d2e0a9b8f7a61
embedded: unchanged
```

A refused reload reads `<world>: refused: <reason>. The running config stays.` with the refusal's own remedy; a half it could not reach reads `<world>: not signalled: <why>`. It exits 0 when every half applied or was unchanged, 1 when one refused, and 4 when one is not running or could not be signalled. Where the halves run in another PID namespace than yours (one container each, as on UGV OS), `reload` cannot signal them and says so; signal each half's unit by name instead.

What a reload of one half does to the pair:

- A lane whose agreed terms did not change is untouched, its latch included.
- A lane whose agreed terms changed (one file lowered a limit, say) is re-created on both halves under the new terms, a short gap. A latched lane ships its last sample again.
- A lane the other half no longer offers, or this half no longer accepts, goes on both halves.
- A change that removes, retypes or moves a `protected` entry, or changes `world.protected`, is refused in place and needs a restart of that half. `ipc.dir`, `ipc.listener` and `max_lanes` must be equal in both files and are read at start: changing them is a restart of both halves.

`airlock_half --plan` prints all of this for a candidate file before you apply it ([the reload plan](status-and-health-reference.md#the-reload-plan-plan-schema-3)): which halves need a signal or a restart, the entries added and removed, and in `no_effect[]` every limit your change would raise above what the other file states, which the stricter value keeps from taking effect.

A fragment that cannot be merged (it does not parse, holds an unknown key, declares an entry the file already declares, or breaks a rule of the merged file) refuses the reload in place when it arrives by `SIGHUP`, and the running config stays. At start the half skips it and runs without it, and its status lists it under `include_dir.fragments[]` with `state: skipped` and the reason; `airlock doctor` reports `config.fragment_refused`.

## Next

[See what crosses](see-what-crosses.md) shows the lanes the pair carries after the reload. [Harden: the airlock pattern](harden-the-airlock-pattern.md) is the shape of a pair with a protected world.
