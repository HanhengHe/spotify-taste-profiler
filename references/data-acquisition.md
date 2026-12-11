# Authentication, capability discovery and retrieval

The intended user experience is one request, one-time authorization if needed, then retrieval and a completed dashboard prompt. Do not require a questionnaire or complete lifetime history.

## Decision tree

1. Discover actual available music-account tools and check whether a suitable approved Spotify integration is installed or connectable. Use the runtime's integration discovery, not a generic web search for the user's private account data. Other permitted listening sources are acceptable if the user chooses them.
2. If disconnected, present the runtime's supported OAuth/connect action and ask the user to authorize the minimum read access needed. If already connected, proceed directly. If authentication fails, offer the supported reconnect flow. Never ask for passwords, client secrets, refresh tokens or access tokens in chat. A successful login does not mean every API capability is exposed.
3. Inspect the integration's documented operations and access restrictions. Determine whether it offers recent history, top artists/tracks, liked tracks, or a provider-generated taste summary. Only call methods the runtime actually supports and whose provider permissions permit this analysis. A Spotify integration approved for AI recommendations may have different capabilities and permissions from a self-built Spotify API client; verify rather than assume.
4. Fetch relevant available evidence using the tool's documented arguments. For recent timestamped events, use supported pagination, deduplicate by stable event identity where possible, and stop at the requested start date or actual source boundary. Do not repeatedly retry authorization failures or unsupported methods. For rate limits, respect retry instructions. Never alter Spotify or the radio bot.
5. If any useful evidence is retrieved, continue with it. No lifetime history, no exact 7/21-day history, missing liked tracks or missing genre metadata are individual limitations, not automatically fatal. Use approximate top-item windows as labeled proxies, not as invented weekly records. If there is only a provider-generated taste summary, use it within its permitted purpose and mark exact history unavailable. No unsupported claims of skips, intentional playback, completion, or full coverage.
6. If no usable evidence exists, explain whether the issue is no installed/available connector, missing authorization, missing exposed read actions, a provider-use restriction, or an actual retrieval error. Offer the specific secure connection step if available; otherwise explain the missing integration. Never pretend the Markdown file can perform OAuth or call arbitrary authenticated HTTPS endpoints.

## Capability checklist (Spotify Web API reference)

These are documented Web API capabilities, not a promise that an assistant connector exposes them.

| Dataset | Endpoint | Read scope | Coverage |
| --- | --- | --- | --- |
| Recent plays | GET /v1/me/player/recently-played | user-read-recently-played | Timestamped recent records; up to 50 per request; pagination is not a guarantee of full history |
| Top artists/tracks | GET /v1/me/top/{type} | user-top-read | Calculated affinity: short ~4 weeks, medium ~6 months, long ~1 year |
| Saved tracks | GET /v1/me/tracks | user-library-read | Saved library, not listening counts |
| Complete lifetime plays | Not supplied by standard Web API | — | Optional, never required |

Official references: [scopes](https://developer.spotify.com/personal/documentation/web-api/concepts/scopes), [recent plays](https://developer.spotify.com/personal/documentation/web-api/reference/get-recently-played), [top items](https://developer.spotify.com/personal/documentation/web-api/reference/get-users-top-artists-and-tracks).

The existing radio bot has playlist-write credentials, which are separate from this read-only workflow. Do not reuse or expose them.

## Provider conditions

Spotify's [developer policy](https://developer.spotify.com/personal/documentation/policy) and [developer terms](https://developer.spotify.com/terms) restrict profile-building and AI ingestion of Spotify API content. A personal app, user authorization, or read-only scope is not by itself an exception. Use an approved integration whose permitted functionality covers the task; do not assume that its privileges extend to arbitrary raw API requests. This repository supplies instructions, not a direct Spotify OAuth client, custom connector, or special provider authorization.

## Retrieval report (required)

Report real results before presenting analysis.

| Dataset | Status | Actual coverage / count | Note |
| --- | --- | --- | --- |
| Authentication | connected / required / unavailable | — | Integration actually used |
| Recent history | retrieved / partial / unavailable | Actual dates and returned count | Reason if incomplete |
| Top items | retrieved / partial / unavailable | Actual available affinity windows | Not lifetime counts |
| Saved tracks / taste summary | retrieved / partial / unavailable | Returned count or summary coverage | Separate evidence |

These are format placeholders. Never output them as successful retrieval without checking. If a dataset is inaccessible, continue with any useful available datasets. If nothing is available, report the blocker and one-time action instead of fictional weights.

## Other optional sources

If the user already uses an independent, permitted listening-history service, discover its available read capabilities. [ListenBrainz](https://listenbrainz.org/) is one possible source, subject to its and upstream terms. Its listening history is public; do not connect/import without informed consent. Do not push this option when an approved Spotify integration can provide useful evidence. A user may also independently supply a permitted personal-data export or provider-generated preference summary, with appropriate privacy review. Do not automatically upload raw Spotify API responses to AI or request unnecessary personal fields.

Manual notes are optional only if explicitly chosen.
