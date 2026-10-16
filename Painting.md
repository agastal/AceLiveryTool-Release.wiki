# Painting

*[Italiano](Dipingere)*

## The screen

- **Top bar**: the *File*, *Edit* and *App* menus, undo/redo, the **Car** you are working on.
- **Sidebar**: **Body** or **Windows** (the windscreen banner, only on the cars that have one: mostly race cars),
  the tools, the layers, the selected layer's settings, the base coat and, last, **Export to the game…**.
- **UV view** (top right of the car): shows the texture you are building, flat, as the game will read it.

## Moving around

| | View tool | Brush, Eraser, Place, Parts |
| --- | --- | --- |
| Turn | left button | right button |
| Zoom | wheel | wheel |
| Pan | right or middle button | middle button |

## Tools

The tool buttons are icons: two turning arrows, a brush, an eraser, four arrows, a selection with a pointer.
Hover one for its name and key.

- **View** (V): turns the car; nothing is painted.
- **Brush** (B) and **Eraser** (E): paint on the selected *paint* layer, straight on the car. The brush is a sphere
  in 3D: a stroke goes across doors, fenders and bumpers without seams, even where the UV layout splits them. It
  paints only the side of the panel facing you.
- **Place** (M): click or drag on the car to put the selected image or text there.
- **Parts** (P): click a part of the car (the hood, a door, a bumper…) and the selected layer shows only there;
  Shift+click hides a part again. The first click gives the layer a mask; hidden parts are red on the car while the
  tool is on. The status line names the part under the pointer.
  - **Whole part**: the whole door, hood or bumper as the game moves it (on some race cars the hood is the whole
    front, fenders included). Without it, or on the body shell (roof, sides, fenders), a click takes one piece.
  - **The other side too**: the matching part on the other side of the car as well.

  Then **Fill with the brush colour**, the brush, images and texts of that layer stay inside the parts. See
  [Layers](Layers#masks).

Some parts stay in the colour you chose for the car in the game's garage (on a few cars a wing or some trims): an
External Livery does not reach them, so the editor shows them in grey and does not paint them.

## Brush settings

- **Colour**, **Radius** (in centimetres on the car; `[` and `]` change it), **Opacity**.
- **Tip**: **Round** (with **Hardness**), **Spray** (speckles: **Density** and **Grain** in millimetres) or
  **Stamp** (star, square, stripe, splat, or **Load…** any image: its transparent parts, or light parts if it has no
  transparency, do not paint).
- **Variations**: **Spacing** between dabs, **Rotation**, **Follows the stroke**, **Random rotation**, **Random
  size**, **Scatter**.
- **Left/right symmetry**: every dab is painted on the other side of the car too.

Within one stroke the paint does not build up past its opacity: go over it with a new stroke to darken it.

## Undo

Ctrl+Z and Ctrl+Y (or *Edit*, or the arrows in the top bar) undo and redo every change: strokes, fills, masks,
layers added, moved or deleted, settings. The last 12 painting operations can be undone (each keeps a full copy of
the layer in video memory); other changes have no such limit.
