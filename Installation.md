# Installation

*[Italiano](Installazione)*

## Requirements

- Windows 10 or 11, 64-bit.
- Assetto Corsa EVO installed through **Steam** (the app finds it in your Steam libraries, or you choose its
  folder).
- A graphics card that runs the game is more than enough. The editor works on 4096×4096 textures, the size the
  game's liveries use; it needs about 1-2 GB of video memory.
- About 600 MB of disk space, almost all of it for the prepared cars (about 550 MB).

## Install

1. Download `AceLiveryTool-<version>-setup.exe` from [Releases](https://github.com/agastal/AceLiveryTool-Release/releases/latest).
2. Run it. It installs for your Windows user only: no administrator rights are asked.
3. The setup is not code-signed, so Windows SmartScreen may show "Windows protected your PC". Choose
   **More info → Run anyway**. Each release lists the setup's SHA-256 (`SHA256SUMS.txt`) and a Microsoft Defender
   scan of that exact file (`antivirus.txt`).

## First start: preparing the cars

The app ships no part of the game. On first start it shows **Preparing the cars**: click **Prepare the cars from
the game**. It reads the 71 cars from your installation's `content.kspkg` (bodies with their wheels, and the UV
layout of each body) and keeps them in `%LOCALAPPDATA%\ace-livery-tool\cars`. It takes about a minute; the window
shows what it is doing, then the editor opens on a car.

The panel shows the game folder it reads from (*Game: …*). If the game is not in your Steam libraries, or you have
more than one copy, click **Choose the game folder…** and pick the *Assetto Corsa EVO* folder (the one with
`content.kspkg` in it). The app remembers it.

Do it again after a game update that changes the cars: in the **Car** list of the top bar, choose **Prepare the
cars again from the game…**.

When a new version of the app needs more from the cars (0.2.0 reads their parts, for the **Parts** tool), it
prepares them again by itself at its first start, with a note in the panel. If the game cannot be found then, the
editor opens with the cars it has; **Later** skips it until the next such version.

## Uninstall

Windows Settings → Apps → ACE Livery Tool → Uninstall. The prepared cars stay in
`%LOCALAPPDATA%\ace-livery-tool`: delete that folder too to free the space. Your liveries in
`Saved Games\ACE\ExternalLiveries` and your project files are never touched.
