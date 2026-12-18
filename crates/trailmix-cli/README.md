# trailmix-cli

Single-binary command-line analyzer for [trail mix](https://trailmix.tools).

`trailmix-cli` decodes common audio formats (AIFF, FLAC, MP3, MP4/AAC/ALAC, and
WAV) with Symphonia, runs tempo, beat, musical key, and waveform analysis
locally, and prints versioned `analysis-v1` JSON to standard output.

## Installation and usage

```sh
cargo install trailmix-cli
trailmix-cli song.mp3
```

Install without the embedded `key-lime` transformer reranker for a strictly
deterministic DSP-only binary:

```sh
cargo install trailmix-cli --no-default-features
```

## Documentation

Full documentation, benchmarks, and architecture notes are available at
[trailmix.tools](https://trailmix.tools) and in the
[trail mix repository](https://github.com/djpardis/trailmix).

## License

Dual-licensed under the MIT License or the Apache License, Version 2.0.
