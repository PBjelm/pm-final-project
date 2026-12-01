# Strategic Discovery Map — StreamLine Spotlight (B2C)

**Problem hook:** make the catalogue an advantage again by fixing the moment viewers open StreamLine wanting something good and leave without choosing.
**Target user:** film lovers who still pay for StreamLine but no longer trust it to find their next great film (Friday 21:00 on the sofa).
**Interactive version:** open [`strategic-map.html`](strategic-map.html) locally in a browser (expandable branches, clickable effort/impact matrix, tension voting).
**Legend:** ⚡ = strategic tension to debate.

```mermaid
mindmap
  root((StreamLine Spotlight))
    1 Jobs-to-be-done
      Pick a great film fast
      Trust the pick
      Feel the evening was well spent
      Have something to talk about
    2 Friction points
      Repetitive look-alike rows
      Leaving app for Letterboxd or Reddit
      15000 titles and nothing to watch
      Rewatching the safe option
      No reason to watch now
    3 Features by effort vs impact
      Do first
        Weekly Spotlight row
        Named curators
        Reason to watch each title
      Big bets
        Taste-aware curation
        Curator and friend lists
        Fresh rotation engine
      Avoid for now
        Full social network
        Gamified watchlists
        More algorithm rows
    4 Monetization
      Retention - churn reduction
      Premium tier - TENSION
      Curator partnerships
      Studio promoted slots - TENSION
    5 Retention risks
      Looks like Editors Picks
      Curation fatigue and staleness
      Curator cost does not scale
      Niche - only film lovers
      Picks not on the home screen
    Tensions to debate
      Human curation vs algorithm
      Film lovers vs everyone
      Editorial independence vs paid promotion
      Fewer choices vs library value
```

## 1. Core jobs-to-be-done

| Job | Situation | Success looks like |
|---|---|---|
| Choose a great film quickly | Friday evening, sofa, set aside for a good film | Playing within minutes, not 25 minutes of scrolling |
| Trust the recommendation | Weighing StreamLine vs. Letterboxd / Reddit / friends | No need to check elsewhere first |
| Feel the evening was well spent | After the film | Not "homework"; confidence the pick was worth it |
| Know why this, why now | Looking at an unfamiliar title | A clear, credible reason to watch it |

## 2. Key friction points in existing behavior

- **Repeating, look-alike rows** — recommendations repeat and nothing stands out (UXR-01, 02, 03).
- **Off-platform decision-making** — users leave to search "best films on StreamLine right now"; the choice happens on a competitor's turf.
- **Abundance paralysis** — 15,000 titles yet "nothing to watch".
- **Safe fallback** — sessions end without a play, or with a rewatch (UXR-08; BUG-1091).
- **No curation signal** — nothing tells the viewer why a title matters now.
- **Existing "Editor's Picks" row** — exists but has not solved the problem.

## 3. Feature ideas — effort vs. impact

| | **Low effort** | **High effort** |
|---|---|---|
| **High impact** | **Do first (MVP Spotlight):** small weekly selection on the home screen; named human curators; one-line "why watch this now" per title | **Big bets:** taste-aware ordering of the selection; curator and friend lists; automated freshness/rotation tooling |
| **Low impact** | **Fill-ins:** curator badges, share-a-pick link | **Avoid for now:** full social network, gamified watchlists, yet another algorithmic row |

⚡ **Tension — human curation vs. algorithm:** curation builds authority and trust but doesn't scale; algorithms scale but are what viewers already distrust.

## 4. Monetization paths and tradeoffs

Spotlight is a retention play, so revenue is indirect.

| Path | Upside | Tradeoff |
|---|---|---|
| Churn reduction / engagement per title (core case) | Directly addresses the 12-month crisis; protects content spend | Hard to attribute; needs a clean experiment |
| Premium or add-on tier for curated tiers | Direct revenue from highest-value viewers | Paywalling the fix may exclude the users at risk |
| Curator / creator partnerships | Credibility and reach | Revenue-share and contract complexity |
| Studio-promoted placements | Funds curation cost | Undermines the trust that makes Spotlight work |

⚡ **Tension — editorial independence vs. paid promotion:** one sponsored pick can destroy the credibility Spotlight is built on.

## 5. Retention risks and mitigations

| Risk | Mitigation |
|---|---|
| "We already have Editor's Picks" — seen as more of the same | Named curators, a clear reason per title, prominent home-screen placement; test against the existing row |
| Selection goes stale; curation fatigue | Weekly refresh cadence, rotating curators, track repeat-view rate |
| Curation cost doesn't scale | Start with a small pool; measure cost per incremental retained viewer |
| Only film lovers benefit (edge case?) | Validate whether decision fatigue is universal; segment results by viewer type |
| Picks aren't actually watched | Track Spotlight-to-play conversion and sessions ending with no play |
| Fewer options feels restrictive | Keep full catalogue one tap away; Spotlight supplements, not replaces |

## Strategic tensions to debate

1. **Human curation vs. algorithm** — authority vs. scalability.
2. **Film lovers vs. everyone** — niche fix for the most valuable viewers, or a universal decision-fatigue problem? (Flagged in the cold-read of `problem-hook.md`.)
3. **Editorial independence vs. paid promotion** — monetization vs. trust.
4. **Fewer choices vs. library value** — does curating down undermine the "biggest library" advantage?
5. **Slow trend vs. urgent threat** — is churn risk high-stakes enough to justify a new initiative now?

## Responses

- **Feature with no strategic answer (why is this a 12-week priority?):** _(not filled in)_
- **Feature that looks "correct" but has zero strategic weight:** _(not filled in)_
- **V3 vs your Step 1 baseline — what changed, and was it your PM knowledge that forced usefulness?:** _(not filled in)_
