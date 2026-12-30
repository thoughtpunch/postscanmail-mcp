# postscanmail — Agent Instructions

Instructions for any coding agent (Antigravity/AGY, OpenAI Codex, opencode) working in this repository.

Python package (`uv`, Python 3.12+/3.13, `src/` layout) that mirrors a PostScan Mail virtual mailbox into a local, OCR'd, full-text-searchable archive, and exposes it as a CLI (`psm`) and an MCP server (`postscanmail-mcp`). `ts/` holds an earlier TypeScript client; it is not the main project.

## Commands

```sh
uv sync                                                     # install (incl. dev coverage)
uv run python -m unittest discover -s tests -t . -v         # offline tests (no network, no OCR)
uv run coverage run -m unittest discover -s tests -t . && uv run coverage report -m --fail-under=100
uv run psm --help                                           # CLI
uv run postscanmail-mcp                                     # MCP server on stdio
uv run psm sync                                             # pull + download + OCR + index (idempotent)
```

## Layout

- `src/postscanmail/config.py` settings; `.env` is loaded from trusted locations (`$PSM_ENV_FILE`, `~/.config/postscanmail/.env`, project root). Key is `POSTSCANMAIL_API_KEY`. Destination configured via `MAIL_STORAGE_PATH` / `MAIL_STORAGE_ENGINE` (or `PSM_DATA_DIR`, default `~/Documents/postscanmail`).
- `src/postscanmail/storage.py` pluggable 5-destination storage backends (`local`, `mnt`, `ftp`, `webdav`, `s3`).
- `src/postscanmail/schemas.py` Draft 2020-12 JSON Schemas (`physical-mail`, `mailing-address`, `postal-address`, `mail-extraction`, `mail-passage`, `mail-audit`, `storage-config`, `automation-rule`, `bundle`) with offline `referencing.Registry` validation, mirrored to `schemas/*.schema.json`.
- `src/postscanmail/normalize.py` zero-model deterministic USPS Pub 28 / JSContact 2.0 address normalizer, USPS DMM synonym mapper, strict RFC 3339 date parser, and `<data_dir>/senders.json` canonical sender resolver.
- `src/postscanmail/extract.py` offline deterministic extraction (`psm extract`) + opt-in OpenAI-compatible HTTP BYOM client (`PSM_LLM_BASE_URL` / `PSM_LLM_MODEL`, `trust_env=False`, `follow_redirects=False`) + durable `extractions/<mail_id>.json` atomic persistence.
- `src/postscanmail/api.py` REST client. Handles the live API's paginator wrapper and error envelope, which differ from the published docs (see `docs/API_NOTES.md`), plus atomic credential-free signed downloads.
- `src/postscanmail/store.py` SQLite. `items` and `extractions` tables, `items_fts` (whole item + canonical sender/document type) and `pages_fts` (per page) FTS5 tables.
- `src/postscanmail/archive.py` folder layout, by-sender symlinks, text extraction: PDF text layer, then Apple Vision (`tools/vision_ocr.swift`, compiled on first use), then tesseract.
- `src/postscanmail/audit.py` scan-quality audit (PDF/cover/text completeness, embedded JPEG PPI, envelope-only detection, held items).
- `src/postscanmail/sync.py` locked orchestration (`fcntl.flock`); census reconciliation; thread pool with one `Store` per worker thread; mirrors to remote storage when configured.
- `src/postscanmail/cli.py` click + rich CLI; `mcp_server.py` MCP 2.x `MCPServer` (27 tools, 7 resources, 5 prompts); `schedule.py` macOS `launchd` daily job.
- `.agents/skills/` cross-client skills for Antigravity and Codex; `examples/mcp/` client config templates; `docs/` full guides.

## Before you change things

- Run the tests: `uv run python -m unittest discover -s tests -t . -v`. They are fast and offline.
- Check coverage: `uv run coverage run -m unittest discover -s tests -t . && uv run coverage report -m --fail-under=100`.
- Keep `CHANGELOG.md` (under `## [Unreleased]`) and `README.md` updated as you ship changes, and commit cleanly on a feature branch for a PR into protected `main`.
- The live PostScan Mail API differs from its docs. Trust `src/postscanmail/api.py` and
  `docs/API_NOTES.md` over https://github.com/PostScanMail/api-docs when they disagree.
- The user's real mail archive defaults to `~/Documents/postscanmail` (or `$PSM_DATA_DIR`). Do not
  delete, move, or rewrite files there outside of `psm sync`. Never commit anything from it.
- `.env` holds the API key. Never print it, commit it, or copy it into client configs.

## Conventions

- Keep local-archive reads fast and offline. Only `sync` and the `api`/remote tools touch the network.
- Tools that physically destroy mail (`shred_item`, `discard_item`) must stay annotated destructive and prompt in the CLI.
- Don't store absolute paths in new columns; prefer paths relative to the data dir.
- Tests use `httpx.MockTransport` (`tests/helpers.py`) and stub OCR/subprocesses. Never call the real API or OCR in tests.
- Signed `cover_image`/`pdf_content` URLs work without the API key; don't log them.

## Using the MCP server as an agent

The server can be registered in Antigravity (AGY), OpenAI Codex, and standard stdio MCP clients
(see `docs/MCP.md`). For mail questions:

1. `search_passages(query)` for content questions; `search_mail(query)` for "which letters mention X".
2. `read_mail(mail_id)` for the full text; `view_mail_page(mail_id, page)` when OCR looks wrong or
   layout matters (tables, checkboxes, handwriting).
3. `recent_mail(days)` for recent provider status changes (prefer the printed letter date over `received_at`).
4. `audit_mail()` / `mail_stats()` for archive health and held physical items.
5. `sync_mail()` if the archive may be stale (the launchd job runs daily at 07:30).

`shred_item` and `discard_item` destroy physical mail and default to a non-executing confirmation
preview (`confirmed_by_user=False`). Always confirm with the user, naming the specific `mail_id`
and sender, before passing `confirmed_by_user=True`.
