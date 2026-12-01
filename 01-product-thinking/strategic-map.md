# Strategic Discovery Map — Water-Tracking App

**Target user:** busy adults, 25–40, who know they should drink more but forget.
**Purpose:** brainstorm map for the discovery sprint. ⚡ = strategic tension to debate.

```mermaid
mindmap
  root((Water app for busy adults 25-40))
    1 Jobs-to-be-done
      Remind me without breaking flow
      Know I am on track at a glance
      Build an automatic habit
      Feel the benefit - energy and focus
    2 Friction points
      Forgetting during focus or meetings
      Logging costs more than drinking
      One-size-fits-all goals
      Notification fatigue
      Guilt after missed goals
    3 Features by effort vs impact
      Do first
        One-tap widget
        Smart reminder timing
        Routine anchors
        Personalised goal
      Big bets
        Wearable auto-logging
        Calendar-aware reminders
        Health sync
      Avoid for now
        Leaderboards
        Smart bottle
        AI coach
    4 Monetization
      Freemium - TENSION paywall placement
      Subscription - low willingness to pay
      B2B wellness - TENSION who is the customer
      Affiliate
      Ads - conflicts with trust
    5 Retention risks
      Novelty decay - fade prompts into habit
      Notification fatigue - adaptive frequency
      Streak guilt - flexible streaks
      No visible payoff - weekly insights
      Privacy worries - local-first
    Tensions to debate
      Automation vs engagement
      Paywall placement
      B2C vs B2B
      Gamification vs intrinsic motivation
      Personalisation vs privacy
```

## 1. Core jobs-to-be-done

| Job | Situation | Success looks like |
|---|---|---|
| Remind me without breaking my flow | Deep work, meetings, commuting | Drinks water without thinking about it |
| Know if I'm on track | Mid-afternoon "have I drunk anything?" | Glanceable status, no app open |
| Build an automatic habit | Routine anchors (coffee, lunch, desk) | Habit holds without reminders after ~8 weeks |
| Feel the benefit | Fatigue, headaches, low focus | Noticeable energy/focus link to hydration |

## 2. Key friction points in existing behavior

- **Forgetting:** attention is occupied; thirst is a late signal.
- **Logging cost:** open app → tap → choose amount is more effort than drinking.
- **One-size goals:** "8 glasses" ignores weight, activity, climate.
- **Notification fatigue:** fixed-interval pings are ignored within days.
- **Guilt loop:** missed goals feel like failure, so users quit.
- **Context blindness:** apps don't know about meetings, workouts, or heat.

## 3. Feature ideas — effort vs. impact

| | **Low effort** | **High effort** |
|---|---|---|
| **High impact** | **Do first:** home/lock-screen widget one-tap log; smart reminder timing (skip when recently logged); anchor-to-routine prompts; personalised daily goal | **Big bets:** wearable/auto-detect sip logging; calendar-aware reminders; Apple Health / Google Fit sync |
| **Low impact** | **Fill-ins:** themes, streak badges, sounds | **Avoid for now:** social leaderboards, smart-bottle hardware, AI chat coach |

⚡ **Tension — automation vs. engagement:** the best outcome is a user who needs the app less. Do we optimise for hydration or for DAU?

## 4. Monetization paths and tradeoffs

| Path | Upside | Tradeoff |
|---|---|---|
| Freemium + premium (smart reminders, insights) | Low barrier, proven model | Paywalling the core value (reminders) hurts outcomes and trust |
| Subscription (coaching, personalisation) | Predictable revenue | Low willingness to pay for a "simple" utility; high churn |
| B2B / employer wellness | Larger contracts, built-in retention | Long sales cycle; privacy and surveillance concerns |
| Affiliate / bottle & hardware partners | Aligned with use case | Weak margins; can feel commercial |
| Ads | Easy at scale | Conflicts with calm, trusted health positioning |

⚡ **Tension — paywall placement:** charge for the thing that works (reminders) or for extras (insights)?
⚡ **Tension — B2C vs. B2B:** employer money funds growth but changes who the product serves.

## 5. Retention risks and mitigations

| Risk | Mitigation |
|---|---|
| Novelty decay after 2–3 weeks | Shift from reminders to habit anchors; reduce prompts as habit forms |
| Notification fatigue → muted/uninstalled | Adaptive frequency, quiet hours, learn from dismissals |
| Streak-break guilt | Flexible streaks, "weekly consistency" over daily perfection |
| No visible payoff | Weekly insight linking hydration to self-reported energy |
| Logging friction | One-tap widgets, auto-logging via wearables |
| Privacy worries (health data) | Local-first storage, clear opt-ins |

⚡ **Tension — gamification vs. intrinsic motivation:** streaks lift short-term retention but can backfire into guilt and churn.

## Strategic tensions to debate

1. **Automation vs. engagement** — success metric: hydration outcome or app usage?
2. **Paywall placement** — core reminders vs. premium extras.
3. **B2C vs. B2B** — who is the customer?
4. **Gamification vs. intrinsic motivation** — retention lever or long-term risk?
5. **Personalisation vs. privacy** — calendar/health data improves relevance but raises trust cost.

## Responses

- **Feature with no strategic answer (why is this a 12-week priority?):** Social leaderboards — no link to the core job (remembering) and they add build cost.
- **Feature that looks "correct" but has zero strategic weight:** Themes and badges — easy to ship, but they don't change hydration behaviour.
- **V3 vs your Step 1 baseline — what changed, and was it your PM knowledge that forced usefulness?:** _(not filled in)_
