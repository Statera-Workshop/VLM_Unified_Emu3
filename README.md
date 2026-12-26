# VLM_Unified_Emu3

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `semantics.visual_language_understanding` |
| Learning paradigm (method) | multi-stage (original training; inference only here) |
| weights_origin | public |
| evidence_level | not_applicable (inference only, not a TrainingRun) |
| S verdict | **pass** (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | public pretrained weights, inference only |
| Data | synthetic Sort-of-CLEVR scenes (100 x 2 questions) |
| Verdict | **pass** - stable, accuracy above chance |
| Metric | accuracy (synthetic Sort-of-CLEVR, 200 questions) = **0.75** (reference: chance / trivial baseline = 0.35) |
| Compute | 0.128 GPU-h on one RTX 4090, seed 777 |


## Notes

Emu3-Chat 8B (Wang et al. 2024), Transformers conversion; weights BAAI/Emu3-Chat-hf; shape 0.990, relation 0.510; parsable replies 200/200; peak VRAM 19.3 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/vlminfer4.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/vlminfer4.py --model emu3
python - <<'EOF'
import json; print(json.load(open("runs/vlm4_emu3/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
