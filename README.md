# Winter Wish

[Open the interactive Christmas card](https://shahkarhassan.github.io/winter-wish/) · [Watch the 20-second preview](https://shahkarhassan.github.io/winter-wish/Winter-Wish.mp4)

A single star winds its way up a Christmas tree. The same lights unfold into a spiral galaxy and gather into the original star every 20 seconds.

Drag to spin the tree. Tap it to scatter the lights and watch them gather again. Turn on **Music** for a bell melody generated with Web Audio.

## Make a card

Choose **Personalize**, enter your greeting and add up to five photos. **Save card** downloads a standalone HTML file you can send. Anyone with that copy can retrieve the embedded photos. The public page stays unchanged.

## Run locally

Open `index.html` in a modern browser. No dependencies or build step. The animation projects 3D points onto an HTML canvas.

For optional **Wave** controls, use HTTPS or run `python -m http.server 8000` and open http://localhost:8000. With permission, the page compares successive camera frames locally to detect motion. Tap **Wave** again to stop the camera.
