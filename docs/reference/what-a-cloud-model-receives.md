# What a cloud model receives

Alvie keeps your data in a database and a folder of Markdown files on your own computer. When you add a cloud AI key, some of it is sent to that provider so the model can do its job. This page lists exactly what, feature by feature, taken from Alvie's code on 30 November 2026 (updated for local AI apps on 11 December 2026), and then what each provider says it does with API data.

**To send nothing to a cloud model**, use local AI on your own computer (Ollama or another local AI app) and leave the cloud keys empty ([AI providers and spending limits](ai-and-spending.md)). With no AI at all, briefings, the Now page, tasks, calendars and notes search (by keywords) still work.

## Feature by feature

| Feature | When | What is sent |
|---|---|---|
| Chat, in the app or by Telegram or WhatsApp | Each message | The assistant's instructions (its name, today's date and time, the reading themes from your saved links, and up to 1,200 characters of your "about me" profile), the recent conversation (by message: up to the last 30 messages from the past twelve hours), and the results of any tool the model asks to use: notes found by a search, journal entries, calendar events, tasks |
| Sorting a voice note or a reply to the evening review | Each such message | The message text (a voice note is transcribed first, see below) and today's date |
| Journal tidying | Each evening entry, by message | The entry's text and its date |
| Workday and nightly wrap-ups | Once each, if switched on | Titles of tasks done and still open today, titles and times of today's and tomorrow's events, and up to 800 characters of your profile |
| Morning briefing, Now page, frost, solar, routines, weather | Never | Nothing: these are written from your data without AI |
| Search embeddings (finding notes by meaning) | When a note or document is added or changes | The full text of each note, journal entry and synced document (Outline, Paperless, Notion and the rest), in chunks. Sent to local AI on your own computer if you have set it up (Ollama first, then another local AI app), and then never to a cloud provider: if it is down, or the local AI app has no embedding model, search falls back to keywords. Without local AI, sent to OpenAI (or the OpenAI-compatible server you set) if you have an OpenAI key, otherwise to Gemini. With none of them, search uses keywords only and nothing is sent |
| Research what I keep coming back to (off unless you turn it on) | Once a day | Your last 14 days of journal entries and the messages you sent Alvie by Telegram or WhatsApp, up to about 24,000 characters |
| This week's themes (on unless you turn it off) | Sunday morning | The week's journal entries and the notes you wrote or changed that week, up to about 20,000 characters |
| Reading mail for parcels, renewals, bills and bookings | Only if you choose "Cloud model allowed" in Settings, for each email that matched a rule and carried no structured details | The email's subject and up to 6,000 characters of its text. Mail that matches no rule, and all headers, stay on your computer. The model is given no tools ([Mail](../connect/mail.md)) |
| Asking about your mail in chat | When the model searches your mail | The search runs on your mail server, and only the date, folder, sender and subject of up to 20 matching emails come back to the model as a tool result. For a question about what an email says, the best three are read by the model you chose for mail (only with "Cloud model allowed" is that a cloud model: each email's sender, subject and up to 8,000 characters of its text, with no tools) and only short answers come back |
| Photos sent by message | Each photo | The photo, to read handwriting or printed text and spot to-do or shopping lists (only with a provider that can read images) |
| Deep research | Each run | Your question. Claude with web search, and the search-engine route, also send the search results back to the model. The finished report is saved on your computer |
| Voice notes and the microphone | Each recording | The audio, to the local voice add-on if you run it, otherwise to Groq, otherwise to OpenAI (Whisper), otherwise to Google Gemini |
| Spoken replies on Telegram and WhatsApp | Each reply spoken, if you switch them on | The reply text, to the local voice add-on if you run it, otherwise to OpenAI's text-to-speech, otherwise to Google Gemini's |
| Draw your own horizon | When you ask | The place name you type |
| Check your AI providers | When you press Check | A fixed test sentence |

Not sent to any AI: your passwords and keys, Home Assistant data (except what you write into chat), health data (except what a chat tool reads when you ask about it), price watch pages, and the Docker watchdog's reports.

## What the providers say they do with API data

Checked on each provider's own pages on 30 November 2026, and Groq's on 12 December 2026. Terms change: follow the links before relying on them.

| Provider | Used for training? | How long it is kept |
|---|---|---|
| **Anthropic** (Claude API) | No, by default (Anthropic's commercial terms state API inputs and outputs are not used to train its models), unless you send feedback | Deleted within 30 days; up to 2 years if flagged for a usage policy breach. Zero data retention by agreement with Anthropic |
| **OpenAI** (API) | No, by default ("data sent to the OpenAI API is not used to train or improve OpenAI models") unless you opt in | Abuse monitoring logs up to 30 days. Deep research runs in background mode are kept about 10 minutes unless stored. Zero data retention needs OpenAI's approval |
| **Google Gemini**, free tier (no billing) | **Yes**: Google uses what you send "to provide, improve, and develop Google products and services and machine learning technologies", and human reviewers may read it. Google says not to send sensitive or personal information | 55 days for abuse monitoring |
| **Google Gemini**, paid (Cloud Billing on) | No (Google states it does not use paid Gemini API prompts or responses to improve its products) | Logged for a limited time, for abuse monitoring only (55 days on Google's usage policy page) |
| **Groq** (transcription only) | No ("Groq is not permitted to use Inputs or Outputs for training or fine-tuning", section 4.2 of its services agreement) | Not kept by default for transcription. Inputs and outputs may be logged for up to 30 days, only to fix reliability problems or look into abuse; you can opt out in Groq's Data Controls. Zero data retention is open to every customer |
| **Ollama** and other local AI apps | Run on your computer: nothing leaves it | |

**If you are in the UK, the EEA or Switzerland:** Google's terms say only the paid Gemini API may be used to make apps available to people there. Turn on Cloud Billing for the project your Gemini key belongs to.

Because Alvie is your personal assistant, assume anything you write in your journal, notes or documents can reach your chosen cloud provider through search embeddings or a chat tool. If that matters for some of it, set up local AI, which Alvie then always uses for embeddings, or keep that material out of the folders and services Alvie reads.

Sources: [Anthropic training](https://privacy.claude.com/en/articles/7996868-is-my-data-used-for-model-training), [Anthropic retention](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data), [OpenAI your data](https://developers.openai.com/api/docs/guides/your-data), [OpenAI enterprise privacy](https://openai.com/enterprise-privacy/), [Gemini API terms](https://aistudio.google.com/docs/terms), [Gemini usage policies](https://aistudio.google.com/docs/usage-policies), [Groq services agreement](https://console.groq.com/docs/legal/services-agreement), [Groq your data](https://console.groq.com/docs/your-data).
