# Yahtzee Game 🎲

A two-player Yahtzee game built with **Java** and **Swing**, featuring an interactive graphical user interface, dice rolling and holding mechanics, and a scorecard based on traditional Yahtzee rules.

Originally developed in 2024 and uploaded to GitHub in 2025.

## Gameplay Preview

![Yahtzee Game Screenshot](https://github.com/user-attachments/assets/1308f93f-c630-4426-9bea-9672ce82d8fa)

## Features

- **Two-player gameplay:** Take turns competing for the highest score.
- **Dice rolling:** Roll five dice and reroll selected dice throughout each turn.
- **Dice holding:** Choose which dice to keep and which to reroll.
- **Interactive scorecard:** Track scores across categories including Ones, Fours, Three of a Kind, and Yahtzee.
- **Automated scoring:** Calculate scores according to standard Yahtzee rules.
- **Replay functionality:** Reset the game and start a new round.

## Technologies Used

- **Java:** Core programming language and game logic.
- **Java Swing:** Graphical user interface and interactive components.
- **Maven:** Project build and dependency management.

## Requirements

- Java Development Kit (JDK) 21 or later (tested with JDK 21).
- Apache Maven 3.10.3 or later.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/yahtzee-game.git
cd yahtzee-game
```

### 2. Compile the project

```bash
mvn clean compile
```

### 3. Run the game

```bash
java -cp target/classes Main
```

The game window should open once the application launches.

## Project Structure

```text
yahtzee-game/
├── src/
│   └── main/
│       ├── java/
│       │   ├── Main.java
│       │   └── Yahtzee.java
│       └── resources/
│           ├── face_1.png
│           ├── face_2.png
│           ├── face_3.png
│           ├── face_4.png
│           ├── face_5.png
│           └── face_6.png
├── pom.xml
└── README.md
```

