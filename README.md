# bachatea.me

Bachateame: where passion meets the playlist.

A static site, with no build step:

- `index.html` has the page, the interactive basic step, the tap-on-1 game and the events calendar.
- `audio/` holds the three style loops (Dominican, Moderna, Sensual). Each one is cut to start on count 1, and the beat period is set in `TRACKS` in `index.html`.
- Events live in `window.EVENTS` in `index.html` for now. They will move to `events.json`, filled from the Bachata Serbia Facebook group.

To deploy, copy the folder as it is to any static host, or serve it with GitHub Pages from `main` / root.
