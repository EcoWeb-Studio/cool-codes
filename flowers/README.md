
---

### 2. `flowers/README.md` *(Code Sakura)*

```markdown
# 🌸 Code Sakura

An interactive 3D bonsai **cherry blossom tree** built with **Three.js** that grows procedurally out of code—all inside a single HTML file.

## 🌱 Growth Stages
1. **Skeleton** — glowing green wireframe branches grow recursively from the root
2. **Wood** — procedural bark texture wraps the trunk and main limbs with dynamic lighting
3. **Blossoms** — clusters of pink sakura flowers bloom across twigs and branch tips
4. **Petals** — 3D petals drift downward with wind sway and settle around the base

## ✨ Features
- **Single-file WebGL scene** powered by Three.js (`OrbitControls`, `UnrealBloomPass`, `ACESFilmicToneMapping`)
- **Automatic cinematic camera** that orbits, rises, and pushes under the canopy until you take over
- **Seeded procedural generation** for consistent bonsai proportions and layered pink shading
- **Stage indicator HUD** showing live progress through each phase

## 🚀 How to Run
Double-click `code_sakura.html` to open it in Chrome, Edge, or Firefox. *(Requires an internet connection once to load Three.js from the CDN.)*

### Controls
| Input | Action |
| :--- | :--- |
| Drag | Orbit around the tree (switches to manual camera) |
| Scroll | Zoom in / out |
| `R` | Replay the growth animation from the start |
| `Space` | Pause / resume |
