## Finite State Diagram:
This FSM controls the whole game, following the simplified process of: <u>player 1 move</u> -> <u>check validity</u> -> <u>update board</u> -> <u>check outcome</u> -> <u>player 2 move</u> -> <u>check validity</u> -> <u>update board</u> -> <u>check outcome</u> -> repeat until a player wins or they tie
<p align = "center">
<img src = "https://github.com/clairehopfensperger/Tic_Tac_Toe/blob/main/Media/IMG_0570.jpg" width = 500>
</p>

### State Descriptions:

<br>

### Other Notes:
- This diagram was made before we implemented the FSM in our program so some of the state names may be slightly altered
- The "start" variable to move from the START state to the P1 state doesn't exist in our implemented FSM
- **`[DRAW BOARD]`**: ~70 states necessary to draw our empty grid, did not want to draw all of those on the diagram
- **`[REDRAW]`**: ~63 states necessary to redraw the 9 separate grid boxes depending on which box people play in
- **`[DISPLAY OUTCOME]`**: ~7 states necessary to draw final outcome screen of the whole screen being one color
<br>

## Game Functionality:
### [Video Explaining Game Functionality](https://youtu.be/mofNEIdlK9Q)
### Grid:
<p align = "center">
<img src = "https://github.com/clairehopfensperger/Tic_Tac_Toe/blob/main/Media/IMG_6944.jpg" width = 400>
</p><br>

### Diagram of controls:
<p align = "center">
<img src = "https://github.com/clairehopfensperger/Tic_Tac_Toe/blob/main/Media/IMG_6930.JPG" height = 600>
</p><br>
<br>

## <i>Tic_Tac_Toe.v</i>
This is our top module that controls our entire game. It holds the FSM depicted above and handles user input for moves and AI enable and AI mode, output to seven segment and VGA, and instantiations of other modules. Our design consists of nine registers, one for each grid square, that held a value, '00' for empty, '01' for player 1, and '10' for player 2. Each time a user tries to make a move, their move is checked for validity, and their move is valid if the square they want to move to is empty ('00'). Then, the user's corresponding value is placed in that specific grid register, the screen is updated with the user's corresponding color (green for player 1 and pink for player 2) in the chosen grid square, and the outcome of the game is checked. The possible outcomes are "in progress," "player 1 win," "player 1 lose," and "tie." The game moves on to the other player if the outcome is "in progress," or if the outcome is any of the either three, then the screen changes to show who won (green for player 1, pink for player 2, or white for tie). 
<br><br>
<br>

## <i>AI_decide.v</i>
This module is all of our hard-coded cases that determine what move the AI choses based on how the user has moved. The inputs are the mode selected by the user and the values held in the nine grid registers. The output is what grid square the AI decides to place in. If easy mode is selected, the AI choses to first open grid square there is and returns that value. If hard mode is selected, the AI follows the [move priority list](https://stackoverflow.com/questions/125557/what-algorithm-for-a-tic-tac-toe-game-can-i-use-to-determine-the-best-move-for) shown below and goes through the cases we hard-coded to determine the best move to make and returns the value of the grid the AI choses to place in.
<br><br>

### Move Priority:
1. Next win
2. Block opponent win
3. Fork (has 2 corners, opposite two corners are empty, place in center)
4. Block opponent fork (opponent has 2 corners, opposite two corners are empty, place in center)
5. Play center
6. Play opposite corner (opponent has corner, place opposite)
7. Empty corner
8. Empty side
<br>

## <i>four_val_display.v</i>

<br>

## <i>seven_segment.v</i>

<br>

## <i>vga_adapter.v</i>

<br>
<br>

Our design consists of 9 registers, each storing values that tell which player is in each register. Initially our FSM waits to receive a valid input that could be used as a move. The validity of this move is based on if the value in the register is 00. If that value is 00 then that register’s value is changed depending on which player is trying to place a move there (01 for player1 and 10 for player2).  After a move is placed successfully the FSM then goes on to redraw the grid with the new register location colored in to which value is stored in it. After the grid is redrawn, the FSM then checks to see if the game is still in progress or if one of the players have won. If a player has won, the screen is redrawn to display the winning color (Green for player1, pink for player 2,
and white for a tie). The top level module has two extra inputs. One for selecting a gamemode (PVP or PVCOMPUTER) and the other for selecting the difficulty of the computer. Once the mode is selected the FSM will go through the branch that gets a valid move from the AI module that is instantiated in our top level module. 
