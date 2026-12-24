# Telegram and WhatsApp

Alvie can send your briefings by Telegram or WhatsApp, and you can message it back: ask questions, add tasks ("get the tyre changed on Friday at 10"), journal by voice note or text, and approve anything that reaches outside Alvie. Set them up in **Settings, Messages**: Telegram and WhatsApp each have their own panel. How far each has been tested is in [Feature and integration status](../reference/integration-status.md).

## Only you can use it

Anyone can find a Telegram bot by searching its name, and anyone can message a WhatsApp number. Alvie answers only you, and ignores everyone else without replying, without using AI and without saving anything.

- **Telegram** answers one private chat: yours. In a private chat Telegram uses your account number as the chat ID, so it never expires and does not change if you delete the chat and start again, or change your username or phone number. Alvie also checks that each message was sent by that same account, and ignores group chats completely.
- **WhatsApp** answers one phone number: the one saved as **Your number** in Settings, Messages, WhatsApp (and, for the linked-device bridge, `WHATSAPP_ALLOWED_NUMBERS` in `.env`).
- Until your chat ID or number is saved, Alvie answers nobody.

## Setting up Telegram

1. In Telegram, message **@BotFather**, send `/newbot` and follow the steps. It gives you a bot token.
2. Still in BotFather, send `/setjoingroups`, choose your bot and pick **Disable**, so nobody can add it to a group.
3. In Settings, Messages, Telegram, paste it into **Bot token**.
4. Send your bot any message from your own Telegram account. In Settings, **Use the chat that messaged your bot** fills in **Your chat ID**: check the name it shows is yours, then save. Alvie says hello in the chat, once, with a short list of what you can send it, so you know the link works.

Keep the token secret: it is what controls the bot, not the bot's name. If it ever leaks, send `/revoke` to BotFather and paste the new token into Settings. Alvie stores it encrypted and keeps it out of its logs.

Telegram chats with bots are not end-to-end encrypted, so Telegram's servers carry your briefings and replies. WhatsApp messages are end-to-end encrypted between phones, but the Cloud API route is handled by Meta's servers on your business account's behalf.

## Briefings and your journal

To get your briefings here, open Settings, Your day, **Briefings**, tick Telegram or WhatsApp under **Send to**, save, then press **Send a briefing now** to check it arrives. The morning briefing, workday wrap-up and nightly wrap-up each come as one message, at the times set on that page ([Briefings](../reference/features.md#briefings)).

The nightly wrap-up ends with "How did today go?". Reply with a few lines or a voice note and it goes in that day's journal; more replies that night join the same entry. Write "mood 4" or "energy 3/5" to set the scores, or, with an AI provider, let Alvie score them from your words. Alvie replies to say it has been saved, and adds any tasks you mention ("I need to call the plumber on Thursday"). At any other time, start a message with "journal:" or say "put in my journal that...". Anything sent before 04:00 counts towards the day before.

Each entry is in Journal in the app and is also saved as a Markdown file in your notes folder (`Journal` unless you choose another), so it sits alongside your notes in Obsidian ([Journal](../reference/features.md#journal-journal)).

## WhatsApp: two routes

WhatsApp works, with limits, and neither route has been tested live with Alvie yet. If you can use Telegram, use Telegram: it is tested and has neither of the problems below.

- **WhatsApp Cloud API** (official): needs a Meta developer account and a business phone number. Add the Cloud API token, phone number ID, verify token and app secret in Settings. **Meta's terms limit AI assistants here.** Since 15 January 2026, section 4.7 of the [Meta Terms for WhatsApp Business Platform](https://www.facebook.com/legal/Meta-Terms-for-WhatsApp-Business-Platform) bars general-purpose AI assistants from the platform when the assistant is the main thing on offer, "as determined by Meta in its sole discretion". It isn't clear whether that covers an assistant you run only for yourself, and Meta could refuse or remove your access. The European Commission and Italy's competition authority have challenged the rule, so it may change: read the current terms before you set this up.
- **Linked-device bridge** (`--profile whatsapp`, unofficial and experimental): pairs with a WhatsApp account as a linked device, like WhatsApp Web. It is **unofficial and experimental**: Meta's business terms don't cover it, but WhatsApp's own terms don't allow unofficial apps, so WhatsApp may ban a number that uses it. Use a spare number. WhatsApp Web changes can also break it without notice. It must be a second WhatsApp account, not your own: you message Alvie from your phone, and the bridge ignores messages its own account sends. One account can't serve two assistants at once, as both would answer. Set the same `WHATSAPP_BRIDGE_TOKEN` in `.env` and in Settings.

  To pair the bridge:
  1. In `.env`, set `WHATSAPP_ALLOWED_NUMBERS` to your own number with its country code (for example `447700900123`) and `WHATSAPP_BRIDGE_TOKEN` to a long random value.
  2. In Settings, Messages, WhatsApp, save the same number as **Your number** and the same value as **Bridge token**.
  3. Run `docker compose --profile whatsapp up -d`, then `docker compose logs -f whatsapp`. A QR code appears in the log.
  4. On the spare phone, open WhatsApp, Settings, **Linked devices**, **Link a device**, and scan it. The log says "WhatsApp bridge connected". Send a message from your own phone to the spare number to check.

  If WhatsApp unlinks the bridge (you remove it on the spare phone, or that phone is offline for about two weeks), the bridge clears its old login and puts a new QR code in the same log: scan it again. A message it can't pass on leaves a line starting "Ignored a WhatsApp message" in that log, with the reason. While WhatsApp refuses connections, the bridge tries again, waiting up to a minute between tries; messages sent meanwhile arrive once it reconnects.

## Photos, PDFs and voice notes

Send Alvie a file the way you would send it to a person. Nothing is ignored:

- **A photo** (or an image sent as a file) is saved in your notes folder under `Attachments/From messages` and filed as a note with today's date (`YYYY-MM-DD`) in its title. If your AI provider can read images, handwriting, a whiteboard, a printed page or a screenshot is copied out into the note as text; any other photo gets a one-line description. If the photo is a to-do or shopping list, Alvie asks with **Yes** and **No** buttons (or reply "yes" or "no" on the linked-device bridge) whether to add the items to your tasks (up to 15 items). A caption is kept in the note. With local AI you need a model that can see images (such as `gemma4:e4b-it-qat` or `llava` in Ollama).
- **A PDF** is filed where you choose in Settings, Messages, **Files you send**: Paperless-ngx or Papra (uploaded there; it appears in search once they have read it and the hourly sync has run), a folder in your notes (default `Documents`, so it shows in Obsidian), or the app's own documents folder. By default it goes to Paperless or Papra if one is connected, otherwise to the notes folder. If an upload fails, the PDF is kept in your notes folder and the reply says so. A PDF filed in your notes is searchable straight away. A scanned PDF with no text is filed and the reply says so: send a photo of a page to have it copied out.
- **A voice note** is transcribed and handled like a typed message (it needs a transcription service: the local voice add-on, a Groq key, or the OpenAI or Gemini key you already use for AI). With more than one set up, Alvie tries them in that exact order (`local voice add-on -> Groq -> OpenAI -> Gemini`), and if one fails, for example after a key is changed or a free limit is reached, it passes the note to the next. Telegram `.oga` audio is sent to Groq and OpenAI as `.ogg` (which both require), and Alvie logs which engine transcribed each note (and which failed if it fell back, without logging keys or URLs).
- **Anything else** (a video, a sticker, a zip file) gets a short reply saying what Alvie can take.

Telegram lets bots fetch files up to 20 MB; the WhatsApp linked-device bridge passes on files up to 15 MB.

## No emoji

In Settings, Messages, **Notifications**, tick **No emoji** to have briefings, chat replies and messages on Telegram and WhatsApp written without emoji. Briefings drop their opening marker, the AI is asked not to use emoji, and any that slip through are removed. Bullets, arrows and currency signs stay, and anything you wrote yourself, such as a task title, is left as it is. It is off by default.

## Spoken replies

In Settings, Messages, **Voice notes**, choose **Spoken replies**: off (the default), answer your voice notes with a voice note, or speak every reply. The written reply is always sent first, so you can still read it. Questions that need a yes or no, and long replies, stay written. It needs the local voice add-on (`--profile voice`), an OpenAI key or a Gemini key. Gemini speaks in an English or American voice to match your language setting.

## Conversations and memory

Alvie remembers the conversation you are having: up to the last 30 messages from the past twelve hours, so a long back-and-forth keeps its thread. A silence of more than four hours starts afresh. Reply to one of Alvie's messages and it knows which one you mean. The conversation also appears in Chat in the app, as "Telegram" or "WhatsApp".

## Yes and No buttons

When Alvie wants to do something that reaches outside it (saving a web page, running a tool from an MCP server), it asks first. On Telegram and the WhatsApp Cloud API the question comes with **Yes** and **No** buttons; on the linked-device bridge, reply "yes" or "no". A tap counts once: the buttons disappear on Telegram, and an answer only ever decides the newest question in your own chat from the last 24 hours.
