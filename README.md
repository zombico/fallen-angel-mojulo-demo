# Fallen Angel: a mojulo demo

The opening level of *Fallen Angel*, made with [mojulo](https://github.com/zombico/mojulo): Lucien, a disgraced angel,
fights his way through the Devil's Neon, a dive bar whose regulars turn out to be monsters.

**Play it:** https://zombico.github.io/fallen-angel-mojulo-demo/

## Controls

| | |
|---|---|
| W / S | run |
| Z | walk |
| A / D | turn |
| Space | jump (hold it in the air in Halo form to glide) |
| Click | light attack |
| Right-click | heavy attack |
| Ctrl + Right-click | push kick |
| R | switch between fists and sword |
| B | Halo transformation (when the meter is full) |

Sound starts on your first key press or click (the speaker button, bottom right, mutes it). The page is about 9 MB and
loads three.js from a CDN. A desktop browser with a graphics card plays it best.

## What's here

- `index.html`: the page. It fetches `devils-neon-0.bin`, the level's script gzipped, and runs it.
- `.nojekyll`: serve the files as they are.
