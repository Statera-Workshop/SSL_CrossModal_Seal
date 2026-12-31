# SSL_CrossModal_Seal

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `representation.feature_embedding` |
| Learning paradigm (method) | self_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI object images + LiDAR scans |
| Verdict | **pass** - converged, above the random-weight reference |
| Metric | point mIoU (4 classes), linear probe = **0.4192** (reference: chance / trivial baseline = 0.2745) |
| Training loss, first 10 % → last 10 % | 5.08967 → 0.97921 |
| Compute | 0.762 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

Seal (Liu et al. 2023): SLidR with semantic super-pixels and spatial consistency between two views of a segment. Workshop: segments from clustering of image features instead of a vision foundation model, no temporal term; class IoU [0.956, 0.412, 0.219, 0.089], reference [0.941, 0.11, 0.042, 0.005]; 11999 steps, batch 8; peak VRAM 7.2 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/xssl4.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/xssl4.py --model seal
python - <<'EOF'
import json; print(json.load(open("runs/xss4_seal/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
