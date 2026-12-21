# Dogs Telegram Automation Client

A Python-based asynchronous Telegram client project. The source uses Pyrogram and an HTTP client stack to connect Telegram sessions to a Telegram Web App workflow.

This repository contains automation/client code; it is **not** a standalone DOGS token website or a guarantee of access to an airdrop.

## Code overview

The current source tree includes:
- Telegram session registration and session-based client startup.
- Telegram Web App data retrieval.
- Asynchronous HTTP requests for user and task-related workflows.
- Task-processing routines in the tapper module.
- Optional proxy loading from a local configuration file.
- Logging and configuration managed through dedicated modules.

## Technology

- Python
- Pyrogram
- aiohttp and CloudflareScraper
- pydantic-settings
- Docker / Docker Compose

The exact supported Telegram workflows depend on the upstream service and may change.

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/T3274/Dogs-Telegram.git
cd Dogs-Telegram
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it before installing dependencies.

**Windows PowerShell**
```powershell
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Copy `.env-example` to `.env` and provide the Telegram API credentials and settings required by the application.

**Windows PowerShell**
```powershell
Copy-Item .env-example .env
```

**macOS / Linux**
```bash
cp .env-example .env
```

The settings module requires `API_ID` and `API_HASH`. Other available settings include task behaviour, timing, and optional proxy configuration.

### 5. Create a Telegram session

```bash
python main.py
```

Choose the session-registration action when prompted. After a session has been created, run the client action to start the configured workflow.

## Configuration and local files

- `.env` stores local configuration and is excluded by the repository's `.gitignore`.
- `sessions/` stores Telegram session files and is excluded from version control.
- `bot/config/proxies.txt` is used only when proxy loading is enabled. Keep private proxy credentials out of commits.

## Security and responsible use

- Treat Telegram session files as account credentials. Do not upload or share them.
- Keep `API_HASH`, phone verification codes, session files, and proxy credentials private.
- Use only accounts and services you are authorised to access.
- Check the current Telegram and upstream service terms before running automation. Third-party service behaviour and availability are outside this repository's control.

## Project status

This README describes the current repository structure and configuration. It does not claim that every upstream task endpoint remains operational. Verify the code and service compatibility before use.

## Maintainer

[GitHub: @T3274](https://github.com/T3274)
