# NEO_CONNECTOR -- InstagramMpBulk
- service: instagrammpbulk
- base_url_prod: N/A (no HTTP service -- local CLI tool)
- auth: none (no inbound API; outbound login uses INSTAGRAM_EMAIL/INSTAGRAM_PASSWORD against instagram.com)
- env_required: [INSTAGRAM_EMAIL, INSTAGRAM_PASSWORD, BROWSER, HEADLESS, MESSAGE_FILE, PROFILES_FILE, SENT_FILE, MAX_MESSAGES, MIN_DELAY, MAX_DELAY]
- generated_at:

## Summary
This repo is **NOT an HTTP service**. It is a monolithic Python 3.9+ Selenium CLI bot
(`main.py`, 495 LOC) that drives a local Firefox/Chrome browser to send bulk Instagram DMs.
There is **no web framework** (verified: no flask/fastapi/aiohttp/uvicorn/express/
websocket/http.server import anywhere outside `.venv`). It exposes **zero inbound
endpoints** (no HTTP routes, no webhooks, no SSE, no WebSocket, no cron/queue server).

It MUST NOT be wired as Neo HTTP tools. The only way to invoke it is to run the
process (`python main.py`) on a host with a browser + valid Instagram session, after
populating `message.txt` and `profile_links.csv`. If Neo ever orchestrates it, do so as
a subprocess/shell invocation (CLI), never as an HTTP integration in `bot/integrations.py`.

## Endpoints
None. This project is a CLI; it serves no API.

### Outbound interactions (for reference only -- NOT Neo-callable endpoints)
The tool navigates a Selenium browser to Instagram. These are the external pages it drives:
- `GET https://www.instagram.com/accounts/login/` -- login page (form-filled with INSTAGRAM_EMAIL/INSTAGRAM_PASSWORD). main.py:253
- `GET https://www.instagram.com/{username}/` -- per-target profile page, then clicks "Message" and types the DM. main.py:443

## CLI invocation contract (how to run, not an API)
- entrypoint: `python main.py` (guarded by `if __name__ == "__main__": run()`). main.py:494
- install: `pip install -r requirements.txt` (selenium>=4.15, webdriver-manager>=4.0, python-dotenv>=1.0, rich>=13)
- inputs (files, paths configurable via env):
  | input | default | source | description |
  |-------|---------|--------|-------------|
  | message template | `message.txt` (MESSAGE_FILE) | text file | DM body, newlines preserved (Shift+Enter). main.py:122,357 |
  | targets | `profile_links.csv` (PROFILES_FILE) | CSV, col 0 | Instagram URLs or plain usernames; header "Profile Link" skipped. main.py:136 |
  | sent ledger | `already_send_message.csv` (SENT_FILE) | CSV, col 0 | resume state; written after each send. main.py:159,181 |
- behavior: filters already-sent, launches browser, logs in (pauses for manual 2FA via `input()` -- main.py:284, so it is interactive/not headless-safe for first login), iterates remaining profiles with human-like random delays (MIN_DELAY..MAX_DELAY seconds), appends each success to SENT_FILE.
- exit codes: `sys.exit(1)` on missing creds / missing or empty message file / missing profiles file; `sys.exit(0)` when no new profiles. main.py:397,131,142,412

## Env vars (names only -- consumed at startup via os.getenv, main.py:67-76)
| var | default | meaning |
|-----|---------|---------|
| INSTAGRAM_EMAIL | "" | Instagram login email/username (required) |
| INSTAGRAM_PASSWORD | "" | Instagram password (required) |
| BROWSER | firefox | `firefox` or `chrome` |
| HEADLESS | false | `true` runs without visible window |
| MESSAGE_FILE | message.txt | path to DM template |
| PROFILES_FILE | profile_links.csv | path to target list |
| SENT_FILE | already_send_message.csv | path to sent-tracking ledger |
| MAX_MESSAGES | 10000 | hard cap per run |
| MIN_DELAY | 8 | min seconds between actions (never reduce below 8 per CLAUDE.md) |
| MAX_DELAY | 15 | max seconds between actions |

## Flows
1. Startup: load `.env`, validate INSTAGRAM_EMAIL + INSTAGRAM_PASSWORD (else exit 1).
2. Load `message.txt`, `profile_links.csv`, `already_send_message.csv`; compute remaining = profiles - sent.
3. Launch Selenium (Firefox/Chrome via webdriver-manager).
4. Login to instagram.com; **interactive pause** for 2FA/challenge (blocking `input()`).
5. For each remaining target: navigate to profile -> click "Message" -> type DM -> send -> append to SENT_FILE; random_delay between profiles. Stop at MAX_MESSAGES.

This is a single synchronous run; there is no async "generate -> poll status -> fetch result" pattern, no job IDs, no callbacks.

## Gaps
- None on the API question: it is provably a CLI with no inbound surface (grep over `*.py` for any server framework returned no matches).
- 2FA handling is interactive (`input()` at main.py:284) -- any automated/headless orchestration would block here. Note for Neo: not safe to run unattended on first login.

## Recap
- Endpoints found: 0 (no HTTP API). Outbound Instagram navigations: 2 patterns (login, profile DM).
- Already covered vs new in `bot/integrations.py`: N/A -- nothing to wire as an HTTP tool. Keep this repo out of the HTTP integration layer; treat as optional CLI subprocess only.
