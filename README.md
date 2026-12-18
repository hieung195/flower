# Flower

A Python/Pygame animated tulip bouquet, with a live browser build using Pygbag and WebAssembly. The web runtime is under `runtime/`. A compressed, muted video preview appears immediately while the browser downloads and starts the live renderer. The preview has no player controls.

## Run the Python version

```bash
python3 -m pip install numpy pygame
python3 tulip_bouquet.py
```

## Browser version

Open `index.html` locally or deploy the project to Vercel as a static site. The browser runs the Python/Pygame renderer with WebAssembly. The first visit still downloads the Pygbag runtime and NumPy/Pygame packages in the background, and the live canvas replaces the video preview when ready.

Rebuild the browser package with `python3 -m pygbag --build --PYBUILD 3.13 --ume_block=0 --CONSOLE 0 webapp`.
