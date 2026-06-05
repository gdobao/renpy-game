# 🎮 Ren'Py Game

A visual novel / text adventure game built with [Ren'Py](https://www.renpy.org/).

## 📖 About

This project is a visual novel created as part of a game development exploration. It uses Ren'Py, the popular visual novel engine that makes it easy to create interactive stories with branching narratives, character dialogue, and multiple endings.

## 🛠️ Tech Stack

- **Engine**: Ren'Py 8.x
- **Scripting Language**: Ren'Py Script (.rpy)
- **Language**: Spanish

## 📁 Project Structure

```
renpy-game/
├── game/
│   ├── script.rpy        # Main story logic and dialogue
│   ├── options.rpy       # Game configuration (title, resolution, version)
│   ├── gui.rpy           # Visual theme (colors, fonts, buttons)
│   ├── images/           # Backgrounds, character sprites, UI elements
│   └── audio/            # Background music and sound effects
├── README.md
└── renpy-6.99.12.4.2171-sdk/  # Ren'Py SDK (gitignored)
```

## 🚀 Getting Started

### Prerequisites

- [Ren'Py SDK](https://www.renpy.org/latest.html) (download and extract)

### Running the Game

1. Open the **Ren'Py Launcher**
2. Click **"Add Game"** and select the `renpy-game/` folder
3. Click **"Launch"** to play

### Building for Distribution

1. Open the Ren'Py Launcher
2. Select this project
3. Click **"Build Distributions"**
4. Choose your target platforms (Windows, macOS, Linux, Web)
5. Find the exported files in the `renpy-game/build/` directory

## 📝 Development

### Ren'Py Script Basics

```renpy
# Define characters
define e = Character("Ella", color="#ffffff")
define n = Character("Narrador", color="#b066ff")

# Show a scene
scene bg room
with fade

# Character dialogue
n "Bienvenido a la aventura."
e "¿Qué hacemos ahora?"

# Player choice
menu:
    "Explorar el bosque":
        jump bosque
    "Entrar a la cueva":
        jump cueva
```

### Key Concepts

- **`scene`** — sets the background (clears all images)
- **`show`** — displays a character sprite on top of the background
- **`hide`** — removes a character sprite
- **`menu`** — creates player choices that branch the story
- **`jump`** — navigates to a labeled section of the script
- **`default`** — declares persistent variables
- **`with fade/dissolve`** — transition effects

## 📄 License

This project is provided as-is for educational and experimentation purposes.
