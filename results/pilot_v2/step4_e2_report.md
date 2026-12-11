# Report Step 4 (Fase E2) — Generalizzazione Zero-Shot sullo split unseen `V` (446 immagini)

- **Parametri congelati da `R`**: $\tau^* = -0.275$ pt | `best_fixed` = `photo_s0` | `ent_thresh` = `0.9701`

## Variante: `clean`

| Metodo | $q$ medio | mIoU (%) | $\Delta$ vs Base | Coverage | Latenza (ms/img) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Base (`0`) | 85.53 | **91.69** | +0.00 | 0.0% | 381.6 ms |
| Best Fixed (`photo_s0`) | 85.53 | **91.77** | +0.08 | 100.0% | 291.6 ms |
| `joint_s0` (multi-domain) | 85.50 | **91.62** | -0.07 | 100.0% | 281.7 ms |
| CLIP Distance (`SemLA`) | 85.52 | **91.76** | +0.08 | 100.0% | 672.4 ms |
| SVD Routing (`Arrow`) | 85.38 | **91.50** | -0.19 | 100.0% | 662.0 ms |
| Entropy Gate (`0` vs `photo_s0`) | 85.52 | **91.66** | -0.03 | 4.0% | 393.6 ms |
| **MMHG (Nostro)** | 85.52 | **91.74** | +0.05 | 75.1% | 600.5 ms |
| Oracolo E2 (Upper Bound) | 86.00 | **92.04** | +0.36 | 74.0% | 0.0 ms |

## Variante: `shift:mixed`

| Metodo | $q$ medio | mIoU (%) | $\Delta$ vs Base | Coverage | Latenza (ms/img) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Base (`0`) | 77.31 | **84.32** | +0.00 | 0.0% | 385.9 ms |
| Best Fixed (`photo_s0`) | 78.21 | **85.61** | +1.29 | 100.0% | 292.7 ms |
| `joint_s0` (multi-domain) | 78.07 | **85.06** | +0.74 | 100.0% | 283.3 ms |
| CLIP Distance (`SemLA`) | 78.12 | **85.13** | +0.81 | 100.0% | 677.1 ms |
| SVD Routing (`Arrow`) | 78.00 | **84.99** | +0.67 | 100.0% | 667.3 ms |
| Entropy Gate (`0` vs `photo_s0`) | 77.83 | **85.18** | +0.87 | 32.1% | 479.5 ms |
| **MMHG (Nostro)** | 77.91 | **85.08** | +0.76 | 80.5% | 619.2 ms |
| Oracolo E2 (Upper Bound) | 79.06 | **86.21** | +1.89 | 85.7% | 0.0 ms |

## Variante: `shift:haze`

| Metodo | $q$ medio | mIoU (%) | $\Delta$ vs Base | Coverage | Latenza (ms/img) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Base (`0`) | 83.78 | **90.39** | +0.00 | 0.0% | 381.2 ms |
| Best Fixed (`photo_s0`) | 83.98 | **90.66** | +0.28 | 100.0% | 292.3 ms |
| `joint_s0` (multi-domain) | 83.77 | **90.42** | +0.03 | 100.0% | 283.2 ms |
| CLIP Distance (`SemLA`) | 83.95 | **90.65** | +0.26 | 100.0% | 672.5 ms |
| SVD Routing (`Arrow`) | 83.64 | **90.20** | -0.19 | 100.0% | 663.4 ms |
| Entropy Gate (`0` vs `photo_s0`) | 83.87 | **90.57** | +0.18 | 5.2% | 396.2 ms |
| **MMHG (Nostro)** | 83.95 | **90.64** | +0.25 | 87.2% | 634.8 ms |
| Oracolo E2 (Upper Bound) | 84.57 | **91.02** | +0.63 | 76.9% | 0.0 ms |
