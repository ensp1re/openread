# OpenRead

Anyone with an article link or a book file reads it in a calm, well-typeset page, with no account. People read for 30–120 minutes, close tabs by accident, and come back to their place.

Evidence behind the reading values: [RESEARCH.md](RESEARCH.md) (V- rows).

## Scope

- In: articles from a link or pasted text; EPUB, PDF, DOCX, TXT, MD and HTML files; Recent; resume; reading-time chart; export and import of settings.
- Later: MOBI, AZW3, FB2 and ODT; page-turn mode, highlights, full-text search; justified text and letter-spacing options (V-4, V-5 and V-11 advise against them as defaults).
- Out: accounts, sync, library, RSS and AI summaries; RTF and CBZ; Bionic Reading and paragraph dimming (V-40: no measured benefit).

## Invariants

Privacy and storage

- **INV-1**: No accounts and no database. Preferences, positions, Recent and reading time stay in this browser. Pasted text and files are never uploaded.
- **INV-2**: Opening a book must not tell any server: remote media is removed, and images are inlined within a 24 MB budget.
- **INV-3**: Files are parsed before they are stored, so nothing unreadable is kept. A PDF opened with a password is never cached: unlocking it once must not leave its text readable.
- **INV-4**: Removing a Recent item also deletes its stored file and position.
- **INV-5**: Export holds preferences and reading time only. Import replaces preferences and keeps the larger value per day. Recent files would not open in another browser.

Safety

- **INV-6**: The server never connects to private or local addresses. The DNS answer is checked at connect time and every redirect again, because a check before the connection can be bypassed.
- **INV-7**: All document HTML is sanitized before display, for every format.
- **INV-8**: Articles are parsed in a worker with a 20 s limit, a 1 GB heap and at most min(4, cores/2) at once. A 45 KB page of malformed nesting blocked jsdom for 11 s, so input caps alone are not enough.
- **INV-9**: Input caps are 4 MB and 75k tags. Large Wikipedia pages (about 3 MB, 43k tags) must still work.
- **INV-10**: A failure shows a plain reason and a way forward (retry, paste the text, open the original), never a stack trace.

Reading

- **INV-11**: Body text keeps 10:1 to 15:1 contrast and secondary text at least 4.5:1 in all four themes. Links are underlined.
- **INV-12**: Theme changes are instant. A color transition made the title unreadable for a moment.
- **INV-13**: Focus mode only removes controls. The bar returns after more than 48 px of upward scroll, because small scrolls back are rereading (V-41).
- **INV-14**: Coming back offers to continue in a card that does not block the page. Reload, Back and Forward restore the place silently (V-66, V-67).
- **INV-15**: Reading minutes are prose words / 238 (V-9), without code. Reading time counts only while the tab is visible and the user was active in the last 2 minutes.
- **INV-16**: Books show one chapter at a time and scroll; no page turns. It is the simplest layout that works on phones.
- **INV-17**: A document is a book from 2 sections and 12,000 words, or a PDF from 40 pages. An EPUB is always a book. A PDF without bookmarks is cut into 10-page chapters.
- **INV-18**: `/read/<host>/<path>` is the short address. A link that it would change (plain http, a query, a port) keeps `/read?url=`.

Technical choices that look wrong but are not

- **INV-19**: jsdom stays on 26.x. The dependencies of jsdom 30 `require()` ES modules, which Vercel's Node runtime refused.
- **INV-20**: EPUB uses our own parser on fflate: epub.js is unmaintained and foliate-js calls its API unstable (V-60).
- **INV-21**: PDF text is reflowed by our code, with a view of the original pages. The PDF worker is served from `/public` (V-64).
- **INV-22**: The reading chart is inline SVG without a chart library, to stay inside the home page JavaScript budget.
- **INV-23**: The article cache lives in the memory of one server process (10 minutes, 50 entries). Many instances would need a shared cache.

## External constraints

- **EXT-1**: Vercel functions reject request bodies over 4.5 MB, so files are parsed in the browser. [source](https://vercel.com/docs/functions/limitations) (checked 2026-09-17)
- **EXT-2**: Safari deletes stored data after 7 days without a visit, except for Home Screen apps. [source](https://webkit.org/blog/14403/updates-to-storage-policy/) (checked 2026-09-17)
- **EXT-3**: Some sites refuse automated readers; Medium answers 403. Pasting the text is the way out. (checked 2026-09-17)

## Open questions

- **Q-1**: Do sites complain about the browser-like User-Agent, which many of them need? Default: keep it and watch the error codes.
- **Q-2**: Do the defaults (20 px, 1.6, about 66 characters per line) suit most readers? There are no analytics by design, so this needs user feedback.
