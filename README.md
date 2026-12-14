# Hangman with OpenCV

A classic Hangman word-guessing game written in Python. Letters are entered in the terminal, while the gallows, the hangman figure and the status message are drawn in an OpenCV window with basic drawing primitives (lines, circles and text).

## How it works

- The player guesses the hidden word one letter at a time (typed in the terminal).
- The player has 4 chances. Each wrong guess, and each repeated letter, costs one chance.
- After every miss, the OpenCV window shows the next part of the hangman together with the remaining attempts.
- The game ends with a win message when the word is complete, or a game-over screen when all chances are used.

## Tech stack

- Python 3
- OpenCV (`opencv-python`)
- NumPy

## Getting started

```bash
pip install opencv-python numpy
python Hangman.py
```

The secret word is defined at the top of `Hangman.py` (`word` variable) and can be changed there.

## Project structure

| File | Description |
| --- | --- |
| `Hangman.py` | Game loop, input handling and OpenCV drawing code |


---

**Author:** Umut Kuruluk · [Portfolio](https://www.umutkuruluk.com/en/projects) · [LinkedIn](https://www.linkedin.com/in/umut-kuruluk/)
