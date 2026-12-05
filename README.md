# Hillbound — Offroad Rally

A small, local-first hill-climbing driving game starring a rusty little pickup. Built as a **desktop app with Electron**; the included HTML canvas game can also be opened directly for a quick preview.

## Run the desktop game

Install [Node.js](https://nodejs.org/) (18 or newer), then in this folder:

```sh
npm install
npm start
```

Build a distributable for your current platform:

```sh
npm run dist
```

Installers and archives are written to `release/`. Build Windows, macOS, and Linux packages on their respective platforms (or use Electron Builder's documented cross-build setup).

## Play

- **D** or **→**: gas; **A** or **←**: brake / rotate backward while airborne
- **Escape**: pause; **R**: restart
- Touch controls are included for small screens.
- Collect coins and fuel cans, perform full flips, and spend coins on engine, tire, and fuel-tank upgrades in the garage.
- Best distance, wallet, and upgrades are saved locally in the app's local storage. No account or network connection is needed.

The game is an original hill-climbing tribute and is not affiliated with any other racing game.
