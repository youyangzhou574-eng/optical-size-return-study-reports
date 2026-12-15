# Deep-hole sidewall fields and loss | 500 nm

[Previous top-film field and whole-structure ledger](https://github.com/youyangzhou574-eng/optical-size-return-study-reports/blob/2058415211bfd3116a61301474e460b44f4de904/OPTICAL_SIZE_RETURN_STUDY/reports/HX-FIVE-HOLE-FIELDS-20261215/v01/README.md)

Five previously solved 9 µm deep honeycomb holes. Water on both sides, PDMS 25 µm benchmark, ITO 100 nm, Fe₂O₃ 25 nm. Normal incidence from substrate along +z, x polarization. Coated aperture √3 µm² per hole, fill 25%. Triangle side 2 µm, star inner/outer radius ratio 0.60. These are not the new fabrication-pitch sweep. Original quarter-domain CMT0, 2 ps. No independent convergence certification; local mirror-material differences in square and circle.

## Full periodic-domain absorption

Each entry is a percentage of incident power at 500 nm. Matched = native staggered component samples matching the fitted complex Fe₂O₃ index within 1e-8. Not all Fe₂O₃. Sum matched powers on native support, not vector fields at different positions. 

|Shape|Matched X / Y / Z|Matched wall|Mixed attributed to wall Fe|Wall Fe estimate|Matched wall 0–3 / 3–6 / 6–9 µm|
|---|---|---:|---:|---:|---|
|Triangle|14.27 / 2.70 / 6.27|23.24|33.52–33.70|56.75–56.94|15.22 / 5.18 / 2.84|
|Hexstar|10.81 / 3.00 / 5.69|19.50|30.37–30.58|49.87–50.07|15.32 / 2.56 / 1.61|
|Square|14.04 / 0.31 / 4.39|18.73|21.03–21.10|39.77–39.84|14.28 / 3.07 / 1.39|
|Hexagon|9.59 / 1.71 / 3.38|14.68|20.89–21.00|35.57–35.68|11.63 / 2.05 / 1.00|
|Circle|8.45 / 1.34 / 3.47|13.26|19.77–19.85|33.03–33.11|10.47 / 1.90 / 0.89|

[wall.csv](wall.csv): full wall 0 < height above floor < 8.975 µm. K = estimated wall Fe absorbed fraction × cell area / nominal wall Fe volume. Mixed effective loss allocated using geometric fill fractions, Im(ε), one-sided Et and Dn near part of Fe/ITO wall and tangential/normal assumptions elsewhere. Min/max span 24 related postprocessing scenarios on each single solution, not confidence bounds. See previous ledger for limitations.

[bins.csv](bins.csv): matched power by 0.5 µm intervals, from 907 native heights per component. Mixed data are grouped by z bands: no per-depth reconstruction of mixed loss. No extrapolation from the representative hole.

## Native sidewall cross sections

[planes.csv](planes.csv): 960 descriptive rows, including 90 plotted panels. Numeric fields: native height above floor in µm, plotted flag, count after symmetry, mean/median/P95/max of matched |Ej|² in V²/m². Means are over sampled matched points, not absorbed power. 48 heights per transverse component and 96 bracketing heights for Ez. Ex/Ey shown at 0.2, 1.5, 2.8, 4.475, 6.675, 8.6125 µm. Ez displayed on the actual lower sample, 6.25 nm below each of those. Do not add these arrays pointwise.

All three figures: columns triangle, hexstar, square, hexagon, circle. Bottom to top = propagation direction. Each panel spans 2.64 × 2.64 µm around the same representative hole centre (0, 4/√3) µm. Reflected x half-plane of intensity from actual symmetry, centre samples counted once. Marker width is for visibility, not layer thickness. Shared asinh scale, linear width 0.001, maximum 1.7 V²/m². Only directly matched Fe wall points are coloured. Blank areas are **not** zero field. No material reconstruction, scalar interpolation, smoothing or individual rescaling. No phase, flux or full water-core cross section inferred.

### X component
![Ex squared](Ex.png)

### Y component
![Ey squared](Ey.png)

### Z component
![Ez squared](Ez.png)
