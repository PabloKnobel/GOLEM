---
type: concept
title: "Tree canopy cover"
aliases: [tree canopy, urban canopy, tree cover, percent tree canopy]
kind: exposure
related: ["[[ndvi]]", "[[perceived-green-space-access]]", "[[blue-space]]"]
part_of: []
projects: []
portals: ["[[urban-green-space-quality]]"]
tags: [concept]
created: 2026-11-29
updated: 2026-11-29
last_verified: 2026-11-29
confidence: low
generated: true
reviewed: false
superseded_by: ""
---

**Lead.** Tree canopy cover is the share of an area covered by tree crowns, measured from high-resolution land cover. It matters in Pablo's work because it separates trees from other vegetation that overall greenness indices such as [[ndvi]] lump together. In Philadelphia, canopy (not NDVI or total vegetation) was inversely associated with tract obesity ([[knobel2021associations]], p. 4).

> [!info] Infobox
> **Kind:** exposure · **Also known as:** tree canopy, urban canopy · **Typical measures:** % area under tree canopy in a census tract or buffer, from LiDAR/orthophoto land cover · **Key sources:** [[knobel2021associations]], [[knobel2026beyond]]

## Definition and measurement
- Philadelphia: % of census-tract land area classified as tree canopy in 1-foot orthophoto/LiDAR land cover (seven classes); vegetation cover = tree canopy plus grass/shrub ([[knobel2021associations]], p. 3).
- New York City: % tree canopy pixels in 300 m buffers from the six-inch LiDAR land cover, one of eight metrics clustered into urban nature profiles ([[knobel2026beyond]], p. 2).
- Correlated >0.8 with vegetation cover and NDVI, but only 0.32 with perceived park access, the highest of the objective measures ([[knobel2021associations]], p. 4, Table 2).

## Evidence
- Highest vs lowest canopy tertile: −0.89 percentage points obese (95% CI −2.05 to −0.28); high blood pressure −0.79 (−1.95 to 0.37); diabetes −0.57 (−1.24 to 0.1); vegetation cover and NDVI close to null ([[knobel2021associations]], p. 4) → [[tree-canopy-cover--obesity--knobel2021associations]].
- In NYC, canopy enters only through profiles; the lowest-nature profile had the lowest mean canopy (14.9%) ([[knobel2026beyond]], p. 3) → [[urban-nature-profiles--atherosclerotic-cardiovascular-disease--knobel2026beyond]].

## Pablo's framing
- (none filed yet)

## Open questions
- Claude's reading: only one vault study estimates canopy on its own, and it is ecological (tract level).

## See also
- [[ndvi]] · [[perceived-green-space-access]] · [[green-space-health-pathways]] · [[ambient-temperature]]

## References
- Knobel, P., Kondo, M., Maneja, R., Zhao, Y., Dadvand, P., & Schinasi, L. H. (2021). Associations of objective and perceived greenness measures with cardiovascular risk factors in Philadelphia, PA: A spatial analysis. *Environmental Research, 197*, Article 110990. https://doi.org/10.1016/j.envres.2021.110990
- Knobel, P., Singhvi, A., Krasnov, H., Colicino, E., Kloog, I., Litke, R., Lane, K., Federman, A., Mobbs, C., & Yitshak Sade, M. (2026). Beyond greenness: Multidimensional urban nature profiles and arteriosclerotic cardiovascular risk. *Environment International, 207*, Article 110033. https://doi.org/10.1016/j.envint.2025.110033
