# Vitragist Manual

Vitragist turns a photo into a stained glass artwork. Open `index.html` in your browser or use the [online version](https://jiripocar.github.io/Vitragist/). The **CZ / EN** button at the bottom left switches the language, **?** shows the keyboard shortcuts.

## 1. Home screen
- **New artwork** opens an empty editor.
- **My works** shows your last five saved works. Click one to continue, or **Delete** it.
- The three technique cards link to Wikipedia.

## 2. Load a photo
1. Click **Upload photo**, click an empty placeholder, or drag an image into the editor.
2. Select the area by dragging the frame or its handles. You can choose an aspect ratio, **Rotate**, or use the **Whole photo**.
3. Confirm with **Crop** or `Enter`.

## 3. Pieces
Choose a technique and settings, then press **APPLY**.

| Technique | Look |
|---|---|
| Voronoi cells | small, natural polygons |
| Colour regions | pieces follow shapes and colours |
| Triangles (Delaunay) | sharp and geometric |

- **Number of pieces:** 100 to 4000
- **Finer pieces in details:** smaller glass in detailed areas
- **Stick to outlines:** how closely pieces follow edges in the photo
- **Shape regularity:** how even the pieces are
- **Piece shape** (Voronoi only): natural, angular or blocky
- **Size of the largest pieces** (Colour regions only)
- **Real-time changes:** applies settings without pressing APPLY
- **Completely random:** picks random settings

## 4. Look
These changes show immediately. **Reset to defaults** restores the current tab.

| Tab | Settings |
|---|---|
| Glass | variation between pieces, original photo detail, glass texture, piece bulge; lead thickness, colour and shine |
| Colours | brightness, contrast, saturation, hue, temperature |
| Light | sun strength and position, glass glow, corner shadows |
| Window | shape (rectangle, Gothic arch, Romanesque arch, rose window), margin, iron bars |

## 5. Manual editing
Open the **Manual** tab after applying.

| Tool | How to use |
|---|---|
| Recolour | pick a brush colour, then click or drag |
| Split | click a piece to cut it in two |
| Merge | drag from one piece across its neighbours |
| Original colour | click or drag over recoloured pieces |
| Remove | makes pieces transparent; click a hole to restore it |

**Remove** works on a single piece or on a connected area of similar colour (set the **Colour tolerance**). **Undo** takes back one step, **Clear all** removes all manual edits.

> Changing the layout of pieces discards manual edits. The app asks first.

## 6. View
- **Hide original / Show original** gives the artwork more room.
- **Overlay original** (only while the original is hidden): hold the button or `Space` to compare.
- **Preview quality:** higher is sharper but slower. Saved works reopen at the fastest setting.

## 7. Save and download
- **Save** stores the work in **My works**. A red dot means unsaved changes, green means saved.
- **Download** exports the file and also saves the work.
  - **PNG:** longer side 1080 to 6000 px
  - **SVG:** vector version with flat colours, without glass texture and other raster effects

Works are stored only in your browser. A sixth work replaces the oldest one, and clearing site data removes them all, so download what you want to keep.

## Keyboard shortcuts

| Key | Action |
|---|---|
| `Ctrl` + `Z` | Undo |
| `Ctrl` + `S` | Save |
| `Enter` | Apply, or confirm the crop |
| `O` | Hide or show the original |
| `Space` (hold) | Overlay the original while it is hidden |
