# trailmix-codecs

Feature-gated audio file decoding adapters for
[`trailmix`](https://crates.io/crates/trailmix), built on Symphonia.

`trailmix-codecs` decodes audio files to normalized mono `f32` PCM and passes
them directly to `trailmix`. Enable the `common-codecs` feature (or individual
`aiff`, `flac`, `mp3`, `mp4`, and `wav` features) for the formats your
application needs.

## Usage

```rust
use trailmix::AnalysisConfig;
use trailmix_codecs::analyze_path;

let analysis = analyze_path("song.mp3", AnalysisConfig::default())?;
```

Disable default features (`default-features = false`, keeping your chosen codec
features) to build without the embedded `key-lime` transformer reranker.

## Third-party notice

`trailmix-codecs` depends on Symphonia under the Mozilla Public License 2.0.
See `THIRD_PARTY.md` in the
[trail mix repository](https://github.com/djpardis/trailmix) for details.

## License

Dual-licensed under the MIT License or the Apache License, Version 2.0.
