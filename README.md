# Lantern Keeper 🏮

**ENGR-126 Project 20d.** A 2.5D action game made in Godot 4 with GDScript.

You are the lantern keeper. Explore three rooms, light the braziers, fight off slimes, and face the Shade. All the pixel-art sprites are drawn by code, so the project has no external image files.

## Features

- 2.5D action gameplay
- Three rooms to explore
- Braziers to light
- Slime enemies
- A final boss, the Shade
- Pixel-art sprites generated entirely in code
- Plays on desktop or in the browser

## Requirements

- [Godot 4](https://godotengine.org/download), the **standard** version (not .NET)
- No Python packages and nothing to pip install. See `requirements.txt`
- For the web build: Godot 4 web export templates
- For publishing online: a free [Netlify](https://www.netlify.com) account

## Running the game

1. Open Godot 4 and click **Import**
2. Select this project's `project.godot` file
3. Click **Open**, then press **F5** (or the Play button in the top right)

## Controls

Add your controls here (movement, attack, interact). I wrote this README without seeing your project files, so fill in the real keys.

## Exporting

### Desktop (Windows)

1. **Project > Export...** and add a **Windows Desktop** preset
2. Install export templates if Godot asks
3. Click **Export Project** and choose an output folder

### Web (for Netlify)

1. Install the web export templates: **Editor > Manage Export Templates**
2. **Project > Export...** and add a **Web** preset
3. Export to a folder, naming the main file `index.html`
4. Drag that folder onto [Netlify Drop](https://app.netlify.com/drop) to get a public link

Godot web builds need to be served over HTTP, so opening `index.html` by double-clicking won't work. Test through Netlify, or a local web server.

## Project structure

Update this to match your files.

```
lantern_keeper/
  project.godot     Godot project file
  scenes/           rooms, player, enemies, UI
  scripts/          GDScript code
```

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Project won't open | Make sure you have Godot **4** standard, not Godot 3 or the .NET build |
| Web export option is greyed out | Install the web export templates from **Editor > Manage Export Templates** |
| Web build shows a blank page locally | Serve it over HTTP or test on Netlify instead of opening the file directly |
