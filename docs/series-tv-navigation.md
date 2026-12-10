# Down navigation past Series viewing

A user reported that remote Down navigation stops at WatchGuard on a series detail page on a newer LG TV. The TV is believed to be a C4; its exact webOS and Jellyfin client versions are unconfirmed. The older LG TV did not show this behavior.

The unchanged v0.7.18 package reproduces this symptom in Chromium 141.0.7390.37 with pinned Jellyfin Server/Web 12.4.0. In a closed Series viewing panel, the hidden `+1` extras button reports a 55×55px rectangle. Jellyfin's directional focus manager selects candidates by their rectangles. The hidden button cannot receive focus, so Down leaves the highlight on the summary.

The same package passes the new navigation check in Chromium 79.0.3945.0. Its hidden extras button reports a zero-size rectangle, and Down reaches a visible native card below the panel.

The fix sets `display:none` on direct children other than `summary` while `.watchguard-series-activity` is closed. This removes hidden descendant rectangles from native navigation. It adds no key handlers or native focus-manager overrides. Opening the panel restores its normal contents. The summary, rounded focus ring, TV tab animation and other detail controls retain their existing styles.

## Regression check

The existing focus browser suite now uses remote Down to reach Series viewing, then presses Down again while the panel remains closed. It requires focus to reach a visible control elsewhere in the native detail view. The fixture includes a real extras button supplied by synthetic episode metadata. The report retains the closed button rectangles and final focused element. Historical `--baseline` rendering comparisons keep their original flow.

| Engine | Published v0.7.18 | Fixed package |
| --- | --- | --- |
| Chromium 141 | Down stays on the summary; hidden extras button is 55×55px | Down reaches a visible native card; hidden extras button is 0×0px |
| Chromium 79 | Down reaches a visible native card; hidden extras button is 0×0px | Down reaches a visible native card; hidden extras button is 0×0px |

Start a disposable fixture with `python3 tests/docker-smoke.py --serve --base-path /jellyfin --proxy`, then run `node tests/focus-browser.cjs /path/to/fixture.json artifacts/series-focus/candidate-current`. Set `WATCHGUARD_CHROMIUM79` to the checksum-verified browser executable for the old-engine run. Reports and screenshots remain under the selected output directory. Keep fixture credentials private.

Both engines passed TV, desktop and mobile focus checks with the fixed package, including open-panel extras, Back restoration, rounded focus rings and the TV tab animation. Current Chromium also passed the existing forced-colors ring check. All 307 JavaScript checks, eight catalog tests, packaged ES2019 checks, publication-copy and qualification-policy checks passed.

Published baseline ZIP SHA-256: `0268c9d705a135c250193428c140ed4a84b0b054565cca291c263b0c1faff8e4`.

Local fixed ZIP SHA-256: `ad80a397b8ed5661f1699c5f18bc46d8b6e7d674239e23eb84321219fd0dc33d`. This test package retains v0.7.18 metadata and is not a published release.

The old macOS Chromium renderer crashed during the first full run. The completed old-engine baseline and candidate runs used GPU acceleration disabled. A local driver option supplied this setting; the plugin and committed test launcher are unchanged.

These are desktop browser-engine checks with remote-key emulation. The physical LG TV still needs confirmation after installation. No version increase or release publication is part of this fix.
