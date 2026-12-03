# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

_A high-level validation strategy to test your hypothesis before full-scale development._

### A/B Experiment Brief: StreamLine (B2C)

#### Parameters

| Parameter | Value |
|---|---|
| Feature under test | A1 Spotlight Curated Rail: a hand-picked rail of 10-12 titles at the top of Home, above the algorithmic rows, with one-tap play |
| Persona | A paying subscriber who sets aside evenings to watch, closest to Casual Browsers (37% of base) |
| Expected outcome | More visits end in a play instead of a scroll-and-leave |
| Primary success metric | Share of visits that start playing |
| Baseline rate | 29% |
| Guardrail metric | Power Users' sessions/week |
| Guardrail boundary | Stay at 4.8x. Investigate if it drops by more than 0.2 (about 4%). |
| Second guardrail | Search-to-play >= 34% (investigate on any drop below) |
| Minimum Detectable Effect | +3 points (29% -> 32%, about +10% relative) |
| Sample size per arm | About 3,700 visits (alpha 0.05, 80% power) |
| Traffic split | 50/50, randomised by user |
| Test duration | 14 days, covering 2 full weekly cycles. Extend until each arm reaches the sample size. |
| Significance threshold | p < 0.05, two-sided |

#### Control vs. Variant

- **Control (A):** Current Home screen with the algorithmic rows only and no Spotlight rail.
- **Variant (B):** The same Home with the Spotlight rail as the first row. It holds 10-12 hand-picked titles that don't repeat in the rows below, and a tap on a title starts playback.
- **Held constant (isolation check):** The algorithmic rows, search, playback, pricing, app version and platform mix. Only the rail changes. No other launches or promotions run during the test.

#### Hypothesis

> I believe that adding a hand-picked Spotlight rail at the top of Home for Casual Browsers who open the app in the evening will result in more visits that start playing, as measured by a +3 point (minimum) change in share of visits that start playing (baseline 29%) within 14 days. We will protect Power User sessions (4.8x/week) and search-to-play (>= 34%) throughout the test.

#### Shipping criteria

> We will ship if the share of visits that start playing improves by >= 3 points at p < 0.05 and search-to-play does not reach below 34% after 14 days. Power User sessions must also stay at or above about 4.6x.
>
> We will iterate if direction is positive but lift is below the MDE.
>
> We will kill if the primary metric shows no improvement or moves negatively.
>
> The read date is fixed at the end of day 14 (or when both arms reach the sample size, whichever is later), no results reviewed before this date.

_____

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | Adding a hand-picked Spotlight rail at the top of Home for evening Casual Browsers raises the share of visits that start playing by at least 3 points (baseline 29%) within 14 days. |
| Experiment design (A/B, etc.) | A/B, 50/50 randomised by user, 14 days, about 3,700 visits per arm. Control: current Home. Variant: Home with Spotlight rail first. |
| Primary metric | Share of visits that start playing (29% baseline, MDE +3 points) |
| Guardrail metric | Power User sessions/week stay at 4.8x (investigate on a drop of more than 0.2); search-to-play >= 34% |
| Decision rule (ship / kill / pivot) | Ship: >= +3 points at p < 0.05, search-to-play not below 34%, Power User sessions >= about 4.6x. Iterate: positive but below MDE. Kill: no improvement or negative. |

## Findings & decision _(after running it)_

_____
