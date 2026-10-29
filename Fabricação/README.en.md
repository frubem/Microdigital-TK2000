# Manufacturing — Microdigital TK2000 (Rev. 3)

[Português](README.md) | **English**

This folder contains the files needed to **manufacture the printed circuit board** of the TK2000 replica.

It is only the **manufacturing** package: the input files to send to the PCB manufacturer and the component shopping list. The complete project (schematic, layout, photos and PLD firmware) is in the root of the repository.

| File | What it is |
|---|---|
| `Microdigital-TK2000_Rev3.zip` | The **Gerber X2** and drill (Excellon) files to manufacture the board. This is the file you send to the factory. |
| `Microdigital-TK2000_Rev3.html` | The **interactive BOM** (KiCad Interactive BOM). Open it in a browser to buy and assemble the board part by part. |

Both files are **self-contained** (they work offline) and were generated with KiCad 7.0.11 / iBOM v2.12.0 from the project at revision 3 (2026-10-26).

---

## 1. What is inside the ZIP

**Double-sided** board, **236.9 × 169.9 mm** (~237 × 170 mm), 1255 pads, **1836 plated holes** + 1 non-plated hole.

| File | Layer / Function |
|---|---|
| `TK2000-F_Cu.gtl` | Copper, top side (L1) |
| `TK2000-B_Cu.gbl` | Copper, bottom side (L2) |
| `TK2000-F_Mask.gts` / `TK2000-B_Mask.gbs` | Solder mask, top / bottom |
| `TK2000-F_Paste.gtp` / `TK2000-B_Paste.gbp` | Solder paste, top / bottom |
| `TK2000-F_Silkscreen.gto` / `TK2000-B_Silkscreen.gbo` | Silkscreen, top / bottom |
| `TK2000-Edge_Cuts.gm1` | Board outline (cutting profile) |
| `TK2000-PTH.drl` | Plated drilling (1836 holes, 11 diameters: 0.6 to 3.5 mm) |
| `TK2000-NPTH.drl` | Non-plated drilling (1 hole of 2.7 mm) |
| `TK2000-PTH-drl_map.gbr` / `TK2000-NPTH-drl_map.gbr` | Drill map (for checking at the factory only, not for manufacturing) |

To produce the board, send the **whole** `.zip` — most factories cannot rebuild the set from loose files.

---

## 2. The interactive BOM (what you will actually use to assemble)

Open `Microdigital-TK2000_Rev3.html` in a browser. It is a single file that needs no internet, with the component list on the left and the **board drawing on the right**. Both views are linked:

- **Clicking a row in the table** highlights the components on the board drawing (and vice versa).
- **Clicking a component on the drawing** scrolls the table to the matching row.
- **`Sourced` and `Placed` checkboxes** — one for "bought" and another for "mounted". As you tick them, the menu shows the progress (`X of 206`). The state is saved in the browser, so you can resume the assembly later.
- **The `Copy` button** copies the whole table to the clipboard; the menu has **Export/Import** to save and restore the progress, and **Save as csv/txt** to create the shopping list.
- **View filters** (Tracks, Zones, Pads, Silkscreen, Values, References, Dark mode) help you see what is under each component.
- **`Ref lookup`** — type `R23` and it points to the component position on the board.

### List summary

**89 groups / 206 components**. Left out of the list are 4 graphic items (logos) and capacitors `C51` and `C110` (see the warning below).

| Category | Qty. | Notes |
|---|---|---|
| ICs (DIP) | 50 | **6502** CPU (U29), 8 × **4116** (16 KB of RAM), 2 × **2764** (ROM), **GAL16V8** in U41 (listed as `PAL14L4`, the original chip), 37 × 74LSxx, LM741 |
| Resistors | 54 | Mostly horizontal (`Resistor_P12.7mm_Horizontal`); `R72` is 220 Ω / **0.5 W** |
| Capacitors | 33 | 24 × 100 nF, 2 × 10 pF, 100 pF, 3 × 100 µF, 47 µF, 10 µF, 1 µF (+ `C51` and `C110`, not in the list) |
| Diodes / LED | 13 | 2 × **12 V** zener (D69/D71, *remote*), 1 × 5V1 zener, 1 × LED, 9 generic `D_Small` |
| Transistors | 8 | 4 × BC548, 1 × **BC549** (Q3), 2 × BD140, 1 × BF494B |
| Solder jumpers | 17 | **6 come closed (they must be soldered)**, 11 open (optional/configurable) |
| Connectors | 12 | POWER and **Joystick** (DB-9), MONITOR / AUDIO (RCA), EAR, MIC, remote controls A/B, speaker (AMP), expansion (2×25), P3 (2×08), P5 |
| Crystal / inductors | 3 | **14.30244 MHz** crystal (Y1), 27 µH (L1) and 2.7 µH (L4) inductors |
| Mounting holes | 8 | H1–H8 (⌀2.7 and ⌀3.5 mm) |
| Test points | 8 | TP1, TP3, TP4 (`CAS`), TP6–TP10 |

⚠ **Components not in the BOM:** `C51` (82 pF) and `C110` (150 pF) have a place on the board, but they are marked as *excluded from BOM* in the project, so they do not show up in the list or in the HTML counter. Buy them separately. `C110` is the capacitor added in Rev. 3 to fix color artifacts in black and white images.

The 9 `D_Small` diodes are generic: choose a signal diode that fits the footprint. When in doubt, check the schematic (`EsquemaKiCad/Microdigital-TK2000_Rev3.pdf`) before buying.

---

## 3. Step by step to build your replica

1. **Study the BOM in the browser.** Before spending money, understand what the board does and save the schematic PDF from the `EsquemaKiCad` folder.
2. **Order the board.** Send `Microdigital-TK2000_Rev3.zip` to a PCB manufacturer. All specifications are in the file metadata: 2 layers, ~237 × 170 mm, 1 non-plated hole of 2.7 mm. Check the copper layer *preview* before approving production.
3. **Buy the components.** Use the `Save as csv` / `Copy` buttons of the BOM to create the shopping list, and add `C51` and `C110`. Active TTL parts (`74LSxx`), 4116, 2764, BD140, the 14.30244 MHz crystal and the GAL16V8 may take a while to arrive — start with them.
4. **Program the custom chip.** U41 was a `PAL14L4` on the original TK2000; on the replica it is replaced by a programmed **GAL16V8** (the BOM still shows the name `PAL14L4`). The `TK2000_PAL_GAL16V8.jed` file and the `TK2000_PAL.pld` equations (by Victor Trucco) are in `TK2000_PAL.zip`, in the [`PAL`](../PAL) folder of the repository; program it with a PLD programmer before placing the chip in its socket. The board already connects pin 19 to pin 14 and, with jumper `J12` closed, pin 17 to pin 18, as the equations require.
5. **Assemble the board.** Solder the components following the **silkscreen** and using the interactive drawing as a reference. Tick `Sourced`/`Placed` in the HTML as you go — the progress is saved in the browser.
6. **Set the jumpers.** 6 jumpers must be **soldered (closed)** from the start; the 11 open ones are configuration options. Check the schematic/BOM to see what each one selects.
7. **Validate.** Power the board from a current-limited supply and follow test points `TP1`–`TP10`. Start with power/clock/reset, then CPU and RAM, and only then video, keyboard and audio. Rev. 1 was assembled and tested by [hkzlab](https://github.com/hkzlab/TK2000_Build_Notes); the Rev. 3 fixes came from those observations.

### What changed in Rev. 3

- Wrong or missing component values were fixed — there are no more `"?"` values in the BOM (`C64`, `R67`, `R72`, `R73` and `R74` are now defined).
- The *remote* drive diodes (D69/D71) are now **12 V zeners**.
- Fixed the *feedback* of the 741 in the cassette input — resistor `R2` (an error inherited from the original schematic).
- Added capacitor `C110` to fix color artifacts in black and white images.
- The video output circuit was changed to be closer to the *Apple II+* (new `R100` and `L4`, Q3 is now a BC549).

### Relevant design notes

- The **RF section was removed** and replaced with an **audio output** (`T7 / AUDIO`), based on the idea published by [Victor Trucco](https://www.victortrucco.com/TK/TK2000Som/TK2000Som).
- The jumper that connected pin 28 of ROM `U39` to pin 7 of the `74LS244` was **routed on the board**, allowing a **27C128** ROM to be used instead of 2764s.
- The board was redrawn from **photos** (without access to a physical original), so there may be differences from the factory TK2000.

---

## Credits

Board recreation: **Clemar Folly Jr.** — <https://x.com/clemarfolly> · <https://www.facebook.com/clemarjr>
Photos, original schematic and references: Clube do TK90X, José Ferro, Tabajara Labs and the Microdigital TK 2000 group (see the [project README](../README.en.md)).
Rev. 1 testing: [hkzlab](https://github.com/hkzlab/TK2000_Build_Notes).
