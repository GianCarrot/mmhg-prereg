# Report E1 — variante `clean`

**Decisione (regola preregistrata): STOP**  
Margine oracolo − migliore fisso su V: **0.69 pt** (IC95 bootstrap per gruppo 0.51 … 0.89, 446 gruppi). Quota del margine nel top 10% delle immagini: 0.72 → concentrato: True.

Migliore candidato fisso su V (B1, usato per la decisione): `0`. Candidato scelto su R: `scale_s0` (margine rispetto a questo: 0.84 pt). Immagini V: 446.

| Candidato | q medio R | q medio V | mIoU V | aiuta vs 0 | danneggia vs 0 | scelto dall'oracolo |
|---|---|---|---|---|---|---|
| 0 | 83.36 | 82.29 | 91.69 | 0 | 0 | 121 |
| blur_s0 | 83.15 | 82.03 | 91.47 | 54 | 105 | 79 |
| combo_s0 | 83.28 | 82.17 | 91.61 | 56 | 84 | 63 |
| photo_s0 | 83.23 | 82.20 | 91.77 | 47 | 52 | 78 |
| scale_s0 | 83.38 | 82.15 | 91.53 | 48 | 66 | 105 |

mIoU V: migliore fisso 91.69; policy oracolo 92.03 (l'oracolo è un tetto esatto solo per q medio, non per la mIoU globale).

Baseline fuori libreria (non entrano nell'oracolo):

- `joint_s0`: q medio V 82.29, mIoU V 91.62

| Voce | Stato |
|---|---|
| Valori in tabella | misurato — run: util-20261129-212335-d6ce4f, util-20261129-212914-4e6c1a, util-20261129-213450-f285a9, util-20261129-214039-b4e1ec |
| Soglie 2 / 1 pt | ipotesi di progetto preregistrata, non soglia di significatività |
