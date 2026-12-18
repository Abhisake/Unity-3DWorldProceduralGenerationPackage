# Changelog

All notable changes to this package are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-12-19

### Added
- First public release.
- Six-stage cached pipeline: bounds and seeds, terrain, climate/hydrology/biomes/forests, POIs, roads/late POIs/trails, foliage and wildlife.
- World Generator window: live map preview with 9 layers and 9 overlays, validation console, manual POI pins, presets with JSON export, import and diff.
- Scene runner with editor chunk building and Play-mode streaming; free-fly camera.
- Runtime and Editor assembly definitions.
- Works with the Built-in pipeline and URP. Input System optional (`WORLDGEN_INPUT_SYSTEM` version define).
- Generated assets are created in `Assets/WorldGen`; the package itself is never modified.
