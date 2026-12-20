# 4th Quarter Ready

A single-page training plan and tracker: today's session with tappable set circles, readiness check, rest and interval timers, physio core list, Achilles log and a progress log. It installs as an app (PWA) and works offline.

Everything is in `index.html` (vanilla JS and CSS, no build step). The training plan is the `PLAN` object at the top of the script.

## Files

| File | Purpose |
|---|---|
| `index.html` | The app. Plan data at the top, logic below, Firebase module at the end. |
| `firebase-config.js` | Public Firebase web config for the project `q-ready-5216b`. No secrets. |
| `firestore.rules` | Database rules: one private document per signed-in person. |
| `manifest.webmanifest`, `sw.js` | Install and offline support. |
| `proxy/worker.js` | Cloudflare Worker that passes on the referee calendar (see section 3). Deployed separately on Cloudflare. |
| `icon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` | Icons. |

The `.xlsx` sheets in this folder are your old plans; they are not part of the app and need not be uploaded.

## 1. Put it on GitHub Pages

1. On <https://github.com> click **+ → New repository**, name it e.g. `4q-ready`, set it to **Public**, tick **Add a README file**, **Create repository**.
2. **Add file → Upload files**. Drag in every file from the table above plus this `README.md`. **Commit changes**.
3. **Settings → Pages → Build and deployment**: **Deploy from a branch**, branch `main`, folder `/ (root)`, **Save**.
4. After a minute or two the app is live at `https://dankerschen.github.io/4q-ready/`.

**Install it:** on iPhone/iPad open the link in Safari, then **Share → Add to Home Screen**. On Android or desktop Chrome use **Install app** in the menu.

## 2. Firebase (sign-in and sync)

The app uses its own Firebase project, `q-ready-5216b`. One-time setup in <https://console.firebase.google.com>:

1. **Build → Authentication → Get started → Sign-in method**: enable **Google** and **Email/Password**.
2. **Authentication → Settings → Authorized domains → Add domain**: `dankerschen.github.io`.
3. **Build → Firestore Database → Create database**: pick a location near you, start in **production mode**.
4. **Firestore Database → Rules**: replace everything with the contents of `firestore.rules` and click **Publish**. Each person can then read and write only their own document `workouts/{uid}`.

## 3. Game calendar proxy (optional)

In **Options (☰, top right) → Game calendar** each referee can paste the link to their own FLBB calendar (`webcal://www.luxembourg.basketball/…/XXXXXXXX.ics`). Game days then come from the calendar, and a week with a game from Monday to Friday, or with more than one game, switches to the lighter version by itself.

The federation's server does not let a web page read the calendar directly, so the app needs the small proxy in `proxy/worker.js` (Cloudflare Worker, free plan). Without it, only the "Upload an .ics file" option works.

1. <https://dash.cloudflare.com> → **Workers & Pages → Create → Worker**, name it e.g. `4q-ready-calendar`, **Deploy**.
2. **Edit code**, replace everything with the contents of `proxy/worker.js`, **Deploy**.
3. Copy the worker address (`https://4q-ready-calendar.<account>.workers.dev`) into `calendarProxy` in the `PLAN` object at the top of `index.html`, bump `VERSION` in `sw.js`, and upload.

The worker only fetches `.ics` files from `luxembourg.basketball`, only answers pages from `https://dankerschen.github.io`, and stores or logs nothing. The app keeps only each game's teams, league, place and time; the list is cached on the device and refreshed a few times a day.

## How saving works

- **Signed out:** data is saved in that browser only (localStorage).
- **Signed in (Google or email):** data is saved to the private document `workouts/{uid}` 1–2 seconds after each change and when the page is hidden. The header shows *Saving…*, *All progress saved* or *Couldn't save — check your connection*.
- Before each save the app reads the cloud copy and merges it, so a second device does not overwrite the first. The merge is a union by date/id (sessions, core and yoga ticks, pain scores, tests, physio lists). Where both sides have the same entry, the newer one wins.
- On the first sign-in in a browser, the app offers to merge the data already in that browser into the account.
- While signed in, a copy stays in the browser so the app opens offline; it is removed on sign-out.
- **Progress → Backup** exports everything as JSON and imports (merges) a file.
- On sign-out the calendar link and the Down Dog link stay on the device; the progress stays in the account only.
- Calendar events that start with "Evaluation arbitre" (you supervise another referee) do not count as game days.
- Settings (keep awake, auto rest timer, sounds, your own sound files) stay per device.

Sign-in does not work when `index.html` is opened directly as a file; the app then runs signed out.

## Releasing a new version

After changing any file, bump `VERSION` in `sw.js` (e.g. `"v1"` → `"v2"`) and set `APP_VERSION` at the top of the script in `index.html` to the same value, and upload the changed files. Installed apps pick up the new version on the next start after the one that downloads it.

## Editing the plan

Open `index.html` and edit the `PLAN` object:

- `startDate`: the Monday of week 1.
- `blocks`: the block library. Each item has `reps`, `name` and optionally `how` (one-line explanation), `achilles` (minimum Achilles step) with `fallback`, `physioCheck`.
- `weeks`: the week grid. Each day lists `{ block, sets, note }`; `sets` is the number of circles.
- After the last week the app repeats weeks from `repeatFrom`.

Every session has a **Normal week / Game week · light** switch. It is set by itself from the week (a game week from your calendar or the Week view selects Game week); tapping the other choice changes only that session, also for the optional session that a game week drops. Under it: **⏱ Half time**, **Tired / mild symptoms** (light version) and **Unwell** (rest day); with none tapped the session is the normal one.

**Extra workout (v25)**: on an off or recovery day, Today has "+ Add a workout" with three proposals (this week's sessions, then last week's), always the normal version. It warns when a game or another workout is the day before or after, or the Achilles was 4/10 or more this morning. An extra counts as done but not as planned (e.g. Workouts 3/2), can't be moved, and can be removed again.

**Split floating bar (v26, replaced by the home page tiles in v28)**: once the Start button scrolls out of view, the bar above the tabs has two halves: "▶ Workout" (or "▶ Continue") opens the workout screen, "✚ Physio core" jumps to the Physio core card on Today (with a ✓ once a round is done).

**Equipment and FIBA conditioning (v27)**: Options → Equipment sets what the workouts use. *Strength*: Home (kettlebell & macebell) or Gym; Gym swaps the kettlebell, macebell and loaded calf blocks for machine, cable and dumbbell versions (seated calf machine for the soleus). *Conditioning*: Running outside, Treadmill (1 % incline; the sprints become 20 s surges with preset speeds, never jumping on or off the belt), Gym machines (bike, rower, elliptical), Kettlebell or Macebell. On an off or recovery day, "+ Add a workout" now also offers three conditioning sessions after the FIBA referee training plan 2025-27: Endurance (easy base), Fartlek and Repeated sprints, each in the version for your conditioning equipment. Running drills follow the Achilles steps (sprints from step 3, the FIBA ladder and 14 m court shuttles from step 4); the sprints have no macebell version and use the kettlebell one. A finished session keeps the equipment it was done with. Game days have an optional Morning activation card (FIBA game-day workout, with short build-ups only from Achilles step 3).

**Timers in the workout (v29).** An exercise that asks for a time (45 s, 20 s/side, 20 min) has a ▶ button that starts that countdown (labelled Go). Ticking a set starts the rest timer straight away: the block's own rest, else 45 s for any block with more than one set (change it in Options > Timers).

Options > **Timers** holds the auto-rest switch, the default rest, the quick rest buttons, a rest time per block, and your saved interval timers (edit, remove, add new). Reset rest times puts everything back to the plan's values. These settings are kept on the device.

**New home page (v28).** Today shows the week calendar and big buttons: Workout and Physio core on a workout day; Physio core and Yoga on an off or recovery day, with "Add a workout" under them; Physio core on a game day. The timers are gone from Today (they are inside the workout). Workout opens its own page with the overview and, from "Start workout", the step-by-step screen. Physio core is a page too: the list, today's rounds, and "Start" walks through the list one exercise at a time and counts the round at the end. The physio list (paste from Google Keep, edit, older lists) moved to Options > Physio core list. The Week page switches between this week and next week, shows what each day holds, lets you move workouts or add one on a free day, and has "Week looks good" for the week ahead plus an overview of the next three weeks. On Sunday from noon Today shows a one-line reminder to plan next week. The Yoga page has two options: "Short routine" (the mobility and off-day exercises, on its own page) and "Down Dog" (opens your link, or the default), plus a Done button. On a game day the four buttons sit in a 2 × 2 grid: Morning activation, Game warm-up (warm-up and after-game stretch), Physio core and Yoga.

**Design (v24)**, after comparing the top workout apps (Hevy, Strong, Fitbod, Peloton, Ladder, Nike Training Club and others): orange is the only strong colour on a neutral background; other kinds of card keep a thin coloured top line. The workout screen is always dark and logs each set as a row (Set · weight · ✓) that turns green when ticked. This week shows as two rings (Workouts, Physio core). On workout days "Start workout" stays pinned above the tab bar while its button in the card is out of view.

**Colours** have one meaning each: orange = workout and what to do now, green = done, red = pain or time over, violet = yoga, teal = physio core, rose = Achilles, blue = games. Headings are dark; the colour sits in the card's top edge and title. Today and Week show **this week's progress** (workouts done of planned, physio core days of 7); a full bar turns green.

On a workout day, Today shows an **overview** (blocks and sets) with **▶ Start workout**, which opens a full-screen workout: one block at a time with big set circles, its rest chip, Back/Next, and the timers along the bottom; after the last set of a block it moves on by itself, and after the last block it offers Finish session. "Show every exercise on this page" gives the old full list, where a timer bar sits above the menu (rest 45 s–2 min, the day's intervals, + for your own). Each block has a ⏱ chip with its own rest (strength 90 s, calf 45 s, accelerations 2 min), and ticking a set starts that rest. Tap the running rest bar for a full-screen countdown (amber for the last 10 s, red when over); the interval timer goes full screen while it runs. The block you are on is marked "now", and after its last set the screen moves to the next one. Scores already given, a physio core day with a round done, and the Welcome back and Plan next week cards fold to one line.

**Sounds and music:** the app's sounds mix with Spotify or other music and never stop it; the iPhone silent switch then mutes them. Options → **Loud** plays timer sounds on silent too, but iPhone then stops other music while a timer runs.

On **game days** a card has the FIBA referee warm-up (timed from 20 minutes before tip-off, with an Achilles prep before it and a half-time line) and the FIBA post-game stretch.

Blocks with a "kg used" box show **Last time** (the weight and date you last entered for that block, with "Use" to copy it). **Session done** opens a short summary: sets, weights against last time, the Achilles to log tomorrow morning. **Progress** has trend charts (max tests, the weekly Achilles score, physio core days, kg per block) and **monthly reports**; on Today a card offers last month's report once. The **rest timer** has −15/+15 and counts the time over in red after the end; rest and interval timers come back if the phone closes the app.

**Options → Pause the plan** stops workouts and the carry-over until you resume (physio core, yoga and game days go on); Resume restarts the plan the next Monday at the week you paused in. After 10 days without a finished workout, a "Welcome back" card offers: ease back in (the week you stopped in, as the light version), start again at week 1, pause, or carry on.

After a break, **Options → Restart the plan** (or the "Welcome back" card) restarts the plan on a chosen Monday at a chosen week; the weeks until then count as a break. A workout of the current week that was not started moves by itself to the next free day of that week (optional workouts are dropped instead). Each workout has a "Half time" switch (half the sets of every block), and the warm-up can be switched to a light kettlebell version.

Workouts can be moved to another day of the same week ("Move" on the Today screen or in the Week view; two workouts swap). On Sunday from noon the Today screen asks you to plan the coming week; add `?plan=1` to the address to see that card any day.

To preview another day, add `?date=2026-11-17` to the address.
