# Installation

Bezels needs **Node.js 20 or newer**. It runs on Linux and macOS. On Windows, use WSL2 (Ubuntu) and install there.

There are three ways to install:

1. [One-line installer](#one-line-installer) (recommended)
2. [From source](#from-source)
3. [From npm](#from-npm)

Then [add the MCP server to Claude Code](#add-the-mcp-server-to-claude-code).

## One-line installer

Needs git and Node.js 20+.

```bash
curl -fsSL https://raw.githubusercontent.com/n1th1n-19/bezels/main/install.sh | bash
```

To read the script first:

```bash
curl -fsSL https://raw.githubusercontent.com/n1th1n-19/bezels/main/install.sh -o install.sh
less install.sh
bash install.sh
```

Before it changes anything, the installer checks requirements, shows what is already there and what it will install, and asks to continue:

| What | Size | Notes |
|---|---|---|
| Bezels source → `~/.bezels` | ~2 MB | Re-running the installer updates it (`git pull --ff-only`) |
| npm packages | ~150 MB | Playwright, MCP SDK, React, Vite |
| Chromium | ~180 MB | Android and desktop devices. Shared Playwright cache |
| WebKit | ~100 MB | iPhone and iPad devices (`--no-webkit` to skip) |
| WebKit system libraries | small | Linux only, apt + sudo, only the packages actually missing (shown before installing) |
| Build | | `dist/` and `ui/dist` (static UI, no dev server at runtime) |
| `~/.local/bin/bezels` | tiny | Launcher script |
| Claude Code MCP server | | Asks first: `claude mcp add bezels -s user …` |
| `wl-clipboard` / `xclip` | small | Optional, asks, only for `bezels shot --copy` |

Nothing outside the install directory, `~/.local/bin` and the Playwright browser cache is touched, except apt packages you approve.

Each step shows progress (download %, elapsed time). If a step fails, the installer prints the last lines of its log and the path to the full log.

### Installer options

Pass options after `bash -s --` when piping:

```bash
curl -fsSL https://raw.githubusercontent.com/n1th1n-19/bezels/main/install.sh | bash -s -- --yes --no-webkit
```

| Option | Effect |
|---|---|
| `--yes`, `-y` | Don't ask; accept the plan |
| `--dir PATH` | Install location (default `~/.bezels`, or `$BEZELS_DIR`) |
| `--no-webkit` | Skip WebKit (no iPhone or iPad devices) |
| `--no-mcp` | Don't offer to register the Claude Code MCP server |
| `--source URL` | Git URL or local path to install from (default: the GitHub repo, or `$BEZELS_SOURCE`) |
| `-h`, `--help` | Show the options |

From inside a clone, `./install.sh` installs in place (it uses the checkout instead of cloning).

### WebKit system libraries (Linux)

On Linux with apt, the installer launches WebKit once to find exactly which system packages are missing on this machine (often just two) and installs only those with `apt-get install --no-install-recommends`. If it cannot detect the list, it falls back to `npx playwright install-deps webkit`. Without apt-get, it prints a warning and you install them by hand:

```bash
npx playwright install-deps webkit
```

If you skip this step, iPhone and iPad devices will not start until the libraries are installed. The installer prints the command to run later.

### PATH

The launcher goes in `~/.local/bin`. If that directory is not on your `PATH`, the installer prints the line to add to your shell rc file:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
```

## From source

```bash
git clone https://github.com/n1th1n-19/bezels && cd bezels
npm ci
npx playwright install --with-deps chromium webkit   # --with-deps adds WebKit's system libraries on Linux (sudo)
npm run build
```

Run it with `node dist/cli.js` (for example `node dist/cli.js serve`). There is also `npm run browsers`, which runs `playwright install chromium webkit` without system dependencies.

## From npm

```bash
npx bezels serve
```

Then, once:

```bash
npx playwright install --with-deps chromium webkit
```

`bezels update` only works for git installs. For an npm install it tells you to run `npm i -g bezels@latest`.

## Optional: clipboard tools

`bezels shot --copy` copies the image to the OS clipboard. On Linux it needs one of:

```bash
sudo apt install wl-clipboard   # Wayland
sudo apt install xclip          # X11
```

macOS uses `osascript`. The web UI copies through the browser and needs neither.

## Add the MCP server to Claude Code

The one-line installer offers to do this for you (all projects, user scope). It runs:

```bash
claude mcp add bezels -s user -- node ~/.bezels/dist/mcp.js
```

If `claude` is not on your `PATH` during install, the installer prints this command instead. If you used `--dir`, replace `~/.bezels` with that path.

For a source checkout, point at your clone's build output:

```bash
claude mcp add bezels -- node /abs/path/to/bezels/dist/mcp.js
```

`bezels mcp` (that is, `node dist/cli.js mcp`) starts the same stdio server, so this form also works:

```bash
claude mcp add bezels -- node /abs/path/to/bezels/dist/cli.js mcp
```

How the MCP server behaves:

- If a Bezels daemon (`bezels serve`) is already running, the MCP server proxies to it, so you can watch Claude work in the UI.
- If no daemon is running, the MCP process runs the engine itself and serves the UI on the same port (default 4477).

See [Using with Claude Code](Using-with-Claude-Code) for the workflow.

## Update, clean up, uninstall

```bash
bezels update             # shows new commits, then: git pull, npm ci (only if the lockfile changed), browsers, rebuild
bezels update --check     # just show what's new
bezels cleanup            # temp files, orphaned thumbnails, browser revisions no project uses; old screenshots (asks)
bezels cleanup --older-than 7
bezels uninstall          # lists everything with sizes, asks per item; keeps your screenshots unless you say so
bezels stop               # stop a running Bezels (update and uninstall do this for you)
```

All of them show their plan first. `--dry-run` shows only the plan. `--yes` accepts the defaults; screenshots are never deleted by `--yes` alone (add `--all`).

- **Browsers:** Playwright's cache is shared between projects. `uninstall` and `cleanup` only remove browser revisions that no other Playwright project uses.
- **What `uninstall` keeps:** WebKit's apt libraries and Node.js. From a source checkout it also keeps the checkout itself and only offers to remove `node_modules` and the build output. `--keep-config` keeps `~/.config/bezels`.
- `uninstall` also removes the `bezels` MCP entry from Claude Code (user, local and project scopes) if it is registered.

See [CLI Reference](CLI-Reference) for every option.
