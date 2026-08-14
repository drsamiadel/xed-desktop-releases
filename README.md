# Xedenta Desktop — Releases

Release artifacts for the Xedenta desktop app. This repository holds **no source code**;
it exists so the desktop auto-updater can read a release feed without a token.

The app source lives in the private `xed-frontend` repository.

## Feed

`electron-updater` reads `latest-mac.yml` / `latest.yml` from the latest release here.
macOS updates are delivered as `.zip` (Squirrel.Mac requirement); the `.dmg` is for
first-time manual installs.

## Installing

Download the `.dmg` for your architecture from the latest release:

- Apple Silicon — `xedenta-<version>-arm64.dmg`
- Intel — `xedenta-<version>.dmg`
