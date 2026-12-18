# ijcnn_submission

Code and aggregated results for the paper **"When Enhancement Hurts: Predicting the Damage of Image Preprocessing on Classifiers from the Spectrum"** (under double-blind review).

The repository contains everything needed to reproduce every figure and table: the technique implementations, the spectral quantifier, the Spectral Risk Index (SRI) and the experiment configurations. Many comments and file names are in Portuguese; the main ones are mapped below.

## Layout

| Path | Contents |
|---|---|
| `src/pdi_spectral/` | Package: techniques (`techniques/`), spectral quantifier (`spectral.py`), dose–response thresholds/BMD (`thresholds.py`), SRI fit and analysis (`analysis.py`), adaptation experiments (`adaptation.py`), pipeline and CLI |
| `configs/` | YAML configurations of every sweep (`pub_*.yaml` = runs used in the paper) |
| `scripts/` | Experiment launchers (`run_*.sh`) and analysis scripts |
| `tests/` | Unit tests (techniques validated against OpenCV/PIL/SciPy, quantifier, thresholds) |
| `docs/resultados/pub/` | Aggregated per-condition tables behind the paper's numbers |
| `docs/resultados/ijcnn_treino/`, `docs/resultados/extra/` | Aggregated results of the modern-training and extra-metric experiments |

Key scripts:

| Script | Paper section |
|---|---|
| `scripts/run_publicacao.sh` | Main sweeps (CIFAR-10, ImageNet-val, Imagenette) |
| `scripts/ire_conformal.py` | Conformal margin and safe dose |
| `scripts/ire_validacao_externa.py` | 6 external techniques |
| `scripts/ire_transfer.py`, `scripts/ire_escala.py` | Transfer across models, scale factor |
| `scripts/ire_decomposicao.py` | Risk decomposition and per-model profiles |
| `scripts/artigo_preditores_mesma_ligacao.py` | Competing predictors with the SRI link |
| `scripts/artigo_hormese_confundidor.py` | Sharpening gain as a class-subset artifact |
| `scripts/artigo_validade_ecologica.py` | Technique at the original resolution |
| `scripts/artigo_sondas_perfil.py` | Independent probes of the vulnerability profiles |
| `scripts/artigo_figuras_en.py`, `scripts/artigo_figuras_coluna.py` | Paper figures |
| `scripts/ijcnn_treino_moderno.py` | Modern training (RandAugment, AugMix, V2 recipe, CLIP, DINOv2): damage, per-network SRI, weight transfer |
| `scripts/extra_medidas_extras.py`, `scripts/extra_analise.py` | DISTS / VIF / MS-SSIM comparison, phase vs. amplitude split of the coherence, band-boundary robustness |

(`IRE` is the Portuguese acronym of SRI.)

## Setup

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt && pip install -e .
pytest -q tests
```

Data and pretrained weights are downloaded by `scripts/download_data.sh` (CIFAR-10, Imagenette, ESPCN/FSRCNN, classifier weights). ImageNet-val must be obtained from the official source. Raw per-image outputs are large and are not included; the aggregated tables in `docs/resultados/pub/` are sufficient to regenerate the figures and tables.

```bash
make smoke                          # quick end-to-end check
bash scripts/run_publicacao.sh      # full sweeps (GPU recommended)
```
