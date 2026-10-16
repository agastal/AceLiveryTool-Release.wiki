# Painting

*[Italiano](Dipingere)*

## The screen

- **Top bar**: the *File*, *Edit* and *App* menus, undo/redo, the **Car** you are working on.
- **Sidebar**: **Body** or **Windows** (the windscreen banner, only on the cars that have one: mostly race cars),
  the tools, the layers, the selected layer's settings, the base coat and, last, **Export to the game…**.
- **UV view** (top right of the car): shows the texture you are building, flat, as the game will read it.

## Moving around

| | View tool | Brush, Eraser, Place |
| --- | --- | --- |
| Turn | left button | right button |
| Zoom | wheel | wheel |
| Pan | right or middle button | middle button |

## Tools

- **View** (V): turns the car; nothing is painted.
- **Brush** (B) and **Eraser** (E): paint on the selected *paint* layer, straight on the car. The brush is a sphere
  in 3D: a stroke goes across doors, fenders and bumpers without seams, even where the UV layout splits them. It
  paints only the side of the panel facing you.
- **Place** (M): click or drag on the car to put the selected image or text there.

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
