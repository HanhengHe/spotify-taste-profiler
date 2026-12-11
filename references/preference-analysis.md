# Preference analysis

The goal is discovery aligned with genuine preference, not predicting which song Spotify will play next.

## Evidence hierarchy

| Signal in the user's own notes | Treatment |
| --- | --- |
| Explicitly loves / seeks out a style | Strong positive |
| Deliberately chose or revisited music | Positive |
| Enjoyed a full session | Moderate positive |
| Merely heard repeatedly / automatic playback | Weak evidence; not a vote by itself |
| Explicit dislike or skip due to dislike | Negative |
| Tired of overexposure | Temporary discovery penalty, not necessarily dislike |

A skip caused by interruption, a shared account, background music or a playlist looping is ambiguous. Do not infer intention from frequency alone. Separate permanent exclusions from temporary fatigue. No assumptions about particular artists or genres from unrelated user context.

## Suggested heuristic

Use qualitative strength or user-provided relative shares. Do not manufacture play counts or imply statistical precision. For qualitative notes, rank the groups within each evidence window using a transparent ordinal scale (strong 3, moderate 2, weak 1, neutral/unknown 0); normalize positive scores within that window into a distribution. Only use this numerical mapping as a heuristic. Unknown is not dislike, and a window with no positive signal is unavailable.

Build established distribution L from long-term notes. Build recent distribution R from disjoint periods: 60% last seven days, 40% days 8–21 if both available. If only one recent period has evidence, use that period and identify the missing portion. If the user gives only a combined 21-day summary plus a seven-day impression, use the seven-day impression as qualitative refinement of the combined summary, not two independently measured samples.

Build exploration distribution E from supported, non-excluded genres the user expresses curiosity about; otherwise spread exploration across eligible groups with less positive exposure, without treating unknown as disliked. Use a broad mix if evidence is thin. If user expressly excludes a group, assign it zero throughout.

| Mode | L | R | E |
| --- | ---: | ---: | ---: |
| Balanced | 0.50 | 0.30 | 0.20 |
| Recent mood | 0.25 | 0.60 | 0.15 |
| Break the bubble | 0.30 | 0.20 | 0.50 |

Blend the available distributions; renormalize the coefficients of available components to sum to one. Without any actual taste evidence, request notes rather than using exploration alone. Reduce weights for fatigue modestly (e.g. up to 25% relative reduction, then redistribute proportionally among eligible alternatives). Respect explicit user instructions over heuristic defaults.

For low confidence, prefer a small adjustment around the current baseline: ordinarily no more than 10 percentage points per group per run, unless an explicit exclusion or user request overrides it. Normalize baseline weights to percentages if they do not total 100. If constraints conflict, disclose the conflict and prioritize explicit user requests. For moderate/high confidence, larger shifts are reasonable when supported by the notes.

Round to integers using largest remainders: take floors, then give leftover points to the largest fractional remainders, using existing group order to break ties. Do not add points to excluded groups. Verify total 100 and at least one positive value. If all groups are excluded, request clarification.

## Confidence

High = clear explicit preferences and well-covered recent and established notes; moderate = clear preferences with incomplete coverage; low = sparse, ambiguous or mostly passive observations. These are evidence-quality labels, not probabilities or calibrated confidence scores.

Report uncertainty in analysis; send only final actionable weights to the dashboard. Reassess after the user has actually listened to discoveries. A lack of new evidence is not a reason to change the mix every week.
