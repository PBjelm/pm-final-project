# Hypothesis & Success Metrics (Module 3)

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> Do the lab in the **Module 3 · Exercise Guide** (linked from the Module 3 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.

## Pre-work · Hypothesis check

- **Role , who you are solving for (from M2):** A paying subscriber who sets aside evenings to watch with StreamLine.
- **Goal , what this user is ultimately trying to achieve:** Find something worth watching quickly so the evening feels well spent.
- **Friction / moment of misery , the specific pain blocking their goal:** They scroll rows of repeating recommendations (UXR-02, BUG-1091) and close the app without playing anything. Tom says "the quality of my evenings went down". He is the one participant linking this to cancelling.
- **Current workaround , the external tool or manual process they rely on (M2):** YouTube or DVDs (UXR-08, UXR-01). A curated competitor service that hand-picks films (UXR-04). Letterboxd and Reddit are not supported by the research data.
- **Problem Hook , your one-sentence framing of the business crisis (M1):** We must make our catalogue an advantage again by fixing the moment viewers open the app wanting to watch something and leave without choosing.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** For viewers who open StreamLine wanting something good and leave without choosing, Spotlight offers a small, regularly refreshed selection, each title with a clear reason to watch it now, so choosing takes minutes and feels right. It needs to launch now, because every session that ends with nothing played teaches viewers to look elsewhere, at a time when engagement is already flattening.

## Read your data snapshots

- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** Partly confirms. The funnel supports my M2 friction: 59% of browsers never start playing, and search-to-play fell from 41% to 34%. It diverges in that the steepest loss is after play starts (29% -> 11% reaching 30+ minutes), so the problem is not only choosing but also whether the choice satisfies. The data shows where viewers drop off, not why, so I still rely on the interviews for the cause.
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0->1 drop suggests about the onboarding experience your persona described as frustrating.:** Retention aligns with the workaround: viewers who can't choose leave, and Spotlight cohorts keep more of them. The Month 0 to 1 drop suggests new subscribers hit the choosing problem early, before a habit forms. My M2 persona was an established viewer, so this is a gap to test, for example with new-subscriber interviews or first-session data.
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** My persona maps best to Casual Browsers. The Wanderer data (61% trending, low LTV) is consistent with decision fatigue but doesn't prove my persona's misery, and Wanderers aren't who I interviewed. The Casual Browser churn improvement (14 points) supports my pain point. I'd validate with Wanderers before treating them as the same problem.
- **Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:** (not filled in)
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:** (not filled in)
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:** (not filled in)

## Step 3 · Craft your hypothesis

- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** Tom (UXR-04): "the quality of my evenings went down." Viewers scroll rows of repeating recommendations (UXR-02, BUG-1091) and close the app without playing anything (UXR-01, 08).
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** Only 29% of homepage visitors start playing, so 59% of browsers (71% -> 29%) never do. Search-to-play fell from 41% to 34%, and 30+ minute sessions fell from 19% to 11%. Spotlight cohorts retain 74 to 79% at Month 1 vs 63 to 68% for full-library cohorts.
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** Role: a paying subscriber who sets aside evenings to watch with StreamLine (closest to Casual Browsers, 37% of base). Goal: find something worth watching quickly so the evening feels well spent. Friction: scrolls repeating rows and leaves without playing anything.
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** Viewers open StreamLine wanting something good but can't choose from repeating, untrusted rows, so they leave without playing.
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** More sessions end with a play, which builds a habit and lowers churn. Casual Browsers' churn fell 14 points when exposed to Spotlight. This protects subscription revenue and the value of the 15,000-title library.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** Share of sessions that start playing (baseline: 29% of homepage visitors). Target: Spotlight-exposed Casual Browsers reach 35%+. Supporting: Spotlight-to-play conversion.
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** Power User retention and weekly sessions (4.8x) must not drop. Also keep search-to-play at or above 34% so curation doesn't hurt people who know what they want.
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** 8 weeks or 2 full monthly cohorts, using a randomized holdout. Proceed if play starts rise by 6+ points and Month 1 retention improves by 5+ points with the guardrails intact. Pivot if play starts rise but retention doesn't. Kill if neither moves.
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** We believe that a curated Spotlight selection for Casual Browsers will lift play starts by 20% (29% -> 35%) within 8 weeks, while protecting Power User retention and search-to-play.

**Full hypothesis (template form):** Based on Tom's "the quality of my evenings went down" (UXR-04) and the funnel showing only 29% of homepage visitors start playing (with search-to-play down from 41% to 34%), I believe that replacing repeating recommendation rows with a small, regularly refreshed Spotlight selection that gives each title a clear reason to watch now for paying subscribers who set aside evenings to watch with StreamLine (Casual Browsers) will result in more sessions that start playing and lower churn, as measured by a 20% relative increase (29% -> 35%) in the share of visits that start playing. I will protect Power User retention and weekly sessions, and search-to-play (34%), and will make a go/no-go decision after 8 weeks (two full monthly cohorts) with a randomized holdout.

## Success metrics

| Metric | Type | Target | Why it matters |
| --- | --- | --- | --- |
| North-star: Month 1 subscriber retention (Casual Browsers) | Lagging outcome | +5 pts vs holdout (baseline 63-68% for full-library cohorts) | Ties the initiative to churn and subscription revenue, the core of the business crisis. |
| Leading indicator: share of visits that start playing | Leading, behaviour | 29% -> 35% (+20% relative) within 8 weeks | Directly measures whether viewers stop leaving without choosing; moves within days, not months. |
| Guardrail: Power User retention and weekly sessions, plus search-to-play | Guardrail, product health | No drop: Power Users stay at 4.8x sessions/week; search-to-play stays >= 34% | Ensures curation doesn't hurt the existing base or people who know what they want. |
