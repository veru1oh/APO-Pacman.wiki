# 1. Selected Project Topic
The well-known game Pacman. The player controls Pacman, whose goal is to collect all the pellets scattered around the maze while avoiding roaming ghosts. If Pacman eats a power pellet, he can temporarily eat the ghosts for bonus points. The game ends either when all pellets are eaten (victory) or when the player loses all lives (defeat). Ghosts will get faster with each minute and a half, so if the player takes too long, it will be almost impossible to win the game. The pellets will generate randomly in each new game. 

The display will be used to render the game maze, including walls, pellets, Pacman, and ghosts. The layout will be simple pixel graphics resembling the classic arcade design. Pacman's current score and remaining lives will also be shown.

Controls will be handled via rotary encoders:
* One rotary encoder will control the movement direction of Pacman (up/down/left/right).
* An additional button press will be used to pause the game or start a new game.

LEDs will serve as game indicators:
* A row of LEDs may represent remaining lives.
* RGB LED will be used to indicate the state of the game: green for running, red for game over, blue when power-up is active.

Throughout the game, events will be logged to the terminal via stdout — e.g., when a pellet is collected, a ghost is encountered, or when a power-up is activated. This logging will help with debugging and provide insight into the game's internal state.

Before the game starts, a text-based menu will be shown on the graphical display and logged to the terminal. The player will be able to:
* Start a new game
* View the high score table
* Exit the game

Navigation through the menu will be done using the rotary encoders:
* One rotary encoder will move between menu options (up/down).
* A button press (on the encoder or separate button) will confirm the selection.

After the game ends, if the player achieves a high score, they will be prompted to enter their name for the high score table. Name input will also be handled via the rotary encoders:
* One rotary encoder will scroll through characters (A–Z, 0–9, blank).
* Button press will confirm the current character and move to the next position.
* After entering the name, the new record will be saved.

The high score table (top 5 scores) will be displayed as a simple text table on the graphical display and logged to the terminal.

# 2. Peripherals used
* Graphical display
* Rotary knobs for movement, pressing these knobs will pause or restart the game
* LED row
* RGB LED

# 3. Hardware used
MicroZed_APO board
![image](https://github.com/user-attachments/assets/6cb30103-6131-4dd0-acfb-5f502d133719)



# 4. Team
* Veronica Marie Ohrazdová
* Duc Minh Nguyen

