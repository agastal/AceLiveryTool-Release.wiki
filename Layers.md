# Layers

*[Italiano](Livelli)*

The livery is a stack of layers, the top one over the others. Click a layer to select it, tick it to show or hide
it; **▲ ▼** move it, **Duplicate** (two sheets) and **Delete** (the bin) do what they say.

The buttons below the list are icons: a brush, a T, a picture and a grid with a small **+** add a Paint, Text,
Image or Texture layer. Hover a button to see its name.

<table><tr>
<td valign="top"><img src="https://github.com/agastal/AceLiveryTool-Release/raw/main/media/panel-en.png" alt="The sidebar with the buttons numbered" width="374"></td>
<td valign="top"><ol start="9">
<li><b>Visible</b>: the box shows or hides the layer.</li>
<li><b>+ Paint</b>: a new layer to paint on.</li>
<li><b>+ Text</b>: text to place on the car.</li>
<li><b>+ Image</b>: a logo or picture (PNG, JPG, SVG).</li>
<li><b>+ Texture</b>: a whole texture already drawn on the UV template.</li>
<li><b>Move up · down</b>: the order of the layers: the top one covers the others.</li>
<li><b>Duplicate</b>: copies the selected layer.</li>
<li><b>Delete</b>: deletes the selected layer (Ctrl+Z brings it back).</li>
</ol></td>
</tr></table>

## Kinds of layer

- **+ Paint**: an empty layer for the brush and the eraser. **Fill with the brush colour** covers it all (with a
  mask, only where the mask shows).
- **+ Text**: text placed on the car. Write it in the box (several lines are fine), choose the **Font** (or
  **Load…** a .ttf, .otf or .woff), **Bold**, **Italic**, **Colour**, **Outline** and its width, **Letter spacing**.
  **Warp** bends it as in Illustrator (**Arc**, **Arch**, **Bulge**, **Flag**) and **Bend** says how much, from
  -100% to 100% (negative bends the other way).
- **+ Image**: a PNG, JPG or SVG placed on the car: a logo, a number, a sponsor. It is projected on the body like a
  sticker, across panels and curves.
- **Shape**: a figure drawn with the **Shape** tool (S): it stays editable, points, colour and fill (see
  [Painting](Painting#tools)).
- **+ Texture**: a whole texture already drawn on the UV layout elsewhere (in an image editor). **Alpha cut**
  makes clear the pixels less opaque than the cut, for example the layout's lines left in an exported PNG.

Every car starts white, with the **UV template** (the body's UV layout as white lines: a guide, hidden at first,
that shows on the car but is never exported) and an empty **Paint** layer. The game's own liveries are not
offered as a starting point.

## Placing images and text

With the **Place** tool, drag on the car: the image follows the surface. In the layer's settings, **Width** (in
centimetres) and **Rotation** (or, on the car, **Shift** + drag to resize and **Ctrl** + drag to turn); **On the other side too (symmetry)** repeats it on the other side as a mirror
image, as the car is; **Readable on the other side (not mirrored)** flips it back there, so that writing reads
(on by default for text, off for images); **Mirror the image** flips it.

## Layer settings

- **Opacity** and **Blend**: Normal, Multiply, Screen, Overlay.
- **Material**: the layer's own **Roughness**, **Metallic** and **Clear coat**: a matte stripe on a glossy car, a
  chrome logo. They go to the game with the livery.

## Masks

**Add mask** to hide parts of a layer without erasing them. Tick **Paint the mask**: now the brush hides and the
eraser shows, and the hidden parts are red on the car. **Invert** swaps them, **Remove** drops the mask. A fill with
a mask is the quickest way to paint a clean area.

The **Parts** tool (P) makes the mask with a click: the hood, a door, a bumper show, the rest is hidden; its
**Pen** mode with a path you draw, its **Colour** mode from a colour already painted (see [Painting](Painting#tools)). A mask made this way can be touched up with **Paint the mask** like any other.

## Base coat

Under all the layers is the **Base coat**: its **Colour** shows wherever the livery is clear, with its own
**Roughness**, **Metallic** and **Clear coat roughness**. A livery can be only a base coat: hide every layer and
choose the colour. The export bakes it into the livery, so the car in the game shows it whatever paint it has in
the garage.

## Windows

On the cars whose body has a windscreen banner (mostly race cars), **Windows** at the top of the sidebar paints it,
with the same tools and layers. The other cars show only **Body**.
