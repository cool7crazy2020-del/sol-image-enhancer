# SOL Image Enhancer

A browser-based image enlarger and print-export tool. All image processing happens locally in the user's browser.

## Features
- Import PNG, JPG, and WEBP
- 2x, 4x, and 6x enlargement using high-quality canvas resampling
- PNG export with embedded 300/600/150 DPI metadata (pHYs chunk)
- Optional solid-background removal (corner-color detection, white, or black)
- JPEG export
- Output size safeguards

## Run locally
Open `index.html` in a modern browser, or deploy the repository to Vercel / GitHub Pages.

## Note
Upscaling increases pixel dimensions but cannot restore detail absent from the source. Background removal is a simple color-key tool and may need cleanup around complex edges.
