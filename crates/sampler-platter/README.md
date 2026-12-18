# sampler-platter

Compact waveform overview generation for normalized mono PCM audio, part of
[trail mix](https://trailmix.tools).

`sampler-platter` summarizes mono `f32` PCM into display columns storing
minimum, maximum, RMS energy, normalized display height, and approximate
spectral centroid without retaining the source PCM buffer.

## Usage

```rust
use sampler_platter::generate_overview;

let overview = generate_overview(&samples, sample_rate, 1_500);
println!("Columns: {}", overview.columns.len());
```

## Documentation

Full documentation, benchmarks, and architecture notes are available at
[trailmix.tools](https://trailmix.tools) and in the
[trail mix repository](https://github.com/djpardis/trailmix).

## License

Dual-licensed under the MIT License or the Apache License, Version 2.0.
