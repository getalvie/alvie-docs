# What Alvie does

Every feature below is a module you can switch off in `Settings -> Advanced -> Features and add-ons` (except the briefing, which is the heart of the app). Until you connect your own sources, sample data fills each screen so you can see how it works; anything you add yourself replaces it.

## Briefings and schedule

### Briefings

Up to three a day, each set in `Settings -> Your day -> Briefings`:

- **Morning briefing:** a greeting (with your name, if you add it), then short points: last night's sleep with its start and end times once the whole night is in (or "not in yet" while your phone is still sending it; if it arrives after the morning briefing went out, the web briefing and Telegram message update in place until the evening briefing goes), the weather with any dry or wet spells and sunset, how much daylight has come back since the shortest day (from then until days pass 12 hours, once your home location is set), today's calendar, key dates in the next week, overdue and due-today tasks, your home sensors (marked "not updated since" a day when one has gone quiet for over a day, such as a watch that stopped reporting), and a free-evening suggestion. It ends with a closing line. Greetings and closings change from day to day and never repeat the last few. It is always written from your own data, the same way every time, with or without AI.
- **Workday wrap-up**, early evening (17:30 by default, weekdays only unless you change it): what you got done, what is still open, anything later this evening and tomorrow. On Fridays and weekends it reads differently. With an AI provider it ends with a short note about the day, on days with something in them.
- **Nightly wrap-up** (20:30 by default): today, what you got done, what is still open, tomorrow, the first sentence of your journal entry from a year ago (or, failing that, a month ago), an optional short note, then "How did today go?" and a closing line. A day you scored mood 1 or 2 is never brought back.
- Each message starts with one marker (🌅, 🌆 or 🌙) and uses bold for its labels on Telegram and WhatsApp. Push notifications, the outbound webhook and speech get plain text.
- **When the morning briefing goes:** at a set time, or "when I wake up". Wake-up needs a signal: Home Assistant (for example when you unplug your phone), an iPhone Shortcut, or last night's sleep data arriving. Signals before 04:00 are ignored, one before your "not before" time waits until then, and if none comes the briefing goes at your "send anyway" time. It is only ever sent once a day ([Home Assistant guide](../connect/home-assistant.md)). Opening the app early never stops the scheduled send.
- Delivery by notification (Web Push), Telegram, WhatsApp, an outbound webhook, or read aloud through Home Assistant.
- **A free evening, noticed:** when your evening (18:00 to 22:00) is clear, Alvie suggests one thing you said you wanted to do and can put it in Alvie's calendar with one tap (it shows on Now and in briefings, not in Google or iCloud, which Alvie only reads). It looks in your journal, in notes you tag `idea`, `wish` or `remember`, and at tasks marked low energy, never in saved articles or filed documents. One you turn down is not suggested again for two weeks.
- A daylight note from your home location (sunrise, sunset, a dry window for a walk).
- The latest briefing also sits at the top of Now, headed by its name (Morning briefing, Workday wrap-up, Nightly wrap-up). Fold it away and it stays folded for the rest of the day; **Refresh** writes it again from your latest data.

### Tasks and focus

A built-in task list with an energy level per task (low, normal, focus), so the briefing can suggest something light on a tired day. Tasks can have a due date and time: say "get the tyre changed on Friday at 10" in a voice note, a message or your journal and the task is due that Friday at 10:00 (Overview shows "Due Fri 4 Dec, 10:00"). Days, dates, "tomorrow", "tonight" and times such as "at 3pm" or "at noon" are understood; "at 3" with no am or pm means the afternoon. Tasks from Todoist and Apple Reminders appear alongside Alvie's own, and completing one in Alvie completes it where it came from where that app allows it ([Tasks](../connect/tasks.md)). In chat or by message, "I've done the tyre" completes the task.

### Calendars and schedule

- iCal (`.ics`) feeds, CalDAV servers (Nextcloud, Radicale, Fastmail and others), Google Calendar and Home Assistant calendars, merged into one schedule in your timezone, read-only. Recurring events are expanded safely. Events you add in Alvie stay in Alvie's own calendar.
- Filter rules hide or tidy events without code (strip prefixes, hide all-day or declined events, exclude keywords). Programmers can add a Python filter ([Extensions](extensions.md#calendar-filters)).
- Mail over IMAP: parcels on the Now page through shipped, out for delivery and delivered; offers to add renewals, bills and (if you switch it on) bookings to key dates or your calendar, with Yes and No; see [Mail](../connect/mail.md).

### Now (home, `/`)

The page Alvie opens on, in the spirit of Google Now: a horizon illustration for the time of day, today's briefing, and below it a short stack of cards for what matters right now, the most pressing first. Each card is something to glance at or act on, and a card only shows when it has something to say:

- **Next event**: an online meeting from 15 minutes before it starts, an in-person one from 30 minutes before its heads-up time (a fixed number of minutes before the start that you set in Settings, Your day, **Heads-up before events**; 25 unless you change it, and not a traffic estimate), and either while it is on, with a Join button for meeting links. Meetings with 10 minutes or less between them show as one block.
- **Focus**: one task to look at next (the oldest overdue, then one due today, then your newest), with a Done button. From 08:00 to 19:00.
- **Weather**: higher up the stack when rain is likely in the next twelve hours.
- **Sleep and recovery**: last night's sleep, its stages, readiness and a seven-day line. Numbers and plain comparisons with your own week, never advice. While your phone has only sent part of the night, the card says "Not in yet" and makes no comparison.
- **Frosty start**: from 05:00 to 09:59 when it is 2°C or colder, from a Home Assistant sensor mapped as `outside_temperature` or from your weather provider.
- **Needs a look**: any Home Assistant sensor you map with the category "Needs a look" (a leak, smoke, a door left open) that is on.
- **Solar and battery**: from Home Assistant sensors you map to the solar and battery roles: what you are generating, what you have made today, the battery level and, with your battery size set, whether it will fill today ([Home Assistant](../connect/home-assistant.md)).
- **Key dates**: birthdays, anniversaries and deadlines (an insurance renewal, a passport expiry, an MOT), counted down from two weeks before (or the warning you set), and for deadlines until two weeks after if missed. The morning briefing names those in the next week ("Sam's birthday tomorrow (turning 40)"). They are kept as notes in a folder of your notes folder (default `Key dates`; choose the folder in Settings, Your day, **Key dates**, under **Where they are kept**), one note per person or thing. You never need to open them; if you use a Markdown app such as Obsidian or Logseq on the same folder, they show there too. In the note's front matter, `birthday`, `anniversary` or `memorial` come round every year (`YYYY-MM-DD`, a date with slashes such as `04/05/2027`, or `MM-DD` without the year; slashed dates are read day first or month first as is usual for your time zone, which you can change under **Where they are kept**, and Alvie itself always writes `YYYY-MM-DD`); any key ending in `_due`, `_expiry` or `_renewal` (`mot_due`, `passport_expiry`, `home_insurance_renewal`) is a one-off deadline; `warning_days`, or `<key>_warning_days` for one date, changes how early it shows; `name`, `owner` and `notes` are shown too. **Add to notes** in Settings, or telling the assistant ("Priya's birthday is 3 December"), writes the note for you. **Change date** on the card, or telling the assistant, changes just that one line of the note.
- **Price drop**: an item on your price watch at or below your target price, with a link to the shop. Paused watches stay quiet.
- **Household routines**: jobs your home repeats, such as putting the bins out or feeding a pet, set in **Settings, Your day, Routines**. Each has a name, an optional note, the days its card shows (every week, or every two, three or four weeks from a date you give) and a time window, and shows with a **Done** button inside that window. Instead of days, a routine can follow a Home Assistant sensor that counts the days until something (a bin collection sensor, for example): it shows the day before and on the day, or on the day only. Done hides it until the next time it is due; marking it done the evening before counts for the morning too. Up to 12 routines.

**Also send me the heads-up as a message** (Settings, Your day, **Heads-up before events**; off unless you turn it on): one message at the heads-up time for an event with a place, or 10 minutes before an online meeting, by the channels chosen for briefings (push, Telegram, WhatsApp or the outbound webhook). At most once per event in 12 hours.

Hide a card with its cross and it stays hidden for the rest of the day on every device; **Show 2 hidden cards** (the number is however many you hid) brings them back. A few more cards show only when they apply:

- **How did today go?**: from 18:00 until you write today's journal entry, with a button to the journal.
- **Tonight**: when your evening is clear, one thing you said you wanted to do (from your journal, notes tagged `idea`, `wish` or `remember`, or low-energy tasks), with **Schedule for tonight** and **Not tonight**.
- **Saved for a quiet moment**: unread saved articles, higher up the stack after 17:00.
- **Daylight**: once your home location is set, a daylight hint until sunset.

A box at the bottom adds a task. If your AI spend is near or at its limit, a notice at the top lets you raise it for today.

**Draw your own horizon** (Settings, You, **Appearance**) asks your AI provider to sketch your town or a favourite view as a three-layer silhouette.

### Overview (`/overview`)

Everything in full, for when you want more than a glance: the weather forecast, your whole schedule, every Home Assistant sensor grouped by room and kind, your price watches and the complete task list, where you can add, tick off or remove tasks. The calendar and task cards on Now link here. AI spend and storage details are in Settings.

### Journal (`/journal`)

Daily reflections in plain Markdown, typed or spoken, with optional mood and energy (1 to 5). Voice notes are transcribed by your chosen speech provider or the local voice add-on.

**Journal by message:** when the nightly wrap-up reaches you by Telegram or WhatsApp, reply with a few lines or a voice note and it goes in that day's journal; further replies that night join the same entry. Write "mood 4" or "energy 3/5" to set the scores. With an AI provider, Alvie works out whether a reply is for your journal or a question for it, tidies the entry lightly, scores mood and energy if your words make them clear, and adds any tasks you mention ("I need to call the plumber on Thursday"), with their day and time. At any time you can say "put in my journal that..." or start a message with "journal:". Entries sent before 04:00 count towards the day before.

**Journal files:** every entry is also saved as Markdown in your notes folder, so it sits alongside your notes in Obsidian, Logseq or any other Markdown app. In `Settings -> Connections -> Notes and journal` choose the folder (an existing one or a new one) and the file style: one file per entry, or one file per day (`2026-11-29.md`, which suits Obsidian daily notes). In a daily file Alvie only ever changes its own entries, each kept between invisible markers, so anything else you write there is left alone. Deleting an entry in Alvie removes only its own file or section. To use an existing vault, set `VAULT_PATH` in `.env` (see [Configuration](configuration.md)).

## Knowledge

### Notes and library (`/notes`)

- A Markdown notebook stored in `./data/vault`. Point that folder at an existing Obsidian or Logseq vault, or sync it with Syncthing.
- Notion, Joplin and Outline pages; Paperless-ngx and Papra documents; PDFs dropped into `./data/documents`.
- Read-later links from Karakeep, Linkwarden, Wallabag, Readwise Reader and Raindrop.io, or saved with the share sheet on your phone.
- Hybrid search (full-text plus optional semantic search) across everything, in any language.

### Chat (`/chat`)

A private assistant using the AI provider you choose. It searches your notes and library first, and can read a whole note or document (a Paperless letter, an Outline page), your calendar on any day, your sleep and readiness, your Home Assistant sensors and the weather, and your mail, searched live on your mail server across the whole mailbox and Sent, saying what it searched and how far back, and asking rather than guessing who someone is. It remembers who does what for you (your plumber, your dentist) when you tell it. It can add tasks, notes and events (to Alvie's own calendar) directly, and complete a task (in Todoist, Google Tasks or Home Assistant too), and asks before doing anything that reaches outside (saving a link, running a third-party MCP tool). Replies appear as they are written with Ollama, OpenAI (or an OpenAI-compatible server, including a local AI app) and Claude; with Gemini the reply appears when it is complete. Threads can be renamed and deleted.

### Deep research (`/research`)

Ask a question and get a cited report saved into your notes. Alvie uses, in order of preference, Gemini Deep Research (preserving full multi-section reports), OpenAI's research model with web search (`gpt-6.2-astra`; OpenAI shut its older deep-research models in July 2026), Claude with web search, or a web search (your own SearXNG, or a Brave or Tavily key) with your AI model, local or cloud. Jobs run in the background and each step respects your daily spending limit.

**Your own SearXNG** (Settings, Connections, Web search): SearXNG only answers in HTML until you allow JSON, so add `json` under `search:` `formats:` in its `settings.yml`, beside `html`, and set `limiter: false` under `server:` (or let Alvie's address past its limiter). It can be on another computer at home, such as `http://nas.home.arpa:8080`. When it is set, Alvie searches with it before a Brave or Tavily key.

**Research by message:** ask in chat, Telegram or WhatsApp ("plan a dog-friendly weekend in the Peak District", "compare these two bikes") and the assistant asks one clarifying question if it needs to, starts a deep research run and sends you a message with a short summary when the report is ready. Ask "how's that research going?" or "cancel the research" at any time.

**A monthly research limit** (on the Research page; $10 unless you change it). Research costs far more than a chat reply and these services do not quote a price up front, so Alvie shows what this month's research has cost and what the next run could cost at most: about $5 for Gemini Deep Research (Google's own estimate is $1 to $3 a run, and its prices can change), $6 for OpenAI, $2.50 for Claude with web search and $0.50 with your own search engine. These are estimates. When a run could take you past the limit, Alvie asks before starting; once the limit is reached, nothing more runs until you raise it. Research started by itself (below) never goes past the limit.

**Check your AI providers** (Settings, AI, Models): one button per provider sends a tiny request with one tool call and says whether the key works, which model answered and whether tools work with it.

## Home, health and the outside world

**This week's themes** (on the Research page; on unless you turn it off): every Sunday morning your AI provider reads the week's journal entries and the notes you wrote or changed, looking for specific recurring subjects across at least two different entries, and lists up to five with a sentence and where each came from. You can dismiss a theme (hidden for 90 days) or press **Research this**, which drafts the suggested question in the Research box so you can review or edit it rather than starting a run immediately. Sunday's morning briefing names them in one line, only when there are some.

**Research what I keep coming back to** (on the Research page; off unless you turn it on): once a day your AI provider reads your last two weeks of journal entries and the messages you sent Alvie by Telegram or WhatsApp, and picks out topics you mentioned on two or more different days, such as a trip, a project or something you are weighing up buying. Each new one is researched (at most one to seven a week, your choice, within your spending limits) and you get a message when the report is ready in Notes. Health, relationships and money worries are left alone, and the same topic is not researched again for 90 days. The research question it writes leaves out names and private details, but the two weeks of text do go to your AI provider for that daily check.

### Wellbeing (`/biometrics`)

- Sleep (total, deep, REM), heart rate variability, resting heart rate, steps, readiness, mood and energy.
- Sources: iPhone Shortcuts, iPhone export apps, Android Health Connect forwarding apps, Oura (experimental), Home Assistant sensors, manual check-ins and your journal ([Health data guide](../connect/health-data.md)).
- **14-day calibration:** for the first 14 days Alvie only shows the facts. After that it compares against your own baseline and mentions a pattern only when it is statistically sound, with **Spot on** and **Not true for me** buttons to teach it. There are no medical labels or scores.

### Home and environment

Home Assistant sensors mapped into named slots (rooms, presence, wearables), shown on Home and used in briefings. Weather from Open-Meteo (free), your Home Assistant weather entity, OpenWeatherMap, WeatherAPI.com or Pirate Weather ([Weather guide](../connect/weather.md)).

### Price watch (`/watch`)

Watch product pages for a price drop below your target. Each page is checked about every six hours, with alerts by push or Telegram. Some big shops turn away automated checks: the watch then says so, and leaves that shop alone for longer each time (12 hours, then a day, up to a week). Of 18 big UK shops tried on 11 Dec 2026, about two in three answered. When a shop's page says an item is out of stock, the watch shows **Out of stock**, and you get one alert when it comes back (from the stock status most shops publish in the page for search engines; a page without it can't be watched for stock).

## Messaging

- **Web Push** to any installed copy of the app (phone or desktop).
- **Telegram** two-way chat, including voice notes, with no open ports (long polling).
- **WhatsApp** through the official Cloud API, or through the optional bridge add-on with a dedicated number.
- An **outbound webhook** for anything else.

**Alvie by message.** With an AI provider, messaging Alvie on Telegram or WhatsApp is the same assistant as Chat in the app, with the same tools: it searches your notes, reads and adds to your journal, lists and adds tasks, saves notes and checks your calendar. It remembers the conversation (up to the last 30 messages from the past twelve hours; a silence of more than four hours starts afresh), and when you reply to one of its messages it knows which one. Anything that reaches outside Alvie asks first, with Yes and No buttons on Telegram and the WhatsApp Cloud API (or reply "yes" or "no"). Only your own chat or number is answered ([Telegram and WhatsApp](../connect/messaging.md)). Voice notes are transcribed (`local voice add-on -> Groq -> OpenAI -> Gemini` with automatic fallback) and sorted: a question gets an answer, a recap of your day goes in your journal, a list of things to do goes in your tasks, an idea becomes a note. A photo of handwriting or a whiteboard becomes a note with today's date (`YYYY-MM-DD`) in its title and the text copied out (and if it is a to-do or shopping list, Alvie asks with Yes and No buttons whether to add the items to your tasks, up to 15 items), and a PDF is filed in Paperless, Papra or your notes, as you choose ([Telegram and WhatsApp](../connect/messaging.md)). The conversation appears in Chat as "Telegram" or "WhatsApp".

Without an AI provider, three quick starts still work: "journal: ...", "task: ..." (several separated by semicolons; "task: call the garage tomorrow at 9am" sets the date and time) and "note: ...", and replies to the nightly wrap-up still go in your journal.

Only the people you allow (a Telegram chat ID, WhatsApp numbers) can talk to Alvie.

## Using Alvie from other apps

Alvie is an MCP server: Claude Desktop, Claude Code, Cursor and other MCP clients can search your notes, list tasks, add tasks and notes, and more, with an access token you create in Settings. It is also an MCP client: you can give Alvie's chat tools from MCP servers you run ([Extensions](extensions.md)).

## The app itself

- Installs as an app on phones and desktops (PWA), with an offline screen and a share target for saving links.
- Light and dark themes (Editorial Paper and Dusk Observatory) plus four more, an accent colour picker and your own CSS.
- Command palette (`Cmd+K` or `Ctrl+K`).
- Sign in with a password, Tailscale, Cloudflare Access or your own identity provider (OpenID Connect).
