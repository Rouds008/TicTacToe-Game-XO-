# TicTacToe (XO)

**Play online:** https://rouds008.github.io/TicTacToe-Game/

A simple Tic-Tac-Toe (XO) game for the browser, built with plain **HTML, CSS and JavaScript**. No frameworks, no libraries, no installation needed.

Play against the computer or challenge a friend on the same device.

## Features

- **Two game modes**
  - **1 Player:** you play as **X** against the computer (**O**).
  - **2 Player:** two people take turns on the same screen.
- **Winning line:** a line is drawn across the three winning cells. It is blue when X wins and green when O wins.
- **Scoreboard:** keeps track of X wins, O wins and draws across rounds.
- **Restart button** to start a new round without losing the score.
- **Simple computer opponent:**
  1. Wins if it can complete a line.
  2. Blocks your winning move.
  3. Takes the center if it is free.
  4. Otherwise plays a random free cell.
- **Responsive, modern dark design** with hover effects and colored X and O.
- **Custom favicon** (the XO logo) shown in the browser tab.

## Project Structure

```
TicTacToe-Game/
├── index.html      # Main menu (choose 1 Player or 2 Player)
├── 1player.html    # Player vs Computer
├── 2player.html    # Player vs Player
└── README.md
```

## How to Run

1. Download or clone the repository:
   ```bash
   git clone https://github.com/Rouds008/TicTacToe-Game.git
   ```
2. Open `index.html` in any modern browser (Chrome, Edge, Firefox, Brave...).
3. Choose a game mode and play.

You can also run it with the **Live Server** extension in VS Code.

## How to Play

1. Click a cell to place your mark.
2. The first player to get three marks in a row (horizontal, vertical or diagonal) wins.
3. If all nine cells are filled and nobody wins, the round is a draw.
4. Press **Restart** to play again.

> Note: the score is stored in memory only, so it resets when the page is refreshed or when you go back to the menu.

## Technologies Used

- HTML5
- CSS3 (Grid, Flexbox, transitions)
- JavaScript (DOM manipulation, game logic)

## Possible Improvements

- Unbeatable computer using the Minimax algorithm
- Difficulty levels (easy / medium / hard)
- Save the score with `localStorage`
- Sound effects and win animations

## Author

Made as a Computer Science project by **your name**.
