# My To-Do List

A simple personal to-do list app that works well on a phone.

## What it does

- Add a task (type it and press **Add** or Enter)
- Tick the box to mark a task done
- Tap a task (or the pencil) to edit it; Enter saves, Escape cancels
- Tap the X to delete a task, with **Undo** for a few seconds
- Filter by **All**, **Active** or **Done**, and **Clear done** in one tap
- **Calendar** tab: today's date, this month's grid with today circled, how many days are left in the month (and the year)

Tasks are saved in your browser's `localStorage`, so they stay after you close the page. They live on that one device and browser only.

## Install it as a phone app

The app is a small installable web app (PWA): `manifest.webmanifest` gives it a name and icon, and `sw.js` keeps it working offline.

1. Host the repo with GitHub Pages (Settings, Pages, deploy from the `main` branch).
2. Open the Pages link on your phone.
3. Android (Chrome): menu, then **Install app** or **Add to Home screen**. iPhone (Safari): Share, then **Add to Home Screen**.

It then opens full screen from its own icon, like any other app. No build step: you can also just open `index.html` in a browser.
