# OCC_Camera_GaussianFormer

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.segmentation` |
| Learning paradigm (method) | supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 2/2 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI object images, targets from LiDAR |
| Verdict | **pass** - converged, above the constant map |
| Metric | val IoU, occupied cells (0.8 x 0.8 x 0.5 m) = **0.4255** (reference: chance / trivial baseline = 0.2436) |
| Training loss, first 10 % → last 10 % | 1.14967 → 0.58757 |
| Compute | 0.034 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 2/2 pass |

![training loss](results/curve.png)

## Notes

GaussianFormer (Huang et al. 2024): 3D Gaussians as queries, refined by image sampling and neighbour interaction, splatted into the voxel grid. Workshop: 2048 Gaussians; with the image of another frame 0.1681; 10000 steps, batch 8; peak VRAM 1.4 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/camocc4.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/camocc4.py --model gaussianformer
python - <<'EOF'
import json; print(json.load(open("runs/cam4_gaussianformer/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
