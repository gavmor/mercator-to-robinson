# Projection library evaluation (2026-12-29)

Question: leverage an existing pure Clojure or C++ projection library instead of maintaining `src/reproject/projections.jank` (442 lines, 23 spherical projections, forward values verified against PROJ via pyproj, round-trip tested)?

## Candidates

| Library | License | Coverage | Fit for cljn-cosmo APE |
|---|---|---|---|
| PROJ 9.x (OSGeo) | MIT/X11 | 100+ projections, CRS/datum/EPSG machinery | Poor as a vendored dependency, excellent as a reference oracle. CMake build requires SQLite3 (headers, library, and a build-arch `sqlite3` executable to build `proj.db`); libtiff and curl are optional (`ENABLE_TIFF=OFF`, `ENABLE_CURL=OFF`) but SQLite is not. The runtime wants `proj.db` (tens of MB of EPSG definitions) unless embedded/trimmed. Cross-building that stack with cosmocc for a fat x86_64+aarch64 APE, and carrying it in the kit sysroot, dwarfs the 442 lines it would replace. We need spherical formulas only — no datum shifts, no EPSG registry, no grid files. |
| GeographicLib (Karney) | MIT/X11 | Transverse Mercator, Polar Stereographic, Lambert Conformal Conic, Albers Equal Area, Azimuthal Equidistant, Cassini-Soldner, Gnomonic, geodesics | Clean C++, no dependencies, would static-link easily — but its own docs say it is "not a general purpose projection library; use proj.4 for that." No Robinson, Mollweide, Winkel Tripel, Natural Earth, Equal Earth, Eckert, Aitoff, Hammer, or sinusoidal. It covers maybe 5 of our 23, at ellipsoidal accuracy this app does not need. |
| d3-geo + d3-geo-projection | ISC | ~70 projections incl. interrupted/polyhedral, raw forward/inverse pairs | Best formula reference after PROJ; JavaScript, so leveraging it means porting formulas into jank — which is what `projections.jank` already is, with PROJ-verified values. Porting more projections (interrupted, polyhedral) should follow d3's raw-function structure and Newton inversion where no analytic inverse exists, with ISC attribution retained. |
| proj4js | MIT | ~27 projections, datum transforms | Same situation as d3: a port source, not a linkable library for jank. Its registry (merc, tmerc, lcc, aea, aeqd, stere, laea, eqc, sinu, eck6, moll, robin, cea, mill, poly, ortho, gnom, eqearth, bonne, vandg…) overlaps ours almost exactly; no Winkel Tripel / Natural Earth / Eckert IV advantage. |
| Factual/geo (Clojure) | EPL (JVM) | Wraps proj4j/JTS/spatial4j | JVM-only Java interop and protocols; jank AOT has neither a JVM nor `defprotocol`. Not usable. |
| net.willcohen/proj (clj-proj) | — | PROJ via JNA FFI or GraalVM WASM | Alpha, JVM/JS only; the WASM route does not help a native APE. Not usable. |
| GMT | LGPL-3.0 | 29 projections | LGPL static-linking obligations plus a large C codebase; no advantage over PROJ. |

No pure-Clojure (`.cljc`, no Java interop) projection library exists that we could find; the Clojure ecosystem delegates to proj4j on the JVM.

## Decision

Keep the in-app spherical formulas, and leverage the libraries where they are actually better:

1. **PROJ as oracle, not dependency.** Forward reference values in `src/cli/core.jank` come from PROJ (pyproj, unit sphere); any new projection gets its reference values the same way before it lands. This is the leverage that matters — correctness against the reference implementation without shipping its database runtime.
2. **d3-geo-projection as formula source** for projections PROJ and Snyder make awkward (interrupted, polyhedral, compromise projections), ISC attribution in the source header when ported.
3. **GeographicLib only if** ellipsoidal transverse Mercator / UTM accuracy ever becomes a requirement; it is the one candidate that would drop into the kit as a `:geo/geographiclib` capability cleanly (single-purpose C++, MIT, no deps).
4. **Revisit PROJ vendoring only if** the app grows CRS/datum/EPSG scope (GeoTIFF input, EPSG codes, datum shifts). At that point it belongs in the kit as an opt-in capability with `ENABLE_TIFF=OFF ENABLE_CURL=OFF`, embedded trimmed `proj.db`, and the sysroot cost paid once — not as an app-local hack.

The maintained surface is 442 lines of formulas with reference-value tests; every vendoring option costs more maintained build machinery than that, for coverage we mostly already have.

## Batch-warp disposition (kit 0.4.17)

The valuable part of the GeographicLib/PROJ batch-wrapper pattern — one interop crossing per chunk, the loop off the GC — is adopted in kit-shaped form: pixels stay behind integer handles, jank fills a coarse source-UV grid with its exact formulas, and C++ (`image.warp_create/warp_node/warp_render`) bilinearly interpolates UV and mip-samples per output pixel. No formulas are duplicated in C++, so the 23-projection set needs no GeographicLib (which lacks most of them) and no PROJ runtime. Exact per-pixel conversion remains the reference/fallback (`--exact`), grid output is validated against it in core tests (all 23 targets) and `bench-compare`, and mixed-valid outline cells are exact-rendered so the silhouette is preserved.

## Exigencies audit (2026-12-30)

Raster-in/raster-out scope confirmed: antimeridian cutting and horizon clipping (vector topology) do not apply until polylines/polygons exist, at which point d3-geo's clipping/resampling pipeline, not just its formulas, is the thing to port. The raster exigencies were audited and fixed: out-of-domain ghosting guards on every inverse (Gall-Peters and Robinson previously clamped latitude and folded margin pixels onto the pole; Lambert conformal conic folded the band below its -60 clip), asin/acos clamping with edge tolerance, bracketed Newton for Mollweide/Eckert IV polar Jacobian collapse (unbracketed Newton divided by zero at 90-1e-7 degrees), Robinson switched from linear table interpolation to PROJ's cubic spline coefficients (linear drifted 0.0024 frame units from PROJ at 87.5 degrees), WGS84 authalic-latitude conversion as `--authalic`, and test tolerances held at 1e-6/1e-7 rather than 1e-15 for Cosmopolitan libm ULP differences.
