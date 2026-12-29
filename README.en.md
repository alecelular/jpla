# JPLA v2 · PCB editor

*[Versión en español](README.md)* · [Full help](HELP.en.md) · [Changelog (Spanish)](CAMBIOS.md)

A printed circuit board (PCB) editor in **a single HTML file**. Nothing to install, no server needed, and it works offline in a modern browser, including phones and tablets. An **AppImage** for Linux is also available. **The interface and built-in help are available in Spanish and English.**

![JPLA v2](docs/captura.png)

## Real example: from screen to board

| Design | Assembled board |
|---|---|
| ![Copper layer in the editor](ejemplos/pqe41d/cobre-editor.png) | ![Assembled board](ejemplos/pqe41d/4-con-esp32.jpg) |

**[See the PQE41D example](ejemplos/pqe41d/README.md)** (in Spanish): `.jpla` file, connections and assembly photos.

## Another example: the Alarma Microbio board

The one in the screenshot above: **[MICRO17](ejemplos/micro17/README.md)** (in Spanish), with `.jpla` file, Gerber and connections. The full project is at [AlarmaMicrobio](https://github.com/alecelular/AlarmaMicrobio).

## Getting started

### In the browser (any system)

1. Download [`jpla-v2.html`](jpla-v2.html) (**Download raw file** button on GitHub).
2. Open it in your browser.
3. Press **F1** for help.

### As a Linux app (AppImage)

For 64-bit PCs (x86_64). **Uses Google Chrome, Chromium, Brave, Edge or Vivaldi; if none is found, it opens the default browser.** Tested on Ubuntu 20.04.

1. Download **[JPLA-v2-x86_64.AppImage](https://github.com/alecelular/jpla/releases/download/v2.0/JPLA-v2-x86_64.AppImage)** (also listed under [Releases](https://github.com/alecelular/jpla/releases/tag/v2.0)).
2. Make it executable: right click → **Properties** → **Permissions** → allow executing as a program. Or in a terminal:

   ```bash
   chmod +x JPLA-v2-x86_64.AppImage
   ```

3. Double-click it or run `./JPLA-v2-x86_64.AppImage`.

If it does not start on a newer distribution and the message mentions **FUSE**, install `libfuse2` (Ubuntu 22.04: `sudo apt install libfuse2`; 24.04: `sudo apt install libfuse2t64`).

## Features

- **Ground plane** and **DRC** (clearance check).
- Spanish and English interface and help.
- Bottom copper, top copper and silkscreen layers, with metric and imperial grids.
- Through-hole and SMD pads, DIP packages, 45° or free-angle tracks and copper text.
- Module and component library (Arduino, ESP8266/ESP32, Z80, terminal blocks, relays and more), extendable with your own.
- Track auto-routing (**R** key) and clearance trimming.
- **Anti-track**: a stroke that removes copper wherever it passes.
- Exports **Gerber RS-274X + Excellon**, **SVG**, 1:1 printing, **KiCad** and a connection list.
- Opens Gerber + drill files, two-layer `.kicad_pcb` and, experimentally, old DOS designs (`.PLA` / `.PCB`).

## Your data

The program always starts with an empty sheet. **Use the Save button** to keep your boards as `.jpla` files; the browser only remembers the loaded library and your preferences.

## Before manufacturing

Always check the Gerber files in an independent viewer and compare a 1:1 printout with your parts. The program comes with no warranty.

## Support the project ☕

JPLA is available with no feature restrictions, but it is **not released as free/open-source software**. If you find it useful, a contribution is requested:

| Use | Contribution |
|---|---|
| Personal | at least **1 cafecito** |
| Commercial | **10 cafecitos** |

**[☕ Buy me a cafecito](https://cafecito.app/rsp148)**

## Author

**Alejandro F. Fernández (alecelular)**, from Buenos Aires, Argentina.
Contact: [nanoosciloscopio@gmail.com](mailto:nanoosciloscopio@gmail.com)

## License

Copyright © 2026 Alejandro F. Fernández. See [LICENSE](LICENSE) (in Spanish).
