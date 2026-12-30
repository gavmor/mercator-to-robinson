# mercator-to-robinson

Convert a Mercator projection world map image to a Robinson projection map, easily: load, convert, save PNG. A [cljn-cosmo](https://github.com/gavmor/cljn-cosmo) kit app (kit 0.4.13, `:media/image` capability); GUI and CLI are Cosmopolitan APE binaries for Linux/macOS/Windows.

## Use

GUI: `mercator-to-robinson.com` — **Load sample map** for the bundled example, or enter a path and **Load**. Set the source latitude extent, **Convert to Robinson**, **Save PNG**.

CLI: `mercator-to-robinson-cli.com convert <in> <out.png> [lat-extent-deg]` (default extent 80).

## Input requirements

The source must be a full-bleed Mercator world map: longitude −180° to +180° edge to edge, equator centred vertically, cropped symmetrically at ±latitude-extent (the slider/argument, default ±80°). Output is the full Robinson frame at the source width (height ≈ 0.5072 × width); pixels outside the Robinson outline or beyond the source latitude extent are transparent — nothing is extrapolated.

Conversion is inverse sampling: each output pixel inverts Robinson's coefficient table to (λ, φ), then bilinearly samples the Mercator source. See `src/reproject/core.jank`.

## Sample map

`resources/mercator-world.png` (2048×1588, ±80°) is a lossless transcode of [File:Mercator-projection.jpg](https://commons.wikimedia.org/wiki/File:Mercator-projection.jpg) by Mdf, from NASA Earth Observatory Blue Marble imagery, public domain.

## Build

`app.edn` declares both binaries; CI calls the kit's reusable `build-app.yml`, runs core tests plus a test-driver GUI acceptance (load sample → convert → save), smokes Linux/macOS/Windows, and releases APEs on green main.
