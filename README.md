# Gordon Bellamy · Speaking, Board & Advisory

Current GitHub Pages address: https://gordonusc.github.io/media-log/

This revision makes paid speaking and board/advisory inquiries the primary journeys while retaining a searchable media record and the original accessible archive destinations.

Static site: index.html, site.css, site.js and media-data.js. No package install or build is needed. Serve the repository with a local HTTP server. No backend or third-party analytics; inquiry fields remain in page memory. YouTube is loaded only on click.

## Pages
- index.html: current proposed speaking/board experience
- archive.html: original August 2026 main page, retained as history
- eyes.html: existing eye-gaze archive
- hello.html: existing welcome for Joey

The 53-record collection (four 2026 entries added through the November 27 Bloomberg Television appearance) merges one duplicate, corrects MDEV's event year and the Digital Civics URL, and labels records without public references. See REVIEW.md for the critique, source evidence, remaining opportunities, and validation limits.

## Local checks
JavaScript syntax: node --check site.js
Dependency-free regression checks: `node tests/record-core.cjs` (mock DOM and static anchors; does not verify rendering).
Full DOM checks: `node tests/interface.cjs` and `node tests/archive.cjs`, with jsdom available to Node. For an isolated existing install, set `JSDOM_PATH=/absolute/path/to/node_modules/jsdom`. Test dependencies are never shipped to visitors.

The current record supports bookmarkable searches, for example `?media=screen&q=Netflix#record`. Categories are `stage`, `screen`, and `else`; omitting `media` searches all categories. Search matches all supplied words across years, titles, venues, people, and context. “Clear search & filters” returns to the full collection.

## Assets
USC portrait: https://cinema.usc.edu/images/directory/66A6FD4F_DC09_4CA7_42C07DBE5C0971B9.jpg
Additional existing public headshot: https://www.kepplerspeakers.com/bellamy-g.jpg
UConn video thumbnail: https://i.ytimg.com/vi/Lb8ZcOXPQ-I/hqdefault.jpg
Clash Display and Switzer fonts are retained from the previously published page's embedded assets. No generated likeness or testimonial is used.

The record also accepts `year`, drawn from years present in the collection: `?media=screen&year=2020&q=Netflix#record`. Year, category, and text filters combine; “Clear search & filters” resets all three. The embedded UConn video has a “Stop video” control that removes the player, restores its poster, and returns keyboard focus to Play.

Additional DOM checks: `JSDOM_PATH=/absolute/path/to/node_modules/jsdom node tests/year-video.cjs` covers year filtering, navigation recovery, video unloading, and focus return. Actual YouTube playback and clipboard permissions require browser checks.
