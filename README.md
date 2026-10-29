# Data Center Fighters

A browser-based Street Fighter II style arcade fighting game built with HTML5 Canvas and vanilla JavaScript. Playable characters are **Lisa Su** (AMD) vs **Jensen Huang** (NVIDIA), battling in an AI data center with a cheering crowd of tech CEO spectators.

![AI Fighters Screenshot](screenshot.png)

## How to Run

Serve the directory with any static HTTP server:

```bash
npx http-server . -p 8080
```

Then open [http://localhost:8080](http://localhost:8080) in your browser.

Or simply open `index.html` directly in a browser (the spritesheet must be in the same directory).

## Files

| File | Description |
|------|-------------|
| `index.html` | Complete game — HTML, CSS, and JavaScript bundled into one file |
| `spritesheet.webp` | All character and background sprites in a single compressed sheet |

## Game Modes

| Mode | Description |
|------|-------------|
| **Demo** | CPU vs CPU auto-play on startup (SF2-style attract screen). Press **Enter** to exit. |
| **1 Player** | Human (Player 1) vs CPU opponent. |
| **2 Players** | Human vs Human on a shared keyboard. |

Press **Enter** or **Space** on the title screen to open mode select. Use **W/S** or **Arrow Up/Down** to choose a mode and **Enter** to confirm.

## Controls

### Player 1 (Lisa Su)

| Action | Key |
|--------|-----|
| Move Up | W |
| Move Left | A |
| Move Down / Crouch | S |
| Move Right | D |
| Punch | F |
| Kick | G |
| Special Move | H |

### Player 2 (Jensen Huang)

| Action | Key |
|--------|-----|
| Move Up | Arrow Up |
| Move Left | Arrow Left |
| Move Down / Crouch | Arrow Down |
| Move Right | Arrow Right |
| Punch | Numpad 1 |
| Kick | Numpad 2 |
| Special Move | Numpad 3 |

### Menu Controls

| Action | Key |
|--------|-----|
| Navigate menu | W / S or Arrow Up / Down |
| Confirm | Enter or Space |
| Back to title | Escape |

## Game Rules

- **Best of 3 rounds** — first to win 2 rounds takes the match.
- **Round timer** — 99 seconds per round. If time runs out, the fighter with more health wins.
- **Attacks** — Punch (8 dmg), Kick (12 dmg), Special / Fireball (20 dmg, has cooldown).
- **Blocking** — reduces incoming damage by 75%.
