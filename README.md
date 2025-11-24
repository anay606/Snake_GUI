🐍 Java Swing Snake Game
Classic Game: A traditional Snake Game implemented in Java Swing.

Source File: The game logic is contained in SnakeGame.java.

✨ Key Features
Core Gameplay: Control the snake to consume food and increase in length.

Collision Detection: Ends the game if the snake hits the boundaries or its own body.

Scoring: Tracks the number of food items eaten.

GUI: Built using standard Java AWT/Swing components (JFrame, JPanel, Timer).

🚀 Getting Started
Prerequisite: Ensure the Java Development Kit (JDK) is installed.

Compilation: Compile the source file using:

Bash

javac SnakeGame.java
Execution: Run the compiled class file:

Bash

java SnakeGame
🕹️ How to Play
Controls: Use the Arrow Keys (Up, Down, Left, Right) to steer the snake's head.

Objective: Direct the red snake head to the green food square.

Growth: Eating food increases the snake's length and your score.

Game Over: The game stops if the snake collides with the blue borders or any part of its black body.

⚙️ Core Parameters
WIDTH and HEIGHT: Defines the game window size (600x400 pixels).

UNIT_SIZE: Defines the size of each tile (10 pixels).

DELAY: Controls the snake's speed (50 milliseconds). Lower value = faster speed.

💻 Code Structure
SnakeGame class extends JPanel and implements ActionListener (for game loop) and KeyListener (for controls).

startGame(): Initializes the game and starts the Timer.

move(): Updates the snake's position for each game tick.

checkCollisions(): Determines if the snake has hit a wall or itself.

keyPressed(): Handles user input via arrow keys to set the snake's direction.

🤝 Contributing
Feel free to fork the project and submit pull requests for bug fixes or enhancements.
