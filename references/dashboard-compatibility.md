# Dashboard compatibility

Companion: [spotify-radio-bot](https://github.com/HanhengHe/spotify-radio-bot). Contract checked against [config.json](https://github.com/HanhengHe/spotify-radio-bot/blob/main/config.json), [validation.mjs](https://github.com/HanhengHe/spotify-radio-bot/blob/main/dashboard/src/validation.mjs), and [worker.mjs](https://github.com/HanhengHe/spotify-radio-bot/blob/main/dashboard/src/worker.mjs) on December 11, 2026. Recheck the current contract if available; do not assume a fork or deployment uses these defaults.

## Default groups

| Exact name | Default relative weight |
| --- | ---: |
| Pop | 30 |
| Rock & Alternative | 25 |
| Indie | 20 |
| Electronic | 15 |
| Other genres | 10 |

These are station-based groups, not exact genre classification for every song. Other genres contains multiple distinct formats; never promise a specific style through that group alone. The AI suggestion endpoint must preserve all existing group names and station assignments. Station lists can be edited manually in the dashboard but are outside this skill's scope.

## Supported settings

| Setting | Constraint | Default |
| --- | --- | ---: |
| Group weight | integer 0–100; at least one positive | see above |
| target_tracks | integer 1–100 | 100 |
| min_tracks | integer 1–target_tracks | 20 |
| no_repeat_days | integer 1–365 | 30 |
| max_tracks_per_artist | integer 1–100 | 2 |

The dashboard accepts relative weights, but the skill normalizes to 100 for readability. Do not change selection limits unless explicitly asked. If a requested target falls below the existing minimum and the user has not specified how to reconcile, ask rather than silently lower the minimum.

## Unsupported

Language, individual artist inclusion/exclusion, album, era, release year, BPM, mood, exact subgenre and guaranteed track/genre ratios are not available filters. There is no ability to query the user's whole Spotify listening history or exclude songs heard outside the bot. Never insert unsupported requirements into the dashboard prompt; mention them separately in the analysis. Do not invent station IDs or promise source coverage. If a broad approximation is possible, label it and obtain agreement if the user's request hinges on the unsupported filter.

## Output contract

The dashboard input accepts 1–1000 characters. Send plain natural language, not code or JSON, with every existing group's exact name and desired integer weight. Request preservation of station assignments and all unrequested selection limits. Do not include user history, identifiers, secrets, unsupported constraints or commands to save/dispatch. The dashboard model generates a validated config proposal; the user reviews and applies it.

Example:

> Set the genre weights to Pop 20, Rock & Alternative 15, Indie 25, Electronic 30, Other genres 10. Keep existing station assignments, target tracks, minimum tracks, no-repeat days and max tracks per artist unchanged.

In the dashboard: Suggest changes → verify proposed weights and unchanged settings → Apply proposal to editor → Save settings. The user may select Fetch now after saving if desired. A workflow dispatch is not confirmation of a successful refresh.
