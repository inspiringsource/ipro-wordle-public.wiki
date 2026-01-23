# Technology Overview

The main idea was to separate the **game logic**, the **web server**, and the **frontend**, so that each part has a clear responsibility.

The project started as a console application and was later extended to a small web application.

---

## Technologies Used

- **Java**  
  Java is used for the game logic and the backend. All core functionality of the Wordle game is implemented in Java.

- **Maven**  
  Maven is used to manage dependencies and build the project. It also creates the runnable JAR file.

- **Javalin**  
  Javalin is a lightweight Java web framework. It is used to:
  - start a simple web server
  - define endpoints (GET / POST)
  - serve static frontend files
  - exchange data with the frontend

- **HTML, CSS, JavaScript**  
  These technologies are used for the web frontend. The frontend is only responsible for displaying the game and handling user interaction.

- **JSON**  
  JSON is used to send data between the backend and the frontend.

---

## Project Structure

The most important parts of the project are structured as follows:

```text
src/main/
 ├─ java/app/
 │  ├─ Main.java      (game logic, console version)
 │  └─ WebApp.java    (web server using Javalin)
 └─ resources/
    ├─ data/
    │  └─ 5_letter_words.txt
    └─ public/
       └─ index.html
 │
pom.xml
```