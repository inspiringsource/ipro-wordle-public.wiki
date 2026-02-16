# ipro-Wordle – Project Wiki

ipro-Wordle is a simplified **Wordle game implemented in Java**.

The project follows an **incremental delivery approach based on Henrik Kniberg’s
interpretation of MVP**, focusing on delivering the **earliest usable version of the
product** rather than incomplete technical components.

1. Start with a fully playable **console version**
2. Reuse the same game logic in a **web application**
3. Improve usability and presentation step by step

The focus is on:
- correct and testable game logic
- clean separation of logic and presentation
- incremental delivery of working software

---

## Development Methodology

This project follows the **Incremental Delivery / Skateboard Model**, where each
increment represents a **simpler, fully usable version of the complete product**.

- 🛹 **Skateboard** – playable terminal version  
- 🛴 **Scooter** – minimal playable web version (basic interaction)  
- 🚲 **Bicycle** – full web gameplay (HTML, CSS, JavaScript)  
- 🏍️ **Motorcycle** – improved usability and interaction  
- 🚗 **Car** – polishing, enhancements, optional deployment  

Each step produces a **working and demonstrable result**.

---

## Project Tracking

Project progress is managed using **GitHub Issues**, where each week represents one
incremental milestone. Every week delivers a **usable version of the game**.

| Week | Increment | Focus | Status |
|----|---------|--------|--------|
| Week 1 | 🛹 Skateboard | Playable terminal game (core logic) | ✅ Completed |
| Week 2 | 🛴 Scooter | Minimal web integration (HTML form + backend) | ✅ Completed |
| Week 3 | 🚲 Bicycle | Full web gameplay (HTML, CSS, JS) | ✅ Completed |
| Week 4 | 🏍️ Motorcycle | Improved UX and interaction | ✅ Completed |
| Week 5 | 🚗 Car | Polishing & enhancements | ✅ Completed |

---

## Repository Structure

- **README.md**  
  Technical overview, rules, and setup instructions

- **Issues**  
  Weekly milestones and project planning

- **Wiki**  
  Methodology, learning process, and design decisions

---

## Wiki Structure

The Wiki is organized to reflect the incremental delivery approach:

- **Home** – project overview and navigation (this page)
- **Incremental Development** – Skateboard → Car methodology explanation
- **Week 1 – Console Game** – foundation and logic (🛹 playable terminal)
- **Week 2 – Web Preparation** – Javalin integration (🛴 minimal web gameplay)
- **Week 3 – Browser Version** – full web gameplay (🚲 playable web game)
- **Week 4 – UX Improvements** – improved usability and interaction (🏍️ Motorcycle)
- **Week 5 – Polishing & Deployment** – final features and optional deployment (🚗 enhanced experience)

---

## Project Goal

The goal of this project is to demonstrate:
- understanding of Java fundamentals
- incremental software development
- clean and maintainable code
- experience with build and dependency management using **Maven**
- development of a **frontend–backend architecture** using **Javalin**
- ability to design and implement a complete web application including frontend (HTML, CSS, JavaScript) and backend (Java)
- ability to explain *what*, *how*, and *why* design decisions were made

The project scope is intentionally limited to ensure clarity and reliability within
a pass/fail evaluation context.
