# Nilakanta: Blue Flower Bouquet

A 3D bouquet of blue roses and lilies made of about 188,000 points of light. The points start scattered in the dark, then swirl together into flowers, wrapping paper, and a ribbon while two butterflies fly around them.

Every flower is drawn with math in the browser. There are no 3D models or image files.

**[Live demo](https://nilakanta.vercel.app/)**

<p align="center">
  <img src="docs/gambar/preview.webp" width="460" alt="Animation of scattered points of light forming a blue flower bouquet">
</p>

## How the bouquet forms

| 1. Scattered | 2. Gathering | 3. Blooming | 4. Complete |
|:---:|:---:|:---:|:---:|
| <img src="docs/gambar/stage-1.webp" width="210" alt="Points scattered across the screen"> | <img src="docs/gambar/stage-2.webp" width="210" alt="The wrapping paper and ribbon taking shape"> | <img src="docs/gambar/stage-3.webp" width="210" alt="The roses and lilies taking shape"> | <img src="docs/gambar/stage-4.webp" width="210" alt="The finished bouquet with its message"> |

The bouquet builds from bottom to top in about 6 seconds. Then the message "Untukmu" ("For you") fades in.

## Controls

| Action | Result |
|---|---|
| Drag with a mouse or finger | Rotate and tilt the bouquet |
| Mouse wheel | Zoom in and out |
| **Ulangi** ("Replay") button | Play the animation again |

When you let go, the bouquet keeps turning slowly by itself.

| Tilted view | Close-up |
|:---:|:---:|
| <img src="docs/gambar/rotate.webp" width="420" alt="The bouquet tilted to show the lilies on top"> | <img src="docs/gambar/close-up.webp" width="420" alt="Close-up of a rose where each point is visible"> |

## What is in the bouquet

- 15 roses with 17 petals each, and 7 lilies with 6 petals each
- Small five-petal flowers, white filler flowers, and 14 leaves
- Three layers of pleated wrapping paper, tied with a satin ribbon and bow
- Two butterflies with flapping wings, and 700 drifting sparkles

Small details are random, so the bouquet is slightly different on every visit.

## Run locally

There is nothing to install or build.

```bash
git clone https://github.com/Devjack404/Buket-Bunga-Biru.git
cd Buket-Bunga-Biru
```

Open `index.html` in a browser that supports WebGL. You need an internet connection because Three.js is loaded from a CDN.

## Make it your own

Everything is in `index.html`. Search for the text in the middle column to find the right place.

| To change | Search for | Notes |
|---|---|---|
| The message | `<h1>Untukmu</h1>` | For example, a person's name |
| Rose colors | `const ROSES` | `dark` is the center, `light` is the petal edge. Only the first and third colors are used |
| Lily colors | `const mid` | `mid` is the petal, `tip` is its end |
| Wrapping paper colors | `const PAPERS` | One color for each of the three layers |
| Background | `radial-gradient` | Normal CSS colors |
| Number of points | `const D` | Lower it if the animation is slow |
| When the message appears | `t > 6.5` | In seconds |

Colors in the script are red, green, and blue values from 0 to 1, not 0 to 255. For example, `[0.42, 0.68, 1.0]` is light blue.

## How it works

1. **Build the shapes.** Functions such as `rose()`, `lily()`, `leaf()`, and `floret()` calculate the position, color, and size of every point.
2. **Arrange the flowers.** They are spread over a dome using the golden angle, the same pattern found in sunflower seeds, so they are spaced evenly.
3. **Animate on the GPU.** Each point gets a random starting position and a delay. A vertex shader moves it into place, which keeps the animation smooth with this many points.
4. **Fly the butterflies.** Their wings are updated in JavaScript on every frame while they circle the bouquet.

**Small screens:** when the shorter side of the window is under 700 pixels, the page uses about 125,000 points.

**Reduced motion:** if the device asks for less motion, the page opens with the finished bouquet and does not turn it automatically. The butterflies and sparkles still move.

## Built with

- HTML, CSS, and JavaScript
- [Three.js](https://threejs.org/) r128
- GLSL shaders
- Hosted on [Vercel](https://vercel.com/)

## Project structure

```
index.html     the whole page: styles, shapes, shaders, and controls
docs/gambar/   images for this README
```
