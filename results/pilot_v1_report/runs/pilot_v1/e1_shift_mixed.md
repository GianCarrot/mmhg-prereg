# Report E1 — variante `shift:mixed`

**Decisione (regola preregistrata): REVISE**  
Margine oracolo − migliore fisso su V: **1.12 pt** (IC95 bootstrap per gruppo 0.88 … 1.39, 446 gruppi). Quota del margine nel top 10% delle immagini: 0.71 → concentrato: True.

Migliore candidato fisso su V (B1, usato per la decisione): `blur_s0`. Candidato scelto su R: `combo_s0` (margine rispetto a questo: 1.27 pt). Immagini V: 446.

| Candidato | q medio R | q medio V | mIoU V | aiuta vs 0 | danneggia vs 0 | scelto dall'oracolo |
|---|---|---|---|---|---|---|
| 0 | 79.34 | 77.75 | 88.79 | 0 | 0 | 74 |
| blur_s0 | 79.52 | 78.04 | 89.01 | 122 | 95 | 144 |
| combo_s0 | 79.59 | 77.89 | 88.74 | 96 | 83 | 73 |
| photo_s0 | 79.30 | 77.74 | 88.83 | 26 | 16 | 67 |
| scale_s0 | 79.42 | 77.86 | 88.69 | 88 | 96 | 88 |

mIoU V: migliore fisso 89.01; policy oracolo 89.39 (l'oracolo è un tetto esatto solo per q medio, non per la mIoU globale).

Baseline fuori libreria (non entrano nell'oracolo):

- `joint_s0`: q medio V 77.97, mIoU V 88.92

| Voce | Stato |
|---|---|
| Valori in tabella | misurato — run: util-20261116-143246-b24cda, util-20261116-143827-509d47, util-20261116-144404-811ef8, util-20261116-144959-bdce48 |
| Soglie 2 / 1 pt | ipotesi di progetto preregistrata, non soglia di significatività |
