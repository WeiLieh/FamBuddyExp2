# FamBuddy: Handoff log

Read this first. It says where the work stands and what changed most recently. The newest entry goes at the top.

## Where things stand (Sun 6 Dec 2026, end of session)

Quest, rewards and map flows are settled (screen flows page v11). Today's full list of changes is in `changes-2026-12-06.md`; a team-ready summary is at the top of it. Earlier setup notes from 3 Dec are kept below.

The design work now continues in a GitHub repository with Claude Code. Anyone picking up should read this file first, then `design-brief.md`, then `spec.md` section 8, then the screen flows page.

### Files in this handoff
| File | What it is | Status |
|---|---|---|
| `design-brief.md` | The client's brief: what and why | v1.1, approved |
| `spec.md` | Requirements for developers. Sections 1 and 2 cover the habit and loop. Section 8 has the screen requirements, flow by flow (8.0 to 8.5). | Sections 1, 2 and 8 approved. Sections 3 to 7 and 9 to 13 are still empty. |
| `screen-flows-v2.html` | The wireframes, in the approved look, all full screen. Live copy: https://claude.ai/artifact/CYuGwzmVRs8d4dyyrsxo1g. Open it in any browser. | Five flows reviewed. Telemetry tables not yet reviewed. |
| `handoff.md` | This file | Current |
| `stage-1-questions-and-loop.md` | Stage 1 draft: questions and the loop | Approved; now folded into spec.md sections 1 and 2. Kept for history. |
| `stage-2-part-1-game-rules.md` | Stage 2 Part 1 draft game rules | Paused and partly out of date (see its header note). Use as a starting point for spec.md sections 3 to 7. |
| `preview/full-*.png` | Picture previews of each flow in the approved look | Snapshots from 3 Dec 2026 |
| `archive/screen-flows-v1-greyscale.html` | The old greyscale wireframes (artifact ESh5Lsq8C1o5yUuVhRBJqZ, v10) | Superseded by `screen-flows-v2.html`. Kept for history only. |

All paths above are inside the `design/` folder of the GitHub repository WeiLieh/FamBuddyExp2. The four source PDFs from the client (high-level requirements, feature set, UI design direction, quests and tips) are **not** in the repository because of their size (about 60 MB together); they stay in the claude.ai project files.

### How we work
- Labels: ✅ Decided · [Proposed] · [Open].
- Wei Lieh comments on screens by code (O1, L1, R2, P1, S1 and so on). Every change is logged in spec.md and in the change log below.
- The guardrails in the Habit and Gamification Designer prompt take priority over the brief. Clashes are flagged for the client to decide.
- Design only. No app code, except throwaway prototype code for clickable wireframes.

### Next up
1. **Telemetry, group 1 of 4 (onboarding and account):** proposed keep 7 events, cut 3 (otp_requested, otp_verified, onboarding_completed). Awaiting Wei Lieh's OK. Then groups 2 (daily loop, now with quest_skipped_today, quest_expired and the L1a state), 3 (rewards and progress) and 4 (control and harm). Principle: record only events that answer a question we'll ask.
2. **Week-2 retention target:** what share of adopters still completing quests in week 2 counts as success.
3. **S3 Welcome back:** review it.
4. **PDPA approver** for the privacy notice.
5. **Recruitment channel codes** as proof the 50 users are strangers.
6. **Fill the rest of spec.md** (§3 to §7, §10 to §13), reusing `stage-2-part-1-game-rules.md` after bringing it in line with the decisions. Quest content is parked: the content team will deliver it.

### Open items
- **Retention target:** the share of adopters still completing quests in week 2.
- **Quest content (parked, team to deliver):** the content team will write 60 quests (15 per category) with tips, using `design/content/fambuddy-quest-content-template.xlsx`. Raise again only if development is blocked.
- **PDPA:** who approves the privacy notice. The text stays a placeholder until before strangers are invited.
- **Recruitment channel codes:** whether they're acceptable as proof that the 50 users are strangers.

## Change log

### 2026-12-06
- **Screen flows page v11:** ✅ quests appear on Today only from the reminder time (new L1a "Your quests arrive at 8:00 pm", wording Proposed); expired and skipped quests return to the pool within 3 days. New rule: link text carries the version ("screen flows page v11").
- **Screen flows page version 10:** version number and history now shown on the page; reward GIF embedded in Flow 3. New rule in CLAUDE.md: every change bumps the version, logged here and in the day's changes file. Earlier publishes today = versions 3 to 9.
- ✅ **Three daily scenarios:** Done before midnight counts; Done after midnight → L3e expired, doesn't count; new "Not today" link on Today → L1d. "Not now" removed from L3. spec.md 8.2.
- ✅ **Reward flow simplified:** item auto-placed in a fixed order; L1b names the item and the bench animates in; map shows it glowing; **Done** → Today shows "Done for today ✓". First reward only: animated hand drag hint. Unlock bar removed. R1, R3 removed. Preview GIF in `design/preview/`. spec.md 8.2–8.4; page v6.
- ✅ L1: no "More" link; title, body and tip show in full (spec.md 8.2, page L1). Event `tip_expanded` removed.
- ✅ Day-7 "Did you do this on your own?" question dropped completely (in app and survey).
- Working rule added to CLAUDE.md: always post a "Working on X now" line before longer tasks; never go silent.
- Quest content parked: Wei Lieh's colleagues will write it, 15 per category (60 total); title 40, body 200, tip 100 characters. One-tab template `design/content/fambuddy-quest-content-template.xlsx` (spec.md 8.2).
- ✅ **New principle: default to simplicity** (spec.md section 0, CLAUDE.md).
- ✅ **Quest day runs midnight to midnight** Singapore time; a quest counts for the day it's marked done (spec.md 8.2). Follow-on rules for after midnight are Proposed. The 4 am draft rule is superseded.
- Created `changes-2026-12-06.md`, a one-page summary of today's changes for the team. It is updated as the session goes.
- Start-of-session protocol run. Open questions reordered by flow: Onboarding, Quest, Rewards, Progress, Support, then other.
- ✅ **O9 decided:** the reminder is sent at the start of the chosen window (for example 6 pm for 6–8 pm). The window stays as an allowance for the system and future experiments. spec.md 2 and 8.1, screen flows O9 and S7 updated.

### 2026-12-03
- **Two modes added (6:30 PM SGT).** `CLAUDE.md` now combines the Habit and Gamification Designer with a new Software Development Teacher role. Designer mode is the default; Wei Lieh switches with "Designer mode" or "Developer mode". The "design only, no app code" rule now applies in Designer mode only. Source copy: project files `context/combined-roles.md`, trimmed to five sections (Role, Goal, Output, Guardrails, Extra context) to fit the 16,000-character project instructions limit.
- Moved into the GitHub repository WeiLieh/FamBuddyExp2 under `design/`, with a `CLAUDE.md` at the top level that holds the Habit and Gamification Designer prompt. The old greyscale page is in `design/archive/`.
- Handoff prepared for the move to GitHub and Claude Code. The "Where things stand" section was rewritten.
- **Client feedback:**
  - O1: "Get started" plus a small "Sign in with mobile" link.
  - O10 becomes the full-screen Neighbourhood tab, with a reward card over the map.
  - The client asked to preview every screen full screen instead of as a bottom sheet. The client approved it, and it's published as v2, version 2.
- **The client approved the visual look.**
  - Published a **new** artifact, "FamBuddy Screen Flows v2", at https://claude.ai/artifact/CYuGwzmVRs8d4dyyrsxo1g. The source is `screen-flows-v2.html`.
  - It has five flows: Onboarding, Logging a quest, Getting and using a reward, Your neighbourhood: Map and Progress, and Settings. It also has the telemetry tables.
  - The old greyscale page (ESh5Lsq8C1o5yUuVhRBJqZ, v10) is now superseded. **Use v2 from now on.**
- **Client feedback on the restyle preview:**
  - L0 is now the phone's home screen with the notification.
  - The order is L1 → L3 → L4 → L1b. L1b is a celebration that leads to P1. Proposed: L1b also reveals the item (replacing R1), and R2 and R3 become states of the map.
  - Settings screens are full screen.
  - spec.md is updated. The page is **still unpublished**; a second preview was sent.
- Restyled the wireframes to match the client's v2 visual design (cream background, green pill buttons, sky-and-hills band, rounded headings). The otter and the v2 features are not included. Preview PNGs are in `design/preview/`. Published later as v2 (see above).
- Client decided: the parent stays signed in until they sign out, with no 30-day limit. S1 is updated (page v10).
- Client approved keeping "Delete my data" as a link at the bottom of S8.
- The client approved the 3 neighbourhood proposals: the unlock bar, the streak counting rule, and the 3/2/1 rating average.
- **Settings rebuilt from the client's reference** (page v8, spec.md 8.5):
  - S1 has 4 groups.
  - New screens: S5 Your name, S6 Behaviours, S7 Reminder times, S8 What we record, S9 Sign out.
  - S2 is renamed "Pause reminders".
  - Open: the "signed in for 30 days" line.
  - Flagged: Delete my data was crossed out, but the guardrails require it. I proposed a link on S8.
- **Neighbourhood review (client):**
  - O10 is OK.
  - L3 is just the "Done" rename.
  - P1: no Move button (pan with a finger), and the text reads "X rewards claimed".
  - P2 is removed. The item story is now a bubble on the map.
  - P3: tap an item to show its story and drag it, then tap the map or Done to exit.
  - P4: past 7 days with a pillar pill under each day, current and best streak (forgiving), totals by all 4 pillars since onboarding, and the average rating.
  - Page v7, and new spec.md section 8.4.
  - Telemetry: `item_story_viewed` becomes `item_tapped`.
- **Onboarding and quest changes (client):**
  - O5 (Your data) moves to just after O8.
  - O10 now gives a free first reward, with an animation and the item auto-placed on the map, and its button is "Do today's quest!".
  - The L3 button is renamed "Done".
  - Page v6, spec.md 8.1 and 8.2 updated.
  - Telemetry: `item_awarded` gains a `source` field (quest or welcome).
- **App structure (client):**
  - 3 global tabs: Today's quest, Neighbourhood and Settings.
  - Neighbourhood has 2 sub-tabs: Map, and Progress (progress, streaks, how the moments felt, rewards later).
  - Settings holds every control.
  - Regenerated the screens on the page (v10): P1 is now the Map sub-tab, P4 is the Progress sub-tab, and S1 is the Settings tab.
  - The in-app wording changes from "estate" to "neighbourhood". The art direction is still called "Our HDB Estate".
  - Logged in spec.md section 8.0.
  - Telemetry: `estate_viewed` becomes `map_viewed`, `summary_viewed` becomes `progress_viewed`, and `nickname_changed` is new.

### 2026-12-02
- End of session. Rewrote "Where things stand" with a list of what's next, the open items and file statuses. Added a header note to the Stage 2 Part 1 file marking it as paused and out of date.
- **Quest and reward review (client):**
  - S4: login (phone number plus OTP) is needed only if the front-end cache is wiped.
  - O8 and O9 are approved for now.
  - L0: the reminder is skipped if today's quest is already done.
  - L1 and L2 are merged, with the quest and tip shown on Today.
  - L5 is removed, so L4 now goes straight to R1.
  - R1 has no choosing: 1 item per quest.
  - R4 (the "To place" tray) is removed.
  - R5 unlocks are approved.
  - Updated the screen flows page (v4) and spec.md sections 8.2 and 8.3.
  - Telemetry: `item_offered` and `item_chosen` become `item_awarded`, `quest_viewed` becomes `tip_expanded`, and `item_deferred` is dropped.
- **Onboarding review (client):**
  - O1, O2, O3 and O10 are approved.
  - O4 is nickname only, with no PIN.
  - O5 has a placeholder privacy notice for now.
  - O6 (family interests) is removed.
  - O7 has a new title and explainer.
  - O8 offers 2-hour windows: after dinner 6–8 pm, bedtime 8–10 pm, breakfast 6–8 am, or the parent's own 2-hour slot.
  - O9 has no "remind me at" time. The system picks the send time, and the logic is Open.
  - Updated the screen flows page (v2), spec.md section 8.1, and design-brief v1.1.
  - The telemetry and data tables now drop the PIN and family interests, and `reminder_set` is replaced by `quest_window_set`.
  - New Open items: how returning parents log in without a PIN, and the send-time logic.
- Published the screen flows artifact v1. It has 4 flows (onboarding O1 to O10, logging a quest L0 to L5, rewards R1 to R5, progress P1 to P4), supporting screens S1 to S4, a telemetry event table, measures with targets, and a personal-data list. The source is `screen-flows.html`.
- The client approved Stage 1, including its 3 proposals. Moved it into `spec.md` sections 1 and 2.
- Sent Stage 2 Part 1: quest pair rules, rewards, estate progression, streak, reminder fading, restart. All numbers are settings. Flagged that the board has 30 quests and no PSC quests, against the 49 in the brief.
- Correction from the client: the reward doesn't depend on the pillar. Any completed quest earns 1 estate item, and the pillar has no effect on the estate. Removed the pillar-linked estate areas and the quest-matched "memory" items from Stage 1 v2.
- The client approved design brief v1.0.
- Revised `stage-1-questions-and-loop.md` to v2 against the brief. Three questions are left, each with a proposal: which child a quest is for, how often a PSC quest appears, and the rating wording.
- `design-brief.md` v1.0: no Open items left. The parent picks the reminder time (6pm default). PSC is a quest category, not a notification. The daily pair is 2 chosen pillars, or 1 chosen pillar plus PSC.
- `design-brief.md` v0.3: folded in Wei Lieh's answers (MSF is the client, problem statement, 50 strangers for adoption and retention, 1 to 2 week run, parents only, four pillars, two content types, "Our HDB Estate", five flows). Detail-level items moved to the spec: unchosen-quest gap (3 days, a setting), rating wording, streak rule, data list.
- Rewrote `design-brief.md` as v0.2 for readability. Decided items are marked ✅ and gaps are marked [Open]; each item has its own line.
- Created `design-brief.md` v0.1 from the four PDFs. Gaps are marked Open.
- Created the `spec.md` and `handoff.md` shells.
- Sent the first Stage 1 draft with 14 questions. Three of them flag clashes between the brief and the guardrails: the fixed 6pm reminder, the streak reset, and the separate self-care push.
