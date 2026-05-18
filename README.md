# RTInfer Reproduction Layer

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

This repository is a reproducible research artifact for:

> **RTInfer: Exploiting Concurrency for Multiple Real-Time DNN Inference on Edge GPUs**  
> Renjie Li, Tong Sun, Yi Gao, Wei Dong. ICML 2026.

It implements a server-side reproduction layer for RTInfer's core ideas:

- **Accuracy-calibrated lightweight variant co-optimization (ALC)** over
  pruning ratio and early-exit depth.
- **Memory-layout-aware scheduling (MS)** in the 2D `Time x Address` plane.
- **Delta-Graph load-aware pipelining (DLP)** for variant switching.
- Baselines and ablations: `RMS-P`, `DMS-P`, `Pantheon`, `RTInfer`,
  `RTInfer-w/o-ALC`, `RTInfer-w/o-MS`, and `RTInfer-w/o-DLP`.

The implementation is intentionally non-invasive: it can read Pantheon-style
profiles when available, but the core simulator and tests run without private
datasets, model weights, or lab-specific paths.

## Repository Layout

```text
rtinfer/                         Core simulator and scheduling modules
rebuttal_experiments/             Reviewer-aligned modern workload experiments
case_studies/jetson_nano_case/    Deterministic explanatory time-address case
paper_figures/                    Scripts for regenerated paper-style figures
tools/                            Jetson helper utilities
scripts/                          Pantheon-profile simulation entry points
tests/                            Synthetic unit tests plus optional integration tests
docs/                             Reproduction and artifact documentation
```

Generated files are written under `outputs/` and
`paper_figures/revised_outputs/`. These directories are ignored by default and
can be regenerated from scripts.

## Quick Start

```bash
git clone <repo-url>
cd RTInfer
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -e ".[dev]"
python3 -m pytest
```

Run the package entry point:

```bash
rtinfer-sim --help
```

## Run With Pantheon Profiles

If you have Pantheon artifacts, point the simulator to them explicitly:

```bash
export PANTHEON_ROOT=/path/to/Pantheon
export PROFILE_ROOT=/path/to/Pantheon_Datasets_Models/3_Exported_JIT_Models

python3 -m rtinfer.simulate \
  --deploy-json "$PANTHEON_ROOT/experiments/settings/deploy/robot.json" \
  --workload-json "$PANTHEON_ROOT/experiments/settings/workload/robot.json" \
  --profile-root "$PROFILE_ROOT" \
  --pantheon-repo "$PANTHEON_ROOT" \
  --duration-us 1000000
```

Jetson Xavier NX pressure preset:

```bash
python3 -m rtinfer.simulate \
  --device-preset jetson_xavier_nx \
  --deploy-json "$PANTHEON_ROOT/experiments/settings/deploy/robot.json" \
  --workload-json "$PANTHEON_ROOT/experiments/settings/workload/robot.json" \
  --profile-root "$PROFILE_ROOT" \
  --pantheon-repo "$PANTHEON_ROOT" \
  --duration-us 1000000
```

## Reviewer-Aligned Modern Experiments

The rebuttal-era experiments replace the original CNN-only setup with modern
and larger workloads: YOLOv8-L/n, ViT-L, MobileViT-S, and an edge GPT-2-style
KV-cache task.

```bash
./rebuttal_experiments/run_all_rebuttal.sh
python3 paper_figures/make_revised_figures.py
```

Important generated artifacts:

- `outputs/scheduling_analysis/modern_memory_pressure_check.md`
- `outputs/scheduling_analysis/pantheon_accuracy_loss.md`
- `paper_figures/revised_outputs/fig8_revised_overall.pdf`
- `paper_figures/revised_outputs/EVALUATION_SECTION_REVISED.md`

See [docs/REPRODUCTION.md](docs/REPRODUCTION.md) for the full artifact map.

## Explanatory Jetson Nano Case

```bash
./case_studies/jetson_nano_case/run_case.sh
```

This deterministic case study illustrates why RTInfer can preserve deeper exits
under memory pressure: Pantheon may run RT and BE work concurrently, but it
lacks global RT-RT time-address packing and Delta-Graph variant switching.

## Docker

```bash
docker build -t rtinfer-reproduction .
docker run --rm rtinfer-reproduction python3 -m pytest
```

For GPU-backed experiments, pass the NVIDIA runtime flags and mount external
Pantheon/model artifacts:

```bash
docker run --rm --gpus device=0 \
  -v "$PWD":/workspace/RTInfer \
  -v "$PANTHEON_ROOT":/workspace/Pantheon:ro \
  -v "$PROFILE_ROOT":/workspace/profiles:ro \
  rtinfer-reproduction \
  python3 -m rtinfer.simulate --help
```

## Scope and Evidence Boundaries

- This repository contains a deterministic reproduction layer and profiling
  helpers. It is not a drop-in replacement for the original Jetson C++ runtime.
- Synthetic modern profiles are calibrated to the ICML rebuttal discussion and
  are documented as such.
- Jetson helper scripts can measure architecture-level latency/memory with
  randomly initialized PyTorch graphs; they do not claim dataset accuracy.
- Paper text and extracted PDFs are not part of the source release unless their
  licenses allow redistribution. The code in this repository is MIT licensed
  unless otherwise noted.

## Citation

Use [CITATION.cff](CITATION.cff), or cite:

```bibtex
@inproceedings{li2026rtinfer,
  title = {RTInfer: Exploiting Concurrency for Multiple Real-Time DNN Inference on Edge GPUs},
  author = {Li, Renjie and Sun, Tong and Gao, Yi and Dong, Wei},
  booktitle = {International Conference on Machine Learning},
  year = {2026}
}
```
