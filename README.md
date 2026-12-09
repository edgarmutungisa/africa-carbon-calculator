# MitiCarbon

**The Africa farm carbon calculator.** *Miti* is Swahili for trees.

**Live tool:** https://edgarmutungisa.github.io/africa-carbon-calculator/

**Author:** Mutungisa Edgar
**Version:** 2.0 (December 2026)

A screening tool that lets farmers, community forest groups, cooperatives, NGOs and carbon project developers anywhere in Africa estimate the carbon their trees hold, the credits that carbon could earn, and which crediting programmes the land may qualify for. Every default value comes from the IPCC Guidelines and is shown in the tool with its table reference and uncertainty.

The whole tool is one self-contained `index.html`. Open it in any modern browser; it keeps inputs on the device and works offline once the fonts have loaded.

## What it does

- **Four activities in one estimate:** farm trees counted tree by tree, woodlots and plantations, land left to regrow naturally (assisted natural regeneration), and protection of standing forest (REDD+).
- **All nine IPCC ecological zones found in Africa**, from tropical rainforest to subtropical mountain systems, with a switch between the IPCC 2019 Refinement and the 2006 Guidelines.
- **A library of 40 African farm and forest trees** with wood densities from IPCC Table 4.13, plus a searchable field guide that describes how to recognise each tree by its leaves, flowers, fruit and bark.
- **Tree identification from a photo:** when the page runs inside Claude, a user can photograph a leaf or twig and get the species, a confidence level, look-alike species, and a one-tap button to add it to the inventory.
- **Low, central and high results**, from IPCC standard deviations and published ranges.
- **Rotation accounting:** a woodlot that will be harvested is credited only up to its long-term average carbon, as carbon standards require.
- **Eligibility screening** against the main rules of tree-planting (ARR) and REDD+ standards: land tenure, recent clearing, permanence, additionality and threat.
- **Group project view:** credits and revenue for a cooperative of N similar farms, with a break-even check against project costs.
- **Income in US dollars and local currency**, saved scenarios, and a downloadable text report and CSV.

## Method

| Component | Approach | Source |
|---|---|---|
| Tree diameter | Measured girth ÷ π, or age on a saturating growth curve for the species' growth class | Indicative planning values; measured girth overrides |
| Above-ground biomass per tree | Moist or dry pantropical equation, chosen by zone | Chave et al. (2005) |
| Above-ground biomass with height | AGB = 0.0673 × (ρD²H)^0.976 | Chave et al. (2014) |
| Wood density | Species values; 0.59 (mean of the 129 African entries) where the species is not listed | IPCC 2006 Table 4.13 |
| Roots | Root-to-shoot ratio by zone and biomass | IPCC 2019 Table 4.4 (updated), else IPCC 2006 Table 4.4 |
| Carbon fraction | 0.47 | IPCC 2006 Table 4.3 |
| Woodlot growth | t d.m./ha/yr for African plantations by zone, species group and age | IPCC 2019 Table 4.10 (updated) |
| Natural regrowth | Secondary forest growth, ≤20 and >20 years, capped at old-growth biomass | IPCC 2019 Table 4.9 (updated); 2006 Table 4.9 |
| Forest stock | Africa, by zone and forest condition | IPCC 2019 Table 4.7 (updated); 2006 Table 4.7 |
| CO₂ conversion | × 44/12 | — |

Credits count only new carbon: growth of new plantings and regrowth over the crediting period, and avoided loss of forest that is under real threat. Growth of trees already standing is reported separately, because only some programmes accept it.

### IPCC Africa defaults used (above-ground biomass, t d.m./ha)

| Zone | 2019 Refinement (mean ± SD) | 2006 Guidelines |
|---|---|---|
| Tropical rainforest | primary 404.2 ± 120.4; secondary >20 y 212.9 ± 143.1; ≤20 y 52.8 ± 35.6 | 310 (130–510) |
| Tropical moist forest | primary 236.6 ± 104.7; secondary 72.8 ± 36.4 | 260 (160–430) |
| Tropical dry forest | 69.6 ± 47.5 | 120 (120–130) |
| Tropical shrubland | 48.4 ± 45.8 | 70 (20–200) |
| Tropical mountain systems | 190.0 ± 131.2 | 40–190 |
| Subtropical humid forest | 54.1 ± 20.6 | no Africa value |
| Subtropical dry forest | 65.2 ± 27.1 | 140 |
| Subtropical steppe | 50.5 ± 23.9 | 70 (20–200) |
| Subtropical mountain systems | 35.1 ± 22.2 | 50 |

## Limitations

This is a screening estimate, not a certified measurement. It leaves out soil carbon, seedling mortality, leakage and pre-project baseline carbon, all of which a certified project must account for. The diameter growth curves are indicative planning values; measured girths should replace them wherever possible. The Chave equations were built for tropical broadleaved trees, so results for pines and cypress are less certain. Photo identification can be wrong between close relatives and should be confirmed by a local forester for important trees. Use the tool to judge whether a carbon project is worth pursuing, then confirm with field inventory under an approved methodology (for example Verra VM0047, Gold Standard or Plan Vivo).

## References

- Chave, J. et al. (2005) Tree allometry and improved estimation of carbon stocks and balance in tropical forests. *Oecologia* 145: 87–99.
- Chave, J. et al. (2014) Improved allometric models to estimate the aboveground biomass of tropical trees. *Global Change Biology* 20: 3177–3190.
- IPCC (2006) *2006 IPCC Guidelines for National Greenhouse Gas Inventories*, Volume 4, Chapter 4: Forest Land.
- IPCC (2019) *2019 Refinement to the 2006 IPCC Guidelines for National Greenhouse Gas Inventories*, Volume 4, Chapter 4: Forest Land.

© 2026 Mutungisa Edgar. All rights reserved.
