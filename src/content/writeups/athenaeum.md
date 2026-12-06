athenaeum is a lightweight self-hosted reading tracker with automated synchronization with KOReader.

## A personal tracker, not a library or a social network

That distinction matters because most tools in this space solve a larger problem. [KoInsight](https://github.com/Ko-Insight/KoInsight) is the closest product as it already had a KOReader plugin for updating your progress and a dashboard for statistics. However it was recently archived and points to alternatives that go in different directions.

[Goodreads](https://www.goodreads.com) is a hosted social catalogue: it is good at discovery and public shelves, but progress is often entered by hand, hosted on third-party servers and visible to everyone. On the other hand, [BookOrbit](https://github.com/bookorbit/bookorbit) and [Calibre-Web](https://github.com/janeczku/calibre-web) are multi-device library servers: they store, organise and deliver book files. BookOrbit does an excellent job in the statistics field but forces you to have the original ebook files hosted and synced through it which leads to an overhead for people that want to keep those two things separated.

athenaeum deliberately stays on the smaller side of that line. One user, one container, one SQLite file. It is not where the EPUBs live; it is where your reading history lives. It is small enough to run on a home server alongside other services and can be accessed from anywhere.

<figure class="writeup-video writeup-video-pair">
  <video
    class="writeup-video-desktop"
    src="/videos/athenaeum-demo.mp4"
    poster="/videos/athenaeum-demo-poster.jpg"
    autoplay
    loop
    muted
    controls
    playsinline
    preload="metadata"
    aria-label="Walkthrough of athenaeum: filtering the library by label, the shelf view, a book with reading speed and time left, its highlights, the to-read list, label management, reading statistics and the calendar"
  ></video>
  <video
    class="writeup-video-mobile"
    src="/videos/athenaeum-demo-mobile.mp4"
    poster="/videos/athenaeum-demo-mobile-poster.jpg"
    autoplay
    loop
    muted
    controls
    playsinline
    preload="metadata"
    aria-label="The library, a book with reading speed and time left, its highlights, the to-read list and the stats page at phone width, in dark mode"
  ></video>
</figure>

## Syncing from KOReader

The main input is KOReader. The synchronization is achieved by using a plugin on the device that allows sending reading statistics over http(s): KoInsight's `koinsight.koplugin`. For a while the plugin ran unmodified, and athenaeum only implemented the server. With the time there was a need to implement additional features so the plugin was forked and we built `athenaeum.koplugin`. Up until today our fork has implemented the following changes:
- Annotation type: Missing annotation value that KOReader already recorded internally. Allows to easily manage distinction between highlights, notes and bookmarks.
- Bearer token: A secret used for authenticating the user on http(s) requests.
- Vocabulary: A new object that shares all marked words by the user from the vocabulary builder.
- Simplification: All parameters and information not used such as the device endpoint was trimmed.

Over Wi-Fi, the plugin sends books, reading sessions, highlights, notes, bookmarks and vocabulary words. The payload is keyed by MD5, so re-syncing updates the existing row instead of creating a duplicate. Sessions are upserted on `(book_id, page, start_time)`, annotations on `(book_id, datetime, page_ref)`, and the daily tables are rebuilt from the sessions after each import. The sync is idempotent: running it twice leaves the same archive. Words are inserted with `OR IGNORE`, so a re-sync never unlearns a word you have studied.

## Features

- **Library** — a cover grid or a shelf of spines, with search, sorting and filters by status, rating and label; pick several books at once to relabel them or change their status. On a phone the shelf scrolls sideways, one book at a time.
- **Adding books** — by hand, with an ISBN or title search across Open Library and Google Books, a language filter and the edition spelled out before you commit. Paper books and books read before the e-reader are covered too.
- **Pace** — reading speed in pages per hour, time left in the current book and a projected finish date.
- **Annotations** — highlights, notes and bookmarks, imported or written by hand, editable, exportable as Markdown and shareable as an image with the cover and rating, rendered in the browser so nothing leaves the server.
- **Vocabulary** — the words saved in KOReader's vocabulary builder, each with the sentence around it; definitions in Spanish (Wikcionario, then the RAE) or English, studied as flip cards that flip by click, key or swipe, with learning kept across syncs.
- **Statistics and calendar** — totals, streaks, time per weekday and time-of-day profile, all time or any single year; per-day reading broken down by book.
- **To-read list and labels** — a wishlist kept apart from the library, and tags to browse it by.
- **Command palette** — `⌘K` / `Ctrl+K` from any page to jump to a book, a section or an action, ranked by how often and how recently you pick them.
- **Own your data** — one SQLite file, downloadable at any time.

## Architecture

athenaeum is a single FastAPI process serving Jinja2 templates and a SQLite database. There is no separate frontend build, no external database, no queue and no object store. The browser gets server-rendered pages and a little vanilla JavaScript for search, filtering, the shelf view, the flip cards and the command palette.

Raw events and derived views are separate. Books and sessions are the source of truth; the daily tables are rebuilt from sessions, so a repeated import converges instead of accumulating. SQLite runs in WAL mode with a busy timeout, and the database and cover cache live on one volume. A backup endpoint uses `VACUUM INTO` to produce a consistent copy while the app is running.

The external services are only the ones the archive cannot hold itself: Open Library and Google Books for ISBN metadata and covers, and three dictionary APIs for the definitions. Covers are cached locally; a book without one gets a generated SVG jacket, so the library does not depend on a third party being available to look complete.

```mermaid athenaeum architecture
flowchart LR
  B["Browser\nlibrary, stats, book pages"] -->|HTTP| A
  K["KOReader\n+ athenaeum.koplugin"] -->|Wi-Fi sync| A
  subgraph host["One container, one volume"]
    A["FastAPI + Jinja2\npassword-gated UI\ntoken-gated sync"]
    DB[("SQLite\nWAL\nbooks, sessions,\nannotations, words")]
    C["cover cache"]
  end
  A --> DB
  A --> C
  A -.->|"ISBN + covers"| O["Open Library\nGoogle Books"]
  A -.->|"definitions"| D["Wikcionario, RAE\nEnglish dictionary"]
```

No social graph, no recommendation engine, no reading challenges and no subscription. Those are product features; this is an archive.
