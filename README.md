# QR Repair Tool

<img width="3024" height="1900" alt="2026-12-01-005502@2x" src="https://github.com/user-attachments/assets/fa98e188-0c72-46a6-8366-398992714aa3" />


A browser-based tool for manually reconstructing damaged or distorted QR codes. Align a mesh over a reference photo, compare a dewarped preview with an editable QR grid, correct individual modules, and try decoding the recovered result.

**[Open the tool](https://www.averychan.site/qr-repair-tool/)**

The included photo and repair state are a worked example—not the tool's purpose or a claim that it can only repair that particular code. `example-backup.json` is loaded by default on first use, including edited pixels, confirmed cells, mesh anchors, local reach, and edge-fitting settings. Later visits resume progress saved in that browser.

## Features

- Editable black/white modules with confirmation markers and uncertainty hints.
- 1,764 draggable grid intersections with locally adjustable deformation; local reach defaults to 24 and supports values from 3 to 48.
- Side-by-side edited grid, reference photo, and live dewarped preview.
- Optional edge fitting, thresholding, overlays, and difference highlighting.
- Apply photo-derived suggestions without overwriting confirmed cells.
- Undo/redo for grid edits and separate undo for pin changes.
- Decode QR contents and open recovered HTTP(S) links.
- Export a clean QR PNG or JSON backup; import compatible exports and backups.
- Local browser autosave; no application backend or account required.

## Usage

1. Open the hosted tool, or download `index.html` and open it in a modern browser.
2. Drag mesh intersections on the original photo to align the grid with visible module boundaries. Right-click an intersection to lock or unlock it.
3. Compare the dewarped preview against the editable grid. Adjust local reach, edge fitting, or the dark threshold as needed.
4. In the editable grid, left-click/drag to paint and right-click to confirm cells. Turn anchor mode off when working with pixels if a pin-selection mode is active.
5. Try **Decode** or **Decode suggestion**. Export a PNG or backup to preserve the result.

Use the prominent **Choose file** button or drag a file onto the upload area to import a compatible clean QR PNG or JSON backup. Import status and errors appear directly in the upload area; drop one file at a time. Reference photos and screenshots are not supported by this importer.

Use **Choose file** (or **Import PNG / backup**) to restore `example-backup.json` explicitly, including its mesh settings. **Reset** restores the example's pixel grid and confirmations while leaving current mesh pins unchanged.

## Current limitations

The workflow is a general QR reconstruction technique, but this version is configured for a **41 × 41 module QR grid** and an embedded **525 × 490 reference photo**. It is not yet an arbitrary-photo uploader or an editor for every QR version. Image import expects a clean compatible QR export, not a new reference photograph. To work with a different reference, the embedded image, initial grids, sample brightness values, and geometry must be adapted in the source.

Recovery is manual and not guaranteed. Edge fitting is approximate; crossed mesh cells need adjustment before decoding.

## Local development

No build step is required. Optionally serve the folder:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Storage and dependencies

Edits and image processing happen in the browser. Progress is stored in `localStorage`; export backups before clearing browser data or changing devices. The decoder, [jsQR](https://github.com/cozmo/jsQR), loads from jsDelivr and requires network access unless cached. A supported native `BarcodeDetector` may provide a fallback. The app does not upload imported images or backups to an application server.

## Files

- `index.html` — application, embedded example images, and default example state.
- `example-backup.json` — original supplied example backup, also available for manual import.
