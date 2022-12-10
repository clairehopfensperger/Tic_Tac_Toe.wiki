## Finite State Diagram:
This FSM controls the whole game, following the simplified process of: <u>player 1 move</u> -> <u>check validity</u> -> <u>update board</u> -> <u>check outcome</u> -> <u>player 2 move</u> -> <u>check validity</u> -> <u>update board</u> -> <u>check outcome</u> -> repeat until a player wins or they tie
<p align = "center">
<img src = "https://github.com/clairehopfensperger/Tic_Tac_Toe/blob/main/Media/IMG_0570.jpg" width = 500>
</p>

### State Descriptions:
- **`INIT`**: FSM goes to this state on reset. It sets the initial values necessary to start the game such as setting the grid register values to empty ('00') and the color of the grid squares to default. This state goes to all the draw board states which draw the initial empty board which then go to **`START`**.
- **`START`**: This state initializes more variables necessary to the FSM. This state goes to **`P1`**.
- **`P1`**: This state sets the user value to player1 ('01') then goes to **`GET_MOVE_P1`**.
- **`GET_MOVE_P1`**: This state sets p1_move to whichever grid value the player attempts to place in, then it goes to **`CHECK_VALIDITY`**.
- **`P2`**: If AI enable is 0, this state sets the user value to player2 ('10') then goes to **`GET_MOVE_P2`**. If AI enable is 1, this state sets the user value to player2 ('10') then goes to **`GET_MOVE_AI`**.
- **`GET_MOVE_P2`**: This state sets p2_move to whichever grid value the player attempts to place in, then it goes to **`CHECK_VALIDITY`**.
- **`GET_MOVE_AI`**: This state sets p2_move to whichever grid value the AI module decides to attempt to place in, then it goes to **`CHECK_VALIDITY`**.
- **`CHECK_VALIDITY`**: This state checks if the user's attempted grid value (p1_move or p2_move) that they want to place in is empty. If it is empty, then this state goes to **`UPDATE_GRID`**. If it is not empty, then depending on user value, it goes to **`GET_MOVE_P1`** if user is player1 and AI enable is 0, **`GET_MOVE_P2`** is user is player2 and AI enable is 0, or **`GET_MOVE_AI`** if user is player2 and AI enable is 1.
- **`UPDATE_GRID`**: This state sets the value of the attempted grid register as the player who moved there ('01' for player 1, '10' for player 2), then it goes to **`UPDATE_BOARD`**.
- **`UPDATE_BOARD`**: Based on what p1_move or p2_move hold and which user's turn it is, this module goes to the specific grid square redraw state which redraws the specified grid square with the user's color, then those states go to **`CHECK_OUTCOME`**.
- **`CHECK_OUTCOME`**: This state checks if a player won, if it's a tie, or if the game is still in progress. If the game is still in progress, then the next state is either **`P1`** if the current user is player2, or **`P2`** if the current user is player1. If the game is not in progress, then this state goes to **`END`**.
- **`END`**: This state goes to the display outcome states that display one color on the whole screen matching who won (green for player 1, pink for player 2, or white for a tie) then repeatedly cycles through the display end state until the game is reset.
<br>

### Other Notes:
- This diagram was made before we implemented the FSM in our program so some of the state names may be slightly altered
- The "start" variable to move from the START state to the P1 state doesn't exist in our implemented FSM
- The end and display outcome states are flipped in our actual implementation, they are described correctly in the descriptions above
- **`[DRAW BOARD]`**: ~70 states necessary to draw our empty grid, did not want to write all of those on the diagram
- **`[REDRAW]`**: ~63 states necessary to redraw the 9 separate grid boxes depending on which box people play in (green for player 1, pink for player 2)
- **`[DISPLAY OUTCOME]`**: ~7 states necessary to draw final outcome screen of the whole screen being one color depending on who the winner is (green for player 1, pink for player 2, or white for a tie)
<br>

## Game Functionality:
### [Video Explaining Game Functionality](https://youtu.be/mofNEIdlK9Q)
### Grid:
<p align = "center">
<img src = "https://github.com/clairehopfensperger/Tic_Tac_Toe/blob/main/Media/IMG_6944.jpg" width = 400>
</p>
<br>

### Diagram of controls:
<p align = "center">
<img src = "https://github.com/clairehopfensperger/Tic_Tac_Toe/blob/main/Media/IMG_6930.JPG" height = 600>
</p>
<br><br>

## <i>Tic_Tac_Toe.v</i>
This is our top level module that controls our entire game. It holds the FSM depicted above and handles user input for moves and AI enable and AI mode, output to seven segment and VGA, and instantiations of other modules. Our design consists of nine registers, one for each grid square, that held a value, '00' for empty, '01' for player 1, and '10' for player 2. Each time a user tries to make a move, their move is checked for validity, and their move is valid if the square they want to move to is empty ('00'). Then, the user's corresponding value is placed in that specific grid register, the screen is updated with the user's corresponding color (green for player 1 and pink for player 2) in the chosen grid square, and the outcome of the game is checked. The possible outcomes are "in progress," "player 1 win," "player 1 lose," and "tie." The game moves on to the other player if the outcome is "in progress," or if the outcome is any of the either three, then the screen changes to show who won (green for player 1, pink for player 2, or white for tie). On reset, the game clears all the user inputs and the VGA output, redraws the initial empty grid, and restarts the game to player 1's turn.
<br><br>

## <i>AI_decide.v</i>
This module is all of our hard-coded cases that determine what move the AI choses based on how the user has moved. The inputs are the mode selected by the user and the values held in the nine grid registers. The output is what grid square the AI decides to place in. If easy mode is selected, the AI choses to first open grid square there is and returns that value. If hard mode is selected, the AI follows the [move priority list](https://stackoverflow.com/questions/125557/what-algorithm-for-a-tic-tac-toe-game-can-i-use-to-determine-the-best-move-for) shown below and goes through the cases we hard-coded to determine the best move to make and returns the value of the grid the AI choses to place in.
<br><br>

#### Move Priority:
1. Next win
2. Block opponent win
3. Fork (has 2 corners, opposite two corners are empty, place in center)
4. Block opponent fork (opponent has 2 corners, opposite two corners are empty, place in center)
5. Play center
6. Play opposite corner (opponent has corner, place opposite)
7. Empty corner
8. Empty side
<br><br>

## <i>four_val_display.v</i>
This module instantiates the seven_segment module four times, one for each of the four displays we used, and decides what input value we want to display on the seven segment modules. We purposefully made the "thousands place" and "hundreds place" blank so we could make our display look more clean. The "tens place" or "most significant bit" always shows 'P' for player, and the "ones place" or "least significant bit" shows the current player value (1 for player 1, 2 for player 2) or who wins (1 for player 1, 2 for player 2, or 0 for tie).
<br>

### Seven Segment Displays:
#### <u>Player 1 on seven segment:</u>
Displays turn and win
<p align = "center">
<img src = "https://github.com/clairehopfensperger/Tic_Tac_Toe/blob/main/Media/IMG_6931.jpg" width = 500>
</p><br>

#### <u>Player 2 on seven segment:</u>
Displays turn and win
<p align = "center">
<img src = "https://github.com/clairehopfensperger/Tic_Tac_Toe/blob/main/Media/IMG_6932.jpg" width = 500>
</p><br>

#### <u>Tie on seven segment:</u>
<p align = "center">
<img src = "https://github.com/clairehopfensperger/Tic_Tac_Toe/blob/main/Media/IMG_6943.jpg" width = 500>
</p><br>
<br>

## <i>seven_segment.v</i>
This module converts input values to the necessary binary strings to display the values on the seven segment displays. Since the seven segment displays are active low, to turn on specific segments, we have to send a 0 there while we send a 1 to the segments we don't want to turn on.
<br><br>

## <i>vga_adapter.v</i>
This module works by taking in x, y, color, and plot values, and it outputs the necessary values to display colors on the monitor. The x and y values are the specific coordinates in the 320x240 display where the VGA is to draw something, the color value is a three bit value that represents one of eight possible colors, and the plot value is whether or not to actually draw the color at that location. We always kept plot at 1'b1 because we always wanted to draw our colors at the specified locations.
<br><br>
<b><u>We got this module along with the VGA modules instantiated in this one from Sonny Grooms who initially got it from Obed Amaning-Yeboah.</u></b>
