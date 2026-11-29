# Frontline

Frontline is a 2D side-scrolling shooter game made with C++ and Raylib for an introductory programming project.

![Gameplay](Frontline%20game1.png)
![Gameplay](Frontline%20game2.png)
![Gameplay](Frontline%20game3.png)

## About

The game is inspired by classic arcade shooters. You control a character, move around, jump, and shoot enemies while trying to survive and get a higher score.

## Features
- Player movement and jumping.
- Shooting mechanics.
- Enemies that appear and attack the player.
- Health and score systems.
- Collision detection.
- Game over and restart system.

## Controls
- A / Left Arrow: Move left.
- D / Right Arrow: Move right.
- W / Space: Jump.
- J / Left Mouse Click: Shoot.
- R: Restart after Game Over.

## Technologies
- C++
- Raylib
- MinGW

## Development

I worked on the game mechanics, tested different features, and made changes to improve how the game looks and plays. I also used ChatGPT as a tool to help me understand code, fix bugs, and improve certain parts of the project.
## How to Run (Windows)

**Requirements:** MSYS2 (MINGW64 environment) with `g++` and the [Raylib](https://www.raylib.com/) library installed.

1. Open the **MSYS2 MINGW64** terminal.
2. Go to the folder that contains main.cpp:
   
cd /c/path/to/Frontline

4. Compile the game:

g++ main.cpp -o frontline.exe -lraylib -lopengl32 -lgdi32 -lwinmm

4. Run it:

./frontline.exe


Keep the image files (`Character.png`, `Enemy.png`) in the same folder as the executable.
