# Status

**Version:** 1.13.1-share · **Updated:** 26/12/2026

| Check | Result |
|---|---|
| Lint, types, build | Passed |
| Message Presets tests | Passed, 205 of 205 |
| Starts in a mock client with all 11 commands | Passed |
| On a phone | **Not run** |

The fuller test against a pretend Discord was run on the original 1.13.1, not on this build.

## Known limits

- Some server details may be missing on Android.
- In `/serverstats`, Back keeps the rows you opened but starts at the top.
- Very long copies may fail. Export handles them.
- Permissions can take about a second on huge servers.
