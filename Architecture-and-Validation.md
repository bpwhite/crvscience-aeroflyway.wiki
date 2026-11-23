# AeroFlyway — Architecture, Modules & Validation

**Version**: `0.6.0`  
**Repository**: `crvscience-aeroflyway`

## Source Modules (`src/`)
- `src/acoustics.rs`
- `src/basemap.rs`
- `src/cli.rs`
- `src/db.rs`
- `src/export.rs`
- `src/gpu_pipeline.rs`
- `src/ingest.rs`
- `src/lib.rs`
- `src/main.rs`
- `src/map_engine.rs`
- `src/physics.rs`

## Test Suites (`tests/`)
- `tests/headless_validation.rs`

## Preprints & Documentation
- Preprint PDF: `Preprints/aeroflyway-avian-migration-radar.pdf`
- Preprint PDF: `Preprints/crv-science-public-apps-network.pdf`
- Doc: `docs/SCIENTIFIC_METHODS.md`
- Doc: `docs/USER_GUIDE.md`

## Standard Build & Test
```bash
cargo test --release
```
