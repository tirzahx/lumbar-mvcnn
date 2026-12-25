# Series selection and slice localization rules

These are the rules implemented in the notebook (section 1, preprocessing).

## Series selection (per study)
1. For each DICOM series, the **sequence type** comes from `SeriesDescription` (case-insensitive):
   contains `t1` -> T1; contains `t2` or `stir` -> T2; otherwise the series is ignored.
2. The **plane** comes from `ImageOrientationPatient`: with row/column direction cosines r and c,
   the axis of largest |r x c| is the slice normal (x = sagittal, y = coronal, z = axial).
   Series without orientation metadata are not used.
3. Slot assignment:

   | Sequence + plane | View slot |
   |---|---|
   | T1 + sagittal | `sagittal_t1` |
   | T2/STIR + sagittal | `sagittal_t2` |
   | T2 + axial | `axial_t2` |
   | anything else (incl. coronal) | not used |

4. If several series fit one slot, the one with the **most instances** is kept
   (ties: sorted `SeriesInstanceUID`).

## Slice localization (per study and vertebral level)
- Slices are sorted by `InstanceNumber`.
- The centre index is the **median `instance_number`** of the annotation coordinates matching
  (study, series, level) in `train_label_coordinates.csv`; if none exist, the volume's median slice.
- Three slices (centre-1, centre, centre+1) are used, clamped to the volume bounds.
- A missing view is replaced by a blank image (all zeros, i.e. -1 after normalization).

## Eligibility
A (study, level) pair is excluded if any of the five condition grades is missing, or if fewer than
two of the three views are available. No labels are imputed. Normal and Mild are merged into one class.

## Split
Study-level random split, seed 42, 70/15/15, no stratification; all levels of a study share a partition.
Assignments: `split/study_level_split.csv`.
