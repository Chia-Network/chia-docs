---
slug: /guides/gaming-krunk-rules
title: Krunk Rules
---

:::note Beta

Krunk is a beta reference game (an atomic pair of Wordle-style hands). On-chain Rue puzzles, rules, and UI may still change.

:::

## Objective

Krunk is a word guessing game where players try to guess each other's chosen words. Each player picks a word from the dictionary, and their opponent attempts to guess it using Wordle-style clues. The faster you guess correctly, the more you win.

## Setup

- Both players pick a word for their opponent to guess
- Words must be from the dictionary
- Each player has up to 5 guesses to find their opponent's word

## Gameplay

### Word Selection

1. Each player secretly picks a word from the provided dictionary
2. The word must be a valid dictionary word
3. Both players select their words simultaneously

### Guessing Phase

1. **Make Your Guess**: Enter a five-letter word as your guess. Your opponent sees the letters on their copy of your board as you type them (see [Live guesses](#live-guesses))
2. **Receive Clue**: After each guess, you receive a Wordle-style clue showing:
   - **🟩 Green**: Letter is correct and in the right position
   - **🟧 Orange/Yellow**: Letter is correct but in the wrong position
   - **⬛ Gray/Black**: Letter is not in the word
3. **Continue Guessing**: Use the clues to make your next guess
4. **Maximum Guesses**: You have up to 5 guesses to find the word

### Live guesses

Each player has two boards: **Your guesses** (your guesses of the opponent's word) and **Opponent's guesses** (their guesses of your word, titled with the opponent's name when the app knows it). The opponent's board updates live, before a guess is played:

- Letters your opponent is typing appear in the next open row, one keystroke at a time, in the same dashed cells you see while typing
- Guesses they have queued while waiting for a clue appear above the row they are typing
- Only guesses are shared. The secret word a player picks is never sent to the opponent until the hand reveals it
- Letters that stop being refreshed, because the opponent closed the app or lost their connection, disappear from your board after about 10 seconds. They come back once the opponent's updates reach you again
- When a guess is scored, the clue flips in tile by tile on both players' boards, so the picker watches each clue land the same way the guesser does

Live letters are only for display. They are not game moves, and nothing about them changes the result of a hand.

### Example Clue

```
⬛⬛⬛⬛🟧RATES
🟧⬛🟧⬛⬛SPOIL
⬛🟩⬛🟩🟩MOUSY
🟩🟩🟩🟩🟩BOSSY
```

In this example:

- First guess "RATES" had one letter (S) in the word but wrong position
- Second guess "SPOIL" had two letters (S and O) in wrong positions
- Third guess "MOUSY" had three letters correct (O, S, Y) in right positions
- Fourth guess "BOSSY" was correct

## Scoring and Rewards

The amount you win depends on how many guesses it takes you to find the word:

- **1st or 2nd guess**: 100% of the amount posted
- **3rd guess**: 20% of the amount posted
- **4th guess**: 5% of the amount posted
- **5th guess**: 1% of the amount posted
- **All 5 guesses wrong**: Nothing — the word-picker keeps that game's pot

The amount shown at the start is what you'll receive if you guess correctly on the first or second try.

## Game Flow

1. **Pick Word**: Choose a word for your opponent to guess (must be from the provided dictionary)
2. **Make Guesses**: Make up to 5 guesses of your opponent's word:
   - Wait for opponent to pick their word
   - First guess
   - Second guess (or go to finish)
   - Third guess (or go to finish)
   - Fourth guess (or go to finish)
   - Fifth guess (or go to finish)
   - Your opponent sees each guess as you type it and each guess you queue while waiting for a clue, and you see theirs. Letters an opponent stops refreshing disappear after about 10 seconds. See [Live guesses](#live-guesses)
   - Each scored clue flips in tile by tile on both players' boards
3. **Finish**: Shows results of your guessing. Wait for opponent to finish guessing
4. **Results Shown**: Results displayed with options to start a new hand or end the session
5. **Next Hand**: Wait for opponent to start next hand (may be skipped if opponent has already started)
6. **End Session**: Session may end due to:
   - Playing on-chain
   - Insufficient balance (yours or opponent's)
   - You or opponent declined to continue
