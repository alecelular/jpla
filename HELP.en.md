<img src="img/jpla.png" width="96" align="right" alt="JPLA">

# JPLA 2.0 help

The same help built into the program (<kbd>F1</kbd> key). [Back to the introduction](README.en.md) · [Español](AYUDA.md)

## Topics

1. [What is it?](#about)
2. [Getting started](#start)
3. [Pads, tracks and text](#draw)
4. [Library](#lib)
5. [Editing and selecting](#edit)
6. [Layers and view](#view)
7. [Ground plane and DRC](#drc)
8. [Files](#files)
9. [Manufacture](#fab)
10. [Shortcuts](#keys)
11. [Creating components](#jlib)

<a id="about"></a>

## What is it?

**JPLA** is for designing printed circuit boards (PCB) and getting them ready to make at home or send to a manufacturer.

It is a single HTML file: nothing to install, no internet needed, and it works in any browser.

### What you can do

- Draw pads, tracks and texts on three layers: copper, components and silkscreen, on a millimetre grid.
- Place ready-made components from the library, or create your own.
- Fill with a ground plane and check clearances with the DRC.
- Print at 1:1 scale or export to SVG, PNG, Gerber and KiCad.
- Open KiCad and Gerber designs, and some from old DOS programs.

Authorship, version, why JPLA exists and how to support the project: **☕ About** button in the toolbar.

### Terms of use

JPLA is available with no feature restrictions, but it is **not published as free software**. If it is useful to you, a contribution is requested: personal use, at least 1 cafecito; commercial use, 10 cafecitos.


<a id="start"></a>

## Getting started

Your first board, step by step. If you make a mistake, <kbd>Ctrl</kbd>+<kbd>Z</kbd> undoes it.

**Create the board**

Press **New**, choose the shape and size, and place the outline on the sheet.

**Place the components**

With <kbd>G</kbd> (Library) pick a component from the list and click where it goes. You can also place single pads with <kbd>I</kbd> or an IC with <kbd>D</kbd> (DIP).

**Route the tracks**

Choose the **Copper** layer (<kbd>B</kbd>), press <kbd>P</kbd> and click each point of the path. <kbd>Esc</kbd> or right click ends the track.

**Add texts**

With <kbd>L</kbd> you write references on copper or silkscreen.

**Check**

Press **DRC** and then **Check**. Each result row takes you to the problem.

**Save**

**Save** writes a `.jpla` file that you can open again later.

**Manufacture**

In **Manufacture** you print at 1:1 scale or generate the Gerber files.

### Board size and speed

There is no fixed maximum size: in tests the browser did not crash, what grows is the delay. Measured by tiling one board, on a test machine (times differ on other computers).

| **Board (mm)** | **Pads** | **Segments** | **Redraw with Trim** | **Redraw without Trim** | **DRC with Trim** |
|---|---|---|---|---|---|
| 55 × 55 | 178 | 482 | 0.04 s | 0.02 s | 0.2 s |
| 165 × 165 | 1,602 | 4,338 | 0.9 s | 0.06 s | 3 s |
| 275 × 275 | 4,450 | 12,050 | 6 s | 0.13 s | 22 s |
| 440 × 440 | 11,392 | 30,848 | 41 s | not measured | 2 min 26 s |

- **Trim** is the heaviest part. With Trim on, it should be comfortable up to about 10 × 10 cm (estimate); beyond that, switch it off while editing and back on before checking and manufacturing.
- PNG at 1200 dpi reaches about 29 × 29 cm; beyond that the program lowers the density and tells you.


<a id="draw"></a>

## Pads, tracks and text

### <kbd>I</kbd> Pad (through-hole or SMD)

Places pads. Pressing <kbd>I</kbd> again cycles the shapes: **round** → **square** → **oval** → **elongated** (rectangular) and back to round. For oval and elongated the **Height** field fills itself with a default (70 % of the width) and is never smaller than the hole plus 0.20 mm of copper per side, so the pad is not split.

You can set the outer diameter (`⌀`) and the hole diameter (`Hole`) in mm.

- **How to place an SMD pad (no hole):** first choose the layer where the component will go (<kbd>B</kbd> Copper bottom or <kbd>T</kbd> Components top), set `Hole = 0` in the top bar (or select **Pad / SMD pad** / **SMD 0805** in **Library** <kbd>G</kbd>), press <kbd>I</kbd> if you want to toggle square/round, and click to place it. You can also turn any placed pad into SMD by hovering over it and pressing <kbd>O</kbd>.

### Oval and rectangular pads

The **Height** field (next to ⌀) gives a Width × Height pad: oval or elongated (rectangular); choose them with <kbd>I</kbd>, which fills the Height with the default. The Height cannot be smaller than the hole plus the copper ring (0.20 mm per side); <kbd>Shift</kbd>+<kbd>J</kbd> will not enlarge the hole beyond that either.

<kbd>R</kbd> rotates it 90° with the Pad tool, before placing it. To rotate an already placed pad, put the cursor on it and press <kbd>R</kbd> with another tool active, for instance Area (<kbd>S</kbd>). In .jlib: fields `d2` (height) and `ds2` (height in SMD mode). Gerber exports them with O/R apertures and KiCad as oval/rect.

### <kbd>D</kbd> DIP

Inserts DIP packages of 4 to 40 pins (2.54 mm pitch along a row and an adjustable `Row gap` in 1.27 mm steps; e.g. 7.62 mm or 15.24 mm for wide 40-pin chips such as the Z80) with a square pin 1 and automatic numbering: when you place it the base name is asked (e.g. `IC1`; empty = unnamed pins) and if any name already exists it is not placed and you are warned. Pressing <kbd>D</kbd> or <kbd>R</kbd> rotates the package 90°.

### <kbd>P</kbd> Track

Draws tracks by clicking each vertex (<kbd>Esc</kbd> or right click ends the run). Includes an optional **45°** constraint and automatic isolation trimming around nearby pads of another net.

### <kbd>R</kbd> Auto route

(with a track or anti-track in progress): draws the path from the last fixed point to the cursor (if it is over a pad, to its centre), on the active layer [B] or [T], with the configured width and clearance and respecting the **45°** checkbox.

It avoids pads, tracks, texts and anti-tracks of other nets; nets touching the start or the end are considered the route's own. With **Trim** on, it can pass between two pads by trimming them, as long as each through-hole pad keeps at least `0.10 mm` of ring around its hole (it prefers to go around if the detour is short); without Trim it only passes if the pads stay whole.

A routed anti-track does not cut copper, except around its ends if they start or finish on it. If there is no path, nothing is drawn and the status bar says so; if only a little is missing (up to `0.10 mm`), it tells you how much and where, and marks it with a circle for a few seconds.

With **Trim** on, if the obstacle is a **pad reinforcement** (a thin strip joining pads, stuck to a wider track), it thins it down to `0.10 mm` on the route side so it can pass while keeping `Clear.`, and reports it in the bar.

You can keep drawing from the destination, and <kbd>Ctrl</kbd>+<kbd>Z</kbd> undoes the whole route.

### <kbd>W</kbd> Anti-track

(checkbox **Anti-track (W)** next to the track options): drawn like a track (clicks, 45°, widths <kbd>1</kbd>–<kbd>0</kbd>, <kbd>Frame</kbd>), but shown in an altered colour (orange on Copper, light blue on Comp.) with a dotted centre line, and it **never appears** in Gerber, SVG or print.

There is **no copper** where it passes: it cuts the pads (also between two nearby pads), normal tracks and texts of that layer that it touches, even just at the side. By default the void is exactly the width of the anti-track (fine control).

With the **Anti trim** checkbox (next to `Clear.`) the void becomes width + 2×`Clear.`: the anti-track also leaves that clearance on each side, just like track trimming, but the anti-track is still shown at its drawn width: the extra trim is visible only in the surrounding copper (pads, tracks and texts), as if it were a through track changing its surroundings.

The checkbox applies to the whole board and takes effect on export (saved with <kbd>Shift</kbd>+<kbd>P</kbd>). <kbd>Shift</kbd>+<kbd>A</kbd> on an anti-track widens it by 0.1 mm with no restrictions. It is copied, moved, saved and selected like any track.

Only on Copper [B] and Comp. [T]. In Gerber it is exported with clear polarity (`%LPC*%`); in SVG/print a white background is painted over the copper it covers.

### <kbd>L</kbd> Text on copper or silkscreen

Writes vector inscriptions with configurable scale and stroke, optional mirrored writing, uppercase, lowercase, accents, `ñ` and symbols. Pressing <kbd>L</kbd> again or <kbd>R</kbd> rotates the text 90° before placing it.

### <kbd>N</kbd> Pad name

Assigns unique names to pads (shown on screen only as a reference; never printed or exported to the copper).

### <kbd>Shift</kbd>+<kbd>N</kbd> Rename group

Changes the name of every element with the same name and keeps the argument: `3_4_ENT A0`, `3_4_ENT A1`… become `ENT A0`, `ENT A1`. Handy to remove the prefixes left after copying or importing. With the cursor over one of the pads, the fields come already filled in. If any element already uses the new name, nothing changes. There is also the **Ren.** button.

### <kbd>Shift</kbd>+<kbd>U</kbd> Joining tracks

The **Join** button goes over the whole design: segments on the same line, with equal width and layer, that overlap or continue each other become a single one, and those that do not stick out of another track of equal or larger width are deleted, as are the leftovers that lie entirely inside a pad. Connections do not change. <kbd>Ctrl</kbd>+<kbd>Z</kbd> undoes it.


<a id="lib"></a>

## Library

### <kbd>G</kbd> Placing a component

Pick the component in the **Library** list and click where it goes. Before it is fixed you are asked its name (e.g. `IC1`) and the pins become `IC1 D0`. If any pin already exists on the board, nothing is placed and you are warned.

The notched outline is drawn on the **Silkscreen**. A component always starts with no rotation, no mirror and through-hole legs.

### Rotate, mirror and reset

- <kbd>G</kbd> or <kbd>R</kbd>: rotate 90°.
- <kbd>F</kbd>: mirror the rows.
- <kbd>J</kbd>: back to the default position.

The status bar always shows the current rotation and mirror.

### Through-hole or SMD

On fixed-list components, <kbd>U</kbd> (or the **SMD** checkbox) toggles between through-hole legs and square holeless pads on the active layer. Completing 360° of rotation also toggles it. So the **ESP32-C3 SuperMini** and the **ESP-12F** can be mounted with pins or soldered directly (the 6 bottom pads of the ESP-12F exist only in SMD mode).

SMD parts are seen from above through the board: on **Copper [B]** they are mirrored with respect to the datasheet and on **Comp. [T]** they look normal.

### What is included

- **Modules:** Wemos D1 mini, ESP32-C3 SuperMini, LOLIN S2 mini, Arduino Nano, Arduino Pro Mini, ESP-12F, ESP-01.
- **ICs and semiconductors:** Z80, ATtiny85, ATmega328P, TO-220 regulators and TRIAC, AMS1117 SOT-223, MOC3021/3041 opto-triac, 1N4007 diode, 3 and 5 mm LEDs.
- **Passives and SMD:** resistors (10.16 / 7.62 / 2.54 mm), ceramic and electrolytic capacitors, HC-49S crystal, SMD 0805 / 1206, pad / SMD pad.
- **Electromechanical:** tactile push button, 6-leg 2P1/2P2 mini switch, 5-pin SPDT relay.
- **Connectors, 1 to 24 pins:** Molex KK (2.54 mm), screw terminal block (5.08 mm) and pluggable terminal blocks, straight and 90° (3.81 mm). With the component in hand, <kbd>Shift</kbd>+<kbd>A</kbd> adds a pin and <kbd>A</kbd> removes it.

### Variants (⇄)

Components marked **⇄** have variants, for example another leg order on a TO-92. With the component in hand, <kbd>Shift</kbd>+<kbd>A</kbd> goes to the next one and <kbd>A</kbd> to the previous one.

### Mounting hole

<kbd>Shift</kbd>+<kbd>A</kbd> / <kbd>A</kbd> change its diameter from 2 to 10 mm in 0.5 mm steps. It is placed with no name prompt. It draws a circle, a small centre and 4 spokes on silkscreen and copper (as wide as the text **Stroke** field), with no pads, to guide the drill bit.

It behaves as a text: <kbd>Del</kbd> removes it whole, <kbd>M</kbd> moves it, and it can be marked, copied and cut from any layer. In the Gerber package it is a non-plated drill (`-NPTH.drl`).

### Your own components

**To library** turns a marked block (<kbd>S</kbd> or <kbd>Z</kbd>) into a new component and downloads `jpla_lib.jlib`. **Load library** loads a `.jlib` or `.json` file. These components only rotate or mirror. More in **Creating components**.


<a id="edit"></a>

## Editing and selecting

### <kbd>.</kbd> Choosing among overlapping elements

With the cursor where there are several elements, each press of <kbd>.</kbd> picks one: it is highlighted in yellow, the status bar says which it is and its net (everything connected to it, on both sides) gets a soft yellow shade. The first press shows the one that already had priority.

While it is highlighted, <kbd>A</kbd> and <kbd>J</kbd> (with or without <kbd>Shift</kbd>), <kbd>C</kbd>, <kbd>X</kbd> and <kbd>Del</kbd> act on it. The highlight goes away when you move the mouse, click on the board or press another key.

### <kbd>R</kbd> Marking nets

With the Track tool and not drawing, <kbd>R</kbd> over a track or pad marks its net with a light tone, and unmarks it when pressed again. Several nets can be marked and they stay even if you change tool. <kbd>Shift</kbd>+<kbd>R</kbd> removes all marks.

### <kbd>,</kbd> Marking components

With the cursor over a pad, <kbd>,</kbd> (comma) highlights in light blue every pad of that component: on `R1 A` it also marks `R1 B`; on `CI1 1`, every pin of `CI1`. Press again to unmark it. Several can be marked and <kbd>Shift</kbd>+<kbd>,</kbd> removes all.

### Marking an area with the mouse

In any tool you can press the button, drag more than a few pixels and release, as if you had pressed <kbd>S</kbd> first (a plain click still works as always; **Delete** and **Pick** are left out). <kbd>Shift</kbd>+drag does the same in every tool.

### <kbd>S</kbd> Area

Drag the cursor to enclose a rectangular block of elements. With an area marked you can use <kbd>C</kbd> (**Copy**), <kbd>M</kbd> (**Move**), <kbd>E</kbd> (perimeter **Frame**), **Save area** (exports the block as a reusable `.jarea`) or <kbd>Backspace</kbd> (delete selection). While placing, <kbd>R</kbd> rotates 90° and <kbd>F</kbd> mirrors.

### <kbd>Z</kbd> Pick individual elements

Turns on free multiple selection (or directly marks/unmarks the element under the cursor). You can add or remove pads, tracks and texts from anywhere on the board with click, <kbd>Space</kbd> or <kbd>Z</kbd>, and then use <kbd>C</kbd> (**Copy**), <kbd>M</kbd> (**Move**), **Save area** or <kbd>Backspace</kbd> exactly as with Area (<kbd>Esc</kbd> clears the selection).

### Copy / Move a single element (no area marked)

Place the cursor over a pad, track or text and press <kbd>C</kbd> to copy it or <kbd>X</kbd> to take it out (cut; if there is no element under the cursor and no selection, <kbd>X</kbd> turns on Delete mode); then move the cursor and press <kbd>V</kbd> (or click) to paste it.

<kbd>Ctrl</kbd>+<kbd>Z</kbd> with the element "in hand" discards it (and, if you had taken it out with <kbd>X</kbd>, puts it back in its place).

### Delete

(bar button or <kbd>Del</kbd> key): removes the pad, track or text under the cursor. If there is **more than one element** right underneath (for example a pad and the track that reaches it), a popup appears to choose which one to delete: click, keys <kbd>1</kbd>–<kbd>9</kbd>, or <kbd>↑</kbd>/<kbd>↓</kbd> + <kbd>Enter</kbd>; the highlighted element is outlined on screen. It also offers **Delete all**; <kbd>Esc</kbd> cancels.

### Touch screens (phone or tablet)

Press and hold an element for more than **3 seconds** to pick it up, drag it with your finger and release it to paste it at the new position. With two fingers you can zoom (pinch).


<a id="view"></a>

## Layers and view

### <kbd>B</kbd> Copper (Bottom)

Solder-side tracks in red (mirrored on export/print by default).

### <kbd>T</kbd> Components (Top)

Top-side tracks in blue.

### <kbd>K</kbd> Silkscreen

Texts and references in gold yellow.

### Transp

Checkbox next to the layer buttons. When checked, the inactive layers are shown as a **violet** reference; when unchecked, the other layers are hidden completely.

### Find (<kbd>Ctrl+B</kbd> or Find button)

Type part of a pad name (case-insensitive; `IC1` finds all pins of that chip) and Enter. The whole drawing turns grey and only the pads found keep their colour, with a ring and their name; if they are off screen, the view is centred.

With the cursor over a highlighted one: <kbd>Del</kbd> deletes only its name (the pad stays), <kbd>Enter</kbd> renames it (or gives it a name if it had none), <kbd>Tab</kbd>/<kbd>F3</kbd> jumps to the next. Click or <kbd>Space</kbd> on a highlighted one, or <kbd>Esc</kbd>, returns to normal view. With an empty search it shows the **unnamed** pads.

### Loose names

When importing designs from an old DOS program, names that do not belong to any pad may remain; with **Show names** they appear in **orange** (pad names in yellow). To remove them: <kbd>Del</kbd> with the cursor over the name (or Delete mode), **Delete area** over a marked area, or the hidden shortcut <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>N</kbd> to delete them all at once (asks for confirmation; Ctrl+Z recovers them).

### Mouse cursor

When you use the keyboard the mouse pointer is hidden over the sheet (the app's cursor remains); it reappears as soon as you move or click the mouse.

### Language and decimal separator

JPLA starts in Spanish if the browser language is Spanish and in English otherwise. The **ES/EN** button in the bar switches the language instantly (and remembers it). Only the texts change: the keyboard shortcuts are the same.

Numbers with decimals (messages, inspector, coordinates) use a comma or a point according to the browser's regional settings; the numeric fields in the bar follow that setting too. Exported files (Gerber, KiCad, SVG) always use a decimal point, as the formats require.


<a id="drc"></a>

## Ground plane and DRC

### Ground plane

Tick **Pour B** / **Pour T**. It fills all free space of that layer with copper tied to the pads whose name contains any word from the field (default `GND`; several with `|`) and to the tracks connected to them.

Everything else (other nets and texts) is isolated by the plane clearance: its own field (empty = the general **Clear.**). **No islands** removes plane areas left with no connection to any ground. **Thermal** joins ground pads with 4 spokes (width in the next field) instead of filling them fully; a spoke that would come closer than the clearance to anything foreign is not placed, and if none is clear the pad is joined solid to the plane.

**Pour area**: with an area marked with <kbd>S</kbd>, ticking **Pour B** / **Pour T** creates the fill only inside that rectangle (drawn with green dashes); ticking with other areas adds them together, and with no area marked the pour covers the whole design.

**Full pour** removes the areas of the active layer. They are saved with the board and Ctrl+Z undoes them. **Keep-out** (with an area marked with <kbd>S</kbd>) excludes the fill on that layer, e.g. under an ESP antenna; **Clear zones** removes them.

It is output to SVG, Print and Gerber (not KiCad). For ground on both sides use through-hole pads: they tie both layers. Large planes take longer to etch.

### DRC

The button opens a panel; it checks thin tracks, clearance between different nets (track-track, track-pad, pad-pad), overlaps, pad copper ring and, optionally, pads with no track. Click a row to centre the view and briefly highlight that mark (a pulsing yellow ring while the others fade); problems are marked with red circles.

Closing the panel removes the marks. With **Trim** ticked, the DRC takes into account that pads are carved around nearby tracks and pads of other nets: those close spots are not reported as contact (they end up at the Clearance setting) and are summarised in one info line; with Trim unticked, whole pads are judged.

The panel values (min. track, clearance, min. ring and the pads-with-no-track tick) are remembered when you reopen it and are saved with the board and in the preferences (<kbd>Shift</kbd>+<kbd>P</kbd>). **Anti-tracks** are also taken into account: if they cut the copper between two different nets enough to leave them at the Clearance (with **Anti trim**, their width plus 2×Clearance), that close spot or contact is not reported and is summarised in another info line.


<a id="files"></a>

## Files

**Designs from DOS programs:** before placing the board you are asked for the thin and thick track widths, the hole diameter and, if you wish, a different pad size.

### Save / Open

Saves the whole design as `.jpla` (areas are saved as `.jarea`, preferences as `.jpref` and the library as `.jlib`). They are JSON with a different extension to tell them apart; the `.json` files you already had still open.

When you open a design, it is added to the current project at the cursor position (marking any overlap in red) and prefixes (`2_`, `3_`…) are put in front of repeated pad names.

### New board, names when placing

The **New** button opens a dialog to choose the shape (rectangular or square, rounded corners, circular, elliptical or octagonal) and its size; those measures are the inner surface of the board and the outline (0.1 mm Silkscreen track) is drawn outside it.

It is dragged and fixed with a click or Space, like when loading a board, and you can create several on the same sheet. DIP and Library ask for the name when you click (if a name already exists, even on a single pin, nothing is placed and you are warned).

A pad is placed unnamed with a click or Space; with <kbd>N</kbd> (Pad tool active) it is placed at the cursor and the name is asked. To name pads already placed, the **Name (N)** button is still available.

### Placing an opened board

After choosing a file with **Open**, the board follows the cursor before you drop it: <kbd>R</kbd> rotates it 90° and <kbd>F</kbd> mirrors it (they can be combined); a click or <kbd>Space</kbd> places it and <kbd>Esc</kbd> cancels.

### Base name

When you open a board (with an empty sheet) or save it, its name is used as the base for Save, Gerber, KiCad, SVG and Connections (for example `pqe41.kicad_pcb`, `pqe41_gerber.zip`). <kbd>Ctrl</kbd>+<kbd>S</kbd> saves (the name appears; Enter confirms) and <kbd>Ctrl</kbd>+<kbd>O</kbd> opens.

### Where files are saved

When saving or exporting (board, areas, SVG, Gerber, KiCad, connections, preferences and library), in **Chrome and Edge** the system "Save as" window opens so you can choose folder and name; the browser remembers the last folder used for each file type.

In **Firefox, Safari and other browsers** that window does not exist: the file is downloaded directly and **may end up in a different place** (usually the Downloads folder, or the one set in the browser settings, which sometimes asks every time).

Keep this in mind and look for the file there. If you close the window without saving, nothing is saved.

### Open Gerber

With the **Open** button select at once the files of a board (or a .zip): copper (.gbl/.gtl or "B_Cu/F_Cu"), outline, top silkscreen and .drl drills. Each drill becomes a through-hole pad with that hole; the other flashes become SMD pads; strokes become tracks; filled copper zones are approximated with thin tracks and oval/rectangular pads keep their shape.

A rectangular outline adjusts the Margin. When finished, a report tells what was approximated. It is exact with the Gerber files exported by this same app.

### Opening a KiCad file

The **Open** button (or <kbd>Ctrl</kbd>+<kbd>O</kbd>) also reads a two-layer `.kicad_pcb`: pads (named "REF PIN" with the component reference and pin number), copper tracks, vias (as pads), silkscreen, texts and the outline (translated to the Margin).

Oval or rectangular pads are imported with their shape at 0°/90°; at other angles they are approximated as a pad + thick track. Copper fills and inner layers are not imported. Files exported by this same app also recover their anti-tracks. After that it is placed like any block (move it and click).

### Legacy compatibility

The **Open** button can also try to import some old designs from PCB editing programs for DOS, on an experimental basis and with no guarantee of full fidelity.

### Clean start and library

When the program opens the sheet always starts empty: load one with **Open** or start from scratch. Choosing a component from the library list activates library mode, just like <kbd>G</kbd>; <kbd>R</kbd> rotates and a click places it, so <kbd>G</kbd> becomes optional.

### Preferences inside the board

When you save a board (.jpla) the values you had at that moment are saved too (pad and hole diameter, track width, clearance, grid, margin, etc.). When you open it on an empty sheet and place it, those values become the active ones, so you resume with the last ones you used.

The `jpla_prefs.jpref` file (Shift+P) still serves to start from scratch. If you open a block over a sheet that already has things, the values are not touched; blocks saved with "area" carry no preferences.

### Hidden preferences

- <kbd>Shift</kbd> + <kbd>P</kbd> (or double click on the `Layer:` text in the bar): saves your current values (pad diameter, hole, DIP pins, track width, clearance, grid, text scale/stroke and options) both in the browser and by downloading the `jpla_prefs.jpref` file to your local folder.
- <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd>: lets you manually load a previously saved `jpla_prefs.jpref` file (or an earlier `.json`). If there are no saved preferences, the program starts with its default values (grid at 1.27 mm).

If you close or reload the page with changes not saved to a `.jpla`, the browser asks for confirmation.

### Component list

The **Components** button shows what is on the board, grouped by name: `R1 A` and `R1 B` count as component `R1`. The same list goes at the end of the **Connections** file. It does not show values, only what is placed.


<a id="fab"></a>

## Manufacture

### Manufacture

The  On the left, a small **preview** shows what will be manufactured, with the output size; it updates when you change the layer, **Mirror**, margin, rulers or scale.**Manufacture** button opens a panel with everything needed to produce the board.

Options on the left: **Mirror**, layer to export, **Margin**, **Rulers**, **Scale X** and **Scale Y** (50 to 250 %; they correct the printer stretching on each axis separately, by measuring the printed ruler; they apply to Print, SVG and PNG, not to Gerber or KiCad) and **Density** (dpi, for the PNG).

Buttons on the right: **Print**, **SVG**, **PNG** (black and white image at the chosen density, with the physical size stored in the file; SVG is vector and has no density), **Gerber**, **KiCad** and **Connections**. Esc closes the panel.

### SVG / Gerber / Print

Generates clean vector files in exact millimetres, exports the standard industrial **Gerber RS-274X + Excellon (.drl)** package (bottom/top copper, bottom/top solder mask, silkscreen, outline and drills) ready for PCB manufacturers, or prints directly at real 1:1 scale.

The **Margin** field (0 to 10 mm, default 2 mm) sets the free border around the board in **Gerber, SVG and Print**.

### Export to KiCad

The **KiCad** button (next to Gerber) generates `board.kicad_pcb`. Pads named "REF PIN" are grouped into a component REF; nets are deduced from tracks and pads (through-hole ones join both sides); the anti-track becomes a copper keep-out zone, not a cut.

The clearance (Clear.) is defined in KiCad under Design Rules.

### Connections

The **Connections** button (next to KiCad) saves `board_connections.txt` with the nets deduced from the copper: which pins are joined together, ordered by net and by component (`REF PIN → Net n`), and the pads with no connection.

Useful to draw the schematic from the board or to check that they match.

### Rulers / Scale

The **Rulers** checkbox prints next to the design (**Print** and **SVG**, never in Gerber) a ruler along X on top and another along Y on the left, with zero at the top-left corner of the design; if the board is round or another shape, zero is at the corner of the square enclosing it.

They have marks every 1, 5 and 10 mm, and a thicker mark where the design ends. They are 1 cm longer than the board (A4 or Letter is assumed; in Print, if the rulers do not fit but the design does, it prints without them and the status bar says so).

Print at 100 % (no fit to page) and measure the ruler with a good ruler: new **Scale** (%) = current × nominal length ÷ measured length. That scale applies to Print. With a mirrored Copper layer the rulers stay in the already mirrored image and the numbers read normally.


<a id="keys"></a>

## Shortcuts

Keys are written as on the keyboard: <kbd>A</kbd> is the key alone and <kbd>Shift</kbd>+<kbd>A</kbd> the same key with Shift. The <kbd>Shift</kbd> key decides, not Caps Lock.

### The main keys

|  |  |
|---|---|
| <kbd>I</kbd> | Pad |
| <kbd>D</kbd> | DIP |
| <kbd>G</kbd> | Library (again: rotate) |
| <kbd>P</kbd> | Track |
| <kbd>W</kbd> | Anti-track |
| <kbd>L</kbd> | Text |
| <kbd>N</kbd> | Pad name |
| <kbd>S</kbd> | Mark an area |
| <kbd>Z</kbd> | Pick single elements |
| <kbd>C</kbd> | Copy |
| <kbd>M</kbd> | Move |
| <kbd>B</kbd> <kbd>T</kbd> <kbd>K</kbd> | Layer: copper, components, silkscreen |
| <kbd>.</kbd> | Choose among overlapping elements (or highlight the one under the cursor and its net) |
| <kbd>R</kbd> | Track tool, not drawing: mark or unmark the net (<kbd>Shift</kbd>+<kbd>R</kbd> removes all) |
| <kbd>Shift</kbd>+<kbd>N</kbd> | Rename a group (keeps the argument) |
| <kbd>,</kbd> | Mark or unmark the pads of a component (<kbd>Shift</kbd>+<kbd>,</kbd> removes all) |
| <kbd>Shift</kbd>+<kbd>U</kbd> | Join tracks and remove redundant segments |
| <kbd>Del</kbd> | Delete what is under the cursor |
| <kbd>Home</kbd> | Centre the design on screen |
| <kbd>Shift</kbd>+<kbd>A</kbd> / <kbd>A</kbd> | Thicken / thin what is under the cursor |
| <kbd>Shift</kbd>+<kbd>J</kbd> / <kbd>J</kbd> | Enlarge / shrink the pad hole |
| <kbd>Y</kbd> | Same track width across the net |
| <kbd>Shift</kbd>+<kbd>G</kbd> | Align the board to the 2.54 mm grid |
| <kbd>Shift</kbd>+<kbd>I</kbd> | Mark off-grid pads |
| <kbd>F1</kbd> | Help |

### Other useful shortcuts

<kbd>Ctrl</kbd>+<kbd>Z</kbd> Undo · <kbd>Ctrl</kbd>+<kbd>Y</kbd> Redo · <kbd>H</kbd> Hide/show the top bar · <kbd>Arrows</kbd> Move cursor by grid step (<kbd>Shift</kbd>+Arrows ×5, <kbd>PgUp</kbd>/<kbd>PgDn</kbd> ×10 up/down, with <kbd>Shift</kbd> left/right) · <kbd>Space</kbd> Click · Wheel or <kbd>+</kbd>/<kbd>−</kbd> Zoom · <kbd>Home</kbd> centres the design on screen and zooms to fit it.

### Quick track-width shortcuts (work at any time; with a track in progress they close the segment and continue with the new width, and repeating the same key ends it)

<kbd>1</kbd> 0.1 mm · <kbd>2</kbd> 0.2 mm · <kbd>3</kbd> 0.3 mm · <kbd>4</kbd> 0.4 mm · <kbd>5</kbd> 0.5 mm · <kbd>6</kbd> 0.8 mm · <kbd>7</kbd> 1.0 mm · <kbd>8</kbd> 1.3 mm · <kbd>9</kbd> 1.5 mm · <kbd>0</kbd> 2.0 mm.

### Pad hole shortcuts (when the cursor IS over a placed pad)

<kbd>O</kbd> sets the hole diameter to **0 mm** (SMD on the active layer). Pressing <kbd>!</kbd> over a pad with a hole copies that inner diameter to all the other through-hole pads where it fits without breaking the edge (it does not modify SMD pads with hole 0 and does not spread a zero hole).

### <kbd>Y</kbd> Same width across the net

With the cursor on a track, <kbd>Y</kbd> applies its width to every track of its net (both sides). Segments that would end up closer than **Clearance** to another net are left as they were and marked for a few seconds. <kbd>Ctrl</kbd>+<kbd>Z</kbd> undoes it.

### <kbd>Shift</kbd>+<kbd>G</kbd> Align to the 2.54 mm grid

Shifts the whole board so the point under the cursor (the pad centre, if on a pad) lands on the 2.54 mm grid, and selects that grid. <kbd>Ctrl</kbd>+<kbd>Z</kbd> undoes it.

### <kbd>Shift</kbd>+<kbd>I</kbd> Off-grid pads

Marks in violet the pads whose centre is not on the selected grid; press again to clear. The marks follow the grid you choose.

### <kbd>A</kbd> Thin (−0.1 mm)

Reduces by 0.1 mm the thickness of the track (minimum 0.1 mm), the stroke of a text (minimum 0.1 mm) or the pad diameter (minimum 0.5 mm; if it has a hole, never less than the hole + 0.2 mm so a copper ring remains), under the cursor.

### <kbd>Shift</kbd>+<kbd>A</kbd> Thicken (+0.1 mm)

Increases by 0.1 mm the thickness of the track, pad or text under the cursor, always respecting the configured minimum clearance (`Clear.`). If one side is blocked and the other is free, it becomes **a single wider track shifted towards the free side**, and the segments joined to its ends follow it. If that cannot be done without breaking the joints, it is not widened.

### <kbd>Shift</kbd>+<kbd>J</kbd> / <kbd>J</kbd> Adjust pad hole (±0.05 mm, hidden shortcut)

With the cursor over a pad, if it has hole 0 (SMD) it creates an initial hole of `0.30 mm`; if it already has a hole, <kbd>Shift</kbd>+<kbd>J</kbd> enlarges it by `+0.05 mm` and <kbd>J</kbd> shrinks it by `−0.05 mm`, with a minimum of `0.30 mm` (use <kbd>O</kbd> for hole 0) and a maximum that keeps at least `0.20 mm` of copper ring per side without breaking the outside of the pad.

### <kbd>Q</kbd> Inspect element

Besides being permanently shown in the central panel of the bottom bar when the cursor passes over it, pressing <kbd>Q</kbd> shows the detailed properties (type, name, dimensions, layer and coordinates) in the main status message.


<a id="jlib"></a>

## Creating components

A `.jlib` file is a text file (JSON format) with one or more components. It is loaded with **Load library** and the components appear in the **Library** list (the browser remembers them). There are three ways to create them, and they can be combined:

### Drawing it in the program

Build the component (named pads and a Silkscreen outline), mark it with <kbd>S</kbd> or <kbd>Z</kbd> and press **To library**. It asks for a name, adds it to the list and downloads the `.jlib` with the components you have added.

The `(0,0)` point of the component is the top-left corner of the marked block.

### Writing it by hand

In any text editor, using the format below. You do not need to draw it first or use blocks.

### Mixed

Create it with **To library**, then open the `.jlib` in a text editor to fix measurements or names and add variants. When you load it again it replaces the component with the same key.

### Component format

```
{
 "my_component": {
  "title": "Name shown in the list (description · measurements)",
  "pads": [
   { "x": 0,    "y": 0, "sq": true, "name": "A", "d": 1.8, "h": 0.8 },
   { "x": 2.54, "y": 0, "name": "B", "d": 1.8, "h": 0.8 }
  ],
  "tracks": [
   { "x1": -1.5, "y1": 1.4, "x2": 4.0, "y2": 1.4, "w": 0.1, "l": "S" }
  ]
 }
}
```

### Key

(`"my_component"`): unique identifier, no spaces. If you repeat a key, the new component replaces the old one. The ones that come with the program cannot be replaced.

### Coordinates

In mm. `(0,0)` is the point that stays at the cursor when placing it (by convention, the centre of the first pin). `x` grows to the right and `y` downwards (negative `y` = up). Numbers use a decimal point.

### Pads

`sq` square (`true`/`false`), `name` pin name (the component name is prepended when placing), `d` pad diameter and `h` hole diameter (`0` = SMD). It is best to always give `d` and `h`.

### Tracks

`w` width (default 0.1), `l` layer: `"S"` silkscreen, `"B"` copper, `"T"` components; `cap`: `"round"`, `"square"` or `"butt"`. The outline is made of 0.1 mm tracks on `"S"`.

### Optional

`title_en` (English title). Any field starting with `_` (for example `"_nota"`) is ignored, so it works as a comment, which JSON does not allow.

### Variants (Shift+A / A)

To give one component alternative configurations (for example the middle leg of a TO-92 in line or offset, or a different leg order) add the `variants` list. The original configuration is number 1 and each item of the list is the next one. A variant describes only what changes:

```
"to92_example": {
 "title": "TO-92 (3 legs · 2.54 mm)",
 "baseLabel": "In line · C B E",
 "pads": [ ...3 pads C, B, E with y = 0... ],
 "tracks": [ ...outline... ],
 "variants": [
  { "label": "Triángulo · C B E",
    "label_en": "Triangle · C B E",
    "pads": { "2": { "y": -2.54 } } },
  { "label": "En línea · E B C",
    "label_en": "In line · E B C",
    "names": ["E", "B", "C"] }
 ]
}
```

`pads` as an object { }: changes fields of pads of the original configuration. The key is the pad name (`"B"`) or its position counting from 1 (`"2"` = the second one). As a list [ ] it replaces all the pads.

`names`: list with the new pin names in order (`null` keeps the name as it is).

`tracks` replaces the whole outline; `addTracks` and `addPads` add elements without touching the rest.

`label` / `label_en`: text shown in the status bar when switching variants. `baseLabel` / `baseLabel_en` do the same for the original configuration.

In the **Library** list the component shows **⇄**. With the component in hand, <kbd>Shift</kbd>+<kbd>A</kbd> goes to the next variant and <kbd>A</kbd> to the previous one (it wraps around). With the Library tool active and a component that has variants, <kbd>A</kbd>, with or without <kbd>Shift</kbd>, does not thicken or thin other elements.

### Warnings when loading

If the file has a syntax error (an extra comma, an unclosed brace), the program shows the approximate line and column and loads nothing. If the file is valid but something is missing (coordinates, a non-existent layer, repeated pad names, a misspelled field in a variant, a pad that does not exist), it loads what it can and lists the warnings.

As a starting point you can copy `plantilla_componente.jlib`, which has an example component with one variant. The TO-92 pinouts used as examples are only indicative: always check the order in your manufacturer's datasheet.

