# Friday Night Funkin' — Browser Launcher

This repository hosts an **unofficial launcher** for the official Friday Night Funkin' HTML5 game.

## Play

Open the deployed GitHub Pages site and select **Play the Game**. The button opens the official game page:

- [Official Friday Night Funkin' page on itch.io](https://ninja-muffin24.itch.io/funkin)
- [Classic Newgrounds web demo](https://www.newgrounds.com/portal/view/770371)

The current official itch.io listing identifies HTML5 as a supported platform and provides the hosted game experience.

## Why this repository does not contain the game build

The [Funkin source repository](https://github.com/FunkinCrew/Funkin) makes its source code available under Apache 2.0. However, the separate [official assets license](https://github.com/FunkinCrew/funkin.assets/blob/main/LICENSE.md) says the original art, visual assets, audio, sound effects, music, and other creative content are proprietary and may not be publicly distributed by anyone other than the copyright owner.

Because GitHub Pages is public, this repository does not download, compile, or republish those protected assets. The launcher sends players to the official host instead.

## GitHub Pages deployment

A GitHub Actions workflow deploys `index.html` to GitHub Pages whenever the launcher or its workflow changes on `main`.

If Pages has not been enabled for the repository yet, the workflow attempts to enable it using the repository's Actions token. You can view deployment status under **Actions**.

## Credits and legal

Friday Night Funkin' is created by The Funkin' Crew Inc. This repository is an independent fan-made launcher and is not affiliated with or endorsed by The Funkin' Crew Inc. All game trademarks and proprietary game content remain with their respective owners.

- [Official game source code](https://github.com/FunkinCrew/Funkin)
- [Official game page](https://ninja-muffin24.itch.io/funkin)
- [Official assets terms](https://github.com/FunkinCrew/funkin.assets/blob/main/LICENSE.md)
