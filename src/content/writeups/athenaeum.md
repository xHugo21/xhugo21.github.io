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
    aria-label="Walkthrough of athenaeum: the library with its filters and sorting, a book with its pace, time left and highlights, the vocabulary study card, reading statistics and the calendar"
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
    aria-label="The library in dark mode at phone width, a book with its cover and share image, the vocabulary study card, the statistics page and the calendar"
  ></video>
</figure>

## Syncing from KOReader

The main input is KOReader. The synchronization is achieved by using a plugin on the device that allows sending reading statistics over http(s): KoInsight's `koinsight.koplugin`. For a while the plugin ran unmodified, and athenaeum only implemented the server. With the time there was a need to implement additional features so the plugin was forked and we built `athenaeum.koplugin`, which the server now requires: payloads from older plugin versions are rejected. Up until today our fork has implemented the following changes:
- **Annotation type:** Missing annotation value that KOReader already recorded internally. Allows to easily manage distinction between highlights, notes and bookmarks.
- **Bearer token:** A secret used for authenticating the user on http(s) requests.
- **Vocabulary:** A new object that shares all marked words by the user from the vocabulary builder.
- **Simplification:** All parameters and information not used such as the device endpoint was trimmed.
- **Delta sync:** Only sessions, annotations and words newer than the last successful upload are sent, with an hour of overlap for a device clock that jumps backwards; a sync with nothing new sends nothing.
- **Batching:** The annotations that did change travel 25 books per request instead of one request per book, and sidecars that did not change are not parsed at all.
- **Sync on sleep:** The two modes that existed before are now one: Wi-Fi comes up only when KOReader's auto Wi-Fi toggle is on and the radio is off at that moment, and goes back to how it was afterwards. The sync is silent and takes in the books read and closed before sleeping too; with the delta sync it blocks the device for practically the same time as if there was no sync on suspend.
- **HTTPS:** Support for https servers; until now the plugin could only reach an http one.

Over Wi-Fi, the plugin sends books, reading sessions, highlights, notes, bookmarks and vocabulary words. The payload is keyed by MD5, so re-syncing updates the existing row instead of creating a duplicate. Sessions are upserted on `(book_id, page, start_time)`, annotations on `(book_id, datetime, page_ref)`, and the daily tables are rebuilt from the sessions after each import. The sync is idempotent: running it twice leaves the same archive. Words are inserted with `OR IGNORE`, so a re-sync never unlearns a word you have studied.

## Features

- **Library:** A cover grid or a shelf of spines, with search, sorting and filters by status, rating and label
- **Adding books:** By hand or from KOReader, possibility to add an ISBN fetched from Open Library or Google Books.
- **Statistics and calendar:** Totals, streaks, time per weekday and time-of-day profile, all time or any single year; per-day reading broken down by book.
- **Pace:** Reading speed in pages per hour, time left in the current book and a projected finish date.
- **Annotations:** highlights, notes and bookmarks, editable, exportable as Markdown and shareable as an image with the cover and rating.
- **Vocabulary:** Words saved in KOReader's vocabulary builder, each with the sentence around it; definitions in Spanish or English. Study mode with flip cards.
- **To-read list:** A wishlist kept apart from the library.
- **Command palette:** `⌘K` / `Ctrl+K` from any page to jump to a book, a section or an action, ranked by how often and how recently you pick them.
- **Own your data:** One SQLite file, self-hosted, no third party servers.

## Architecture

athenaeum is a single Rust binary on axum, rendering Minijinja templates and talking to SQLite through rusqlite. There is no separate frontend build, no external database, no queue and no object store. The browser gets server-rendered pages and a little vanilla JavaScript for search, filtering, the shelf view, the flip cards and the command palette.

That choice is about the machine it runs on. The same app in Python held around 60 MB of resident memory to serve a single reader; the Rust one holds about 9 MB, and it answers without an interpreter or a framework warming up behind every request. On a home server shared with other containers that is the whole point: the archive can stay resident all day and cost next to nothing. Nothing else moved — same templates, same SQLite file, same schema.

Raw events and derived views are separate. Books and sessions are the source of truth; the daily tables are rebuilt from sessions, so a repeated import converges instead of accumulating. SQLite runs in WAL mode with a busy timeout, and the database and cover cache live on one volume. A backup endpoint uses `VACUUM INTO` to produce a consistent copy while the app is running.

The external services are only the ones the archive cannot hold itself: Open Library and Google Books for ISBN metadata and covers, and three dictionary APIs for the definitions. Covers are fetched on demand and cached locally; a book without one falls back to a jacket drawn from its title and author, so the library does not depend on a third party being available to look complete.

```mermaid athenaeum architecture
flowchart LR
  B["Browser\nlibrary, stats, book pages"] -->|HTTP| A
  K["KOReader\n+ athenaeum.koplugin"] -->|Wi-Fi sync| A
  subgraph host["One container, one volume"]
    A["axum + Minijinja\npassword-gated UI\ntoken-gated sync"]
    DB[("SQLite\nWAL\nbooks, sessions,\nannotations, words")]
    C["cover cache"]
  end
  A --> DB
  A --> C
  A -.->|"ISBN + covers"| O["Open Library\nGoogle Books"]
  A -.->|"definitions"| D["Wikcionario, RAE\nEnglish dictionary"]
```

No social graph, no recommendation engine, no reading challenges and no subscription. Those are product features; this is an archive.
