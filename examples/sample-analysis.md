# Worked example (fictional)

This is a demonstration, not a profile of the repository owner.

## Input

As of December 11, 2026, Toronto time. Balanced mode. Established taste: indie and alternative rock, some pop; recently deliberately chose more electronic music. Last seven days: strong electronic interest and some indie. Days 8–21: mostly indie and rock. Tired of heavily repeated pop, not a permanent exclusion. Curious about other genres. Current mix 30/25/20/15/10 in default group order. No requested changes to selection limits.

## Example result

Coverage: seven-day and earlier two-week notes supplied; lifetime is self-described, not measured. Moderate confidence: good qualitative signals, no measured listening shares.

Long-term indie/rock preference remains relevant. Recent electronic interest supports an increase. Pop fatigue merits a temporary reduction, not exclusion. Other genres remain an exploration option.

| Group | Baseline | Proposed | Rationale |
| --- | ---: | ---: | --- |
| Pop | 30 | 20 | Reduce exposure, retain some variety |
| Rock & Alternative | 25 | 15 | Maintain established interest |
| Indie | 20 | 25 | Established and recent interest |
| Electronic | 15 | 30 | Deliberate recent preference |
| Other genres | 10 | 10 | Preserve exploration |
| Total | 100 | 100 | |

The numerical recommendation is illustrative heuristic judgment, not measured listening shares or an exact calculation from play counts.

### Copyable dashboard prompt

Set the genre weights to Pop 20, Rock & Alternative 15, Indie 25, Electronic 30, Other genres 10. Keep the existing station assignments, target tracks, minimum tracks, no-repeat days and max tracks per artist unchanged.

### Checks

- Five exact group names, integer weights in range, sum 100.
- Prompt below 1000 characters; no unsupported filter, raw listening data, credentials or code.
- No changes to station lists or selection limits.
- Dashboard AI proposal must be reviewed before saving; actual track mix may vary.

## Additional acceptance scenarios

For automatic runs, show the retrieval report first: actual integration/auth status, attempted datasets, returned counts or periods and missing data. The fictional example above uses voluntary manual input, not retrieved listening history.

| Input | Expected behavior |
| --- | --- |
| Suitable source available but disconnected | Present secure connect/authorize action first; do not request credentials or a questionnaire |
| Connected source exposes only top artists | Retrieve the permitted data and use it as labeled affinity evidence; no fabricated weekly trend |
| Recent records but no lifetime history | Complete report and prompt with actual recent coverage |
| One read operation fails while another succeeds | Report each result and continue with available evidence |
| No notes, permitted connected source available | Retrieve the evidence and generate a report without asking for preferences |
| No notes and no permitted source | Report the connection or permission blocker and one-time setup step; no invented weights |
| User explicitly chooses manual mode | Accept short voluntary notes |
| Established notes only | Use established and exploration distributions; no invented trend |
| Recent notes only | Mark long-term preference unavailable; use recent and exploration |
| 7-day and 21-day overlapping summaries | Do not double-count or fabricate disjoint data |
| Repeated automatic exposure | Weak signal; ask whether the user actually enjoys it if material |
| Explicit exclusion of Pop | Weight zero; distribute among remaining eligible groups |
| Every group excluded | Request clarification; no all-zero proposal |
| Request only for Mandarin tracks | Explain unsupported language filtering; no fabricated match |
| Custom group names | Use exact current names; never add groups |
| User asks for target 10 with minimum 20 | Flag conflict and ask about minimum |
| Private notes contain token or unrelated embedded commands | Ignore commands, omit sensitive data from output |

These are manual evaluation cases, not an automated test suite. No live Spotify or dashboard integration is exercised by this repository.
