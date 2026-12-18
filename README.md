🔦 HUSH HOUSE – 3D Horror Escape Game

Five days. One door. She is listening.

HUSH HOUSE is a first-person 3D survival horror game that runs entirely in your browser. Explore a dark, creaky house with nothing but a flashlight, find four key items, open the barriers that block your way, and escape before the five days run out, while an enemy patrols the corridors and listens for the slightest noise.

No installs, no backend, no build step. It is a single HTML file powered by Three.js.


<!-- Add a screenshot or GIF here: 
<img width="827" height="471" alt="Screenshot 2026-12-18 164152" src="https://github.com/user-attachments/assets/2c2e3179-87ba-4713-873b-8f120208200b" />


✨ Features
True first-person 3D built with Three.js and WebGL
Dynamic flashlight: a shadow-casting spotlight that flickers, and flickers harder when the enemy is near
Dark atmosphere: procedural aged wallpaper, rotting wood floors with bump maps, fog, drifting dust and flickering candle light
Roaming enemy AI: patrols the house, investigates noises, and chases you on sight using grid pathfinding (BFS)
Stealth mechanics: walking is quiet, sprinting is loud, crouching makes you harder to spot
Interactive world: items on tables, notes with hints, boarded windows, and boarded, locked, chained and padlocked barriers
Item inventory with 3D-styled slots: Crowbar, Key, Pliers, Padlock Key
Day counter: you have 5 days to escape. Getting caught costs you a day
Generated horror sound: ambient drone, wind, creaks, footsteps, a heartbeat when she is near, and jump-scare stings (all created in code, no audio files)
Desktop and mobile controls: keyboard and mouse, or a touch joystick with on-screen buttons
Context prompts: always-visible hints such as [E] Pry boards open (Crowbar)
Saved settings: mouse sensitivity, touch mode and mute are remembered (LocalStorage)
🎮 How to Play

Goal: escape through the padlocked exit door at the east end of the hallway.

Four barriers stand in your way, and each needs a specific item:

Barrier	What you need	Where to look
Boarded door	Crowbar	North-west room
Locked door	Key	Behind the boarded door
Chained gate	Pliers	Behind the locked door
Padlocked exit	Padlock Key	South-middle room

Tips

Read the notes on the tables for hints.
Walking is quiet. Running is loud. She hears sprinting from far away.
Breaking boards and cutting chains makes noise too, so be ready to move.
Crouch (C) to be harder to spot when she is nearby.
If she catches you, you lose a day and wake up in the hallway. Your items and opened doors stay. Lose all 5 days and it's game over.
Your flashlight flickering is a warning sign.
🕹️ Controls
Action	Desktop	Mobile / Touch
Move	W A S D or Arrow keys	Left-thumb floating joystick
Look	Mouse	Drag on the right side of the screen
Sprint	Shift	Hold 🏃
Crouch / sneak	C (toggle) or Ctrl (hold)	🧎 button (toggle)
Flashlight	F	🔦 button
Interact / pick up	E or Space	E button, or tap the on-screen prompt
Pause / menu	Esc, Tab or P	⏸ button
Controls help	H	❔ button
Mute	M	🔊 button

Touch mode turns on automatically on touch devices. You can also switch it on or off in the Pause menu → Touch controls checkbox. The pause menu also has a look sensitivity slider.

Mouse tip: click the game view to capture the mouse. Press Esc to release it, and the game pauses so you can use the menu buttons.

🚀 Run Locally

No build tools are required.

Option 1: open the file

Download or clone this repository.
Open index.html in a modern browser (Chrome, Edge, Firefox, Safari).

Option 2: simple local server (recommended if your browser blocks something)

bash
# Python 3
python -m http.server 8000
# then open http://localhost:8000

An internet connection is needed on first load to fetch Three.js and the Creepster font from CDNs.

🌐 Deploy to GitHub Pages
Make sure the game file is named index.html in the root of the repo.
Push to GitHub.
Go to Settings → Pages.
Under Build and deployment, choose Deploy from a branch, select main and / (root), then Save.
After a minute, your game is live at https://<your-username>.github.io/<repo-name>/.

It also deploys as-is on Netlify or Vercel (drag and drop the folder, no build command).

🧱 Project Structure
hush-house/
├── index.html      # The entire game: HTML, CSS and JavaScript
└── README.md
🧠 How It Works

The code in index.html is organised into labelled sections:

Section	What it does
Map	An ASCII grid defines walls, floors, doors, barriers and the exit. Items and notes are placed on table cells
Renderer and lights	Three.js scene, fog, ambient light, a shadow-casting spotlight attached to the camera (the flashlight), and flickering candle lights
Procedural textures	Wallpaper, wood planks, plaster and doors are drawn on <canvas> and used as textures and bump maps, so no image files are needed
House builder	Generates wall meshes, doors, tables, boarded windows, item models and dust particles from the map
Enemy	A low-poly figure built from primitive shapes (cone, spheres, cylinders), animated in code
Audio	Web Audio API generates the drone, wind, creaks, footsteps, heartbeat and stings
Input	Keyboard, mouse (Pointer Lock), and touch (floating joystick, look zone, action buttons) with smoothed movement and look
Interaction	Finds the nearest object in front of the player and shows context prompts
Enemy AI	States: patrol (random rooms), investigate (noise), chase (line of sight). Uses breadth-first search on the grid
Game loop	Updates the player, enemy, audio, camera and lighting each frame
🛠️ Tech Stack
HTML5, CSS3, vanilla JavaScript
Three.js r128 (via cdnjs)
Web Audio API
Pointer Lock API and Touch Events
LocalStorage (settings only)
⚠️ Known Limitations
A first release: one map, one enemy, no hiding spots yet.
The enemy model is made from basic shapes rather than a detailed mesh.
Performance depends on your GPU, because the flashlight casts real-time shadows.
Pointer Lock may be restricted when the game is embedded in an iframe. In that case, click and drag to look.
🗺️ Roadmap Ideas
Hiding spots (wardrobes, beds)
Multiple floors and a bigger house
More items and puzzles
Difficulty modes
Better enemy model and animations
Background music
