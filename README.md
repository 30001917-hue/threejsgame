# The Watcher 👁️

A self-contained, browser-based, first-person horror survival game. You are trapped in a dark, foggy void with only a flashlight. Something is hunting you, and the longer you survive, the faster it gets. 

Built in a single HTML file using **Three.js** and the **Web Audio API**.

## 🎮 How to Play

* **Click the screen** to lock your mouse and enter the void.
* **W, A, S, D** or **Arrow Keys** to move.
* **Mouse** to look around and aim your flashlight.
* **Esc** to pause/unlock the mouse.

**Goal:** Survive as long as possible. Listen to the audio—the heartbeat and hum will get faster and louder as the monster gets closer. 

## 🛠️ Tech Stack

* HTML5 / CSS3
* JavaScript (ES Modules)
* [Three.js](https://threejs.org/) (Imported via CDN)
* Web Audio API (For dynamic, procedural soundscapes)

## 🚀 How to Run Locally

Because this game uses JavaScript ES Modules (`type="module"`) to load Three.js, you cannot just double-click the `index.html` file. Your browser will block the scripts due to CORS security policies. 

You need to serve the file through a local web server. Here are a few easy ways to do that:

**Option 1: VS Code (Easiest)**
1. Install the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension in Visual Studio Code.
2. Open `index.html`.
3. Click **"Go Live"** in the bottom right corner of the VS Code window.

**Option 2: Python**
If you have Python installed, open your terminal/command prompt, navigate to this folder, and run:
```bash
python -m http.server
