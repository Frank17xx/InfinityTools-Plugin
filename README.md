# InfinityTools Steam Plugin

Store-page plugin for InfinityTools. Intended for use with the InfinityTools launcher releases.

## Release assets

- `plugin.zip` — frontend (`public/infinitytools.js`)
- `winmm.dll` — 32-bit loader; the store script is compiled inside it, so no extra JS file is needed

## Install

Copy `winmm.dll` into your Steam folder and restart Steam. The loader injects the **"Añadir vía InfinityTools"** button into store pages (`/app/<id>`). Clicking it opens `infinitytools://install/<appid>`, and the launcher opens Herramientas with that game.

The source list is empty until a manifest API is configured; no automatic download yet.
