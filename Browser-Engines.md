# Browser Engines

Bezels runs real browser engines through Playwright: **Chromium** and **WebKit**. There is one browser process per engine, shared by every device (each page gets its own browser context, never a browser per device).

## Which engine a device uses

| Device | Engine |
|---|---|
| iPhone and iPad (any browser: Safari or Chrome) | WebKit. Every iOS browser is WebKit. |
| MacBook with Safari | WebKit |
| MacBook with Chrome | Chromium |
| Android phones, foldables, Galaxy Tab S9 | Chromium |
| Windows laptops, desktops, Surface Pro | Chromium |
| Custom devices | Chromium |

Switching browser with `set_state({ browser })` or **Shift+B** can change the engine (for example on a MacBook). The session then moves to a new page on the other engine.

## Lifecycle

- Engines launch lazily. WebKit starts only when an Apple device is opened.
- An engine shuts down after 3 minutes with no contexts (`engineIdleMs` in [Configuration](Configuration)).

## What each engine emulates

Chromium is driven through the Chrome DevTools Protocol (CDP). WebKit has no CDP, so Bezels uses Playwright's cross-engine API where one exists. Anything that needs CDP is marked **Chromium only** in the UI on WebKit devices rather than hidden.

| Feature | Chromium | WebKit |
|---|---|---|
| Viewport, DPR, user agent, touch | Yes | Yes (set when the context is created) |
| Screen orientation override | Yes | Chromium only |
| Safe-area insets (`env(safe-area-inset-*)`) | Native override | Approximated by rewriting `env(safe-area-inset-*)` rules |
| Fold posture and display features | Yes | n/a (no WebKit foldables) |
| Colour scheme, reduced motion, forced colors, print media | Yes | Yes |
| Offline | Yes | Yes |
| Network throttling (Fast 4G, Slow 4G, 3G, custom) | Yes | Chromium only |
| Disable cache | Yes | Chromium only |
| CPU throttling (4×, 6×) | Yes | Chromium only |
| Vision deficiency emulation | Yes | Chromium only |
| Idle / locked screen | Yes | Chromium only |
| Device orientation sensors | CDP override | Dispatches a `deviceorientation` event |
| Geolocation | Yes | Yes |
| Timezone and locale | Live change | Changing them rebuilds the context (reloads the page) |
| Permissions | allow / ask / block | allow / ask only |
| Live view | CDP screencast, up to 15 fps by default | Polled JPEG screenshots |
| Web Vitals | LCP, CLS, INP, TTFB, FCP, long tasks, Chromium metrics | INP and long tasks may be unavailable |
| Freeze background pages | `Page.setWebLifecycleState` | No CDP freeze |

### Live view

- Chromium streams through the ack-based CDP `Page.startScreencast`, capped at 15 fps, then sends one sharp device-resolution frame once the page settles.
- WebKit is polled with JPEG screenshots: about 6 fps right after input, 1 fps when idle. A frame is skipped while one is still in flight and dropped if unchanged. The UI labels it "live view polled".

## WebKit is close to Safari, not identical

Playwright's WebKit is close to iOS Safari but not the same. There are no iOS-only quirks, no real address-bar animation and no keyboard resize. Do a final check on one real iPhone.

## Setup

Install both engines:

```bash
npx playwright install --with-deps chromium webkit
```

`--with-deps` installs WebKit's system libraries on Linux (needs sudo). The [one-line installer](Installation#webkit-system-libraries-linux) installs only the libraries that are actually missing.

If WebKit's system libraries are missing, opening an Apple device fails with a message that names the packages, for example:

```
WebKit (iPhone/iPad/Safari) needs system libraries. Run: sudo apt-get install libevent-2.1-7t64 libavif16   (or: sudo npx playwright install-deps webkit)
```

If an engine is not installed at all:

```
webkit is not installed. Run: npx playwright install webkit
```

To skip WebKit entirely, install with `--no-webkit`. iPhone and iPad devices will not open.
