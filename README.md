# Yurt

## Game concept

**Title:** Yurt  
**Genre:** Physics-based building simulation

The player builds a traditional yurt from scratch using realistic physics for handling and placing parts. The goal is to assemble the entire yurt accurately and as fast as possible.

## Current progress

- [x] Core game foundation in Godot (`project.godot`, `scenes/`, `scripts/`, `assets/`)
- [x] Realistic physics for interacting with and moving objects in the scene
- [ ] Beginner tutorial mode for new players
- [ ] Improved visuals and 3D/2D appearance of tools and yurt items (initial axe asset check `axe_check.png` is in the repo, final art polish is not done)
- [ ] Game website, online multiplayer race (first to finish building the yurt), and leaderboard

## Prototype screenshots

![Yurt prototype view 1](shot1.<img width="1064" height="686" alt="IMG_5185" src="https://github.com/user-attachments/assets/28bb51f0-ab1a-4e9f-880a-79b09e97d052" />
<img width="1058" height="599" alt="IMG_5186" src="https://github.com/user-attachments/assets/78199799-5be4-4b2a-bda7-41eef4c9eb99" />
png)  
*Overview of the core building scene with active physics objects.*

![Yurt prototype view 2](shot2.png)  
*Second view showing tools and yurt elements in the current prototype.*

## How one feature works

- **File path:** `scripts/YOUR_SCRIPT.gd`
- **Controlling function / component:** `_physics_process(delta)`
- **Trigger:** Godot runs this function automatically on every fixed physics step while the scene is active.
- **How it works:** It updates forces, movement, and collisions for the tools and yurt parts according to the physics properties set in the scene.
- **What the player sees:** Objects react to gravity, weight, and contact with other parts instead of snapping rigidly into place.
- **Predicted effect of one specific change:** If the gravity scale or mass values were lowered sharply, yurt parts would bounce and drift on slight contact, making stable assembly much harder.

## Semester 2 roadmap

| Feature | Description | Priority |
| --- | --- | --- |
| Beginner tutorial | Add a guided starter mode that teaches new players the controls and build order step by step. | High |
| Visual polish for items | Upgrade models, textures, and lighting so tools and yurt parts look cleaner and more realistic. | High |
| Online multiplayer race | Let players compete online to see who finishes building a yurt first. | Medium |
| Leaderboard | Track completion times and display top players in a shared ranking table. | Medium |
| Game website | Publish a web page with game info, screenshots, downloads, and leaderboard access. | Low |
