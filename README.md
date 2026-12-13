# RGB Land-Cover Classification (DeepLabV3+)

An Aerial Analytics Platform plugin that classifies visible land-cover types in RGB aerial imagery
with a DeepLabV3+ segmentation model. It runs as a Rust binary and performs inference through ONNX
Runtime; the earlier Python code remains only as training and export tooling.

- **Plugin ID:** `rgb-landcover-classification`
- **Version:** 1.3.0
- **Runtime:** Rust binary (`bin/rgb-landcover-classification`), ONNX Runtime

## Install

1. Download `rgb-landcover-classification-1.3.0-<os>-<arch>.zip` from the
   [release page](https://github.com/Lambdasz/Aerial-Plugin-RGB-Landcover-Classification/releases/tag/v1.3.0).
2. In the app, open **Plugin Manager**, choose **Install plugin**, and pick the ZIP.
3. Confirm the model download. The app stores `models/deeplabv3plus_resnet101.onnx` under its own
   data folder and passes it to every run as `AAP_PLUGIN_ASSETS_DIR`.

The repository contains no trained weights. A run without them, or a binary built without the
`onnx` feature, reports *unhealthy* instead of pretending to classify.

## What it does

Parameters include `backbone` (`resnet101` or `xception`), `weights_path`, `min_confidence`, the
GSD and image-bounds overrides, tiling (`tile_size`, `tile_overlap`), a zonation grid and plot
analysis inputs.

Outputs are `result.yaml`, `mask.png`, `boundary.geojson`, `class_statistics.json`, and, when plots
are supplied, `plot_analysis.json`. Boundaries are exact class contours, in pixel coordinates or
WGS84 when the image is georeferenced.

## Command line

```bash
./bin/rgb-landcover-classification --healthcheck
./bin/rgb-landcover-classification --input payload.yaml --output result.yaml
```

## Build from source

This repository holds the plugin source used for the release. Build it from an
[Aerial Analytics Platform](https://github.com/Lambdasz/Aerial-Analytics-Platform) checkout: the
crate uses the shared `crates/aap-geo` path dependency and the `plugins:build` script, so a clone of
this repository alone cannot build.

```bash
git clone https://github.com/Lambdasz/Aerial-Analytics-Platform.git
cd Aerial-Analytics-Platform
npm run plugins:build
```

## License

GNU General Public License v3.0 or later. See [LICENSE.md](LICENSE.md).
