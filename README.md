# Codex Telegram Bot

Forwards Telegram messages and attachments to Codex and sends back its replies.
Each chat or forum topic keeps its own persistent conversation history.

100% vibe coded.

Requires Python 3.10+ and an installed, authenticated Codex CLI. Run from this directory:

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
cp .env.sample .env
```

Edit `.env`: set `TELEGRAM_BOT_TOKEN` and `TELEGRAM_ALLOWED_CHAT_IDS`
(comma-separated chat or user IDs). Then start the shared Codex server and the bot:

```bash
set -a
. ./.env
set +a
codex remote-control start
python bot.py
```

Codex works in the current directory by default; set `CODEX_TELEGRAM_REPO_DIR`
to use another repository. Set `CODEX_TELEGRAM_READ_ONLY=false` to allow edits.
In `.env`, set `CODEX_TELEGRAM_DEFAULT_MODEL`, `CODEX_TELEGRAM_DEFAULT_REASONING_EFFORT`,
or both to choose defaults for newly created threads. Leave either blank to use its Codex default.
See [.env.sample](.env.sample) for other settings.

## Install the Telegram skill for a project

The bundled [telegram-replies skill](skills/telegram-replies/SKILL.md) teaches Codex how to
format replies, deliver images and files, and use reactions and stickers. From the bot
checkout, set `project` to the directory where Codex works for this bot
(`CODEX_TELEGRAM_REPO_DIR`, or the bot's working directory by default).

```bash
project=/absolute/path/to/project
mkdir -p "$project/.agents/skills"
ln -s "$PWD/skills/telegram-replies" "$project/.agents/skills/"
```

Run this once per project. [Codex follows skill symlinks](https://learn.chatgpt.com/docs/build-skills),
so updates come with the bot checkout. To keep an independent copy, use `cp -R` in place
of `ln -s` during installation. Telegram users can write normally without naming the skill.

## systemd

Adjust the paths in the two `.service` files for your installation, then install
them as user units:

```bash
mkdir -p ~/.config/systemd/user
cp codex-remote-control.service codex_telegram_bot.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now codex-remote-control.service codex_telegram_bot.service
loginctl enable-linger "$USER"
```

Lingering starts your user services at boot and keeps them running after logout.
