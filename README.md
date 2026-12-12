# CheckThisOut

### Chess Game & Artificial Intelligence

CheckThisOut is a Python-based chess application developed with Pygame. It combines a complete chess experience with multiple game variants and experimental artificial intelligence opponents.

The project explores game development, algorithmic decision-making and machine learning through an interactive chess environment.

---

## Features

### Chess Gameplay

- Implementation of standard chess rules:
  - Check and checkmate detection.
  - Castling.
  - En passant.
  - Pawn promotion.
- Player vs Player mode.
- Player vs AI mode.
- AI vs AI mode.
- Interactive move history and game navigation.
- Board flipping and customizable visual elements.
- Customizable board, pieces and sounds.

### Game Variants

In addition to standard chess, CheckThisOut includes several alternative game modes:

| Variant | Description |
|---|---|
| **Chess960** | Randomized starting positions for the back-rank pieces. |
| **Giveaway** | The objective is to lose all your pieces. |
| **Three-check** | Win by giving your opponent three checks. |
| **King of the Hill** | Win by moving your king to the center of the board. |

### Artificial Intelligence

CheckThisOut features several approaches to automated chess gameplay:

- **Random AI:** Selects moves randomly.
- **Negamax AI:** Uses the Negamax algorithm to evaluate positions and select moves.
- **Neural Network AI:** An experimental approach exploring neural networks for chess decision-making.

These implementations provide an opportunity to explore different approaches to game-playing algorithms and artificial intelligence.

---

## Technologies

**Language**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

**Game Development**

![Pygame CE](https://img.shields.io/badge/Pygame_CE-3776AB?style=flat-square&logo=python&logoColor=white)

**Scientific Computing & AI**

![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

**Additional Libraries**

- python-chess
- Matplotlib
- Pandas
- PyYAML
- tqdm

---

## Installation

### Prerequisites

- Python 3
- pip

### 1. Clone the repository

```bash
git clone https://github.com/noaottermann/checkthisout.git
cd checkthisout
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv .venv
```

Activate it:

**Windows**

```bash
.venv\Scripts\activate
```

**Linux / macOS**

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch the application

From the project root directory:

```bash
python -m src.main
```

Alternatively:

```bash
python3 -m src.main
```

---

## Project Structure

The repository is organized around the following main directories:

| Directory | Purpose |
|---|---|
| `src/` | Application source code. |
| `assets/` | Visual and audio resources. |
| `data/` | Application data. |
| `models/v1/` | Neural network model resources. |

---

## Project Background

CheckThisOut started as a chess game recreation project during my computer science studies.

It gradually evolved into a more extensive project, incorporating different chess variants, AI opponents and experiments with neural networks.

Beyond implementing chess rules, the project provided an opportunity to explore:

- Game logic and state management.
- Search algorithms and decision-making.
- Neural networks and machine learning.
- Interactive graphical applications.
- Python application development.

---

## Author

**Noa Ottermann**

Computer Science Student at ENSISA – University of Haute-Alsace.

- **GitHub:** [@noaottermann](https://github.com/noaottermann)
- **LinkedIn:** [Noa Ottermann](https://www.linkedin.com/in/noa-ottermann-529401344/)

**PandaTsuru**

Mulhouse, France

- **Github:** [@PandaTsuru](https://github.com/PandaTsuru)

---

<p align="center">
  <i>Exploring chess through algorithms, experimentation and software development.</i>
</p>
