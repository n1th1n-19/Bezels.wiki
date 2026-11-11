# FAQ

### Is this the same as resizing a browser window?

No. Each device gets a real browser context with its screen size, DPR, user agent, touch support and mobile flag, and the viewport is the screen minus the status bar and browser bars for the current orientation, bar state and fold posture. iPhones and iPads run WebKit, not Chromium pretending to be Safari.

### Is WebKit the same as iOS Safari?

Close, but not identical. There are no iOS-only quirks, no real address-bar animation and no keyboard resize. Do a final check on a real iPhone. See [Browser Engines](Browser-Engines).

### Does it measure real-device performance?

No. It's emulation: no real GPU, fonts or performance of the actual phone. CPU and network throttling are available on Chromium devices.

### Where do the device sizes come from?

Each device has a `source`: Apple specs and HIG, manufacturer panel resolution divided by the default DPR, Playwright's device descriptors, or Chrome DevTools' device list. Browser-bar heights are measured values and are marked ≈. See [Devices and Device Sets](Devices-and-Device-Sets).

### Can I add my own device size?

Yes. Use **g d** in the UI, or use an id like `custom-390x844@3` anywhere a device is accepted. See [Devices and Device Sets](Devices-and-Device-Sets#custom-devices).

### Can I test `localhost`?

Yes. `http://localhost:*` URLs work in `open`, the UI and the CLI.

### Why do two phones share a page?

Android uses Chrome's reduced user agent, so same-size phones with the same state (for example Pixel 7 and Pixel 8) really are identical to a website. Bezels opens one page for them, as Chrome on those phones would behave. Telegram pages are never shared.

### Why aren't all my devices live?

To keep memory low, only the focused device (plus a Compare partner) is live. Others are frozen and later closed; a closed page reopens at the same URL and scroll position. The live limit and memory budget are in [Configuration](Configuration).

### How much memory does it use?

The README's benchmark on the author's machine: idle 88 MB, one live device 240 MB, a 10-device matrix 388 MB. Press **Shift+M** in the UI or call `stats` for current numbers.

### Do I need Claude Code?

No. The web UI and the CLI work on their own. The MCP server is an extra way in.

### Can I use it in CI?

Yes. `bezels audit` exits 1 on error-level issues, and `bezels flow` exits 1 if any device fails. The project's own CI runs both engines on Ubuntu. See [CLI Reference](CLI-Reference).

### Is my data sent anywhere?

No telemetry. Nothing leaves your machine except the page loads you ask for. The server binds to `127.0.0.1` only. See [Architecture](Architecture#security).

### Does the Telegram mode replace testing in Telegram?

No. It's a mock. Do a final check in real Telegram with the test environment and a test bot. See [Telegram Mini Apps](Telegram-Mini-Apps).

### Is there a desktop app?

There is an experimental Tauri wrapper that has never been built or tested. The web UI is the supported interface. See [Desktop App](Desktop-App).

### Does it work on Windows?

Through WSL2 (Ubuntu). The installer exits on other systems than Linux and macOS.
