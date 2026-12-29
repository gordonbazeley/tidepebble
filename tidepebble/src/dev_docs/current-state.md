# TidePebble — Current State

## What works

- Full 4-page watch UI: Overview (24h chart), NowNext, Then, Later.
- Phone fetches 24h of hourly `sea_level_height_msl` + `swell_wave_height` + `sea_surface_temperature` from Open-Meteo.
- Data encoded, chunked, and sent to watch reliably.
- Tide event detection (next up to 4 high/low turning points after now).
- NOW card: current tide height, rising/falling arrow, swell height (scalar), sea temp.
- Event cards (NEXT/THEN/LATER): time-to-tide, tide height, countdown.
- Overview chart: 24h line, current position dot, high/low arrows with time labels.
- Beachometer (tide bar): 6-cell fill gauge (rows drawn in pairs with a 3px gap, so each hour block reads separately) at the same size/position on the Overview and NOW pages, showing how full the current local tidal range is (not a forecast). See `decisions.md`.
- "No data available" page replaces the normal pages once synced data has run out (`prv_no_current_data`: "now" outside the fetched window, or series < 2 points). Before the first-ever sync the original empty page shows. Distinct from `s_is_stale`, which only warns.
- One-time "What's new" pop-up on the first launch after an update (`WHATS_NEW_ID`).
- App Glance: pin/launcher subtitle showing tide fill % (in/out) and sea temp, or "Tide info out of date" only when there is no usable data. Uses precomputed timed slices (20-min steps, 6h) so it tracks the app even with the phone disconnected.
- Settings: GPS mode (phone location) or manual location search via Open-Meteo geocoding.
- Units: Metric/Imperial on the phone settings page.
- Permissions declared for manifest v2 (Internet for three hosts, Location); the watch says which one to allow when a request is blocked.
- Touch: swipe up/down changes page, taps map by thirds, the What's new pop-up scrolls by finger.
- 12h/24h clock follows Pebble's own clock preference.
- Store assets present: banner (720×320), icons (48, 80, 144px), screenshots.
- Target platforms: `emery` (rect) and `gabbro` (round, Pebble Round 2 — 260×260 color touchscreen). Layout is round-aware via `PBL_IF_ROUND_ELSE`; every round-only constant collapses to Emery's original value on rect builds. Builds via `pebble build`.

## Known gaps / dead code

- **`s_swell_values` is populated but never rendered.** Per-hour swell data arrives and is parsed into the array, but no draw function reads it. The swell chart was backed out at `e8271bf`. Either delete the swell parse path or wire up a chart.
- **Double-tap handler does nothing.** `prv_tap_handler` detects a double-tap within 500ms but the second tap only calls `light_enable_interaction()` and clears the timer — no page action. Likely a WIP navigation gesture.
- **`tide_times` is an unused message key.** Declared in `package.json`, but neither `src/pkjs/index.js` nor `src/c/tidepebble.c` reads or writes it.
- **`settings-html.js` is a hand-synced copy of `settings.html`.** `src/pkjs/index.js` requires `settings-html.js`; `settings.html` is the human-editable source. Update both after settings UI changes (no generator yet; see `AGENTS.md`).
- **No mid-sequence chunk recovery.** If a chunk fails mid-transfer, `sendStatus('Tide data unavailable')` fires but the watch may hold partial stale data from the previous session alongside new partial data (offset > 0 but count never updated).
- **App Glance percent rounds up, not to nearest.** `prv_glance_reload_callback` rounds `display_percent` to the next 10% (`((x + 9) / 10) * 10`) despite reading as "round to nearest" at a glance — a computed 1-9% always shows as "10%".
- **Double-instance emulator races are still possible even with the SDK-version pin.** `run.sh`'s pin (see below) stops this repo's emulator from colliding with a *different* Pebble project's, but running `run.sh` twice concurrently for *this* repo (e.g. two terminal tabs/sessions) starts two `open_config.js` dev servers and can race pushes to the same emulator. If location/tide data on the watch looks wrong during dev testing, check for a second `run.sh`/`node open_config.js`/emulator process before assuming the app code regressed.

## Build / toolchain state

- Built with Pebble SDK 4.44 (pebble-tool 5.5.1), manifest version 2, `enableMultiJS: true`.
- **The 1.1.1 pbw committed in 059143f was built as manifest v2 without permissions**, so permission-enforcing phone apps block its network access. 1.2.0 fixes this.
- `pebble build` produces `build/TidePebble.pbw`.
- Emulator target: `pebble install --emulator emery` (or `--emulator gabbro`).
- pebble-tool keys running emulators globally by `(platform, sdk_version)`, not per-project — running this repo's emulator alongside another Pebble project that also targets `emery` will fight over the same instance unless pinned to different SDK versions. `run.sh` pins to SDK 4.44 (4.33 predates permissions) via `PEBBLE_EMULATOR_VERSION` for exactly this reason; `send_tide_message.py` also respects that env var.
- Phone companion syntax: `node --check src/pkjs/index.js`.
- No automated test suite.

## File inventory

| File | Role |
|------|------|
| `src/c/tidepebble.c` | Entire watch app (~757 lines) |
| `src/pkjs/index.js` | Phone companion: GPS, fetch, encode, send (~290 lines) |
| `src/pkjs/settings.html` | Settings UI (data-URI page, ~415 lines) |
| `src/pkjs/settings-html.js` | CommonJS string loaded by pkjs; generated copy of settings.html |
| `src/open_config.js` | Dev helper: serves settings.html over localhost pre-filled with a hardcoded `Newgale, Wales` default, pushes chosen location's tides to the emulator via `send_tide_message.py` (live-only, not persisted) |
| `src/send_tide_message.py` | Dev helper: sends a single AppMessage to the emulator and waits for ACK/NACK before exiting — `pebble send-app-message` doesn't wait for ACK and silently drops messages under load |
| `src/run.sh` | Dev helper: clean build + install to a pinned-SDK emulator, then launches `open_config.js` |
| `src/beachometer_screenshots.py` | Dev helper: pushes a synthetic tide series to the emery emulator, screenshots each scenario in `src/beachometer_annotations.md` and writes annotated PNGs to `docs/images/` (needs Pillow; emulator can wedge — re-run or restart it). Per-scenario `summary`/`summary_detail` override the label defaults; detail always sits under the summary title |
| `package.json` | Pebble metadata, message keys |
| `wscript` | SDK build rules |
| `store_assets/` | App store images (banner, icons, screenshots) |
| `resources/images/` | Watch-side image resources (menu icon) |
