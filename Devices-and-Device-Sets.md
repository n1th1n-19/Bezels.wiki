# Devices and Device Sets

Bezels ships 66 devices. Each entry records where its numbers come from (manufacturer specs, Playwright's device descriptors, Chrome DevTools' device list, or measurement). The catalog lives in `src/shared/devices.ts` and is exported to `devices.json`.

Sizes below are CSS pixels (screen, portrait) and DPR is the device pixel ratio. List them yourself with:

```bash
bezels devices          # id, name, category, screen, DPR, browsers
bezels devices --json   # the full catalog
```

The MCP tool `list_devices` returns the same list and can filter by category (`phone`, `foldable`, `tablet`, `laptop`, `desktop`, `custom`).

## Device sets

Anywhere a list of devices is accepted (`open`, `audit_all`, `screenshot_matrix`, `run_flow`, `bezels shot --devices`, `bezels audit --devices`), you can mix device ids and set names, comma-separated or as an array:

```bash
bezels shot http://localhost:3000 --devices phones,folds,ipad-mini
```

| Set | Contains |
|---|---|
| `phones` | Every device in the `phone` category (iPhones and Android phones) |
| `iphones` | Every iOS device (all iPhones) |
| `android` | Android phones (category `phone`, OS Android) |
| `folds` | Every foldable |
| `tablets` | Every tablet (iPads, Galaxy Tab S9, Surface Pro) |
| `laptops` | Every laptop |
| `desktop` | Every laptop and desktop |
| `breakpoints` | `iphone-se`, `android-412`, `ipad-mini`, `ipad-pro-13`, `laptop-1280`, `desktop-1080` |
| `telegram` | `iphone-16-pro`, `pixel-9`, `galaxy-s25`, `iphone-se` |
| `all` | Every device, including saved custom devices |

A device can also be named by its display name (case-insensitive) instead of its id. An unknown name returns an error that lists the valid sets.

When no devices are given, `audit_all`, `screenshot_matrix`, `run_flow` and `bezels audit` default to `phones`. `bezels shot` defaults to `iphone-16-pro`.

## iPhones

All iPhones run on WebKit. Browsers: Safari (default) and Chrome.

| Id | Name | Screen | DPR |
|---|---|---|---|
| `iphone-se` | iPhone SE | 375×667 | 2 |
| `iphone-13-mini` | iPhone 13 mini | 375×812 | 3 |
| `iphone-14` | iPhone 14 | 390×844 | 3 |
| `iphone-15` | iPhone 15 | 393×852 | 3 |
| `iphone-15-pro-max` | iPhone 15 Pro Max | 430×932 | 3 |
| `iphone-16` | iPhone 16 | 393×852 | 3 |
| `iphone-16-plus` | iPhone 16 Plus | 430×932 | 3 |
| `iphone-16-pro` | iPhone 16 Pro | 402×874 | 3 |
| `iphone-16-pro-max` | iPhone 16 Pro Max | 440×956 | 3 |
| `iphone-16e` | iPhone 16e | 390×844 | 3 |
| `iphone-17` | iPhone 17 | 402×874 | 3 |
| `iphone-air` | iPhone Air | 420×912 | 3 |
| `iphone-17-pro` | iPhone 17 Pro | 402×874 | 3 |
| `iphone-17-pro-max` | iPhone 17 Pro Max | 440×956 | 3 |

## Android phones

All Android devices run on Chromium. Samsung devices also offer Samsung Internet.

| Id | Name | Screen | DPR | Browsers |
|---|---|---|---|---|
| `pixel-7` | Pixel 7 | 412×915 | 2.625 | chrome |
| `pixel-7-pro` | Pixel 7 Pro | 412×892 | 3.5 | chrome |
| `pixel-8` | Pixel 8 | 412×915 | 2.625 | chrome |
| `pixel-8-pro` | Pixel 8 Pro | 448×998 | 3 | chrome |
| `pixel-9` | Pixel 9 | 412×923 | 2.625 | chrome |
| `pixel-9-pro` | Pixel 9 Pro | 410×914 | 3.125 | chrome |
| `pixel-9-pro-xl` | Pixel 9 Pro XL | 448×997 | 3 | chrome |
| `galaxy-s23` | Galaxy S23 | 360×780 | 3 | chrome, samsung |
| `galaxy-s23-ultra` | Galaxy S23 Ultra | 384×824 | 3.75 | chrome, samsung |
| `galaxy-s24` | Galaxy S24 | 360×780 | 3 | chrome, samsung |
| `galaxy-s24-ultra` | Galaxy S24 Ultra | 384×824 | 3.75 | chrome, samsung |
| `galaxy-s25` | Galaxy S25 | 360×780 | 3 | chrome, samsung |
| `galaxy-s25-ultra` | Galaxy S25 Ultra | 412×891 | 3.5 | chrome, samsung |
| `galaxy-a55` | Galaxy A55 | 384×832 | 2.8125 | chrome, samsung |
| `galaxy-a15` | Galaxy A15 | 412×892 | 2.625 | chrome, samsung |
| `galaxy-a05` | Galaxy A05 | 360×800 | 2 | chrome, samsung |
| `oneplus-12` | OnePlus 12 | 412×905 | 3.5 | chrome |
| `oneplus-nord-4` | OnePlus Nord 4 | 412×915 | 2.625 | chrome |
| `redmi-note-13` | Redmi Note 13 | 393×873 | 2.75 | chrome |
| `xiaomi-14` | Xiaomi 14 | 400×890 | 3 | chrome |
| `android-360` | Generic 360 | 360×800 | 3 | chrome |
| `android-412` | Generic 412 | 412×915 | 2.625 | chrome |

## Foldables

Foldables have a folded (cover) screen and an unfolded (main) screen. Fold states: `folded`, `unfolded`, `tabletop`, `book`. Half-open postures draw a hinge, and on Chromium they set the device posture and display-feature overrides.

| Id | Name | Folded | Unfolded | DPR | Browsers |
|---|---|---|---|---|---|
| `galaxy-z-fold-5` | Galaxy Z Fold 5 | 344×882 | 690×829 | 2.625 | chrome, samsung |
| `galaxy-z-fold-6` | Galaxy Z Fold 6 | 369×905 | 707×823 | 2.625 | chrome, samsung |
| `galaxy-z-flip-5` | Galaxy Z Flip 5 | 274×285 | 412×1006 | 2.625 | chrome, samsung |
| `galaxy-z-flip-6` | Galaxy Z Flip 6 | 274×285 | 412×1006 | 2.625 | chrome, samsung |
| `pixel-fold` | Pixel Fold | 412×797 | 841×701 | 2.625 | chrome |
| `pixel-9-pro-fold` | Pixel 9 Pro Fold | 412×923 | 791×820 | 2.625 | chrome |
| `oneplus-open` | OnePlus Open | 425×946 | 813×756 | 3 | chrome |

## Tablets

| Id | Name | Screen | DPR | Browsers | Engine |
|---|---|---|---|---|---|
| `ipad-mini` | iPad mini | 744×1133 | 2 | safari, chrome | WebKit |
| `ipad-10` | iPad (10th gen) | 820×1180 | 2 | safari, chrome | WebKit |
| `ipad-air-11` | iPad Air 11" | 820×1180 | 2 | safari, chrome | WebKit |
| `ipad-air-13` | iPad Air 13" | 1024×1366 | 2 | safari, chrome | WebKit |
| `ipad-pro-11` | iPad Pro 11" | 834×1210 | 2 | safari, chrome | WebKit |
| `ipad-pro-13` | iPad Pro 13" | 1032×1376 | 2 | safari, chrome | WebKit |
| `galaxy-tab-s9` | Galaxy Tab S9 | 800×1280 | 2 | chrome, samsung | Chromium |
| `surface-pro` | Surface Pro | 1440×960 | 2 | chrome, edge | Chromium |

## Laptops

| Id | Name | Screen | DPR | Browsers |
|---|---|---|---|---|
| `laptop-1280` | Laptop 1280 | 1280×800 | 1 | chrome, edge |
| `laptop-1366` | Laptop 1366 | 1366×768 | 1 | chrome, edge |
| `laptop-1440` | Laptop 1440 | 1440×900 | 1 | chrome, edge |
| `laptop-1536` | Laptop 1536 | 1536×864 | 1.25 | chrome, edge |
| `macbook-air-13` | MacBook Air 13" | 1470×956 | 2 | safari, chrome |
| `macbook-air-15` | MacBook Air 15" | 1710×1112 | 2 | safari, chrome |
| `macbook-pro-14` | MacBook Pro 14" | 1512×982 | 2 | safari, chrome |
| `macbook-pro-16` | MacBook Pro 16" | 1728×1117 | 2 | safari, chrome |

MacBooks with Safari selected run on WebKit; with Chrome they run on Chromium.

## Desktops

| Id | Name | Screen | DPR |
|---|---|---|---|
| `desktop-1080` | Desktop 1920×1080 | 1920×1080 | 1 |
| `desktop-1080-150` | Desktop 1080 @150% | 1280×720 | 1.5 |
| `desktop-1440` | Desktop 2560×1440 | 2560×1440 | 1 |
| `desktop-ultrawide` | Ultrawide 3440×1440 | 3440×1440 | 1 |
| `desktop-4k` | 4K @100% | 3840×2160 | 1 |
| `desktop-4k-150` | 4K @150% | 2560×1440 | 1.5 |
| `desktop-4k-200` | 4K @200% | 1920×1080 | 2 |

All desktops offer Chrome and Edge and run on Chromium.

## Custom devices

- In the UI, **g d** creates a custom device. Saved custom devices are stored in `~/.config/bezels/custom-devices.json` and appear in `list_devices` under the `custom` category.
- Anywhere a device id is accepted, `custom-<W>x<H>` or `custom-<W>x<H>@<DPR>` creates one on the fly, for example `custom-390x844@3`. Widths under 900 are treated as mobile (touch, Android Chrome user agent, DPR 3 by default); wider ones as desktop (DPR 1).
- `set_state` with `width` sets a custom viewport width on an open session.

## The realism rule

The viewport is the screen minus the status bar minus the browser bars, computed per orientation, bar state (`expanded`, `collapsed`, `pwa`), fold posture and Telegram mode. For example, the iPhone SE's 667 px screen gives a 548 px page under Safari's bars. Browser-bar heights are not published by anyone; they are measured values and are marked ≈ in the UI. iOS Safari in landscape letterboxes the page by the safe area.

## User agents

- Chrome user agents follow the Chromium that Playwright actually runs, so they don't go stale.
- Android uses Chrome's reduced user agent (`Android 10; K`). Same-size phones such as Pixel 7 and Pixel 8, or Flip 5 and Flip 6, really do share one page, as Chrome on those phones would.
- Safari, Chrome-on-iOS and Samsung Internet versions are hand-written and live at the top of `src/shared/devices.ts`.

To add or correct a device, see [Contributing](Contributing#adding-or-correcting-a-device).
