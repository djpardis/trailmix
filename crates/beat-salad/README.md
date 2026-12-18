# beat-salad

Deterministic tempo, beat-position, and tempo-segment analysis for normalized
mono PCM audio, part of [trail mix](https://trailmix.tools).

`beat-salad` computes a 24-band spectral-flux onset envelope, estimates global
and local tempo via autocorrelation, and places beats with dynamic programming.
It accepts decoded mono `f32` PCM samples and has no codec or external runtime
dependencies.

## Usage

```rust
use beat_salad::{BeatConfig, analyze};

let analysis = analyze(&samples, sample_rate, BeatConfig::default());
println!("BPM: {:?}, beats: {}", analysis.global_bpm, analysis.beats.len());
```

## Documentation

Full documentation, benchmarks, and architecture notes are available at
[trailmix.tools](https://trailmix.tools) and in the
[trail mix repository](https://github.com/djpardis/trailmix).

## License

Dual-licensed under the MIT License or the Apache License, Version 2.0.
