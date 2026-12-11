# ROBOCON 26–27 — Project Notes

Open these notes in Obsidian, preferably :)
(obsidian.md → **File → Open folder as vault…** → select this folder)

> **Event:** ABU Robocon 2027 — *"The Pursuit of Mustika Nusantara"*, Solo, Indonesia · contest day **29 Aug 2027**
> **Deadlines:** **31 Dec 2026** registration · **31 Jan 2027** CAD models + simulations submission
> **Entry point:** [[Home]] — links every rules, design, parts, electronics and task note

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
- Exported PNG/JPG copies of the sketches live in `DRAWINGS/TR/` and `DRAWINGS/BR/` and are embedded in the sketchbook notes with `![[image.png]]`.

### Other files

- **PDF** (rulebook): click `[[ABU_Robocon_2027_Rulebook_V1.1-1.pdf]]` in Obsidian or use any PDF reader.
- **CSV** (budget): `REQUISETS/REQUISITES .csv` in Excel/Sheets, or the Obsidian *CSV* plugin.
- **JSON** (Trello export): text file; the distilled version is in [[Trello Board — Tasks]].

## Folder map

```
ROBOCON26-27/
├── Home.md                        # index of everything
├── Game Overview.md
├── Game Objects — Blocks and Mustika.md
├── Game Field.md
├── Scoring & Winning.md
├── Robot Regulations.md
├── TR Parts List.md               # full BOM + budget + product links (₹1,47,900)
├── Trello Board — Tasks.md        # 27 cards, deadlines, CAD/PCB/simulation tasks
├── Design Sketchbook — 14 Nov.md
├── Design Sketchbook — 11 Dec.md  # expanded drawing + embedded images
├── robocon.md                     # scratchpad
├── DRAWINGS/                      # two .excalidraw files + TR/ and BR/ images
├── REQUISETS/                     # updated budget CSV
├── ELECTRONIC PARTS/              # Electronics Overview.md, TR Motor & Driver.md, Power Management.md (design, not built)
├── NON-ELECTRONIC PARTS/          # Aluminium Extrusion.md, L Bracket.md
└── ABU_Robocon_2027_Rulebook_V1.1-1.pdf
```

## External sources

- [Trello task board](https://trello.com/b/2vJTUH8o/tasks)
- [Budget Google Sheet](https://docs.google.com/spreadsheets/d/14QlX_KCAZNui5cAptNYZ7f0Z5InKQvl82F-7sBgHS4o/edit?usp=sharing)
- [CAD files drive](https://drive.google.com/drive/folders/1o5QbbTIB_stw8QQmSDyFD5bGEEm7Wo7w?usp=sharing)
