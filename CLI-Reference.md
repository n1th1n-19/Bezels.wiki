# CLI Reference

The `bezels` command is a launcher for `node <install dir>/dist/cli.js`. From a source checkout, run `node dist/cli.js` instead.

Commands other than `serve`, `mcp` and the maintenance commands use a running daemon if one is up (so their sessions show in its UI), otherwise they run the engine in-process.

Run `bezels` with no command to print the help.

## `bezels serve`

Start the engine and the UI (http://localhost:4477). `bezels ui` is an alias.

| Option | Meaning |
|---|---|
| `--port N` | Port (default 4477) |
| `--watch DIR` | Reload every device when files in `DIR` change |
| `--open URL` | Open a URL at start |
| `--devices LIST` | Devices for `--open` (default `iphone-16-pro`) |

## `bezels mcp`

Start the MCP server for Claude Code over stdio. Equivalent to `node dist/mcp.js`.

```bash
claude mcp add bezels -- node /abs/path/to/bezels/dist/cli.js mcp
```

## `bezels shot`

```bash
bezels shot <url> --devices phones,folds [--framed] [--full] [--out ./shots]
bezels shot <url> --device iphone-16-pro --framed --copy
```

| Option | Meaning |
|---|---|
| `--device ID` | One device: a single screenshot |
| `--devices LIST` | Devices and sets: a contact sheet (framed by default). A single device id behaves like `--device` |
| `--framed` | Draw the device frame |
| `--plain` | No frame |
| `--full` | Full page |
| `--transparent` | Transparent background (default solid) |
| `--dark` | Dark colour scheme |
| `--landscape` | Landscape (`landscape-left`) |
| `--out DIR` | Copy the result into `DIR` |
| `--copy` | Copy the first image to the clipboard |

Prints the path of each image. Default device: `iphone-16-pro`.

## `bezels audit`

```bash
bezels audit <url> --devices all [--json]
```

Runs the layout audit across devices (default `phones`). Prints issues per device, or JSON with `--json`. Exits 1 if any error-level issue is found.

## `bezels devices`

```bash
bezels devices [--json]
```

Lists device ids with name, category, screen size, DPR and browsers. `--json` prints the full catalog.

## `bezels flow`

```bash
bezels flow <flow.json | saved-name> [--devices phones] [--url http://…] [--json]
```

Replays a flow on every device. The argument is a JSON file with the same fields as `run_flow`, or the name of a saved flow. Prints PASS or FAIL per device, checkpoint issue counts, and the path of `report.html`. Exits 1 if any device fails. See [Flows](Flows).

## `bezels stats`

Memory of a running daemon (or of an in-process engine) as JSON.

## `bezels stop`

Stop a running daemon.

## `bezels update`

Pull the latest version, reinstall what changed and rebuild. Shows new commits, then stops a running Bezels, runs `git pull --ff-only`, `npm ci` (only if `package-lock.json` changed), updates the Playwright browsers and builds.

| Option | Meaning |
|---|---|
| `--check` | Only show what's new |
| `--force` | Update even with local changes in the install directory |
| `--dry-run` | Show the plan only |
| `--yes` | Don't ask |

Only for git installs. For npm installs it prints `npm i -g bezels@latest`.

## `bezels cleanup`

Free space while keeping Bezels installed: temp files, screenshots older than N days (asks, default no), orphaned thumbnails, and browser revisions no Playwright project uses.

| Option | Meaning |
|---|---|
| `--older-than N` | Age in days for old screenshots (default 30) |
| `--dry-run` | Show the plan only |
| `--yes` | Accept the defaults |
| `--all` | With `--yes`, also delete old screenshots |

## `bezels uninstall`

Remove Bezels, its command, the Claude Code MCP entry and settings. Lists everything with sizes and asks per item.

| Option | Meaning |
|---|---|
| `--keep-config` | Keep `~/.config/bezels` |
| `--yes` | Accept the defaults (keeps screenshots) |
| `--all` | Also delete screenshots |
| `--dry-run` | Show the plan only |

Without a terminal and without `--yes`, maintenance commands change nothing.
