# 3Dflip: admin overview

## What it is
A small 3D coin-flipping betting game for desktop computers, played with pretend money. It was written in Java with the jMonkeyEngine game engine as a university class project (CMSC 325, 2013). The game window calls itself "Flip3D - Team Asteroids". This repository is a fork.

## Purpose and main goal
To demonstrate a simple 3D game: a scene you can walk around, physics, sound, menus and a score. No real money is involved.

## What a player can do
- Enter a player name and start with $1000 of pretend money.
- Set a bet, choose heads or tails, and press Space near the coin to flip it.
- Walk around the scene (W, A, S, D) and jump.
- Spend winnings in a shop on a "lucky charm" (raises winnings), new table surfaces and a colour-changing coin.
- Press Escape to pause.

## What is in the repository
| Folder | Contents |
|---|---|
| `src/cmsc325/project1/` | The two Java source files (the game and its menus) |
| `assets/` | 3D models, textures, sounds and the menu layout |

## Things an admin should know
- There is no build file (no Maven or Gradle project) in the repository, so it has to be set up in an IDE with jMonkeyEngine to run.
- The two Azure deployment workflows were removed in December 2026 because they could not succeed: this is a desktop game, and the projects they expected are not here. The Azure web apps (`hayderh`, `myhdapp`) and their publish secrets in the repository settings were not touched; delete them if they are no longer wanted.
