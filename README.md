# Player Interface

A small grid-movement exercise built around an abstract Player class and a concrete Pawn implementation.

## Features
- Start a player at grid position (0, 0).
- Store each position in a movement history.
- Select and perform a random available move.
- Define level-up behaviour through an abstract method.
- Give the Pawn four orthogonal moves initially.
- Add four diagonal moves when the Pawn levels up.

## Concepts demonstrated
- Abstract base classes with ABC
- Abstract methods
- Inheritance and super()
- Lists, tuples, and random.choice
- Updating object state
- Method implementation in a subclass

## Requirements
- Python 3.8 or later
- No third-party packages

## Run
```bash
python player.py
```

## Project structure
```text
player-interface/
├── player.py
└── README.md
```

## Scope
This is a basic grid movement demonstration. It does not implement board boundaries, collision detection, or a complete game engine.
