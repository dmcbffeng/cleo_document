# Benchmarking and Ablation Experiment Plan for Cleopatra Revision

This document summarizes the benchmarking and ablation experiments to address reviewer concerns.

---

## 1. Addressing Information Leakage (R2 #2)

**Reviewer comment:** Pre-training on genome-wide Micro-C from the same cell types may leak information into holdout regions, inflating accuracy.

**Experiment:**
- **Exclude holdout RCMC regions from Micro-C during pre-training.**  
  (Done)

---

## 2. Standardized Quantitative Benchmarking (R1 #1, R2 #9, R3 #2, #5, #8)

**Reviewer comment:** Evaluation relies too much on visual comparison and Pearson correlation; lack of standardized, reproducible metrics and comparison with baselines.

### 2.1 Reproducibility / similarity metrics on contact maps
- **Implement or integrate:**  
  - **HiCRep** (stratum-adjusted correlation) Already have 
  - Something like **GenomeDISCO** (Maybe let's use **QuASAR-Rep**)
- **Apply to:**  
  - RCMC vs Cleopatra (holdout regions)  
  - Micro-C vs Cleopatra (same regions, possibly at coarser binning for fair comparison)  
  - Optionally: Hi-C vs Micro-C vs RCMC at 5 kb to show expected concordance (R3 #5).

**Details:**  
R1 and R3 explicitly ask for HiCRep, GenomeDISCO, HiC-Spector. R2 asks for standardized quantitative evaluation instead of visual comparison. These tools are standard in the Hi-C/3D genomics literature and provide comparable numbers across studies.

### 2.2 Additional scalar metrics (R3 #8)
- **Add:** MSE, SSIM, PSNR on holdout O/E (or observed) contact matrices. (Done)
- **Per-patch calculation:** Cleopatra predicts **patches** (each patch = one 625-kb region at 500 bp, i.e. 1250×1250 bins). Compute MSE, SSIM, and PSNR **per patch** (same unit as existing `correlation_per_patch`), then aggregate (e.g. mean ± std across patches).

**Details:**  
R3 states “Pearson correlation across genomic distance is insufficient” and requests MSE, SSIM, PSNR for a more comprehensive evaluation.

### 2.3 Cleopatra vs other models (quantitative)
- **Compare Cleopatra vs Akita v2, C.Origami, Epiphany** using the same metrics (HiCRep, GenomeDISCO, distance-stratified Pearson, MSE) on the same loci and, where possible, same bin size (e.g., 2 kb or 5 kb).  
- **Challenge:** Different training targets (Hi-C vs Micro-C) and bin sizes; report metrics per model and note limitations (apples-to-apples is limited by data and resolution).

**Details:**  
R2 #9 and R3 #2 say performance comparisons rely too much on visual inspection and are not apples-to-apples; adding standardized metrics makes the comparison more rigorous even when training data differ.

---

## 3. Cleopatra vs Micro-C: Success vs Failure Cases (R1 #1, R2 #10), Comparison vs Ultra-Deep Hi-C (R1 #1)

**Reviewer comments:** Another comparison should be made against the deepest available experimental Hi-C (e.g., 33 billion contacts in GM12878, PMID: 37280210), e.g. similarity of A/B compartments at 500 bp. Need systematic quantitative benchmark against Micro-C that detects both success and failure cases; and clarity on when predictions are reliable.

**Experiments:**
- **Systematic comparison:**  
  - Genome-wide or chromosome-wide: Cleopatra vs Micro-C (same cell type) using HiCRep, GenomeDISCO, and distance-stratified Pearson/MSE in fixed windows (e.g., 1 Mb or 2 Mb).  
  - Stratify by local coverage or feature type (e.g., gene-rich, CRE-dense, heterochromatic).  
- **Identify and report:**  
  - Regions where Cleopatra matches Micro-C best (success).  
  - Regions where Cleopatra deviates (failure or lower agreement).  
  - Correlate failure with low Micro-C coverage or weak epigenomic signal.


---

## 4. Functional Validation: CRISPRi and/or eQTL (R1 #1)

**Reviewer comment:** It would strongly support the value of predictions if Cleopatra outperforms Micro-C when comparing against CRISPRi enhancer screens and eQTL datasets.

---

## 5. New RCMC Regions and Microcompartment Validation (R1 #1, #2)

**Reviewer comment:** Only 3 holdout regions; predictions need validation on completely new regions; predicted cell-type-specific microcompartments lack experimental validation.

**Plan:**
- **Re-write the logic?**  
  

---

## 6. Ablation: Pre-training vs Training from Scratch (R3 #7)

**Reviewer comment:** The necessity of pre-training is not well established; ablation should compare performance when training from scratch vs with pre-training.

**Experiment:**
- **Condition A:** Pre-train on Micro-C (excluding holdout), then fine-tune on RCMC (current pipeline).  
- **Condition B:** Train only on RCMC (no Micro-C), same architecture and hyperparameters (from scratch).  

---

## 7. Ablations: Architecture and Hyperparameters (R2 #4, #5)

**Reviewer comments:** Many design choices (positional encoding, distance embedding, bin sizes, window length, stride, kernel size, loop square size, insulation window) are unjustified and lack ablation or sensitivity analysis.

**Experiments (prioritized):**

### 7.1 Positional and distance embedding (R2 #4)
- **Ablate:**  
  - Remove positional encoding; remove distance embedding; remove both.  

### 7.2 Insulation loss and loop weight (R2 #5)
- **Insulation:**  
  - Vary insulation window (e.g., 10-bin vs 20-bin vs 41-bin as in code).  
  - Ablate insulation loss entirely (MSE only).  
- **Loop weight:**  
  - Current code has `use_loop_weight_pt = False`, `use_loop_weight_ft = False` in 02_H1_try; manuscript mentions “additional weights on loop regions.” If loop weight is used elsewhere, run with and without it.  

### 7.3 Window length and stride (R2 #4)
- **Vary:** Window length (e.g., 1000 vs 1250 vs 1500 bins) and stride (e.g., 250 vs 500) for one cell type and resolution.  

### 7.4 Conv and attention depth (optional, if compute allows)
- **Vary:** `n_Conv_layers` (2 vs 3 vs 4), `n_SA_layers` (1 vs 2 vs 3), and optionally Conv kernel size.  
- **Goal:** Show that current choices are reasonable (e.g., 3 Conv + 2 SA near-optimal or robust).

---

## 8. Ablation: Input Preprocessing (R2 #7)

**Reviewer concerns:** Rescaling non-GM12878 tracks to match GM12878 mean is biologically questionable; log-scaling and hard clipping at 6 are arbitrary and not justified.

**Experiments:**
- **Rescaling:** Train and evaluate one other cell type (e.g., K562 or H1) with and without rescaling epigenomic inputs to GM12878 mean. Compare holdout performance.  
- **Clipping:** Train with no clipping vs clip at 6 (or 5 vs 6 vs 8) and compare holdout performance.  (Most for cross-cell-type)


---

## 9. Biological Interpretation of Input Ablation (R2 #6, R3 #10)

**Reviewer comments:** Input feature ablation (19 vs 7 vs 5 vs 3) raises more questions than answers; what new biology is revealed by reducing 19 to 7 features?

**Experiments:**
- **Already done (manuscript):** 19/7/5/3 inputs, CTCF dropout, H3K4me1/H3K4me3 dropout.  
- **Plan?**  
  - Detailed analysis: e.g., which combination of chromatin marks are sufficient for compartment/TAD vs fine-scale loops; that CTCF is critical for CTCF-anchored loops; that other loops rely on a combination of marks.  (Not sure how hard it is...)

---

## 10. Characterization of “Other–Other” Loops (R1 #3)

**Reviewer comment:** The nature of “other–other” loops that Cleopatra struggles with, and why the model performs poorly on them, needs more detailed characterization.


---

## 11. Clarifications and Minor Additions (no new experiments)

- **Loop–expression relationship (R1 #4):** E.g., input epigenomic features are already associated with gene activity...  
- **Pre-training vs fine-tuning (R3 #7):** Clarify in text that the setup is closer to “continual training” (all parameters updated, no adaptation layers) but we use “fine-tuning” to mean adapting from Micro-C to RCMC; cite the ablation (Section 7) for necessity of pre-training. (We can use ablation to prove this is the best strategy.)
- **Why predict maps rather than loops (R3 #3):** Keep existing rationale: maps are the primary resource, capture more information than loops alone, and support compartment/boundary/microcompartment analysis; loop calling is one downstream use.

---

## 12. Summary

- **Benchmarking:** Remove leakage (holdout excluded from Micro-C pre-training); add HiCRep, GenomeDISCO, MSE/SSIM/PSNR; compare to ultra-deep Hi-C, Micro-C (with success/failure stratification), and other models quantitatively; show Cleopatra outperforms Micro-C on CRISPRi/eQTL; validate on new RCMC regions and predicted microcompartments.  
- **Ablations:** Pre-train vs from scratch; positional/distance embedding; insulation and loop loss; window/stride; preprocessing (rescaling, clipping); optional architecture variations.  
- **Interpretation:** Clarify biology of 19→7 features and characterize other–other loops; state correlative nature of loop–expression and pre-training vs continual training.

This plan directly addresses the reviewers’ concerns and provides a clear path to a stronger revision.
