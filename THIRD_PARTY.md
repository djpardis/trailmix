# Third-party software

The optional `trailmix-codecs` crate uses Symphonia 0.6 under the Mozilla Public
License 2.0. trail mix does not copy or modify Symphonia source code.

The MPL permits use in a larger work under different terms, but Symphonia and
any modifications to its covered files remain subject to the MPL. Distributors
must retain the applicable notices and provide the corresponding source for
covered modifications when the license requires it.

The core `trailmix`, `beat-salad`, `key-lime`, and `sampler-platter` crates do
not depend on Symphonia.

## Embedded key reranker weights

`key-lime` embeds `crates/key-lime/models/key-reranker-v1.f32` when the default
`reranker` feature is enabled. The file stores 21,528 float32 parameters
(86,112 bytes) for the labels-only `seed 1729` checkpoint described in
[arXiv:2611.02408](https://arxiv.org/abs/2611.02408).

- SHA-256: `3ff726768198d2bd18e2bf75b6b64310ff7982c796c411e378ee9766ec3a066b`
- Training data: public FMAKv2 labels-only training split (disjoint from the
  sealed 1,000-track FMAKv2 holdout, with no external model teacher targets).
- Weight license: dual-licensed under `MIT OR Apache-2.0`, matching `key-lime`.

## Model benchmarks

Model-based benchmark scripts under `benchmarks/baselines` run external tools
against local audio and local annotations. The repository does not vendor
external model source code, model weights, or converted artifacts. Each
external model comparison must record the source revision, artifact hash, code
license, weight license, training disclosure, preprocessing, and output
conversion before its results are used in a report.

First-party model backend work belongs in `trailmix-models`. Any backend that
wraps an external project needs a separate provenance, license, artifact, and
integration review before it becomes a shipped feature.

Run a dependency-license audit before publishing a crate or distributing a
binary. This file is a project record, not legal advice.
