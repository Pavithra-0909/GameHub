# 🎮 GameHub

### One Platform. Multiple Games. Endless Fun.

A Python-based desktop gaming application that brings multiple interactive games together in one place. Explore different game modes, challenge yourself, and enjoy a collection of classic and puzzle games through a simple graphical interface.

\<p align="center">   \<img src="assets/screenshots/main_menu.png" alt="GameHub Main Menu" width="750"> \</p>

\<p align="center">   \*\*Python\*\* · \*\*Tkinter\*\* · \*\*Object-Oriented Programming\*\* · \*\*Desktop Application\*\* \</p>

---

## ✨ About GameHub

**GameHub** is a multi-game desktop application developed using Python and Tkinter. It provides a single platform where users can enjoy different games with interactive controls and multiple gameplay modes.

The project demonstrates practical programming concepts, GUI development, event handling, game logic, and file handling through an interactive gaming experience.

## 🕹️ Games & Features

### 1. Tic-Tac-Toe – Two Player Mode

Enjoy the classic Tic-Tac-Toe game with another player.

**Features**

- Interactive 3 × 3 game board.
- Alternating turns between X and O.
- Automatic win and draw detection.
- Visual indication of winning results.
- Option to play again.

\<p align="center">
&#x20; \<img src="assets/screenshots/tic-tac-toe_two_player.png" alt="Tic Tac Toe Two Player" width="650">
\</p>

\<p align="center">
&#x20; \<img src="assets/screenshots/tic-tac-toe_two_player_X.png" alt="Tic Tac Toe X Turn" width="320">
&#x20; \&nbsp;
&#x20; \<img src="assets/screenshots/tic-tac-toe_two_player_O.png" alt="Tic Tac Toe O Turn" width="320">
\</p>

\<p align="center">
&#x20; \<img src="assets/screenshots/two_player_win.png" alt="Two Player Winning Result" width="500">
\</p>

### 2. Tic-Tac-Toe – Player vs Computer

Challenge the computer and test your strategy.

**Features**

- Play against a computer opponent.
- Computer attempts to win or block the player's winning move.
- Automatic win and draw detection.
- Interactive gameplay.

\<p align="center">
&#x20; \<img src="assets/screenshots/player_vs_computer.png" alt="Player vs Computer" width="650">
\</p>

\<p align="center">
&#x20; \<img src="assets/screenshots/computer_win.png" alt="Computer Winning Result" width="500">
\</p>

### 3. Hangman – Classic Mode

Test your vocabulary and guessing skills by identifying hidden programming-language words.

**Features**

- Random programming-language words.
- Clue-based guessing.
- Interactive alphabet buttons.
- Visual Hangman drawing.
- Limited incorrect attempts.
- Win and lose results.

\<p align="center">
&#x20; \<img src="assets/screenshots/hangman_menu.png" alt="Hangman Menu" width="650">
\</p>

\<p align="center">
&#x20; \<img src="assets/screenshots/hangman_classic_mode.png" alt="Hangman Classic Mode" width="650">
\</p>

\<p align="center">
&#x20; \<img src="assets/screenshots/hangman_lost.png" alt="Hangman Lost Result" width="500">
\</p>

### 4. Hangman – Race Mode

Challenge yourself to guess the hidden word before time runs out.

**Features**

- Countdown-based gameplay.
- Random programming-language words.
- Interactive letter selection.
- Limited incorrect attempts.
- Time-based challenge.

\<p align="center">
&#x20; \<img src="assets/screenshots/hangman_mode_1.png" alt="Hangman Mode Selection" width="550">
\</p>

\<p align="center">
&#x20; \<img src="assets/screenshots/hangman_race_mode.png" alt="Hangman Race Mode" width="650">
\</p>

### 5. 2048 – Number Puzzle

Combine matching numbered tiles and work towards reaching the 2048 tile.

**Features**

- Multiple difficulty levels and board configurations.
- Beginner, Standard, and Advanced modes.
- Interactive keyboard controls.
- Automatic tile generation.
- Matching tile merging.
- Score tracking.
- Game-over detection.

\<p align="center">
&#x20; \<img src="assets/screenshots/2048_Menu.png" alt="2048 Game Menu" width="600">
\</p>

\<p align="center">
&#x20; \<img src="assets/screenshots/2048_Beginner.png" alt="2048 Beginner Mode" width="320">
&#x20; \&nbsp;
&#x20; \<img src="assets/screenshots/2048_Standard.png" alt="2048 Standard Mode" width="320">
\</p>

\<p align="center">
&#x20; \<img src="assets/screenshots/2048_Advanced.png" alt="2048 Advanced Mode" width="500">
\</p>

---

## 🛠️ Technologies Used

| Technology | Purpose                         |
| ---------- | ------------------------------- |
| Python     | Core programming language       |
| Tkinter    | Graphical User Interface        |
| Random     | Random word and tile generation |
| OS         | File path handling              |

## 🧠 Concepts Applied

- Object-Oriented Programming (Classes and Objects)
- Constructors and Methods
- Conditional Statements
- Loops and Lists
- Two-Dimensional Lists
- Event-Driven Programming
- GUI Development
- Randomization
- Game Logic and State Management
- File Handling

## 📂 Project Structure

```text
GameHub/
│
├── GameHub.py
├── programming_languages.txt
├── README.md
├── .gitignore
│
└── assets/
    └── screenshots/
        ├── main_menu.png
        ├── tic-tac-toe_two_player.png
        ├── tic-tac-toe_two_player_X.png
        ├── tic-tac-toe_two_player_O.png
        ├── two_player_win.png
        ├── player_vs_computer.png
        ├── computer_win.png
        ├── hangman_menu.png
        ├── hangman_classic_mode.png
        ├── hangman_lost.png
        ├── hangman_mode_1.png
        ├── hangman_race_mode.png
        ├── 2048_Menu.png
        ├── 2048_Beginner.png
        ├── 2048_Standard.png
        ├── 2048_Advanced.png
        └── Screenshot 2026-12-20 162159.png
```

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.x installed on your system.
- Tkinter (usually included with standard Python installations).

### 1. Clone the repository

```bash
git clone https://github.com/Pavithra-0909/GameHub.git
```

### 2. Navigate to the project directory

```bash
cd GameHub
```

### 3. Run the application

```bash
python GameHub.py
```

**Important:** Keep `programming_languages.txt` in the same directory as `GameHub.py`. This file provides the words used in Hangman.

## 🎯 Project Objective

The objective of GameHub is to strengthen practical programming skills by developing an interactive desktop application that combines multiple games, graphical interfaces, user interactions, and logical problem-solving.

## 🚀 Future Enhancements

- Add more interactive games.
- Introduce player scores and leaderboards.
- Improve game interfaces and animations.
- Add difficulty levels and additional gameplay options.
- Enhance the overall user experience.

## 👩‍💻 Developer

**Pavithra**

- GitHub: [@Pavithra-0909](https://github.com/Pavithra-0909)

---

\<p align="center">
&#x20; \*\*Built with Python, creativity, and a love for problem-solving. ❤️\*\*
\</p>
