# key-lime

Musical key estimation for normalized mono PCM audio, part of
[trail mix](https://trailmix.tools).

`key-lime` extracts tuned twelve-bin chroma frames, scores all 24 major and
minor keys with deterministic profile correlation, and detects local key
segments. With the default `reranker` feature enabled, an embedded 21,528-parameter
pure-Rust transformer reranks the 24 DSP scores for global key estimation with
no external inference framework. The model and evaluation are described in
[arXiv:2611.02408](https://arxiv.org/abs/2611.02408).

## Usage

```rust
use key_lime::{KeyConfig, analyze};

let analysis = analyze(&samples, sample_rate, KeyConfig::default());
println!("Key: {:?} ({:?})", analysis.key, analysis.estimator);
```

Disable default features (`default-features = false`) for a strictly
deterministic DSP-only build without embedded weights.

## Documentation

Full documentation, benchmarks, and architecture notes are available at
[trailmix.tools](https://trailmix.tools) and in the
[trail mix repository](https://github.com/djpardis/trailmix).

## License

Dual-licensed under the MIT License or the Apache License, Version 2.0.
