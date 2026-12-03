# Module 4 · Audit, Override and Roadmap Answers

> Companion to [roadmap-prd-prototype.md](roadmap-prd-prototype.md), which holds the scoring table and roadmap.

## Your strategic anchors

- **Persona (M2):** Role: a paying subscriber who sets aside evenings to watch with StreamLine (closest to Casual Browsers, 37% of base). Goal: find something worth watching quickly so the evening feels well spent. Friction: scrolls repeating rows and leaves without playing anything.
- **Primary success metric (M3), leading indicator:** share of visits that start playing: 29% -> 35% (+20% relative) within 8 weeks.
- **Moment of misery (M2):** They scroll rows of repeating recommendations (UXR-02, BUG-1091) and close the app without playing anything. Tom says "the quality of my evenings went down". He is the one participant linking this to cancelling.
- **Guardrail metric (M3):** No drop: Power Users stay at 4.8x sessions/week; search-to-play stays >= 34%

## Scan the backlog & set a human baseline

- **My instinctive quick wins before touching the AI:** A4 Mood-Based Entry Point - Pick a mood on login to filter the rail (M2 UXR - seems easy to test). A5 Personalized Spotlight Queue - AI 'Your Spotlight' list per taste profile (M3 Cohort - bigger bet but could be a game changer).

## Audit, override & decide

- **Where did you override the AI?** A4 Mood-Based Entry Point: scored Value 3 / Effort 3, put in Cut. Mood requests appear in the research (UXR-07, UXR-09), but a step at login could lower play starts and breach the search-to-play guardrail. A5 Personalized Spotlight Queue: Value 3 / Effort 5, Cut. The Month 1 retention lift (74-79% vs 63-68%) came from human curation, not personalization. A1 Spotlight Curated Rail: Value 5 / Effort 2, Now. It is the direct fix for the repeating rows (UXR-02, BUG-1091).
- **Did the AI over-value a Sales/Eng request your M2 interviews don't support?** Yes: taste-aware ordering and the personalized queue (A5). Nothing in the interviews asks for them, and viewers distrust algorithmic recommendations (UXR-02, BUG-1091).
- **Did it underweight something your M3 data strongly supports?** Yes: the curated, human-picked rail. 59% of browsers never start playing, and Spotlight cohorts retain 11-16 points better at Month 1.

## Generate your interactive roadmap

- **My 'Now' lane:** A1 Spotlight Curated Rail.
- **What I cut, and the 'no' I'm protecting the scope from:** A4 Mood-Based Entry Point (mood fits the research UXR-07/UXR-09, but a step at login could hurt play starts and the guardrail); A5 Personalized Spotlight Queue (needs a taste model, and the retention lift so far came from human curation); A7 Curator Profiles (nothing in the interviews asks for following curators); A8 Watch Party (off the persona's core friction, too big for the sprint); A9 Advanced Filter Engine (helps people who know what they want, the opposite of the persona, adds more choices); A10 Offline Download (doesn't touch choosing, needs platform work on every device). The 'no' protected: anything that adds a step or choice before a play start, or doesn't touch choosing.
- **Prototype/roadmap screenshot link:** https://github.com/PBjelm/pm-final-project/blob/roadmap-screenshot/04-roadmap/feature-roadmap.png
