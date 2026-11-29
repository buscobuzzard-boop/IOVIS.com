# IVOIS / Project Jovian — Revision 75: The Living Archive

Independent fan-made fictional analog-horror archive. No actual government affiliation or remote authentication; personnel activity and the 2011 incident are fictional. User aliases and notes stay in local browser storage.

## Publishing an update to GitHub Pages

Extract the ZIP. Upload the **contents** to the existing repository root, retaining `assets/`, `departments/`, `history/`, `index.html`, `.nojekyll`, and `sw75.js`. Do not upload the ZIP itself. GitHub Desktop is recommended for the full-quality edition because its B-071 file exceeds the web upload limit. If using browser upload for the browser edition, upload in batches if necessary. Commit and push to `main`; retain the existing Pages setting (main / root). No domain or HTTPS changes are needed. Public repository source contains hidden routes. Only publish media you have permission to distribute.

## Editions

The browser-upload edition preserves the Revision 74 media (B-071: 648×512, 24 fps, 184 seconds). The full-quality edition replaces only B-071 with the originally supplied 648×512, 30 fps, 184-second recording. The original file is approximately 75 MB. All other media are retained unchanged.

## What's new

421 internal archive records, eight department circulation URLs, five historical editions, a new multi-account read-only workstation with file previews and six apps, archive-wide search (415 searchable records), personnel correspondence, context-specific Watcher notices, media examination, image zoom, original synthetic calibration audio with amplitude and frequency views, and a conceptual signal-routing illustration. Scientific references are summaries with original attribution; no new NASA media is embedded. The historical sites are compact themed retained editions, not full copies of the modern archive. Optional core offline caching is accessible via Archive notes; it does not cache large media and requires browser service-worker support.

## Verification

Static checks across 14 HTML files found no missing local assets, broken internal links or duplicate IDs in the main archive. All 421 routes opened in a reconstructed Chromium test copy. Search, legacy apps, sign-in/out, zoom, evidence filtering, signal seek, media metadata and playback-rate controls, and Watcher context passed. Six widths (320, 390, 430, 768, 1280, 1920 px) were checked on key screens. All 13 standalone pages rendered at mobile width. Live HTTP navigation was blocked in the test environment; actual GitHub deployment, Safari, service-worker installation, persistent storage, every rare Watcher event and every media playback scenario were not browser-verified.

Local preview: `python -m http.server 8000` from the extracted folder, then visit `http://localhost:8000/` in your own browser.
