# projection-converter

Convert a world map image between standard map projections, easily: load, pick, save PNG. A [cljn-cosmo](https://github.com/gavmor/cljn-cosmo) kit app (kit 0.4.16, `:media/image` capability); GUI and CLI are Cosmopolitan APE binaries for Linux/macOS/Windows. (Repo name is historical: it began as a Mercator→Robinson converter.)

## Projections

23 projections, any source → any target, spherical formulas verified against PROJ: Mercator, Equirectangular, Miller, Gall-Peters, Sinusoidal, Robinson, Mollweide, Eckert IV, Eckert III, Natural Earth, Equal Earth, Kavrayskiy VII, Winkel Tripel, Aitoff, Hammer, Orthographic, Stereographic, Lambert Azimuthal, Azimuthal Equidistant, Gnomonic, Lambert Conformal Conic, Albers Equal-Area Conic, Equidistant Conic. Azimuthal projections centre on (0°, 0°); conics use standard parallels 20°/60°.

## Use

GUI: `projection-converter.com` — the bundled sample loads automatically with a thumbnail gallery generated from it; click any thumbnail to convert into that projection. Drag and drop an image onto the window, or enter a path and **Load**. Source/target combos, **Swap**, Mercator latitude-extent and output-width sliders, optional 15° graticule overlay, large before/after previews, **Save PNG**.

CLI: `projection-converter-cli.com list`, `convert <in> <out.png> [source-id] [target-id] [lat-extent-deg] [--graticule]` (defaults mercator → robinson, extent 80), `checks`.

## Input requirements

The source must fill its projection's frame edge to edge (longitude −180° to +180° for world projections, equator/centre as the projection defines). For Mercator, state the symmetric latitude extent (slider/argument, default ±80°). Output fills the target frame at the chosen width; pixels outside either projection's domain are transparent — nothing is extrapolated. Stereographic/gnomonic frames clip at about a hemisphere; Lambert conformal conic clips at latitude −60°.

Formulas are maintained in-app and verified against PROJ reference values rather than vendoring PROJ/GeographicLib; see [docs/projection-libraries.md](docs/projection-libraries.md) for the evaluation and the conditions that would change it.

Conversion is inverse sampling: each output pixel inverts the target projection to (λ, φ), forwards into the source projection, and samples the source mip pyramid at the level matching the minification footprint, so per-pixel cost is O(1) at any source resolution. See `src/reproject/projections.jank` and `src/reproject/convert.jank`.

Large resolutions: interaction is preview-resolution independent of source size (preview source capped at 1024px, interactive convert at 1280px, gallery thumbnails at 256px). Full-resolution export (width slider to 16384px) converts in horizontal bands of at most ~2M pixels and streams through the kit PNG writer, so peak output memory is bounded independent of output height. `projection-converter-cli.com bench [width] [out.png]` exports a huge synthetic source for timing/memory measurement.

## Sample map

`resources/mercator-world.png` (2048×1588, ±80°) is a lossless transcode of [File:Mercator-projection.jpg](https://commons.wikimedia.org/wiki/File:Mercator-projection.jpg) by Mdf, from NASA Earth Observatory Blue Marble imagery, public domain.

## Build

`app.edn` declares both binaries; CI calls the kit's reusable `build-app.yml`, runs core tests (forward values vs PROJ reference, round-trips) plus a test-driver GUI acceptance (gallery click → convert → graticule → save), smokes Linux/macOS/Windows, and releases APEs on green main.
