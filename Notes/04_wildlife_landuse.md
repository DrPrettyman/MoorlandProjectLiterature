# 04 Wildlife, biodiversity and land use on peat moorland

*Literature research note, December 2026. Written to the shared brief (`_brief_for_agents.md`). Everything found online is "check before citing" unless marked `read: abstract`. The web-search budget ran out part-way through, so some sub-topics are thin. They are listed under "Not covered" at the end.*

## 1. Summary

The wildlife of peat moorland rests on a short causal chain that satellites can largely observe: **land use (forestry, burning, grazing, drainage) → peat hydrology and vegetation structure → invertebrate prey → breeding waders and grouse.** The best-documented abrupt, human-driven change in this theme is the **afforestation of the Flow Country in the 1970s and 1980s**. More than 67,000 ha were ploughed and planted (HVL REPEAT project page), and up to 19% of the Flow Country's golden plover, dunlin and greenshank were lost (Stroud et al. 1987). The same area is now being reversed in a large **forest-to-bog restoration** programme with known felling dates. The restoration is led partly by our collaborator Roxane Andersen's group with RSPB. It is a natural experiment with known intervention dates, it is visible from Sentinel-1/2, Landsat and InSAR, and the Nottingham group has already shown that InSAR subsidence falls with time since felling across about 600 management blocks (`marshall2021naturescot`, in library). Recovery is slow and depends on the path taken. Vegetation is projected to need 50 to 285 years (Rydgren et al. 2025), while the carbon sink returns after about 10 to 16 years (Hambley et al. 2019). That makes recovery rate (resilience) the natural quantity to measure. On the biodiversity side, Pearce-Higgins and Carroll showed a threshold-like dependence of craneflies on soil moisture. In their work, summer drought cuts craneflies and, two years later, golden plover, and projected water-table falls give 15–51% declines in specialist birds by 2051–80 (Carroll et al. 2015). **Assessment *(our reading)*:** wildlife populations themselves are poor EWS targets. Animals cannot be seen in Sentinel-class data, the bird series are annual, short and sparse, and EWS in wild populations have a mixed record. Wildlife works best as the **impact and motivation layer**: why resilience loss in peat hydrology matters for a UNESCO World Heritage Site and its protected bird assemblage. **Land use**, especially forest-to-bog restoration and muirburn, is a strong **primary axis**, because its drivers and responses can be observed from orbit and its intervention dates are known.

## 2. The regime shifts in this theme

### 2.1 Open bog to conifer plantation, and back (forest-to-bog)

- **States:** open blanket bog with pools and a high, stable water table, versus a drained, ploughed, fertilised conifer plantation. Rydgren et al. (2025) and Hughes et al. (2025) describe these as alternative end-points of management.
- **Transition (forward):** fast and forced, between the 1970s and 1988, driven by tax incentives. These were cancelled in the 1988 Budget (Wikipedia and Hansard via search; **check**). Deep ploughing and drainage disrupt water tables and surface flow (Stroud et al. 1987).
- **Transition (reverse):** slow, path-dependent and partial. Evidence:
  - **Vegetation:** composition first *diverged* from the reference bog for about 13 years after restoration, then began to converge. Recovery is projected at 50–100 years (relaxed criterion) or 120–285 years (strict). The lag is attributed to legacy nutrients and to the time needed to restore surface shape and water table (Rydgren et al. 2025, search snippet and project page).
  - **Spatial stall:** recovery progressed in wet microsites (furrows, flat ground) but stalled on plough ridges and steeper slopes (Hancock et al. 2018).
  - **Restoration method:** "enhanced" methods recovered raised, stabilised water tables faster than "standard" methods in two replicated BACI experiments over 6–7 years (Hughes et al. 2025).
  - **Carbon:** a site 10 years after restoration was still a net CO2 source (80 g C m⁻² yr⁻¹), while a 16-year site was a sink (71 g C m⁻² yr⁻¹) (Hambley et al. 2019, snippet). That is a sign change in the carbon balance at some point in the second decade.
  - **Surface motion (`marshall2021naturescot`, in library):**
    - Unrestored, recently felled areas subside at about −10 mm/yr. Forest-to-bog sites subside at −3 to −4 mm/yr, and near-natural bog is stable or growing by 1–2 mm/yr.
    - Across about 600 Forsinard felling blocks, stability increases with time since felling.
    - Blocks restored after 2010 (whole-tree removal, rather than the earlier fell-to-waste) reached the same recovery about 8 years faster.
    - A "degraded end-member" of the InSAR time series lacks any seasonal oscillation, so felled sites have lost their "bog breathing".
    - Subsidence rises gradually towards plantation boundaries, within 100–200 m.
- **Hysteresis *(our reading)*:** this is a textbook hysteresis loop in practice. The forward change took one planting cycle (years). The way back takes decades to centuries, and in some microsites it stalls in what may be an alternative drier state. Whether the stall is a true second stable state, or just very slow transient dynamics, has not been tested. It is exactly the question that recovery-rate EWS (`07_ews_methods.md`) could address.

### 2.2 Forest-edge effects on waders: a spatial footprint

- **Edge effect:** dunlin and golden plover avoid otherwise suitable bog near mature plantations. The effect is strongest within 700 m, and it was not apparent soon after planting (Wilson et al. 2014). It switched on as the forests matured.
- **Mechanism:** predation by crows and foxes has been suspected since the 1980s (JNCC report, snippet). An Estonian study confirms fox-mediated nest-predation edge effects at forest–grassland edges (Kaasiku et al. 2022, snippet).
- **Curlew:** declines are associated with surrounding woodland, and nesting success with gamekeeper density (Douglas et al. 2014).
- *(our reading)* The bird edge (about 700 m) is wider than the hydrological edge seen in InSAR (100–200 m). The two footprints could be mapped together.

### 2.3 Drought → craneflies → upland birds

- **Golden plover:** adult cranefly abundance tracks the previous August's temperature, and golden plover population change is negatively correlated with August temperature two years earlier. Hot summers dry the surface peat and kill young larvae (Pearce-Higgins et al. 2010). There is no evidence that a mismatch in timing drives the decline.
- **Moisture dependence:** cranefly abundance has a **wedge-shaped** relationship with soil moisture: high moisture is a *necessary* condition for high abundance (Carroll et al. 2011, snippet). Blocking drains raises moisture and cranefly numbers, with the largest benefit in dry years and at dry sites.
- **Projections:** a process model links water-table depth to craneflies and craneflies to golden plover, dunlin and red grouse. It projects 56–81% cranefly declines and 15–51% bird declines by 2051–80 (Carroll et al. 2015, `read: abstract`).
- **Nonlinearity *(our reading)*:** the response is a threshold or envelope response to a driver, not evidence of bistability in the bird populations. The bistability (if any) lies in the peat hydrology (`02_hydrology_drought_carbon.md`). Wildlife inherits it as a consequence. The two-year lag is useful: it means hydrological EWS could give *ecological* lead time.

### 2.4 Red grouse cycles: a nonlinear-dynamics classic

- **Cycles:** red grouse populations cycle with periodic crashes. Treating birds against the nematode *Trichostrongylus tenuis* prevented a crash (Hudson et al. 1998). The Martínez-Padilla et al. (2014) review weighs intrinsic causes (behaviour, kin) against extrinsic causes (parasites, food, climate). Redpath et al. (2006, snippet) found that the parasite interaction alone does not explain the cycles.
- **Synchrony:** synchrony across 287 moors decays with distance and is weak beyond 100 km (Kerlin et al. 2007). It is maintained by strong "coupling events" about one year in six (Kerlin et al. 2010, snippets).
- **Cycle suppression:** at Langholm, raptor predation suppressed a cycle (snippet). *(our reading)* This is a switch between a limit cycle and a stable point.
- **Recent decline:** after a poor 2024 breeding season, pair counts fell by about 40% in England and 34% in Scotland (GWCT report, via search; **unverified**).
- **Fit to the proposal *(our reading)*:** this is dynamically interesting, and Livina's methods apply to cyclic series. But the data are bag records, the dynamics are driven by parasites and predators, and they cannot be seen from satellites. It is a side-line at best.

### 2.5 Grazing: heather to grass, and bare peat

- **Grazing intensity:** across 32 NE Scottish moors, light grazing favoured ericoids and lichens and heavy grazing favoured graminoids and forbs (Welch 1984). On dry soils, heathland changed to grassland (Welch; snippet).
- **Hysteresis:** stopping grazing "rarely results in the recovery of Calluna" once its cover is low (Mitchell, Rose & Palmer 2008, snippet; **check before citing**). This is suggestive of hysteresis, but the evidence is not formally tested.
- **Sheep and deer interaction:** sheep presence reduced deer impact on heather (DeGabriel et al. 2011). Red deer impact grew with density, and cutting sheep may raise deer density and impact (BIOSS record, snippet).
- **Deer on blanket bog (Monadhliath SAC; Campbell & Marchbank 2013, `read`, summary of the report):**
  - About 27 deer or sheep per km² (at most 10% sheep).
  - 30–40% of the original peat mass has been lost to erosion, with about 20% bare peat at altitude.
  - Trampling, puncturing of the bog surface and grazing of plants recolonising bare peat all increase "broadly in line with occupancy".
  - The report names a research gap: deer impacts on bog-surface integrity and recolonisation after erosion.
- *(our reading)* This is a positive feedback (trampling → bare peat → erosion → loss of surface) with a plausible threshold, which links to `03_vegetation_erosion.md`.

### 2.6 Muirburn (rotational heather burning)

- **Repeat intervals:** Sentinel-2 dNBR/NDVI mapping of English moorlands gives a repeat interval of about 20 years on the North York Moors and 40–66 years elsewhere (Lees et al. 2021, `read: abstract`).
- **Recovery:** recovery time after burning depends on burn size and severity, altitude and summer weather. Hot, dry summers lengthen recovery. The authors explicitly frame **recovery rate as a resilience indicator**.
- *(our reading)* Muirburn is a repeated, dated, small perturbation, which suits recovery-rate EWS well (link to `01_fire.md`).

### 2.7 Other land-use transitions

- **Wind farms:** drainage around roads is described as a permanent lowering of the water table (Scottish Government carbon calculator guidance, snippet). At Whitelee, DOC export rose over a decade, tracking development (NORA, snippet; **authors not seen**). The Derrybrien peat slide (16 Oct 2003, Co. Galway) happened during wind-farm construction. It led to CJEU case C-261/18, a €5m lump sum and €15,000/day (12 Nov 2019), and the farm closed in 2022 (Irish Times, RTÉ and Irish Examiner via search). Peat-slide physics is covered in `02_hydrology_drought_carbon.md`.
- **Beavers:** no peer-reviewed study of beavers on blanket bog was found. The Scottish beaver hydrology work is on floodplains and headwaters (UCL thesis, 2024, snippet).
- **Heather beetle (*Lochmaea suturalis*):** usually stable, but it can erupt into large outbreaks. Damaged heather turns "deep orange-red" in late summer (Country Life and Natural England, snippets). **No satellite detection study was found.** Eruptive insect dynamics are a candidate regime shift that Sentinel-2 could see *(our reading)*.
- **Palaeo-analogues (in library):**
  - `lamentowicz2019biollett`: over 2000 years of Polish peat records, testate-amoeba reconstructions show a **community-level tipping point at a water level of about 11.7 cm**, with 45 taxa switching between 8 and 17 cm.
  - `jassey2018gcb`: plant and fungal communities and ecosystem respiration shift abruptly when the water table falls below **−24 cm**.
  - These give the only direct evidence of biodiversity *thresholds* in peat, and they are hydrological. Testate amoebae (Amesbury et al. 2016 transfer function) provide long water-table proxies on which palaeo-EWS could be tested.

## 3. What satellites can see

| Variable | Sensor / product | Resolution, revisit | What it shows in this theme | Pitfalls |
| --- | --- | --- | --- | --- |
| Surface motion ("bog breathing") | Sentinel-1 InSAR (ISBAS/APSIS; open alternatives, see `06_satellite_data.md`) | ~20–90 m, 6–12 days | Recovery after felling (`marshall2021naturescot`); loss of seasonal oscillation on degraded sites; edge gradients | Standing forest decorrelates C-band; felling residue; drought unreliability (`marshall2022rs`) |
| Backscatter (VV/VH) | Sentinel-1 GRD | 10–20 m, 6–12 days | Water-table proxy on near-natural vs restored ex-forest sites (`toca2023rs`); clear-fell detection (CUSUM; Ruiz-Ramos et al. 2020, 82–86% user's accuracy, ≥0.4 ha) | Moisture vs roughness confound; ridge-and-furrow microtopography (`toca2023rs`) |
| Optical indices (NDVI, NBR, NDWI, red-edge) | Sentinel-2 (2015–), Landsat (1984–) | 10–30 m, 2–16 days (clouds) | Muirburn patches and recovery (Lees et al. 2021; Labenski et al. 2024); felling; heather browning (beetle, untested); grass vs heather phenology (grazing, untested) | Persistent cloud in N Scotland; mixed pixels |
| Tree-cover loss | Hansen Global Forest Change / Global Forest Watch (Landsat) | 30 m, annual, 2000– | Felling dates for forest-to-bog blocks | Annual only; misses partial felling; needs check against FLS/RSPB records |
| Structure | Airborne LiDAR (Scottish public LiDAR, EA in England) | 0.5–2 m, one-off | Pools, flatness and openness (wader habitat predictors in Wilson et al. 2014), plantation edges | Not a time series |
| Fire | MODIS/VIIRS active fire, burned area | 375 m–1 km | Wildfire vs muirburn (see `01_fire.md`) | Small burns missed |
| Animals themselves | Very-high-resolution optical, thermal drones | <1 m | Deer counts (no source found in this search, **unverified**) | Not Sentinel-class; commercial cost |

**Key point *(our reading)*:** satellites observe the **habitat state and the land-use drivers**, not the wildlife. Wildlife enters as ground data, for example BTO/RSPB wader surveys and NatureScot deer counts, used to validate or to translate satellite resilience maps into biodiversity risk.

## 4. Key literature

| Paper (authors, year, journal) | DOI/link | Why it matters | read | OA | in library? |
| --- | --- | --- | --- | --- | --- |
| Marshall, Bradley, Large et al. 2021, NatureScot report, "Using peatland surface motion (bog breathing) to monitor Peatland Action sites" | (in library) | InSAR recovery vs time since felling over ~600 Forsinard blocks; post-2010 removal ~8 yr faster; edge gradient 100–200 m. **Our group's precursor** | full text | yes | yes (`marshall2021naturescot`) |
| Toca et al. 2023, Remote Sensing | (in library) | Sentinel-1 backscatter vs water-table depth on near-natural and restored ex-forest bogs, Forsinard | full text | yes | yes (`toca2023rs`) |
| Bradley et al. 2022, Earth Surf. Dyn. | (in library) | Flow Country site context: forestry, drainage, grazing, burning; InSAR condition mapping | full text | yes | yes (`bradley2022esurf`) |
| Stroud, Reed, Pienkowski & Lindsay 1987, NCC, *Birds, bogs and forestry* | https://data.jncc.gov.uk/data/ca6054c4-f12b-4107-8745-f9f3140d2150/ncc-birds-bogs-forestry.pdf | Classic: up to 19% of golden plover, greenshank and dunlin lost to afforestation | search snippet | yes | no |
| Lindsay et al. 1988, NCC, *The Flow Country* | https://data.jncc.gov.uk/data/4dd92d53-e015-433b-b5fb-c38d350e6e82/ncc-flow-country.pdf | Companion vegetation survey; basis of SPA/SAC/Ramsar designation | search snippet | yes | no |
| Wilson et al. 2014, J. Appl. Ecol. 51:204–213 | https://doi.org/10.1111/1365-2664.12173 | Wader edge effects strongest within 700 m of mature plantations; absent soon after planting | search snippet | ? | no |
| Hancock, Klein, Andersen & Cowie 2018, Appl. Veg. Sci. 21:167–178 | https://doi.org/10.1111/avsc.12367 | Forest-to-bog vegetation recovery 1998–2011: early rewetting, later stall on ridges and slopes | search snippet | ? | no |
| Hughes, Anderson, Cowie, …, Andersen 2025, J. Appl. Ecol. 62:2357–2372 | DOI not seen; https://pure.uhi.ac.uk/en/publications/hydrological-and-vegetation-change-during-peatland-restoration-at/ ; data https://doi.org/10.5061/dryad.qjq2bvqt2 | Two replicated BACI forest-to-bog experiments; enhanced methods restore water tables faster. **Andersen co-author** | search snippet | ? | no |
| Rydgren, Andersen, Halvorsen, Hancock, Hughes et al. 2025, Ecol. Appl. 35:e70138 | https://doi.org/10.1002/eap.70138 | Vegetation recovery time 50–285 yr; divergence then convergence | search snippet + project page | yes (HVL PDF) | no |
| Hambley et al. 2019, Mires and Peat | https://nora.nerc.ac.uk/id/eprint/522756/ | NEE: 10-yr restored site a source, 16-yr site a sink | search snippet | yes | no |
| Howson et al. 2021, Ecohydrology | https://eprints.whiterose.ac.uk/176977/ | Water table 28.1 cm in afforested bog vs 9.7 cm intact; oldest restoration most bog-like | search snippet | yes | no |
| Pearce-Higgins, Dennis, Whittingham & Yalden 2010, Glob. Change Biol. 16:12–23 | https://doi.org/10.1111/j.1365-2486.2009.01883.x | August temperature → craneflies → golden plover with a 2-yr lag | search snippet | ? | no |
| Carroll, Dennis, Pearce-Higgins & Thomas 2011, Glob. Change Biol. 17:2991–3001 | https://doi.org/10.1111/j.1365-2486.2011.02416.x | Wedge-shaped cranefly–soil-moisture relationship; drain blocking helps most in dry years | search snippet | ? | no |
| Carroll, Heinemeyer, Pearce-Higgins et al. 2015, Nat. Commun. 6:7851 | https://doi.org/10.1038/ncomms8851 | Water table → craneflies → 3 bird species; 15–51% bird declines by 2051–80 | abstract | yes (https://eprints.whiterose.ac.uk/87343/) | no |
| Douglas, Bellamy, Stephen, Pearce-Higgins et al. 2014, J. Appl. Ecol. 51:194–203 | https://doi.org/10.1111/1365-2664.12167 | Curlew decline linked to woodland cover and predation | search snippet | ? | no |
| Murgatroyd et al. 2019, Nat. Commun. 10:1094 | https://doi.org/10.1038/s41467-019-09044-w | Hen harrier disappearances on grouse moors; policy driver for licensing | abstract | yes | no |
| Hudson, Dobson & Newborn 1998, Science 282:2256–2258 | https://gwct.org.uk/research/scientific-publications/1990-99/1998/hudson1998/ | Parasite removal prevents grouse population crashes | search snippet | ? | no |
| Martínez-Padilla, Redpath, Zeineddine & Mougeot 2014, J. Anim. Ecol. 83:85–98 | https://doi.org/10.1111/1365-2656.12098 | Review of red grouse cycle mechanisms | search snippet | yes (core.ac.uk) | no |
| Kerlin et al. 2007, Oikos (grouse synchrony) | https://gwct.org.uk/research/scientific-publications/2000-09/2007/kerlin2007/ | Spatial synchrony over 287 moors | search snippet | ? | no |
| Welch 1984, J. Appl. Ecol. 21:209–225 | https://www.britishecologicalsociety.org/applied-ecology-resources/document/19840765765/ | Grazing intensity → heather vs graminoid dominance | search snippet | ? | no |
| DeGabriel, Albon et al. 2011, J. Appl. Ecol. 48:1269–1277 | https://agris.fao.org/search/ru/records/65e018b390674e46e6548649 | Sheep presence reduces deer impact on heather | search snippet | ? | no |
| Campbell & Marchbank 2013, SNH Commissioned Report 527 | https://www.nature.scot/sites/default/files/2025-06/naturescot-commissioned-report-527.pdf | Deer density (~27 km⁻²) vs blanket bog erosion and trampling, Monadhliath | read (summary) | yes | no |
| Lees, Buxton, Boulton, Abrams & Lenton 2021, Environ. Res. Commun. 3:085003 | https://doi.org/10.1088/2515-7620/ac1a5f | Sentinel-2 muirburn mapping; **recovery rate as resilience indicator**; Lenton group | abstract | yes | no |
| Labenski et al. (or Clay et al.; attribution unclear) 2024, Environ. Sustain. Indic. | https://doaj.org/article/61ba7964b77e45498f4cc08fbb55a15a | Sentinel-2 harmonic models of post-fire recovery by upland cover type | search snippet | yes | no |
| Ruiz-Ramos, Marino, Boardman & Suarez 2020, Remote Sensing 12:3061 | https://doi.org/10.3390/rs12183061 | Sentinel-1 CUSUM clear-fell detection in Scotland; **Open University** authors | abstract | yes | no |
| Hansen et al. 2013, Science 342:850–853 | https://doi.org/10.1126/science.1244693 | Global Forest Change 30 m loss and gain (Global Forest Watch) | search snippet | ? | no |
| Clements, Drake, Griffiths & Ozgul 2015, Am. Nat. | https://doi.org/10.1086/681573 | EWS in wild populations need high-quality data; subsampling muffles or magnifies signals | search snippet | ? | no |
| Clements & Ozgul 2016, Nat. Commun. 7:10984 | https://doi.org/10.1038/ncomms10984 | Trait-based plus abundance EWS of population collapse | search snippet | yes (PMC4820807) | no |
| Amesbury et al. 2016, Quat. Sci. Rev. 152:132–151 | https://doi.org/10.1016/j.quascirev.2016.09.024 | Pan-European testate-amoeba water-table transfer function (1,799 samples) | search snippet | yes (White Rose) | no |
| Lamentowicz et al. 2019, Biol. Lett. | (in library) | Community tipping point at ~11.7 cm water level | full text | yes | yes (`lamentowicz2019biollett`) |
| Jassey et al. 2018, Glob. Change Biol. | (in library) | Plant–fungal–respiration tipping point at −24 cm water table | full text | ? | yes (`jassey2018gcb`) |
| Kaasiku et al. 2022, Anim. Conserv. | https://doi.org/10.1111/acv.12774 | Fox-mediated edge effect on wader nest survival (Estonia) | search snippet | ? | no |

**Policy and grey sources (for motivation, not science):**

- **Flow Country World Heritage Site:** inscribed on 26 July 2024 at the 46th session of the World Heritage Committee. It is the "world's first ever peatland site" and holds about 400 Mt carbon (gov.uk press release, read). Natural criterion (ix) is stated in search results; **check** that on UNESCO's own page.
- **Werritty review:** the Grouse Moor Management Group report, December 2019. It recommended licensing if there was no improvement within 5 years, and licensing of muirburn (gov.scot, snippet). https://www.gov.scot/publications/grouse-moor-management-group-report-scottish-government/
- **Wildlife Management and Muirburn (Scotland) Act 2024:** Royal Assent 30 April 2024. It requires a muirburn licence and defines peatland as peat thicker than 40 cm. Burning on peatland is allowed only where it is necessary and no other method is practicable (legislation.gov.uk, snippet). Commencement of muirburn licensing was delayed to "autumn 2026" (GWCT, October 2025). **Current status unverified**; see https://www.legislation.gov.uk/asp/2024/4
- **Deer Working Group, *The management of wild deer in Scotland* (2020):** nearly 100 recommendations (gov.scot, snippet). A density target figure was **not verified**. https://www.gov.scot/publications/management-wild-deer-scotland/
- **Natural Environment (Scotland) Act 2026:** asp 6, passed 29 January 2026, Royal Assent 12 March 2026. Part 1 covers biodiversity targets, Part 2 National Parks and Part 3 deer management (legislation.gov.uk, read). https://www.legislation.gov.uk/asp/2026/6
- **UK Forestry Standard / Scottish Forestry:** no new planting on peat ≥50 cm deep. For afforested deep peat reaching first rotation, restocking "may not be suitable" and forest-to-bog is an option (forestry.gov.scot, snippet). https://www.forestry.gov.scot/forestry-carbon-and-peaty-soils
- **Natural England Moorland Change Map:** operational annual Sentinel-2 burn mapping, about 2,000 km² (Natural England blog, 2021, snippet). https://naturalengland.blog.gov.uk/2021/02/19/our-eyes-in-the-sky-the-moorland-change-map/

## 5. Who is working on this

- **UHI Environmental Research Institute (Andersen, Hughes) with the RSPB Centre for Conservation Science (Hancock, Cowie; Carroll now at RSPB):** the forest-to-bog BACI experiments at Forsinard. They are **our partners**, not competitors. Their ground water-table, vegetation and bird data are the obvious validation set.
- **HVL, Norway (Rydgren, Halvorsen, Töpper), REPEAT project with UHI and RSPB:** recovery-time estimation from vegetation plots by ordination-regression. They use no remote sensing (project page). They are complementary: a satellite recovery-rate approach would answer the same question with our tools.
- **Exeter Global Systems Institute (Lenton, Boulton, Abrams, Lees):** satellite recovery rate as a resilience indicator on heather moorland (Lees et al. 2021). This is the **closest conceptual competitor** in the UK uplands. Boulton and Lenton also lead satellite-resilience work elsewhere (see `07_ews_methods.md`). They are possible partners, or else we need to differentiate clearly. Our edge would be InSAR, the multivariate and scaling indicators, and the Flow Country BACI design.
- **Nottingham (Large, Bradley, Marshall), NERC InSAR ToPS project:** InSAR condition and restoration progress (`marshall2021naturescot`). This is our own group.
- **BTO (Pearce-Higgins), York (Thomas) and Leeds (Holden, Heinemeyer):** the climate–cranefly–bird chain. They would be the partners for translating hydrological resilience into bird impacts.
- **James Hutton Institute and BioSS (Hester, Albon, DeGabriel):** grazing impacts. NatureScot runs deer counts and the Peatland ACTION monitoring.
- **GWCT:** grouse counts and moorland management data, with ongoing grouse decline studies. **RSPB:** hen harrier and wader monitoring.
- **Open University (Ruiz-Ramos, Boardman) with Stirling (Marino):** Sentinel-1 forest change detection. They are at **Ivan's institution** and are a potential internal collaborator for felling detection and SAR time series.
- **Natural England (Moorland Change Map), Forest Research and Scottish Forestry:** operational monitoring of burning and felling.

## 6. Gaps

1. **No study estimates resilience or recovery rate (autocorrelation or recovery from perturbations) from satellite time series across forest-to-bog restoration blocks.** `marshall2021naturescot` uses mean velocity and manual classes. Rydgren et al. (2025) use plots without remote sensing.
2. **Whether recovery "stalls" in an alternative drier state, or is merely slow, is untested.** Hancock et al. (2018) report stalling on ridges and slopes, and Rydgren et al. (2025) report initial divergence. Neither tests bistability.
3. **Hydrological edge effects (InSAR, 100–200 m) and bird edge effects (700 m) have not been mapped together.** Compare `marshall2021naturescot` with Wilson et al. (2014).
4. **The cranefly–bird models use modelled water tables, not satellite-observed ones.** Carroll et al. (2015) used a peatland process model. A satellite water-table proxy (`toca2023rs`) could drive it at landscape scale.
5. **Muirburn recovery-rate mapping exists for England but not, as far as this search found, for Scotland.** Lees et al. (2021) cover only four English uplands, yet Scotland now licenses muirburn under the 2024 Act. Scottish work may exist but was not found here (**check**).
6. **There is no satellite method for grazing pressure or deer impact on blanket bog.** No study was found. Campbell & Marchbank (2013) call for research on deer impacts on bog-surface integrity.
7. **There is no satellite detection of heather beetle outbreaks**, although the browning is visible (Natural England and Country Life snippets). No study was found.
8. **EWS for wild bird populations have a mixed record and need high-quality data** (Clements et al. 2015). This argues *against* making bird series themselves the EWS target.

## 7. Candidate research directions

**D1. Forest-to-bog restoration as a natural experiment in returning resilience (strongest)**

- **Question:** does peat "bog breathing" regain the near-natural dynamics after felling? Specifically: seasonal amplitude, memory (lag-1 autocorrelation, DFA/scaling exponent) and recovery rate after rain or drought pulses. How fast does this happen, does it depend on the restoration method, and does it stall?
- **Data:**
  - Sentinel-1 InSAR from 2015 (ISBAS or open pipeline) and Sentinel-1 backscatter.
  - Landsat from 1984, and the Hansen Global Forest Change data from 2000, to date felling and planting independently.
  - RSPB/FLS felling-block records (about 600 blocks at Forsinard; `marshall2021naturescot`).
  - UHI/RSPB BACI water-table and vegetation data (Hughes et al. 2025; Dryad).
- **Method:**
  - Space-for-time chronosequence plus BACI.
  - Track indicators over time per block: AR(1), variance, Prettyman scaling indicator, potential analysis for the number of states.
  - Recovery rate after drought perturbations (e.g. 2018; drought years **to verify**).
  - Test whether the block indicators show two clusters (bistability) or a continuum.
- **Why this team:** Andersen co-authors the BACI papers. Nottingham have the InSAR results. Livina and Prettyman have the EWS tools, and Sudakow the modelling of recovery trajectories (a slow manifold or hysteresis model).
- **Risks:** standing forest and brash decorrelate InSAR; confounding by topography and starting state; access to the ISBAS data.

**D2. Hydrological resilience as an early warning for breeding waders**

- **Question:** can satellite indicators of peat drying and memory give multi-year lead time on wader declines, via the cranefly chain?
- **Data:** satellite water-table proxies (Sentinel-1 backscatter, InSAR amplitude); BTO/RSPB wader survey data; ERA5/HadUK rainfall and temperature.
- **Method:** EWS on the hydrological proxy, fed into the Carroll et al. (2015) water-table → cranefly → bird response chain. Combine with edge-effect maps (Wilson et al. 2014). The output is risk maps over the World Heritage Site and SPA.
- **Why this team:** time-series and satellite strengths. Wildlife supplies the impact case.
- **Risks:** bird data are coarse and annual; attribution is hard (predation, edges); data-sharing agreements are needed.

**D3. Muirburn and post-disturbance recovery rate across Scotland**

- **Question:** is recovery from burning slowing in drier summers (a loss of resilience)? Can recovery rate monitor the muirburn licensing regime, including the 40 cm peatland definition?
- **Data:** Sentinel-2 and Landsat dNBR/NDVI, Sentinel-1 backscatter and coherence, peat-depth maps.
- **Method:** recovery-rate estimation (as in Lees et al. 2021), extended with InSAR and multivariate EWS. Compare burns on peat and non-peat. Link to `01_fire.md`.
- **Why this team:** recovery-rate EWS expertise, and the policy demand is new.
- **Risks:** this overlaps the Exeter group, so we must differentiate or collaborate; cloud cover; small burns.

**D4. Grazing and trampling thresholds: heather to grass to bare peat**

- **Question:** do satellite time series show grazing-driven transitions (Calluna to graminoid, intact surface to bare peat) with precursors such as rising variance or changed phenology?
- **Data:** Sentinel-2 phenology, Sentinel-1, InSAR (erosion and subsidence), NatureScot deer counts and Deer Management Group areas, Monadhliath-type sites.
- **Method:** spatial EWS along density gradients; potential analysis of vegetation-index distributions; changes before and after deer management under the Natural Environment (Scotland) Act 2026.
- **Risks:** the grazing signal is weak at 10–20 m; deer data are coarse; no validated method exists (Gap 6).

**D5. Land-use change attribution layer (supporting)**

- **Question:** which land-use events cause abrupt changes in pixel time series? Felling, burning, drainage or drain blocking, wind-farm tracks.
- **Method:** a CUSUM or change-point detector (Ruiz-Ramos et al. 2020, Open University) as a pre-processing step. It separates *forced* step changes from *endogenous* tipping, a known false-alarm problem for EWS (`07_ews_methods.md`).
- **Why:** it is needed for any honest EWS claim. The blind-test fire in `sudakow2026egu` is one such event.

**D6 (low priority). Grouse cycles as a test-bed for EWS on periodically forced or oscillating systems.** Use GWCT bag series. This is methodologically interesting but not satellite-based.

**Overall assessment *(our reading)*:**

- Wildlife is **not** a promising primary axis for a satellite-EWS proposal. The animals are invisible to Sentinel-class sensors, the population series are short, annual and noisy, and population EWS have a mixed record.
- **Land use is promising**, forest-to-bog restoration above all (D1). Its intervention dates are known, its effects are visible from satellites, it has a ground-truth BACI design run by our own collaborator, and there is clear policy demand from the World Heritage Site, the Scottish restocking policy and Peatland ACTION.
- Wildlife (waders, cranefly chain, hen harrier and grouse-moor policy) should be the **impact and motivation layer**: "peat hydrological resilience underpins a protected bird assemblage."

## 8. Papers to download

**Priority 1**

- Hughes et al. 2025, J. Appl. Ecol. (forest-to-bog BACI). DOI not seen; get it via https://pure.uhi.ac.uk/en/publications/hydrological-and-vegetation-change-during-peatland-restoration-at/ and ask Andersen.
- Rydgren et al. 2025, Ecol. Appl. https://doi.org/10.1002/eap.70138
- Hancock et al. 2018, Appl. Veg. Sci. https://doi.org/10.1111/avsc.12367
- Lees et al. 2021, Environ. Res. Commun. https://doi.org/10.1088/2515-7620/ac1a5f
- Carroll et al. 2015, Nat. Commun. https://doi.org/10.1038/ncomms8851
- Wilson et al. 2014, J. Appl. Ecol. https://doi.org/10.1111/1365-2664.12173
- Ruiz-Ramos et al. 2020, Remote Sensing. https://doi.org/10.3390/rs12183061

**Priority 2**

- Pearce-Higgins et al. 2010, GCB. https://doi.org/10.1111/j.1365-2486.2009.01883.x
- Carroll et al. 2011, GCB. https://doi.org/10.1111/j.1365-2486.2011.02416.x
- Hambley et al. 2019, Mires and Peat. https://nora.nerc.ac.uk/id/eprint/522756/
- Howson et al. 2021, Ecohydrology. https://eprints.whiterose.ac.uk/176977/
- Stroud et al. 1987, NCC report (JNCC PDF above)
- Douglas et al. 2014, J. Appl. Ecol. https://doi.org/10.1111/1365-2664.12167
- Clements et al. 2015, Am. Nat. https://doi.org/10.1086/681573
- Hansen et al. 2013, Science. https://doi.org/10.1126/science.1244693

**Priority 3**

- Martínez-Padilla et al. 2014, J. Anim. Ecol. https://doi.org/10.1111/1365-2656.12098
- Hudson et al. 1998, Science (GWCT link above)
- Murgatroyd et al. 2019, Nat. Commun. https://doi.org/10.1038/s41467-019-09044-w
- Welch 1984, J. Appl. Ecol. (BES link above)
- DeGabriel et al. 2011, J. Appl. Ecol. (link above)
- Amesbury et al. 2016, QSR. https://doi.org/10.1016/j.quascirev.2016.09.024
- Clements & Ozgul 2016, Nat. Commun. https://doi.org/10.1038/ncomms10984
- Kaasiku et al. 2022, Anim. Conserv. https://doi.org/10.1111/acv.12774

## 9. Links

- [fire](01_fire.md): muirburn rotations, licensing, post-burn recovery rates (D3).
- [hydrology, drought and carbon](02_hydrology_drought_carbon.md): the water-table thresholds that the cranefly and bird chain inherits; peat slides (Derrybrien); carbon sink recovery after felling.
- [vegetation and erosion](03_vegetation_erosion.md): heather-to-grass and Molinia shifts, deer trampling and bare-peat erosion, forest-to-bog vegetation trajectories.
- [restoration and policy](05_restoration_policy.md): Peatland ACTION, the Flow Country World Heritage Site, the restocking policy, the Werritty review and the Muirburn Act, the Natural Environment (Scotland) Act 2026.
- [satellite data](06_satellite_data.md): InSAR over felled and forested peat, Sentinel-1 felling detection, Global Forest Watch.
- [EWS methods](07_ews_methods.md): recovery-rate indicators, forced step changes vs endogenous tipping, EWS in wild populations.

## Not covered (search budget exhausted)

These were not searched, or only partly: merlin; dunlin trend data; Sphagnum-associated invertebrates and arthropod responses to drought or rewetting; Molinia remote sensing; counting deer from satellites or drones; rewilding studies; mountain hare; a Whitelee-specific InSAR study; the Deer Working Group density figure; current commencement of muirburn licensing; the exact DOIs for Hughes et al. (2025) and Hambley et al. (2019). Run follow-up searches before relying on this note for those topics.
