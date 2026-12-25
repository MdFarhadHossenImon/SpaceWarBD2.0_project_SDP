<div align="center">

# 🚀 SpaceWar BD 2.0: *Bangladesh 2.0*

**An arcade-style space shooter built with Python and Pygame, themed on Bangladesh's 2024 student movement.**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-2.x-00B140?logo=python&logoColor=white)
![Genre](https://img.shields.io/badge/Genre-Arcade%20Shooter-E91E63)
![Course](https://img.shields.io/badge/Course-Software%20Development%20Project-6A1B9A)

<img src="img/bdbg1.png" alt="Bangladesh 2.0 game background" width="720" />

### 🚀 [Play in your browser](https://mdfarhadhossenimon.netlify.app/spacewar/)

</div>

---

## 🎮 About the Game

**SpaceWar BD 2.0** is a fixed-shooter arcade game made for our **Software Development Project (SDP)** course.

You fly the **"BD Students"** fighter jet at the bottom of the screen. Rows of enemies sway from side to side above you and drop bullets. Dodge their fire, shoot every enemy down, and win the game. Take three hits and it's game over.

## ✨ Features

- 🛩️ **Player jet** with a live **health bar** (3 lives)
- 👾 **2 × 10 enemy formation** with randomly chosen enemy sprites that sway left and right
- 🔫 **Shooting with cooldown** for both the player (500 ms) and enemies (1 s, max 5 enemy bullets on screen)
- 💥 **Animated explosions** in different sizes, with sound effects
- 🔊 **Sound effects** for lasers and explosions (`pygame.mixer`)
- ⏳ **"GET READY!" countdown** before every round
- 🏆 **"YOU WIN!" / "GAME OVER!" screens**, plus on-screen **Restart** and **Exit** buttons
- 🖥️ **Full HD** 1920 × 1080 window at 60 FPS

## 🕹️ Controls

| Key | Action |
|---|---|
| ⬅️ `Left Arrow` | Move left |
| ➡️ `Right Arrow` | Move right |
| `Space` | Shoot |
| 🖱️ Mouse | Click **Restart** or **Exit** (bottom-right corner) |

## 🚀 Getting Started

### Prerequisites
- Python 3.10 or newer

### Install and play

```bash
# 1. Clone the repository
git clone https://github.com/MdFarhadHossenImon/SpaceWarBD2.0_project_SDP.git
cd SpaceWarBD2.0_project_SDP

# 2. Install Pygame
pip install -r requirements.txt

# 3. Run the game (from the project folder, so the img/ assets are found)
python main.py
```

> 💡 The game window is 1920 × 1080. On a smaller screen, lower `screen_width` and `screen_height` at the top of `main.py`.

## 🧩 How It's Built

The whole game lives in **`main.py`** and uses Pygame sprite classes:

| Class | Role |
|---|---|
| `Spaceship` | Player movement, shooting, health bar, game-over check |
| `Bullets` | Player bullets that destroy enemies on hit |
| `Aliens` | Enemy sprites that sway back and forth |
| `Alien_Bullets` | Enemy fire that reduces the player's health |
| `Explosion` | 5-frame explosion animation in three sizes |

The main loop runs at 60 FPS: it shows the countdown, spawns enemy fire on a timer, updates every sprite group, checks for a win or loss, and draws the Restart / Exit buttons.

## 📂 Project Structure

```text
SpaceWarBD2.0_project_SDP/
├── main.py               # Game code (all classes and the main loop)
├── index.html            # Runs the game in the browser with Pyodide
├── requirements.txt      # Python packages
├── img/
│   ├── bdbg1.png         # Background
│   ├── BD Students.png   # Player jet
│   ├── 1.png … 5.png     # Enemy sprites
│   ├── bullet.png        # Player bullet
│   ├── alien_bullet.png  # Enemy bullet
│   ├── exp1.png … exp5.png  # Explosion frames
│   ├── laser.wav         # Shooting sound
│   └── explosion*.wav    # Explosion sounds
└── Space_invaders.zip    # Original asset pack
```

## 🔮 Ideas for Next Versions

- 🧮 Show the score on screen and keep a high score
- 📈 More levels with faster enemies
- 🎵 Background music and a start menu
- 📐 Scale automatically to any screen size

## 👥 Team

Made with ❤️ by **Imon**, **Zarifa** and **Aurthy**.

- **Md Farhad Hossen Imon**: [GitHub](https://github.com/MdFarhadHossenImon)

<div align="center">

⭐ Enjoyed the game? Give the repo a star!

</div>
