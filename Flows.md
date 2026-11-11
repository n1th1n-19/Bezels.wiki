# Flows

Most apps change screens without changing the URL, so a URL-only check stops at the first screen. A flow describes a path through the app once and replays it on every device.

```js
run_flow({
  name: "suit-roll",
  url: "http://localhost:3000",
  devices: "phones,folds,tablets",
  steps: [
    "checkpoint lobby",
    "tap PLAY DEMO", "wait PLACE BET", "checkpoint bet",
    "tap PLACE BET", { wait: { text: "You won", timeout: 20000 } }, "checkpoint result",
  ],
})
```

Each device runs in a fresh page, one at a time. Every **checkpoint** takes a screenshot and runs the [layout audit](Layout-Audits). The result contains:

- pass or fail per device, with the failing step and a screenshot of it;
- issues per checkpoint;
- one framed contact sheet per checkpoint;
- `report.html`: a devices × checkpoints grid linked to every image, ready for a pull request.

Output goes to `<shotsDir>/flows/<timestamp>_<name>/`. A hot reload in the middle of a step is waited out and the step retried once.

## Steps

Steps are strings or objects. Text matches visible text, exact match first. `{ selector }` forces a CSS selector.

| Step | String form | Object form |
|---|---|---|
| Tap (or click on non-touch devices) | `"tap PLAY DEMO"` | `{ tap: { selector: ".start" } }` |
| Wait for text | `"wait PLACE BET"` | `{ wait: { text: "You won", timeout: 20000 } }` |
| Wait for a time | `"wait 500"` | `{ wait: 500 }` |
| Wait until gone | | `{ wait: { gone: "Loading" } }` |
| Type | `"type hello"` | `{ type: "42", into: "#bet" }` |
| Press a key | `"press Enter"` | |
| Scroll | `"scroll bottom"`, `"scroll top"` | `{ scroll: 400 }` or `{ scroll: "Footer" }` (into view) |
| Hover | `"hover Menu"` | |
| Go to a path | `"goto /history"` | |
| Run JavaScript | `"eval <js>"` | |
| Change device state | | `{ state: { orientation: "landscape-left" } }` |
| Checkpoint | `"checkpoint result"` | |

`click` and `sleep` are accepted as aliases of `tap` and `wait`. Steps are validated before anything launches; an unknown step returns an error listing the valid kinds.

## Options

| Parameter | Meaning |
|---|---|
| `name` | Name of the flow. Alone, it re-runs a saved flow. |
| `url` | Start URL |
| `devices` | Devices and sets (default `phones`) |
| `steps` | The steps |
| `state` | Device state for every device, for example `{ orientation: "landscape-left" }` or `{ telegram: { enabled: true } }` |
| `rules` | Audit rule override |
| `timeoutMs` | Per-step timeout, default 15000 |

## Save and re-run

- `save_flow({ name, url, steps, devices?, state?, rules?, timeoutMs? })` stores a flow in `~/.config/bezels/flows.json`.
- `run_flow({ name })` re-runs it. `url`, `devices` and `steps` passed alongside override the saved ones.
- `list_flows()` lists saved flows.
- In the UI, the command palette (**Ctrl/Cmd+K**) lists saved flows as "Run flow: …".
- From a terminal or CI, `bezels flow suit-roll` (or `bezels flow flow.json`) exits 1 if any device fails. See [CLI Reference](CLI-Reference#bezels-flow).

## Helpers inside eval

Inside `eval` (the MCP tool or the `eval` step), `window.bezels` provides:

| Helper | Purpose |
|---|---|
| `tap(textOrSelector)` | Tap an element |
| `waitFor(textOrSelector, ms)` | Wait for an element |
| `find`, `text`, `visible`, `inView`, `rect` | Query elements |
| `overlap(a, b)` | Overlap between two elements |
| `sleep(ms)` | Wait |
| `checkpoint(name)` | Screenshot and audit the device mid-script; results come back with the eval result |

## Your own helpers

`set_helpers({ target: "http://localhost:3000", js })` saves a script that runs on every page load of that site, in every session and flow, so shared functions don't have to be pasted into each `eval`. `target` is a session id or URL. Pass `js: null` to remove it. Helpers are stored per origin in `~/.config/bezels/helpers.json`.
