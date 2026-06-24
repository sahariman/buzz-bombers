# Buzz Bombers

A C++/SFML recreation of the classic Intellivision arcade game **Buzz Bombers** (1983), built for the CS1002 Programming Fundamentals course project.

## About

You control a spray can defending against waves of bees (Buzz Bombers). Spray them to turn them into honeycombs, which a friendly hummingbird collects for bonus points. Survive flowers closing in, killer bees, and three increasingly difficult levels.

## Features

- Player-controlled spray can with limited spray per can and multiple cans
- Worker bees and killer bees with distinct movement and scoring behavior
- Honeycombs, beehives, and a hummingbird NPC
- Three levels with unique backgrounds and music
- Game menu (start, level select, exit)

## Built With

- C++
- [SFML](https://www.sfml-dev.org/) (Simple and Fast Multimedia Library)

## Getting Started

### Prerequisites

- A C++ compiler (g++ / MSVC)
- SFML installed and linked

### Build

```bash
g++ buzz.cpp -o buzz -lsfml-graphics -lsfml-window -lsfml-system -lsfml-audio
./buzz
```

(Adjust the SFML library paths/flags for your setup — Windows users typically link via Visual Studio project settings instead.)

## Assets

Fonts, sound effects, and music are included in their respective folders. Some texture assets were sourced for educational/non-commercial coursework use.

## Course Context

Built for CS1002: Programming Fundamentals, Fall 2024.
