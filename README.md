# bachatea.me

Bachateame: where passion meets the playlist.

A static site, with no build step. Copy the folder to any static host, or serve it with GitHub Pages from `main` / root.

## What is where

- `index.html` has the page: the interactive basic step, the tap-on-1 game, the events and the mix player.
- `audio/` holds the three style loops (Dominican, Moderna, Sensual), all cut on a bar line. In `TRACKS` in `index.html`, `beat` is the beat period in seconds, `first` is the count the loop starts on, and `nudge` is a fine offset in seconds.
- `events.json` holds the events: Serbia first, plus nearby festivals. Upcoming events come first, and those that ended in the last 30 days appear under "The past month".

## Adding a mix

Append an entry to `MIXES` in `index.html`:

```js
{title: 'March Mix', genre: 'Bachata', url: 'https://bachata.rs/mp3/Dj%20DaX%20-%20March%20Mix.mp3'}
```

## Event fields (events.json)

| field | required | notes |
|---|---|---|
| `id` | yes | unique and stable; used in share links (`#ev-<id>`) |
| `title`, `type` | yes | `type` is one of Social, Party, Workshop, Festival or Ball |
| `date`, `time`, `end` | `date` | `YYYY-MM-DD` and `HH:MM`; an `end` earlier than `time` means after midnight; leave `time` empty when it is unknown |
| `end_date` | no | last day of a multi-day event |
| `styles` | no | any of bachata, sensual, salsa, kizomba |
| `country` | yes | `Serbia` or the neighbouring country; anything outside Serbia is filed under Region |
| `city`, `venue`, `address` | city | |
| `lat`, `lng` | no | puts a pin on the map and gives exact directions |
| `image` | no | poster URL; without one, poster art is generated |
| `url` | no | Facebook event, Instagram post or festival page; the button label follows the site |
| `organizer`, `price`, `about` | no | shown in the details sheet |

Set `"sample": false` and `"updated": "YYYY-MM-DD"` once real data flows in.

## Reports and suggestions

"Report a problem" and "Suggest an event" send the note quietly through FormSubmit (AJAX) to the site's events inbox. `REPORT_ENDPOINT` in `index.html` holds the FormSubmit alias, so the address isn't in the page. Nothing is posted to the group.
