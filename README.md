<p align="center">
  <img src="assets/banner.jpg" alt="Typing Quest: Defend the realm. Type to attack!" width="720">
</p>

<p align="center">
  A typing practice game for 5th and 7th graders.<br>
  Fight enemies and bosses by typing words and sentences. Fast, accurate typing attacks.<br>
  Match every capital letter exactly and you land a <b>critical hit</b>.
</p>

<p align="center">
  <a href="https://josuedcpy-boop.github.io/typing-quest/"><b>▶ Play now in your browser</b></a>
</p>

<p align="center">
  <b>One HTML file · No install · No accounts · No server</b>
</p>

---

## Contents

- [Quick start](#quick-start)
- [How to play](#how-to-play)
- [Modes](#modes)
- [High scores](#high-scores)
- [For teachers](#for-teachers)
- [Project files](#project-files)
- [Changing the game](#changing-the-game)
- [Credits and license](#credits-and-license)

## Quick start

**Play online:** open **https://josuedcpy-boop.github.io/typing-quest/** and share that link with your class.

**Play on your computer (works offline)**

1. Download this repository (green **Code** button → **Download ZIP**) and unzip it, or clone it:
   ```bash
   git clone https://github.com/josuedcpy-boop/typing-quest.git
   ```
2. Double-click `index.html`. It opens in your browser and you can play right away.

**Host your own copy (GitHub Pages, free)**

If you fork this repository and want your own link:

1. In your copy on GitHub, go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and click **Save**.
3. After a minute or two the game is live at `https://<your-username>.github.io/typing-quest/`.

Any modern browser works (Chrome, Edge, Firefox, Safari), including Chromebooks.

## How to play

1. Pick a **mode**: Easy, Normal, or Challenge.
2. Pick a **play time**: 1 minute (words only), 3, 5, 10, 15, 20, 30 minutes, or no limit.
3. Pick a **grade**: 5th or 7th. The game starts.
4. Type the word or sentence shown. When it matches, you attack.
5. Beat 4 enemies to reach the stage boss. Bosses mostly use long sentences.

**Rules**

- Typing is **not case sensitive**, but matching every capital letter gives a **critical hit** (1.5× damage).
- The **yellow bar** is the enemy's attack timer. If it empties, the enemy hits you and the bar resets. You keep the same word or sentence.
- Bosses can start a **charge attack** (the bar turns red). Type 3 hard sentences (hard words in Easy and the 1-minute round) before it empties to interrupt it and deal bonus damage.
- When the play time runs out, the game ends and shows your score, stage, speed (WPM), and accuracy.
- Press **Esc** or the **Pause** button to pause. Pasting is disabled.

## Modes

| | Easy | Normal | Challenge |
|---|---|---|---|
| Attack timer | 60% longer | Standard | 50% shorter |
| Mistakes shown while typing | Yes (green / orange / red) | No | No |
| Finish with a mistake | Fix it with backspace | Retype the whole thing | Retype the whole thing |
| Attack bar after each correct answer | Refills | Keeps draining | Keeps draining |
| Enemy damage / health | 0.6× / 0.8× | 1× / 1× | 1.3× / 1.15× |
| Healing after a boss | 40 | 25 | 15 |

In Easy mode, letters change color as you type: **green** is correct, **orange** is the right letter with the wrong capital, and **red** is a mistake.

## High scores

High scores are saved in the browser (`localStorage`) for each **grade + mode + play time** combination, so records are only compared with the same kind of round. A student who sets a record can enter their name (up to 16 characters).

> **Note:** Scores live in each browser, so every classroom computer keeps its own list. Clearing browser data erases them. There is no shared leaderboard yet.

## For teachers

- **Short sessions:** set the play time (for example 5 or 10 minutes). The game ends by itself and shows results. The countdown pauses when the game is paused.
- **Warm-up:** the 1-minute round uses single words only, good for the start of class.
- **What students practice:** speed, accuracy, and correct capitalization (proper nouns, sentence starts, ALL CAPS words).
- **Privacy:** nothing is sent anywhere. The game makes no network requests except loading two Google Fonts; if those are blocked, it falls back to system fonts.

## Project files

```
typing-quest/
├── index.html            The whole game: layout, styles, logic, and word lists
├── assets/
│   ├── banner.jpg        Title art used in this README
│   ├── sprites/          Character poses used by the game (transparent WebP)
│   └── source-art/       Original artwork the sprites were cut from
├── README.md             This file
├── CONTEXT.md            Design notes, balance numbers, and how to change things
└── LICENSE               License terms
```

There's no build step and no dependencies. What you see in `index.html` is exactly what runs.

## Changing the game

Everything is in `index.html`. Open it in any text editor (Notepad, VS Code, etc.), make a change, save, and refresh the browser.

Common changes:

| I want to… | Search `index.html` for |
|---|---|
| Add or change words and sentences | `const CONTENT` |
| Change the hard prompts that stop boss charges | `const HARD` |
| Make the game easier or harder for a grade | `const SETTINGS` |
| Tune Easy / Normal / Challenge | `const DIFFS` |
| Add a new enemy or boss | `const IMG` and `const ASSETS` |

[CONTEXT.md](CONTEXT.md) explains every setting, the damage and timer formulas, why each design decision was made, and step-by-step instructions for adding new art.

## Credits and license

- Character art was generated with Google Gemini and supplied by the project owner.
- Fonts: [Baloo 2](https://fonts.google.com/specimen/Baloo+2) and [Atkinson Hyperlegible](https://fonts.google.com/specimen/Atkinson+Hyperlegible) from Google Fonts.
- Code is released under the [MIT License](LICENSE).
