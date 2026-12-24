# Mail

Alvie reads your mail over IMAP to do three things: show parcels on the Now page, offer to add renewals, bills and bookings to your key dates or calendar, and answer questions such as "has the plumber replied?". It never acts on an email by itself, and it never builds a search index of your mail.

## Connect it

In `Settings -> Connections -> Mail`, under **Mailbox sign-in**, fill in the IMAP host, username and app password. Alvie connects on port 993 and needs a certificate your computer trusts. For Gmail, iCloud, Fastmail, Outlook and most others, use an app password rather than your normal one.

Then in `Settings -> Connections -> Mail`, choose the folders to watch, separated by commas. INBOX is the default. Your Sent folder is found automatically and is always included when you ask a question.

## What is kept

- The subject, sender and date of mail from the last 30 days in the folders you chose. Older headers are removed each hour.
- Headers of mail that matched a rule (a parcel, a bill, a booking), for as long as the offer or parcel needs them.
- Nothing else. Message bodies are only fetched for mail that matched a rule, read once, and not stored. Mail is never turned into embeddings.

## Where Gmail files shipping mail

Over IMAP, Gmail's Promotions, Updates and other tabs are all part of INBOX, so watching INBOX covers them. Mail a filter archives or labels skips INBOX and appears only under its label (for example `Orders`) and in `[Gmail]/All Mail`. If you filter shop or carrier mail out of your inbox, add that label to the folders to watch. Questions always search `[Gmail]/All Mail`, so archived mail is found either way.

Other providers file shipping mail in INBOX unless you have a rule moving it. Add any folder a rule moves it to.

## Parcels (on unless you turn it off)

When a shop or carrier emails you that an order has shipped, is out for delivery or has been delivered, a single card for that order appears on the Now page and moves through the stages. It closes at the end of the day it is delivered. It only works when the shop or carrier emails you: a parcel with no emails will not appear.

## Renewals, bills and bookings

Renewals and bills are on unless you turn them off. Bookings are off until you switch them on. Each becomes one offer, on the Now page and by Telegram or WhatsApp if you get your briefing there:

- **Yes** adds it to your key dates (a renewal or a due date in that sender's note) or to your calendar (a booking).
- **No** dismisses it and stops offers of that kind from that sender. You can undo that under muted senders in `Settings -> Connections -> Mail`.

Offers you do not answer expire after a week.

New mail is read after a sync finishes, so `Sync now` returns straight away and new cards and offers can take a few minutes to appear when the local model has many emails to read.

### How an email is read

1. **Rules first, no AI.** The sender and subject are checked against simple rules ("dispatched", "out for delivery", "renewal", "invoice", "booking confirmed"). Mail that matches nothing is left alone.
2. **Structured details next.** Many shops, carriers, restaurants and hotels include machine-readable details (schema.org) in their emails. If they are there, they are used and no AI is involved.
3. **A model only if needed.** Otherwise, the text of that one email goes to the model you chose for mail, which fills in a fixed form: kind, date, what, amount, carrier, tracking number. It is given no tools and cannot do anything else, because an email is untrusted. The choice is in `Settings -> Connections -> Mail`:
   - **Local model only** (the default): local AI on your own computer, Ollama or another local AI app ([Running AI on your own computer](../reference/ai-and-spending.md#running-ai-on-your-own-computer)). If neither is set up, the email is skipped rather than sent anywhere else.
   - **Cloud model allowed**: your usual AI provider. Only the emails that matched a rule are sent. See [What a cloud model receives](../reference/what-a-cloud-model-receives.md).
   - **No model**: only structured details are used.

## Asking about your mail

Ask in chat or by message: "has the plumber replied?", "did I email the council about the bin?". Alvie searches your mail server live, across the whole mailbox and your Sent mail, not the 30-day copy. On Gmail it uses Gmail's own search across All Mail.

A search can take a minute, so Alvie first replies "I'll find that for you, allow me a minute..." in chat, or as its own message on Telegram or WhatsApp, then answers.

The search is widened with related words (plumber: plumbing, leak, tap, pipe) and with the name and address of anyone Alvie knows does that job for you.

### Questions about what an email says

For questions such as "how much compensation am I getting?" or "when is the boiler service?", Alvie reads the few emails that match best (the newest message in each conversation) and answers from them, saying which email each fact came from. Each email goes to the model you chose for mail, with no tools, and only its short answer goes back to the chat. With **No model**, or **Local model only** and no local AI, Alvie tells you it only knows the senders and subjects rather than guessing.

### The people who do things for you

Alvie keeps a short list of who does what: your plumber, electrician, dentist and so on. It learns them:

- When you say so in chat or by message: "Dave Smith is my plumber", "my electrician is Jo Bloggs".
- From task and calendar titles: "Call Dave Smith the plumber", "Plumber: Dave Smith".
- From senders whose name or address says what they do ("Smith Plumbing Ltd").
- By asking you, when you ask about someone it does not know yet.

What you tell it wins over anything it learned. Once it knows Dave is your plumber, "has Dave replied?" and "has the plumber replied?" both search for his name and address. You can add, check and forget people in `Settings -> Connections -> Mail`.

### Honest answers

- Every answer says what was searched for, in which folders, and how far back.
- If nothing matched, it says so. It does not make up senders, dates or contents.
- If it does not know who someone is, it asks you rather than guessing.
- If your mail server cannot be reached, it says so and does not answer from the partial copy it keeps.
