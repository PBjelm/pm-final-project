# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 2 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It deepens the top feature from your `roadmap-prd-prototype.md` and feeds the **Roadmap, PRD & Prototype** slide of your Module 6 deck.

## Responses

- **The "Now" feature I'm scoping (name + one-line core description):** A1 Spotlight Curated Rail. A hand-picked rail that replaces the repeating rows (UXR-02, BUG-1091) on Home and goes straight at play starts. Full PRD: [prd-a1-spotlight-curated-rail.md](prd-a1-spotlight-curated-rail.md)
- **My finalized Must-Haves (after overriding the AI):** (1) A single rail at the top of Home, above the algorithmic rows. (2) Tap a title to start playing, with no extra step. (3) Event tracking: rail impressions, rail plays and visit play start; without it the primary metric can't be measured. (4) Manually curated titles (about 10-12) through config, no algorithm. (5) Rail content differs from the algorithmic rows, so nothing repeats. (6) Feature flag with a holdout, so the 29% -> 35% claim can be tested. These are easier to build and we can measure things on them.
- **What I demoted from Must → Should/Won't, and why:** Should: weekly manual refresh workflow, human 'why tonight' line per title, guardrail dashboard; the core flow works without them and the rail can be refreshed by hand in the first sprint. Won't: AI labels (A2), mood picker (A4), personalisation (A5); they add steps or need a taste model that doesn't fit 2 engineers in 3 weeks.
- **One thing my PRD makes explicit that a vague brief would have missed:** The success metrics (29% -> 35% play starts; guardrails 4.8x sessions/week and search-to-play >=34%) and the 'what not to build' list, which keeps scope tight.
- **Where the prototype revealed a gap in my PRD logic (what I updated):** The first version was hard to evaluate because it was too abstract. Building it forced me to define what happens when a title is unavailable, when fewer than 6 titles remain, and in the holdout group. I added those rules and made the prototype more realistic.
- **My shareable prototype URL:** https://pbjelm.github.io/pm-final-project/04-roadmap/spotlight-prototype.html
