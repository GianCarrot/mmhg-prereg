# Report E1 — variante `clean`

**Decisione (regola preregistrata): STOP**  
Margine oracolo − migliore fisso su V: **0.54 pt** (IC95 bootstrap per gruppo 0.41 … 0.68, 446 gruppi). Quota del margine nel top 10% delle immagini: 0.65 → concentrato: True.

Migliore candidato fisso su V (B1, usato per la decisione): `0`. Candidato scelto su R: `0` (margine rispetto a questo: 0.54 pt). Immagini V: 446.

| Candidato | q medio R | q medio V | mIoU V | aiuta vs 0 | danneggia vs 0 | scelto dall'oracolo |
|---|---|---|---|---|---|---|
| 0 | 83.30 | 82.43 | 91.67 | 0 | 0 | 94 |
| blur_s0 | 83.11 | 82.10 | 91.47 | 56 | 88 | 98 |
| combo_s0 | 83.29 | 82.07 | 91.59 | 54 | 77 | 65 |
| photo_s0 | 83.25 | 82.42 | 91.75 | 18 | 15 | 86 |
| scale_s0 | 83.29 | 82.13 | 91.55 | 52 | 76 | 103 |

mIoU V: migliore fisso 91.67; policy oracolo 91.93 (l'oracolo è un tetto esatto solo per q medio, non per la mIoU globale).

Baseline fuori libreria (non entrano nell'oracolo):

- `joint_s0`: q medio V 82.35, mIoU V 91.67

| Voce | Stato |
|---|---|
| Valori in tabella | misurato — run: util-20261116-143246-b24cda, util-20261116-143827-509d47, util-20261116-144404-811ef8, util-20261116-144959-bdce48 |
| Soglie 2 / 1 pt | ipotesi di progetto preregistrata, non soglia di significatività |
