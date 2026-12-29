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

## License

MIT, matching the parent project. Experiment results are provided for reproducibility; scripts are the authoritative measurement definitions.
