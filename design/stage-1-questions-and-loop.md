# FamBuddy: Stage 1, questions and loop (v2)

**Based on:** `design-brief.md` v1.0, approved on 2 Dec 2026 · **Status:** approved on 2 Dec 2026 (now in spec.md sections 1 and 2)

✅ = Decided (from the brief or chat)
[Proposed] = my idea
[Open] = needs your answer or a test

---

## 1. Questions

The brief answered most of my first 14 questions. Three are left. Each has a proposal, so none of them blocks the work.

1. **Which child is a quest for?** A parent may have more than one child.
   [Proposed] Experiment 2 doesn't ask which child. The quest says "with your child", and the parent decides. This means we collect no data about the children.
2. **How often does a self-care (PSC) quest appear in the daily pair?**
   [Proposed] About 2 days in 7. It's a setting, like the 3-day gap, so the team can adjust it. Details will go in Stage 2.
3. **What's the rating question?**
   [Proposed] "How did that feel?" with the answers 🙂 Good · 😐 Okay · 😕 Not this time. It's optional and skippable, and the wording will be final in Stage 2.

## 2. The habit

[Proposed] **The target habit:** "At my chosen time, I spend one or two minutes connecting with my child in a small, intentional way."
For a self-care quest, the real-life step is something small the parent does for themselves.

✅ **How we know it happened:** the parent taps "I completed".
*Limit:* we can't check this. Parents may tap without doing the quest, or over-report so they look good.

[Proposed] **When the habit counts as formed:** done on at least 5 days a week for 3 weeks running, with the parent agreeing that "I do this without having to think about it".

✅ **What a 1 to 2 week experiment can show:** whether parents start using the app and keep using it. It can't show that a habit has formed.
The plans for days 30, 66 and 90 go in the spec as a roadmap for after the experiment.

## 3. Draft loop

**External trigger**

✅ One notification a day, at the time the parent picks during onboarding (6pm by default).

[Proposed] During onboarding the parent also picks an everyday moment to link it to, such as "after dinner" or "at bedtime". The notification names that moment. Over time, the moment itself becomes the cue, and the notification matters less.

**Internal trigger**

[Open, a guess to test] Noticing a free pocket of time when the child is nearby, and wanting to feel close in that moment.

*Risk:* for many parents, the real feeling may be guilt about being busy. The design must not lean on guilt (see section 4).

**Action**

✅ In the app: open → see at most 2 quests, each paired with a tip → choose one.

✅ The pair is either both of the parent's chosen pillars, or one chosen pillar plus a PSC quest.

✅ In real life: do the action, which takes 1 to 2 minutes. Examples are "Phone Down, Eyes Up" and "Foodie Face-Off".

✅ Back in the app: tap "I completed" → answer the rating question.

[Proposed] Ability target: no more than 3 taps and under 30 seconds in the app before the real-life step. The quests need no materials.

**Variable reward**

[Proposed] *Connection with others:* the child's response is the main reward. It's different every time, and it happens off-screen.

✅ *Discovery:* every completed quest earns 1 item for the parent's HDB estate. The reward is the same whatever the pillar.

[Proposed] The parent chooses 1 item from 3 that rotate, so what's on offer changes from day to day. Nothing is paid for and nothing is hidden.

[Proposed] *Personal progress:* the estate filling up is the main sign of progress. It is the progress and feedback summary in the brief.

**Investment**

✅ The estate fills up and stays the parent's own.

[Proposed] Placing items, ratings and choices all shape the next day's pair, so each visit makes the next one more personal.

**Framework checks**

- *Fogg Behaviour Model:* motivation (care for the child), ability (a tiny quest) and a prompt (a time and moment the parent chose) come together once a day.
- *Self-Determination Theory:*
  - autonomy: choosing a quest, the time and the item
  - competence: the estate visibly filling up
  - relatedness: with the child in real life, not through a social feed

**What's left out and why**

Social features, such as friends visiting each other's estates, are left out. Children don't use the app, and comparing families could add pressure. They stay on the roadmap.

✅ **Streak:** forgiving, so missing a day is OK.

[Proposed] One missed day doesn't break the streak. After two missed days in a row, the run ends quietly, and the parent keeps every item and their best run. The parent can also pause ahead, for example before a holiday. The exact rules come in Stage 2.

## 4. How this could become compulsive, and how we prevent it

| | Prevention |
|---|---|
| **Streak anxiety** leads to tapping instead of connecting | A forgiving streak, a pause option, and items are never lost ✅ / [Proposed] |
| **Items become the goal**, so parents tap "completed" without doing the quest | At most one item a day, no bonus for tapping more often, no leaderboards [Proposed]. Some false taps will still happen, and the rating question helps spot them. |
| **An unfinished estate** feels like a chore | No limited-time or missable items. Progress reads "moments shared", never "items missing". [Proposed] |
| **Reminders feed guilt** | Wording never says "you haven't…". Self-care quests are built in. Reminders fade as the habit forms. ✅ / [Proposed] |
| **Time in the app replaces time with the child** | Under 60 seconds in the app before the real-life step. No feed or endless browsing. Decorating can wait until later. [Proposed] |
| **Too many notifications** | A hard cap of one a day, with self-care included in it. Easy to switch off. ✅ |
