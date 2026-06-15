# Naraya × Hermes installer

Source of truth for the `install.sh` that the **Hermes setup wizard**
(`router.naraya.ai/integrations/hermes`) tells users to `curl | sudo bash`.

## Where it must live

The VPS fetches this script unauthenticated, so it must be served from a
**public** location. Mirror this file to:

```
github.com/naraya-ai/hermes-installer   (public)
```

The wizard pins a tag, so publish releases as git tags (`v1`, `v2`, …). The
generated one-liner points at:

```
https://raw.githubusercontent.com/naraya-ai/hermes-installer/v1/install.sh
```

If/when a vanity host (`get.naraya.ai/hermes`) is set up to proxy the raw file,
update `INSTALLER_URL` in
`frontend/components/integrations/hermes-wizard.tsx` to match.

## What it does

1. Installs base deps (curl, git, Python 3.11+ — adds deadsnakes on Ubuntu 22.04).
2. Installs Hermes via the official `hermes-agent.nousresearch.com/install.sh`.
3. Writes `~/.hermes/config.yaml` with a `custom` provider pointed at the router.
4. Writes `~/.hermes/.env` (chmod 600) with the API key + Telegram secrets.
5. Runs `hermes gateway install --system` and starts the `hermes-gateway` service.

## Flags

| Flag | Required | Meaning |
|------|----------|---------|
| `--key` | yes | Naraya API key (`sk-nry-…`), stored as `NARAYA_API_KEY`. |
| `--model` | yes | Default model alias Hermes loads first. |
| `--models` | no | Comma list of selected aliases (reference comment only; all router aliases are reachable). |
| `--tg-token` | fresh only | Telegram bot token from @BotFather. |
| `--tg-users` | fresh only | Comma-separated numeric Telegram user id(s). |
| `--base-url` | no | Override the router base URL (default `https://router.naraya.ai/v1`). |
| `--skip-install` | no | Alias `--reconfigure`. Hermes already installed: only swap model + key and restart; deps/install + Telegram are skipped and existing `.env` Telegram lines are preserved. |

Run with no flags on a TTY to be prompted (secrets read silently).

### Reconfigure an existing agent

```
curl -fsSL https://raw.githubusercontent.com/naraya-ai/hermes-installer/v1/install.sh \
  | sudo bash -s -- --skip-install \
    --key sk-nry-XXXX --model <default-alias> --models <a,b,c>
```

The `.env` is upserted key-by-key, so `TELEGRAM_BOT_TOKEN` / `TELEGRAM_ALLOWED_USERS`
survive. Only `NARAYA_API_KEY` + `config.yaml` (provider/model) change.

## ⚠️ Verify before publishing

These were derived from the Hermes docs and **not** yet run against a live
install. Confirm on a throwaway VPS, then tag `v1`:

- Fully non-interactive: the official installer is invoked with
  `--skip-setup --non-interactive --skip-browser`, so its provider wizard never
  launches (we write `config.yaml` + `.env` ourselves). Confirm those flags are
  still honored by the upstream installer.
- The official installer puts `hermes` on the target user's PATH.
- `hermes gateway install --system` creates a unit literally named
  `hermes-gateway` (adjust `SERVICE_NAME` if not).
- Hermes resolves `key_env: NARAYA_API_KEY` from `~/.hermes/.env` and the
  `custom_providers` + `model.provider: custom:naraya` schema is current.
- Telegram gateway reads `TELEGRAM_BOT_TOKEN` / `TELEGRAM_ALLOWED_USERS`.
