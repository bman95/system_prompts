# FABLE5 Implementation Log — system_prompts

Date: 2026-07-02. Implementer: automated agent (Fable 5). Scope: overnight-safe steps 1–5
from `FABLE5-NEXT-STEPS.md`. No commits were made.

## Pre-existing working-tree state (before this session)

The repo was **already dirty** when work began. `git status --short` showed:

```
 M .claude/settings.local.json
 M 12_ideas_de_juegos.md
 M movie_game.md
 M y-no-quedo-ninguno/prompt.md
?? FABLE5-AUDIT.md
?? FABLE5-NEXT-STEPS.md
?? "y-no-quedo-ninguno/Plot game BOT telegram (1).json"
?? "y-no-quedo-ninguno/Plot game BOT telegram.fixed.json"
?? y-no-quedo-ninguno/prompt_telegram.md
```

None of this pre-existing work was undone. Notably `y-no-quedo-ninguno/prompt.md` carries a
real 9/1-line content edit (not CRLF) — left untouched.

---

## Step 1 [P0] — Repair `y-no-quedo-ninguno/prompt_telegram.md` encoding

**Problem:** UTF-8 BOM + double-encoded mojibake (`QuedÃ³`, `â€”`, `GuÃ­a`) + literal escape
text (`personalizaci\xC3\xB3n`) + two mangled control bytes (an `\x02` where the en-dash of
"1–2 invitados" should be, and a TAB where the "t" of "text" should be). `file` reported the
file as "data".

**Changes:** Rebuilt the file in place:
1. Stripped the BOM.
2. Replaced the mangled en-dash control byte to restore `1–2 invitados`.
3. Fixed the one corrupted literal escape `ap\xE3\xB3yate` → `apóyate`.
4. Decoded the remaining well-formed literal `\xHH` escape runs to their UTF-8 characters.
5. Restored the TAB-corrupted `text` keyword.
6. Reversed the double-encoding with `ftfy.fix_encoding` (used instead of `fix_text` to
   preserve the original curly quotes; installed locally via `uv`).
7. Normalized line endings to LF.

Non-encoding content (e.g. sections written without accents like "informacion",
"canonica") was left exactly as authored — those were not mojibake, so changing them would
exceed the encoding-repair scope. Semantic anchors were cross-checked against `prompt.md`:
killer = Wargrave, the 10-death canonical order, and the character list all match.

**Files touched:** `y-no-quedo-ninguno/prompt_telegram.md`

**Verification:**
- `file y-no-quedo-ninguno/prompt_telegram.md` → `Unicode text, UTF-8 text` (no BOM, not "data").
- `head -c 3 … | xxd` → `59 20 4e` ("Y N") — BOM gone.
- `grep -c 'Ã\|â€'` → `0`; `grep -c 'xC3\|\\x'` → `0`; control-char scan → `0`.
- `grep -n '1–2 invitados'` → line 21 (matches `prompt.md:35`).
- `grep -cP '\r'` → `0`.

---

## Step 2 [P0] — Produce one verified-clean n8n workflow export

**Problem:** Two confusing exports; `.fixed.json` is the trap (BOM + mojibake in
`systemMessage`), while `Plot game BOT telegram (1).json` is actually the clean original
(no BOM, strict-loadable, clean `systemMessage`).

**Changes:** Created `y-no-quedo-ninguno/plot-game-bot-telegram.workflow.json` as a
byte-for-byte copy of the verified-clean `(1).json` (byte copy preserves n8n's exact export
structure for re-import). The two originals were kept (they are untracked; deletion is
deferred to the human step 6).

**Files touched:** `y-no-quedo-ninguno/plot-game-bot-telegram.workflow.json` (new)

**Verification:**
- `python3 -c "import json; json.load(open('…plot-game-bot-telegram.workflow.json'))"` →
  succeeds **without** `utf-8-sig` (no BOM).
- Whole-file scan: `Ã` count `0`, `â€` count `0`.
- Extracted `systemMessage`: `Quedó`=True, `Guía`=True, em-dash=True, mojibake=False.
  First line: `=Y No Quedó Ninguno — Guía Telegram (formato y estilo)`.
- Recorded as canonical in `README.md` (step 5).

---

## Step 3 [P1] — Resolve `movie_game` naming inversion

**Problem:** `movie_game copy.md` (space + misleading name) held the newer "Maestro del Cine
2.0" (138 lines) while `movie_game.md` held v1 (99 lines).

**Changes:** Used `git mv` to keep both files tracked/recoverable:
- `git mv movie_game.md movie_game_v1.md`
- `git mv "movie_game copy.md" movie_game.md`

Result: `movie_game.md` now holds the 2.0 prompt; v1 preserved as `movie_game_v1.md`. No
tracked filename contains a space or " copy". (Renames are staged in the index but nothing
was committed.)

**Files touched:** `movie_game.md`, `movie_game_v1.md`, `movie_game copy.md` (renamed).

**Verification:**
- `git ls-files | grep -i movie` → `movie_game.md`, `movie_game_v1.md` only.
- `head -1 movie_game.md` → `🎬 Maestro del Cine 2.0 …` (138 lines).
- `head -1 movie_game_v1.md` → `🎬 Juego Maestro del Cine …` (99 lines).

---

## Step 4 [P1] — Add `.gitattributes` + `.gitignore`, normalize CRLF churn

**Problem:** 8-month-old pending diff dominated by CRLF churn (`12_ideas_de_juegos.md`
76/76, `movie_game.md` 99/99 — HEAD is LF, working tree was CRLF). No `.gitattributes`;
`.claude/settings.local.json` tracked despite being machine-local.

**Changes:**
- Added `.gitattributes` with `* text=auto eol=lf`.
- Added `.gitignore` with `.claude/settings.local.json`.
- Physically converted the two CRLF working files to LF (byte replace `\r\n`→`\n`). Confirmed
  beforehand that both were pure CRLF churn (LF-normalized working == HEAD). Only these two
  tracked files had CRLF; all others were already LF. `y-no-quedo-ninguno/prompt.md` (a real
  content edit) was left untouched. No `git rm --cached` and no commit (deferred to step 6).

**Files touched:** `.gitattributes` (new), `.gitignore` (new), `12_ideas_de_juegos.md`,
`movie_game.md` (v1, before the step-3 rename).

**Verification:**
- `.gitattributes` and `.gitignore` exist with the intended entries.
- `git diff HEAD -- 12_ideas_de_juegos.md` → empty (no change, no `\r`).
- `git diff HEAD -- movie_game.md` → shows only the real v1→v2.0 content change, no `\r`.
- `git diff`, `git diff --cached`, `git diff HEAD` each → `grep -cP '\r'` = `0`.
- `git ls-files --eol` → `i/lf w/lf` for all three files.

**Note (cosmetic):** After adding `.gitattributes` (`eol=lf`), `git status --short` shows a
` M` on `12_ideas_de_juegos.md` and an `M` component on `movie_game_v1.md`, but the working
blob is **byte-identical** to the index blob (`git show :<file>` == working) and `git diff`
is empty. This is git's racy-clean / renormalization flag, not real content. It clears itself
when the human commits or runs `git add --renormalize` at step 6. `git update-index
--refresh` did not clear the porcelain flag but no content difference exists.

---

## Step 5 [P1] — Write root `README.md`

**Changes:** Created `README.md` (60 lines): purpose, a table of all 14 games (folder/file →
name → one-line premise), the shared JSON output contract convention (`text_output` +
`secret_*`) with the secret-state design caveat, deployment status, the canonical workflow
file, and a note marking the two original JSON exports as superseded. Written in English per
the user's documentation-language convention; game titles kept in Spanish as proper nouns.

**Files touched:** `README.md` (new)

**Verification:**
- `wc -l README.md` → `60` (under ~80).
- Table game rows: `14`.
- Mentions `plot-game-bot-telegram.workflow.json` (canonical), a "Deployment status" section,
  and the `text_output` + `secret_*` contract.

---

## Steps skipped

None of steps 1–5 were skipped. Steps 6–8 in `FABLE5-NEXT-STEPS.md` are explicitly out of
scope (marked SAFE: NO — they require deleting untracked files, committing, untracking a
tracked file, or live n8n/Telegram credentials) and were not attempted.

---

## Fable 5 Review

Reviewer: independent verification agent. Date: 2026-07-02. HEAD unchanged at
`972d19d` (no commits made). Method: re-ran every step's verification offline; no network,
no commits, no writes to tracked content.

**Verdict: PASS.** All 5 steps verified against their acceptance criteria. No regressions, no
secrets, no user data lost, no forbidden git operations.

- **Step 1 (prompt_telegram.md encoding):** VERIFIED. `file` → `Unicode text, UTF-8 text`;
  first 3 bytes `59 20 4e` (no BOM); mojibake/`\x`-escape/control-char/CR counts all 0;
  `1–2 invitados` at line 21; `apóyate` present (line 43); anchor `Wargrave` matches
  `prompt.md`. (Note: `file` also reports "very long lines" — cosmetic, not an error.)
- **Step 2 (canonical workflow):** VERIFIED. `plot-game-bot-telegram.workflow.json` loads via
  strict `json.load` without `utf-8-sig`; no BOM (`7b 0a`); `Ã`/`â€` = 0; `systemMessage`
  clean (`Quedó`/`Guía`/em-dash present, mojibake absent). Confirmed byte-for-byte identical
  to `(1).json` (`cmp` = identical). The rejected `.fixed.json` correctly still carries a BOM
  (`ef bb bf`) + 2 `Ã` — right trap avoided. Both originals kept untracked (not deleted).
- **Step 3 (movie_game inversion):** VERIFIED. `movie_game.md` = 2.0 (138 lines), byte-identical
  to `HEAD:'movie_game copy.md'` — 2.0 preserved & recoverable. `movie_game_v1.md` = v1
  (99 lines), identical to `HEAD:movie_game.md` after LF-normalize — v1 preserved. No tracked
  path has a space or " copy". Both files remain git-tracked. Note: `HEAD` actually tracked
  `movie_game copy.md`, so `git mv` was valid and nothing was orphaned.
- **Step 4 (.gitattributes/.gitignore + CRLF):** VERIFIED. Both files present with intended
  entries. `git diff` / `--cached` / `HEAD` all have 0 `\r`; working files have 0 CR bytes;
  `git ls-files --eol` = `i/lf w/lf` for the three files; `git diff HEAD -- 12_ideas` empty.
  Confirmed the log's honest caveat: `12_ideas_de_juegos.md` and `movie_game_v1.md` show a
  cosmetic ` M` in `git status` (renormalization flag) but `git diff HEAD` is empty — clears on
  the human's commit / `git add --renormalize`. `.claude/settings.local.json` remains tracked
  (untracking deferred to step 6, as stated) — its pre-existing diff contains no secrets.
- **Step 5 (README.md):** VERIFIED. 60 lines; 14 game data rows; names the canonical workflow;
  has a Deployment status section; documents the `text_output` + `secret_*` contract.

**Secrets:** none introduced. No plaintext Telegram bot token / API key / password in the new
or repaired files or in the workflow JSON.

**Unverified / not attempted (correctly out of scope):** live n8n import & Telegram deploy
(network/credentials); steps 6–8 (deletions, untracking, committing) left for the human.
