# WatchGuard v0.7.19 preparation

This release includes the series-detail remote navigation fix from [PR #77](https://github.com/MajorSchloch/jellyfin-plugin-watchguard/pull/77). Hidden controls inside a closed Series viewing section no longer block Down navigation to the native controls below it.

See [behavior and browser validation](series-tv-navigation.md), [publication copy](releases/v0.7.19.md), and the current [preparation status](../release-preparation.md). The earlier browser evidence identifies the fix package before this version increase. It is not qualification evidence for the v0.7.19 package.

The direct upgrade baseline is published v0.7.18. The minimum ABI remains 12.2.0.0. The existing focus ring, open-panel controls and TV tab animation remain intact.

After merge, the existing workflow qualifies the exact master package under the [current policy](qualification-policy.md). Publication follows the existing release-environment approval. The published catalog changes only after the workflow verifies the public package.

## Local release checks

The version increase passed 376 backend tests, 307 JavaScript tests, 141 Python tests and eight catalog tests. Publication-copy, qualification-policy and packaged ES2019 checks passed. The release plan selects published v0.7.18 as the direct upgrade baseline.

Two package builds produced identical ZIP bytes. The ZIP contains only the runtime DLL and LICENSE.

ZIP SHA-256: `617eb453f4fca57f5fffea87e277523ef8748576868597c831356772d28280fb`.

DLL SHA-256: `53df779f479aa5cf93045de6a94eea24c6e6bd5f96b3f3223cf4dfff11cf7c31`.

The complete qualification matrix must still pass on the exact merged master package.

## Physical-TV confirmation

After installation on the affected LG TV, open a series and use Down to reach Series viewing. Keep the section closed and press Down again. Confirm that the highlight reaches the season card or another native control below it.

Open Series viewing and check its available controls. Close it with Back, then confirm that Down can leave it again. Record the exact TV model, webOS version and Jellyfin client version if navigation still stops. Physical-TV confirmation remains outstanding.
