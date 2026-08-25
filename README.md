# Swedish Learning App – Team 16

A web-based Swedish learning game developed by Team 16 as part of the Software Engineering and Project Management course at Uppsala University.

## About the Project

The application is an interactive game designed to help users learn basic Swedish words, addresses, and locations through different levels and exercises.

The game uses an interactive map of Uppsala and includes multiple levels where players interact with houses and locations on the map to answer questions and earn points.

## Features

* Interactive map-based Swedish learning game
* Multiple game levels
* Address-based questions
* House colour questions
* Address input exercises
* Score system
* Lives system
* Interactive user interface
* Local browser storage for game data

## Technologies

* HTML
* CSS
* JavaScript
* Vue.js
* jQuery
* Font Awesome

## Running the Application Locally

The application is a static website and does not require a backend server.

### Prerequisites

Make sure Python is installed on your computer. You can verify this by running:

```bash
python --version
```

### Start the Local Server

Open a terminal in the project directory and run:

```bash
python -m http.server 8000
```

If `python` is not recognized, try:

```bash
python3 -m http.server 8000
```

The local server will start on port `8000`.

### Open the Application

Open your web browser and go to:

http://localhost:8000/index.html

To stop the server, return to the terminal and press:

```text
Ctrl + C
```

## Project Structure

```text
team16/
├── assets/
├── gamedata.js
├── index.css
├── index.html
├── index.js
├── Kevin.png
├── level.html
├── level.js
├── localStorage.js
├── map.png
├── setUpLevels.js
├── welcomeComponent.css
└── welcomeComponent.js
```

## Technical Constraints

The application is implemented as a static website to allow simple and free hosting using GitHub Pages.

The project primarily uses HTML, CSS, and JavaScript. The project also uses the following external libraries and resources:

* [jQuery](https://jquery.com/)
* [Vue.js](https://vuejs.org/)
* [Font Awesome](https://fontawesome.com/)

The use of additional external libraries requires approval according to the original project requirements.

## Course

**Software Engineering and Project Management**
Uppsala University

## Team

**Team 16**
