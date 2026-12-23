# CWAN-meta

This repository holds the generated metadata (`.ckan` files) for the Wobbly Life mod ecosystem (CWAN). The format is CKAN's.

**Please do not make pull requests.** Every file here is written by a bot from the specs in [CWAN-NetKAN](https://github.com/Wobbly-CWAN/CWAN-NetKAN). Hand edits get overwritten.

Layout: `<Identifier>/<Identifier>-<version>.ckan`. `builds.json` lists the known game builds, and `repositories.json` is the well-known repository list the client reads.

`delisted.json` lists the mods that were delisted from the catalog, with the reason (`author` or `harmful`) and the date. Their `.ckan` files are removed.

`steam-depots.json` is the exception to "written by a bot": it lists the game builds CWAN can download from Steam, by depot manifest, to make a modded copy of an older version. Maintainers add entries with `scripts/add-build <manifest id>` (manifest ids from SteamDB's history of depot 1211023). The script downloads only `version.txt` and `Game.dll` of that build, logging in by QR code, and marks whether ModdingToolkit can keep that build's saves apart. CWAN only offers builds where it can.

`client-version.json` tells CWAN which version is the newest. Maintainers edit it by hand after a release.

## Issues

Wrong metadata, a missing version or a bad install: open an issue on [CWAN-NetKAN](https://github.com/Wobbly-CWAN/CWAN-NetKAN/issues).
To add a mod, send a pull request to CWAN-NetKAN (see its README).

Everything here is CC0-1.0.
