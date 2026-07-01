# FABLE5 Audit — system_prompts

Audit date: 2026-07-01. Auditor: automated review (Fable 5).

## Overview

A collection of Spanish-language system prompts for conversational guessing/mystery games, designed to run as Telegram bots via n8n (LangChain agent + Telegram trigger, DeepSeek/OpenAI chat models). Contents:

- 14 game prompt folders (`detective-lateral/`, `movie_game.md`, `y-no-quedo-ninguno/`, `geovibes/`, `conexiones-4x4/`, etc.), each a self-contained system prompt with role, game loop, retention mechanics, and a mandatory JSON output contract (`text_output` + a `secret_*` field hidden from the player).
- Two brainstorm documents: `12_ideas_de_juegos.md` (the 12 concepts that became the folders) and `otras_ideas_de_juegos.md` (unrelated future game ideas).
- One n8n workflow export in two variants under `y-no-quedo-ninguno/` (`Plot game BOT telegram (1).json` and `.fixed.json`), which is the only evidence of an actual deployment.

This is a prompt/content repository — there is no code, build system, or runtime here.

## Current State

- Single commit (`972d19d`, 2025-10-17, "Add collection of interactive conversational game prompts"), pushed to `github.com/bman95/system_prompts`.
- Uncommitted working-tree changes have been sitting since October 2025: modifications to `12_ideas_de_juegos.md`, `movie_game.md`, `y-no-quedo-ninguno/prompt.md`, `.claude/settings.local.json`, plus three untracked files in `y-no-quedo-ninguno/`.
- The diffs to `12_ideas_de_juegos.md` and `movie_game.md` are almost entirely CRLF line-ending churn (76 of the "added" lines in `12_ideas_de_juegos.md` end in `\r`), not content changes — a Windows/WSL editing artifact.
- No activity for ~8 months. The project appears paused after one burst of work: the "Y No Quedó Ninguno" Telegram bot was wired up in n8n, an encoding problem was hit (see below), a partial fix was attempted, and work stopped.

## Architecture & Code Quality

Structure is simple and reasonable for a prompt library: one folder per game, `prompt.md` inside. Consistency is good — all 14 prompts share the same skeleton (role, player personalization via `{{ $('Telegram Trigger')... }}` n8n expressions, round cycle, anti-repetition rules, JSON output contract with a critical "never reveal the secret field" rule).

Concrete issues:

- `y-no-quedo-ninguno/prompt_telegram.md` — the file is corrupted. It has a UTF-8 BOM, double-encoded mojibake throughout ("QuedÃ³", "â€”", "GuÃ­a"), and even literal escaped byte sequences as plain text (line 18: `personalizaci\xC3\xB3n`). `file` classifies it as "data", not text. Line 22 reads "vínculos opcionales con 14 invitados" where the canonical `prompt.md:35` says "1–2 invitados" — the en-dash was destroyed by the encoding round-trip, silently changing game rules.
- `y-no-quedo-ninguno/Plot game BOT telegram.fixed.json` — despite the name, it is NOT fixed: it carries a UTF-8 BOM (so `json.load` fails without `utf-8-sig`) and the agent `systemMessage` still contains the same mojibake ("Y No QuedÃ³ Ninguno â€” GuÃ­a Telegram"). If re-imported into n8n, the bot's system prompt is garbage-encoded.
- `movie_game copy.md` vs `movie_game.md` — confusing inversion: the file named " copy" is actually the newer, larger "Maestro del Cine 2.0" (138 lines) while `movie_game.md` is the older v1 (99 lines). The space in the filename and the misleading name invite mistakes.
- Prompt-design weakness shared by all games: the secret (`secret_movie`, `secret_state`, `secret_case`, ...) exists only inside the model's own JSON output each turn, buffered by n8n's Simple Memory. There is no external state store, so (a) the model can silently change the secret mid-round, and (b) the secret travels through conversation memory on every turn, making accidental leakage a matter of one malformed completion. Acceptable for a toy, but it is the main reliability risk of the whole design.

## Bugs & Risks

1. Encoding corruption (highest impact): `prompt_telegram.md` and the `.fixed.json` system message are mojibake. Anything built from these files ships a broken prompt. Root cause is a UTF-8 → Windows-1252 → UTF-8 round trip, consistent with the WSL/Windows environment.
2. Semantic drift from corruption: "1–2 invitados" became "14 invitados" in the Telegram variant (`prompt_telegram.md:22`).
3. CRLF churn polluting git history: the pending diff is dominated by line-ending rewrites; committing it as-is buries any real change. No `.gitattributes` exists to pin `* text=lf`.
4. Secret-state fragility (design risk described above).
5. IP note: `y-no-quedo-ninguno/` and `detective-lateral/diez_negritos.md` adapt Agatha Christie's novel. The prompts are commendably careful (explicit "paraphrase ≤90 chars, don't quote protected text" rules), but the canonical death order and killer identity are reproduced; fine for private play, worth a thought if ever published as a product.

## Tests & Docs

- No tests, which is expected — nothing here is executable. There is also no evidence of prompt evaluation (transcripts, checklists, or scoring), so quality of each game prompt is unverified.
- No root README. A newcomer (or future Bryan) cannot tell which prompts are deployed, which n8n workflow is current, or why two JSON exports exist. `conexiones-4x4/README.md` is a single sentence.
- The prompts themselves are well-written and self-documenting; the repo around them is not.

## Hygiene

- Secrets: checked both n8n JSON exports — they contain only n8n credential ID references (e.g., `telegramApi id: kAo7TZK96r0sxiG5`, `deepSeekApi`, `openAiApi`), not actual tokens or keys. No secrets found anywhere in the repo.
- Dead/duplicate files: `movie_game copy.md` (superseded naming mess), `Plot game BOT telegram (1).json` (raw browser-download filename) alongside a mislabeled `.fixed.json` — at most one of the two JSONs should survive, renamed sanely.
- `.claude/settings.local.json` is committed to git; local Claude Code permission settings usually belong in `.gitignore`.
- No `.gitignore`, no `.gitattributes`.

## Verdict

Maturity: dormant prototype.

This is a coherent, creatively solid library of 14 game system prompts plus one real Telegram/n8n deployment attempt, abandoned mid-fix in October 2025. The prompt content is the strong part — consistent structure, thoughtful retention mechanics, careful copyright handling. The weak part is everything around it: the one deployed game's Telegram prompt and workflow export are encoding-corrupted (including the file claiming to be "fixed"), the working tree has sat dirty for eight months with mostly CRLF noise, filenames are sloppy (`movie_game copy.md`, `(1).json`), and there is no README or record of what is actually live. One focused session — re-encode the two corrupted files, delete the duplicates, add `.gitattributes` + a short README, commit — would move this from dormant to genuinely usable. No secrets or sensitive data are stored; nothing here is dangerous, just unfinished.
