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

## Confirmed XY feature identification from the laboratory SEM review

The STL was printed at its original dimensions with no scale adjustment. The students provided the original file and the laboratory supervisor operated the printer. The smallest identifiable pillars in the printed specimen belonged to the **100 µm nominal** square group. The 50 and 75 µm pillars could not be identified. These groups were not measured and must not be claimed as successfully resolved.

The ×500 Hitachi TM-1000 image `TM-1000_7176(x500)_edited.jpg` shows the two nominal 100 µm pillars:

| Feature | CAD (µm) | SEM (µm) | Relative difference |
|---|---:|---:|---:|
| P1 horizontal | 100 | 85.558 | −14.4% |
| P1 vertical in image | 100 | 72.410 | −27.6% |
| P2 horizontal | 100 | 83.365 | −16.6% |
| P2 vertical in image | 100 | 70.933 | −29.1% |

The vertical SEM dimension is an in-plane span, **not** the printing Z height. Both nominally square pillars became smaller and more rounded.

The ×40 image `TM-1000_7179(x40)_edited.jpg` shows ridges corresponding to the **400 µm** and **300 µm** groups, whose measured widths were **505.7 µm (+26.4%)** and **405.5 µm (+35.2%)** respectively. These wider ridges show the opposite trend from the small isolated pillars. The same image also contains annotated distances between ridges of 309.8, 173.1, 86.6 and 291.6 µm; since these were not assigned to specific nominal gaps, they are not used for dimensional error comparisons.

The square holes and the rectangular slots were deformed and **were not analyzed quantitatively**. The recorded measurements do not establish a universal XY resolution for other geometries. Different feature shapes may respond differently to the optical exposure, polymerization and subsequent removal of resin, but no specific physical cause can be demonstrated from these observations alone.

The corrected machine-readable values and differences are stored in `data/SEM_measurements_preliminary.csv`.

## SEM image calibration

Hitachi TM-1000 image metadata include magnifications ×40 and ×500 for these measurements, corresponding to approximately 4.58984 µm/pixel and 0.36719 µm/pixel respectively. Edges in the ×40 images are blurred and any dimension should be considered approximate, even where annotations show decimals.

## Outstanding limitations

The original STL was printed without resizing; there is no print scale uncertainty. The printer model, resin, illumination details and exposure settings remain undocumented. The printed structures were evaluated with SEM measurements only at selected locations, and no full set of XY test features was quantified. The minimum identifiable nominal pillar size was 100 µm, while 50 and 75 µm pillars were not identified. Holes and slots were distorted and excluded from quantitative analysis. The opposite dimensional trends for pillars and ridges require further experiments to determine their causes.
