# GTM Strategy & Success Dashboard

> **Module 6 · ★ Deliverable 6.** Repo file `06-launch/gtm-and-dashboard.md` — part of your submission.
> Do the lab in the **Module 6 · Exercise Guide** (linked from the Module 6 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **GTM Strategy & Success Dashboard** slide of your Module 6 final deck.

## Go-to-market summary

_A concise overview of your launch plan: channels, launch size, and overall strategy._

### Get your prior work ready

- **The feature you're launching:** A1 Spotlight Curated Rail. A hand-picked rail that replaces the repeating rows (UXR-02, BUG-1091) on Home and goes straight at play starts.
- **What your M5 experiment told you:** [To fill in with real result.] Primary metric moved from 29% to [X]% (target 35%, MDE +3 pts), p = [ ], with Power Users at [ ]x sessions/week and search-to-play at [ ]%. Decision: [ship / iterate].
- **Persona:** A paying subscriber who sets aside evenings to watch with StreamLine, closest to Casual Browsers (37% of base). They scroll repeating rows and leave without playing anything.

### Set your goal, then your audience

- **Primary GTM goal:** Engagement.
- **Why this goal:** The audience already pays, so awareness and conversion don't apply. The problem is that visits don't turn into plays (59% of browsers never play), and the feature's metric is play starts.
- **Target audience:** Casual Browsers (37% of the base) who open the app in the evening and don't start a play. Power Users (4.8x sessions/week) are excluded from messaging and protected by the guardrail.

### Size your launch

- **Launch tier:** M (targeted).
- **Justification:** It reaches 37% of the base, and Spotlight cohorts retain better at Month 1. Silence would risk the new rail going unnoticed, but there is no new price or product, so a big campaign isn't justified.
- **Launch or release?** A release with light go-to-market. It needs in-app visibility and support readiness, but not a campaign.

### Choose your top three channels and plan assets

- **Channel 1 (owned):** the in-app Spotlight rail itself, plus a short first-visit callout. It reaches the persona at the moment of misery.
- **Channel 2 (owned):** one email or push to Casual Browsers saying "tonight's picks, chosen by people". It reaches people who haven't opened the app lately.
- **Channel 3 (earned):** release notes and a short editorial post about how the picks are chosen. Low cost, and it addresses distrust of recommendations.
- No paid channel; the audience is existing subscribers.
- **Enablement & assets:** Support/CS one-pager and FAQ ("why do picks differ from my rows?"); a 30-second demo using the prototype (https://pbjelm.github.io/pm-final-project/04-roadmap/spotlight-prototype.html); a curator guide for picking titles; notice to Support about known playback issues (BUG-1042).

### Make it executable

- **Ownership:** named people, not roles. Suggested split: PM (you) for plan and metrics; engineering lead for rail, flag and tracking; designer for callout and assets; content lead for weekly curation; support lead for the FAQ. [Fill in real names.]
- **Budget & resource gaps:** no paid spend. Gaps: a named curator, since someone must own weekly picks, and the guardrail dashboard, which sits in Should.
- **Timeline:** Phase 1 beta, weeks 1-3: 50/50 holdout, internal and support readiness. Phase 2 launch moment: roll out to 100% of Casual Browsers with release notes, email and callout, once guardrails hold. Phase 3 post-launch, weeks 4-8: monitor and refresh picks weekly.

### Define how you'll know it worked

- **Success metrics:** share of visits that start playing, 29% -> 35%; rail click-to-play rate; Month 1 retention +5 pts as the lagging metric.
- **Bad signal to watch for:** high rail impressions but low rail plays means the picks or the message are off. Play starts up while Power User sessions or search-to-play (34%) drop means the rail is hurting other users.
- **Most likely post-launch decision:** iterate. Double down if lift is >= +3 pts with guardrails held; iterate on picks or placement if +1 to +3; deprioritize if no lift.

_____

## Success dashboard

| KPI | Baseline | Target | Measurement window |
|---|---|---|---|
| Share of visits that start playing | 29% | 35% | 8 weeks |
| Rail click-to-play rate | [to measure] | [set after beta] | Weeks 1-8 |
| Month 1 retention (lagging) | [to measure] | +5 pts | Month 1 after launch |
| Guardrail: Power User sessions/week | 4.8x | No drop (>= 4.8x) | Weeks 1-8 |
| Guardrail: search-to-play | 34% | No drop (>= 34%) | Weeks 1-8 |
