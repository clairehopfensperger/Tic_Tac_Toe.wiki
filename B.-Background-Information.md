## What is Tic-Tac-Toe?
Tic-Tac-Toe is a two-player logic game where each player tries to get three of their shape/color in a row while blocking the other player from getting three in a row. Tic-Tac-Toe consists of a 3x3 grid, and a player can get three in a row either horizontally, vertically, or diagonally. 
<br><br>
For our project, we created a Tic-Tac-Toe game following this same game logic. Something that helped us imitate this game logic was our knowledge of and experience playing Tic-Tac-Toe along with our experience creating other games with similar logic. Sam created a Connect Four game that has very similar logic but with a slightly larger grid.
<br>

## Combinational Logic
Combinational logic is a type of digital logic implemented with boolean expressions and logic gates. Combinational logic depends on the current inputs only rather than sequential logic which depends on the current inputs and the history of the inputs.
<br>

## Finite State Machine (FSM)
A finite state machine is a machine that has multiple states and allows for transitions between the states, enabling sequential logic. States can execute different actions and transitions between states can be based on conditions.
<br><br>
FSMs were integral to our game design. Our whole game was based on one huge FSM that followed the game process and each step that occurred.
<br>

## VGA
In order to display visuals on the monitor, we needed to use a VGA module that allowed us to design what we wanted to display. We got our VGA module from <b>Sonny Grooms</b> who initially got it from <b>Obed Amaning-Yeboah</b>, and this module allowed us to pick the specific x and y coordinates and color of each pixel we wanted to draw. For our project, we tried to keep the design simplistic, and we created 10 rectangles, one for the background and nine smaller ones for each of the Tic-Tac-Toe grids. We created a process to make rectangles with an FSM that cycled through the x and y coordinates and drew the pixels until each rectangle of the specific sizes we wanted to create was completed.
<br>

## AI
Since creating actual AI would be very difficult and time consuming, we decided it would be easier to hard-code all the cases we needed for our Tic-Tac-Toe AI. We created an easy and hard mode. The easy mode just places in the first open grid square that is available, and the hard mode goes through [Tic-Tac-Toe move priority](https://stackoverflow.com/questions/125557/what-algorithm-for-a-tic-tac-toe-game-can-i-use-to-determine-the-best-move-for) to decide how to best defend/win against the user. Because there are so many cases that can be played in Tic-Tac-Toe, we accidentally missed hard-coding a certain situation, so we know the hard AI is beatable, but it is difficult to do so.