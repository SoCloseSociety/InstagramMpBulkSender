# CLAUDE.md -- InstagramMpBulk

## 1. Project Identity

**Name:** InstagramMpBulk -- Instagram Bulk DM Sender
**Role:** Automated bulk Instagram direct message sender with progress tracking, resume capability, and human-like delays.
**Author:** SoClose Society (https://soclose.co)
**License:** MIT

### Stack

- **Language:** Python 3.9+
- **Browser:** Selenium 4.15+ (Firefox or Chrome)
- **UI:** Rich (CLI progress bars)
- **Config:** python-dotenv
- **Architecture:** Monolithic (single main.py, 495 LOC)

### Critical Files

- `main.py` -- All logic (495 LOC)
- `.env` -- Instagram credentials and settings
- `message.txt` -- Message template
- `profile_links.csv` -- Target profiles
- `already_send_message.csv` -- Sent tracking (resume support)

## 2-5. Standard Workflow

- Enter plan mode for non-trivial tasks
- Test with MAX_MESSAGES=1 first
- Verify sent tracking CSV updates after each message
- Track tasks in `tasks/todo.md`, lessons in `tasks/lessons.md`

## 6. Project-Specific Rules

### Dev Commands
```bash
pip install -r requirements.txt
cp .env.example .env  # Fill in credentials
echo "Your message here" > message.txt
# Add profile URLs to profile_links.csv
python main.py
```

### Environment Variables
- INSTAGRAM_EMAIL, INSTAGRAM_PASSWORD
- BROWSER=firefox (or chrome)
- HEADLESS=false
- MESSAGE_FILE=message.txt
- PROFILES_FILE=profile_links.csv
- SENT_FILE=already_send_message.csv
- MAX_MESSAGES=10000
- MIN_DELAY=8, MAX_DELAY=15

### Known Fragile Areas
- Instagram DOM changes break DM button detection
- 2FA / suspicious activity challenges during login
- Human-like delays (8-15s) are critical -- never reduce
- Multi-selector approach for DM button -- fragile

## Neo Connector (auto)
Ce projet expose `NEO_CONNECTOR.md` : le manifeste machine-lisible de TOUS ses
endpoints/auth/env, consommé par NeoBot pour se câbler automatiquement.
- NOTE : ce repo est un CLI Selenium pur -- 0 endpoint HTTP. Il NE doit PAS être câblé
  comme outil HTTP Neo (au mieux invocation CLI/subprocess). Voir NEO_CONNECTOR.md.
- RÈGLE : à chaque ajout/suppression/modif d'un endpoint, d'une auth ou d'une env var,
  régénère le manifeste via `/neo-connector` (ou le prompt dans .claude/skills/neo-connector).
- Ne jamais éditer NEO_CONNECTOR.md à la main : il est généré.
- Le hook pre-commit (.git/hooks/pre-commit) avertit si des routes ont changé sans MAJ du manifeste.

## 7. Core Principles

- Simplicity First, No Laziness, Minimal Impact
- Never use em dashes (use -- instead)
- Never reduce MIN_DELAY below 8 seconds
