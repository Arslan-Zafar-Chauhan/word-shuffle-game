# 🎮 Word Shuffle Game (Salesforce Aura Framework)

## 📌 Overview

The Word Shuffle Game is an interactive web application built using Salesforce Aura Framework.  
It demonstrates component-based architecture, event-driven communication, and Apex backend integration.

Players select a difficulty level, interact with shuffled word tiles, and try to find the winning word within limited moves.

---

## ✨ Features

- 🎯 Multiple difficulty levels (Easy, Medium, Hard)
- 🔀 Dynamic grid generation based on game mode
- 🎲 Random word selection with a hidden winning word
- 🧠 Win/Lose game logic based on user interaction
- 🔁 Reshuffle functionality for new gameplay
- 📊 Move tracking system (limited attempts)
- 📡 Event-driven communication between components
- 💾 Game result storage using Salesforce Apex
- 🎨 Responsive UI using Lightning Design System

---

## 🏗️ Tech Stack

- Salesforce Apex
- Aura Framework
- SOQL (Salesforce Object Query Language)
- Lightning Components
- Static Resources (FitText.js)

---

## 🧩 Project Structure

### 🔹 Components

- **BoardPanel**
  - Main controller component
  - Handles game mode selection and game flow
  - Communicates with Board component

- **Board**
  - Core game logic
  - Generates word grid dynamically
  - Handles win/lose conditions
  - Manages game state

- **Block**
  - Represents individual clickable tiles
  - Fires events on user interaction
  - Handles UI behavior (open/closed state)

- **GameResult**
  - Displays game history in a data table
  - Fetches results using Apex controller

---

## ⚙️ How It Works

1. User selects a game mode (Easy, Medium, Hard)
2. Board is generated dynamically based on selected difficulty
3. A random "winning word" is selected internally
4. User clicks on word tiles to guess the correct word
5. Game tracks number of moves (max 3 attempts)
6. If correct word is selected → User Wins
7. If attempts exceed limit → User Loses
8. Game result is stored in Salesforce database via Apex
9. Results are displayed in the Game Result component

---

## 📡 Backend Integration

- Apex controllers handle:
  - Game result storage
  - Fetching previous results
- Custom object used:
  - `Word_Shuffle__c`

Fields:

- Result\_\_c
- Mode\_\_c
- CreatedDate

---

## 🎨 External Libraries

- **FitText.js**
  - Used in Block component
  - Automatically adjusts text size inside tiles for better UI responsiveness

---

## 🧠 Key Learning Outcomes

- Component-based architecture in Aura Framework
- Parent-child communication using attributes and methods
- Event-driven architecture in Salesforce
- Apex integration with UI components
- State management in interactive applications
- Asynchronous thinking in UI-driven logic

---

## 🚀 Future Improvements

- Add scoring system
- Add timer-based gameplay
- Add user authentication tracking
- Migrate to Lightning Web Components (LWC)
- Improve UI animations and transitions

---

## 👨‍💻 Author

**Arslan Zafar**

---

## 📌 Note

This project was built as part of a Salesforce Development learning journey covering Apex, SOQL, Aura Framework, and asynchronous processing concepts.
