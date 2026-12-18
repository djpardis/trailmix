# Roadmap

This roadmap tracks near-term work for trail mix releases and reproducible
benchmark artifacts. It is intentionally public-facing and focuses on concrete
engineering and evaluation tasks.

## Reproducible key-model releases

- Measure the embedded Rust key lime backend with the selected paper weights as
  a versioned release artifact, not only as the current size arithmetic.
  Record the exact commit or tag, stripped and unstripped binary size, whether
  codecs are included, embedded weight size, total installed size, latency, and
  exact agreement against the archived ONNX artifact on the sealed holdout
  before citing the smaller Rust package size in public results.

- Add a release audit command for paper-facing tags. The audit should verify the
  tag target, release notes, artifact hashes, split fingerprints, schema
  versions, selected seed, and reported metric values before a release is
  published.

- Archive paper-facing GitHub releases with Zenodo when account setup is
  available. Release notes should continue to record the commit, selected model
  state, schema versions, split fingerprint, seeds, metrics, artifact hashes,
  and evidence links.

## Evaluation hygiene

- Add machine-readable split manifests for training, validation, holdout,
  export, and latency fixtures. Include track identifiers, hashes when
  available, and a split fingerprint.

- Add an overlap check for benchmark runs. The check should verify that training
  data, fitted profiles, validation data, and reported evaluation sets have zero
  overlap by track ID or file hash.

- Record complete latency and memory metadata for future benchmark artifacts.
  This should include the exact CPU or SoC, OS, Rust target triple, backend
  version, thread count, corpus, warmup rule, timing harness, whether the
  measurement includes decoding, and end-to-end peak RAM (RSS) covering audio
  decode, DSP feature extraction, and neural inference together.

- Profile constrained hardware beyond Apple M-series desktops. Measure stripped
  binary size, single-threaded per-track latency, and peak RAM on mobile
  `arm64`, low-power Linux ARM or modest x86 machines, and embedded targets
  where practical, while scoping any unmeasured bare-metal target explicitly in
  limitations.

## Model and scorer work

### Offline distillation with permissive open-weight teachers

Future learned heads in trail mix follow the same design rule proven in key
lime: keep deterministic Rust DSP on device for signal extraction, run large
models strictly offline during training to generate soft targets and
pseudo-labels, and embed only compact pure-Rust student weights with zero
external ML runtime.

- **Permissive open-weight teacher policy:** Commercial and redistributed crate
  weights should be distilled only from teachers whose code and pretrained
  weights carry permissive licenses (such as Apache-2.0 multimodal audio models
  like `Gemma 4` and `Qwen3-Omni`, and MIT-licensed MIR models after verifying
  exact weight terms) over license-clean public audio (`FMA`, `MTG-Jamendo`,
  `SALAMI CC0`, or synthetic transitions built from those corpora). Models with
  `CC-BY-NC` or academic-only weights (`All-In-One`, `MuQ`, `MERT`, `HTDemucs`)
  may appear strictly as evaluation reference baselines, and closed API outputs
  with output-training or distribution restrictions should not be used to train
  shipped weights.
- **Modular size budget:** Keep each learned head behind its own Cargo feature
  flag so downstream callers only compile the heads they enable. Reuse shared
  Rust math primitives (matrix multiply, LayerNorm, GELU, row-by-row streaming
  self-attention, and 1D convolution) and evaluate raw embedded `f16` or
  per-channel `int8` weight storage (avoiding ONNX graph-metadata overhead) so
  the full multi-head analyzer remains roughly `2.2-3.3 MB` stripped with peak
  activation memory under `2 MB`.

### Prioritized analyzer roadmap

1. **Shared bar-level song structure, vocal presence, and local key segments:**
   Reuse bar-aligned features already computed across `beat-salad`, `key-lime`,
   and `sampler-platter` (up to 256 bars) inside one compact pure-Rust sequence
   model (`~60k-90k` params) emitting per-bar vocal probability (`p_vocal`),
   structural section boundaries (`intro`, `verse`, `buildup`, `drop`,
   `breakdown`, `outro`), and 25-way local key logits (`24 keys + no_key`) plus
   `p_key_change` decoded with phrase-aligned DP to upgrade
   `KeyAnalysis.segments` and `multi_key`. Train offline with Apache-2.0 audio
   LLM soft targets, Jamendo Singing Voice Detection, SALAMI CC0 boundaries,
   and a synthetic CC crossfade/modulation corpus with exact boundary times.

2. **Global BPM octave reranker (`beat-salad`):** Mirror key lime's reranker
   design for tempo. Have `beat-salad` DSP propose top harmonic tempo
   candidates (`T`, `T/2`, `2T`, `2T/3`, `3T/2`) alongside the compact
   tempogram and onset-band profile, and train a tiny pure-Rust candidate
   reranker (`~10k-30k` params) from Apache-2.0 audio LLM perceived-octave
   labels to resolve half-time and double-time ambiguity without manual BPM
   range presets.

3. **Automatic Fixed-vs-Flexible tempo regime and ramp segmentation
   (`beat-salad`):** Upgrade `tempo_segments`, `multi_tempo`, and
   `alternate_bpm` with a compact 1D tempogram sequence segmenter (`~30k-60k`
   params) and octave-aware DP trained on LLM regime labels (`steady`,
   `half_double_feel_change`, `live_drift`, `true_tempo_switch_or_ramp`) plus
   synthetic CC hard-cut, crossfade, and linear-ramp transitions. This keeps
   steady tracks grid-locked through breakdowns and half-time drops while
   modeling real tempo switches and ramps.

4. **Full-track `key lime` v2 (`no_key` gating) and audible meter
   (`beat-salad`):** Replace the leading-32 s chroma crop in `key-lime` with
   full-track multi-window or bar-pooled chroma, broaden multi-genre key
   supervision, and add a 25th `no_key` class for atonal or percussive audio.
   Add a compact `MeterEstimate` (`beats_per_bar`, binary vs. ternary
   subdivision, confidence) in `beat-salad` so `find_downbeat_phase` and
   `position_in_bar` handle `3/4`, `6/8`, `12/8`, `5/4`, and `7/8` instead of
   hardcoding `4/4`.

5. **Beat positions, Bar 1 downbeats, semantic tags, and deterministic audio
   hygiene:** Distill frame-level beat and downbeat activations from a
   permissive specialized MIR beat tracker into a compact dilated 1D TCN
   (`~30k-60k` params) feeding deterministic Ellis DP; add a bar-pooled
   semantic tag head (energy curve, groove, instrumentation); and add
   deterministic Rust DSP in `sampler-platter` for ITU-R BS.1770 LUFS loudness,
   true-peak clipping, silence-trim markers, and bandwidth-cutoff checks.

### Existing key lime follow-up checks

- Run a larger seed set for the compact key reranker and its main ablations.
  More seeds will make architecture and recipe comparisons easier to interpret.

- Verify `no_pos_emb` (`12,312` params) and reduced-capacity (`6,104` params)
  variants inside the native Rust crate alongside the full `21,528`-parameter
  checkpoint.

- Test whether the reranker can consume score vectors from other compact DSP key
  scorers. Start with libraries that can expose stable 24-key score vectors, and
  compare them under the same split and artifact rules as the trail mix scorer.

- Check alternative Essentia key profiles using only validation data for model
  or baseline selection. Holdout-only profile selection should be reported as a
  post hoc diagnostic, not as a baseline choice.

- Keep template-profile provenance documented. Any fitted key profile should
  record the corpus used for fitting and the evidence that reported holdouts
  were not used.

## Cross-corpus validation

- Expand external evaluation beyond the current small classical diagnostic set.
  A broader set of public or shareable corpora will make it easier to describe
  where the key reranker generalizes and where more training data is needed.

- Add repeatable summaries for error categories. Track exact, fifth, relative,
  parallel, and other errors for DSP, reranked, and learned baselines across the
  same manifests.

## Developer workflow

- Keep documentation-only CI lightweight so release-process updates are easy to
  review. Full Rust workspace checks should remain part of release readiness and
  code changes.

- Keep benchmark scripts usable without private local state. Scripts should
  either download public corpora, read documented local manifests, or fail with
  a clear message naming the missing input.
