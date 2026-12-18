# XO Minimax

Tic-Tac-Toe in Python with an AI opponent that uses the **Minimax algorithm**. The interface is built from scratch with Pygame: a start menu, three difficulty levels, animated symbols, a glowing winning line and a running scoreboard.

## Features

- Play as **X** against the computer (**O**) with the mouse
- Three difficulty levels chosen from the menu
- Win, lose and draw detection, with the winning line highlighted
- Scoreboard that counts your wins, draws and the AI's wins across rounds
- "AI thinking" indicator and animated symbols
- **Play again** and **Menu** buttons after each round

## Difficulty levels

| Level  | How the AI plays                                              |
| ------ | ------------------------------------------------------------- |
| Easy   | Picks a random empty cell                                     |
| Medium | Plays the best Minimax move half of the time, random otherwise |
| Hard   | Always plays the best Minimax move, so it never loses         |

## How the AI works

Minimax looks at every way the game can continue, assumes both players play their best, and picks the move with the best guaranteed result for the AI.

```mermaid
flowchart TD
    A[AI to move] --> B[Try each empty cell]
    B --> C{Game over?}
    C -- AI wins --> D["score = 10 - depth"]
    C -- Human wins --> E["score = depth - 10"]
    C -- Draw --> F["score = 0"]
    C -- No --> G{Whose turn?}
    G -- AI --> H[Take the highest child score]
    G -- Human --> I[Take the lowest child score]
    H --> B
    I --> B
    D --> J[AI plays the cell with the highest score]
    E --> J
    F --> J
```

Scores are adjusted by `depth` so the AI prefers a win that comes sooner and a loss that comes later. The relevant code is in `minimax()` and `get_best_move()` in `main.py`.

## Requirements

- Python 3
- [Pygame](https://www.pygame.org/)

## Run it

```bash
pip install pygame
python main.py
```

## Project structure

```
XO.Minimax/
├── main.py     # game loop, menu, drawing, animations and the Minimax AI
└── README.md
```
