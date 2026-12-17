---
name: wc-team-analysis
description: >
  Deep-dive analysis of a national football team's World Cup readiness. Use this skill
  whenever someone asks to evaluate, compare, debate, or fact-check a national team's
  strength for the 2026 World Cup — especially questions like "are they as good as their
  ELO suggests?", "how do they compare to their last World Cup squad?", "is the coach
  new?", "who are the key players and how old are they?", or "should we adjust this
  team's ratings?". Also trigger when the user asks about all teams in a group: "analyze
  each team in Group B", "preview Group A", "tell me about the teams in Group C" — treat
  this as running the same per-team analysis on each team in the group, one after another.
  Also trigger when the user wants to debate a specific team matchup (e.g. "can Morocco
  really go head to head with Brazil?") or when they've just watched a match and want to
  cross-check it against the model's assumptions.
---

# WC Team Analysis Skill

Your job is to produce a structured, debate-ready factual brief on a national football
team's World Cup 2026 readiness. The user is using this to decide whether to adjust the
team's `form`, `form_attack`, or `form_defense` multiplier in a Monte Carlo simulation —
so facts matter more than hype, and honest assessments of weakness are more valuable than
cheerleading.

If the user asks about all teams in a group, first confirm which four teams are in that
group (one quick web search), then apply this same analysis to each team in turn.

## What to research

Use web search to find current, specific information. Don't rely on training data for
squad details, ages, or coaching staff — these change constantly and stale data produces
wrong conclusions.

**Only use results from 2024 onwards.** Earlier history is largely irrelevant — squads
turn over, coaches change, form shifts.

Search for and check ALL of the following — not just injuries:

1. **Key players' club-season stats**: goals, assists, minutes, form trend (ascending / peak / declining / poor). Players at career-best form are evidence FOR a positive multiplier.
2. **Coach tenure and tactical system**: how long appointed, what system, is the squad drilled in it? 3+ years of continuity is a real advantage.
3. **Club-level partnerships that carry over internationally**: do multiple starters play together at club level? Club automatisms transfer directly to international (e.g. PSG nucleus of Vitinha + Neves + Mendes for Portugal — they replicate the same double-pivot they won the CL with). This is often underweighted.
4. **Competitive results with opposition quality noted**: Nations League, confederation tournaments, qualifying. Always note WHO they beat, not just that they won. Beating reigning champions = strong evidence. Beating Armenia 9-1 in qualifying = weak evidence. Check if they dropped points against minnows even if the GD looks good.
5. **Squad depth beyond starters**: what happens if the #9 or a key midfielder misses a game? Thin depth caps the multiplier even if starters are elite.
6. **Cohesion and morale factors**: shared adversity, generational peak, dressing-room unity. Real factors — they push the range, they don't set it.
7. **June 2026 pre-tournament friendlies**: scores and who the opponents were.
8. **Confirmed injuries and availability**: who is out for the tournament vs. just managing load.

## What NOT to use as the primary signal

- A single warm-up result vs weak opposition (5-0 vs Tunisia tells you almost nothing)
- One headline player's age or absence (Ronaldo at 41 shouldn't define Portugal's rating)
- Qualifying GD without checking opposition quality (always verify who was in the group)
- Historical reputation (what a team did in 2022 is already in the ELO; form is about *now*)

## Output structure

Always produce exactly these four sections. Be concise — one tight paragraph or short table per section.

### 1. Coach & System
- Who, when appointed, what system?
- Flag if appointed < 6 months before tournament.

### 2. Key Players (2026 squad)
For the 5–6 most important players: name, position, club, age, one-line assessment (peaking / prime / aging / declining / poor form). Flag key absences. Include any notable club partnerships.

### 3. Form & Results (2024–2026 only)
- **Competitive record**: Nations League / confederation tournament / qualifying. Note opposition quality explicitly.
- **Pre-tournament warm-ups**: June 2026 results with opponent names.
- **Injury/availability**: confirmed outs and doubts.

### 4. Verdict: Form Multiplier Recommendation

Make a clear call. Use this calibration:

| Range | Meaning | Requires |
|---|---|---|
| 1.08–1.13 | Significantly above ELO baseline | Multiple key players at career peak, results vs elite opposition, tactical coherence |
| 1.03–1.07 | Moderately above baseline | Good recent form, squad fit, no major disruptions |
| 1.0 | ELO baseline | No strong evidence either way |
| 0.93–0.97 | Moderately below baseline | Key injury confirmed, poor recent form, disruption |
| 0.80–0.92 | Significantly below baseline | Multiple starters missing/badly out of form, or chronic poor results |

Use `form_attack` / `form_defense` instead of `form` when the issue is asymmetric
(e.g. Brazil: two starting wingers gone = attack penalty only, defense unaffected).

Give a specific recommended value and one-line reason. No hedging.

**Example** (Portugal, Jun 2026):
- FOR 1.13: Fernandes FWA + PL PoS (21 assists, PL record); Vitinha 3rd Ballon d'Or, back-to-back CL; PSG nucleus plays identical roles at club level; beat Spain in Nations League final.
- AGAINST 1.13: Leao had a disastrous club season (no Serie A goal since March); qualifying group lost to Ireland and drew Hungary — weak opposition inflated GD.
- **Recommendation: 1.11** — clear above-baseline justified, but not level with Argentina/Spain given Leao's form and qualifying quality.

## Style rules
- Lead with facts, not adjectives
- Name players specifically when calling them "key"
- If the user says they watched a match, treat it as primary evidence
- Do not say "it remains to be seen" — make a call
- Flag genuine uncertainty directly rather than hedging everything softly
