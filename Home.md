Ular_yg_Mengular Wiki

Welcome to the Ular_yg_Mengular wiki! This documentation provides detailed insights into the project, including gameplay, features, architecture, troubleshooting, and future enhancements. Whether you're a player, developer, or contributor, this guide has you covered.

Table of Contents

🎮 Overview

📜 Gameplay Instructions

🛠️ Features

📂 File Structure

🧑‍💻 Development Guide

❓ Troubleshooting

🚀 Future Enhancements

🤝 Contributors

Overview 🎮

Project Name: Ular_yg_MengularDescription: A Python-based snake game with modular features and continuous evolution. Inspired by the classic snake game, this project introduces modern functionality like high scores, a real-time score panel, and pausing mechanics.

Gameplay Instructions 📜

Objective:

Control the snake to eat food and grow as long as possible without colliding with walls or itself.

Controls:

Arrow Keys: Move the snake.

Spacebar: Pause the game.

C: Resume the game after pausing.

Q: Quit the game from the high score screen.

Game Over:

The game ends when the snake hits a wall or itself. Your score is then recorded.

Features 🛠️

Core Gameplay

🐍 Classic snake mechanics with grid-based movement.

High Score Management

💾 Top 5 scores are saved in a JSON file (high_scores.json).

📊 High scores are displayed at the end of each game.

Real-Time Score Panel

🎨 Displays:

Current score.

Session high score.

Gameplay instructions.

Pause Functionality

⏸️ Players can pause the game with a semi-transparent overlay for a better experience.

Modular Design

🛠️ Code is organized into multiple files for better readability and easier troubleshooting.

File Structure 📂

Ular_yg_Mengular/
├── Troubleshoot_Drawing.py       # Handles drawing-related functionality.
├── Troubleshoot_GameLogic.py     # Contains game logic like movement and collisions.
├── Troubleshoot_HighScore.py     # Manages high scores.
├── Troubleshoot_Init.py          # Initialization tasks like window setup.
├── Troubleshoot_MainGameLoop.py  # Main game loop and event handling.
├── Ular_yang_Mengular.v1.0.py    # Initial version.
├── Ular_yang_Mengular.v1.1.py    # Enhanced version with high scores.
├── LICENSE                       # Project license (MIT).
├── README.md                     # Overview and setup instructions.

Development Guide 🧑‍💻

Prerequisites

Python 3.8 or higher.

pygame library.

Installation

Clone the repository:

git clone https://github.com/SaladinIART/Ular_yg_Mengular.git

Navigate to the project directory:

cd Ular_yg_Mengular

Install the required library:

pip install pygame

Running the Game 🚀

Run the game using the following command:

python Ular_yang_Mengular.v1.1.py

Troubleshooting ❓

Common Issues

High Score File Not Found:

Ensure the high_scores.json file exists in the project directory.

If not, the game will create it automatically.

Display Issues:

Check your screen resolution to ensure it supports the game's dimensions (1000x700).

Performance Lag:

Reduce the clock.tick() value in the main game loop to lower the frame rate.

Debugging

The project includes separate troubleshooting files for isolating issues:

Drawing Problems: Check Troubleshoot_Drawing.py.

Game Logic: Refer to Troubleshoot_GameLogic.py.

High Scores: Debug using Troubleshoot_HighScore.py.

Initialization Errors: Check Troubleshoot_Init.py.

Future Enhancements 🚀

Dynamic Difficulty:

Increase snake speed as the score increases.

Power-Ups:

Add power-ups like temporary invincibility or double points.

Multiplayer Mode:

Introduce a second snake for competitive play.

Customizable Settings:

Allow users to modify grid size, snake speed, and game area.

Enhanced Graphics:

Add animations, sound effects, and textures for a better visual experience.

Timer Mode:

Include a timed mode where players race to score the most points.

Contributors 🤝

SaladinIART: Developer and maintainer.

For contributions, please open an issue or submit a pull request on the [GitHub repository](https://github.com/SaladinIART/Ular_yg_Mengular).

Thank you for exploring the Ular_yg_Mengular project! Feel free to contribute or provide feedback to help improve the game.## # 