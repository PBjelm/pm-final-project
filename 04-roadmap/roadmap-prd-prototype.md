# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## High-level product roadmap

_Future direction, key milestones, and phased execution over time._

## Feature Roadmap, Module 4 · StreamLine Spotlight

**Team:** 2 engineers + 1 designer

### Strategic anchors

- **Persona:** Role: a paying subscriber who sets aside evenings to watch with StreamLine (closest to Casual Browsers, 37% of base). Goal: find something worth watching quickly so the evening feels well spent. Friction: scrolls repeating rows and leaves without playing anything.
- **Primary metric:** **share of visits that start playing**: 29% -> 35% (+20% relative) within 8 weeks.
- **Moment of misery:** They scroll rows of repeating recommendations (UXR-02, BUG-1091) and close the app without playing anything. Tom says "the quality of my evenings went down". He is the one participant linking this to cancelling.
- **Guardrail:** No drop: Power Users stay at 4.8x sessions/week; search-to-play stays >= 34%

### Scoring

| Feature | Value | Effort | Quadrant | Decision | Rationale |
| --- | --- | --- | --- | --- | --- |
| A1 Spotlight Curated Rail | 5 | 2 | Quick Win | Now | Replaces the repeating rows (UXR-02, BUG-1091) on the home screen and goes straight at play starts. |
| A2 'Why You'll Love This' Label | 4 | 3 | Major Project | Next | Fixes "no reason to pick now", but an AI taste match risks the distrust viewers already have. |
| A3 Hidden Gem Badge | 2 | 1 | Fill-In | Later | Cheap, but a badge doesn't tell a viewer why to watch tonight, so it barely moves play starts. |
| A4 Mood-Based Entry Point | 3 | 3 | Time Sinker | Cut | Mood fits the research (UXR-07, UXR-09), but a step at login could hurt play starts and the guardrail. |
| A5 Personalized Spotlight Queue | 3 | 5 | Time Sinker | Cut | Needs a taste model, and the retention lift so far came from human curation, not personalization. |
| A6 Spotlight Digest Email | 2 | 2 | Fill-In | Later | Reaches people outside the app, but your persona leaves while inside it. |
| A7 Curator Profiles | 2 | 3 | Time Sinker | Cut | Builds authority, but nothing in the interviews asks for following curators. |
| A8 Watch Party (Spotlight) | 1 | 5 | Time Sinker | Cut | Social viewing is off the persona's core friction and too big for the sprint. |
| A9 Advanced Filter Engine | 2 | 3 | Time Sinker | Cut | Helps people who know what they want, the opposite of your persona, and adds more choices. |
| A10 Offline Download (Spotlight) | 1 | 4 | Time Sinker | Cut | Doesn't touch choosing and needs platform work on every device. |

### Roadmap

#### NOW, 3-week sprint

- **A1 Spotlight Curated Rail**, Replaces the repeating rows (UXR-02, BUG-1091) on the home screen and goes straight at play starts.

#### NEXT, following 1-2 sprints

- **A2 'Why You'll Love This' Label**, Fixes "no reason to pick now", but an AI taste match risks the distrust viewers already have.

#### LATER, backlog

- **A3 Hidden Gem Badge**, Cheap, but a badge doesn't tell a viewer why to watch tonight, so it barely moves play starts.
- **A6 Spotlight Digest Email**, Reaches people outside the app, but your persona leaves while inside it.

#### ✂ Cut List

- **A4 Mood-Based Entry Point**, Mood fits the research (UXR-07, UXR-09), but a step at login could hurt play starts and the guardrail.
- **A5 Personalized Spotlight Queue**, Needs a taste model, and the retention lift so far came from human curation, not personalization.
- **A7 Curator Profiles**, Builds authority, but nothing in the interviews asks for following curators.
- **A8 Watch Party (Spotlight)**, Social viewing is off the persona's core friction and too big for the sprint.
- **A9 Advanced Filter Engine**, Helps people who know what they want, the opposite of your persona, and adds more choices.
- **A10 Offline Download (Spotlight)**, Doesn't touch choosing and needs platform work on every device.

_____

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
