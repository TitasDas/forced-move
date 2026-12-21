# Forced Move

![Forced Move title art: a chalkboard with a nested tic-tac-toe grid](public/intro.jpg)

Forced Move is tic-tac-toe where every move you make limits where your opponent can play next. You can play it in the browser against the computer or with a friend.

**[Play it now](https://forced-move.onrender.com/)**. The first load can be slow if the server has been idle.

![The start screen with the play buttons and the two board types](docs/screenshots/start-screen.jpg)

## How to play

There are two board types. You pick one on the start screen, and the Rules button shows the rules for both.

### Ultimate Tic-Tac-Toe

The board is nine small tic-tac-toe boards arranged in a 3 by 3 grid.

1. Mark a cell in a small board. The position of that cell sends your opponent to the matching small board. If you play a top-left cell, they must play in the top-left board.
2. If that board is full or already won, they can play in any open board instead.
3. Win a small board to claim its square on the big grid. Three claimed squares in a row win the game.

![An Ultimate game in progress with the top-left board outlined](docs/screenshots/ultimate-forced-board.jpg)

In this game the computer has just sent X to the top-left board, which is outlined. O has already won the centre board.

### Adjacent Lock

This one is played on a single 3 by 3 board.

1. Place your mark.
2. Choose two empty squares that touch horizontally or vertically. Your opponent has to play in one of them.
3. When no two empty squares touch any more, you pick a single empty square instead.
4. Play continues until someone wins or the board has no empty squares.

![An Adjacent Lock game with two squares in the top row highlighted](docs/screenshots/adjacent-lock-forced-squares.jpg)

Here the computer played the top-left square and picked the two highlighted squares, so X has to play in one of them.

## Ways to play

- **Solo vs CPU:** Play against the computer at one of 5 difficulty levels.
- **With a friend:** Create a game and send your friend the link. They open it and join your game.
- **Display and sound:** There is a toggle for light or dark mode, and another for sound.

![A finished Ultimate game with the "Hurray! You won." message](docs/screenshots/ultimate-win.jpg)

The game is still in testing. You can give feedback by filing an issue or sending me an email.

## See it played

[![Forced Move: tic-tac-toe where your move limits your opponent's next one](assets/walkthrough-teaser.gif)](https://implantintelligence.com/p/forced-move#usage-demo)

[Watch the narrated walkthrough](https://implantintelligence.com/p/forced-move#usage-demo) with captions. It runs for about a minute and a half.

## A quick story

I first learned about this family of games while reading Ben Orlin’s *Math with Bad Drawings*, where he mentions mathematicians in Berkeley getting hooked on an “ultimate” Tic-Tac-Toe played across nested boards. Forced Move is my homage to that tale: a calm, mobile-friendly way to play the same idea with friends or the computer. ***What's fascinating about this is how simple rules quietly force deep strategy.***

## Run it locally

You need Node.js and npm.

1. Clone the repository and go into it.

   ```
   git clone https://github.com/TitasDas/forced-move.git
   cd forced-move
   ```

2. Install the dependencies.

   ```
   npm install
   ```

3. Start the game. This runs the web page and the game server together.

   ```
   npm run dev
   ```

4. Open http://localhost:5173 in your browser.

To run the built version instead, build it and start the server. Then open http://localhost:8788.

```
npm run build
PORT=8788 npm start
```

## For curious builders

- `devnotes/README.md` has the developer details. It covers the architecture and the backend, and it explains the multiplayer flow.
- `ui-ux-notes/README.md` has the UI/UX choices and ideas for future polish.
- `android/README.md` has the notes for the Android wrapper.

## Credits

Background music: "Lobby Time" by Kevin MacLeod (incompetech.com), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Full asset licensing details are in [ASSETS_LICENSE.md](ASSETS_LICENSE.md).
