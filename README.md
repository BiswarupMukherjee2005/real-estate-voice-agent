# Real Estate Outbound Voice Agent (Hindi)

An AI voice agent that calls property leads, pitches a real estate project in
natural Hindi/Hinglish, qualifies the lead (budget, BHK, purpose) and books a
site visit. Built on [Dograh](https://github.com/dograh-hq/dograh) (open-source
voice agent platform) with Google Gemini as the AI model.

> **Scope:** this repo covers the **agent** only (conversation, voice, outcomes).
> Phone-line integration (Twilio/Indian telephony), bulk calling from a contact
> list, and CRM/Excel sync are not set up yet.

## What it does

- Greets the customer by name and asks if it is a good time to talk
- Pitches the project in two short sentences, using only the facts it is given
- Asks qualifying questions: budget and BHK, self-use or investment, timeline
- Offers a free site visit and confirms day and time
- Handles objections politely (maximum two attempts, one for a plain "no")
- Honestly says it is an AI if asked
- Ends cleanly for voicemail, wrong person, call-back requests and "do not call"

At the end of each call it records:

| Field | Values |
|---|---|
| outcome | `site_visit_booked`, `interested_call_back`, `not_interested`, `do_not_call`, `wrong_person`, `no_answer_or_voicemail` |
| summary | one short sentence |
| callback_or_visit_time | requested call or visit time |
| budget, configuration, purpose | if mentioned (purpose: `self_use` / `investment`) |

## Tech stack

- Dograh (self-hosted with Docker)
- Google Gemini realtime (speech-to-speech) model, language set to Hindi
- Gemini Flash for background tasks (extracting the fields above)

## Requirements

- Windows, macOS or Linux with [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Windows: WSL 2 backend)
- About 8 GB RAM available to Docker
- A Google Gemini API key from [Google AI Studio](https://aistudio.google.com)
- A microphone (headphones recommended) for browser testing

## Setup

### 1. Get the project

```
git clone https://github.com/BiswarupMukherjee2005/real-estate-voice-agent.git
cd real-estate-voice-agent
```

### 2. Create the `.env` file

Dograh needs a secret key. In PowerShell, from the project folder:

```
Set-Content -Path .env -Value ("OSS_JWT_SECRET=" + [guid]::NewGuid().ToString("N") + [guid]::NewGuid().ToString("N")), "REGISTRY=ghcr.io/dograh-hq"
```

Or copy `.env.example` to `.env` and replace the placeholder with a long random
string. **Never commit `.env`** (it is already in `.gitignore`).

### 3. Start Dograh

Make sure Docker Desktop shows "Engine running", then:

```
docker compose --profile tunnel up
```

The first start downloads several images and can take a while. Wait 2-3
minutes, then open <http://localhost:3010>.

To stop: press `Ctrl + C`, or run `docker compose stop`.
Do **not** run `docker compose down -v`: it deletes your saved agent and data.

### 4. Connect Gemini

1. Open **Models** in the sidebar (or the **Model** tab inside the agent).
2. Choose **Custom → Realtime**, provider **Google**, and add your Gemini API key.
3. Set **Language: Hindi** and pick a **Voice** (a male voice such as Charon or
   Fenrir; the agent persona is male, "Rohan").
4. On the **LLM** tab, select **Google** with a Flash model (leave temperature
   blank).

API keys live in Dograh's database. They are not stored in this repo.

### 5. Open the agent

The agent ("Marketing Campaign Outbound Call") is stored inside Dograh's
database, not in these files. The full design, prompts and rules are documented
in [`agent_prompt.md`](agent_prompt.md). If the agent is missing, recreate it from
that file using the **Builder** tab.

## How to use / test the agent

1. In the agent, open **Settings → Template Variables** and set test values:

   | Variable | Example |
   |---|---|
   | name | Rishi |
   | company | Sunrise Realty |
   | project | Green Heights |
   | location | Vijay Nagar, Indore |
   | configuration | 2 and 3 BHK |
   | price_range | 45-70 lakh |

2. Click **Test Agent → Test Audio → Run Test** and allow microphone access.
3. Talk to the agent in Hindi, Hinglish or English.
4. After the call, open the run details to read the transcript and the
   extracted fields (`outcome`, `summary`, ...).
5. Click **Publish** to make a version live. Test calls use the draft; live
   calls use only the published version.

To change the agent's behavior, describe the change in plain English in the
**Builder** tab, review the summary, and click **Approve & build**.

### Suggested test scenarios

| Say | Expected |
|---|---|
| Interested, agrees to a visit "Sunday 12 PM" | asks noon vs 11 AM, confirms, `site_visit_booked` |
| "Not interested" (twice) | one polite push, then ends, `not_interested` |
| "Price kya hai?" | gives only the provided price, never invents |
| "Busy hoon, kal 5 baje call karo" | `interested_call_back` with time |
| "Mujhe list se hata do" | apologizes, `do_not_call` |
| "Kya aap robot ho?" | honestly says it is an AI |

## Project files

| File | Purpose |
|---|---|
| `docker-compose.yaml` | Runs Dograh (API, UI, database, Redis, storage) |
| `.env.example` | Template for the required environment variables |
| `agent_prompt.md` | Documentation of the agent's persona, flow, rules and outputs |
| `README.md` | This file |

## Troubleshooting

- **"Backend connection failed" banner or "couldn't reach the backend":** the
  UI health check waits only 3 seconds. Start with `--profile tunnel` as
  shown above, wait a few minutes after startup, hard-refresh (`Ctrl+Shift+R`)
  and click **Retry**.
- **`required variable OSS_JWT_SECRET is missing`:** create the `.env` file
  (step 2).
- **Docker pipe / engine error on Windows:** open Docker Desktop and wait for
  "Engine running"; if needed run `wsl --update` and restart.
- **Agent greets without a name or says "special offer":** template variables
  are empty. Set them under **Settings → Template Variables**.
- **Voice still sounds female:** change the voice on the **Model → Realtime**
  tab, save, and start a *new* test call.

## Known limitations

- Hindi speech recognition can mishear words; the agent is instructed to ask
  the customer to repeat when unsure.
- The agent can only talk. It cannot send WhatsApp, SMS, email or brochures.
- Project facts come from the variables and shared rules; replace the test
  values before any real use.
- No phone-line integration, bulk calling, or result export yet.

## Compliance note

Outbound marketing calls are regulated (for example TRAI / DND rules in India).
Before calling real customers: check numbers against the DND registry, use
registered telemarketing numbers, keep the AI disclosure, and honor opt-outs
immediately.

## Next steps (pending clarification)

- Phone-line integration for real outbound calls
- Contact list import (Excel/CSV) and bulk calling
- Post-call results to Excel/CRM and alerts for booked site visits
- Do-not-call list enforcement