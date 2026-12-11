# Report Step 3 — MMHG Scorer, Baseline Source-Only e Calibrazione $\tau^*$ (`pilot_v2`)

- **Soglia calibrata $\tau^*$**: `-0.500` pt (vincolo su `clean`: $\Delta\text{mIoU} \ge -0.05$ pt rispetto a `0`)
- **Validazione Leave-One-Adapter-Out (H2) su `R` (`shift:mixed`)** — correlazione tra gain predetto e reale per adapter mai visto:
  - `photo_s0`: r = `0.526` | `blur_s0`: r = `0.482` | `scale_s0`: r = `0.354` | `combo_s0`: r = `0.602`

## Confronto Completo su Validation Set `V` (446 immagini)

| Metodo | Clean $q$ | Clean mIoU | Clean Cov. | Shift $q$ | Shift mIoU | Shift Cov. |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Base S²-Corr (`0`) | 82.29 | **91.69** | 0.0% | 73.43 | **83.39** | 0.0% |
| `photo_s0` (migliore fisso) | 82.20 | **91.77** | 100.0% | 74.37 | **84.71** | 100.0% |
| `blur_s0` | 82.03 | **91.47** | 100.0% | 74.21 | **84.09** | 100.0% |
| `scale_s0` | 82.15 | **91.53** | 100.0% | 73.59 | **82.39** | 100.0% |
| `combo_s0` | 82.17 | **91.61** | 100.0% | 74.02 | **83.34** | 100.0% |
| `joint_s0` (multi-domain LoRA) | 82.29 | **91.62** | 100.0% | 74.12 | **83.51** | 100.0% |
| CLIP Distance (`SemLA-style`) | 82.19 | **91.76** | 100.0% | 74.44 | **84.74** | 100.0% |
| SVD Routing (`Arrow-style`) | 82.20 | **91.77** | 100.0% | 74.37 | **84.71** | 100.0% |
| Entropy Gate (`0` vs `photo_s0`) | 82.28 | **91.66** | 4.3% | 73.73 | **83.59** | 31.2% |
| **MMHG (Nostro, $\tau^*=-0.50$)** | 82.16 | **91.75** | 84.5% | 74.26 | **84.49** | 83.4% |
| Oracolo E1 (Upper Bound) | 82.99 | **92.03** | 72.9% | 75.65 | **84.99** | 83.6% |
