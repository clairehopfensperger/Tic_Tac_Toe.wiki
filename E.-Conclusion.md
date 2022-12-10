We are super satisfied with how our Tic-Tac-Toe game turned out. It was a huge learning experience to have to create a completely open-ended project of this scale and dedicate our time to it.
<br><br>
In this report we explained what Tic-Tac-Toe is and how we designed our game, and we showed demonstrations and images of our results.

To present our game logic, AI, and working FSM we used the VGA output on the FPGA board. Each move redraws the grid and our AI gives a move to set to an empty register and the VGA shows that by redrawing the screen everytime our FSM gets valid moves. We also used seven segment displays to show which players turn it is and which player has won the game. Another useful debugging feature we added was that we had two lights for every register and they displayed the value that the register was holding (00 or off for empty, 01 for player1 and 10 for player2).

### Citations:
- vga_adapter.v and other VGA modules came from Sonny Grooms who initially got them from Obed Amaning-Yeboah.
- Tic-Tac-Toe priority list came from [this stackoverflow question](https://stackoverflow.com/questions/125557/what-algorithm-for-a-tic-tac-toe-game-can-i-use-to-determine-the-best-move-for)

 