# Friday Night Funkin' — Browser Launcher

This repository hosts an **unofficial launcher** for the official Friday Night Funkin' HTML5 game.

## Play

Open the deployed GitHub Pages site and select **Play the Game**. The button opens the official game page:

- [Official Friday Night Funkin' page on itch.io](https://ninja-muffin24.itch.io/funkin)
- [Classic Newgrounds web demo](https://www.newgrounds.com/portal/view/770371)

The official itch.io listing identifies HTML5 as a supported platform.

## Enable GitHub Pages (one-time setup)

GitHub does not allow the repository's default Actions token to create the Pages site automatically. Enable it once:

1. Open [Repository Settings → Pages](https://github.com/idkeman/Something-something-fnf/settings/pages).
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Save the setting.
4. Open the [Actions tab](https://github.com/idkeman/Something-something-fnf/actions) and rerun the failed **Deploy browser launcher** workflow, or push a new change to `index.html`.

After a successful run, the launcher will be available at:

https://idkeman.github.io/Something-something-fnf/

## Why this repository does not contain the game build

The [Funkin source repository](https://github.com/FunkinCrew/Funkin) makes its source code available under Apache 2.0. However, the separate [official assets license](https://github.com/FunkinCrew/funkin.assets/blob/main/LICENSE.md) says the original art, visual assets, audio, sound effects, music, and other creative content are proprietary and may not be publicly distributed by anyone other than the copyright owner.

Because GitHub Pages is public, this repository does not download, compile, or republish those protected assets. The launcher sends players to the official host instead.

## Credits and legal

Friday Night Funkin' is created by The Funkin' Crew Inc. This repository is an independent fan-made launcher and is not affiliated with or endorsed by The Funkin' Crew Inc. All game trademarks and proprietary game content remain with their respective owners.

- [Official game source code](https://github.com/FunkinCrew/Funkin)
- [Official game page](https://ninja-muffin24.itch.io/funkin)
- [Official assets terms](https://github.com/FunkinCrew/funkin.assets/blob/main/LICENSE.md)
