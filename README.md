# My To-Do List

A simple personal to-do list app that works well on a phone.

## What it does

- **Daily** tab: a checklist that starts fresh every day. It begins with Exercise, Good posture and Brush teeth (morning and evening); add your own as **Once a day** or **Morning + evening**, and remove any with **Undo**. Use the arrows, the date or the 30-day grid to see or fix an earlier day. It shows today's ticks, full days in a row and full days in the last 30. Every day is kept (not just the last month) until **Reset all**, which brings back the starter items. Removing an item keeps it on past days
- **Notes** tab: write separate notes, each its own page with a title, text and colour. The tab lists them newest first (with search once you have a few); notes save as you type and can be deleted with Undo
- Three buckets at the top of Tasks: **Today**, **Week** and **Month**, each with its count, time left and a progress bar. New tasks go into the bucket you're in; the small **→ Day / → Week / → Month** buttons on a card move it
- Add a task (type it and press **Add** or Enter) and pick a colour: soft yellow, green, red or brown
- Tick the box to mark a task done (with a small confetti burst); a ring at the top shows how much is done
- Tap a task's colour dot to change its colour
- Tap a task card to open it full screen: rename it, mark it done, change its bucket or colour, and read or write comments (timestamped, each deletable). **Back** (or the phone's back gesture) returns to the list
- Tap the X, or swipe left on a phone, to delete a task, with **Undo** for a few seconds
- Filter by **All**, **Active** or **Done**, and **Clear done** in one tap
- A bottom tab bar, like a phone app, switches between **Tasks** and **Calendar**
- **Year** tab: all 12 months of 2026 or 2027 with today circled; tap a month's name to open it in Calendar
- **Day events**: tap any day in the Year or Calendar view to open that day full screen. Write events or notes for it, pick a colour, and delete them (with **Undo**). Days with events show in their colour on the Year and Calendar views, so you can see your whole year at a glance. **Back** returns to where you were
- **Live info** at the top of Tasks, from free web APIs that need no key:
  - **Weather** where you are (Open-Meteo): now, today's high and low, and chance of rain. Tap it once to share your location (kept rounded, only on this phone); tap again to refresh
  - **Quote of the day** (DummyJSON): a new one each day; tap it for another
  - **US public holidays** (Nager.Date): a small red dot on the day in Calendar and Year, and the holiday's name on the day page
  - Each answer is kept on the phone, so the app still works offline. **Reset all** also forgets your location
- **Calendar** tab: today's date, this month's grid with today circled, how many days are left in the month (and the year); page through months and tap any day to see how far it is from today
- **App lock**: in Settings, set a 4-digit PIN. The app then asks for it every time it opens, and again after 30 seconds away. You can change the PIN, lock now or turn the lock off (both need the current PIN). 5 wrong tries wait 30 seconds. **Forgot PIN?** can only erase everything and unlock. The PIN is kept on the phone as a salted hash, never as plain digits
- **Wins** tab: write down what you achieved each day. Wins are grouped by date; use the arrows or tap the date to look back at any day, see today's count, your streak and the total, and tap a day in the history list to open it. Delete has **Undo**. Wins are kept only in this phone's local storage (key `todo.achievements.v1`), and **Reset all** clears them
- **Versions** tab: a changelog of yourself. Write one line for each version of you: **Small step** goes 1, 1.1, 1.2 and **Big change** goes to 2. The version you are on now shows big at the top, with every earlier one below. Add when it was (optional), or edit the number, the line or the date later. Under **Working on**, list what you want to change and tick it when fixed; ticked ones are saved with your next version. Delete has **Undo**, and **Reset all** clears it
- **Settings** tab: opens with a **Hello Samy 👋** greeting, then install help, your data (with **Reset all**) and tips on how to use the app

## Your data stays until you press Reset all

Tasks, day events, notes, versions and the daily checklist are kept in three places, and the newest copy wins:

1. `localStorage`, read first so the list shows at once.
2. IndexedDB, the browser's on-device database. The app asks the browser for persistent storage so the phone does not clean it up. Tasks survive closing the app and restarting the phone.
3. When opened as a Claude artifact, a private copy in your Claude account (one record per task), so it also survives clearing the browser.

Only deleting a task, pressing **Reset all** (which also removes the PIN) (it asks first) removes data. Uninstalling the app or clearing the browser's site data also removes the on-device copy.

## Install it as a phone app

The app is a small installable web app (PWA): `manifest.webmanifest` gives it a name and icon, and `sw.js` keeps it working offline.

1. Host the repo with GitHub Pages (Settings, Pages, deploy from the `claude/project-thread-vnsjm1` branch, the repo's only branch).
2. Open the Pages link on your phone.
3. Android (Chrome): menu, then **Install app** or **Add to Home screen**. iPhone (Safari): Share, then **Add to Home Screen**.

It then opens full screen from its own icon, like any other app. No build step: you can also just open `index.html` in a browser.

## Updates

Newest first. One line per change.

- 2026-12-28: Added a Versions tab: write how you change as version 1, 1.1, 2, one line each, with a list of what you are working on.
- 2026-12-25: Added a Daily tab: a checklist you tick each day, with the last 30 days on a grid and all past days saved.
- 2026-12-19: Added a Wins tab: daily achievements by date, saved on this device only.
- 2026-12-14: Added app-template-prompt.md, a reusable prompt for building new apps like this one (the app itself is unchanged).
- 2026-12-14: Added a Notes tab: write separate notes, each on its own page, and see them all in a list.
- 2026-12-11: Added live info from free APIs: weather, a quote of the day, and US holidays on the calendars.
- 2026-12-09: Added App lock: a 4-digit PIN screen so only you can open the list.
- 2026-12-08: Tap any day in the Year or Calendar view to add events for that day; days with events turn colourful.
- 2026-12-08: Added a "Hello Samy 👋" greeting at the top of the Settings page.
