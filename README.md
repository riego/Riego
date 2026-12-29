# Planner

A one-file day, week and goal planner. Open `index.html` in a browser; there is nothing to install or build.

- **Today:** tasks fill a strip sized to your realistic hours. Plan too much and it suggests what to move, and to which day.
- **Week:** seven days with their load. Drag tasks between days, or click one to edit it.
- **Future:** goals (now, next, someday) with steps, plus a parking lot for side ideas.

Quick add reads the end of the line: `Send proposal tomorrow 45m 3pm !` (day, length, time, top priority). End with `later` to park it.

## Where data lives

Published as a Claude artifact with the `db` and `user` capabilities, the plan is saved privately to your account and syncs across devices. Opened as a plain file, it is saved in that browser only. The two do not share data.
