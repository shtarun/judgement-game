# Judgement — Card Game Scorer

A sleek score tracker for the classic **Judgement** (aka Oh Hell) card game. Single HTML file, no build step, works in any browser.

## Screenshots

### Player Setup
![Setup Screen](screenshots/setup.png)

### Gameplay
![Gameplay Screen](screenshots/gameplay.png)

## Features

- **3–8 player scoring** on a full-width poker table — players are seated around the felt, with each player's bid entered on the table in front of them
- **Adaptive round count** — hand size and number of rounds are derived from the player count; leftover cards are discarded so everyone gets the same number of cards
- **Two game modes** — Normal and Extended
- **No Trump option** — every 5th round has no trump suit
- **Trump suit rotation** with visual playing card display (♠ → ♦ → ♣ → ♥)
- **Bid tracking** — match your bid exactly for `bid + 10` points, miss and score zero
- **Turn order** — the table shows who bids first and who starts play each round (see below)
- **Persistent player stats** — win/loss records saved to `stats.txt` across games
- **Round history** table with per-round breakdowns
- **Undo** last round if you make a mistake
- **In-game rules** — collapsible "How to Play" guide on the setup screen

## Quick Start

```bash
git clone https://github.com/shtarun/judgement-game.git
cd judgement-game
./run.sh          # starts local server + opens browser
./run.sh --fresh  # clears all player history first
```

## How to Play

1. Enter player names and choose your game mode
2. Optionally enable **No Trump rounds**
3. Hit **Start Game**
4. Each round: type each player's bid into the box in front of them on the felt
5. Hover a player's icon (seated around the table) to mark them ✓ made or ✗ missed, then Submit
6. Winner is announced after all rounds are complete

## Turn Order

Each round the table shows **who calls their bid first** (📣) and **who starts the play** (▶, the highest bidder).

- **Round 1:** the first caller is picked **at random** when the game starts.
- **Every round after:** the player who made the **highest bid in the previous round** calls first.
- **Ties** are broken in this order: highest bid in the **round before that**, then whoever **started the previous round**. The same rule decides who starts the play when two players share the highest bid.

Full rules are also available in-game — click **"How to Play"** on the setup screen.

## Players, Cards & Rounds

The deck has **52 cards** and every player is dealt the **same number of cards** each round. The biggest hand size that allows this is `floor(52 / players)`; any leftover cards are **discarded** for that round. The number of rounds follows from this starting hand size.

| Players | Cards / hand | Discarded at max hand | Normal rounds | Extended rounds |
|---------|--------------|-----------------------|---------------|-----------------|
| 3 | 17 | 1 | 17 | 34 |
| 4 | 13 | 0 | 13 | 26 |
| 5 | 10 | 2 | 10 | 20 |
| 6 | 8 | 4 | 8 | 16 |
| 7 | 7 | 3 | 7 | 14 |
| 8 | 6 | 4 | 6 | 12 |

## Game Modes

| Mode | Rounds | Cards per round |
|------|--------|-----------------|
| **Normal** | max hand size | max → 1 (descending) |
| **Extended** | 2 × max hand size | max → 1 → max (descend then ascend) |

### No Trump Option

When enabled, every **5th round** (rounds 5, 10, 15, 20, 25) is played with no trump suit. The trump rotation pauses during No Trump rounds and resumes where it left off:

```
Round 1: ♠ Spades
Round 2: ♦ Diamonds
Round 3: ♣ Clubs
Round 4: ♥ Hearts
Round 5: ⊘ No Trump     ← rotation pauses
Round 6: ♠ Spades       ← rotation resumes
```

## Scoring

- Match your bid exactly → **bid + 10** points
- Miss your bid → **0** points
- Highest total score after all rounds wins

## Player Stats

Win/loss records are saved to `stats.txt` and persist across games. Stats are shown per player on the setup screen, broken down by game mode (Normal / Extended / Total).

## License

MIT
