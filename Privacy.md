# Privacy

*[Italiano](Privacy-it)*

ACE Livery Tool asks for no account, e-mail or password, and sends nothing about you or your PC anywhere.

## What it connects to

- **GitHub, this repository**, and nothing else: to see whether there is a newer version (at start and once a day,
  unless switched off in the *App* menu) and to download it when you ask.

## What it reads and writes

- It reads the game's files where Steam installed them, or in the folder you choose, to prepare the cars, and
  keeps the result in `%LOCALAPPDATA%\ace-livery-tool\cars` on your PC.
- It reads the cars saved in your garage (`Saved Games\ACE\ProfileData`) to link a livery to one of them, and the
  liveries in `Saved Games\ACE\ExternalLiveries` to list them.
- It keeps its settings (language, last car, the game folder you chose, the window's place and size) in
  `%APPDATA%\com.aceliverytool.app` and `%LOCALAPPDATA%\com.aceliverytool.app`.
- It writes only there, into `Saved Games\ACE\ExternalLiveries\` when you export or install a shared livery, and
  to the project files and zips you save. Only when you install a shared livery with **Use it on my car** and a
  new car, it adds that car to your garage (a file in `Saved Games\ACE\ProfileData\…\SavedCars`). A livery you delete from the app goes to the Recycle Bin; one you turn off goes to
  `Saved Games\ACE\ExternalLiveries_off`.
- Nothing of the game is shipped with the app or sent anywhere.
