# PDF Drawing Comparator



A lightweight, browser-based utility for performing fast, pixel-level visual comparisons between two PDF engineering drawings. Designed in simplistic way, it highlights subtle revisions, geometry changes, and text edits in red.

\---

## Key Features

* **100% Client-Side Processing:** All PDF rendering, pixel differencing, and alignment calculations run locally in your browser using HTML5 Canvas and an inline Web Worker—no files are ever uploaded to a server.
* **Maximized Drawing Viewport:** A single, slim, icon-based toolbar with hover tooltips keeps the GUI footprint minimal so you get maximum screen area for inspecting drawings.
* **Dual-Pane Synchronized Pan \& Zoom:** Smooth 60 FPS synchronized panning and zooming across both drawings (supports mouse drag, scroll-wheel zoom, and touch pan/pinch-to-zoom).
* **Smart Auto-Layout:** Automatically switches between **Top/Bottom** for landscape sheets and **Side-by-Side** for portrait sheets, with manual override options.
* **Independent Multipage Navigation:** Compare any page of PDF 1 against any page of PDF 2 using independent page selectors on each pane.
* **Customizable Difference Highlighting:**

  * **Zones Mode:** Groups nearby changed pixels into clean, easy-to-scan red bounding zones.
  * **Exact Pixels Mode:** Displays raw pixel-by-pixel differences.
  * **Adjustable Controls:** Fine-tune **Red Opacity (20%–80%)**, **Sensitivity**, **Merge Radius**, and **Render DPI (1.5x, 2.0x, 3.0x)**.
* **Global Alignment Correction:** Automatically aligns slightly shifted revisions ($\\pm 40\\text{px}$ search) with **Auto-Align**, or fine-tune manually using **Nudge** arrows.
* **Local Region Alignment:** Independently align shifted detail views, callouts, or notes blocks without affecting the rest of the sheet—complete with automatic snap-on-drop and vacated-area ghost suppression.
* **Markup Export:** Download PDF 2 as a high-resolution PNG with the red difference overlay baked in at your current opacity setting.
* **Built-in Demo Mode:** Instantly test the tool with procedural Landscape and Portrait engineering drawings featuring a pre-aligned shifted detail view.

\---

## Usage Guide



### 1 Loading Drawings

* Click the **PDF 1** (Reference) and **PDF 2** (Revised) file buttons in the top-left toolbar, **or** drag and drop PDF files directly onto either viewport pane.
* Click the **Play (▶)** icon to load or toggle between the built-in Landscape and Portrait demo drawings.



### 2 Navigating \& Viewing

* **Pan:** Click and drag inside either viewport.
* **Zoom:** Scroll the mouse wheel (zooms toward cursor), pinch on touchscreens, or use the **− / +** buttons.
* **Fit to View:** Click the **Expand/Fit** icon next to the zoom readout to reset and center both drawings.
* **Layout \& DPI:** Use the dropdowns to switch between `Auto`, `Top/Bot`, and `Side/Side` layouts, or change rendering resolution (`1.5x`, `2.0x`, `3.0x`).



### 3 Adjusting Diff Highlights

* **Red Opacity Slider:** Controls the transparency of the red overlay (`20%–80%`) so underlying CAD lines remain legible.
* **Mode Toggle:** Switch between **Zones** (grouped boxes) and **Exact Pixels** (pixel-level diff).
* **Sensitivity Slider:** Adjusts the color-difference threshold (lower values = more sensitive to subtle changes).
* **Merge Radius Slider:** Controls how aggressively nearby changed pixels are merged into a single zone.



### 4 Global Alignment

If an entire revised sheet is slightly offset:

* Click the **Crosshair (Auto-Align)** button to automatically find the best global offset within $\\pm 40\\text{px}$.
* Use the **← ↑ ↓ →** nudge buttons for manual adjustments (`Click = 1px`, `Shift + Click = 5px`).
* Click the `X,Y` offset readout to reset global alignment to `0,0`.



### 5 Local Region Alignment (Shifted Views / Notes)

When only a specific detail view or notes block has moved on the revised sheet:

1. Click the **Dashed Box (Align Region)** icon to enter **Edit Mode**.
2. On **PDF 1**, click two opposite corners around the view or block to create a numbered region.
3. On **PDF 2**, drag the matching numbered region over the relocated view and drop it—the tool will automatically snap it into precise alignment.

   * *Tip:* Hold **Shift** while dropping to place the region manually without auto-snapping.
4. Click the **Align Region** icon again (or press `Esc`) to exit Edit Mode. Region outlines will automatically hide to keep your drawing clean while local alignment remains active.
5. Click the **Eye** icon anytime to peek at or hide region outlines in View Mode, or click the **Trash** icon to clear all regions.



### 6 Exporting Markup

* Click the green **Download (Save Markup)** icon to export PDF 2 as a `.png` file with the red diff overlay baked in at your current opacity level.

\---

## Shortcuts Reference

|Action|Shortcut / Gesture|
|-|-|
|Pan Viewports|Left-Click + Drag|
|Zoom In / Out|Mouse Wheel / Pinch|
|Nudge 5px|`Shift` + Click Nudge Arrow|
|Manual Region Drop (No Snap)|`Shift` + Drop Region on PDF 2|
|Cancel 1st Region Corner|Right-Click on PDF 1 or `Esc`|
|Exit Edit Mode / Close Help|`Esc`|

\---

## Contact

Email: [himanshu@mechxcel.in](mailto:himanshu@mechxcel.in)



