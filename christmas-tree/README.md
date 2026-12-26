# 🎄 Christmas Tree of Sentences

A 3D **Christmas tree written in "Merry Christmas"** across **26 languages**, where every branch and twig is a curved sentence rendered directly onto a Three.js shader ribbon.

## ✨ Features
- **Multilingual typography atlas** mapped along arc-length curves for the trunk, ringed branches, and drooping twigs
- **Live handwriting reveal** with a warm glowing "pen" tip tracing each sentence from bottom to top
- **Twinkling fairy lights & glowing topper star** triggered automatically once the tree finishes writing
- **Dropping gifts & falling snow** with eased animations and soft radial flakes
- **Post-processed bloom** via `EffectComposer` + `UnrealBloomPass`

## 🚀 How to Run
Open `index.html` in any modern desktop or mobile browser. *(Requires an internet connection to load Three.js from the CDN.)*

### Controls
| Input | Action |
| :--- | :--- |
| Drag | Rotate camera around the tree |
| Scroll | Zoom in / out |
| **Write it again** button / `R` | Replay the full build animation |
| `Space` | Pause / resume animation & snow |
