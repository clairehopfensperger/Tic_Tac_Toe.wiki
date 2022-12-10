## Objective
Our goal was to make a Tic-Tac-Toe game with different multiplayer capabilities: Player1 VS. Player2 and Player1 VS. AI with two difficulty levels.
<br><br>

## Approach to Creating Our Game

### Problems we needed to solve:
- Checking validity of moves (if box is already full)
- Addressing wins or ties
- Placing markers for moves
- Actually creating the graphics
- Creating AI with different modes

### Steps we took to develop our game:
1. <u>Figure out VGA:</u> We needed to first make or get a VGA module then learn how to use it. Figuring out how to make our design and update the screen with the VGA took the majority of the time we spent on this project. We initially made a display module that held our finite state machine that drew the empty Tic-Tac-Toe grid and instantiated the VGA module.
2. <u>Create game logic:</u> In the top level module, we made the finite state machine that would run the whole Tic-Tac-Toe game and hold all of the game logic.
3. <u>Connect VGA module to top level module:</u> We struggled with figuring out how to update the screen whenever a player moved, so ultimately we moved the display finite state machine into the top level module finite state machine so we could draw the initial empty grid then draw blocks on top of the empty grid whenever a player made a valid move.
4. <u>Test Player1 VS. Player2 mode:</u> Once we got our Player1 VS. Player2 mode implemented, we tested it repetitively to ensure it worked and we worked out any issues that arose. We ran into a problem where two of our grids couldn't be recolored yet their registers held the player value, and to fix this problem we had to find and fix several small typos. 
5. <u>Create AI:</u> After our Player1 VS. Player2 mode worked well, we moved on to creating our AI so we could play against "the computer." For easy mode, we made it so the AI placed in the first open grid space. For hard mode, we looked up a Tic-Tac-Toe priority move list and hardcoded as many cases for each of the priority moves that we could think of. While we tried to account for every move case so the AI was unbeatable, human error on our part could allow the user to beat the AI if we missed certain cases.
6. <u>Debug:</u> What's a good project without problems to be solved?
7. <u>Aesthetics:</u> When we completed the functionality of Tic-Tac-Toe, we decided to add some features that bettered the aesthetics of our game. We utilized the seven segment displays to show which player's turn it is and who wins. We also decided to show who wins on the screen by turning the whole screen the color of the winning player.
<br>

## Included Features:
- Player VS. Player setting
- Player VS. Easy AI setting
- Player VS. Hard AI setting
- Display on seven segment display of whose turn/who wins
- VGA display of grid, player moves, victory screen
- Grid register values shown on LEDs (used for debugging, kept for usefulness)
