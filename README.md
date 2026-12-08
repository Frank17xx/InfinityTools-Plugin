# InfinityTools Steam Plugin

Store-page plugin for InfinityTools. Intended for use with the InfinityTools launcher releases.

## Release assets

- `plugin.zip` — frontend (`public/infinitytools.js`)
- `winmm.dll` — 32-bit loader injected into Steam (no Millennium needed)
- `infinitytools.js` — script read by `winmm.dll` from the Steam folder

## Install

Copy `winmm.dll` and `infinitytools.js` into your Steam folder and restart Steam. The loader injects the **"Añadir vía InfinityTools"** button into store pages (`/app/<id>`). Clicking it opens `infinitytools://install/<appid>`, and the launcher opens Herramientas with that game.

The source list is empty until a manifest API is configured; no automatic download yet.
