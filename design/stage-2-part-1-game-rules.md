# FamBuddy: Stage 2, Part 1 of 3: game rules

> **Paused on 2 Dec 2026.** The client switched to working from screens first. These parts are **out of date**: choosing 1 item from 3 (now there's no choice, just 1 item), the "To place" tray (removed), the reminder time and 6pm default (now 2-hour quest windows, with the system picking the send time), and the forgiving-streak pause, which still needs review. See `spec.md` section 8 for the current decisions.

**Based on:** design brief v1.0 and Stage 1, both approved · **Status:** awaiting client review

✅ = Decided
[Proposed] = my idea
[Open] = needs your answer

**What comes in each part**
- **Part 1 (this file):** game rules, reminders, and restarting after a gap
- **Part 2:** edge cases and wording samples
- **Part 3:** the screen map and user flows

Every number marked ⚙ is a setting the team can change without new code.

---

## 1. The daily quest pair

✅ The day's pair is either both of the parent's chosen pillars, or one chosen pillar plus a PSC quest.

[Proposed] **How the pair is picked:**
1. Decide whether today is a PSC day. On average there are 2 PSC days in 7 ⚙, and never two in a row.
2. If it is a PSC day, show one quest from a chosen pillar plus one PSC quest. The chosen pillar alternates each time.
3. If it isn't, show one quest from each chosen pillar.
4. Within a pillar, pick a quest that is eligible: not done in the last 49 days ⚙, and not passed over in the last 3 days ⚙. Prefer quests the parent hasn't seen yet.
5. If no quest in a pillar is eligible, pick the one done longest ago.

~~[Proposed] The quest day starts at 4am~~ Superseded 6 Dec: the quest day runs midnight to midnight (see spec.md 8.2).

✅ The parent does one quest a day. The other quest returns later under the 3-day setting.

[Open] **The quest bank is smaller than expected.** The Quests-tips board shows 30 quests, 10 per pillar, and **no PSC quests**. The brief says 49. A parent with 2 pillars has about 20 quests, which is enough for a 1 to 2 week run. After about 3 weeks, rule 5 above would start repeating quests early. **Can the content team supply the PSC quests and the remaining ones?**

## 2. Rewards

✅ Every completed quest earns exactly 1 item, whatever the pillar. There is a maximum of 1 item a day ⚙.

[Proposed] **Choosing the item**
- After the rating question, the parent sees 3 items ⚙ and keeps 1.
- The 3 items come from the catalogue, from items the parent doesn't own yet.
- Items not picked go back into the pool.

[Proposed] **Using the item**
- The parent can place it now, by tapping a free spot on the estate.
- Or they can tap "Later", and it waits in a "To place" tray.
- Placed items can be moved at any time. They are never removed or lost.

[Proposed] **The catalogue for Experiment 2:** 30 items ⚙. That's twice as many as the longest experiment needs, so choices never run thin.
- The items are original and local: a void-deck bench, a mango tree, a kopitiam table, a bicycle, laundry poles, a community-cat corner, a playground slide, and so on.
- The art direction isn't set yet, but greyscale wireframes don't need it.

[Proposed] **One small surprise**
- About 1 in 7 item offers ⚙ includes a "special" item, such as a mural or a fountain, in place of one of the three.
- It's free. It never needs the parent to check in at a set time. The odds are shown in plain words on the "About rewards" page: "about once a week".
- There are no other surprise mechanics. More would make it a slot machine.

✅ No coins, no shop, nothing to buy.

## 3. Progression: the estate grows

[Proposed] The estate starts as one empty HDB block and its grounds. New areas open as the item count grows ⚙:

| | Start | 5 items | 12 items | 20 items | 30 items |
|---|---|---|---|---|---|
| New area | Block and grounds | Void deck | Playground | Garden walk | Hawker corner |
| Typical day reached (1 quest a day) | Day 1 | Day 5 | Day 12 | Day 20 | Day 30 |

- During the experiment, most active parents will reach the void deck, and some will reach the playground. Each gives them a visible "next thing" to aim for.
- Areas open based on items, never on streaks. A gap never closes an area.

## 4. Streak and weekly rhythm

✅ The streak is forgiving: missing one day is OK.

[Proposed] **The rule**
- A *run* counts the days with a completed quest.
- One missed day between quest days is bridged automatically.
- Two missed days in a row end the run quietly. Earned items and the parent's best run are always kept.

[Proposed] **Pause:** the parent can pause for up to 14 days ⚙. While paused, the streak and reminders stop.

**Worked example**

| | Mon | Tue | Wed | Thu | Fri | Sat |
|---|---|---|---|---|---|---|
| Quest done? | ✓ | – | ✓ | – | – | ✓ |
| Run | 1 | 1 (bridged) | 2 | 2 | ended | 1 (new) |
| Best run | 1 | 1 | 2 | 2 | 2 | 2 |
| Items | 1 | 1 | 2 | 2 | 2 | 3 |

**Trade-off:** doing a quest every other day keeps a run alive forever. I think that's right, because "4 days a week" is still real connection.

[Proposed] **What the parent sees**
- This week's 7 dots, filled in on the days they did a quest.
- The current run and best run, in small type.
- No red, no "broken" icons, no "you lost" messages.

## 5. Reminders and how they fade

✅ At most 1 notification a day, at the parent's chosen time (6pm by default).

[Proposed] **The rules**
1. **Skip if done.** If today's quest is already done, no reminder is sent.
2. **Back off if ignored.** If 3 reminders in a row go unopened, reminders drop to every other day. Inside the app, the parent sees a single question: "Is [time] still a good time?"
3. **Rest if silent.** After 10 days without opening the app, one final gentle message goes out, and then reminders stop until the parent returns.
4. **Fade as the habit forms.** Once the habit counts as formed (5 days a week for 3 weeks, plus "I don't have to think about it"), the app *asks*: "You've been doing this on your own. Want fewer reminders?" The choices are: every other day, weekly summary only, or keep daily. The parent can change this at any time.
5. **Off switch.** The parent can turn reminders off in one tap in Settings.

In a 1 to 2 week experiment, only rules 1 to 3 and 5 will come into play.

## 6. After the habit forms (roadmap, not Experiment 2)

[Proposed] This table shows what helps the habit and what brings the parent back at each checkpoint.

| | Day 1 | Day 7 | Day 30 | Day 66 | Day 90 |
|---|---|---|---|---|---|
| What helps the habit | First quest done, plus picking a time and moment | Skip-if-done reminders; the weekly dots | Offer the third pillar as a "next goal" | Habit check; offer fewer reminders | Reminders mostly faded |
| Value of coming back | First item, first look at the estate | Void deck open; best run | Hawker corner; a look back at "moments this month" | Their own rating trends: what felt good | New estate seasons; harder quest variants |

## 7. Restarting after a gap

[Proposed] **After 3 to 13 days away**
- A "Welcome back" screen. It never shows a count of missed days.
- The estate is exactly as they left it.
- The first pair is the two shortest quests available.
- If reminders had backed off, the parent gets a one-tap way to bring daily reminders back.

[Proposed] **After 14 days or more:** all of the above, plus an optional "Want to change your pillars or your time?"

---

**Decisions I need from you on Part 1**
1. The quest bank gap: can the content team supply the PSC quests?
2. Are you happy with the proposed numbers, or do you want to change any of them?
