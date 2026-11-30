# job-agent

**An AI job application assistant: a Python daemon that ranks job postings against your resume with Claude, writes a tailored `.docx` resume for each good match, and pings you on Telegram, plus a Chrome extension that autofills Greenhouse and Lever application forms while you stay in control of Submit.**

A daemon that watches your Supabase `jobs` queue, fetches each job posting,
ranks it against your resume, and writes a tailored `.docx` resume — then
pings you on Telegram so you can apply with one tap.

## Contents

- [What it does](#what-it-does)
- [What it doesn't do (by design)](#what-it-doesnt-do-by-design)
- [Requirements](#requirements)
- [Setup](#setup)
- [Configuration (.env)](#configuration-env)
- [Telegram commands](#telegram-commands)
- [Loading the Chrome extension](#loading-the-chrome-extension)
- [Status of ATS handlers](#status-of-ats-handlers)
- [Schema](#schema)
- [Daily budget](#daily-budget)
- [Running the extension tests](#running-the-extension-tests)
- [Files](#files)
- [Hard rules](#hard-rules-from-your-blueprint)
- [License](#license)

## What it does

1. **Reads** jobs already in your `jobs` table (populated by your scraper).
2. **Ranks** each one against your `candidate_profile` (Claude Haiku, ~$0.005/job).
3. **Tailors** a `.docx` resume and saves it to `~/Downloads/{Company}_{Role}_{date}.docx`
   (Claude Sonnet, ~$0.05/job). The tailored file is also uploaded to a Supabase Storage
   bucket when possible, so the Chrome extension can attach it.
4. **Plans** the apply form: which fields to fill, with what selectors (Claude Sonnet, ~$0.025/job).
5. **Notifies** Telegram with the tailored resume path + apply link.
6. **Watches** Gmail (read-only IMAP) for ATS confirmation emails and updates `applications.status`.
7. **Sends** a daily summary at 9am.

Each pipeline step is idempotent, so restarting the daemon is safe: it picks up the next job
that still needs ranking, tailoring or planning. Jobs stuck mid-step for more than 10 minutes
are reset to `queued`. The daemon only works between `ACTIVE_HOURS_START` and
`ACTIVE_HOURS_END` (7:00–22:00 by default).

## What it doesn't do (by design)

- Doesn't solve CAPTCHAs (you solve them, 10-30 sec).
- Doesn't bypass bot detection (no proxies, no stealth).
- Doesn't auto-submit (you click Submit, 1 sec).
- Doesn't work on SmartRecruiters (DataDome wall).

## Requirements

- Python 3 with `venv`, and the packages in `requirements.txt`
  (`playwright`, `supabase`, `anthropic`, `python-docx`, `python-dotenv`, `requests`)
- A [Supabase](https://supabase.com) project that already has the job-search tables this
  daemon reads and writes (see [Schema](#schema))
- An [Anthropic API key](https://console.anthropic.com) for Claude
- A Telegram bot token (from @BotFather) and your chat ID
- Optional: a Gmail address with an [app password](https://myaccount.google.com/apppasswords) for confirmation tracking
- Google Chrome for the autofill extension

## Setup

```bash
# 1. Get the code
git clone https://github.com/chndr-prksh/job-agent-v3.git
cd job-agent-v3

# 2. Python venv + deps
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
playwright install chromium

# 3. Configure
cp .env.example .env
# Edit .env with your Supabase URL, Anthropic key, Telegram token, etc.
# IMPORTANT: never commit .env; never paste values into AI chats.

# 4. Fill candidate_profile in Supabase (one row, the source of truth for ranking + tailoring)

# 5. Run the schema additions
#    In Supabase SQL editor: paste supabase/schema_additions.sql → Run

# 6. Test one job
python scripts/run_one.py "https://jobs.ashbyhq.com/Jerry.ai/2f9c37f6-2a97-4033-92d1-6ecf4b494c48"

# 7. Daemon mode (polls forever)
python run.py
```

`scripts/run_one.py` fetches the posting with headless Chromium, adds it to `jobs` if it isn't
there yet, then runs rank → tailor → plan and prints the score, matched skills, the tailored
resume path, every planned form field and the total Claude cost. Stop the daemon with Ctrl+C.

## Configuration (.env)

All settings live in `.env` (template: `.env.example`).

| Variable | Required | Default | What it's for |
|---|---|---|---|
| `SUPABASE_URL` | yes | — | Your Supabase project URL |
| `SUPABASE_SERVICE_KEY` | yes | — | Supabase service-role key |
| `ANTHROPIC_API_KEY` | yes | — | Claude API key |
| `CLAUDE_MODEL_RANK` | no | `claude-haiku-4-5-20251001` | Model for ranking |
| `CLAUDE_MODEL_TAILOR` | no | `claude-sonnet-4-5-20250929` | Model for resume tailoring |
| `CLAUDE_MODEL_PLAN` | no | `claude-sonnet-4-5-20250929` | Model for form planning |
| `TELEGRAM_BOT_TOKEN` | yes | — | Bot token from @BotFather |
| `TELEGRAM_CHAT_ID` | yes, for messages | — | The chat ID you message the bot from |
| `GMAIL_ADDRESS`, `GMAIL_APP_PASSWORD` | no | — | Gmail confirmation watcher |
| `DOWNLOADS_DIR` | no | `~/Downloads` | Where tailored `.docx` files are saved |
| `RESUMES_BUCKET` | no | `resumes` | Supabase Storage bucket for tailored resumes |
| `POLL_INTERVAL_SECONDS` | no | `30` | Pause between pipeline passes |
| `HEARTBEAT_INTERVAL_SECONDS` | no | `60` | How often `daemon_heartbeat` is updated |
| `DAILY_LLM_BUDGET_USD` | no | `5.00` | Daily Claude spend cap |
| `ACTIVE_HOURS_START`, `ACTIVE_HOURS_END` | no | `7`, `22` | Local hours when the pipeline runs |
| `MIN_RELEVANCE_SCORE` | no | `0.4` | Minimum rank score (0–1) before a resume is tailored |
| `LOG_LEVEL` | no | `INFO` | Python logging level |

## Telegram commands

The daemon listens to your bot while it runs:

| Message | What happens |
|---|---|
| `/help` | Lists the commands |
| `/queue` | Shows up to 20 jobs that are tailored or planned and ready to apply |
| `/stats` | Sends today's funnel (applied, interview calls, interviewing, rejections) |
| A job URL | Adds it to the `jobs` table (skipped if that apply URL is already there) |

URLs pasted in Telegram are stored with a placeholder title and no description. To fetch the
full posting and run the whole pipeline for one URL right away, use `scripts/run_one.py`.

## Loading the Chrome extension

1. Open `chrome://extensions/`
2. Toggle "Developer mode" (top-right)
3. Click "Load unpacked" and pick the `extension/` folder inside your clone
4. Click the extension's icon → enter your Supabase URL + service_role key → Save
5. Visit any Greenhouse or Lever apply page → click the 🤖 button → form fills, resume attaches, you click Submit.

The extension (Manifest V3) only runs on `*.greenhouse.io` and `*.lever.co` pages. It reads your
`candidate_profile`, looks up the job by its apply URL, and attaches the latest tailored resume
from `resume_versions`.

## Status of ATS handlers

| ATS | Scrape | Autofill |
|---|---|---|
| Greenhouse | ✅ | ✅ (7/7 tests) |
| Lever | ✅ | ✅ (8/8 tests) |
| Ashby | ✅ | ⏳ TODO |
| Workday | ✅ | ⏳ TODO |
| iCIMS | ✅ | ⏳ TODO |
| Eightfold | ✅ | ⏳ TODO |
| Rippling | ✅ | ⏳ TODO |
| SmartRecruiters | ❌ (DataDome) | — |

## Schema

Reads/writes your existing tables. Adds 3 additive tables (in `supabase/schema_additions.sql`):

- `daemon_heartbeat` — liveness
- `apply_log` — audit trail per event
- `job_status` — pipeline progress (separate from `jobs.is_active`)

Run `supabase/schema_additions.sql` once in the Supabase SQL editor.

The existing tables the code expects are not created by this repo: `jobs`, `candidate_profile`,
`job_matches`, `resumes`, `resume_versions`, `application_plans`, `applications`,
`application_stats`, `question_bank`, `ats_field_templates`, `captcha_incidents` and
`telegram_poll_state`.

## Daily budget

DAILY_LLM_BUDGET_USD=5.00 in `.env` (default). At ~$0.08/job you can process ~60 jobs/day
before the daemon stops calling Claude.

Spend is tracked locally in `data/llm_cost.log` (one line per Claude call) and resets each day.

## Running the extension tests

The tests in `tests/` load the Greenhouse and Lever handlers into a [jsdom](https://github.com/jsdom/jsdom)
page and check which fields get filled. Run them from the repo root with Node.js:

```bash
npm install jsdom
node tests/ext_full_smoke.js    # Greenhouse
node tests/ext_lever_smoke.js   # Lever
```

## Files

```
job-agent-v3/
├── README.md                       # this file
├── requirements.txt                # Python deps
├── .env.example                    # template (copy to .env locally)
├── run.py                          # entrypoint: daemon mode
├── supabase/
│   └── schema_additions.sql        # 3 new tables
├── daemon/
│   ├── __init__.py
│   ├── config.py                   # .env loader
│   ├── supabase_client.py          # schema-aware wrapper (reads/writes your tables)
│   ├── llm.py                      # Claude client + budget guard
│   ├── ranker.py                   # → job_matches
│   ├── tailor.py                   # → resumes + resume_versions + ~/Downloads/*.docx
│   ├── planner.py                  # → application_plans (DOM-grounded field plan)
│   ├── url_ingest.py               # fetches a URL not yet in your scraper pipeline
│   ├── telegram_bot.py             # outbound + inbound commands
│   ├── gmail_watcher.py            # IMAP confirmation detection
│   └── orchestrator.py             # main loop
├── scripts/
│   └── run_one.py                  # one-off: python scripts/run_one.py <url>
├── extension/                      # Chrome extension (MV3)
│   ├── manifest.json
│   ├── background.js
│   ├── content.js
│   ├── overlay.css
│   ├── popup.html / popup.js
│   └── ats/{detect,greenhouse,lever}.js
└── tests/
    ├── ext_smoke.js
    ├── ext_full_smoke.js           # Greenhouse: 7/7 passing
    └── ext_lever_smoke.js          # Lever: 8/8 passing
```

## Hard rules (from your blueprint)

- Never solve or bypass CAPTCHAs.
- Never use residential proxies or anti-detect browsers.
- Resume file picker requires a human (browser security boundary).
- Submit happens in the user's real Chrome session.
- Honest gaps are surfaced; never fabricate facts.

## License

This repository does not include a license file yet.
