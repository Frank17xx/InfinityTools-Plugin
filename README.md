# InfinityTools Steam Plugin

Adds two buttons to Steam store app pages next to "Punto de encuentro":

- **Reiniciar Steam**
- **Añadir con InfinityTools**

## Features

- Buttons appear on `/app/<id>` pages while the InfinityTools app is running.
- **Añadir con InfinityTools** opens the **"Seleccionar Fuente de Descarga"** modal with a checking state and the available sources.
- **Reiniciar Steam** closes and reopens Steam, leaving the store ready to use the plugin again.
- Selecting a source opens InfinityTools on **Herramientas** with that game selected.
- Works with or without Millennium.

## Install

Installed by the launcher from this release. The installer creates a `.cef-enable-remote-debugging` junction next to `steam.exe`, so Steam enables its debugging port automatically.

## Assets

- `plugin.zip` — store-page frontend
- `winmm.dll` — 32-bit loader with the script built in
