# IPTV Link update configuration

Public configuration only. No application source, credentials, or user data belong here.

Published URL: https://hardeepsasan.github.io/iptv-app-config/version.json

Edit `version.json` on the `main` branch to change the policy independently for `ios` and `tvos`.

- `latestVersion`: newest version available in the App Store. Older supported versions get a dismissible prompt. Choosing Later or opening the store suppresses that optional version for seven days on that device.
- `minimumSupportedVersion`: versions below this require an update. Keep this unchanged for ordinary feature releases. Never set it above `latestVersion`.
- `message`: short explanation displayed in the prompt.
- `minimumOSVersion` (optional): minimum OS required by the advertised release, e.g. `18.0`. Devices below this are excluded from the policy to avoid demanding an update they cannot install. Set this whenever an update raises its OS requirement.

Versions must contain one to four numeric components (e.g. `3.0`, `3.1.2`); comparison is numeric, with missing components treated as zero.

## Release procedure

1. Release the new app version and confirm it can be downloaded by the affected users in their storefronts.
2. Change only the relevant platform's `latestVersion` and `message`; add `minimumOSVersion` if needed.
3. Raise `minimumSupportedVersion` only when older versions must stop being used.
4. Commit and wait for GitHub Pages deployment. Open the published URL to verify the JSON.

Publishing and HTTP caching can delay propagation. Active apps check at launch and at most once every four hours on foreground activation. A displayed required prompt can recheck immediately with Check Again, and checks again when returning from the store.

Network errors, invalid JSON, invalid version ranges, or non-200 responses allow normal use. Required policy is not persisted across launches. This is an app UI gate, not server-side enforcement. App releases without the checker cannot be controlled by this file.

To withdraw a requirement, lower `minimumSupportedVersion`. To stop all prompts, set both version values to `0.0` for that platform. Existing required prompts clear after a successful recheck (or a failed check, by the fail-open policy).

The initial policy is 3.0 for both platforms, matching the first checker-enabled source version; it produces no prompt on 3.0 or newer.
