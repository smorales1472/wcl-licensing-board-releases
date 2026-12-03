# WCL Licensing Board — releases

Published Windows installers for the **WCL Licensing Board**. Installed apps check this
repo for updates, so it must stay **public** — `electron-updater` reads it without a token.

Source lives in the private [`wcl-licensing-board`](https://github.com/smorales1472/wcl-licensing-board)
repo. Bumping `version` in its `package.json` on `main` builds the installer on a GitHub
Windows runner and publishes it here as a release (`WCL-Licensing-Board-Setup-<version>.exe`
plus `latest.yml`).

Nothing here contains employee licensing data — the board loads an NMLS export dropped on
it, or a `licensing-data.json` on a share named by `config.json` → `dataFile`.

## Install
Download the newest `WCL-Licensing-Board-Setup-*.exe` from
[Releases](https://github.com/smorales1472/wcl-licensing-board-releases/releases) and run it.
It installs per-user with a desktop shortcut and updates itself from then on.
