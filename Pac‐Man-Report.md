<html>
<body>
<!--StartFragment--><h2 dir="ltr">Pac-Man on the DE1-SoC FPGA</h2>
<p dir="ltr"><strong>Author:</strong> Michael Scott  <strong>Course:</strong> ECE 287  <strong>Date:</strong> December 2026</p>
<h3 dir="ltr">Summary</h3>
<p dir="ltr">This project is a complete Pac-Man game built entirely in hardware. It is written in Verilog and runs on the FPGA of a Terasic DE1-SoC board. There is no processor and no software. The game shows on a monitor through the VGA port, and the board's buttons, switches, displays and LEDs act as the controls and scoreboard.</p>
<h3 dir="ltr">What it does</h3>
<ul dir="ltr">
<li>Draws a 28 x 30 tile maze with 276 pellets on a 640x480, 60 Hz VGA screen.</li>
<li>Has Pac-Man and two ghosts. The red ghost mostly chases Pac-Man and the cyan ghost mostly wanders.</li>
<li>Gives the player 3 lives. Touching a ghost costs one life.</li>
<li>Shows the score on HEX3 to HEX0, and the lives on HEX4 with an "L" on HEX5. One LED per life also lights.</li>
<li>Ends with green walls on a win and red walls on game over.</li>
</ul>
<h3 dir="ltr">Controls</h3>
<div dir="ltr">
Control | Action


KEY0 / KEY1 / KEY2 / KEY3 | Up / left / down / right

SW9 | Power: up is on, down blanks the screen and displays and freezes the game

SW8 | Reset: flip it either way to restart

<html>
<body>
<!--StartFragment--><h3 dir="ltr">How it works</h3>
<p dir="ltr">The design is split into small modules joined by one top-level file.</p>
<div dir="ltr">
Module | Job


pacman_top | Connects everything. Handles the power and reset switches.

vga_controller | Makes the video timing and sends one "frame tick" per frame (60 per second).

input_handler | Cleans up the button presses and remembers the last direction.

game_logic | The rules: a state machine, movement, ghosts, pellets, score and lives.

renderer | Picks the color of every pixel from the current game state.

score_display, hex7seg | Turn the score and lives into 7-segment digits.
<img width="188" height="408" alt="20261211_104025" src="https://github.com/user-attachments/assets/e72d7111-f23d-4403-b1f3-c256b5b4cd2f" />
<img width="188" height="408" alt="20261211_104032" src="https://github.com/user-attachments/assets/fcd1cb6c-48e9-4127-af30-1257bf28e04f" />

maze_data.vh | The maze,stored as constants.
<img width="188" height="408" alt="20261211_104016" src="https://github.com/user-attachments/assets/9658c9da-78d9-4582-ab3b-a23b4102118d" />
</div><!--EndFragment-->
</body>
</html>
</div>
<p dir="ltr"><strong>The key idea:</strong> the video controller counts across the screen and tells the renderer which pixel it is on. Once per frame it also tells the game logic to take one step. The renderer then paints whatever the game logic says.</p>
<h3 dir="ltr">Design choices</h3>
<ul dir="ltr">
<li><strong>One clock.</strong> Everything runs on the 50 MHz clock. The 25 MHz pixel clock is just an enable signal.</li>
<li><strong>One mover per frame.</strong> Pac-Man and each ghost move on different frames. This means a collision is simply "same tile".</li>
<li><strong>No image files.</strong> Walls, Pac-Man and ghosts are drawn with simple pixel math.</li>
<li><strong>Debounced inputs.</strong> Buttons are synchronized and must hold for 5 ms. Any change of SW8 starts a 10 ms reset.</li>
</ul>
<h3 dir="ltr">Testing</h3>
<ul dir="ltr">
<li><strong>On the board:</strong> the finished game runs on the DE1-SoC with a VGA monitor, and photos and a video were taken.</li>
<li><strong>Maze check:</strong> a script confirms every open tile is reachable. The maze has 276 pellets and no dead ends.</li>
<li><strong>Rules model:</strong> a Python copy of the game rules ate all 276 pellets and scored 2760. In 40 random-play runs, nothing entered a wall, and every game ended after exactly 3 deaths.</li>
<li><strong>Testbenches:</strong> two ModelSim testbenches are included. [Add results here once you have run them.]</li>
</ul>
<h3 dir="ltr">Limitations and next steps</h3>
<ul dir="ltr">
<li>There are no power pellets, so ghosts cannot be eaten.</li>
<li>Ghost chasing is simple and can circle around walls.</li>
<li>Characters move a whole tile at a time.</li>
<li>There is no on-screen text and no sound.</li></ul><!--EndFragment-->
</body>
</html>

https://github.com/user-attachments/assets/ab2c6c34-2edf-419c-9a74-604f15f40da7

