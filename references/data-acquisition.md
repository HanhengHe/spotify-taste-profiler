# Automatic data acquisition

The user's expected interaction is one instruction, followed by a completed report and dashboard prompt. A preference questionnaire is not the default.

## Source discovery

1. Inspect the runtime's available listening-history tools and connected accounts. If a source is authorized for this purpose, use its documented read methods. Never assume that a GitHub link, an existing playlist-write credential, or a Spotify login in another app grants access here.
2. Confirm the data provider permits the intended AI-assisted analysis. If no permitted connected source is available, explain what is missing and how it can be configured once. Do not silently switch to manual preference notes or scrape a logged-in Spotify page.
3. If an authorized source is available, retrieve actual coverage, recent events and longer-term summaries; use available pagination and timezone bounds. If only partial coverage exists, generate a partial report and clearly identify what is missing. Distinguish explicit likes from listening frequency and never infer skips, full playback or deliberate selection when the source does not provide them.
4. Do not ask for passwords, OAuth secrets or tokens in chat. Never persist listening histories in the public repositories. Never save the resulting settings or change a playlist.

## Spotify Web API: technical capability versus permitted use

The official endpoints include:

| Endpoint | OAuth scope | Data |
| --- | --- | --- |
| GET /v1/me/player/recently-played | user-read-recently-played | Recent playback records; up to 50 per request; timestamp cursors do not guarantee complete historical coverage |
| GET /v1/me/top/artists and /v1/me/top/tracks | user-top-read | Calculated affinity, approximate 4-week, 6-month and 1-year windows |
| GET /v1/me/tracks | user-library-read | Saved tracks |

See [recently played](https://developer.spotify.com/personal/documentation/web-api/reference/get-recently-played), [top items](https://developer.spotify.com/personal/documentation/web-api/reference/get-users-top-artists-and-tracks), and [developer policy](https://developer.spotify.com/policy). The existing radio bot uses playlist-write permissions; those do not imply the scopes above.

Spotify's developer restrictions cover analyzing service/content data to build profiles and ingesting Spotify content into AI models. The updated personal developer policy published in December 2026 takes effect January 7, 2027; these restrictions also existed in prior policy. Do not assume user consent, personal use, local aggregation or a read-only token removes those restrictions. No direct Spotify API-to-AI implementation is supplied. A permitted integration would require a suitable authenticated tool and confirmation that the proposed use is allowed.

## Potential alternate source

[ListenBrainz](https://listenbrainz.org/add-data/) supports connecting music services and submitting listening events, and provides [history APIs](https://listenbrainz.readthedocs.io/en/latest/users/api/core.html) and [history exports](https://listenbrainz.readthedocs.io/en/latest/users/api/export.html). Its own [terms](https://listenbrainz.org/terms-of-service/) describe public listen data under CC0. This may provide a source of user-owned listening-event records suitable for the workflow, subject to relevant upstream and source terms. **Listening history is public on ListenBrainz.** Never connect or import a user's history there without their explicit informed choice. Do not treat third-party services as a way to evade Spotify restrictions.

This source is a proposed option, not an installed integration. Once configured, a compatible runtime could retrieve permitted listening records by username or through an authorized export, use the timestamps to compute coverage for the last 7 and 21 days and the full recorded period, and use independent permitted genre metadata if needed. All-time means all recorded history, not lifetime Spotify listening unless verified.

## Missing source response

State: "Automatic listening-data retrieval is unavailable because [specific reason]. To run this skill without a questionnaire, configure [supported authorized source/tool]. No personalized weights were generated." If a source is available but lacks a particular window, continue using the evidence it does provide.

Manual notes remain available only when requested. No automatic source is bundled with this Markdown repository.
