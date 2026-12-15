# Chess Atlas

See your Chess.com win, draw and loss record by opponent country on a world map.

## Features

- Time ranges: last 3, 6 or 12 months, or all time
- Map modes: most played, win rate, most wins, most losses
- Minimum-games threshold for percentages
- Zoom, pan and hover details on the map
- Summary cards and a searchable, sortable leaderboard
- Special regions and unknown flags listed below the map
- Opponent countries cached in your browser for faster repeat searches

## Run it

There is no build step. Open `index.html` in a current browser with an internet connection, enter a username and press **Analyze**.

To serve it locally instead:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## How it works

1. Fetches your monthly game archives from the [Chess.com Published-Data API](https://api.chess.com/pub/).
2. Records each game as a win, draw or loss.
3. Looks up each unique opponent's profile country, at most 3 requests at a time, retrying with backoff when rate limited.
4. Groups results by country. England, Scotland and Wales flags count toward the United Kingdom.

The first search of a large history can take a long time, since each new opponent needs one request.

## Built with

React, TypeScript and Tailwind CSS (compiled in the browser), d3-geo, TopoJSON, [world-atlas](https://github.com/topojson/world-atlas) and [FlagCDN](https://flagcdn.com).

Browser console warnings about the Tailwind CDN and in-browser Babel are expected with this no-build setup.

## Privacy

The app has no server of its own. Your browser requests data directly from Chess.com, and loads scripts, fonts, map data and flags from third-party CDNs. Opponent usernames and country codes are cached in `localStorage`; clear your site data to remove them.

## Disclaimer

Independent community tool using the Chess.com Public API. Not affiliated with or endorsed by Chess.com.