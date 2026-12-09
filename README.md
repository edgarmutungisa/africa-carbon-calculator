# Africa Farm Carbon Calculator

**Author:** Mutungisa Edgar
**Version:** 1.0 (December 2026)

A screening tool that helps farmers, community forest groups and conservation organisations anywhere in Africa estimate:

- how much carbon (t CO₂e) the trees on a farm, woodlot or community forest hold today
- how much more they will take up each year, and over a 20-, 30- or 40-year crediting period
- how many carbon credits might realistically be issued once the standard's withheld share is deducted
- possible yearly income to farmers at a chosen credit price and benefit share
- which crediting routes the land may qualify for: tree planting and agroforestry (ARR), forest protection (REDD+), and smallholder group programmes

The whole tool is a single self-contained `index.html` file. Open it in any modern browser; it works offline once the fonts have loaded, and keeps inputs on the device.

## Method

| Step | Approach | Source |
|---|---|---|
| Trunk diameter | Measured girth ÷ π, or estimated from age with a saturating growth curve per tree type, adjusted for site conditions | Indicative planning values (see the table in the tool) |
| Above-ground biomass (no height) | Pantropical moist-forest and dry-forest equations | Chave et al. (2005) |
| Above-ground biomass (height known) | AGB = 0.0673 × (ρD²H)^0.976 | Chave et al. (2014) |
| Root biomass | BGB = exp(−1.0587 + 0.8836 ln AGB), per hectare | Cairns et al. (1997) |
| Carbon fraction | 0.47 | IPCC (2006), Vol. 4, Ch. 4 |
| CO₂ conversion | × 44/12 | — |
| Forest protection | Area × Tier 1 forest biomass for Africa × condition × expected annual loss | IPCC (2006) Table 4.7 |

Credits are counted from new carbon only: the average yearly gain of new plantings over the crediting period, plus emissions avoided by protecting forest that is under threat. Growth of existing trees is shown separately, because only some programmes accept it.

## Limitations

This is a screening estimate, not a certified measurement. It leaves out soil carbon, seedling mortality, leakage and pre-project baseline carbon, all of which a certified project must account for. Use it to judge whether a carbon project is worth pursuing, then confirm with field inventory under an approved methodology (for example Verra VM0047, Gold Standard A/R, or Plan Vivo).

The growth parameters by tree type are indicative planning values. Replace them with local yield tables or measured girths where available.

## References

- Cairns, M.A., Brown, S., Helmer, E.H. & Baumgardner, G.A. (1997) Root biomass allocation in the world's upland forests. *Oecologia* 111: 1–11.
- Chave, J. et al. (2005) Tree allometry and improved estimation of carbon stocks and balance in tropical forests. *Oecologia* 145: 87–99.
- Chave, J. et al. (2014) Improved allometric models to estimate the aboveground biomass of tropical trees. *Global Change Biology* 20: 3177–3190.
- IPCC (2006) *2006 IPCC Guidelines for National Greenhouse Gas Inventories*, Volume 4: Agriculture, Forestry and Other Land Use, Chapter 4: Forest Land.
- Reyes, G., Brown, S., Chapman, J. & Lugo, A.E. (1992) *Wood densities of tropical tree species*. USDA Forest Service, Gen. Tech. Rep. SO-88.

© 2026 Mutungisa Edgar. All rights reserved.
