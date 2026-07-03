# PXR Blind Challenge — Structure Prediction Track — Model Report

**Team / Submission alias:** NamuICT
**Hugging Face username:** chrisgyusik
**Track:** Structure Prediction (protein–ligand complex, 184 fragment ligands)
**Final submission:** 2026-07-01 22:49 UTC
**Best LDDT-PLI:** 0.5772
**Proprietary data used:** No
**Model training / fine-tuning:** None (inference only; no training or fine-tuning by us)

---

## 1. Summary

We predict PXR–ligand complex structures with a **training-free, multi-model co-folding ensemble**. Several independent, publicly available co-folding models generate candidate poses; we then select a single pose per ligand by **cross-model confidence normalization ("z-hybrid")**, and finally replace the least-confident predictions via a **targeted rescue** step. No model was trained or fine-tuned — the entire pipeline is inference-time selection over pretrained models.

## 2. Candidate generation (pretrained models)

| Model | Templates | Sampling |
|---|---|---|
| AlphaFold3 | 4 (A/B/C/D) | A: 50 samples, B/C/D: 5 |
| Boltz-2 | 4 (A/B/C/D) | A: 50 samples, B/C/D: 5 |
| Chai-1 (ESM embeddings) | none | 5 samples |
| ESMFold2 (`biohub/ESMFold2`) | none | 16 diffusion samples |
| Protenix (rescue only) | none | 100 samples (5 seeds × 20) |

- Protein input: PXR LBD sequence (identical for all 184 ligands). Ligand input: SMILES.
- Single-sequence / MSA per model default; no per-ligand tuning.

## 3. Pose selection — cross-model confidence z-hybrid

1. For each model, take its **best pose per ligand** by that model's native confidence signal:
   - AF3 = ipTM, Boltz-2 = −complex_ipde, Chai-1 = ipTM, ESMFold2 = ipTM.
2. **Normalize each model's confidence across the 184 ligands** to z-scores (per-model, ligand-axis normalization) so signals are comparable between models.
3. For each ligand, select the pose from the model with the **maximum z-score** (pure argmax; no weights, no tie-break heuristics).

Selection distribution (final 4-model run): Chai-1 51 / AF3 46 / Boltz-2 45 / ESMFold2 42.

## 4. Tail rescue (Protenix)

- Rank ligands by within-model max z-score; take the **8 lowest-confidence ligands** (the poses no model was confident about).
- Replace each with the **best-of-100 Protenix pose** (highest ranking_score).
- N = 8 was selected as the operating point (empirically peak; larger N over-replaces and regresses).

## 5. Results

| Stage | LDDT-PLI |
|---|---|
| AF3 single-model (ceiling) | 0.5349 |
| 3-model z-hybrid + rescue | 0.5548 |
| **4-model z-hybrid + rescue (+ESMFold2)** | **0.5772** |

Adding ESMFold2 as a 4th ensemble member gave the largest single jump (+0.022). BiSyRMSD also improved (multi-model selection recovers better ligand geometry than any single model).

## 6. Reproducibility / data statement

- **No proprietary data.** All ligand SMILES and the PXR sequence are from the challenge inputs.
- **No training or fine-tuning.** All models are used as released, via inference only — we performed no training or fine-tuning.
- Confidence signals used for selection are each model's standard output (ipTM / ipde / ranking_score).
- The method is model-agnostic: new co-folding models can be added to the ensemble without retraining.

## 7. Contact

Hugging Face username: **chrisgyusik** — submission alias **NamuICT** — Structure Prediction Track.
