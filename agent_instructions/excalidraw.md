---
name: excalidraw-diagrams
description: Create and embed editable Obsidian Excalidraw diagrams in Excalidraw/ instead of static PNG images. Use whenever a note needs a visual architecture, concept, or system-design diagram that the user can open and edit directly inside Obsidian.
---

# Obsidian Excalidraw Diagrams Guide

Use this guide to create **editable** Excalidraw diagrams stored in `Excalidraw/` and embedded into vault notes, replacing static PNG generation whenever a note needs a visual diagram the user can edit and improve in Obsidian.

## 1. Storage & Naming Convention

- **Folder:** Always save drawings inside `Excalidraw/` at the vault root.
- **Filename:** `Excalidraw/<Topic> - <Diagram Title>.excalidraw.md`
  - Example: `Excalidraw/Consistent Hashing - Ring Routing.excalidraw.md`
  - Example: `Excalidraw/Kafka - Partitions and Consumer Groups.excalidraw.md`
  - Keep names concise, title-cased, and scoped to the topic so related diagrams sort together in `Excalidraw/`.
- **Embedding in a note:**
  ```markdown
  ![[Excalidraw/<Topic> - <Diagram Title>.excalidraw|700]]
  ```

## 2. CRITICAL: Obsidian Excalidraw Parser Rules (Do Not Violate!)

The installed `obsidian-excalidraw-plugin` parses `## Text Elements` using the exact regex `/\s\^(.{8})[\n]+/g` and advances its cursor by `match.index + 12` (`1 space + 1 caret + 8-char ID + 2 newlines`). Violating either rule causes the plugin to skip IDs and dump the entire `## Text Elements` section into one box!

1. **Every element `id` MUST be EXACTLY 8 alphanumeric characters** (`^[A-Za-z0-9]{8}$`, **no hyphens, no underscores, never 5 or 9 chars**). Example: `chrr0001`, `chrr0002`, `GafhfSXE`.
2. **Every entry in `## Text Elements` MUST end with a single space, `^<8-char-id>`, and EXACTLY TWO newlines (`\n\n`):**
   ```markdown
   # Excalidraw Data

   ## Text Elements
   Server A ^chrr0001

   Server B ^chrr0002

   %%
   ## Drawing
   ```json
   {
     "type": "excalidraw",
     "version": 2,
     "source": "https://github.com/zsviczian/obsidian-excalidraw-plugin",
     "elements": [ ... ],
     "appState": {
       "gridSize": 20,
       "viewBackgroundColor": "#ffffff"
     },
     "files": {}
   }
   ```
   %%
   ```
3. **Never put blank lines inside a single text element's text** (single `\n` inside multiline text is fine; `\n\n` terminates the entry).
4. **Plain uncompressed `json` fence:** Write valid Excalidraw v2 JSON inside a ` ```json ` block; Obsidian parses it natively and keeps the file diffable and editable.

## 3. Element Construction & Spacing Rules

1. **Required metadata on every element:** unique 8-char alphanumeric `id`, `version: 1`, `versionNonce` (int), `seed` (int), `isDeleted: false`, `opacity: 100`, `angle: 0`, `groupIds: []`, `frameId: null`, `updated: 1700000000000`, `link: null`, `locked: false`.
2. **Bind text labels to shapes:**
   - Set `"containerId": "<shape_id>"`, `"textAlign": "center"`, `"verticalAlign": "middle"`, and set both `"text"` and `"originalText"` to the exact same string.
   - Add `{"id": "<text_id>", "type": "text"}` to the parent shape's `"boundElements"` array.
   - Size containers generously (`width >= max_line_chars * fontSize * 0.65 + 24`, `height >= line_count * fontSize * 1.45 + 18`) so Virgil/Excalifont hand-drawn glyphs (which are wider than Arial!) never clip or wrap unexpectedly.
3. **Bind arrows to shapes:**
   - Set `"points": [[0, 0], [dx, dy]]`, `"startArrowhead": null`, `"endArrowhead": "arrow"`, `"startBinding": {"elementId": "<from_id>", "focus": 0, "gap": 4}`, and `"endBinding": {"elementId": "<to_id>", "focus": 0, "gap": 4}`.
   - Add `{"id": "<arrow_id>", "type": "arrow"}` to both connected shapes' `"boundElements"`.
4. **Spacing & visual polish:**
   - Keep **at least 16–24 px clearance** between all foreground boxes and unbound text elements, and **at least 30 px** between rings/diagrams and caption/note boxes.
   - Keep `fontFamily: 1` (hand-drawn style), `roughness: 1`, `strokeWidth: 2`, `fillStyle: "solid"`, and soft high-contrast pastel fills (`#d0ebff` blue, `#d3f9d8` green, `#fff3bf` amber, `#e5dbff` purple, `#ffe3e3` red/coral, `#f8f9fa` light panel).
   - Limit each canvas to ~12–15 main boxes; split complex architectures into separate focused drawings.

## 4. Mandatory Verification Before Presenting or Pushing

**Never ship or push an Excalidraw diagram without passing ALL 4 checks:**

1. **ID & binding check:** Verify every `id` matches `^[A-Za-z0-9]{8}$`, all IDs are unique, and every `containerId` / `boundElements` / `startBinding` / `endBinding` resolves.
2. **Obsidian parser simulation:** Run Python against the generated file simulating Obsidian Excalidraw's exact loop (`re.finditer(r"\s\^(.{8})[\n]+", body)` with `l = m.start() + 12`) and assert every text element parses back to its exact intended string!
3. **Bounding-box overlap check:** Run an automated pairwise AABB check across all foreground shapes and unbound text with at least `8 px` margin — **0 overlaps allowed**.
4. **Visual inspection:** Render the full uncropped diagram to a temporary preview image (e.g., SVG padded to a square viewBox → PNG via `qlmanage` in `/tmp`) and inspect it visually with `read_file` to verify spacing, alignment, text fit, and readability before telling the user it is ready.
