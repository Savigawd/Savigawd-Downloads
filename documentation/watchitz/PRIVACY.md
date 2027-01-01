# Watchitz privacy

Short version: **your viewing history stays on your PC.** Watchitz has no account, no server, no
analytics and no ads.

## What Watchitz stores, and where

Everything lives in Watchitz's own folder for your Windows account (`%APPDATA%\Watchitz`):

- your series and movie libraries, watched episodes and movies (including how many times), notes
  and ratings;
- the history timeline and measured playback sessions;
- your settings, and your TMDB key if you add one;
- the list of browser helpers you've allowed.

You can export all of it (Settings → Your data), delete the history, or erase everything.

## What goes over the internet

Only what's needed to show artwork, episode lists and movie details:

- **Show lookups** to TVmaze (`api.tvmaze.com`) or, if you choose it, TMDB (`api.themoviedb.org`):
  the title of a show you add or watch, or the show's ID when refreshing it. Your history, ratings
  and notes are never sent.
- **Movie lookups** to Wikipedia (`en.wikipedia.org`) and Wikidata (`www.wikidata.org`), or to TMDB
  instead if you've added your own TMDB key: the title you type in movie search, or a movie's ID when
  adding or refreshing it.
- **Images** from `static.tvmaze.com`, `upload.wikimedia.org`, `thumb.wikimedia.org` or
  `image.tmdb.org`.
- **Links you click** (for example "Find on Netflix", a movie's IMDb page or Savigawd's links) open
  in your normal browser.

The app window is locked down to exactly these addresses.

## The browser helper

The optional Watchitz Helper runs only on these streaming sites (Netflix, Prime Video,
Disney+, HBO Max, Hulu, Crunchyroll). On those pages it reads the show and episode title and the
player's position, nothing else: no cookies, logins, payment details or other sites.

It sends that information **only to the Watchitz app on the same PC**, over `http://127.0.0.1:47631`
(a connection that never leaves your computer). Watchitz accepts it only:

- from a browser extension (web pages can't use it), and
- from a helper you have explicitly allowed (you can disconnect it in Settings → Browser helper).

While the app is closed, the helper keeps the latest progress of up to 50 playback sessions in the
browser's extension storage for at most 7 days, then sends it to the app or discards it.

## Permissions

- **App**: notifications (new-episode alerts), starting with Windows (only if you turn it on), and a
  `watchitz://` link so the helper's "Open Watchitz" button can open the app.
- **Helper**: access to the six streaming sites (to read the player), to `127.0.0.1:47631` (to reach
  the app), `storage` (the offline queue and connection status) and `alarms` (retrying once a minute
  while the app is closed).

## Contact

Questions: [savigawd.com](https://savigawd.com).
