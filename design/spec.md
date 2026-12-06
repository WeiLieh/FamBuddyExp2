# FamBuddy: Specification (Experiment 2)

**Status:** Sections 1 and 2 were approved on 2 Dec 2026 (Stage 1). The other sections fill in as each stage is approved.
**Audience:** the developers and designers building Experiment 2. Read `design-brief.md` first for the what and the why.

**Labels**
- ✅ = Decided: from the brief, or approved by the client
- [Proposed] = the designer's idea, waiting for approval
- [Open] = still needs an answer

## 0. Design principles

✅ **Default to simplicity** (decided 6 Dec 2026). When there's a choice, pick the simplest rule that does the job, for the parent and for the developer. Add complexity only when testing shows the simple rule fails. Example: the quest day runs midnight to midnight, not 4 am to 4 am.

## 1. Habit definition and how we know it happened

✅ **The target habit:** "At my chosen time, I spend one or two minutes connecting with my child in a small, intentional way."
For a parental self-care (PSC) quest, the real-life step is something small the parent does for themselves.

✅ **How we know it happened:** the parent taps "I completed".
*Limit:* we can't verify this. Parents may tap without doing the quest, or over-report so they look good. The rating answers help us read the taps.

✅ **When the habit counts as formed:**
- quests completed on at least 5 days a week, for 3 weeks running, **and**
- the parent agrees with "I do this without having to think about it".

✅ **What the experiment can show:** a 1 to 2 week run measures adoption and retention, not whether a habit has formed. The plans for days 30, 66 and 90 are a roadmap for after the experiment.

✅ **No data about the children:** the app doesn't ask which child a quest is for. The quest says "your child", and the parent decides.

## 2. Core loop

✅ **1. Trigger**
- One notification a day, sent inside a 2-hour window the parent picks during onboarding (see O8 in section 8).
- The window names an everyday moment, such as "after dinner, 6–8 pm".
- Over time, that moment takes over from the notification as the cue.
- ✅ The notification is sent at the **start** of the window, for example 6:00 pm for "After dinner, 6–8 pm" (decided 6 Dec). The 2-hour window is kept as an allowance for the system and for future experiments.
- Internal trigger (a guess to test): noticing a free pocket of time when the child is nearby.

✅ **2. Action**
- The parent opens the app and sees at most 2 quests, each paired with a tip.
- The pair is either both of the parent's chosen pillars, or one chosen pillar plus a PSC quest.
- The parent chooses one and does it in real life, which takes 1 to 2 minutes.
- The parent taps "Done" and answers the rating question.
- Target: no more than 3 taps and under 30 seconds in the app before the real-life step.

✅ **3. Reward**
- The main reward is the child's response, off-screen.
- In the app, every completed quest earns 1 item for the parent's HDB estate. The reward is the same whatever the pillar.
- The parent chooses 1 item from 3 that rotate.

✅ **4. Investment**
- The estate fills up and stays the parent's own.
- Ratings and choices shape the next day's pair.

✅ **Rating question:** "How did that feel?" with 🙂 Good · 😐 Okay · 😕 Not this time. Parents can skip it.

✅ **PSC frequency:** about 2 days in 7. This is a setting the team can change.

✅ **Unchosen quest:** can come back within 3 days. This is a setting the team can change.

✅ **Streak:** forgiving, so missing one day is OK.

✅ **Compulsion safeguards:**
- one item a day at most
- no leaderboards
- no limited-time items
- reminder wording never makes the parent feel guilty
- under 60 seconds in the app before the real-life step
- at most one notification a day

## 3. Progression, rewards and surprises
## 4. Reminders: timing, fading, wording
## 5. After the habit forms
## 6. Restarting after a gap
## 7. Edge cases
## 8. Screen map and user flows

Screen IDs match the screen flows page v2: https://claude.ai/artifact/CYuGwzmVRs8d4dyyrsxo1g (visual look approved on 3 Dec 2026)

### 8.0 App structure (client, 3 Dec 2026)

| Item | Requirement | Status |
|---|---|---|
| Global tabs | There are 3 tabs: **Today's quest**, **Neighbourhood** and **Settings**. | ✅ Decided |
| Neighbourhood sub-tabs | **Map** shows the neighbourhood itself. **Progress** shows progress, streaks, how the moments felt, and rewards in future. | ✅ Decided |
| Settings | Holds every settings control. | ✅ Decided |
| Settings list | Replaced by section 8.5. | — |
| Naming | "Our HDB Estate" remains the name of the art direction. In the app, the parent sees "your neighbourhood". | [Proposed] |

### 8.1 Onboarding (client review, 2 Dec 2026)

**The flow:** O1 Welcome → O2 Phone → O3 Code → O4 Nickname → O7 What to build on → O8 When suits you → O5 Your data → O9 Notifications → O10 Your neighbourhood and first reward → Today (L1)

| Screen | Requirement | Status |
|---|---|---|
| O1 Welcome | Explains the purpose and benefits. The main button is **"Get started"**, with a small link **"Sign in with mobile"** that goes to S4 (3 Dec). | ✅ Decided |
| O2 Phone | The parent enters a Singapore mobile number (+65) and we send a 6-digit OTP. | ✅ Approved |
| O3 Code | The parent enters the OTP. "Send a new code" has no countdown on screen. | ✅ Approved |
| O4 Nickname | Username or nickname only. **No PIN.** The name must be unique. | ✅ Decided |
| O5 Your data | A plain-words summary and an "I agree" tick box. The privacy notice is **placeholder text** until it's provided, which will be before strangers are invited. | ✅ Decided |
| O6 About your family | **Removed.** We don't collect family interests. | ✅ Decided |
| O7 What to build on | Title: "What do you want to build connections on?" Explainer: "Your quests will be sent based on what you want." The parent picks exactly 2 of QT, TC and SA. PSC isn't offered. | ✅ Decided |
| O8 When suits you? | Explainer: "We will send your quest during that time range." Options: After dinner (6–8 pm), Bedtime (8–10 pm), Breakfast (6–8 am), or Other, where the parent chooses their own 2-hour slot. | ✅ Decided |
| O8 and O9 | Approved "for now" on 2 Dec. They may be revisited. | ✅ Decided |
| O8 detail | "Other" uses a start-time picker in 30-minute steps, and the window always lasts 2 hours. Quests can still be opened and done at any time of day; the window only decides when the notification is sent. | [Proposed] |
| O9 Notifications | There's no "remind me at" time. This screen only asks for notification permission and shows the iPhone "Add to Home Screen" steps. | ✅ Decided |
| O9 send time | **Sent at the start of the chosen window**, every day (for example 6:00 pm for 6–8 pm). The rest of the window is an allowance: delivery may land a little late on some phones, and it leaves room for future experiments, such as moving the time to just before the parent's usual quest time. No such experiment is in Experiment 2. Decided 6 Dec. | ✅ Decided |
| O5 position | **Moved to just after O8** (3 Dec). | ✅ Decided |
| O10 Your neighbourhood | Text: "This is your neighbourhood. Every quest you complete adds something to it." | ✅ Decided |
| O10 layout | O10 is the **full-screen Neighbourhood tab** (Map sub-tab). The welcome text, the first reward and the "Do today's quest!" button sit in a card over the map (3 Dec). | ✅ Decided |
| O10 first reward | The parent is rewarded straight away: "We've given you your 1st reward to get you started!" An animation shows a free item, and **the app places it on the map for them**. Then: "Now let's start with today's quest!" with the button **"Do today's quest!"** going to L1. | ✅ Decided |
| O10 detail | The welcome item counts towards the first unlock at 5 items. | [Proposed] |
| Returning login (S4) | The parent logs in with their phone number and an OTP, **only** if the web app's front-end cache has been wiped. Otherwise, tapping the home-screen icon goes straight into the app. | ✅ Decided |

### 8.2 Logging a quest (client review, 2 Dec 2026)

**The flow:** L0 Reminder on the phone's home screen → L1 Today (2 quests with tips) → L3 Go connect → L4 Rating → L1b Celebration → P1 Neighbourhood map

| Screen | Requirement | Status |
|---|---|---|
| L0 Reminder | One a day inside the parent's window. **Skipped if today's quest is already done.** Drawn as the **phone's own home screen** with the notification on it, not the app (3 Dec). | ✅ Decided |
| L1 Today | **L1 and L2 are combined.** Each of the 2 quests shows its pillar tag, title, full quest text and paired tip, plus a "Let's do this one" button. The example text comes from the Quests-tips board. | ✅ Decided |
| L1 layout | Each quest shows its title (max 40 characters), body (max 200) and tip (max 100) **in full**. There is **no "More" link** (decided 6 Dec, to fit the content limits). The week dots move to the Progress sub-tab to free up space. | ✅ Decided |
| Day-7 "on your own" question | **Dropped** (6 Dec), in the app and in any survey, to keep things simple. | ✅ Decided |
| L1 done state | If the parent reopens the app after finishing, the Today tab shows "Done for today ✓". | [Proposed] |
| L1b Celebration | A **celebratory screen** after L4 (3 Dec) that leads **straight to the neighbourhood map (P1)**. | ✅ Decided |
| L1b reward | L1b reveals the item (replacing R1): the line under "Lovely moment!" says "You earned a void-deck bench" and the bench animates in. No separate reward pill. The button reads **"Go to my neighbourhood"** and opens the map with the item already placed. Preview: `design/preview/fambuddy-reward-flow.gif`. | ✅ Decided (6 Dec) |
| L2 Quest detail | **Removed** (merged into L1). | ✅ Decided |
| L3 Go connect | The only button is **"Done"** (renamed 3 Dec) and goes to L4. **"Not now" is removed** (6 Dec). | ✅ Decided |
| Quest content | All quests and tips, including self-care (PSC), are written by the FamBuddy content team, using `design/content/fambuddy-quest-content-template.xlsx`: 15 quests per category, 60 in total. Each quest has an ID, title (max 40 characters), body (max 200) and one tip (max 100). ✅ Decided 6 Dec. Content parked until the team delivers it. | ✅ Decided (content to come) |
| Quest day | A quest day runs **midnight to midnight, Singapore time**. A chosen quest must be marked "Done" before midnight on the day it was chosen (see Quest expiry below). Example: a quest chosen in the 8–10 pm window and marked done at 12:01 am has **expired** (this replaces the 6 Dec morning example that counted it for the next day). | ✅ Decided (6 Dec, updated) |
| Three scenarios | A reminder arrives at the start of the parent's window (for example 8:00 pm). Then one of: **(1)** the parent picks a quest ("Let's do this one") and taps Done **before midnight**: it counts towards the streak. **(2)** the parent picks a quest and taps Done **after midnight**: they get the expired screen (L3e) and it **doesn't count** towards the streak. **(3)** the parent taps **"Not today"**, a new link under the quests on Today (L1): they see a forgiving screen (L1d). | ✅ Decided (6 Dec) |
| L3e Quest expired | Today shows "The day has passed. Your quest has expired". No item is given. | ✅ Decided (6 Dec) |
| L1d Not today | Today shows "It's OK. No more quests for today." | ✅ Decided (6 Dec) |
| Expired or skipped quests | They return to the pool like unchosen quests (back within 3 days). Nothing earned is lost; the forgiving streak covers one missed day. | ✅ Decided (6 Dec) |
| When quests appear | The day's quests are visible on Today **only from the reminder time** (the start of the parent's window, for example 8:00 pm). Before that, Today shows L1a "Your quests arrive at 8:00 pm" (wording Proposed). It is the same after midnight, until the next reminder. | ✅ Decided (6 Dec) |
| L5 Done for today | **Removed.** It was redundant, because the reward follows L4. | ✅ Decided |

### 8.3 Getting and using a reward (client review, 2 Dec 2026)

**The flow (updated 6 Dec):** L1b Celebration → R2 Map with the item already placed → Done → L1c Today: done for today ✓ (or R5 New area unlocked). R1 and R3 removed.

| Screen | Requirement | Status |
|---|---|---|
| R1 Item earned | **There's no choosing.** Each completed quest gives exactly 1 item. | ✅ Decided |
| R1 which item | Items arrive in a **fixed order** (reward 1, 2, 3 and so on), so the team can plan items around the unlocks. Random order can be tested later. | ✅ Decided (6 Dec) |
| R2 Placement | **Items are placed automatically** (6 Dec). The parent no longer chooses a spot. The earlier "tap a spot, then Place here" step is removed. | ✅ Decided (6 Dec) |
| R2 screen | The map opens with the new item placed and glowing. The **first reward only** shows a short animation of a hand dragging the item (no text) so the parent learns it can be moved. Later rewards just glow. The parent may drag it, then taps **Done**. "Place it for me" is removed. | ✅ Decided (6 Dec) |
| After Done | **Done** returns the parent to Today (L1c), which is empty and shows **"Done for today ✓"** until the next quest day (midnight). R3 as a separate screen is removed. Animations respect reduced motion. | ✅ Decided (6 Dec) |
| R4 To place tray | **Removed.** It was redundant. | ✅ Decided |
| R5 Unlock | **Areas unlock** as the item count grows. | ✅ Decided |
| R5 thresholds | 5, 12, 20 and 30 items, all as settings. A gap never closes an area. | [Proposed] |

### 8.4 Neighbourhood: Map and Progress (client review, 3 Dec 2026)

**The flow:** Neighbourhood tab → Map sub-tab: P1 panning ⇄ P3 item selected · Progress sub-tab: P4

| Screen | Requirement | Status |
|---|---|---|
| P1 Map | **No Move button.** The parent pans the map with their finger. | ✅ Decided |
| P1 text | The line under the map reads "**X rewards claimed** for your neighbourhood". | ✅ Decided |
| P1 unlock bar | **Removed** (6 Dec): the label "Playground unlocks at 12" was vague and named a surprise in advance. New areas simply appear when reached (R5). | ✅ Decided (6 Dec) |
| P2 Item story page | **Removed.** | ✅ Decided |
| P3 Item selected | Tapping an item shows its **story as a small bubble beside the item on the map** (the date and the quest it came from), **and** makes the item draggable. This is a state of the map, not a new page. | ✅ Decided |
| P3 exit | Tapping anywhere on the map, or the **Done** button, goes back to panning mode (P1). Items can't be deleted. | ✅ Decided |
| P4 Past 7 days | Shows the **past 7 days**, not "this week". Under each day is a pill showing the pillar done (QT, TC, SA, PSC) or "–" for none. | ✅ Decided |
| P4 Streak | **Current streak** in days, using the forgiving rule (one missed day is OK), and **best streak** in days. | ✅ Decided |
| P4 Streak rule detail | A day with a completed quest adds 1. A single missed day between quest days doesn't break the streak and doesn't add to it. Two missed days in a row end it. Best streak is the longest one so far. | ✅ Decided (3 Dec) |
| P4 Moments by pillar | The **total number of actions since onboarding**, split across **all 4 pillars** (QT, TC, SA, PSC). | ✅ Decided |
| P4 How they felt | The **average of all ratings**. | ✅ Decided |
| P4 rating scale | 🙂 = 3, 😐 = 2, 😕 = 1. Skipped ratings are left out. Shown as the nearest face plus the number, for example "Mostly 🙂 · 2.6 out of 3". | ✅ Decided (3 Dec) |
| P4 Rewards | A placeholder: "Rewards: coming later". | ✅ Decided |

### 8.5 Settings (client reference, 3 Dec 2026)

Built from Wei Lieh's marked-up reference screens. Removed items: Children, Weekly Wrap Up, "coming soon" privacy rows, how-often settings, deliberate behaviours, school-day and weekend times.

| Screen | Requirement | Status |
|---|---|---|
| Screen layout | **Every screen is full screen** (3 Dec), not a landscape band with a bottom sheet. The neighbourhood maps fill the space between the sub-tabs and the tab bar. | ✅ Decided (3 Dec) |
| S1 Settings | Four groups. **About you:** Your name. **Reminders:** Behaviours, Reminder times, Pause reminders. **Privacy:** What we record. **Account:** Sign out. | ✅ Decided |
| S1 sign-in note | "You stay signed in on this phone until you sign out." There's no time limit on a sign-in. | ✅ Decided (3 Dec) |
| S5 Your name | "What shall we call you?", a text field and a Save button. | ✅ Decided |
| S6 Behaviours | One list, where the parent chooses 2 ("Untick one to choose another"). No how-often setting and no deliberate behaviour. | ✅ Decided |
| S6 list | The list is the 3 pillars (QT, TC, SA), and exactly 2 must be ticked, as in O7. PSC isn't offered. Changes apply from tomorrow's pair. | [Proposed] |
| S7 Reminder times | A single reminder time, with no school-day or weekend split and no extra times. | ✅ Decided |
| S7 options | The same 2-hour windows as O8. | [Proposed] |
| S2 Pause reminders | Shows Off or a pause length. | ✅ Decided |
| S2 detail | Options are 3 days, 1 week or 2 weeks (14 days maximum, a setting). The streak pauses too. Pausing ends early if the parent completes a quest. | [Proposed] |
| S8 What we record | A plain list of what we record and what we don't, the date the parent agreed, and a Terms and Conditions link (placeholder text). | ✅ Decided |
| S8 delete | The reference crossed out a separate Delete row. **The guardrails require easy data deletion**, so I propose a "Delete my data" link at the bottom of S8, with a confirmation step on the page. | ✅ Decided (3 Dec) |
| S9 Sign out | "Sign out of this phone?" with an explanation, then "Yes, sign out" (→ S4) and "Cancel". | ✅ Decided |
| S4 Log in | Phone number plus OTP. Needed after a cache wipe or after signing out. | ✅ Decided |

## 9. Screens and states
## 10. Events and measures
## 11. Playtest plan
## 12. Data protection and accessibility
## 13. Assumptions, open decisions and risks
