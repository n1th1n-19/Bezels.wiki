# Contributing

The most valuable contributions are **accurate device data** and **real-device comparisons**.

## Building from source

Requires Node.js 20+ and git.

```bash
git clone https://github.com/n1th1n-19/bezels && cd bezels
npm ci
npx playwright install --with-deps chromium webkit   # --with-deps installs WebKit's system libraries (Linux, needs sudo)
npm run build
npm test            # unit + Chromium and WebKit end-to-end
npm run bench       # memory benchmark
node dist/cli.js serve   # UI at http://localhost:4477
```

For UI work, run `node dist/cli.js serve` in one terminal and `npm run dev:ui` in another. Vite on port 5173 proxies to the engine.

### npm scripts

| Script | What it does |
|---|---|
| `build` | Compile TypeScript to `dist/` and build the UI to `ui/dist` |
| `build:core` | TypeScript only |
| `build:ui` | UI only |
| `dev:ui` | Vite dev server for the UI |
| `serve` | `node dist/cli.js serve` |
| `test` | Build the core and run `node --test dist/test/*.test.js` |
| `bench` | Build the core and run the memory benchmark |
| `browsers` | `playwright install chromium webkit` |
| `devices:json` | Regenerate `devices.json` |

### Tests

`npm test` runs the self-checks in `src/test/`. CI runs them on Ubuntu with both engines:

- viewport numbers against Playwright's hardware measurements;
- foldables;
- Telegram layout and initData signing;
- frame SVG sanitising (page-controlled colours can't inject markup);
- keymap conflicts;
- an end-to-end audit of `test/fixture` on Chromium, and the same on an iPhone with WebKit;
- audit checks (overlap, ellipsis, cut-off control, collapsed box) and the cases that must not be flagged;
- the memory budget never closing busy pages;
- flows and eval helpers.

CI also runs the memory benchmark, renders a contact sheet of the fixture, and tests the one-line installer piped through `bash` exactly as users run it.

## Adding or correcting a device

Devices live in `src/shared/devices.ts`. Every entry needs a `source`:

- **CSS size and DPR:** the manufacturer's panel resolution ÷ the default `window.devicePixelRatio`, or Playwright's `deviceDescriptors`, or Chrome DevTools' device list. Say which.
- **Browser-bar heights:** nobody publishes these. Measure on a real device: `screen.height - innerHeight - statusBar` with bars expanded and after scrolling. Note the OS and browser version in the PR.
- **Safe areas and cutout:** Apple's HIG for iPhones; on Android, `env(safe-area-inset-*)` measured with `viewport-fit=cover`.

Then run `npm test` (it checks viewport maths against Playwright's measured iPhones) and `npm run devices:json`. If you have numbers but no PR, use the **Device correction** issue template.

## User-agent strings

Chrome user agents follow the running Chromium automatically. These are hand-written and need bumping when a major version ships:

- Safari `Version/26.0` and the frozen `iPhone OS 18_6`;
- `CriOS/…` for Chrome on iOS;
- `SamsungBrowser/…`.

All of them live at the top of `src/shared/devices.ts`.

## Telegram Mini Apps

The mock follows [core.telegram.org/bots/webapps](https://core.telegram.org/bots/webapps). When a Bot API version adds methods, update `TG_MIN_VERSION` / `TG_VERSIONS` in `src/shared/telegram.ts` and the mock in `src/core/telegram.ts`.

## Rules of the road

- Keep the memory rules (see [Architecture](Architecture#memory-rules)): no browser per device, no full-size images kept in memory, buffers capped. `npm run bench` must stay green.
- Engine features that only work in Chromium must show the **Chromium only** badge on WebKit devices, not disappear.
- Every new action needs an entry in `src/shared/keymap.ts` and a method in `src/core/rpc.ts`, so it's reachable from the keyboard, the palette and MCP.
- Small PRs, with a test in `src/test/` when logic changes.

## Releasing

Releases are published by GitHub Actions (`.github/workflows/release.yml`), never from a laptop:

```bash
npm version patch          # or minor / major: bumps package.json, commits, tags vX.Y.Z
git push --follow-tags     # the tag triggers: tests (Chromium + WebKit) → npm publish with provenance → GitHub release
```

npm metadata (description, README, keywords) only changes on npm when a new version is published.

## Reporting

- Bugs: [issues](https://github.com/n1th1n-19/Bezels/issues) (bug template).
- Device numbers: the **Device correction** issue template.
- Security issues: privately through GitHub → Security → Report a vulnerability.
