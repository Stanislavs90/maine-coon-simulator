# Maine Coon simulator

A 3D cat game that runs in the browser, built with [three.js](https://threejs.org). You are a Maine Coon loose in a snowy cabin at Christmas.

**Play:** https://mainecoon.stanislavlabs.com

## Controls

| Key | Action |
|---|---|
| WASD or arrows | Walk (hold Shift to run) |
| Space | Jump |
| E | Use whatever is nearby |
| F or click | Swat |
| Q | Meow or chirp |
| C / V / G | Sit / loaf / groom |
| L | Laser dot |
| Drag / scroll | Look around / zoom |

Phones and tablets get a joystick and buttons.

## How it works

Everything is in `index.html`, with no build step.

- **Body:** grown at load time from capsule shapes, then turned into one smooth mesh (surface nets) with skinning weights.
- **Fur:** up to 40 instanced shell layers, with strands and coat markings drawn in the fragment shader.
- **Movement:** procedural walk and gallop, with two-bone inverse kinematics for each leg.
- **Sound:** synthesised with the Web Audio API.

three.js 0.170.0 loads from the jsDelivr CDN, so the game needs an internet connection.

## Run it locally

```
python -m http.server 8000
```

Then open http://localhost:8000.
