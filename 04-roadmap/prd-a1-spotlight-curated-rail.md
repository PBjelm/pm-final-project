# PRD: A1 Spotlight Curated Rail

**Title:** A1 Spotlight Curated Rail · **Author:** Petter Bjelm · **Status:** Draft · **Target:** High-Fidelity Prototype

**Prototype:** [spotlight-prototype.html](spotlight-prototype.html)

## MoSCoW scope

Core goal: persona finds something worth watching quickly and starts playing.

**MUST**
- Single rail at top of Home above algorithmic rows
- Manually curated titles (~10-12) via config/admin list, no algorithm
- Tap a title to play with no extra step
- Rail content differs from algorithmic rows (no repeats)
- Event tracking (rail impressions, rail plays, visit play start)
- Feature flag with randomised holdout

**SHOULD**
- One-line human 'why tonight' blurb per title
- Weekly manual refresh workflow
- Guardrail dashboard (Power User sessions, search-to-play)

**COULD (V2)**
- Light segment variants (Casual Browsers vs Wanderers)
- Rotation scheduling and themes
- Curator name/byline
- Hover/detail polish and animations

**WON'T (now)**
- Personalisation/taste model (A5)
- AI 'why you'll love this' labels (A2)
- Mood picker (A4)
- Filters, badges, email digest, watch party, offline, curator profiles (A9, A3, A6, A8, A10, A7)
- Per-device layout work beyond existing home screen

Caveats: the 10-12 title count and Must/Should split are estimates to check with engineers; someone must own curation.

## 1. The Big Picture

**Vision:** Give an evening viewer one hand-picked row they can trust, so they find something worth watching in seconds instead of scrolling repeats.

**Press release:**
StreamLine today launched Spotlight, a hand-picked rail at the top of the home screen. Casual browsers, 37% of our base, told us they scroll the same recommendations over and over and close the app without watching anything (UXR-02, BUG-1091). One participant said "the quality of my evenings went down" and linked it to cancelling.

Spotlight replaces the guesswork with a short list chosen by people, each with a one-line reason to watch tonight. One tap starts playing. Our goal is to lift the share of visits that start playing from 29% to 35% within 8 weeks.

**Success metrics**
- Primary: share of visits that start playing, 29% -> 35% (+20% relative), 8 weeks.
- Guardrail: Power Users stay at 4.8x sessions/week; search-to-play stays >=34%.

## 2. The Details

### User stories
1. As a casual browser opening the app on an evening, I want a short curated rail at the top, so that I don't have to scroll to find something worth watching. **AC:** the rail is visible without scrolling; it holds 10-12 titles; no title in it appears in the rows below.
2. As a viewer, I want to start a title with one tap, so that I'm watching within seconds. **AC:** one tap from the card to playback start; no intermediate screen.
3. As a viewer unsure what to pick, I want a one-line reason on each title, so that I have a reason to choose now. **AC:** every card shows a reason of 90 characters or fewer, written by a human. (Should-have; cut first if sprint is tight.)

### Screens to build (exactly 3)
1. **Entry point, Home:** Spotlight rail above the usual rows. Elements: rail title 'Spotlight', horizontally scrolling poster cards, a 'why tonight' line under each, existing rows below.
2. **Feature core, Spotlight rail expanded:** vertical list of all 10-12 picks. Elements: poster, title, runtime, reason line, Play button, back arrow.
3. **Success, Playback start:** player begins. Elements: player with title overlay, a 'From Spotlight' tag for 3 seconds, back-to-Spotlight link.

### Functional requirements
1. The rail is the first row on Home, above all algorithmic rows.
2. It contains 10-12 manually curated titles.
3. Zero overlap between the rail and the algorithmic rows on the same screen.
4. Tapping a card starts playback in one action.
5. Events are logged: rail impression, rail play, visit play start.
6. A feature flag with a randomised holdout (e.g. 50/50) controls visibility.
7. The rail can be updated without an app release (config or admin list).
8. Power Users can still reach their usual rows by scrolling; layout order for them is unchanged apart from the new row.

### Smart behaviours (Situation -> Outcome)
- User in holdout group -> Home shows no Spotlight rail
- Curated title unavailable/removed -> Skip it, show next pick, never a blank card
- Fewer than 6 titles available -> Hide the rail entirely
- Title already in an algorithmic row -> Remove it from the algorithmic row
- User taps a card -> Start playback and log rail play
- Reason line missing -> Show the card without it

### Technical constraints (what not to build)
No external APIs, no login or account step, useState only, no backend or database, hardcoded JSON list of titles, no personalisation logic.

## 3. The Logistics

**Features out (Won't have now):** A5 personalised queue, A2 AI 'why you'll love this' labels, A4 mood picker, A9 filters, A3 hidden gem badge, A6 digest email, A8 watch party, A10 offline, A7 curator profiles.

### Edge cases
- All curated titles unavailable: hide the rail and log an alert.
- Slow load: show skeleton cards, never a blank row.
- Playback fails: show a retry message and stay on the card (BUG-1042 is a known playback issue).
- Hallucination guard: reasons are human-written only, no generated text, so nothing can claim a title is something it isn't.

### Decision log
1. Curated by humans, not an algorithm, because the retention lift so far came from human curation and the algorithm is the source of the repeats.
2. No mood step at login, because an extra step before browsing could lower play starts and breach the guardrail.

### Evals
1. Prototype test: at least 4 of 5 testers find and start a title from the rail within 30 seconds.
2. Zero repeated titles between the rail and the rows below it in all test states.
3. Guardrail triggers: any drop in search-to-play below 34% or Power User sessions below 4.8x/week for the exposed group pauses the rollout.

**Caveats:** targets (30 seconds, 4 of 5, 50/50 holdout, 10-12 titles) are proposals to adjust; 'retention lift came from human curation' is correlation from the Spotlight cohorts, not proven cause.
