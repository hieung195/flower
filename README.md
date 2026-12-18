# Flower

A Python/Pygame animated tulip bouquet, with a live desktop browser build using Pygbag and WebAssembly. The web runtime is under `runtime/`. A compressed, muted video loop appears immediately on phones to keep playback smooth and avoid the heavier WebAssembly renderer. Desktops transition from this preview to the live renderer when it is ready. The preview has no player controls.

## Run the Python version

```bash
python3 -m pip install numpy pygame
python3 tulip_bouquet.py
```

## Browser version

Open `index.html` locally or deploy the project to Vercel as a static site. Desktop browsers run the Python/Pygame renderer with WebAssembly. The first visit downloads the Pygbag runtime and NumPy/Pygame packages in the background, and the live canvas replaces the video preview when ready. Phone layouts use a small, seamless video loop instead.

Rebuild the browser package with `python3 -m pygbag --build --PYBUILD 3.13 --ume_block=0 --CONSOLE 0 webapp`.
