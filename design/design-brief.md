# FamBuddy: Design brief (Experiment 2)

**From:** Wei Lieh, FamBuddy team (client) · **To:** Habit and Gamification Designer · **v1.1, approved on 2 Dec 2026, with onboarding changes from the same day**

✅ = decided by the client
[Open] = still needs the client's answer

This brief covers what to build and why. Detailed rules, parameters, screens and data go in `spec.md`.

---

## 1. Background

✅ The client organisation is the Ministry of Social and Family Development (MSF).

✅ The working team is the FamBuddy team (a working name). The team owns the app.

✅ **Problem statement:** Parents are time-starved and may miss chances in everyday moments to build stronger emotional connections with their children. Parents generally know how to bond with their children. But they may not realise that the quality of their interactions matters as much as the time they spend together. Even when parents make an effort, three things can decide whether an interaction builds emotional connection: how they engage, the timing, and how their child responds.

✅ FamBuddy combines practical parenting tips with bite-sized bonding quests. It helps parents move from intention to everyday action.

✅ The quests turn the principles of Triple P (Positive Parenting Program) into small, achievable everyday actions.

## 2. Goal

✅ This MVP (minimum viable product) is called **Experiment 2**. It launches at the end of January 2027.

✅ **Success** means getting 50 users to start using the app (adoption) and keep using it (retention). The users must be strangers, not family or friends.

✅ The experiment runs for 1 to 2 weeks. The exact length isn't fixed yet.

## 3. Who it's for

✅ Parents are the only users. Children don't use the app for now.

✅ Each parent is a separate user with their own account.

✅ A parent may have more than one child.

## 4. Pillars and content

✅ There are four pillars:
- **Pockets of quality time (QT):** short, intentional moments of 1 to 2 minutes
- **Talking to your children (TC):** turn-taking, sharing and listening
- **Showing affection (SA):** led by the parent, locally relevant, with room for the child to give back
- **Parental self-care (PSC)**

✅ There are two content types:
- **Quests:** do something
- **Tips:** read something, paired with a quest

✅ The quest bank has 60 quests, 15 in each of the 4 pillars (changed from 49 on 6 Dec 2026). Quests may be repeated.

✅ The content is written by the MSF team.

## 5. What Experiment 2 must do

**Account**

✅ First-time set-up uses a one-time password (OTP) and a username or nickname. There's no PIN (changed on 2 Dec).

[Open] How returning parents log in. The proposal is phone number plus OTP.

**Onboarding**

✅ Explain the app's purpose and benefits.

✅ The parent picks 2 of the 3 connection pillars (QT, TC, SA). Parental self-care (PSC) isn't picked, because it's offered to everyone.

**Quest**

✅ Each day the app shows at most 2 quests, and the parent does one. The pair is either:
- one quest from each of the parent's 2 chosen pillars, or
- one quest from a chosen pillar plus one PSC quest.

How often PSC appears goes in the spec.

✅ After doing it, the parent taps "I completed" and answers one rating question. The wording goes in the spec.

✅ The chosen quest doesn't come back for 7 weeks.

✅ The unchosen quest can come back within 3 days. This number is a setting, so the team can experiment with it. Details go in the spec.

**Reminders**

✅ One notification a day to do the quest.

✅ The parent picks a 2-hour window during onboarding: after dinner (6–8 pm), bedtime (8–10 pm), breakfast (6–8 am), or a 2-hour slot of their own. The system picks the exact send time inside the window (changed on 2 Dec).

✅ Self-care has no separate notification. It comes through the daily quest pair.

**Rewards and progress**

✅ Each parent starts with an empty estate.

✅ Finishing a quest earns collectible items. The parent uses them to decorate their estate.

✅ Parents can see their estate filling up. This is the progress and feedback summary.

✅ The streak is forgiving: missing one day is OK. The exact rule goes in the spec, and earned items are never taken away.

**Analytics**

✅ The backend tracks usage so the team can monitor adoption and retention. The events go in the spec.

**Out of Experiment 2**

✅ Quest swapping and bookmarking

✅ Asking how much time the parent wants to spend

✅ The timer, including phone-face-down detection

✅ WhatsApp reminders

## 6. Look and feel

✅ The visual direction is **"Our HDB Estate"**. It's a whole Housing and Development Board (HDB) estate rather than a small house. The mechanics stay the same: collect items and decorate.

✅ The animation should have about half the polish of Duolingo's. The feedback should be just as good.

[Open] Art for "Our HDB Estate" isn't on the boards yet. This doesn't block the work, because the wireframes are greyscale.

## 7. Constraints

✅ It's a progressive web app (PWA), meaning a website that installs like an app.

✅ The infrastructure and database come first. Features are limited to what's feasible by launch.

✅ Making web-app notifications reliable on iPhones is a top-priority (P1) task for the developer.

✅ The team will get approval for all the personal data it collects. First we need to agree which data we collect. That list goes in the spec.

✅ The designer's guardrails take priority over this brief. Any clash is flagged for the client to decide.

## 8. What I want from the designer

✅ No high-fidelity mock-ups. The requirements will come from five flows:
1. Onboarding
2. Logging a quest
3. Rewards for completing a quest, including getting an item and using it
4. Progress and feedback summary: seeing your estate fill up
5. Backend analytics and telemetry to track and monitor usage

✅ Work in three stages, stopping for approval after each.

✅ Deliver clickable greyscale wireframes and a `spec.md` that Engineering can build from.

---

**Sources:** client answers in chat (2 Dec 2026), `high-level-requirements.pdf`, `feature set.pdf`, `ui-design-direction.pdf`, `Quests-tips.pdf`
