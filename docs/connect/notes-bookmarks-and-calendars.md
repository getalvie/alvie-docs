# Notes, read-later apps and calendars

## 1. Notes and library (`/notes`)

Everything lives in one searchable place powered by SQLite `FTS5` + `sqlite-vec` / cosine Reciprocal Rank Fusion:
- **Built-in notebook**: Create, read, and edit plain Markdown notes stored in `./data/vault/` with zero external apps.
- **Obsidian / Logseq / Syncthing**: Mount your existing Markdown folder to `./data/vault` in Docker and use the integrated reader's `obsidian://` deep link when desired.
- **Other notes apps and document stores**: Add tokens in Settings for **Notion**, **Joplin**, **Outline**, **Paperless-ngx**, or **Papra**, or drop PDFs into `./data/documents/`.
  - **Paperless-ngx**: its address (for example `http://paperless.home.arpa:8000`) and an API token from your Paperless profile. Documents are searchable by their text. Tested on 6 Dec 2026 with a real library of about 800 documents.
  - **Notion**: an internal integration token (Notion: Settings, Connections, Develop or manage integrations), then share the pages you want with that integration. Each page's title and its text (paragraphs, headings, lists and to-dos at the top level of the page) are searchable; text inside toggles or nested blocks is not yet included.
  - **Joplin**: the Joplin desktop app on the computer Alvie runs on, with Docker Desktop (tested on a Mac on 11 Dec 2026; Windows should work the same way but isn't tested yet). In Joplin's settings, under **Web Clipper**, click **Enable Web Clipper Service**, then copy the token from **Advanced options**, **Authorisation token**. In Alvie, the Web Clipper address is `http://host.docker.internal:41184`. Every note's title and text are searchable, an edit in Joplin is picked up at the next sync, and **Open in Joplin** opens the note in the app. Joplin has to be open for a sync: while it's closed, the sync says "Joplin could not be reached" and the notes Alvie already has stay searchable. On Linux, Joplin's Web Clipper only answers on the computer itself (`127.0.0.1`), which Alvie's container cannot reach, so Joplin isn't supported there yet. Checked with Joplin 3.7 on 11 Dec 2026.
  - **Outline**: its address and an API key (Outline: Settings, API). Every document is searchable by its text. Tested on 30 Nov 2026.
  - **Papra**: its address and an API key with the **organizations:read** and **documents:read** permissions (Papra: Settings, API keys). Every organisation the key can read is included. Tested on 30 Nov 2026.
- **PDF and Word files**: PDFs and Word (`.docx`) files in `./data/documents/` or anywhere in the notes vault (not hidden folders such as `.obsidian` or `.trash`) are listed under Documents and searchable by their text (PDFs: first 40 pages, up to 25 MB). A scan with no text is listed by its name. Changed files are read again at the next sync; deleted ones leave the library. Older `.doc` files are not read.
- **Opening the original**: the reader shows each item's text. **Open original** fetches the file through Alvie itself (from these folders, or from Paperless-ngx or Papra on your behalf), so it works on any device that can open Alvie: PDFs open in the browser, Word files download and open in whatever the device uses for them. **Open in Paperless**, **Open in Outline**, **Open in Karakeep** and similar go straight to that service and only work where it is reachable (for example at home or over your VPN). If Alvie reaches a service on a home address (for example `http://paperless.home.arpa:8000`) but you open it from outside through your own domain (for example `https://paperless.example.com` behind nginx), add that under **Address for your browser** for Paperless-ngx, Karakeep or Outline: Alvie keeps syncing over the home address and the Open in links use the domain. Without it, a link to a home address is labelled "Home network only". **Open in Obsidian** and **Open in Joplin** open those apps and only work on a device that has them; Joplin's link works on the desktop app only.
- **The "Lately" summary** on Notes: when an AI provider is set up, the titles and first lines of your 30 newest notes, saved articles and research go to it (never journal entries), at most twice a day. Turn it off under Settings, You.

Services on your home network work: use their address as you would in a browser, such as `http://paperless.home.arpa:8000`, its IP address on your network, or, in the same Docker setup, the container name (`http://paperless:8000`). Alvie's own containers can never be used as a source.

**Everything, not just the newest.** Every source here (and every read-later app below) is read in full, page by page, so a scanned certificate from years ago is as findable as yesterday's letter. The first sync of a large library takes a while (expect minutes for a few thousand documents, longer if a cloud model makes the search embeddings); after that, Alvie asks each service only for what changed, every hour, and reads everything again once a week to catch anything missed. Unchanged documents are skipped, so they cost nothing to re-read. For safety, each source stops at 5,000 items per sync. Documents deleted in the source stay searchable in Alvie for now.

If one source is down or misconfigured, the others still sync, and **Sync** on the Notes page says which one failed. The same sync also runs by itself every hour.

## 2. Read-later apps

Use the built-in **Save link** button (or the Android/desktop PWA `/share` sheet; on Android, Chrome's share sheet requires the app to be installed as a WebAPK from a publicly reachable manifest rather than a private Tailscale hostname or Cloudflare Access-gated page) or connect **Karakeep**, **Linkwarden**, **Wallabag**, **Readwise Reader**, or **Raindrop.io** in Settings.
- **Karakeep**: its address and an API key (Karakeep: Settings, API keys). Saved links and notes, with your own notes on them, are searchable. Tested on 6 Dec 2026 with a real library of about 370 bookmarks.
- **Linkwarden**: its address and an access token (Linkwarden: Settings, Access tokens). Tested on 30 Nov 2026.
- **Readwise Reader**: an access token from readwise.io/access_token. Saved articles with their text, summary and your document notes are searchable; highlights stay in Reader. Tested on 11 Dec 2026.
- **Raindrop.io**: a test token from a Raindrop app you create. In Raindrop's settings, open **Integrations**, then under **For developers** click **Create new app**, give it any name and accept the API terms. Open the app and click **Create test token**. Bookmarks are searchable with their title, excerpt and note. Tested on 11 Dec 2026.
- **Wallabag**: Wallabag's API tokens only last an hour, so give Alvie the client ID and client secret from Wallabag's **Developer** page (create a client there) plus your Wallabag username and password; Alvie fetches a fresh token at each sync. Tested on 30 Nov 2026.
- Reading tags tell chat which topics you enjoy.
- Two unread articles appear on Now (`/`) as **Saved for a quiet moment**, higher up after 17:00. Hide the card with its cross and it stays hidden for the rest of the day.

## 3. Calendars, filters and mail

- Add read-only `.ics` feeds (ETag-cached with `RRULE` expansion in your configured timezone), CalDAV feeds, or Todoist tokens. Todoist brings in your open tasks every hour; a task you finish in Todoist is marked done in Alvie at the next sync, and one you finish in Alvie is completed in Todoist straight away ([Tasks](tasks.md)).
- **CalDAV** (Nextcloud, Radicale, Baïkal, Fastmail and others): the server or calendar address with your username and password (or app password). Tested on 30 Nov 2026 with a real Radicale, including repeating events and a wrong password.
- **Home Assistant calendars**: once Home Assistant is connected, choose **Home Assistant** as the type and pick the calendar (any `calendar.*` entity, such as a Local Calendar or a calendar an integration provides). Home Assistant expands repeating events. Tested on 30 Nov 2026 (Home Assistant 2026.11), and in daily use since 6 Dec.
- Build **calendar filter rules** (strip prefixes like `[s]`, hide all-day events, hide declined invites, or exclude keywords) without touching code.
- Configure standard **RFC 3501 IMAP** (`imap_host`, `imap_user`, `imap_password`) for parcels, offers and answers about your mail (see [Mail](mail.md)). Alvie connects on port 993 and needs a certificate your computer trusts, which suits Gmail, Fastmail, iCloud and most providers (use an app password); a home mail server needs a real certificate too. Tested on 30 Nov 2026 with a real Dovecot mail server, including encoded and badly encoded subjects, and on 6 Dec with Gmail.

## 4. Google Calendar

There are three ways in. All are read-only: Alvie shows your Google events but never adds or changes them. Events you add in Alvie (in chat, or by saying yes to an evening suggestion) stay in Alvie's own calendar, on Now and in your briefings.

**The main way: connect your Google account (about 2 minutes).** This imports every calendar ticked in Google Calendar's own list (your main calendar plus shared ones such as a family calendar) for the next 30 days, keeps them current, and also lets you connect Google Tasks ([Tasks](tasks.md)).
1. In Alvie, open Settings, Connections, Calendars and press **Connect Google Calendar**. Google opens in a new tab: choose your account.
2. Google asks what Alvie can access. The boxes start empty, so tick both (calendars and tasks), then press **Continue**.
3. Google sends your browser to an `http://localhost/?...` address that will not load. That is expected: copy that page's whole address, paste it into Alvie and press **Finish connecting**. The address works once, for a few minutes.

Alvie has no server in the middle: your events and tasks go straight from Google to your computer. Google has reviewed Alvie's sign-in for these two permissions, and everyone's copy of Alvie uses it, the way other desktop apps do.

**Without signing in: the secret address (about 2 minutes).** In Google Calendar on the web, open a calendar's **Settings and sharing**, copy **Secret address in iCal format**, and add it in Alvie as an `.ics` feed (Settings, Connections, Calendars). Repeat for each calendar you want. There is nothing to set up in Google Cloud. The trade-offs: it is one feed per calendar, Google can take several hours to show a change in it, and anyone who has the address can read that calendar, so keep it to yourself (**Reset** next to it in Google makes a new one).

**Your own Google client (optional, about 15 minutes).** If you would rather not use Alvie's sign-in, or you built Alvie from source (which comes without it), register a client of your own:
1. In Google Cloud Console, create a project, enable the **Google Calendar API** and the **Google Tasks API**, and create an OAuth client of the type **Desktop app**. "Desktop app" is only the kind of client; there is nothing to install.
2. In **Google Auth Platform -> Audience**, click **Publish App**. Left in Testing, Google ends the sign-in every 7 days. Because the app is yours and not reviewed by Google, it shows an "unverified app" warning when you sign in: choose to continue.
3. In Alvie, open Settings, Connections, Calendars. Under **Google sign-in**, save the client ID and client secret, then connect as above. A client of your own is always used before Alvie's. If Google is already connected, press **Disconnect** first to switch.

To disconnect, press **Disconnect** next to Google Calendar in the same place. Alvie deletes its sign-in token and every event and Google task it imported, then asks Google to end its access, so Alvie also leaves the list of apps on your Google Account's [Third-party apps and services](https://myaccount.google.com/connections) page. If Google can't be reached at that moment, remove Alvie on that page yourself. Nothing is changed in your Google Calendar or Google Tasks.

Tested on 30 Nov 2026 with a real Google account with several calendars, and on 16 Dec the whole Connect sign-in and Disconnect with the sign-in that comes with Alvie 1.0.1.
