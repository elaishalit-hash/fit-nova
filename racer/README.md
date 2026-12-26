# Cinder Coast

An original 3D arcade street racer in one file. Open `index.html` through any local web server
(for example `python3 -m http.server`) and play. It loads three.js r128 from cdnjs and two Google Fonts.

- Nine events on three courses: circuit races, time trials with a ghost, and warden getaways
- Four cars, paint and upgrades, bought with prize money; progress is kept in `localStorage`
- Keyboard, gamepad and touch

| Action | Keys |
| --- | --- |
| Drive | Arrows or WASD |
| Drift | Hold Space in a turn |
| Nitro | Shift or N |
| Look back / camera / reset | B / C / R |
| Pause / music | Esc or P / M |

Cars, courses, events and prices are the tables at the top of the script (`CARS`, `COURSES`, `EVENTS`).
