# Fallen Angel: a mojulo demo

The first two levels of *Fallen Angel*, made with [mojulo](https://github.com/zombico/mojulo). Lucien, a disgraced
angel in a long pale coat, fights down the main street of a gothic old town at night to the warden on its square,
then through the church door into the cathedral and its knight.

**Play it:** https://zombico.github.io/fallen-angel-mojulo-demo/

## The levels

1. **The old town.** One street walked from its head into the church square, barricaded off from the lanes around it
   and lit by its lanterns under the moon. A ravager waits at the street's head; the market street fills with the dead
   and then the infernal brood (hellhounds and a hell-boar); the warden, a winged bull of the pit that breathes fire,
   holds the square behind hellhounds and skeleton archers.
2. **The cathedral.** A duel in the narthex, the nave in three waves of the dead, and the knight in the sanctuary.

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

Sound starts on your first key press or click. The game is about 105 MB in all (each level loads its own part) and loads
three.js from a CDN. A desktop browser with a graphics card plays it best.

## What's here

- `index.html`: the game's front page; pick a level, or play from the town.
- `levels/`: one page per level.
- `assets/`: the figures, the world geometry and the music the levels share.
- `recipe/`: the recipes everything here is made from (`recipe/game.json` and one per level).
- `.nojekyll`: serve the files as they are.
