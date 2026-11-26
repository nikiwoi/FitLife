<div align="center">

# 🏋️ FitLife

**A terminal fitness companion that recommends a workout level from your BMI, generates daily home workouts, and tracks calories in and out.**

![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=flat&logo=openjdk&logoColor=white)
![Nutritionix API](https://img.shields.io/badge/Nutritionix-API-7AC142?style=flat)
![CLI](https://img.shields.io/badge/interface-CLI-4D4D4D?style=flat&logo=gnubash&logoColor=white)

</div>

> Final project for **Object-Oriented Programming** (Semester 2) at **Universitas Ciputra Surabaya** · May – Jun 2025 · Team of 2

## Overview

FitLife helps people work out at home without gym equipment. After signing up with their age, height, and weight, users get a difficulty level based on their BMI, a generated daily routine, and a calorie balance that compares calories burned with calories eaten. Meals are typed in plain English and converted to calories through the Nutritionix API.

## Features

- **BMI-based level**: calculates BMI at sign-up and recommends Beginner, Intermediate, or Advanced (changeable later).
- **Daily workout generator**: builds a warm-up, main workout, and cool-down from 57 equipment-free exercises, each with step-by-step instructions and health benefits.
- **Meal logging**: enter breakfast, lunch, dinner, and snacks in natural language (for example, `2 eggs and a banana`); calories come from the Nutritionix Natural Language API.
- **Calorie tracking**: calories burned vs. eaten today, plus progress toward a target weight.
- **Workout history**: completed sessions are saved per user.
- **Profile management**: update username, password, age, weight, and level.

## OOP Design

| Principle | Implementation |
| --- | --- |
| Abstraction | `Latihan` (exercise) is an abstract base class |
| Inheritance | `DurationLatihan` (timed) and `RepetitionLatihan` (rep-based) extend `Latihan` |
| Polymorphism | both implement the `KaloriTracker` interface and calculate calories burned in their own way |
| Encapsulation | `User` keeps profile data in private fields behind getters and setters |

## Tech Stack

| | |
| --- | --- |
| Language | Java (standard library only) |
| External API | [Nutritionix Natural Language API](https://www.nutritionix.com/business/api) |
| Storage | Plain text files in `Data/` |
| Interface | Terminal (CLI) |

## Getting Started

Requires a JDK (tested with JDK 17) and an internet connection for meal logging.

```bash
git clone https://github.com/nikiwoi/FitLife.git
cd FitLife
mv Logic/app.java Logic/App.java
javac -d bin Logic/*.java Model/*.java
java -cp bin Logic.App
```

The entry class is `App` but its file is saved as `Logic/app.java`. Java requires the file name to match the public class, so rename it before compiling.

Run the app from the project root, because user data is read from and written to `./Data/`.

## Project Structure

```text
Logic/
├── app.java               # Entry point (class App)
├── Logic.java             # Menus, workouts, meals, calorie tracking, file I/O
└── InitializeLatihan.java # Exercise catalog for each difficulty level
Model/
├── Latihan.java           # Abstract exercise
├── DurationLatihan.java   # Timed exercise
├── RepetitionLatihan.java # Rep-based exercise
├── DifficultyLatihan.java # Exercises grouped by level
├── KaloriTracker.java     # Calorie calculation interface
└── User.java              # User profile
Data/                      # Users, workouts, and meal logs (.txt)
```

## Team

| Member | Contributions |
| --- | --- |
| [@WesleyGoey](https://github.com/WesleyGoey) | Nutritionix API integration, workout session flow (steps and benefits), calorie progress, input validation and error handling |
| [@nikiwoi](https://github.com/nikiwoi) | Project setup, user data storage, calories-burned view, workout history, weight target |
