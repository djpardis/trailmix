# trailmix

Local audio analysis for normalized mono PCM, returning versioned JSON for
tempo, beat positions, tempo segments, musical key, local key segments, and
waveform overview columns.

`trailmix` combines [`beat-salad`](https://crates.io/crates/beat-salad),
[`key-lime`](https://crates.io/crates/key-lime), and
[`sampler-platter`](https://crates.io/crates/sampler-platter) behind one
portable API with no codec dependencies or external ML runtime. The default
`reranker` feature embeds the 21,528-parameter pure-Rust global-key transformer
reranker described in [arXiv:2611.02408](https://arxiv.org/abs/2611.02408).
Disable default features for a deterministic DSP-only build.

## Usage

```rust
use trailmix::{AnalysisConfig, AudioBuffer, analyze};

let audio = AudioBuffer {
    samples: &samples,
    sample_rate,
};
let analysis = analyze(audio, AnalysisConfig::default());
```

Use [`trailmix-codecs`](https://crates.io/crates/trailmix-codecs) when you want
trail mix to open and decode audio files directly.

## Documentation

Full documentation, benchmarks, and architecture notes are available at
[trailmix.tools](https://trailmix.tools) and in the
[trail mix repository](https://github.com/djpardis/trailmix).

## License

Dual-licensed under the MIT License or the Apache License, Version 2.0.
