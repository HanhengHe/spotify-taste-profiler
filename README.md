# spotify-taste-profiler

> Another AI-generated project for people who want to discover music, not teach Spotify that whatever it keeps playing must be their favorite.

A Markdown-only AI skill that turns your own music preferences into a short, copyable prompt for [spotify-radio-bot](https://github.com/HanhengHe/spotify-radio-bot)'s Radio Discovery dashboard. It compares established taste with your recent seven-day and three-week preferences, without confusing repeated exposure with genuine enjoyment.

## Companion project: spotify-radio-bot

[spotify-radio-bot](https://github.com/HanhengHe/spotify-radio-bot) is the Python playlist engine and optional Cloudflare-hosted Radio Discovery dashboard. It fetches public SiriusXM airplay metadata and refreshes a single Spotify playlist through GitHub Actions. This skill is its optional preference-analysis companion: it turns your own listening observations into a prompt for the dashboard's AI music assistant. Review and save the proposed settings yourself; the skill never changes Spotify or the bot directly.

- [Radio bot setup and dashboard documentation](https://github.com/HanhengHe/spotify-radio-bot#optional-interactive-dashboard--setup-and-usage)
- [Dashboard deployment guide](https://github.com/HanhengHe/spotify-radio-bot/blob/main/dashboard/README.md)

## Quick start

**Authentication → capability discovery → fetch available data → coverage report → dashboard prompt.** See [data acquisition](references/data-acquisition.md). Use an approved Spotify integration first if it exposes relevant authorized read operations. If authorization is needed, present the available secure connection step. Partial history is enough; complete lifetime history is not required. A Markdown skill does not install a connector or create OAuth credentials, and the provider's terms still apply. Manual mode is optional, not a default questionnaire.

1. Open ChatGPT or another assistant that can read this repository. Ask it to read [SKILL.md](SKILL.md) and its linked references. Alternatively, paste those files into your chat or load them into a compatible Agent Skills runtime.
2. Ask the assistant to discover Spotify or another authorized source, request secure account authorization if needed, inspect the actual read capabilities and fetch all relevant permitted evidence available. It should report what was fetched and continue with partial data. If no usable evidence is available, it should identify the specific blocker and setup action. Use the [input template](templates/preference-input.md) only if you explicitly prefer manual mode.
3. Ask for a balanced, recent-mood, or break-the-bubble discovery prompt.
4. Copy the generated prompt into the **AI music assistant** in your existing radio dashboard, select **Suggest changes**, review the proposed weights, apply the proposal to the editor, and explicitly save. Use **Fetch now after saving** only if you want another live refresh.

Example invocation:

> Read https://github.com/HanhengHe/spotify-taste-profiler/blob/main/SKILL.md and follow its references. Generate a balanced discovery prompt using automatically retrieved, authorized listening evidence. Do not ask me to describe my taste; report any missing connection instead. Compare my long-term taste, last three weeks and last seven days. Keep the radio bot's existing selection limits and station lists.

## How it works

```mermaid
flowchart TD
    A["Authorized listening source / optional manual notes"] --> B["Markdown skill / AI assistant"]
    C["Current radio bot configuration (optional)"] --> B
    B --> D["Preference summary + five recommended genre weights"]
    D --> E["Copyable dashboard prompt"]
    E --> F["Existing Radio Discovery dashboard: AI suggestion"]
    F --> G["User reviews and saves"]
    G --> H["Existing GitHub Actions refreshes one Spotify playlist"]
```

| Mode | Established taste | Recent preferences | Exploration |
| --- | ---: | ---: | ---: |
| Balanced (default) | 50% | 30% | 20% |
| Recent mood | 25% | 60% | 15% |
| Break the bubble | 30% | 20% | 50% |

These are heuristic planning weights, not measured listening percentages. Missing evidence is handled explicitly; the skill does not invent listening history.

## Example dashboard prompt

> Set the genre weights to Pop 20, Rock & Alternative 15, Indie 25, Electronic 30, Other genres 10. Keep the existing station assignments, target track count, minimum tracks, no-repeat days and per-artist limit unchanged.

See the [worked example](examples/sample-analysis.md) for the reasoning, missing-data behavior and review checks.

## Files

| File | Purpose |
| --- | --- |
| [SKILL.md](SKILL.md) | Portable entry point and instructions |
| [Data acquisition](references/data-acquisition.md) | Connection-first behavior, limitations and source options |
| [Preference analysis](references/preference-analysis.md) | Evidence, weighting and diversification |
| [Listening time windows](references/listening-time-windows.md) | Lifetime, seven-day, 21-day and optional other periods |
| [Dashboard compatibility](references/dashboard-compatibility.md) | Exact supported controls and validation |
| [Preference input](templates/preference-input.md) | Private notes template |
| [Sample analysis](examples/sample-analysis.md) | Fictional example and acceptance checks |

## Setup, privacy and limitations

No installation, Python, server, database, new API key, Spotify authorization or scheduled job is required. A Markdown skill does not grant access to a Spotify account or run automatically. The acquisition-first version requires a connected source and an assistant with suitable read tools. No direct Spotify API-to-AI implementation is provided, and raw Spotify streaming exports are not automatically uploaded to AI. Check [Spotify's Developer Policy](https://developer.spotify.com/policy) before building any future integration; personal use does not automatically waive platform restrictions.

Keep your actual notes out of this public repository, including issues and commits. Do not provide tokens, account identifiers or raw export files to this skill. Chat privacy depends on the assistant you use. Only send the resulting abstract genre weights and settings to the dashboard.

The current radio bot is station-based, not a track-level recommender. It cannot enforce specific artists, languages, release years, moods or subgenres as filters. Its actual genre mix may differ from the requested relative weights due to the available airplay feed and repeat exclusions. No playlist or config changes are performed by this skill.

This project is unofficial and not affiliated with Spotify or SiriusXM.
