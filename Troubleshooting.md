# Troubleshooting

*[Italiano](Risoluzione-dei-problemi)*

**Preparing the cars says the game was not found.**
The app looks for Assetto Corsa EVO in your Steam libraries. If the game is somewhere else, click **Choose the
game folder…** and pick the *Assetto Corsa EVO* folder (the one with `content.kspkg` in it). Otherwise make sure the
game is installed through Steam, then try again.

**Preparing the cars stopped after a game update.**
An update can change how the game's files are laid out; the app then needs an update of its own. Check for updates
(*App → Check for updates*) and prepare the cars again.

**The export window lists no garage car.**
The app links a livery to a car you saved in the game's garage. In the game, open the car in the garage, save its
configuration, then open the export window again.

**My exported livery does not appear in the game.**
- Restart the game: it reads External Liveries only when it starts.
- Pick the livery by hand in the **Paint Shop**: the first time the game does not choose it by itself.
- Check the trim: special editions with a factory livery do not take external liveries (the export window warns
  about it). Save the car with a base trim and export to it.
- Check that no other livery is linked to the same car: the game shows only one. *File → Manage liveries…* marks
  them.

**My changes do not show in the game.**
Restart the game after every export. The garage picture of the car updates when you save its configuration again (for example change the race number and confirm): the game redraws it only then.

**A wing or a trim keeps its colour.**
Those parts take the colour chosen for the car in the garage: an External Livery does not reach them. The editor
shows them in grey.

**The editor is slow.**
It paints on 4096×4096 textures. Close other programs that use the graphics card; very large brushes with spray or
stamps are the heaviest.

**Windows SmartScreen does not let the setup run.**
Choose *More info → Run anyway*: the setup is not code-signed. `antivirus.txt` in the release is a Microsoft
Defender scan of that exact file, and `SHA256SUMS.txt` lets you check you have the same file.

Something else? Open an issue on this repository with what you did and what you saw.
