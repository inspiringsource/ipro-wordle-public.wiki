# Frontend & Backend Technology Overview

## Technology Overview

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

pom.xml
```

⸻

Architecture & Responsibilities

Separation of Concerns
	•	Main.java
Contains the pure game logic and can run independently as a console application.
	•	WebApp.java
Acts as the bridge between frontend and backend. It handles HTTP requests and forwards user input to the game logic.
	•	Frontend (HTML / CSS / JavaScript)
Responsible only for rendering the user interface and sending requests to the backend.

⸻

Backend Logic & Data Flow

<details open>
<summary>Backend logic and request handling</summary>


<img src="https://raw.githubusercontent.com/inspiringsource/ipro-wordle-public/main/myImages/backend_revision.JPG" width="800" alt="Backend revision and logic flow" />


</details>


The backend validates user input, checks the word against the dictionary, evaluates each letter, and returns the result as JSON. Created by Marco.

⸻

Web Application Flow

<details>
<summary>Overall web application logic</summary>


<img src="https://raw.githubusercontent.com/inspiringsource/ipro-wordle-public/main/myImages/web_app_logic.jpg" width="800" alt="Web application logic overview" />


</details>


This diagram shows how the browser communicates with the Javalin server and how responses are rendered back to the user interface. Created by Marco.

⸻

Development Sketches & Early Design

<details>
<summary>Early architecture and logic sketches</summary>


<img src="https://raw.githubusercontent.com/inspiringsource/ipro-wordle-public/main/myImages/logic_draft.jpg" width="700" alt="Early logic draft" />
<br />
<img src="https://raw.githubusercontent.com/inspiringsource/ipro-wordle-public/main/myImages/restart_logic.JPG" width="700" alt="Restart logic sketch" />


</details>


These sketches were created during early planning to clarify responsibilities and control flow before implementing the final solution.

⸻

Frontend Integration

<details>
<summary>Minimal frontend integration</summary>


<img src="https://raw.githubusercontent.com/inspiringsource/ipro-wordle-public/main/myImages/basicFrontend.png" width="700" alt="Basic frontend" />
<br />
<img src="https://raw.githubusercontent.com/inspiringsource/ipro-wordle-public/main/myImages/basicFrontend02.png" width="700" alt="Basic frontend iteration" />


</details>


The frontend communicates with the backend exclusively via HTTP requests and does not contain any game logic.

⸻

Minimal Viable Product (MVP)

<details>
<summary>Final MVP overview</summary>


<img src="https://raw.githubusercontent.com/inspiringsource/ipro-wordle-public/main/myImages/mvp.png" width="800" alt="MVP overview" />


</details>


The MVP combines all components into a playable browser-based Wordle game while keeping the architecture modular and extensible.

