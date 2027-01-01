# projection-converter

Convert a world map image between standard map projections, easily: load, pick, save PNG. A [cljn-cosmo](https://github.com/gavmor/cljn-cosmo) kit app (kit 0.6.0, `:media/image` + `:ui/file-dialog` capabilities); GUI and CLI are Cosmopolitan APE binaries for Linux/macOS/Windows. It began as a Mercator→Robinson converter.

![GUI: before/after previews and the projection thumbnail gallery](docs/screenshots/gui.png)

![Mercator sample converted to Winkel Tripel with the 15° graticule overlay](docs/screenshots/winkel-graticule.png)

## Projections

33 projections, any source → any target, spherical formulas verified against PROJ and d3: Mercator, Equirectangular, Miller, Gall-Peters, Sinusoidal, Robinson, Mollweide, Eckert IV, Eckert III, Natural Earth, Equal Earth, Kavrayskiy VII, Winkel Tripel, Aitoff, Hammer, Orthographic, Stereographic, Lambert Azimuthal, Azimuthal Equidistant, Gnomonic, Lambert Conformal Conic, Albers Equal-Area Conic, Equidistant Conic, Waterman Butterfly, Cahill Butterfly (1909), Cahill-Keyes (1975), Dymaxion (Fuller AirOcean, 1943), Nicolosi Globular (c. 1000, hemisphere only), Van der Grinten (1904), Peirce Quincuncial (1879), HEALPix (1997), Boggs Eumorphic and Sinu-Mollweide (1953) interrupted with configurable lobe centres (polyhedral/interrupted constructions following d3-geo-projection and d3-geo-polygon). Azimuthal projections centre on (0°, 0°); conics use standard parallels 20°/60°.

![All 33 projections, converted from the bundled Mercator sample](docs/screenshots/gallery.png)

| Robinson | Orthographic |
|---|---|
| ![Robinson](docs/screenshots/robinson.png) | ![Orthographic](docs/screenshots/orthographic.png) |

| Waterman Butterfly | Tissot indicatrix (Robinson) |
|---|---|
| ![Waterman Butterfly](docs/screenshots/waterman-butterfly.png) | ![Tissot indicatrix on Robinson](docs/screenshots/tissot-robinson.png) |

The Tissot overlay stamps true 5°-radius small circles (centres every 30°, latitude −60°..60°) forward-projected into the target; their deformation into ellipses is the target projection's local distortion.

## Use

GUI: `projection-converter.com` — the bundled sample loads automatically with a thumbnail gallery generated from it; click any thumbnail to convert view A into that projection. Drag and drop an image onto the window, or enter a path and **Load**. Source and two synced target views (A and B) with combos, **Swap**, Mercator latitude-extent and output-width sliders, **Save PNG** / **Save view B PNG**.

Layers, bottom to top: base map, 15° graticule, Tissot indicatrix, drawing — each toggleable. Draw with the brush (color picker + palette, angular radius slider) or eraser directly on view A or B; strokes are stored as spherical lon/lat polylines, so a stroke drawn in one projection appears in the other view instantly, survives changing either view's projection, and exports composited at full resolution. Undo/redo/clear included.

CLI: `projection-converter-cli.com list`, `convert <in> <out.png> [source-id] [target-id] [lat-extent-deg] [--graticule] [--tissot] [--authalic]` (defaults mercator → robinson, extent 80), `checks` (reference/round-trip plus grid-vs-exact warp checks; runs once in the CI build job), `checks-quick` (reference/round-trip only; per-OS smoke jobs).

## Input requirements

The source must fill its projection's frame edge to edge (longitude −180° to +180° for world projections, equator/centre as the projection defines). For Mercator, state the symmetric latitude extent (slider/argument, default ±80°). Output fills the target frame at the chosen width; pixels outside either projection's domain are transparent — nothing is extrapolated. Stereographic/gnomonic frames clip at about a hemisphere; Lambert conformal conic clips at latitude −60°.

Formulas are maintained in-app and verified against PROJ reference values rather than vendoring PROJ/GeographicLib; see [docs/projection-libraries.md](docs/projection-libraries.md) for the evaluation and the conditions that would change it.

Conversion is inverse sampling over the source mip pyramid (per-pixel cost O(1) at any source resolution). The default engine is a GDAL-style approximate transformer: jank evaluates the exact inverse mapping only at coarse grid nodes (every 16px) and the kit batch warp (`image.warp_*`, kit 0.5.1) interpolates source UV in C++ per pixel, so jank/C++ boundary crossings are O(grid nodes), not O(pixels); outline cells are exact-rendered over the warp. `--exact` selects the per-pixel jank reference engine. `bench-compare [width]` reports exact vs grid (32/16/8) time and pixel diffs across projection families. See `src/reproject/projections.jank` and `src/reproject/convert.jank`.

Large resolutions: interaction is preview-resolution independent of source size (preview source capped at 1024px, interactive convert at 1280px, gallery thumbnails at 256px). Full-resolution export (width slider to 16384px) converts in horizontal bands of at most ~2M pixels and streams through the kit PNG writer, so peak output memory is bounded independent of output height. `projection-converter-cli.com bench [width] [out.png]` exports a huge synthetic source for timing/memory measurement.

## Sample map

`resources/mercator-world.png` (2048×1588, ±80°) is a lossless transcode of [File:Mercator-projection.jpg](https://commons.wikimedia.org/wiki/File:Mercator-projection.jpg) by Mdf, from NASA Earth Observatory Blue Marble imagery, public domain.

## Build

`app.edn` declares the binaries; CI calls the kit's reusable `build-app.yml`, runs core tests (forward values vs PROJ reference, round-trips) plus an ImGui Test Engine GUI acceptance (test-only `projection-converter-te.com`, not in releases) (gallery click → convert → graticule/Tissot → save), smokes Linux/macOS/Windows, and releases APEs on green main.

Domain safety: every inverse rejects out-of-outline points instead of folding them back onto the globe, asin/acos arguments are clamped against polar floating-point creep, and the iterative Mollweide/Eckert IV forwards use bracketed Newton so they cannot stall at the poles. Robinson uses PROJ's cubic spline coefficients rather than linear table interpolation (which drifts up to 0.0024 frame units from PROJ near the poles). Core tests cover a full-frame ghosting grid, outline corners, poles, and near-poles for all 33 projections, plus a dense forward→inverse coverage round-trip for the polyhedral/interrupted projections (a face whose inverse returns nil everywhere is invisible to ghosting checks). Interrupted inverses (Boggs, Sinu-Mollweide) are analytic — latitude from y, then the exact latitude-dependent lobe offset — not Newton iteration over the forward. `--authalic` treats the target's spherical latitude as authalic and converts to WGS84 geodetic latitude before sampling the source, for compositing against geodetic/Web-Mercator data.
