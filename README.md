# GRAWITA DRY RUN

**An experimental web-based tool for gravitational-wave electromagnetic follow-up planning.**

GRAWITA DRY RUN is a prototype for testing interactive sky localization, astronomical survey coverage, and observational planning for multi-messenger astronomy.

### Features

- Visualization of gravitational-wave sky maps and credible regions.
- MOC-based intersections with astronomical survey footprints.
- MOC regions drawn by the user (circles, boxes and rings, also rings wider than 90°), with unions, intersections and FITS export.
- Probability-guided and contiguous field-of-view planning.
- Interactive coverage analysis and observational paths.
- Integration of GLADE+ galaxy data.

### Demo

The default event, **MS261006h**, is a simulated gravitational-wave event (MDC) used exclusively for testing and demonstration.

**This software is experimental and is not intended for operational observing decisions without independent scientific validation.**

### Technology

JavaScript · Aladin Lite · MOCWasm · HEALPix

### License

BSD 2-Clause. Third-party components retain their respective licenses: Aladin Lite 3.9.3 (LGPL-3.0-or-later; `third_party/aladin-lite-3.9.3/`) and MOCWasm 0.11.0 (MIT or Apache-2.0; `third_party/moc-wasm-0.11.0/`).

### Project background

GRAWITA DRY RUN is an experimental reworking of **GWsky**, serving as a testbed for multi-messenger observational planning and exploring **AI agent-assisted software development and testing**.
