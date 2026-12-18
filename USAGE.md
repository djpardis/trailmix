# Usage

trail mix accepts mono PCM plus analysis configuration. Use the
<strong class="crate-name">trailmix</strong> facade for one versioned result,
or call an analyzer crate when an application only needs tempo, key, or waveform
data.

## Command line

Install <strong class="crate-name">trailmix-cli</strong> from crates.io and run
it on an audio file:

```sh
cargo install trailmix-cli
trailmix-cli song.mp3
```

Install or run the DSP-only key estimator by disabling default features:

```sh
cargo install trailmix-cli --no-default-features
```

From a local checkout of the repository, run with Cargo directly:

```sh
cargo run -p trailmix-cli -- song.mp3
cargo run -p trailmix-cli --no-default-features -- song.mp3
```

## Decode an audio file

Add <strong class="crate-name">trailmix</strong> and
<strong class="crate-name">trailmix-codecs</strong> when trail mix should open
and decode the audio file:

```sh
cargo add trailmix
cargo add trailmix-codecs --features common-codecs
```

```rust
let analysis = trailmix_codecs::analyze_path(
    "song.mp3",
    trailmix::AnalysisConfig::default(),
)?;
```

## Analyze PCM

Add <strong class="crate-name">trailmix</strong> when an application already has
mono PCM:

```sh
cargo add trailmix
```

```rust
let analysis = trailmix::analyze(audio, trailmix::AnalysisConfig::default());
```

## Choose one analyzer

Call <strong class="crate-name">beat-salad</strong> for tempo and beats,
<strong class="crate-name">key-lime</strong> for key analysis, or
<strong class="crate-name">sampler-platter</strong> for waveform columns
(`cargo add beat-salad`, `cargo add key-lime`, or `cargo add sampler-platter`).
See [Architecture](ARCHITECTURE.md) for the input and output details.
