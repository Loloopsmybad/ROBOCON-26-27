# ROBOCON 26–27 — Project Notes

Open these notes in Obsidian, preferably :)
(obsidian.md → **File → Open folder as vault…** → select this folder)

> **Event:** ABU Robocon 2027 — *"The Pursuit of Mustika Nusantara"*, Solo, Indonesia · contest day **29 Aug 2027**
> **Deadlines:** **31 Dec 2026** registration · **31 Jan 2027** CAD models + simulations submission
> **Entry point:** [[Home]] — links every note, grouped by folder

## How to open the files in this repo

### `.md` notes (Markdown)

1. In Obsidian: **File → Open folder as vault…** → select `C:\Users\Jay singh\OneDrive\Documents\ROBOCON26-27`.
2. Click a `.md` file in the file explorer, or start from [[Home]].
3. Click a `[[wiki-link]]` (e.g. `[[Game Field]]`) to jump between notes — links only resolve inside Obsidian.
4. Opening `.md` files in Notepad/VS Code works, but wiki-links and `![[image embeds]]` will show as plain text.

### `.excalidraw` drawings

A `.excalidraw` file is JSON containing the drawing; Obsidian won't render it by default.

- **In Obsidian (recommended):** Settings → **Community plugins** → disable Safe mode → **Browse** → search/install **Excalidraw** → enable it. Then double-click any `.excalidraw` file in the file explorer to open the editable canvas. Enable *Auto-export SVG/PNG* for previews.
- **Without Obsidian:** [excalidraw.com](https://excalidraw.com) → **Open** → choose the `.excalidraw` file, then export PNG/SVG if needed.
- **VS Code:** install the *Excalidraw* extension and open the file with it.
- Exported PNG/JPG copies live in `DRAWINGS/TR/` and `DRAWINGS/BR/` and are embedded in [[Design Sketchbook]] with `![[image.png]]`.

### Other files

- **PDF** (rulebook): click `[[ABU_Robocon_2027_Rulebook_V1.1-1.pdf]]` in Obsidian or use any PDF reader.
- **CSV** (budget): `REQUISETS/REQUISITES .csv` in Excel/Sheets, or the Obsidian *CSV* plugin.
- **JSON** (Trello export): text file; the distilled version is in [[Trello Board — Tasks]].

## Folder map

```
ROBOCON26-27/
├── Home.md                        # the only index — start here
├── RULES/                         # game, objects, field, scoring, robot limits, rulebook PDF
│   ├── Game Overview.md
│   ├── Game Objects — Blocks and Mustika.md
│   ├── Game Field.md
│   ├── Scoring & Winning.md
│   ├── Robot Regulations.md
│   └── ABU_Robocon_2027_Rulebook_V1.1-1.pdf
├── DESIGN/                        # sketches + task status
│   ├── Design Sketchbook.md       # both drawings merged, with images and dimensions
│   └── Trello Board — Tasks.md    # 27 cards, deadlines, CAD/PCB/simulation tasks
├── REQUISETS/                     # parts & budget
│   ├── Part List.md               # full BOM, ₹1,48,300, product links
│   └── REQUISITES .csv            # source budget sheet
├── MECHANICAL/                    # one note per mechanical part from the sheet
│   ├── Aluminium Extrusion.md
│   ├── L Bracket.md
│   ├── L Bracket for Base Motor.md
│   ├── Custom 3D Prints.md
│   ├── ACME NEMA 17 + 1000 mm Screw Rod.md
│   ├── Acrylic Sheet.md
│   ├── Silicone Sheet.md
│   ├── Motor Clamp.md
│   ├── T Nut for 3030.md
│   └── Linear Actuator.md
├── ELECTRONICS/                   # systems, power and one note per electronic part
│   ├── Electronics Overview.md
│   ├── TR Motor & Driver.md
│   ├── Power Management.md
│   ├── Cytron MDD10A.md
│   ├── Mecanum Wheels 100mm.md
│   ├── DRV8825 and TB6600.md
│   ├── Teensy 4.1.md
│   └── Tauren TPG36555126000-19KE.md
├── MISC/                          # items available in IIIT-D inventory + sketchbook misc
│   ├── Fasteners and Screws.md
│   ├── Wheel-to-Motor Hub.md
│   ├── Workshop Tools.md
│   ├── Measuring Tools.md
│   ├── Electrical Supplies.md
│   ├── Servo Motor.md
│   ├── Ultrasonic Sensor.md
│   ├── PCB Mounting.md
│   └── Charging and Consumables.md
└── DRAWINGS/                      # two .excalidraw sources + TR/ and BR/ images
```

## External sources

- [Trello task board](https://trello.com/b/2vJTUH8o/tasks)
- [Budget Google Sheet](https://docs.google.com/spreadsheets/d/14QlX_KCAZNui5cAptNYZ7f0Z5InKQvl82F-7sBgHS4o/edit?usp=sharing)
- [CAD files drive](https://drive.google.com/drive/folders/1o5QbbTIB_stw8QQmSDyFD5bGEEm7Wo7w?usp=sharing)
