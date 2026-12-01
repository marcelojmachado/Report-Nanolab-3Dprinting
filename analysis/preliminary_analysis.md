# MNFT-3 preliminary assessment of uploaded measurements

Source: student workbook **MNFT Lab.xlsx** (2026-11-24). Substrate (microscope glass) thickness = 0.025 cm = 250 µm. This thickness is subtracted **only** when raw measurements include the glass; the workbook's 'z (cm)' column is already corrected.

Correction: z_resin [µm] = (z_total [cm] - 0.025 cm) * 10000.

There are 20 recorded exposure-time/thickness pairs: exposure 1–30 s, cured resin 0–450 µm, values in 50 µm increments.

Exploratory ordinary-least-squares fit of z[µm] vs ln(t[s]) using 19 positive-height observations (2–30 s) gives:
- h_a = 146.12 µm (statistical slope standard error 7.31 µm, excludes systematic/quantization errors)
- T_c = 1.746 s
- R² = 0.9592
- RMS fit residual = 23.41 µm
- predicted t for 25, 50, 75, 100, 125, 150 µm cured depths: 2.07, 2.46, 2.92, 3.46, 4.11, 4.87 s, respectively.

**These are provisional values**. The zero-thickness point at 1 s is treated as a non-cured/unresolved point rather than a positive-height datum; the 50-µm reporting steps limit precision and target depths below those steps require cautious extrapolation. Some data are non-monotonic (e.g. 12 to 14 s, 28 to 30 s); check the physical measurement method before interpreting uncertainty. A cure-threshold time is not necessarily the optimal layer printing time.

## XY STL inspection

The uploaded `resolution_test_XY.stl` is dimensioned 10 × 10 × 1.5 in its coordinate units (assumed mm, as is customary for the assignment). Direct inspection of the STL mesh at z = 1.4 mm confirms square elements with lateral dimensions 0.050, 0.075, 0.100, 0.150, 0.200, 0.300 and 0.400 mm (four instances at each size). The 2-mm-long ridges have the same seven nominal widths (three instances per size). These are nominal CAD dimensions, not necessarily the fabrication settings.

## Revised SEM measurements (student annotations)

The 2026-12-01 image revisions supersede the earlier automatic boundary estimates in this analysis.

- `TM-1000_7176(x500)_edited.jpg`: P1 projected XY dimensions = **85.558 µm horizontally** and **72.410 µm vertically**; P2 = **83.365 µm horizontally** and **70.933 µm vertically**. Vertical here is in the image plane, **not** the physical Z height of the pillars. The CAD squares have become rounded in the printed images.
- `TM-1000_7179(x40)_edited.jpg`: two annotated ridge widths are **505.7** and **405.5 µm**. Four annotated gap distances are **309.8**, **173.1**, **86.6**, and **291.6 µm**. The minimum annotated gap is 86.6 µm; **a 50-µm gap was not confirmed**.
- Both measured pillars **P1 and P2 are confirmed to correspond to the nominal 50 µm square features in the original STL**. Their lateral image measurements exceed 50 µm and their outlines are rounded. The two students delivered the original STL to the laboratory supervisor, who operated the printer. Neither student noticed or recorded any adjustment in printing scale, but the settings chosen by the supervisor were not documented. Relative to the nominal 50 µm STL features, P1 is +71.1% horizontally and +44.8% vertically, and P2 is +66.7% horizontally and +41.9% vertically. These values are deviations relative to the original CAD, not verified printer dimensional errors. If the ridge measured at 505.7 µm corresponds to the largest nominal 400 µm ridge, the apparent increase would be 26.4%. The different apparent increases do not support assuming a single uniform scale factor. A change in the software scaling, curing spread, and edge identification are all possible contributions; the actual fabrication scale cannot be reconstructed confidently.
- The smallest positive cured thickness recorded by the manual caliper is **50 µm**. This is a measurement limit in the present record, not a proven minimum reliably printable layer height.

The revised machine-readable measurements appear in `data/SEM_measurements_preliminary.csv`.

## SEM image calibration

Hitachi TM-1000 image metadata include magnifications ×40 and ×500 for these measurements, corresponding to approximately 4.58984 µm/pixel and 0.36719 µm/pixel respectively. Edges in the ×40 images are blurred and any dimension should be considered approximate, even where annotations show decimals.

## Outstanding limitations

The students supplied the original STL file and the laboratory supervisor performed the printing. The students did not record whether the supervisor changed the scale while preparing the print. The printer model, resin, illumination details and exposure settings remain unrecorded. The remaining bars and gaps require feature-by-feature CAD identification to establish a defensible XY resolution threshold. Numerical values from SEM image axes alone are not physical pillar Z-heights.
