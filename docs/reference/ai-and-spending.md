# AI providers and spending limits

Alvie works with Anthropic (Claude), OpenAI or any OpenAI-compatible server, Google Gemini, and a local AI app on your own computer: Ollama, or another app with an OpenAI-compatible server, such as LM Studio, llama.cpp's server, Jan or Docker Model Runner. Add keys or addresses in **Settings, AI, AI providers**. Under **AI providers and models**:

- each connected provider shows **its own current list of models** (or, for local AI, the models you have downloaded), so you can pick a newer or cheaper one, or type any model ID under **Other**. Without a choice, a cloud provider uses Alvie's built-in default (1 Dec 2026: `claude-opus-5-5`, `gpt-6-luna` and `gemini-3.8-flash`). Local AI has no hardcoded default model: with Ollama, **Automatic** picks a tested installed model that supports tool calling (below), otherwise the newest downloaded model that can use tools, which chat relies on; with another local AI app, it picks the first chat model it lists. Settings shows which model is active, and says so if none is suitable;
- **Check** sends one tiny request, with one tool call, and says whether it works;
- **Retired models are replaced for you.** Once a day Alvie compares the model each provider is set to use with that provider's list. If it has gone, Alvie switches to the built-in default if the provider still offers it, otherwise to the nearest model of the same kind (a "mini" for a "mini", a "flash" for a "flash"), and sends you one message saying so. If nothing similar is offered, it leaves your choice alone and asks you to pick another.

The deep research model and the spoken-briefing voice are not yet chosen this way: they use fixed models that were current on 30 Nov 2026. What each feature sends to a cloud model is listed in [What a cloud model receives](what-a-cloud-model-receives.md).

Deep research has its own monthly limit on the Research page (see [What Alvie does](features.md)).

## Local or cloud?

You need at least one. You can connect both, and Alvie falls back from one to the other when one does not answer.

| | Local AI (Ollama or another local AI app) | Cloud AI (Claude, OpenAI, Gemini) |
|---|---|---|
| Where your questions go | Nowhere: they stay on your own computer | To that company, under its terms ([what it receives](what-a-cloud-model-receives.md)) |
| Cost | Nothing per use | A little per request, held to your daily limit |
| Speed and quality | Slower, and small models get details wrong more often | Quicker, and better with hard questions, notes and research |
| What it needs | A local AI app, a model downloaded in it, and at least that model's download size in free memory | An account and an API key |

A common choice is a cloud AI for chat and research, with local AI as the fallback that keeps working at the spending limit. To keep everything at home, use **Who does what** to run local only.

## Running AI on your own computer

Local AI needs two things: an app that runs models, and a model downloaded in it. Alvie's chat adds tasks, saves notes and searches them by calling tools, so the model must support tool calling.

**Which app.** Ollama has the fullest support: Alvie can tell which of your models can use tools, and uses `nomic-embed-text` (if you have downloaded it) to search notes by meaning. Any other app with an OpenAI-compatible server also works: put its address in **Other local AI app address**. Alvie treats it as local, like Ollama: it costs nothing, keeps working at the spending limit, and counts for **Local only** and **Local first**. Note search uses the app's embedding model if it offers one (a model with "embed" in its name); otherwise search matches words, and your notes are never sent to a cloud AI for it. Most local AI apps need no key; fill in **Local AI app key** only if yours asks for one.

**Addresses.** Inside Alvie's container, your computer is `host.docker.internal`:

- Ollama: `http://host.docker.internal:11434` (tested 30 Nov 2026). On Linux, Ollama listens only on `127.0.0.1` by default, which containers can't reach (Alvie then says the connection was refused). Run `sudo systemctl edit ollama.service`, add the two lines `[Service]` and `Environment="OLLAMA_HOST=0.0.0.0"`, then `sudo systemctl restart ollama`. Keep port 11434 closed to the internet.
- A firewall on Linux, such as ufw, quietly drops the container's connection to your computer (Alvie then says the AI "did not answer at all"). Let Docker's networks reach the port: `sudo ufw allow from 172.16.0.0/12 to any port 11434 proto tcp`. Both were tested on Ubuntu 24.04 on 11 Dec 2026, with a stand-in server on port 11434.
- With rootless Docker, `host.docker.internal` is not your computer: use its address on your network instead (`hostname -I` shows it), as in `http://<that address>:11434` (Ollama must listen on `0.0.0.0`). With Podman, `host.docker.internal` works.
- Docker Model Runner: `http://model-runner.docker.internal/engines/v1`, or `http://host.docker.internal:12434/engines/v1` once host-side TCP is on (both reached from Alvie's container on 10 Dec 2026, Docker Desktop 4.92 on a Mac; chat tested through the first). Turn it on in Docker Desktop under **Settings, AI**, or with `docker desktop enable model-runner --tcp=12434`; on that Mac it ran beside the existing containers without restarting any of them.
- llama.cpp's server (`llama-server`): `http://host.docker.internal:8080/v1`, or the port you gave it with `--port` (tested 11 Dec 2026 on a Mac with release b13171, the server listening on `127.0.0.1`). On Linux it must listen on an address containers can reach, so start it with `--host 0.0.0.0`, for the same reason as Ollama above.
- LM Studio: `http://host.docker.internal:1234/v1`. Start its server (in the app's Developer view, or `lms server start`) and load a model first (tested 12 Dec 2026 on a Mac with LM Studio 0.4.31, the server on its default local-only address). On Linux, turn on serving on the local network so containers can reach it.
- Jan and others: the server address the app shows, with `host.docker.internal` in place of `localhost` and ending in `/v1`. The server must listen on an address the container can reach.

**Models tested with Alvie.** On 10 Dec 2026, with Ollama 0.40.19 on a Mac with Apple silicon, each model was given five everyday jobs: add a task due tomorrow, read the task list, save a note, find it again, and say what day of the week Christmas Day falls on.

| Model (Ollama name) | Download | Jobs done |
|---|---|---|
| `gemma4:e4b-it-qat` | 6.1 GB | 5 of 5 |
| `gemma4:e2b-it-qat` | 4.3 GB | 5 of 5 |
| `llama3.1:8b` | 4.9 GB | 3 of 5: it gave the wrong weekday, and stopped looking for the note after checking key dates |
| `llama3.2-vision` | 7.8 GB | 0: this Ollama version could not load it |

Through Docker Model Runner, the same Gemma 4 model from Google's Hugging Face page (`hf.co/google/gemma-4-E4B-it-qat-q4_0-gguf`) also did 5 of 5, and search by meaning worked with `hf.co/ggml-org/embeddinggemma-300M-GGUF` (334 MB) downloaded alongside it. Through llama.cpp's own server (release b13171, 11 Dec 2026), the same Gemma 4 file did 5 of 5 in each of three runs.

These are the models that were tested, not a ranking: other models that support tool calling may work as well or better. **Check** in **Settings, AI, Models** sends one request with one tool call and tells you whether the model you chose can use tools. Smaller models get details wrong more often; a larger model, or a cloud provider, is more reliable for notes and research. With Ollama, the backend always sends `num_ctx: 16384` so tool schemas and notes do not silently truncate.

If chat says your local AI has no model, download one in the app (for Ollama, `ollama pull gemma4:e4b-it-qat` on the computer running Ollama) and try again. If it says a chosen model isn't downloaded, download that one, or pick one you already have in **Settings, AI, Models**.

## Daily spending limits, warnings and one-day boosts

In **Settings -> AI -> Spending limits**, you can adjust:
- **Daily limit (US$)** (default `$1.50`). Limits are in US dollars because the AI providers charge in them; spend is estimated from each reply's size and the provider's list prices, so it is close to, not exactly, the bill.
- **Of which, background jobs (US$)** (default `$0.25`)
- **Warn me at (%)** (`10% to 99%`, default `80%`, with quick `70%`/`80%`/`90%`/`95%` presets or an option to mute warnings while keeping the hard cap active)

Every request is logged to `llm_usage_ledger`. When spend crosses your warning threshold, and again if it reaches your daily limit, a notice shows on Today and one message goes, once a day each, to the places your briefings are sent (notifications, Telegram, WhatsApp); if none is ticked, to this device's notifications and Telegram. At the limit, cloud AI stops until midnight or a boost, and local AI keeps working.

## Telegram without open ports

Add a **Bot token** and **Your chat ID** in Settings, Messages, Telegram. Alvie ignores every message until the chat ID is set, and then answers only that chat (so use a private chat with the bot, not a group). Built-in long-polling lets your self-hosted instance receive and reply to Telegram messages behind NAT with no public webhook URL required.
