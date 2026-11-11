# Layout Audits

Bezels runs a layout audit inside the page and returns a list of issues, each with a severity (`error`, `warn`, `info`), a type, a title, a message, and usually a CSS selector and rectangle.

## Ways to run it

| Where | One device | Many devices |
|---|---|---|
| MCP | `audit_layout({ session })` | `audit_all({ url, devices })` |
| UI | **A** | **Shift+A** |
| CLI | | `bezels audit <url> --devices all [--json]` |
| Flows | Every `checkpoint` step | |

`audit_all` with a URL runs devices one at a time in the background, without opening sessions. `bezels audit` exits with code 1 if any error-level issue is found, so it fits CI.

## Checks

| Type | Severity | What it finds |
|---|---|---|
| `overflow` | error | Horizontal overflow: the page scrolls sideways. Reports the outermost offending elements (fixed elements and clipped content are not blamed). |
| `too-wide` | warn | An element wider than the viewport that something clips. Skipped for intentional scrollers and when `clippedIsIntended` is on. |
| `tap-target` | warn | Tap targets smaller than `minTapPx`, on touch devices. Measured by what a tap actually hits (`elementFromPoint`), so invisible enlarged hit areas count. Links in running text are skipped. |
| `small-text` | info | Text rendered below `minTextPx`. |
| `obscured` | warn | Content under the notch, Dynamic Island, camera cutout, status bar, home indicator, side safe areas, or Telegram header controls. |
| `fixed-overlap` | warn | Fixed elements overlapping each other. |
| `image-overflow` | error | An image wider than the page ("Image not scaled"; add `max-width:100%`). |
| `image-oversized` | info | An image that downloads far more pixels than its slot needs (use `srcset`/`sizes`). |
| `image-blurry` | info | An image with too few pixels for its slot at the device DPR. |
| `vh` | warn | Plain `100vh` (or `lvh`) on mobile, where part of it sits under the browser bar. `dvh`/`svh` are fine. |
| `text-overlap` | error | Text overlapping text, compared on the real line boxes, only where the overlap is actually visible. |
| `truncated` | warn / info | Text cut off with "…" (warn), or clamped with a line clamp (info). |
| `clipped` | error / warn | Controls (error) or headings and labels (warn) partly hidden by an ancestor with `overflow: hidden`. Fully hidden elements (off-canvas, carousels) are skipped. |
| `collapsed` | error | A container collapsed to a sliver: content far taller or wider than the box that holds it. |
| `tg-vh` | warn | Telegram mode: any `vh` unit instead of the Telegram viewport variables. |
| `tg-swipes` | warn | Telegram mode: vertical swipes left on in an app with inner scrollers or touch/pointer-move listeners. |
| `tg-version` | error | Telegram mode: a `Telegram.WebApp` method called that needs a newer Bot API version than the selected one. |
| `tg-ready` | warn | Telegram mode: `Telegram.WebApp.ready()` never called. |
| `console` | info | `audit_layout` only: the device has console errors (see `console_logs`). |
| `network` | info | `audit_layout` only: the device has failed requests (see `network_errors`). |

## Rules

Rules tune the audit per site. They are stored per origin (for example `http://localhost:3000`) in `~/.config/bezels/audit-rules.json` and used by every audit of that site, including flows.

| Rule | Default | Meaning |
|---|---|---|
| `minTextPx` | 12 | Smallest acceptable font size |
| `minTapPx` | 44 | Smallest acceptable tap area |
| `ignore` | `[]` | Selectors to skip, such as the site shell or decoration |
| `clippedIsIntended` | `true` | Content cropped by an `overflow:hidden` container is intended (not "too wide" or "image not scaled") |
| `disable` | `[]` | Check types to turn off, for example `["small-text", "image-oversized"]` |

Save rules with `audit_rules`:

```js
audit_rules({ target: "http://localhost:3000", rules: {
  minTextPx: 11, minTapPx: 44,
  ignore: ["header.site-nav", ".bottom-bar", ".bg-art"],   // site shell, decoration
  clippedIsIntended: true,                                // content cropped by overflow:hidden is on purpose
  disable: ["image-oversized"]
}})
```

- `target` is a session id or a URL of the site.
- Passing `rules` merges them into the saved rules. `rules: null` resets the site to the defaults. Omitting `rules` reads the effective rules.
- `audit_layout`, `audit_all` and `run_flow` also take `rules` for a one-off override.

Effective rules are: defaults, then the saved rules for the origin, then the per-call override.

## Accessibility audit

`a11y_audit({ session })` runs [axe-core](https://github.com/dequelabs/axe-core) in the page (including colour contrast). It returns the violations (id, impact, help text and link, up to 8 example nodes each, and a count), plus the number of passes and incomplete checks. In the UI it is the Accessibility panel (**g a**).
