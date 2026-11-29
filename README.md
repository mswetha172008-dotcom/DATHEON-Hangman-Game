# DATHEON Hangman Word Guessing Game

A terminal-based Hangman game written in Python 3. The player guesses a hidden word letter by letter within 6 mistakes.

## Features
- Random secret word chosen with random.choice()
- Masked word display (for example: _ A _ H E O N)
- ASCII gallows art that updates with each wrong guess
- Tracks previously guessed letters
- Repeated guesses are not penalised
- Input validation (single letters only)
- Clean victory and defeat screens, with a play-again option
- Optional words.txt file: if present, words are loaded from it

## Requirements
- Python 3 (standard library only, uses random)

## How to Run
1. Download or clone this repository
2. Open a terminal in the project folder
3. Run: python hangman.py

## Project Structure
- hangman.py : complete game with functions for loading words, masking, input validation and game flow

## Learnings
Learned string manipulation, sets, control flow, input validation and writing modular Python functions.
