# Legacy Engine Archive

Pre-0.4 used a 20ms snapshot window and JS array `shift`/`push`. That jittered, allocated, and had no notion of “next frame.”

0.4 switched to `requestAnimationFrame` ticks and a fixed ring.