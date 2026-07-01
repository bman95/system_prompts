# FABLE5 Next Steps — system_prompts

Plan date: 2026-07-01. Based on `FABLE5-AUDIT.md` (same directory).

Context in one line: a solid library of 14 Spanish Telegram-game system prompts, dormant since Oct 2025, abandoned mid-fix with two encoding-corrupted files and a dirty working tree. One focused session makes it usable again.

Key fact discovered while planning (changes the repair strategy): the *original* n8n export `y-no-quedo-ninguno/Plot game BOT telegram (1).json` parses as valid JSON (with `utf-8-sig`) and its agent `systemMessage` is **clean** ("Y No Quedó Ninguno — Guía Telegram"). The file named `.fixed.json` is the broken one (BOM + mojibake). So repair means: promote the original, discard the fake fix — not the other way around.

**SAFE** = an AI agent may implement it autonomously tonight (local edits to code/docs only; no deletion of untracked files, no accounts/credentials/deployments/messages).

## Quick wins (tonight, ~1–2 h total)

| # | Step | Priority | SAFE tonight |
|---|------|----------|--------------|
| 1 | Repair `prompt_telegram.md` encoding | P0 | YES |
| 2 | Produce one verified-clean n8n workflow JSON | P0 | YES |
| 3 | Resolve `movie_game copy.md` naming inversion | P1 | YES |
| 4 | Add `.gitattributes` + `.gitignore`, normalize line endings | P1 | YES |
| 5 | Write root `README.md` | P1 | YES |

## Steps

### 1. Repair `y-no-quedo-ninguno/prompt_telegram.md` (P0) — SAFE: YES

- **Rationale:** The file is the Telegram-format variant of the deployed game and is currently mojibake (UTF-8 BOM, double-encoded "QuedÃ³"/"â€”", literal `\xC3` escapes; `file` reports "data"). The corruption silently changed a game rule ("1–2 invitados" → "14 invitados" at line 22). Anything built from it ships a broken prompt.
- **How:** Reverse the double-encoding (decode as UTF-8, re-encode cp1252, decode UTF-8 — or rebuild from the clean `systemMessage` in `Plot game BOT telegram (1).json` plus canonical `prompt.md`). Strip the BOM. Fix the literal `\xC3\xB3`-style escape sequences by hand. Cross-check every rule against `prompt.md`.
- **Acceptance criteria:**
  - `file y-no-quedo-ninguno/prompt_telegram.md` reports UTF-8 text (no BOM, not "data").
  - `grep -c 'Ã\|â€' prompt_telegram.md` returns 0; no literal `\xC3` sequences remain.
  - The guest-link rule reads "1–2 invitados", matching `prompt.md:35`.
  - Diff against `prompt.md` shows only intentional Telegram-format differences, no semantic drift.
- **Effort:** ~30 min.

### 2. Produce one verified-clean n8n workflow export (P0) — SAFE: YES

- **Rationale:** `.fixed.json` is mislabeled — it has a BOM and mojibake in the agent `systemMessage`; the "(1).json" browser-download original is actually the clean one. Two confusing files, one of them a trap, for the only deployed game.
- **How:** Create `y-no-quedo-ninguno/plot-game-bot-telegram.workflow.json` from `(1).json`: no BOM, valid strict JSON, `systemMessage` verified mojibake-free (update it from the repaired `prompt_telegram.md` if they should match). Do **not** delete the two originals tonight (they are untracked, so deletion is irreversible) — leave removal to step 6 after Bryan confirms.
- **Acceptance criteria:**
  - `python3 -c "import json; json.load(open('plot-game-bot-telegram.workflow.json'))"` succeeds *without* `utf-8-sig`.
  - `systemMessage` contains "Quedó", "Guía", "—" correctly and no `Ã`/`â€` sequences.
  - A note in the README (step 5) states this file is the canonical export and the other two are superseded.
- **Effort:** ~20 min.

### 3. Resolve the `movie_game copy.md` naming inversion (P1) — SAFE: YES

- **Rationale:** The file named " copy" is actually the newer "Maestro del Cine 2.0" (138 lines) while `movie_game.md` is v1 (99 lines). The space in the filename and inverted naming invite using the wrong version. Both files are git-tracked, so renames are fully recoverable.
- **How:** `git mv "movie_game copy.md" movie_game.md` semantics: make v2.0 the file named `movie_game.md`, keep v1 as `movie_game_v1.md` (don't delete — Bryan decides later). Consider moving both into a `movie-game/` folder to match the one-folder-per-game convention.
- **Acceptance criteria:** No filename contains " copy" or spaces; the file named `movie_game.md` (or `movie-game/prompt.md`) contains the 2.0 prompt; v1 still exists under an explicit `_v1` name.
- **Effort:** ~10 min.

### 4. Add `.gitattributes` + `.gitignore`, normalize line endings (P1) — SAFE: YES

- **Rationale:** The 8-month-old pending diff is dominated by CRLF churn (WSL/Windows artifact); committing as-is buries real changes. `.claude/settings.local.json` is tracked but is local machine config.
- **How:** Add `.gitattributes` with `* text=auto eol=lf`; convert the repo's `.md`/`.json` files to LF; add `.gitignore` with `.claude/settings.local.json`. Do **not** run `git rm --cached` or commit anything tonight — untracking a committed file changes history state and belongs with step 6.
- **Acceptance criteria:**
  - `.gitattributes` and `.gitignore` exist with the entries above.
  - `git diff --stat` on `12_ideas_de_juegos.md` and `movie_game.md` shows only real content changes or nothing (CRLF noise gone: no `\r` in `git diff` output).
- **Effort:** ~15 min.

### 5. Write root `README.md` (P1) — SAFE: YES

- **Rationale:** No newcomer (or future Bryan) can tell what this repo is, which of the 14 games is deployed, or which JSON export is current. This is the cheapest way to make the repo self-explanatory after 8 dormant months.
- **How:** Short README: purpose, table of the 14 games (folder → game name → one-line premise), the shared JSON output contract convention (`text_output` + `secret_*`), deployment status ("Y No Quedó Ninguno wired in n8n via `plot-game-bot-telegram.workflow.json`; others undeployed"), and the known design caveat about secret state living in model output.
- **Acceptance criteria:** `README.md` exists at repo root, lists all 14 games, names the canonical workflow file, and records deployment status. Under ~80 lines.
- **Effort:** ~25 min.

### 6. Review, clean up superseded files, and commit (P1) — SAFE: NO

- **Rationale:** After steps 1–5 the tree is clean but uncommitted, and duplicate files (`.fixed.json`, `(1).json`, possibly `movie_game_v1.md`) await a delete decision. Deleting untracked files is irreversible and committing 8-month-old changes needs a human eye (e.g., confirming the `prompt.md` and `12_ideas_de_juegos.md` diffs are intentional).
- **How (Bryan, ~20 min):** Review `git diff`, delete the two superseded JSONs, decide on `movie_game_v1.md`, `git rm --cached .claude/settings.local.json`, commit in logical chunks (encoding fix / hygiene / README), push.
- **Acceptance criteria:** `git status` clean; one workflow JSON in the repo; `settings.local.json` untracked; history shows meaningful commits, not CRLF noise.
- **Effort:** ~20 min (human).

### 7. Re-import the clean workflow into n8n and smoke-test the bot (P2) — SAFE: NO

- **Rationale:** The whole point of the October fix attempt. Until the clean export is re-imported and one full round is played on Telegram, the P0 fixes are unverified in production.
- **How (Bryan):** Import `plot-game-bot-telegram.workflow.json` into n8n, reconnect the Telegram/DeepSeek/OpenAI credentials (the export only carries credential ID references), activate, play one round.
- **Acceptance criteria:** Bot answers in correctly-encoded Spanish (accents, em-dashes render), a full round completes, and the `secret_state` is never revealed in `text_output`. Save the test transcript in the repo as the first eval artifact.
- **Effort:** ~30–45 min (requires n8n + Telegram credentials).

### 8. Harden secret-state handling (P2) — SAFE: NO

- **Rationale:** In all 14 games the secret (`secret_movie`, `secret_state`, ...) exists only inside the model's per-turn JSON output buffered by n8n Simple Memory — the model can silently change it mid-round or leak it via one malformed completion. This is the main reliability risk of the design.
- **How (design + n8n work, needs live testing):** Generate the secret once at game start (dedicated node or first-turn extraction), store it in n8n workflow static data or an external store, and inject it read-only into each turn; strip `secret_*` from anything sent toward Telegram at the workflow level as a second guard. Prototype on the one deployed game before touching the other 13 prompts.
- **Acceptance criteria:** Playing the same round twice, the secret is fixed after turn 1 and cannot change; a deliberately malformed model output does not leak the secret to the player.
- **Effort:** ~half a day, only worth it if the bot gets real use.

## Suggested order

Tonight (agent): 1 → 2 → 4 → 3 → 5. Next session (Bryan): 6 → 7. Later, only if the bot sees real play: 8.
