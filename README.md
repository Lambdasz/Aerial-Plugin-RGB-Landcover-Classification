# RGB Land-Cover Classification (DeepLabV3+)

> [!WARNING]
> This plugin was flagged in the project review (December 2026) and is not part of the platform's published release.
> Use its results with care until the review's findings have been checked and fixed.

This plugin classifies visible land-cover types from standard RGB aerial imagery with a DeepLabV3+
semantic-segmentation model. It runs as a Rust binary and performs inference through ONNX Runtime
(`onnx` cargo feature); the earlier Python implementation is kept only as training and export
tooling.

## Install

1. Download `rgb-landcover-classification-<version>-<os>-<arch>.zip` for your system from the
   [Releases](https://github.com/Lambdasz/Aerial-Plugin-RGB-Landcover-Classification/releases) page.
2. Open the **Plugin Manager** in the app and install that zip.
3. Confirm the model download when the Plugin Manager asks for it. The app stores
   `models/deeplabv3plus_resnet101.onnx` under `<app-data-dir>/plugin_assets/rgb-landcover-classification/`
   and passes that folder to every run as `AAP_PLUGIN_ASSETS_DIR`.

The repository contains no trained weights. A run without the model, or a binary built without the
`onnx` feature, reports _unhealthy_ in the health check instead of pretending to classify.

## Releases

Pushing a `v<version>` tag that matches `metadata.version` in `plugin.yaml` runs
`.github/workflows/build.yml`, which tests the plugin and attaches the Linux, macOS and Windows zips
to the release. `aap-geo` comes from the
[Aerial Analytics Platform repository](https://github.com/Lambdasz/Aerial-Analytics-Platform) as a git dependency pinned to one commit;
move the `rev` in `Cargo.toml` to pick up a newer version.

## Contract

```bash
./bin/rgb-landcover-classification --healthcheck
./bin/rgb-landcover-classification \
  --input payload.yaml --output result.yaml
```

The binary is the `runtime.entrypoint` declared in `plugin.yaml`. Outputs are `result.yaml`,
`mask.png`, `boundary.geojson`, `class_statistics.json`, and (when `plots_json` is provided)
`plot_analysis.json` in `output_dir`. Payload and result follow the platform plugin contract.

The plugin emits `PROGRESS:{json}` lines for the supervisor. Standard class metrics remain fixed so
the declared `plugin.yaml` `outputs` contract is stable; custom classes are returned in
`class_statistics.json`.

## Features

- **Georeference**: `image_bounds` parameter, else WGS84 `metadata.georeference`, else the app's
  `target.metadata.bounds` (the Module 1 footprint, skipped when `gsd_m_per_px` is set), else the GPS
  point plus GSD. Footprint, AOI rasterization and `image_bounds` parsing come from the shared
  `aap-geo` crate (`crates/aap-geo`).
- **Auto-GSD resolution**: uses an explicit `gsd_m_per_px` when provided; otherwise the app's
  per-image `target.metadata.gsd_m` (computed once by Module 1 at import); otherwise estimates GSD
  from the WGS84 bounds and image resolution, from camera optics metadata (`relative_altitude` or
  `altitude`, `sensor_width_mm`, `focal_length_mm`), or from altitude with an assumed 60° horizontal
  field of view.
- **AOI masking**: supports GeoJSON `Polygon`, `MultiPolygon` (including holes), and `geojson_bbox`
  in either pixel coordinates or WGS84 `[longitude, latitude]` when `target.metadata.georeference`
  is provided.
- **Contour boundary vectorization**: traces exact class contour polygons (with holes) into
  `boundary.geojson` (pixel coordinates by default, or transformed to `WGS84`/`EPSG:4326` when
  georeferenced).
- **Plot-based land-cover analysis**: pass a GeoJSON `FeatureCollection` or a list of named plot
  polygons via `plots_json` to compute per-plot class composition, the dominant class, and a
  cross-plot comparison (`min_pct`, `max_pct`, `mean_pct`, `range_pct`, rankings) in
  `plot_analysis.json`.

## Backbones

- `resnet101`: ResNet-101 encoder.
- `xception`: Xception-41 encoder.

Both require trained DeepLabV3+ weights matching the selected backbone and the five output classes.

## Build and test

```bash
cargo build --release --features onnx
mkdir -p bin && cp target/release/rgb-landcover-classification bin/
cargo test --features onnx
```

A plain `cargo build` without `--features onnx` compiles the plugin but cannot run inference; the
shipped build turns the feature on through `[package.metadata.aap] release-features`.
