# High Score Game

A Python console game that generates a score, compares it with a saved high score and updates the record when a new best score is achieved.

## Why this project?

The project demonstrates persistent data using file handling: information can be retained between program runs instead of being lost when the application closes.

## Features

- Generate a random score.
- Read the previous high score from a local file.
- Compare the current score with the stored record.
- Update the record when the player beats it.
- Provide spoken feedback using text-to-speech.

## Technology stack

| Technology | Purpose |
|---|---|
| Python 3 | Application logic |
| `random` | Score generation |
| `os` / file handling | Access local score storage |
| `pyttsx3` | Voice feedback |

## Project structure

```text
high-score-game/
├── game.py       # Main game logic
├── hscore.txt    # Persistent high-score value
├── LICENSE
└── README.md
```

## Run locally

```bash
git clone https://github.com/Srujan3208/high-score-game.git
cd high-score-game
python -m pip install pyttsx3
python game.py
```

## How it works

1. Load the saved high score from the local file.
2. Generate a new score.
3. Compare the new score with the previous record.
4. Save the new record if it is higher.
5. Announce the result.

## Possible improvements

- Add player names and a leaderboard.
- Handle missing or corrupted score files safely.
- Add difficulty levels and replay controls.
- Add unit tests and a graphical interface.

## Project status

Python console application. The leaderboard, difficulty levels and GUI are future enhancements, not claimed as existing features.

## Author

**Srujan** · [GitHub](https://github.com/Srujan3208)
