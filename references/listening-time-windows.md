# Listening time windows

Use the user's local calendar and an as-of date. Default to the most recent seven and 21 complete local calendar days (exclude the current partial day unless requested), and state the date ranges. If the user uses rolling hours or supplies different dates, preserve their definition and label it.

| Window | Interpretation |
| --- | --- |
| Lifetime / established taste | User's long-term self-description, not a measured complete Spotify history unless the user independently knows coverage |
| Last 6 months (optional) | Medium-term context |
| Last 28 days (optional) | Broader recent context |
| Last 21 days | Current three-week phase |
| Last 7 days | Current weekly preference |
| Days 8–21 | Earlier two-week phase, disjoint from last seven days |
| Explicit likes and dislikes | Separate evidence; not automatically counted again as listening events |

For an as-of date of December 11, 2026, complete local days are December 4–10 (7 days), November 20–December 10 (21 days), and November 20–December 3 (days 8–21).

## Interpretation rules

- Compare relative emphasis and evidence quality, not totals from unequal windows.
- If notes describe overlapping periods, do not sum them or claim independence. Do not subtract qualitative rankings to invent days 8–21 data.
- If an optional window overlaps the established or recent view, use it for context and reconciliation rather than an extra independent weight.
- Recent listening is not necessarily recent liking. Explicit user descriptions matter more than exposure.
- Identify unknown, partial, stale or contradictory observations. Do not treat missing genres as dislikes.
- When recent data is absent, use established preferences and exploration; do not claim a trend. If only recent notes exist, say long-term preference is unknown.
- If the user says they are tired of a song, distinguish song fatigue from genre fatigue. The radio bot already excludes its own recent selections; it cannot exclude every song the user heard on Spotify.
- Lifetime means the period the user actually describes. Do not substitute a limited API top-items window and call it lifetime.

## Input acquisition

Follow [data acquisition](data-acquisition.md). Automatically retrieve listening evidence from an authorized source when available; preserve actual coverage and timestamps. This repository does not supply a Spotify OAuth connector or direct API-to-AI integration. Discover approved runtime integrations and offer secure authorization if available. Approximate top-item windows and partial recent history are useful; label the actual coverage and continue even if lifetime or exact weekly history is unavailable. Manual preference notes are an explicitly selected fallback only. Do not request a questionnaire simply because a source is unavailable.
