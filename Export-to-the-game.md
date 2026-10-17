# Export to the game

*[Italiano](Esportare-nel-gioco)*

Assetto Corsa EVO takes your liveries as **External Liveries**: a folder in `Saved Games\ACE\ExternalLiveries\`,
linked to **one car of your garage** (not to the car model).

## Before the first export: save the car in the garage

1. In the game, open the car in the garage with a **base trim**. Special editions that come with a factory livery
   (for example the GR86 Trueno and Hakone Editions) do not take external liveries. A few cars have no trim that
   does.
2. Save its configuration. Only then the car exists in your garage files, and the app can link a livery to it.

## Exporting

**Export to the game…** (the orange button at the top right, *File → Export to the game…*, Ctrl+E) opens a small window:

- **Livery name**: the name of the livery's folder. The game does not show it: you recognise the livery by its
  look.
- **Garage car**: your saved cars of this model, as *trim · saved on date*. The app picks the newest one whose trim
  takes liveries. It warns when the trim does not take them, and when the car is already linked to another livery.
- **Export**: writes the livery in a few seconds.

The game shows **one** livery per garage car:

- If the car is already linked to a livery, the window proposes that livery's name: exporting replaces it.
- With another name, the first click says so; a second click on **Export** turns the old livery off (see
  *Managing the liveries*: it is kept and can be turned on again) and exports the new one.
- To keep both liveries on, give each its own garage car: in the game save another configuration of the same car
  in the garage (a second car in *My Cars*), then choose it in **Garage car**.
- A folder of the same name that already exists is replaced only after a second click on **Export**.

The folder holds `external_livery.json` and PNG textures: `EXT_Skin_C.png` (the colours, over the base coat),
`EXT_Skin_R.png`, `EXT_Skin_M.png` and `EXT_Skin_CC.png` (roughness, metallic and clear coat of every layer),
`EXT_Skin_CR.png` (clear coat roughness), `EXT_Skin_D.png` (all black), and `EXT_Banner_C.png` for the cars with a
windscreen banner, when you painted one.

## Seeing it in the game

1. **Restart the game**: it reads External Liveries only when it starts. Do it after every export.
2. Open the car in the **Paint Shop** and pick the livery. The first time it has to be chosen by hand.
3. The garage picture of the car updates when you save its configuration again (for example change the race number and confirm): the game redraws it only then.

Parts in the garage's own colour (on some cars a wing or a few trims) keep that colour: an External Livery does
not reach them.

## Managing the liveries

*File → Manage liveries…* lists every livery in `Saved Games\ACE\ExternalLiveries` (all cars, or one car chosen in
**Car**), with a preview, the car it is linked to (or *car no longer in the garage*), date and size. It also says
when a livery was *never applied in the game*, and when *another livery is linked to the same car: the game shows
only one*. For each one:

- **Edit** opens it in the editor, also a livery not made with the app: its car opens (if you have unsaved
  changes on another car, click **Edit** a second time to confirm) and the livery becomes a layer at the bottom,
  named after it, with its colours and, when the livery has them, its roughness, metallic and clear coat maps.
  Paint over it, then **Export**: the name and the garage car are already the livery's, so it is written again in
  place. Where the livery's colour image is transparent, the export fills in the base colour. **Edit** is off
  for a livery whose car is no longer in the garage;
- **Turn off** takes it out of the game without deleting it: the app moves it to
  `Saved Games\ACE\ExternalLiveries_off`, which the game does not read, and lists it as *turned off: the game does
  not see it*. **Turn on** puts it back (the game sees it at its next start); it is refused while another livery on
  the same car is on, since the game would show only one. This is how to switch between two liveries of one car;
- the **folder** button opens it in Explorer;
- the **bin** moves it to the Windows Recycle Bin: click it, then **Delete?** to confirm. It can be restored from
  the Recycle Bin.

**Open the liveries folder** opens `Saved Games\ACE\ExternalLiveries` in Explorer.
