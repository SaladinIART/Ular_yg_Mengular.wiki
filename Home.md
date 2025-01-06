# Ular_yg_Mengular Wiki

Welcome to the **Ular_yg_Mengular** wiki! This documentation provides detailed insights into the project, including gameplay, features, architecture, troubleshooting, and future enhancements. Whether you're a player, developer, or contributor, this guide has you covered.

---

## Table of Contents

1. 🎮 [[Overview](https://chatgpt.com/g/g-p-677b7ee957388191913b44b78ea5ab06-games-python/c/677b833c-f328-8007-b745-4924ce06561e#overview)](#overview)
2. 📜 [[Gameplay Instructions](https://chatgpt.com/g/g-p-677b7ee957388191913b44b78ea5ab06-games-python/c/677b833c-f328-8007-b745-4924ce06561e#gameplay-instructions)](#gameplay-instructions)
3. 🛠️ [[Features](https://chatgpt.com/g/g-p-677b7ee957388191913b44b78ea5ab06-games-python/c/677b833c-f328-8007-b745-4924ce06561e#features)](#features)
4. 📂 [[File Structure](https://chatgpt.com/g/g-p-677b7ee957388191913b44b78ea5ab06-games-python/c/677b833c-f328-8007-b745-4924ce06561e#file-structure)](#file-structure)
5. 🧑‍💻 [[Development Guide](https://chatgpt.com/g/g-p-677b7ee957388191913b44b78ea5ab06-games-python/c/677b833c-f328-8007-b745-4924ce06561e#development-guide)](#development-guide)
6. ❓ [[Troubleshooting](https://chatgpt.com/g/g-p-677b7ee957388191913b44b78ea5ab06-games-python/c/677b833c-f328-8007-b745-4924ce06561e#troubleshooting)](#troubleshooting)
7. 🚀 [[Future Enhancements](https://chatgpt.com/g/g-p-677b7ee957388191913b44b78ea5ab06-games-python/c/677b833c-f328-8007-b745-4924ce06561e#future-enhancements)](#future-enhancements)
8. 🤝 [[Contributors](https://chatgpt.com/g/g-p-677b7ee957388191913b44b78ea5ab06-games-python/c/677b833c-f328-8007-b745-4924ce06561e#contributors)](#contributors)

---

## Overview 🎮

**Project Name:** Ular_yg_Mengular  
**Description:** A Python-based snake game with modular features and continuous evolution. Inspired by the classic snake game, this project introduces modern functionality like high scores, a real-time score panel, and pausing mechanics.

---

## Gameplay Instructions 📜

1. **Objective:**
   - Control the snake to eat food and grow as long as possible without colliding with walls or itself.

2. **Controls:**
   - **Arrow Keys**: Move the snake.
   - **Spacebar**: Pause the game.
   - **C**: Resume the game after pausing.
   - **Q**: Quit the game from the high score screen.

3. **Game Over:**
   - The game ends when the snake hits a wall or itself. Your score is then recorded.

---

## Features 🛠️

### Core Gameplay
- 🐍 Classic snake mechanics with grid-based movement.

### High Score Management
- 💾 Top 5 scores are saved in a JSON file (`high_scores.json`).
- 📊 High scores are displayed at the end of each game.

### Real-Time Score Panel
- 🎨 Displays:
  - Current score.
  - Session high score.
  - Gameplay instructions.

### Pause Functionality
- ⏸️ Players can pause the game with a semi-transparent overlay for a better experience.

### Modular Design
- 🛠️ Code is organized into multiple files for better readability and easier troubleshooting.

---

## File Structure 📂

```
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
```

---

## Development Guide 🧑‍💻

### Prerequisites

- Python 3.8 or higher.
- `pygame` library.

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/SaladinIART/Ular_yg_Mengular.git
   ```
2. Navigate to the project directory:
   ```bash
   cd Ular_yg_Mengular
   ```
3. Install the required library:
   ```bash
   pip install pygame
   ```

### Running the Game 🚀

Run the game using the following command:
```bash
python Ular_yang_Mengular.v1.1.py
```

---

## Troubleshooting ❓

### Common Issues

1. **High Score File Not Found**:
   - Ensure the `high_scores.json` file exists in the project directory.
   - If not, the game will create it automatically.

2. **Display Issues**:
   - Check your screen resolution to ensure it supports the game's dimensions (1000x700).

3. **Performance Lag**:
   - Reduce the `clock.tick()` value in the main game loop to lower the frame rate.

### Debugging

The project includes separate troubleshooting files for isolating issues:
- **Drawing Problems**: Check `Troubleshoot_Drawing.py`.
- **Game Logic**: Refer to `Troubleshoot_GameLogic.py`.
- **High Scores**: Debug using `Troubleshoot_HighScore.py`.
- **Initialization Errors**: Check `Troubleshoot_Init.py`.

---

## Future Enhancements 🚀

1. **Dynamic Difficulty**:
   - Increase snake speed as the score increases.

2. **Power-Ups**:
   - Add power-ups like temporary invincibility or double points.

3. **Multiplayer Mode**:
   - Introduce a second snake for competitive play.

4. **Customizable Settings**:
   - Allow users to modify grid size, snake speed, and game area.

5. **Enhanced Graphics**:
   - Add animations, sound effects, and textures for a better visual experience.

6. **Timer Mode**:
   - Include a timed mode where players race to score the most points.

---

## Contributors 🤝

- **SaladinIART**: Developer and maintainer.

For contributions, please open an issue or submit a pull request on the [[GitHub repository](https://github.com/SaladinIART/Ular_yg_Mengular)](https://github.com/SaladinIART/Ular_yg_Mengular).

---

Thank you for exploring the Ular_yg_Mengular project! Feel free to contribute or provide feedback to help improve the game.

---

## Suggested Enhancements for the Wiki

### 1. **Add Visual Hierarchy**
- Ensure consistent headings (e.g., `##` for main sections and `###` for subsections).
- Use bullet points and numbered lists to organize content.

### 2. **Add Visual Elements**
- Include screenshots or GIFs showing gameplay or the file structure.
- Use icons and emojis to add visual cues (already implemented).

### 3. **Improve Navigation**
- Create an auto-generated Table of Contents (ToC) or manually update it as needed.
- Add internal links to allow users to jump to specific sections easily.

### 4. **Expand Content**
- Provide a detailed installation guide with step-by-step instructions for dependencies and environment setup.
- Add a **FAQ** section for common questions or troubleshooting tips.

### 5. **Enhance Accessibility**
- Add descriptive alt text for all images and visual elements.
- Use clear and concise language to make the Wiki accessible to a broader audience.