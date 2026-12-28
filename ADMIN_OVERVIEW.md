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
| `.github/workflows/` | Two Azure deployment workflows |

## Things an admin should know
- There is no build file (no Maven or Gradle project) in the repository, so it has to be set up in an IDE with jMonkeyEngine to run.
- **Both workflows run on every push to `master` and try to deploy to Azure Web Apps** (`hayderh` and `myhdapp`). One expects a Node.js project and the other a Maven project, and neither exists here, so they are not expected to succeed. This is a desktop game, not a website. Consider removing the workflows and their Azure publish secrets if they are no longer wanted.
