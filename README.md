# Painterly Lapmlight

A web application that renders a 3D lantern scene as a painting, built using React Three Fiber (R3F) and Three.js (WebGPU / TSL).

The scene is modeled and light-baked in Blender, including the lantern's own glow, then painted in real time with an anisotropic Kuwahara filter and hand-drawn-style outlines. Moving the cursor leaves brush strokes on the canvas.

## Demo

- [View Demo](https://painterly-lamplight.vercel.app/)

## Getting Started

### Prerequisites

- Node.js
- A browser with WebGPU support (add `?webgl` to the URL to fall back to WebGL2)

### Installation

1. Install dependencies
```
npm ci
```

2. Start the development server
```
npm run dev
```

3. Open ```http://localhost:5173``` in your browser.

## 3D Assets

The Blender source file is in `_3d_assets/Models.blend` (Blender 5.2).
