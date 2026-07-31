# Getting Daily onto your phone

The whole app is one file: `index.html`. It needs to live at a web address so Safari will treat it as a real app. Pick one of the two paths below — the first takes about three minutes.

---

## Path A — Netlify Drop (fastest)

1. On your Mac, go to **https://app.netlify.com/drop**
2. Drag the entire **`daily-app`** folder onto the page.
3. It gives you a URL immediately, something like `https://sparkly-otter-2f9a1c.netlify.app`.
4. Click **Claim your site** and make a free account, or the URL disappears in a few hours.
5. In Site settings → **Change site name**, rename it to something you'll recognize.

To update it later: drag the folder onto the same site's *Deploys* page.

---

## Path B — GitHub Pages (free forever, better if you'll tinker)

1. Make a free GitHub account, then create a new **public** repo called `daily`.
2. Upload `index.html` to it.
3. Repo **Settings → Pages → Source: Deploy from branch → main → / (root)**. Save.
4. Two minutes later it's live at `https://YOURNAME.github.io/daily/`.

Editing `index.html` in GitHub's web editor redeploys automatically — you can change your checklist items from your phone if you ever want to.

---

## Add it to your home screen (iPhone)

1. Open the URL in **Safari** (must be Safari — Chrome on iOS can't do this).
2. Tap the **Share** button → scroll down → **Add to Home Screen**.
3. Name it `Daily`. Tap Add.

Now open it from that icon, not from a Safari tab. Launched from the icon it runs full-screen with no browser chrome, and — this part matters — iOS treats home-screen web apps as installed apps, so your saved data doesn't get swept up by Safari's automatic 7-day storage cleanup.

**Android:** open in Chrome → menu → *Install app* / *Add to Home screen*.

---

## How the data works

Everything lives in your phone's browser storage. Nothing is uploaded anywhere, and it works with no signal.

The trade-off: it's stored on **that one device**. If you open the same URL on your laptop, that's a separate, empty copy.

Two things protect you:

- **More → Export data** writes a `.json` backup. Do it every few weeks. Save it to iCloud Drive.
- **More → Import data** restores it, and is also how you'd move everything to a new phone.

Clearing Safari's website data would wipe it, so keep a backup around.

---

## What's in it

**Today** — your checklist, grouped into Morning / Midday / Pre-Training / Training / Evening. The block matching the current time is highlighted green and opens by default. Every box resets at midnight automatically, because checks are stored per-date rather than being "cleared." Water tracker at the bottom.

The list is day-aware. Weigh-ins only appear Mon/Wed/Fri/Sun. Jump work only on Wednesday and Saturday. The mobility/yoga session only on Thursday and Sunday. Foam rolling on Tue/Thu/Sat. Monday shows that week's bench prescription right in the training block.

**Lift** — today's session, exercise by exercise, straight out of your physique plan. Tap *+ add set*, punch in weight and reps. Under each exercise it shows what you did last time you trained that movement, so you know what to beat. The bench target recalculates every week off the wave (5×5 → 4×4 → 3×3 → test) and your true max. Arrows at the top move between days.

**Food** — tap a meal from your plan to log it; macros add up against 3,000 cal / 210g protein. Sunday auto-adjusts down to the rest-day number. Custom entry for anything off-plan.

**Shop** — the full weekly list organized by aisle, built from your dinner rotation. Check things off as you go, add your own items.

**More** — weight log with a rolling 4-weigh-in average (the number the plan actually asks you to react to), 14-day consistency strip, editable targets, quick links, backup.

---

## Two settings to change first

**True bench max.** More → Targets. It's set to **255**, not 285 — your physique plan flags that your logged working sets point to a real max nearer 250-260, and building the wave off an inflated number means missing reps in week one. Test it honestly, then set it here.

**Unit start date.** The app assumes Unit 1 begins **Mon Aug 3, 2026** and rolls forward in 4-week blocks forever (Unit 2 starts Aug 31, and so on). If you start on a different Monday, change `UNIT_START` near the top of `index.html`.

---

## Screen time links

Honest limitation: iOS blocks `App-Prefs:` URLs from Safari, so the Screen Time and Focus buttons under *More → Quick links* probably won't fire. The reliable workaround:

1. Open the **Shortcuts** app, make a shortcut that opens Screen Time (or turns on a Focus).
2. Name it something simple, like `ScreenTime`.
3. In the app: More → Quick links → add label `Screen Time`, url `shortcuts://run-shortcut?name=ScreenTime`.

Regular web links always work, so that section is also a decent home for anything else you check daily.

---

## Making changes

Everything is editable in `index.html`, and it's laid out to be edited — the top ~150 lines are pure plan data with nothing clever in them.

- `blocksFor()` — the daily checklist items and which time block they sit in
- `WORKOUTS` — the exercise lists
- `MEALS` — meal options and their macro estimates
- `SHOP_BASE` — the shopping list by aisle
- `BENCH_WAVE` — the 4-week percentages

Change the file, re-upload it, hard-refresh on your phone. Your logged data is untouched by updates.

One thing worth doing at the end of Unit 1 (Aug 30): the plan says to re-evaluate off four weeks of weight-trend data. Export your backup then and the numbers will be sitting right there.
