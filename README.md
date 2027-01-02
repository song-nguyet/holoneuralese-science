# HoloNeuralese Science Lab

Reproducible falsification and capacity experiments for [HoloNeuralese](https://github.com/song-nguyet/holoneuralese).

This repository contains standalone benchmark scripts and raw JSONL outputs for four studies:

1. **Correlated codebook capacity:** synthetic rank-64 concepts, dimension and load sweep.
2. **Stage-5 falsification:** global scalar quantization and same-role valid-codeword injection.
3. **Role algebra ablation:** Fourier-unitary roles versus Gaussian HRR roles.
4. **100-cell factorial:** five dimensions × five loads × four precision settings, five independent codebooks per cell (500 runs).

## Reproduce

Requires Python 3.10+, NumPy, and the published HoloNeuralese package:

```sh
python -m venv .venv
. .venv/bin/activate
python -m pip install numpy holoneuralese==2.1.0
python benchmarks/semantic_correlation_capacity.py
python benchmarks/stage5_falsification.py
python benchmarks/role_algebra_ablation.py
python benchmarks/experiment_100_factorial.py
```

Scripts use fixed seeds and print JSONL records. Existing result files are retained as the original run outputs. They are synthetic studies, not independent reproductions or evidence on natural-language embeddings. Each report states its conditions and limits; do not interpret the cell means as universal capacity guarantees.

## Current findings

- Retrieval capacity depends strongly on load and quantization. In the 100-cell sweep, mean Top-1 was about 99.5% near d/K=32 for float64/8/4-bit, but about 42.5% near d/K=8; 2-bit fell to about 73.1% and 16.0%, respectively.
- Fourier-unitary roles reduce self-inverse relative L2 error to numerical precision, but do not produce a consistent Top-1 advantage over Gaussian roles at easier loads.
- A valid codeword injected under the same public role can override an unauthenticated capsule. This does not test or defeat the keyed MAC; authenticated verification must precede decode.
- Synthetic correlated codebooks show another strong load interaction and do not establish performance on real embeddings.

## Relation to main project

Code and protocol: [song-nguyet/holoneuralese](https://github.com/song-nguyet/holoneuralese). The project README links here for experiment artifacts and detailed reports. File an issue here for replication disputes or alternative baselines.

## Banking77-trained CCA domain portability (protocol locked 2027-01-01)

The experiment fitted rank-32 CCA and centered-forward Procrustes using only 512 paired Banking77 anchors per replicate, froze both maps, then evaluated candidate codebooks on Banking77, SST-2 and AG News. At the primary SST-2/E5/K=32/g4 endpoint, CCA scored **3.938%** versus **2.016%** for centered-forward, a paired **+1.922 pp [95% CI +1.172, +2.688]** over 50 replicates. This is a directional but sub-material gain relative to the preregistered +5 pp threshold; CCA remained **83.938 pp below E5 self-space**. The Banking77/E5 in-domain gain was **+47.141 pp**, so the large effect did not transfer at the same scale. SST-2 appeared in earlier project studies; this is owner-run identity-retrieval evidence, not independent replication. See the [bilingual report](https://github.com/song-nguyet/holoneuralese/blob/main/docs/cca_banking77_domain_portability.md), [frozen protocol](https://github.com/song-nguyet/holoneuralese/blob/main/docs/cca_banking77_domain_portability_preregistration.md), [runner](benchmarks/cca_banking77_train_domain_portability.py), and [aggregate result JSONL](benchmarks/cca_banking77_train_domain_portability_results.jsonl).

## Balanced multi-domain CCA leave-one-domain-out test (protocol locked 2027-01-02)

This leave-one-domain-out study held one of Banking77, SST-2 or AG News entirely out of map fitting. It compared rank-32 CCA fitted on 256 paired anchors from each of the other two domains with separate 512-anchor fits from either source. On the primary SST-2/E5/K=32 endpoint, balanced CCA scored **7.078%** and exceeded the mean single-source CCA score by **+1.352 pp [95% CI +0.641, +2.102]**, below the registered +5 pp threshold. It did not clearly beat AG-News-only CCA and remained **78.734 pp below E5 self-space**. Balanced CCA beat balanced Procrustes by **+3.734 pp [2.891, 4.547]**. See the [bilingual report](https://github.com/song-nguyet/holoneuralese/blob/main/docs/cca_balanced_multidomain_lodo.md), [locked protocol](https://github.com/song-nguyet/holoneuralese/blob/main/docs/cca_balanced_multidomain_lodo_preregistration.md), [runner](benchmarks/cca_balanced_multidomain_lodo.py), and [raw aggregate JSONL](benchmarks/cca_balanced_multidomain_lodo_results.jsonl).

## Real-embedding CCA anchor-corruption test (protocol locked 2027-01-02)

This preregistered stress test fit CCA r=32 and centered Procrustes at five Banking77 anchor-corruption levels: 0, 26, 51, 102 or 205 mismatched E5 partners among 512 anchors. It evaluated fixed candidate pools from Banking77, SST-2 and AG News. At the primary 20%-corruption Banking77/E5/K=32/g4 endpoint, CCA scored **38.734%** versus **25.125%** for centered-forward, paired gain **+13.609 pp [95% CI +11.312, +15.922]**, positive in 48/50 replicates and above the +5 pp materiality rule. CCA fell **42.516 pp** versus its clean-anchor score and remained **44.094 pp below E5 self-space**. At 40% corruption, CCA's +1.094 pp advantage had a CI including zero. This supports a relative advantage through 20% under this controlled derangement, with substantial absolute degradation. See the [bilingual report](https://github.com/song-nguyet/holoneuralese/blob/main/docs/cca_real_anchor_corruption.md), [locked protocol](https://github.com/song-nguyet/holoneuralese/blob/main/docs/cca_real_anchor_corruption_preregistration.md), [runner](benchmarks/cca_real_anchor_corruption.py), and [raw aggregate JSONL](benchmarks/cca_real_anchor_corruption_results.jsonl).

## CCA covariance-shrinkage sensitivity (protocol locked 2027-01-02)

This sensitivity study fit rank-32 CCA on the same 512 Banking77 anchors at five frozen covariance-shrinkage coefficients (`rho = 0.001, 0.01, 0.05, 0.25, 1.0`) and applied each map to shared candidates from Banking77, SST-2 and AG News. The primary ±5 pp equivalence rule failed: at Banking77/E5/K=32, rho=.001 scored **55.719%** versus **80.938%** at rho=.05 (−25.219 pp [95% CI −27.641, −22.766]); rho=1.0 changed the point estimate by **+4.031 pp** [1.828, 6.219], with its CI extending past +5 pp. The full five-rho range was **31.016 pp** on Banking77. All five settings still beat centered Procrustes on that pool at K=32. See the [bilingual report](https://github.com/song-nguyet/holoneuralese/blob/main/docs/cca_shrinkage_sensitivity.md), [locked protocol](https://github.com/song-nguyet/holoneuralese/blob/main/docs/cca_shrinkage_sensitivity_preregistration.md), [runner](benchmarks/cca_shrinkage_sensitivity.py), and [aggregate JSONL](benchmarks/cca_shrinkage_sensitivity_results.jsonl).

## CCA paired-anchor budget (protocol locked 2027-01-02)

With 50 preregistered paired replicates, the primary Banking77/E5/K=32/g4 endpoint at 256 anchors gave CCA r=32 62.469% codebook-ID Top-1 versus 26.000% for centered-forward Procrustes: +36.469 pp (paired 95% CI +33.562 to +39.391; positive in 50/50 replicates), exceeding the registered +5 pp material-gain threshold. CCA at 256 anchors was still 18.781 pp below its 512-anchor reference. Secondary gains were +0.609…+2.141 pp on SST-2 and +1.000…+2.906 pp on AG News; absolute cross-domain retrieval remained low. This is codebook-ID retrieval, not task accuracy or general interoperability. See the [bilingual result report](https://github.com/song-nguyet/holoneuralese/blob/main/docs/cca_anchor_budget.md), [locked preregistration](https://github.com/song-nguyet/holoneuralese/blob/main/docs/cca_anchor_budget_preregistration.md), [runner](benchmarks/cca_anchor_budget.py), and [JSONL measurements](benchmarks/cca_anchor_budget_results.jsonl).

## License

MIT, matching the parent project. Experiment results are provided for reproducibility; scripts are the authoritative measurement definitions.

## Space-link channel Monte Carlo (2026-12-31)

`benchmarks/space_channel_monte_carlo.py` runs 9,000 independent transmissions: d=1024, 128-item codebook, K=16 and K=48, 500 channel realizations per scenario/load. Scenarios are AWGN at 20/10/0/−10 dB, 10% coordinate erasure, 1–4 impulsive coordinate errors, a 16-sample burst, and 20% coordinate block fade. Per-trial outputs and confidence intervals are in `benchmarks/space_channel_monte_carlo_results.jsonl`.

At K=16, clean/10%-erasure/20%-fade Top-1 is 100%, AWGN 0 dB is 99.85%, but −10 dB falls to 44.3%. At K=48, clean is 97.0%, AWGN 0 dB is 74.0%, −10 dB is 13.1%, and impulsive/burst interference gives 52.3%/49.5%. This supports tolerance to missing coordinates in these settings but rejects a blanket space-resilience claim. These are synthetic coordinate-domain channels, not RF link budgets, orbital simulations, or hardware radiation tests.

## Receiver contribution: MAD impulse winsorization (2026-12-31)

Probe: `benchmarks/space_robust_receiver_probe.py`, 300 paired trials per cell, raw vs 4/6/8 robust-sigma coordinate clipping. Source helper in the parent package: `holoneuralese.winsorize_channel_impulses()` (new in the linked project source; not part of published 2.1.0 yet).

At K=48, 4σ clipping raised Top-1 from 52.1% to 96.2% under sparse impulses and from 49.6% to 91.5% under a 16-coordinate burst. Clean accuracy stayed 97.0%; AWGN 0 dB was unchanged near 73.8%. At K=16, impulse/burst scores rose from 95.2%/96.0% to 100%. This is an opt-in sparse-outlier mitigation, not an AWGN denoiser or a general space-hardening guarantee. Full results: `benchmarks/space_robust_receiver_probe_results.jsonl`.

## Scientific legitimacy audit

The bilingual evidence audit, claim-by-claim verdict, and prioritized repair plan are in [`docs/scientific_legitimacy_audit.md`](docs/scientific_legitimacy_audit.md). It distinguishes mathematical correctness, synthetic measurements, real-embedding evidence, engineering utility, and unsupported generalizations.

## Receiver operating-envelope falsification

`benchmarks/space_burst_operating_envelope.py` measures 54 cells: K=16/48, burst lengths 1/16/64, amplitude 0/4/12× capsule coordinate RMS, raw/4σ/6σ clipping, 30 independent transmissions/cell. A 4σ filter lifts K=48 Top-1 from 50.3% to 90.8% for a 16-coordinate 12×RMS burst, but only from 15.1% to 63.1% for a 64-coordinate 12×RMS burst; 6σ reaches 39.1%. K=16 reaches 98.3% for that long burst with 4σ. The residual vector error remains >1.0 at K=48, so recovery is incomplete. This falsifies any claim that winsorization makes strong burst channels generally safe. Raw data: `benchmarks/space_burst_operating_envelope_results.jsonl`.

## Long paired validation (1,000 trials/cell)

`benchmarks/space_receiver_longrun.py` runs 10,000 transmissions across K=16/48 × five channel cases. Raw and 4σ receiver use the same draws; 3,000-replicate bootstrap CIs are over paired trial-level Top-1 deltas. At K=48: sparse impulse 53.43%→96.50% (gain +43.07 pp, CI +42.01…+44.11); 16-sample burst 49.47%→91.57% (+42.10 pp, CI +41.68…+42.52); 64-sample burst 15.98%→64.34% (+48.36 pp, CI +47.92…+48.81). AWGN 0 dB remains 73.80% with a CI including zero. At K=16, 64-sample burst is 49.46%→99.17%. Thus clipping is strongly useful for sparse/short burst noise but still does not make long bursts reliable at high load. Synthetic channel only.

## Cross-model alignment under poisoned anchors

`benchmarks/alignment_anchor_poisoning.py` evaluates 16 synthetic cells (d=64/128, d or 2d anchors, 0/10/20/30% corrupted training correspondences), 20 seeds/cell, 256 held-out pairs, 3% embedding noise. At d=64 with 2d anchors and 20% poison, residual-trimmed Procrustes improves held-out cosine 0.815→0.957; at 30% poison, 0.723→0.893. With only d anchors, the full-rank fit cannot trim observations and shows no improvement. Top-1 often saturates at 100%, so cosine exposes degradation hidden by retrieval accuracy. This is synthetic evidence only, not validation on real model pairs.

## Resonator compositional interference

`benchmarks/resonator_compositional_interference.py` tests one full-weight target triple with 0/1/3 half-weight distractor triples (d=512, 40 trials/cell). Exact target recovery for 20-item factor codebooks is 87.5% without distractors and 82.5% with either 1 or 3 distractors. The confidence gate returned no confident nonexistent triple in 240 trials, but can select a real lower-weight distractor: any-real-triple recovery was 90–92.5%, above exact-target recovery. This limits “exact factorization” claims under larger codebooks and multi-triple superposition; the study is synthetic.

## Ten boundary experiments and a fixed confidence bug

`benchmarks/ten_boundary_experiments.py` runs 40 cells / 4,000 seeded trials across branch-weight imbalance, candidate count, near-duplicate symbols, namespace mismatch, same-role collisions, signed overlap, missing branches, summation order, load, and random-input confidence. Highlights: a target branch at half the amplitude of 15 interferers recovered only 35%; a 0.99-cosine near-duplicate candidate reduced Top-1 to 64%; equal-weight same-role collisions selected target/decoy about 48/52; and load Top-1 fell 99.2%→35.0% from K=16→64.

The suite exposed scale-dependent resonator confidence: unnormalized random vectors were falsely confident 100/100 times with similarity >1, while the same directions at unit norm were 0/100. The parent project fixed this at commit `450d2b3475228c8389c9a382e653efccf81d1e1e` by normalizing the input and codebook rows. The rerun was scale invariant and produced 0/100 false-confidence calls for both input scales. This fixes score scaling; confidence calibration on real tasks remains unproven.

## Long resonator confidence calibration

One billion calls was not feasible: a 1,000-call pilot took 6.7 seconds, or roughly 77 days for 1e9 calls. We ran 10,002 actual API calls: 5,001 random non-composites and 5,001 exact composites, d=64, six items per codebook, at scales 1e-4/1/1e4. With confidence threshold 0.5, random-null false confidence was 2/1,667 (0.12%) at scales 1e-4 and 1, 0/1,667 at 1e4; positive composite confidence/exact recovery was 80.4–82.7%. Score is clamped to [-1,1], but the threshold remains imperfect. Small-d synthetic calibration only. See raw results in `benchmarks/resonator_confidence_10k_results.jsonl`.

## Confidence field semantics

The parent API defines `similarity` as normalized reconstruction cosine,
not as a probability that a factor triple is correct. `confident` is only the
boolean result of comparing that score with the supplied
`confidence_threshold` (default 0.5). The threshold must be calibrated on
held-out data for the intended task and codebook; the 10,002-call run above is
small-d synthetic evidence and does not provide a general calibration.
The parent API returns both the threshold and the explicit semantics tag:
`normalized_reconstruction_cosine_threshold_not_probability`.

## Optional authenticated transport / Vận chuyển xác thực tùy chọn (2026-12-29)

The parent repository now contains an optional AES-256-GCM transport wrapper
for serialized capsule bytes. It requires a 32-byte key, uses a 96-bit nonce,
authenticates caller-supplied associated data, and bounds payloads at 4 MiB.
The basic envelope does not reject replay. A sequenced envelope authenticates
a 64-bit sequence number and can be checked with the thread-safe in-process
`ReplayWindow`, which allows bounded reordering and rejects duplicates or
sequences outside its window. Its state is memory-only: restart persistence,
coordination across receivers, key provisioning, and integration with MCP
remain application responsibilities. MCP tools continue to receive bare NTP
URIs, so a caller must authenticate and decrypt before dispatch.

Repo tests cover round-trip, wrong-key and tamper rejection, associated-data
binding, malformed inputs, authenticated sequence handling, replay rejection,
and bounded reordering. These are implementation tests, not an independent
security audit or deployment validation. The code is on the parent repository
branch; the published PyPI release has not yet been updated to include this
optional extra.

Kho mã chính hiện có wrapper vận chuyển AES-256-GCM tùy chọn cho byte capsule
đã serialize. Wrapper yêu cầu khóa 32 byte, nonce 96 bit, xác thực dữ liệu liên
kết do caller cung cấp và giới hạn payload 4 MiB. Envelope cơ bản không tự
chống phát lại. Envelope có sequence xác thực số thứ tự 64 bit và có thể được
kiểm tra bằng `ReplayWindow` an toàn giữa các thread trong một tiến trình;
helper cho phép đảo thứ tự trong giới hạn cửa sổ, đồng thời từ chối bản trùng
hoặc quá cũ. Trạng thái chỉ ở RAM: lưu bền qua restart, đồng bộ nhiều receiver,
cấp phát khóa và tích hợp MCP vẫn thuộc về ứng dụng. MCP vẫn nhận NTP URI thô,
nên caller phải xác thực và giải mã trước khi dispatch.

Test của repo kiểm tra round-trip, sai khóa/sửa ciphertext, gắn associated data,
input sai định dạng, xác thực sequence, từ chối replay và đảo thứ tự có giới
hạn. Đây là test triển khai, không phải kiểm toán bảo mật độc lập hay xác nhận
triển khai thực tế. Mã đã có trên nhánh repo chính; bản PyPI hiện hành chưa được
cập nhật để chứa optional extra này.

## Unicode text-feature stress / Thử sức encoder văn bản Unicode

`benchmarks/unicode_text_feature_stress.py` compares the previous ASCII-only
normalizer with the NFKC plus Unicode-aware normalizer now in the parent
package. It uses 8 script groups, 5 seeded codebooks per group, 1,000
synthetic role-coded strings per codebook, 128 held-out identity queries, and
128-dimensional hashed text features. Raw per-seed records are in
`benchmarks/unicode_text_feature_stress_results.jsonl`.

For Cyrillic, Arabic, Devanagari, Han, Japanese, and Greek, the old cleaner
removed every value token: each 1,000-entry role-coded codebook collapsed to
one feature vector, and deterministic Top-1 was 1/128 (0.781%) because all
scores tied and `argmax` chose the first entry. The Unicode candidate retained
all 1,000 vectors and reached 100% on the exact and separator-variant identity
queries. English ASCII stayed at 100% under both. Vietnamese role-coded
identity was already high because some unaccented letters survived, but a
separate tone-mark probe preserved only 8/24 distinct forms with the old
cleaner and 24/24 with the candidate. NFKC also equated fullwidth ASCII and
composed/decomposed Vietnamese forms in the tested probes.

The candidate only improves orthographic input preservation. These seeded
fixtures do not test language understanding, translation, natural paraphrase,
cross-language alignment, or real user queries. The 100% identity score is a
representation check, not a semantic accuracy claim. The run used Python
3.14.10 / Unicode database 16.0.0 and took about 20 seconds on the owner host.

Reproduce with Python 3.10+ and NumPy:

```sh
python benchmarks/unicode_text_feature_stress.py
```

`benchmarks/unicode_text_feature_stress.py` chạy phép đối chiếu giữa bộ lọc
ASCII cũ và bộ lọc Unicode NFKC mới trong repo chính. Thí nghiệm có 8 nhóm
chữ viết, 5 codebook seed mỗi nhóm, 1.000 chuỗi role-coded tổng hợp mỗi
codebook, 128 truy vấn identity và feature vector 128 chiều. Dữ liệu thô theo
seed nằm trong `benchmarks/unicode_text_feature_stress_results.jsonl`.

Ở Cyrillic, Arabic, Devanagari, Han, tiếng Nhật và Greek, bộ lọc cũ xóa hết
phần value: mỗi codebook 1.000 phần tử sụp còn một vector; Top-1 tất định là
1/128 (0,781%) do mọi score hòa và `argmax` chọn phần tử đầu. Candidate Unicode
giữ đủ 1.000 vector và đạt 100% ở truy vấn identity nguyên văn cũng như biến
thể dấu phân cách. Tiếng Anh ASCII vẫn đạt 100% ở cả hai. Identity tiếng Việt
đã cao vì còn một số chữ không dấu, nhưng phép thử dấu thanh riêng chỉ giữ
được 8/24 dạng khác nhau ở bộ lọc cũ và 24/24 ở candidate. NFKC cũng làm hai
dạng fullwidth ASCII và Unicode tổ hợp/tách rời giống nhau trong các probe.

Candidate chỉ cải thiện việc giữ biểu diễn ký tự. Fixture seed không kiểm tra
hiểu ngôn ngữ, dịch, paraphrase tự nhiên, căn chỉnh xuyên ngôn ngữ hay truy vấn
người dùng thật. Điểm identity 100% là kiểm tra biểu diễn, không phải độ chính
xác ngữ nghĩa. Lượt chạy dùng Python 3.14.10 / Unicode database 16.0.0, mất
khoảng 20 giây trên máy chạy thí nghiệm.

## Independent-codebook precision frontier (2026-12-30)

`benchmarks/independent_codebook_precision_frontier.py` compares f16, uniform
i4 and Gaussian Lloyd–Max g4 over 12 independently seeded M=256 unitary
codebooks, d=1024 and K=112/128/144/160. The role namespace and two capsule
branch-index/weight draws per K are fixed across codebooks; each precision is
paired on the same source capsules. Confidence intervals bootstrap the 12
codebook means, so they measure codebook variation conditional on those fixed
draws.

Refine8 Top-1, shown as `f16 / i4 / g4`, was 1.000 / 1.000 / 1.000 at K=112;
0.863 / 0.786 / 0.815 at K=128; 0.377 / 0.349 / 0.348 at K=144; and 0.263 /
0.246 / 0.267 at K=160. The paired g4−i4 changes were +2.93 percentage points
(95% CI −5.99…+12.99) at K=128, −0.06 pp (−2.72…+2.55) at K=144, and +2.11 pp
(+0.23…+3.75) at K=160. The last interval is exploratory and uncorrected for
the four load comparisons. Mean whole-capsule cosine was about 0.995 for g4
and 0.990 for i4, with effectively equal serialized size. Better vector
fidelity did not create a consistent retrieval advantage.

This is a synthetic owner-run study, not external replication or evaluation
on learned embeddings. The intervals do not include broad capsule-sampling
uncertainty; only two shared capsule draws were used at each load. Protocol,
all decoder results, detailed limits and Vietnamese interpretation are in
[`docs/independent_codebook_precision_frontier.md`](docs/independent_codebook_precision_frontier.md).
Raw rows are in
`benchmarks/independent_codebook_precision_frontier_results.jsonl`.

To rerun the script, check out the main HoloNeuralese repository version that
contains the joint residual decoder and g4 serializer, then from this repo run
`PYTHONPATH=/path/to/holoneuralese/src python benchmarks/independent_codebook_precision_frontier.py`.

### Prospective follow-up protocol

Before the larger run, the primary contrast and decision language were locked
in [`docs/precision_frontier_preregistration.md`](docs/precision_frontier_preregistration.md):
50 codebook seeds, four independently sampled capsule compositions per
codebook/load, and primary paired g4−i4 refine8 Top-1 at K=128. The earlier
12-seed pilot is disclosed; this is an analysis-locked follow-up, not a blind
preregistration. The script supports the frozen run with
`--codebooks 50 --capsules-per-cell 4 --capsule-seed-mode independent`.

### 50-codebook result

The completed run has 50 codebook seeds × 4 capsule compositions/load, with
paired f16/i4/g4 round-trips and 10,000-resample bootstrap intervals over
codebook-group means. At the primary K=128 boundary, refine8 Top-1 was 0.864 /
0.755 / 0.824 (`f16 / i4 / g4`). The pre-registered g4−i4 contrast was
**+6.86 pp [95% CI +3.09,+10.64]**, meeting the locked +2 pp materiality rule
for this synthetic condition. At K=144 the CI includes zero; at K=160 g4's
gain is under 1 pp; K=112 is at ceiling for all formats. This supports a
load-specific g4 benefit over i4 in the synthetic unitary codebook family; it
does not show learned-embedding or external-replication performance.

The full bilingual analysis is in
[`docs/independent_codebook_precision_frontier_50x4.md`](docs/independent_codebook_precision_frontier_50x4.md);
raw rows are in `benchmarks/precision_frontier_50x4_results.jsonl`.

## Learned-embedding precision probe

`benchmarks/export_minilm_stsb_test_embeddings.py` now exports 2,552 × 384
sentence vectors from a pinned MiniLM ONNX checkpoint and the pinned STS-B
test split through the Android ONNX Runtime AAR and C++ runner. STS-B scores
are not used. The analysis-locked K=48 g4−i4 comparison is in
[`docs/learned_embedding_stsb_preregistration.md`](docs/learned_embedding_stsb_preregistration.md).
The generic f16/i4/g4 and direct index/UTF-8 byte probe is
`benchmarks/learned_embedding_precision_frontier.py`; its method and limits
are documented in
[`docs/learned_embedding_precision_frontier_protocol.md`](docs/learned_embedding_precision_frontier_protocol.md).
The local NPZ vectors are kept outside this repository; only aggregate
benchmark rows are published.

### Learned-embedding result (2026-12-30)

The pinned MiniLM ONNX model produced 2,552 × 384 vectors from the STS-B test
sentences; score labels were not used. At the analysis-locked K=48 boundary,
g4−i4 refine8 Top-1 was +1.80 pp [95% CI −2.32,+5.99], which is inconclusive
and below the +2 pp materiality threshold. The synthetic K=128 gain of +6.86
pp did not transfer to this learned pool. At K=48 a shared-codebook direct-ID
baseline uses 112 bytes versus 538 bytes for g4 and is exact by construction.

The full bilingual analysis, model/data/runtime hashes and limitations are in
[`docs/learned_embedding_precision_frontier_stsb.md`](docs/learned_embedding_precision_frontier_stsb.md);
aggregate rows are in
[`benchmarks/learned_embedding_precision_frontier_stsb_results.jsonl`](benchmarks/learned_embedding_precision_frontier_stsb_results.jsonl).
This is one model and one dataset split, with overlapping subsets; it is not
independent replication or evidence for arbitrary LLM hidden-state exchange.

### Second dataset-domain follow-up: AG News (2026-12-30)

The preregistered follow-up used all 7,600 unique AG News test texts with the
same pinned MiniLM checkpoint and the same 50-subset × 4-capsule protocol.
At K=48, g4−i4 refine8 Top-1 was +4.09 pp [95% CI −0.20,+8.45], so it remains
inconclusive and misses the +2 pp materiality rule. The point estimate is
larger than STS-B's +1.80 pp, but the intervals overlap broadly. The 112-byte
direct-ID baseline remains smaller than the 537.5-byte g4 frame and exact by
construction under shared-codebook/role-order assumptions.

Full bilingual analysis, checksums and limits:
[`docs/learned_embedding_precision_frontier_agnews.md`](docs/learned_embedding_precision_frontier_agnews.md);
preregistration:
[`docs/learned_embedding_agnews_preregistration.md`](docs/learned_embedding_agnews_preregistration.md);
aggregate rows:
[`benchmarks/learned_embedding_precision_frontier_agnews_results.jsonl`](benchmarks/learned_embedding_precision_frontier_agnews_results.jsonl).
This adds dataset-domain evidence for one model; it is not an external
reproduction or model-family generalization result.


## Cross-model capsule transfer: MiniLM → BGE (2026-12-30)

A preregistered owner-run stress test fitted paired-anchor Procrustes maps
between pinned MiniLM and BGE-small sentence embeddings, then measured real
multi-role capsule round-trips on 7,600 AG News test texts. At 512 anchors,
K=32 and g4 encoding, alignment raised refine8 Top-1 by **7.27 percentage
points [95% CI 6.52, 8.02]** over unaligned MiniLM, exceeding the registered
5-point materiality threshold. The aligned capsule still reached only
**9.28%**, compared with **99.67%** for the BGE self-space capsule. Individual
aligned fp16 vectors reached 100% in the separate nearest-neighbor control.
This is a positive alignment effect inside a failed practical capsule-transfer
result; it shows that the held-out individual-vector result does not predict
successful multi-role superposition.

The full bilingual report and limitations are in
[`docs/cross_model_capsule_transfer_agnews.md`](docs/cross_model_capsule_transfer_agnews.md);
the frozen protocol is in
[`docs/cross_model_capsule_transfer_agnews_preregistration.md`](docs/cross_model_capsule_transfer_agnews_preregistration.md).
Reproduction code and aggregate-only results are in
[`benchmarks/cross_model_capsule_transfer_agnews.py`](benchmarks/cross_model_capsule_transfer_agnews.py)
and [`benchmarks/cross_model_capsule_transfer_agnews_results.jsonl`](benchmarks/cross_model_capsule_transfer_agnews_results.jsonl).
The BGE exporter and Android ONNX runner are included. Texts and embedding
vectors remain outside Git.

**VI.** Thí nghiệm đăng ký trước dùng Procrustes với anchor ghép cặp giữa
MiniLM và BGE-small, sau đó đo truyền capsule nhiều vai trò trên 7.600 tin
AG News. Ở 512 anchor, K=32, g4, căn chỉnh tăng Top-1 thêm **7,27 điểm phần
trăm [KTC 95%: 6,52–8,02]** so với MiniLM chưa căn chỉnh, vượt ngưỡng hiệu
ứng thực tiễn 5 điểm đã đăng ký. Dù vậy capsule đã căn chỉnh chỉ đạt
**9,28%**, so với **99,67%** của capsule BGE tự thân; vector fp16 riêng lẻ
đạt 100% ở phép kiểm tra nearest-neighbor. Kết quả cho thấy căn chỉnh vector
riêng lẻ chưa giữ được hình học chồng chập nhiều vai trò. Báo cáo song ngữ,
quy trình và dữ liệu tổng hợp được liên kết ở trên.


## Geometry-aware cross-model capsule transfer (2026-12-31)

The prospective follow-up added E5-small-v2 as a third encoder and used SST-2 movie-review validation text outside the AG News domain. At the registered MiniLM→E5 SST-2 cell (512 anchors, K=32, g4), covariance-whitened Procrustes reached **5.03% Top-1**, below the centered orthogonal map at **9.13%**. The paired difference was **−4.09 percentage points [95% CI −4.94, −3.25]**, opposite the preregistered +5 pp improvement criterion. Whitening raised mean paired cosine from 0.7799 to 0.8484 while lowering direct fp16 nearest-neighbor Top-1 from 99.80% to 93.39%.

The AG News secondary pairs had the same direction: whitened was 3.19 pp below centered Procrustes for BGE and 5.16 pp below for E5. E5 self-space Top-1 was 86.83% at the primary cell. This falsifies the tested shrinkage-whitening repair under these protocols; it does not rule out all non-orthogonal maps.

Full bilingual report: [docs/geometry_aware_cross_model_ood.md](docs/geometry_aware_cross_model_ood.md). Frozen protocol and numerical amendment: [docs/geometry_aware_cross_model_ood_preregistration.md](docs/geometry_aware_cross_model_ood_preregistration.md). The runner and aggregate-only JSONL are in benchmarks/geometry_aware_cross_model_ood.py and benchmarks/geometry_aware_cross_model_ood_results.jsonl. The artifact contains 5,000 per-replicate cell rows, 100 summaries and 54 paired contrasts; texts, labels and vectors remain outside Git.

**VI.** Thí nghiệm theo dõi thêm encoder E5-small-v2 và tập câu đánh giá phim SST-2, ngoài miền tin tức AG News. Ở ô MiniLM→E5 đã đăng ký (512 anchor, K=32, g4), Procrustes whitening đạt **5,03% Top-1**, thấp hơn ánh xạ trực giao có tâm (**9,13%**). Chênh lệch ghép cặp là **−4,09 điểm phần trăm [KTC 95% −4,94 đến −3,25]**, ngược với tiêu chí cải thiện +5 điểm đã đăng ký. Whitening làm cosine trung bình tăng từ 0,7799 lên 0,8484 nhưng làm Top-1 của vector fp16 riêng lẻ giảm từ 99,80% xuống 93,39%.

Hai cặp phụ trên AG News cũng cùng chiều: whitening thấp hơn 3,19 điểm so với Procrustes có tâm cho BGE và 5,16 điểm cho E5. E5 tự thân đạt 86,83% Top-1 ở ô chính. Kết quả bác bỏ cách sửa whitening co phương sai đã thử trong protocol này, chưa bác bỏ mọi phép ánh xạ phi trực giao.

## Reverse-codebook transfer (2026-12-31)

The registered experiment kept MiniLM capsules in sender coordinates and mapped the receiver's BGE/E5 codebook backward with the transpose of the centered paired-anchor Procrustes rotation. At the primary SST-2/E5 cell (512 anchors, K=32, g4), reverse-codebook Top-1 was **7.94%**, versus **9.13%** for centered-forward mapping: **−1.188 pp [95% CI −2.141, −0.250]**. Reverse mapping exceeded unaligned transfer by **5.172 pp**, but remained **78.891 pp** below E5 self-space. The tested reverse placement therefore did not improve over the forward map; this does not rule out every receiver-side or learned method.

Full bilingual results, pinned inputs, wire accounting and reproduction: [`docs/reverse_codebook_transfer.md`](docs/reverse_codebook_transfer.md). Frozen protocol: [`docs/reverse_codebook_transfer_preregistration.md`](docs/reverse_codebook_transfer_preregistration.md). Runner and aggregate-only rows: `benchmarks/reverse_codebook_cross_model_transfer.py` and `benchmarks/reverse_codebook_cross_model_transfer_results.jsonl` (6,000 per-replicate cells, 120 summaries, 72 paired contrasts; SHA-256 `710f7dbf8b339e708ca09f548a98b6bd8d9ec17297d359a774ed9d10153483af`). Texts, labels and vectors remain outside Git.

**VI.** Thí nghiệm đăng ký trước giữ capsule MiniLM trong hệ tọa độ bên gửi và ánh xạ ngược codebook BGE/E5 của bên nhận bằng chuyển vị của phép quay Procrustes có tâm. Ở ô SST-2/E5 chính (512 anchor, K=32, g4), phép đảo đạt **7,94%**, thấp hơn phép ánh xạ thuận có tâm (**9,13%**) với chênh lệch **−1,188 điểm phần trăm [KTC 95% −2,141 đến −0,250]**. Phép đảo cao hơn truyền không căn chỉnh **5,172 điểm**, nhưng vẫn thấp hơn E5 tự thân **78,891 điểm**. Vì vậy, cách đặt phép biến đổi ở codebook nhận đã thử không cải thiện baseline ánh xạ thuận; kết quả không bác bỏ mọi phương pháp phía nhận hoặc phép ánh xạ học được.

## Rank-truncated paired CCA subspaces (2026-12-31)

The registered r=128 primary at SST-2/E5, 512 anchors, K=32, g4 scored **6.92%**, versus **9.13%** for centered-forward Procrustes: **−2.203 pp [95% CI −3.141, −1.234]**. It failed the registered +5 pp improvement threshold. The fixed descriptive rank sweep found r=32 at **16.41%**, **+7.281 pp [6.062, 8.547]** over centered forward. This was the strongest rank at the primary cell and had a positive point estimate in all 18 pool × anchor × load cells, but the sweep was not multiplicity-adjusted; r=32 needs a confirmatory preregistered run. It still remained far below E5 self-space at 86.83%.

CCA r=32 results at 512 anchors/K=32 were 26.08% for AG News/BGE, 21.08% for AG News/E5 and 16.41% for SST-2/E5. Higher retained ranks sharply reduced capsule Top-1. At SST-2, r=32 had 93.44% direct fp16-vector Top-1 and mean paired cosine 0.6962, both below centered forward (99.80%, 0.7799), despite higher capsule recovery. This shows the task's multi-role score is not determined by isolated-vector similarity alone.

The first direct full-matrix CCA SVD stopped at replicate 27 due to rank-related non-convergence. No score summaries were inspected. A published numerical amendment changed it to QR-reduced SVD with deterministic nullspace completion; the partial checkpoint was discarded and the full 50-replicate sweep completed. The [bilingual report](docs/canonical_cca_subspace_transfer.md) contains the amendment, full rank table, pinned input hashes, wire accounting and reproduction command. Frozen protocol: [preregistration](docs/canonical_cca_subspace_transfer_preregistration.md). Runner and aggregate-only rows: `benchmarks/canonical_cca_subspace_transfer.py` and `benchmarks/canonical_cca_subspace_transfer_results.jsonl` (9,000 cells, 180 summaries, 126 paired contrasts; SHA-256 `267914eb7211590051b75206227d5eeae94a9d051abc7c996d386b26e4219fa4`). Source text, labels and embeddings remain outside Git.

**VI.** Endpoint r=128 đã đăng ký đạt **6,92%**, thấp hơn Procrustes thuận có tâm (**9,13%**) với chênh lệch **−2,203 điểm phần trăm [KTC 95% −3,141 đến −1,234]**; ngưỡng cải thiện +5 điểm không đạt. Quét hạng mô tả cho thấy r=32 đạt **16,41%**, cao hơn baseline **7,281 điểm** [6,062–8,547]. Kết quả r=32 có điểm dương ở cả 18 ô pool/anchor/load, nhưng chưa điều chỉnh đa so sánh và cần một phép xác nhận đăng ký trước riêng. r=32 vẫn thấp xa E5 tự thân (86,83%).

## Confirmatory CCA r=32 on BANKING77 (2027-01-01)

The fixed rank-32 CCA result replicated on 3,080 new banking-support queries. At the registered MiniLM→E5 cell (512 anchors/K=32/g4), CCA reached **80.16% Top-1**, versus **33.02%** for centered-forward Procrustes: **+47.141 pp [95% CI +45.062, +49.188]**, positive in all 50 paired replicates. It met the registered −5 pp E5 self-space non-inferiority margin: **−0.359 pp [−4.406, +3.719]**. The secondary MiniLM→BGE comparison gained **+48.500 pp**, but remained 14.391 pp below BGE self-space. These results measure codebook identity recovery, not intent-classification accuracy or arbitrary latent interoperability.

Full bilingual report, pinned input/model hashes and reproduction commands: [`docs/canonical_cca_r32_banking77_replication.md`](docs/canonical_cca_r32_banking77_replication.md). Preregistered protocol: [`docs/canonical_cca_r32_banking77_replication_preregistration.md`](docs/canonical_cca_r32_banking77_replication_preregistration.md). Runner, BGE paired exporter and aggregate-only JSONL: `benchmarks/canonical_cca_r32_banking77_replication.py`, `benchmarks/export_bge_paired_embeddings.py`, and `benchmarks/canonical_cca_r32_banking77_replication_results.jsonl` (3,500 cells, 70 summaries, 36 paired contrasts; SHA-256 `94a2f8ab60748348d9c9e35d38011abe299a9049b09557ec94aa92be5372a9d5`). No text, labels, vectors or row IDs are included in the artifact.
