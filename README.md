# Image Converter & Resizer

A fast, **100% local** image converter and resizer that runs entirely in your browser. Convert between WebP, PNG, and JPG, resize images, and compress them down to a target file size — all without uploading anything to a server.

No installs. No accounts. No tracking. Just open the page and go.

## Why I built it

Most online image converters upload your files to someone else's server. That's a privacy problem — you have no idea what happens to your images after they leave your device. This tool does **all the work in the browser** using the native Canvas API, so your images never touch a network. It works offline, it's instant, and it's built from scratch with zero dependencies.

## Features

- **Convert** WebP, PNG, JPG, GIF, and BMP inputs → **PNG, JPG, or WebP** output
- **Resize** with an optional max width × max height box (aspect ratio preserved, never upscaled)
- **Compress to a target size** — pick a ceiling (e.g. 1 MB) and it auto-tunes quality, downscaling if needed, to get under it
- **Batch** — drop or select multiple images, convert all at once, download all
- **Live feedback** — see before → after file size, percent saved, and output dimensions per image
- **Quality slider** for fine control over lossy formats (JPG/WebP)
- Transparency is flattened onto white for JPG (so transparent areas don't turn black)

## Usage

Open `index.html` in any modern browser. That's it.

1. Drop images onto the page (or click to choose).
2. Pick an output format.
3. Optionally set a target max size and/or turn on resize.
4. Click **Convert all**, then download.

## How it works

- Decoding uses `createImageBitmap` (with an `<img>` fallback for older browsers).
- Encoding uses `<canvas>` `toBlob()`, which natively outputs PNG, JPG, and WebP.
- Target-size compression binary-searches the quality setting for lossy formats; if the smallest quality still exceeds the target, it progressively downscales. For PNG (lossless) it downscales only.

## Limitations

Output is limited to the formats browsers can natively encode (PNG, JPG, WebP). Formats like GIF, TIFF, or AVIF output would require a library, which would break the zero-dependency, fully-offline design.

## License

MIT — see [LICENSE](LICENSE).
