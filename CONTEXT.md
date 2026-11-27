# Typing Quest: Project Context

This document explains why the game works the way it does and where to change things. It's meant for whoever edits the game next, a teacher, a student developer, or an AI assistant.

## Purpose and audience

- **Who:** 5th and 7th grade students practicing keyboarding in class.
- **Goal:** build speed and accuracy, including correct capitalization, through a short battle game.
- **Constraints:** runs on school computers with nothing to install, works offline once loaded (except fonts), and sessions can be time-limited so students don't play forever.

## Design decisions (and why)

| Decision | Reason |
|---|---|
| Not case sensitive, but exact case = 1.5× critical hit | Beginners aren't blocked by Shift, but there's a reward for doing it right. Words are randomly shown Capitalized or in ALL CAPS so case matters. |
| Damage scales with prompt length | Sentences feel more powerful than words, which motivates longer typing. |
| Bosses mostly get sentences and have much more health | Early bosses died in about 2 sentences. Boss health was raised (5th: 150 → 450, 7th: 190 → 650) so a boss takes roughly 6 to 9 prompts. |
| Easy shows mistakes; Normal and Challenge hide them | Easy teaches; harder modes test whether students check their own typing. |
| Normal and Challenge make you retype the whole prompt after a mistake | Rewards accuracy over guessing and backspacing. |
| Normal and Challenge don't refill the attack bar after each correct answer | Refilling every time made those modes too easy. The bar keeps its remaining fraction between prompts and refills only after an enemy attack or a new enemy. |
| When an enemy hits you, the prompt stays the same | Students finish what they started instead of losing progress. |
| Challenge timer is 50% shorter than Normal | 30% shorter didn't feel hard enough in testing. |
| Boss charge attacks at 70% and 35% boss health | Gives boss fights a distinct, tense moment. Interrupting needs 3 hard prompts in a row. |
| 1-minute round is words only, and its bosses have 0.4× health | A full-size boss can't be beaten with words in one minute. |
| High scores per grade + mode + play time | Records are only compared with the same kind of round. |
| Play time limit | Teachers asked for a way to keep sessions short. The countdown pauses while the game is paused. |

## Where things live in `index.html`

All logic is in the single `<script>` near the bottom of the file. Search for these names:

| What | Search for | Notes |
|---|---|---|
| Character images and names | `const IMG` and `const ASSETS` | `IMG` maps each character's poses to files in `assets/sprites/`. `ASSETS` lists the player, enemies, and bosses in order. `flip: true` mirrors an image to face the player. |
| Normal word and sentence lists | `const CONTENT` | Separate lists for grade 5 and grade 7. |
| Hard words and sentences for charge attacks | `const HARD` | Used only to interrupt boss charge attacks. |
| Per-grade numbers | `const SETTINGS` | Timer per character, base time, enemy and boss health, enemy and boss damage. |
| Difficulty modes | `const DIFFS` | Timer multiplier, damage, health, sentence chances, stage speed-up, healing, charge timer, and whether mistakes are shown. |
| Enemies before each boss | `ENEMIES_PER_STAGE` | Currently 4. |
| Player health | `PLAYER_MAX_HP` | Currently 100. |
| Critical hit multiplier | `CRIT_MULT` | Currently 1.5. |
| Prompts needed to stop a charge | `CHARGE_COUNT` | Currently 3. |
| When bosses charge | `chargeMarks` | Currently `[0.7, 0.35]` of boss health. |
| Play time options | `<select id="sessionSel">` | Value is minutes; `0` means no limit, `1` is the words-only round. |

## Current balance numbers

**Per grade (`SETTINGS`)**

| | Seconds per character | Base seconds | Enemy health | Boss health | Enemy hit | Boss hit |
|---|---|---|---|---|---|---|
| 5th grade | 1.15 | 3.5 | 35 | 450 | 9 | 15 |
| 7th grade | 0.8 | 2.5 | 45 | 650 | 11 | 18 |

**Formulas**
- Attack timer = (base seconds + characters × seconds per character) × stage speed-up × mode timer (× 1.1 for bosses).
- Damage per prompt = 8 + characters × 1.5, then × 1.5 for an exact-case critical hit.
- Enemy and boss health grow 25% per stage, then are multiplied by the mode's health value.
- Enemy damage grows by 2 per stage. A charge attack hits for about 2.2× normal boss damage.
- Interrupting a charge deals 15 + 5 × stage bonus damage.

**Stage order of bosses:** Grammortalia Wizard → Question Wraith → Symbol Hydra → Keyboard Dragon, then repeats (tougher each stage).

## Characters and art

| In game | Role | Poses | Source art |
|---|---|---|---|
| You (schoolboy with keyboard) | Player | idle, attack, hurt, down, win | `player-sheet.jpg` |
| Syntax Slime | Enemy | idle, hurt, down | `syntax-slime-sheet.jpg` |
| Quill Goblin | Enemy | idle, attack, hurt, down | `quill-goblin-sheet.jpg` |
| Letter Swarm | Enemy | idle | `letter-swarm.jpg` |
| Feather Imp | Enemy | idle | `feather-imp.jpg` |
| Grammortalia Wizard | Boss, stage 1 | idle | `grammortalia-wizard.jpg` |
| Question Wraith | Boss, stage 2 | idle | `question-wraith.jpg` |
| Symbol Hydra | Boss, stage 3 | idle | `symbol-hydra.jpg` |
| Keyboard Dragon | Boss, stage 4 | idle | `keyboard-dragon.jpg` |

The sprites in `assets/sprites/` were cropped from the source sheets, had their white backgrounds removed, and were saved as transparent WebP (max about 260 to 440 px).

**Adding or replacing art**
1. Make a transparent PNG or WebP of the character facing left (toward the player), or set `flip: true`.
2. Put it in `assets/sprites/`, for example `robot-idle.webp`.
3. Add it to `IMG`, for example `"robot": { "idle": "assets/sprites/robot-idle.webp" }`. Optional poses: `attack`, `hurt`, `down` (and `win` for the player).
4. Add the character to `ASSETS.enemies` or `ASSETS.bosses` with a name.

Any character without an image shows a dashed box with its name, so the game still works while art is missing.

## Saved data (browser `localStorage`)

| Key | Holds |
|---|---|
| `typingQuestMode` | Last chosen mode |
| `typingQuestSession` | Last chosen play time |
| `typingQuestBest{grade}_{mode}_{minutes}` | `{ score, stage, name }` for that combination |

Storage is per browser and per computer. There is no shared class leaderboard yet.

## Ideas not yet built

- A shared class leaderboard across computers (needs a small backend or a hosted database).
- Lighter boss health or fewer enemies in 3 and 5 minute rounds, so slower typers reach the boss.
- A character select screen (for example, the purple-haired goblin as a second player).
- A teacher view with per-student stats.
