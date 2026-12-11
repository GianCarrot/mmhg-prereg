# Report E1 — variante `shift:mixed`

**Decisione (regola preregistrata): REVISE**  
Margine oracolo − migliore fisso su V: **1.28 pt** (IC95 bootstrap per gruppo 1.03 … 1.55, 446 gruppi). Quota del margine nel top 10% delle immagini: 0.65 → concentrato: True.

Migliore candidato fisso su V (B1, usato per la decisione): `photo_s0`. Candidato scelto su R: `photo_s0` (margine rispetto a questo: 1.28 pt). Immagini V: 446.

| Candidato | q medio R | q medio V | mIoU V | aiuta vs 0 | danneggia vs 0 | scelto dall'oracolo |
|---|---|---|---|---|---|---|
| 0 | 75.73 | 73.43 | 83.39 | 0 | 0 | 73 |
| blur_s0 | 76.30 | 74.21 | 84.09 | 160 | 93 | 126 |
| combo_s0 | 76.38 | 74.02 | 83.34 | 143 | 91 | 68 |
| photo_s0 | 76.56 | 74.37 | 84.71 | 147 | 66 | 105 |
| scale_s0 | 75.94 | 73.59 | 82.39 | 107 | 113 | 74 |

mIoU V: migliore fisso 84.71; policy oracolo 84.99 (l'oracolo è un tetto esatto solo per q medio, non per la mIoU globale).

Baseline fuori libreria (non entrano nell'oracolo):

- `joint_s0`: q medio V 74.12, mIoU V 83.51

| Voce | Stato |
|---|---|
| Valori in tabella | misurato — run: util-20261129-212335-d6ce4f, util-20261129-212914-4e6c1a, util-20261129-213450-f285a9, util-20261129-214039-b4e1ec |
| Soglie 2 / 1 pt | ipotesi di progetto preregistrata, non soglia di significatività |
