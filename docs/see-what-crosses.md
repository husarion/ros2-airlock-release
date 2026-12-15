# See what crosses: `ros2 airlock lanes` and the offer catalog

From engine 1.33.0 each half reads its own file, and a lane exists only where the file of the world that has the source offers it (`export`) and the other world's file accepts it (`import`). Two commands answer "what crosses, and why not this one": `ros2 airlock lanes` puts every lane of the pair in one table, and `ros2 airlock graph --offered` lists what the other half offers, so you can pick from it.

## Every lane in one table

```bash
ros2 airlock lanes --files embedded.yaml application.yaml
```

```text
view: files  session: unknown  worlds: embedded, application
KIND   WIRE NAME  OFFERED BY  ACCEPTED BY  STATE        TERMS
topic  /chatter   embedded    application  accepted     max_bytes=65536(exporter) class=normal(both)
topic  /cmd_vel   -           -            not_offered  -
topic /cmd_vel: not_offered: /cmd_vel: /w/embedded.yaml:import.topics /cmd_vel accepts it and /w/application.yaml does not offer it. fix: ros2 airlock open /cmd_vel --pair /w/embedded.yaml /w/application.yaml
```

Each row is one lane by its wire name, the name it has between the halves. `OFFERED BY` and `ACCEPTED BY` name the worlds whose files offer and accept it. `TERMS` lists the value in force of each limit both files may state, with the side that set it in brackets: `exporter`, `importer`, `both`, or `none` when neither side caps it. Every lane that is not carrying has a line below the table with its reason and one remedy that starts with `fix:`.

`lanes` reads what it can and prints which in `view`:

- `pair`: both halves' status files, when both are readable (the default with `-c` for both files on a running pair, or `--status <world>=<path>` twice);
- `one_half`: one half's status and its catalog through its host socket, when only one half is at hand. The rows only the other half knows are missing and the output says so;
- `files`: the two files alone, with `--files <a> <b>`. It is `airlock check <a> --peer <b>` as a table and needs no running half.

`--format json` prints the lanes document (`schema/lanes.schema.json`, document 1): `as_of`, `view`, `pair` with `worlds` and `session`, and `lanes[]`, each with `kind`, `wire_name`, `part`, `exporter`, `importer`, `names` (the lane's local name in each world), `offered`, `accepted`, `state`, `effective`, `limited_by`, `reason`, `remedy`, `reason_code` and `remedy_code`. It exits 0, 2 on a usage error and 4 when it could read neither a status nor a file.

## The reasons

A lane that does not carry has one reason, the first of these that holds:

| Reason | What it means | What to do |
| -- | -- | -- |
| `session_down:<code>` | The halves are not connected; the code is the importer's health reason | Read `airlock doctor` |
| `not_offered` | The importer's file accepts the name and the exporter does not offer it now | `ros2 airlock open <name> --pair <file A> <file B>`; if the exporter's file offers it by a glob, its source may not be running |
| `no_source` | The exporter offers it by an exact entry and nothing in its world publishes or serves it yet | Start the source; no file needs a change |
| `expired` | The entry's `expires` time has passed | Open it again |
| `type_mismatch` | The two files name different types; the lane does not exist | Make the two types equal |
| `terms_missing` | The importer asked before both halves' terms crossed; it passes | Wait |
| `refused:<reason>` | The lane was refused for one of the reasons in the [status reference](status-and-health-reference.md) | As that reason says |
| `skipped:<reason>` | A glob skipped the name (a cap, a slot, an exact entry) | As that reason says |
| `no_demand` | Accepted and idle: nothing in the importing world subscribes or calls | Nothing; it flows when something asks |
| `declined` | One file excludes the name on purpose | Nothing |
| `not_accepted` | The exporter offers it and the importer's file does not accept it | `ros2 airlock open <name> -c <importer's file>` |

The `pair` view is a rule over the two status files and the importer's catalog, so a tool that holds both computes the same reason without running `lanes`. A name the exporter's file excludes reads `declined` only for a reader that has that file (`lanes --files`, `check --peer`); a running half never reads its peer's file, so on its own it reports such a name `not_offered`.

## What the other half offers

The importing half keeps every offer its peer makes in the current session, whether its own file accepts the name or not. That is its offer catalog, served on the half's host socket to every uid the socket admits:

```bash
ros2 airlock graph --offered -c application.yaml
ros2 airlock graph --offered -c application.yaml --kind service --state offered --format json
```

Each entry has the `kind` (`topic`, `service`, `action`, or `tf` for `/tf` and `/tf_static`), the wire `name`, the `type` and `type_hash` the exporter advertised, its `qos`, `source` (false for an exact entry whose source does not run yet), `carrier` (`exact` or `glob`), and `state`: `offered` (this half's file does not accept it, or no lane exists yet), `accepted` (both halves' terms crossed) or `active`. An accepted entry also names its `local_name`, the `entry` that matched, `effective` and `limited_by`; an entry that cannot become a lane carries `refused` with its reason; one this half's file excludes reads `declined: excluded`. `peer_terms` shows the exporter's stated limits.

The catalog is the pick list for an `import` entry: find the name, then add it with `ros2 airlock open` ([Open a lane](open-a-lane.md)). What it cannot tell you:

- **Only what the other file offers.** It is the other world's `export` list applied to that world, never its whole graph. A topic that file does not export is not in it, and its absence says nothing about the other world.
- **Offers, never acceptances.** What you may send into the other world is not advertised. To find the commands a robot accepts, read its file.
- **A glob's match only while its source runs.** An exact entry is listed from the start of the session, with `source: false` until its source runs. A name offered by a glob appears when its publisher or server appears and goes when it stops.
- **Names are disclosed.** Everything a file exports by a wide glob is visible to the other half and to every uid that half's socket admits. A file keeps a name in its own world with `export.exclude`.
- **A type is a claim** until a lane is accepted and the definitions are checked.

The catalog holds at most `import.max_offers` entries (4096 by default, 16 to 65536) and reads `truncated: true` past that; a name the half's own file accepts is never dropped for the bound. The exporter bounds what it offers with `export.max_offers`. With no session it reads `session: down` and is empty, and right after a connect it reads `complete: false` until the exporter's first round of offers has arrived. A reply is cut at a whole entry under `api.max_sample_bytes`; the client follows `next` for you. A half whose world has no `api:` block serves no catalog; its status rows and `lanes` still show what it accepted.

The status file carries the catalog's counters under `catalog` (`entries`, `seq`, `complete`, `round_s`, `truncated`), and the exporter's own count under `offers` (`exact`, `standing`, `by_glob`, `accepted`, `dropped`). A dashboard that already polls the status calls the socket's `offers` operation (`schema/api_offers.schema.json`) only when `catalog.seq` moves.

## Next

[Open a lane](open-a-lane.md) adds the entries `lanes` asks for. [Debug a silent topic](debug-a-silent-topic.md) goes below the lane, into the worlds.
