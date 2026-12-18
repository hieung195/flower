# Flower

A Python/Pygame animated tulip bouquet, with a live browser build using Pygbag and WebAssembly. The web runtime is under `runtime/`, while `video/tulip_bouquet.mp4` remains as a rendered fallback.

## Run the Python version

```bash
python3 -m pip install numpy pygame
python3 tulip_bouquet.py
```

## Browser version

Open `index.html` locally or deploy the project to Vercel as a static site. The browser runs the Python/Pygame renderer with WebAssembly, so the first visit downloads the runtime and NumPy/Pygame packages.

Rebuild the browser package with `python3 -m pygbag --build --PYBUILD 3.13 --ume_block=0 --CONSOLE 0 webapp`.
