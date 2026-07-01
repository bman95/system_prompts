# system_prompts

A collection of Spanish-language **system prompts** for conversational guessing/mystery
games. Each prompt is designed to run as a Telegram bot via n8n (a LangChain agent node with
a Telegram trigger and a DeepSeek/OpenAI chat model). This repository holds prompt/content
only — there is no application code or build system.

## Games

Each game lives in its own folder with a `prompt.md` (the exception is `movie_game.md`,
kept as flat files). All 14:

| Folder / file | Game | Premise |
|---|---|---|
| `anagrama-con-historia/` | Anagrama con Historia | Decode a hidden word from an anagram wrapped in a short narrative. |
| `anio-fantasma/` | Año Fantasma | Guess the year in which a described event happened. |
| `cita-real-o-inventada/` | Cita Real o Inventada | Decide whether a paraphrased quote is real or invented. |
| `conexiones-4x4/` | Conexiones 4×4 | Sort 16 words into 4 secret groups (NYT Connections style). |
| `detective-lateral/` | Detective Lateral | Solve a lateral-thinking mystery via yes/no questions. |
| `diccionario-tramposo/` | Diccionario Tramposo | Spot the impostor definition among several. |
| `geovibes/` | GeoVibes | Guess a city or country from atmospheric clues. |
| `objeto-persona-secreta-20q/` | Objeto/Persona Secreta 20Q | Twenty questions to identify a secret entity. |
| `palabra-regla/` | Palabra Regla | Discover the secret rule that governs valid words. |
| `seis-grados/` | Seis Grados | Connect A to B in six steps or fewer. |
| `sonorama/` | Sonorama | Guess a musical work described only in text. |
| `triada-extrana/` | Tríada Extraña | Find which of three items does not fit, and why. |
| `y-no-quedo-ninguno/` | Y No Quedó Ninguno | Scene-based interactive mystery inspired by Agatha Christie's novel. |
| `movie_game.md` | Maestro del Cine 2.0 | Guess a movie through conversation (sarcasm + mystery). |

`movie_game_v1.md` is the older v1 of the movie game, kept for reference.

## JSON output contract convention

Every prompt instructs the model to answer each turn with a single JSON object:

- `text_output` — the narration/response shown to the player.
- `secret_*` — a per-game hidden state field (`secret_movie`, `secret_state`, `secret_case`,
  `secret_place`, …) that must **never** be revealed to the player.

**Design caveat:** the secret exists only inside the model's own JSON output, buffered by
n8n's Simple Memory. There is no external state store, so the model can drift the secret
mid-round and a single malformed completion can leak it. Acceptable for a toy; the main
reliability risk of the design.

## Deployment status

- **Y No Quedó Ninguno** is the only game wired into n8n. Canonical export:
  `y-no-quedo-ninguno/plot-game-bot-telegram.workflow.json` (strict UTF-8, no BOM, clean
  `systemMessage`). Import it into n8n and reconnect the Telegram/DeepSeek/OpenAI credentials
  (the export carries only credential *ID references*, no secrets).
- The other 13 games are undeployed prompts.

### Superseded workflow files

The two original exports under `y-no-quedo-ninguno/` are kept only for provenance and should
not be imported:

- `Plot game BOT telegram (1).json` — clean source the canonical export was derived from.
- `Plot game BOT telegram.fixed.json` — misleadingly named; carries a BOM and mojibake in its
  `systemMessage`. **Do not use.**
