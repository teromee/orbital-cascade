# Lunar radiator texture: Does more surface actually help?

**Status:** Ground thermal-control hypothesis, not a demonstrated cooling improvement. [Back to Orbital Cascade](README.md).

The sketch was a horizontal south-pole radiator with a dense lattice of triangular pyramids, a white-gray zinc-oxide/silicate finish and grazing sunlight. Extra area is not free: facets may block the view to cold sky, exchange heat, reflect light into each other, and collect dust.

For a right pyramid with equilateral base side *a*, height *h* and face angle *θ* relative to the panel across a base-edge midpoint, the horizontal run is *a√3/6*. So *tan θ = 6h/(a√3)*.

| Candidate | Given | Implies |
| --- | --- | --- |
| Flat control | Same footprint | No pyramids |
| Angle-driven | 65° face angle | h/a ≈ 0.619 |
| Height-driven | h/a = 2.2 | Face angle ≈ 82.52° |

The two quoted dimensions cannot both be true under this convention. Preserve both variants and hold pitch-to-base and orientation constant when comparing them.

**Primary result:** net rejected watts per square metre of footprint at equal base temperature, coating, and footprint. Start with an isothermal model that separates facets, terrain and sky; include shadowing, mutual view factors, multiple reflection, regolith IR and reflected sunlight. Check view-factor closure and reciprocity against a flat control. Then include temperature gradients from base to tip, finish variability, and dust retention. Sweep sun elevation and azimuth and include hot-case as well as time-average rejection. Report watts per installed mass and at a fixed pump budget separately.

[NASA’s terrain and tilt study](https://ntrs.nasa.gov/citations/20240011168) motivates treating local terrain as a thermal input. [NASA’s dusted surface tests](https://ntrs.nasa.gov/citations/20100033112) illustrate how to use measured optical properties for clean and dusted finishes. Neither establishes that this texture performs better. The flat coupon remains the baseline.
