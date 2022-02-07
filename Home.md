# Installation
## With CDN (Simple)
```html
<link rel="stylesheet" href="https://www.unpkg.com/@ecal-mid/mediapipe@latest/umd/css/index.css"/>
<script src="https://unpkg.com/@ecal-mid/mediapipe@latest"></script>
<script src="YOUR_MAIN_SCRIPT_HERE.js" defer></script>
```
```javascript
// classes are attached to the window
console.log(MediaPipeClient, MediaPipePlayer, MediaPipeSmoothPose, Skeleton)
```

## Or NPM (Hard)

```
npm install @ecal-mid/mediapipe@latest
```
```javascript
import { MediaPipeClient, MediaPipePlayer, MediaPipeSmoothPose, Skeleton } from "@ecal-mid/mediapipe@latest"
```
---

# Docs
The library includes these classes:
## [MediaPipeClient](wiki/MediaPipeClient)
## [MediaPipePlayer](wiki/MediaPipePlayer)
## [MediaPipeSmoothPose](wiki/MediaPipeSmoothPose)
## [Skeleton](wiki/Skeleton)