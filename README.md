# MNFT-3 — DLP 3D Printing Laboratory Report

The project contains a preliminary **two-column** LaTeX scientific report in `main.tex`. The first page has a **full-width Vilnius University header with emblem, title, and abstract**. Later sections use two columns, with the SEM images arranged together as a legible, full-width figure. The document includes the objective, short theoretical background, measured curing-depth analysis, experimental and linearized graphs, target-depth exposure table, revised user-annotated SEM measurements.

## References
The bibliography in `references.bib` cites peer-reviewed articles, Jacobs' stereolithography paper, and the primary Vilnius University lab guide:

*Vilnius University, Faculty of Physics, Laser Research Center, Laboratory Assignment No. MNFT-3: Assessment of the Spatial Resolution in Z Axis of the Digital Light Processing-Based 3D Printing Employing Beer–Lambert Law*, Vilnius (2020).

## University logo and layout
The first-page header uses `figures/vu_logo_burgundy.png`, a ready-to-use burgundy Vilnius University emblem and English wordmark, sourced from a [Vilnius University presentation project](https://github.com/00riddle00/MSc1-Functional-Data-Analysis/blob/main/Presentations/vu_logo.png). The image retains its original proportions, and the separate faculty name is placed beside it. **No SVG package, Inkscape or shell escape is needed.** The older black PNG and burgundy SVG are retained as unused reference assets.

## Data and figures
- `data/working_curve_corrected.csv`: twenty times and thicknesses (glass already subtracted in the corrected-height column).
- `data/working_curve_fit.csv`: fit values and residuals for LaTeX figures.
- `data/SEM_measurements_preliminary.csv`: updated user-measured pillar X/Y spans and annotated ridge/gap dimensions; P1 and P2 are identified as the original nominal 50 µm pillars; the user confirmed fabrication at the STL's original dimensions (100% scale).
- `analysis/plot_working_curve.py`: regenerates the conventional curing-depth versus time graph, linearized graph, residuals, and fit CSV.
- `figures/fig2_resolution_test_layout.pdf`: current nominal STL top-view figure in `main.tex`, placed in one column (preserving the user's revised layout). Other perspective and section images remain in the repository but are not used in the current manuscript.
- `figures/TM-1000_7176(x500)_edited.jpg` and `figures/TM-1000_7179(x40)_edited.jpg`: student-annotated SEM images with the revised measurements, already included in `main.tex`; additional figures show the SEM overview, failed slot and printed objects.

To regenerate analysis:

~~~bash
python -m pip install numpy matplotlib
python analysis/plot_working_curve.py
~~~

To compile, use a standard LaTeX installation with `pgfplots`, `booktabs`, and `lmodern`. Inkscape is not needed:

~~~bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
~~~

## Outstanding experimental details

Confirm the printer model, resin, illumination wavelength, projected pixel dimensions, exposure conditions and sample preparation. The print was made at 100% STL scale. Match the remaining ridge and gap features with their CAD positions and obtain the missing printer and resin parameters. The figures for the two additional printed objects are already included.

The working-curve fit gives **h_a ≈ 146 µm**, **T_c ≈ 1.75 s**, **R² ≈ 0.959**. The smallest positive depth registered with the manual caliper was **50 µm**; this is not a proven minimum printable layer height. Revised SEM pillar spans are **70.933–85.558 µm**, the narrowest annotated ridge gap is **86.6 µm**, and no 50-µm gap was verified. The STL was printed without resizing; the nominal 50 µm pillars show positive dimensional deviations of 41.9% to 71.1%. Ridge and gap dimensional errors still require matching individual SEM features to their CAD positions. The exact Optica/Optics Express template may replace the temporary standard article class in a later version.
