# Dots and Boxes AI: from Minimax to an expert agent

AI agents for **Dots and Boxes** (*Pipopipette*), a two-player game with perfect information. The project goes from
naive baselines to adversarial search (Minimax, Alpha-Beta), Monte-Carlo Tree Search, and an expert agent built on the
chain structure of the game. Every agent is compared experimentally.

Group project for the *Symbolic AI* course (Bachelor's in Computer Science, Year 3, Université Paris-Saclay,
2025–2026), written in **Java 17 / Maven** with a **test-driven development** approach.

## The game

Players take turns drawing a segment between two adjacent dots. A player who completes the fourth side of a box scores
a point **and plays again**. The game is therefore not strictly alternating, which every search algorithm in this
project has to take into account.

## What we implemented

| Agent | Idea |
|---|---|
| **Random** | Picks a random available segment. |
| **Greedy** | Closes a box whenever possible, otherwise plays at random. |
| **Minimax** | Depth-limited adversarial search. The max/min role is decided dynamically from the previous move, because a player who closes a box keeps the turn. |
| **Heuristic evaluation** | At the depth limit, scores the board instead of counting closed boxes only: isolated 3-sided boxes, 2-sided boxes, and the length of chains about to be captured. |
| **Alpha-Beta** | Minimax with alpha-beta pruning, checked by tests to return the same decisions as Minimax at equal depth. |
| **MCTS** | Monte-Carlo Tree Search with UCB1 selection and random playouts. The final move is the most visited one, which is more robust to noisy playouts than the best average reward. |
| **Expert agent** | Hybrid agent: iterative-deepening Alpha-Beta with move ordering on small and medium boards, and a fast chain-aware strategy on large boards (see below). |

### The expert agent

- **Two modes**, chosen by the number of remaining moves:
  - **Alpha-Beta mode** (at most 80 moves left): iterative deepening within a time budget of 850 ms per move, so a
    valid move is always available. Moves are ordered to improve pruning, with captures first and moves that open
    long chains last.
  - **Chain-aware mode** (more than 80 moves left): constant-time checks on each move (boxes captured, whether the
    move is safe), and a BFS to measure chain length when every move gives something away. The agent then opens the
    shortest chain.
- **Decision order**, based on chain theory: capture when possible, otherwise play a safe move, otherwise sacrifice
  the shortest chain.

## Results

**Greedy vs Random** (100 games per board)

| Board | Greedy wins | Random wins | Draws | Average margin |
|---|---|---|---|---|
| 3×3 | 77% | 4% | 19% | +2.46 boxes |
| 4×4 | 99% | 1% | 0% | +6.80 boxes |
| 5×5 | 100% | 0% | 0% | +13.82 boxes |
| 6×6 | 100% | 0% | 0% | +22.76 boxes |

**Minimax vs Alpha-Beta** (decision time at fixed depth, 4×4 board)

| Depth | Minimax | Alpha-Beta | Speed-up |
|---|---|---|---|
| 4 | 546 ms | 7 ms | ×78 |
| 5 | 11,346 ms | 70 ms | ×162 |
| 6 | 224,743 ms | 341 ms | ×659 |

Alpha-Beta explores 80–91% fewer nodes than Minimax on a 4×4 board. Within the same 500 ms budget, it searches
3 levels deeper (depth 8 against 5 on 3×3, depth 6 against 3 on 4×4).

**MCTS vs adversarial search** (equal time budget, 30 games)

| Board | Opponent | MCTS wins / losses / draws |
|---|---|---|
| 3×3 (1000 ms per move) | Alpha-Beta, depth 8 | 0 / 15 / 15 |
| 4×4 (500 ms per move) | Alpha-Beta, depth 5 | 3 / 27 / 0 |

With random playouts, MCTS is clearly weaker than Alpha-Beta in this game.

**Expert agent vs Alpha-Beta** (10 games per board, 1 s per move)

| Board | Expert wins | Average score difference |
|---|---|---|
| 3×3 | 50% | +1.0 boxes |
| 4×4 | **100%** | +5.0 boxes |
| 5×5 | 50% | −2.0 boxes |
| 6×6 | **100%** | +24.0 boxes |
| 7×7 | 50% | +6.0 boxes |

On odd square boards (5×5, 7×7), the 50% results come from the parity of long chains at the end of the game, which
favours one player depending on who opens them. Handling it would need the *double-cross* technique, which we did not
implement.

## Running the project

Requirements: Java 17 and Maven 3.8+.

```bash
mvn clean compile
mvn test                                  # run the test suite

# Play: text interface or Swing GUI (run from your IDE)
#   DotsBoxes.DotsBoxesGame
#   DotsBoxes.ui.DotsBoxesSwingUI

# Experiments
mvn compile exec:java -Dexec.mainClass="DotsBoxes.Comparaison" -Dexec.args="4 4 100 glouton random"
mvn compile exec:java -Dexec.mainClass="DotsBoxes.ComparaisonMinimaxAlphaBeta"
mvn compile exec:java -Dexec.mainClass="DotsBoxes.ComparaisonMcts"
mvn compile exec:java -Dexec.mainClass="DotsBoxes.ComparaisonExpert"
```

## Project structure

```
src/main/java/DotsBoxes/
├── board/        Board state and actions (provided)
├── referee/      Game rules and penalties (provided)
├── player/
│   ├── automate/ Random and Greedy strategies
│   └── ai/       Minimax, Alpha-Beta, MCTS and Expert strategies
├── observers/    Node counting and pruning statistics
├── ui/           Swing interface (provided)
└── Comparaison*.java   Experiment scripts
src/test/java/    Unit tests
Rapport_SAI.pdf   Project report (in French)
```

The game engine, the interfaces and part of the tests were provided by the course teaching team. The agents, the
experiment scripts, the additional tests and the report are our work.

## Authors

Jeremy Rakotonirina and Eduardo Cobos Fernandez, Université Paris-Saclay
