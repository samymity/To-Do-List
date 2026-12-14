# Reusable app template prompt

Copy this prompt for a new app and fill in the brackets.

```
Build a mobile-first single-page app called [APP NAME].

Layout:
- A fixed bottom bar with tabs. Tabs: [Tab 1 name], [Tab 2 name], [Tab 3 name].
- Keep all tab names and icons in one config list at the top of the code, e.g.
  const TABS = [{id:"tasks", label:"[Tab 1 name]", icon:"✓"}, ...]
  so I can rename a tab by changing only that list.
- Add a Settings screen where I can rename any bottom-bar tab inside the app, and save the names.

Each tab:
- [Tab 1]: [what it does, e.g. to-do list with add, check off, delete]
- [Tab 2]: [e.g. notes list as cards; tapping a note opens it as its own page; saves as I type]
- [Tab 3]: [e.g. settings]

Rules:
- Save all data in the browser (localStorage) under the key "[appname]-data", so it stays after closing.
- Clean, simple design, large touch targets, works offline.
- One HTML file, no build step.
```

Robot analogy: the bottom bar is the robot's control panel, and the TABS list is its label sticker sheet. Swap the stickers and the buttons get new names, without rewiring the robot.
