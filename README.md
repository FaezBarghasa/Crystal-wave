# Crystal-wave

Clean-room pure-Rust audio production & DAW core architecture built with **Iced 0.14**, **wgpu 30.0** GPU-accelerated waveform timelines, and deterministic DSP pipelines.

```mermaid
flowchart LR
  A["Audio Engine / DSP"] --> B["wgpu 30.0 Waveform Shaders"]
  B --> C["Iced 0.14 Canvas & Multi-Window UI"]
  A --> D["Serde Project Graph"]
```

## Features
- **GPU-Native Waveform Rendering**: Direct `wgpu` shader integration inside `iced` canvas for high-density audio timelines.
- **Modular Audio Core**: Clean-room Rust implementation with strict `thiserror` error handling and `serde` project serialization.

## Build & Verify
```bash
cargo check --all-targets
cargo test
```

## License
Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
