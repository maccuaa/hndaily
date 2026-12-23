# hndaily

Self-hosted Hacker News digest emailer — a personal replacement for [HN Digest](https://hndigest.com/) and [hnbrew](https://hnbrew.com/), self-hosted on Oracle Cloud.

Fetches top HN stories (title, link, points, comment count) and emails a Digest on a configurable schedule. See [`CONTEXT.md`](CONTEXT.md) for the domain glossary and [`docs/adr/`](docs/adr/) for the architecture decisions.

## How it works

A single long-running process (`src/index.ts`) registers a [`Bun.cron()`](https://bun.sh/docs/runtime/cron) schedule, re-reading `config.json` on every fire (see [Configuration](#configuration)). On each fire it:

1. **Curates** — fetches candidate Stories (Algolia HN Search API, falling back to the official Firebase API), filters out anything already sent, caps at the configured story count.
2. **Renders** — builds a plain-ish HTML email.
3. **Sends** — via SMTP through OCI Email Delivery.
4. **Records** — the run and its Stories in a `bun:sqlite` database, so they're never resent.
5. **Pings** — a healthchecks.io heartbeat, if configured.

If a scheduled run is missed or delayed, the next run detects the gap and sends a **Catch-up digest** covering everything missed, instead of just the usual fixed lookback window (see [ADR 0001](docs/adr/0001-fixed-curation-window-with-catchup-digest.md)).

## Configuration

Copy [`config.example.json`](config.example.json) to `config.json` and edit:

```json
{
	"recipientEmail": "you@example.com",
	"storyCount": 25,
	"schedule": { "cron": "0 7 * * *", "timezone": "America/Toronto" },
	"theme": "night-wire"
}
```

- `storyCount` — how many Stories per Digest.
- `schedule.cron` — a standard 5-field cron expression; covers both frequency and time-of-day (e.g. `0 7 * * *` = daily at 7am, `0 7 * * 1` = weekly on Mondays).
- `schedule.timezone` — an IANA timezone name.
- `theme` — which visual identity renders the Digest's HTML. One of:
  - `"night-wire"` (default) — dark, monospace-flavored header on an otherwise plain white Digest.
  - `"front-page"` — a bold Hacker News-style masthead with stories numbered by rank.
  - `"morning-herald"` — a sepia-toned broadsheet with serif headlines and byline-style metadata.
  - `"crimson-column"` — a clean digital-editorial look: crisp white background, bold serif headlines, a single crimson accent.

  Omit it to get `"night-wire"`. Adding a new theme means implementing the
  `Theme` interface in a new file under [`src/themes/`](src/themes/) and
  registering it in [`src/themes/index.ts`](src/themes/index.ts) — nothing
  else needs to change.

Config is re-read before every scheduled run, so editing this file takes effect without restarting the process/container. A schedule change (`schedule.cron`/`schedule.timezone`) takes effect starting the *next* fire of the old schedule, not instantly. `--run-once`/`--dry-run` always read the file fresh.

## Environment variables

See [`.env.example`](.env.example) for the full list (SMTP connection details, credentials, and an optional healthchecks.io heartbeat URL).

## Local development

```
bun install
cp config.example.json config.json   # edit as needed
bun run ci      # check formatting, lint, type-check and test, as CI does
bun run start   # requires HNDAILY_SMTP_* env vars set; see .env.example
```

## Deployment

This project is deployed as a Docker container into the Recipient's existing docker-compose stack (not its own compose file) — see [`docker-compose.snippet.yml`](docker-compose.snippet.yml) for the service entry and one-time host setup (bind-mount directory permissions, `.env` additions).

Images are built for `linux/arm64` and published to `ghcr.io/maccuaa/hndaily` via [CI](.github/workflows/ci.yml) on every push to `main`. Deploys are manual:

```
docker compose pull hndaily
docker compose up -d hndaily
```

The runtime image is the official distroless variant of `oven/bun` (no shell or package manager), so `docker compose exec hndaily sh` won't work; use `docker compose exec hndaily /usr/local/bin/bun -e "..."` for one-off commands. `--run-once`/`--dry-run` still reach the app as container args, e.g. `docker compose run --rm hndaily --dry-run`. The container runs as uid/gid 1000 by default; a compose `user:` with any numeric uid works too, as long as that uid can write the bind-mounted `/data`.

## Logs

One line per event, the same in every environment. Read them with `docker compose logs -f hndaily`:

```
2026-11-06 12:00:09 INFO  Delivery run succeeded storiesSentCount=25 isCatchup=false dryRun=false
2026-11-06 12:00:11 ERROR Delivery run failed error="SMTP error 504: The requested authentication mechanism is not supported"
```

- Fields are `key=value`. A value containing whitespace, a quote or a control character is JSON-quoted, so an event never spans lines.
- Info goes to stdout, warn and error to stderr.
- Color (red `ERROR`, yellow `WARN`, dim timestamp) is on because the image sets `FORCE_COLOR=1`; Bun otherwise colors only a TTY, and `docker compose logs` is a pipe. Set `FORCE_COLOR=0` to turn it off (`NO_COLOR` alone doesn't override it).
- Timestamps are the container's local time, which is UTC unless `TZ` is set (e.g. `TZ=America/Toronto`). `schedule.timezone` doesn't affect them.
