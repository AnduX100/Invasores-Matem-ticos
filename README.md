<p align="center">
  <img src="math-invaders-banner.png" alt="Invasores Matemáticos — educational arcade game by AnduxTech" width="100%">
</p>

<h2 align="center">From Circuits to Code.</h2>

<p align="center">
  <strong>English</strong> · <a href="README.es.md">Español</a>
</p>

# Invasores Matemáticos (Math Invaders)

**Practice arithmetic under pressure in a space-themed educational arcade game.**

Invasores Matemáticos is a desktop game developed with Python and Pygame. Players solve randomly generated mathematical expressions before a falling invader reaches the bottom of the play area. It combines arithmetic practice, immediate feedback and progressive difficulty.

Developed by [Alejandro Marín](https://github.com/AnduX100) as part of [AnduxTech](https://github.com/AnduxTech).

> Project status: educational prototype. The banner is promotional artwork, not a screenshot of the actual game. The current gameplay interface is in Spanish.

## Gameplay

- Enter a name in the main menu and press Enter to start.
- Solve the mathematical expression displayed by the falling enemy.
- Type your integer answer and press Enter before the enemy reaches the lower boundary.
- Each correct answer awards 10 points, increases the level by one and increases the enemy's falling speed.
- An incorrect integer answer or an expired round costs one life.
- The session ends when all three lives are lost.

The current version generates **addition, subtraction and multiplication** exercises. Negative integer answers are supported. Division is not implemented.

## Features

| Feature | Description |
| --- | --- |
| Random exercises | Operands range from 1 to 10 + the current level. |
| Progressive difficulty | Faster enemies and a growing operand range as the level increases. |
| Game interface | 800 × 600 window with a target of 60 FPS, score, level and remaining lives. |
| Audio feedback | Sounds for correct and incorrect answers, expired rounds, game over and selected key presses, when audio is available. |
| Local scores | Player name, final score and level are appended to `puntajes.txt`. |
| Restart options | Restart a session, return to the menu or leave from the game-over screen. |

## Controls

| Context | Key | Action |
| --- | --- | --- |
| Main menu | Letters and numbers | Enter a name (up to 15 characters). |
| Main menu | Enter | Start with a non-empty name. |
| Main menu / game | Backspace | Delete the last character. |
| Main menu / game over | Esc | Exit the game. |
| Gameplay | Digits and leading minus sign | Type an integer answer. |
| Gameplay | Enter | Submit the answer. |
| Game over | R / M | Restart / return to the main menu. |

During gameplay, use the window's close button to exit.

## Technology

- Python (3.10+ recommended; exact supported versions have not been tested here).
- Pygame 2.5 or newer, as specified in `requirements.txt`.
- Python standard library: `random`, `sys`, `pathlib`.
- Local image and WAV sound assets, with no server required.

## Installation and usage

Prerequisites: Python, pip and Git. The repository uses Git LFS for some assets; install Git LFS if needed to retrieve the original media.

```bash
git clone https://github.com/AnduX100/Invasores-Matem-ticos.git
cd Invasores-Matem-ticos
python -m venv .venv
```

Activate the virtual environment.

**Windows (PowerShell):**

```powershell
.\.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

Install dependencies and start the game:

```bash
python -m pip install -r requirements.txt
python main.py
```

If Git LFS assets were not downloaded, run `git lfs pull` from the repository after installing Git LFS. A graphical desktop environment is required. Missing or unreadable images fall back to placeholder surfaces; unavailable audio is skipped.

## Project structure

```text
.
├── main.py                       # Game loop, questions, enemy, UI and scores
├── requirements.txt              # pygame>=2.5
├── assets/
│   ├── img/                      # Backgrounds and operation-specific sprites
│   └── sfx/                      # Sound effects
├── InvasoresMatematicos/          # Additional repository content
├── math-invaders-banner.png      # Promotional artwork
├── README.md
├── README.es.md
└── LICENSE
```

The game looks for media in the corresponding asset folder first, then in the application root. The score file is created locally when a score is saved.

## Local data and current limitations

Scores are written as plain text to `puntajes.txt` in the application directory at game over or when the gameplay window is closed. Use a writable directory and do not commit real player names or score records to the repository.

The current implementation allows an empty or invalid answer submission to advance to another question without applying a life penalty. This is a known limitation, not an intended learning feature. There is no built-in leaderboard view, division mode or language selector. The setup and gameplay described above are based on source inspection; this documentation does not certify a tested release.

## Roadmap

Potential improvements (not implemented):

- Validate every answer submission consistently.
- Add division and configurable difficulty.
- Add an in-game local score history.
- Improve accessibility and add English gameplay text.
- Add automated tests and documented distribution builds.

## License

The repository includes a [MIT license](LICENSE). Review the licensing and attribution of individual audiovisual assets before redistributing them.

## Author

**Jorge Alejandro Marín Gallego** · Founder of [AnduxTech](https://github.com/AnduxTech) · [GitHub](https://github.com/AnduX100) · Colombia

---

<p align="center"><sub>AnduxTech · Technology · Engineering · Innovation</sub></p>
