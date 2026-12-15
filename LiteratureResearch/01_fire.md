# 01 Fire: wildfire, burn severity, fire regimes, post-fire recovery and muirburn on peat moorland

*Literature research note, December 2026. Written by a research agent following `_brief_for_agents.md`. Everything found online is "check before citing" unless it is in the local library. "read: abstract" means the abstract was read on a repository, bibliographic database (OpenAlex), conference or publisher page. It does not mean the full text was read.*

## 1. Summary

Fire is the clearest **abrupt, observable disturbance** on UK peat moorland, and it is also the event the EGU 2026 blind test detected (`sudakow2026egu`, in library). UK fire seasons are getting worse. In 2025 the Dava Moor "megafire" (about 10,000 ha, 28 June to 1 July 2025) emitted about 38,600 MgC, nearly 85% of it from peat (Schoenecker et al. 2026, *Nat. Geosci.*). The Langdale Moor fire (North York Moors, August 2025, 1,239 ha) burned up to 20 cm into the peat (Baker et al. 2026, preprint). EFFIS-based figures make 2025 the UK's worst year on record for area burned (unverified; see §2).

The literature agrees on four points:

- **Severity depends on prior peat condition.** Drained and degraded peat burns deeper. This was shown in the 2019 Flow Country fire (Andersen et al. 2024, *Fire Ecology*), in boreal peat (Kettridge et al. 2015; Wilkinson et al. 2020, 2023), and in modelling of peat emissions (Baker et al. 2025).
- **Low-severity fire on wet bog is usually recovered from within about 20–25 years**, so it is not a regime shift (Andersen et al. 2024; Naszarkowski et al. 2025).
- **Severe fire on drained peat can flip a bog to a shrub/grass, non-accumulating state.** This is the best-documented fire regime shift (Kettridge et al. 2015, boreal).
- **Optical dNBR measures vegetation consumption, not peat loss.** It explains little of the variation in severity (R² = 0.25 at 92 Scottish sites; Naszarkowski et al. 2024).

What is missing is a satellite measure of **pre-fire peat state** (wetness, softness, resilience) that predicts where peat will smoulder, and a satellite measure of **depth of burn and recovery** after fire. The InSAR "bog breathing" signal and Sentinel-1 backscatter memory could supply both.

**The closest precursor is in-house.** The NERC urgency grant **FIRE BLANKET** (NE/T006528/1, PI Roxane Andersen, Co-I David Large, researcher Chris Marshall, 2019–2021) set out to use InSAR condition metrics before and after the May 2019 Flow Country fire. That fire burned more than 60 km² and is very likely the 60 km² fire in the EGU blind test *(our reading)*. So far only preliminary InSAR results have appeared (EGU 2021 abstract). The proposal can therefore build directly on FIRE BLANKET's data and questions.

The main external work nearby is:

- Millard et al. (2022, *RSE*): seasonally decomposed Sentinel-1 backscatter as an indicator of peatland wildfire vulnerability, in Canada.
- Lees et al. (2021, Lenton group, Exeter): satellite recovery rate after heather burning as a resilience indicator.
- The Manchester/UKFDRS group (Millin-Chalabi, Clay, Belcher, Kettridge, Doerr): SAR fire-scar and fuel mapping, fuel moisture, and the fire danger rating system.

## 2. The regime shifts in this theme

### 2.1 Documented UK and Irish peat fires (facts with sources)

| Fire | Dates | Size | Source(s) | Notes |
| --- | --- | --- | --- | --- |
| **Flow Country, Strathy–Melvich (Caithness and Sutherland)** | Mid-May 2019; burned about 6 days, from about 12 May; rain on 17–18 May brought it under control | **">60 km²"** (FIRE BLANKET GtR abstract; Andersen et al. 2024; EGU21-9505); **">6,500 ha"** (EIDC dataset, Fernandez-Garcia et al. 2021); "5,000 ha" and "5,700 ha" (WWF/Ricardo report, press, search snippets); "about 8,100 ha including about 610 ha of Forsinard Flows NNR" (BBC via Wikipedia) | GtR NE/T006528/1; doi:10.5194/egusphere-egu21-9505; doi:10.1186/s42408-024-00256-0; doi:10.5285/31d3b90b-ca4d-41db-bf29-c9f7a426a0cc; https://en.wikipedia.org/wiki/2019_United_Kingdom_wildfires | Followed the 2018 drought and a dry, warm spring. The burned area included near-natural, drained, afforested and restored bog. WWF estimated about 700 kt CO₂e (BBC via Wikipedia, unverified). **Most likely the EGU 2026 blind-test fire** *(our reading: the 60 km² figure and the Flow Country InSAR coverage both match; confirm with Ivan and Valerie)*. |
| Knockando, Moray | From 22 April 2019, re-ignited 26 April | "more than 25 sq miles", then a further 50 km² (BBC/Metro via Wikipedia) | Wikipedia 2019 page | Unverified. Moorland in a grouse-moor area. |
| Marsden Moor, West Yorkshire | 21 April 2019 | About 700 ha (National Trust, via Wikipedia, unverified) | Wikipedia 2019 page | Studied with Sentinel-1/2 by Millin-Chalabi et al. (2022). |
| **Saddleworth Moor (Greater Manchester)** | 24 June to 18 July 2018 | "7 sq mi (18 km²)" (Wikipedia, uncited); "1000 ha" (RECOUP-Moor GtR abstract NE/S011943/1) | Wikipedia 2018 page; GtR | Major incident. Air-quality studies by Graham et al. (2020). Post-fire recolonisation studied by Shepherd et al. (2021). |
| **Winter Hill (Lancashire)** | 28 June to after 23 July 2018 (peat still smouldering) | "7 sq mi (18 km²)" (Wikipedia, uncited) | Wikipedia 2018 page | Smouldering peat after the flames were out. |
| Ballynafagh Bog, Co. Kildare (Ireland) | Began after 1 July 2019 and reached its final extent by 5 July 2019 | Burned 60–70% of the intact high bog (high bog is 70 ha) | `hrysiewicz2023rse` (in library) | See §3. VV backscatter rose by 2–3 dB, while InSAR displacement and coherence were unaffected. |
| Wicklow Mountains (Ireland) | 2018–2023 | Largest burned area in 2023, "over 40 km²" | Memarian Sorkhabi (2024) | Detected with Sentinel-1 and deep learning. |
| Marsden Moor | 21 March 2025 | 4,700 ha (BBC via Wikipedia, unverified) | https://en.wikipedia.org/wiki/2025_United_Kingdom_wildfires | |
| Galloway Forest Park | 3–7 April 2025 | About 6,500 ha, or more than 91 km² according to Forestry and Land Scotland (unverified) | Wikipedia 2025 page | |
| **Dava Moor / Carrbridge (Moray and Highland), "first UK megafire"** | Ignited 28 June 2025; three fires by 29 June; burned over 4 days to 1 July | About 10,000 ha | Schoenecker et al. 2026, doi:10.1038/s41561-026-01994-3; UEA eprint https://ueaeprints.uea.ac.uk/id/eprint/103126/ ; Tyndall press release | Emissions 38,600 MgC (range 25,200–119,000). Peat was about 85% of emissions. SMAP showed anomalously low pre-fire soil moisture. Burn depth was measured on a field grid. Press release: emissions equal about 85% of mean annual UK fire emissions for 2001–2021. |
| **Langdale Moor, near RAF Fylingdales (North York Moors)** | From 11 August 2025, still burning in late August | 1,239 ha (Baker et al. 2026); over 5 km² by 13 August (BBC via Wikipedia) | Baker et al. 2026, doi:10.21203/rs.3.rs-10626235/v1 (preprint) | 25 kt soil C lost, burn depth up to 20 cm, 2.03 kg C m⁻² (against 0.32 at Dava). Recent vegetation-management patches "saved" about 7 kt C. |
| UK national totals | 2025 | 47,879 ha, 181 fires over 30 ha (EFFIS, via Wikipedia) | Wikipedia 2025 page | **Unverified**: retrieved by Wikipedia in April 2025 and labelled a year total. Check EFFIS directly. |

**Older UK severe fires used as baselines:** Bleaklow, 18 April 2003, 7.4 km² (Millin-Chalabi et al. 2013). The 2011 spring fires led to NERC grant NE/J006289/1 (Davies, Glasgow). The 1976 North York Moors fires are a classic case (not checked here).

### 2.2 States, transitions, drivers

**States** *(synthesis, our reading)*:

- S0: wet, Sphagnum-rich bog that is "soft" (large-amplitude, late-peaking InSAR breathing).
- S1: drier, Calluna/Molinia/graminoid-dominated modified bog that is "stiff".
- S2: bare or eroding peat.
- In the boreal analogue, S3: a shrub–grass, non-accumulating system with a frequent low-intensity fire regime (Kettridge et al. 2015).

**Transitions:**

- **S0 → burnt S0 (fast, reversible).** Low-severity flaming fire removes the moss and vascular canopy, but the peat is protected by moisture. Vegetation resembles unburnt sites within about 20 years (Andersen et al. 2024) or about 20–25 years (Naszarkowski et al. 2025). Blanket bog and wet heath "displayed resistance to severe burning" (Naszarkowski et al. 2025, abstract).
- **S1 → deep burn → S2/S3 (fast trigger, slow and possibly irreversible).** Drained or degraded peat with higher bulk density and less Sphagnum loses near-surface moisture faster and burns more severely. This was a preliminary FIRE BLANKET finding (EGU21-9505), confirmed for vegetation in Andersen et al. (2024): "except in the most degraded area, which burned more severely". In boreal peat, decadal drainage followed by wildfire "converted the low productivity, moss-dominated peatland to a non-carbon accumulating shrub-grass ecosystem" (Kettridge et al. 2015, abstract). Peat lost to combustion "can require decades to centuries to recover" (Schoenecker et al. 2026, abstract), which makes it effectively irreversible.
- **Slow drivers:** drainage, forestry, grazing, repeated muirburn, nitrogen and acid deposition, and climate drying. **Fast drivers:** drought and heatwaves (2018, 2022, 2025), ignition (mostly human), and wind.

**Thresholds** (facts from sources):

- *Smouldering moisture thresholds.* Critical moisture content for peat ignition is about 117%, and for extinction up to 256% in low-inorganic peat (Huang and Rein 2015, *IJWF*). Self-sustained horizontal smouldering occurs below about 150% moisture at bulk density under 75 kg m⁻³, and up to 115% at 150 kg m⁻³ (Prat-Guitart et al. 2016). So **denser, degraded peat needs to be drier to smoulder, but drained peat dries much more**. Little et al. (2024) used fuel moisture below 250% as the organic-layer smouldering vulnerability threshold, and below 65% for live Calluna fuel availability.
- *Peat depth threshold.* Burn depth drops sharply above a pre-fire peat depth of 0.66 m (breakpoint analysis, Ontario rock barrens; Wilkinson et al. 2020).
- *Carbon-sink tipping.* Small increases in mean burn severity, or in burned area from 0.5 to 0.8% per year, "could tip northern peatlands from a net carbon sink to a net source" (Wilkinson et al. 2023, *NCC*, abstract). This is a budget threshold, not a dynamical bifurcation.
- *Phenological "fire barrier".* UK fire activity falls by a factor of 5–6 in the high-greenness phase, but "this 'fire barrier' is diminished during severe drought episodes" (Nikonovas et al. 2024, abstract). This acts as a seasonal switch.
- *Heatwave harmonisation.* In July 2022 the controls on live, dead and organic-soil fuel moisture "harmonised" and were driven by weather alone, giving synchronised extreme dryness (Ivison et al. 2025). *(Our reading: this loss of spatial heterogeneity is itself a potential spatial early-warning signal, since a drop in spatial variance across the landscape would precede extreme fire danger.)*

**Is it genuinely nonlinear or bistable?** *(our reading)*

- The evidence for bistability is **indirect**.
  - Combustion has a sharp threshold in moisture, so the response is a threshold response.
  - Ecohydrological feedback models give wet and dry attractors with hysteresis. MPeat (Mahdiyasa et al. 2023, Large group) produced "two limit cycles", wet and dry, with a drying tipping point and a harder return. See [hydrology](02_hydrology_drought_carbon.md).
  - Drainage followed by fire produced a state flip in one long-term experiment (Kettridge et al. 2015).
- The evidence against a general flip on intact bog is that wet and restored bog recovered within decades (Andersen et al. 2024; Naszarkowski et al. 2025).
- Fire is therefore best framed as a **large perturbation that probes resilience**: it tests whether the system returns to S0 or crosses into another basin. How easily it crosses depends on pre-fire condition.
- The savanna–forest literature gives the theory template. Fire–tree-cover feedback creates alternative states, detected as bimodality in satellite tree cover and with resilience mapped against precipitation (Staver et al. 2011; Hirota et al. 2011). No equivalent bimodality test of fire–peat states from satellite data was found.

**Time-scales:**

| Process | Time-scale |
| --- | --- |
| Ignition and spread | Hours to days |
| Smouldering | Days to weeks (Winter Hill; overwintering fires in Canada) |
| Optical recovery: graminoids | Under 1 year |
| Optical recovery: dwarf shrubs | Up to about 3 years (Labenski et al. 2024) |
| Community composition | About 20–25 years |
| Peat carbon | Centuries |

## 3. What satellites can see

| Sensor or variable | Resolution and revisit (standard specifications, unverified here; see [satellite data](06_satellite_data.md)) | What it sees for fire | Pitfalls (sources) |
| --- | --- | --- | --- |
| **MODIS / VIIRS active fire and MODIS burned area** (FIRMS, MCD64A1) | 1 km / 375 m active fire; about 500 m burned area; daily | Ignition timing and large-scar perimeters. The EGU blind test was checked against "existing fire detection tools based on MODIS" (`sudakow2026egu`). | Misses small fires and muirburn patches. Cloud cover. Peat smouldering is low-temperature and often missed *(general; for the tropical case see Sofan et al. 2019 and the 2026 systematic review, not read)*. |
| **Sentinel-2 / Landsat dNBR, NDVI, NDMI** | 10–30 m; 5–16 days | Vegetation burn severity. Used to map 92 Scottish wildfires (Naszarkowski et al. 2024), muirburn patches and recovery in England (Lees et al. 2021), and spectral recovery and phenology in the South Pennines (Labenski et al. 2024). | dNBR measures canopy consumption, not depth of burn (R² = 0.25 for the drivers of dNBR; Naszarkowski et al. 2024). Spectral recovery agrees with cover but not height (Labenski et al. 2024). Clouds. Pre-fire NDMI and NDVI anomalies came before Canadian overwintering fires (Barber et al. 2026). |
| **Sentinel-1 C-band backscatter (VV, VH)** | About 20 m; 6–12 days; all-weather | Burnt bog: VV rose by **2–3 dB** after moss removal at Ballynafagh, VH was unchanged (`hrysiewicz2023rse`). At Bleaklow, ERS/ASAR intensity rose by about 0.84 dB and the scar was detectable for up to 71 days, amplified by rain (Millin-Chalabi et al. 2013). Backscatter also responds to soil moisture. **Pre-fire vulnerability:** Millard et al. (2022) found seasonally decomposed backscatter time series useful for this. | Backscatter mixes moisture and roughness. Rain after a fire amplifies the signal. Snow. |
| **InSAR coherence** | Sentinel-1 pairs | Burn scars appear as low coherence across the fire date, then high coherence as vegetation regrows (Manchester South Pennines work: Millin-Chalabi et al. 2023, 2024, search snippet). At Ballynafagh, coherence was controlled by soil-moisture change, not by the fire (`hrysiewicz2023rse`). | Coherence is low over vegetated peat and lost in droughts (Marshall et al. 2022, `marshall2022rs`, in library). |
| **InSAR surface motion ("bog breathing"; ISBAS/APSIS)** | 80–90 m ISBAS pixels in the Flow Country (`bradley2022esurf`); 6–12 days | Pre-fire condition: soft/wet vs stiff/dry, amplitude, peak timing, trend (`bradley2022esurf`, `marshall2021naturescot`, `bradley2025naturescot`). FIRE BLANKET aimed to relate these to burn risk, intensity and recovery (`marshall2021naturescot`, p. 36). **The EGU 2026 blind test found the fire scar with multivariate EWS on InSAR motion.** In the Arctic, InSAR detects post-fire subsidence of up to 8 cm (Liu et al. 2014) and more than 30 cm (Yanagiya and Furuya 2020), but from permafrost thaw, which is not the same process. | At Ballynafagh, the "InSAR phase is unaffected by the vegetation removal due to the wildfire, because the main backscattering level is the peat soil surface" (`hrysiewicz2023rse`, l. 566–567 of Text). So **low-severity fire may be invisible in InSAR**. Whether deep peat combustion (Dava, Langdale) gives a measurable step or a change in breathing is **untested**. InSAR is unreliable in droughts, which are exactly the pre-fire conditions. |
| **SMAP / SMOS soil moisture** | 9–36 km; 2–3 days | Pre-fire dryness at Dava (Schoenecker et al. 2026). SMOS anomalies before Canadian fires (Ambadan et al. 2020). | Too coarse for moorland-scale state. |
| **Live fuel moisture from SAR plus optical** | About 250 m; 15 days | Physics-assisted neural-network LFMC from Sentinel-1 and Landsat in the western US (Rao et al. 2020). | Not calibrated for Calluna or peat. A UK fuel-moisture database now exists for calibration (Ivison et al. 2024). |
| **Thermal (Landsat TIRS, ECOSTRESS)** | 70–100 m | Smouldering detection in tropical peat (Sofan et al. 2019, not read). | Sparse revisit. |
| **LiDAR / UAV** | Centimetres | Depth of burn, if pre-fire DEMs exist. FIRE BLANKET used UAV images (GtR abstract). | Pre-fire data rarely exist. |

**Implications** *(our reading)*:

- Optical sensors see the canopy, and C-band backscatter sees moss and moisture in the top few cm.
- InSAR sees the mechanics of the peat body, and with it water storage.
- Fire on peat is mostly a question of what happens to the peat. Only InSAR and backscatter time series (plus field burn depth) speak to it.
- None of these has yet been calibrated against measured depth of burn.

## 4. Key literature

| Paper (authors, year, journal) | DOI/link | Why it matters | read | OA | in library? |
| --- | --- | --- | --- | --- | --- |
| Sudakow, Andersen, Large, Bradley & Livina 2026, EGU26-8560 | `sudakow2026egu` | Our starting point: EWS on InSAR located a 60 km² fire in a blind test | full text | yes | **yes** (`sudakow2026egu`) |
| Marshall et al. 2021, NatureScot Research Report 1269 | `marshall2021naturescot` | p. 36: FIRE BLANKET is "examining the application of InSAR condition metrics to the 2019 Flow Country Fire in order to understand how prior condition affects A) the risk and intensity of burning and B) rate of recovery post fire" | full text | yes | **yes** |
| Hrysiewicz, Holohan, Donohue & Cushnan 2023, *Remote Sens. Environ.* | doi:10.1016/j.rse.2023.113516 | Ballynafagh fire: VV +2–3 dB from moss removal. InSAR displacement and coherence were unaffected. C-band penetrates to the top few cm of peat. | full text | yes | **yes** (`hrysiewicz2023rse`) |
| Andersen, Fernandez-Garcia, Martin-Walker, Klein, Marshall, Large, Hughes & Hancock 2024, *Fire Ecology* 20:26 | doi:10.1186/s42408-024-00256-0 | Peer-reviewed FIRE BLANKET output on the >60 km² 2019 Flow Country fire: mostly superficial burning, but severe in the most degraded area. More litter and damage near drains. Recovery within about 20 years. | abstract | yes | no |
| Andersen et al. 2021, EGU21-9505 "...The FireBlanket project" | doi:10.5194/egusphere-egu21-9505 | Preliminary: InSAR showed that near-natural and restored bog kept near-surface moisture into 2019 and burned less severely; drained bog dried faster and burned more severely. **Closest precursor to our EWS-before-fire idea, and in-house.** | abstract | yes | no |
| Schoenecker, Baur, Kohli, Baker, Jones, Veraverbeke, Konings & Pellegrini 2026, *Nat. Geosci.* | doi:10.1038/s41561-026-01994-3 ; https://ueaeprints.uea.ac.uk/id/eprint/103126/ | Dava 2025 megafire: 38,600 MgC, peat about 85% of emissions, anomalously low SMAP soil moisture beforehand | abstract | yes | no |
| Baker, Franz Bodenham, Little, Doerr, Kettridge & Belcher 2026, Research Square (preprint) | doi:10.21203/rs.3.rs-10626235/v1 | Langdale Moor 2025: 1,239 ha, 25 kt C, burned up to 20 cm deep. Management patches saved about 7 kt C. Per-area loss was 6 times Dava's. | abstract | yes | no |
| Baker, Perry, Betts, Schoenecker & Pellegrini 2025, *Environ. Res. Lett.* | doi:10.1088/1748-9326/adafc6 | UK peat fires were up to 90% of UK fire C emissions (2001–2021). Emissions spike in dry years. At 2 °C warming, more than +60% through burn depth alone. | abstract | yes | no |
| Naszarkowski, Cornulier, Woodin, Ross, Hester & Pakeman 2024, *Sci. Total Environ.* 931:172746 | doi:10.1016/j.scitotenv.2024.172746 | dNBR at 92 Scottish wildfires (2015–2021). VPD beats FWI. Drought Code is the best FWI component. Best-model R² = 0.25. Wet heath and bog usually burn at low severity. | abstract | yes | no |
| Naszarkowski, Woodin, Ross, Hester & Pakeman 2025, *Ecol. Evol.* | doi:10.1002/ece3.71791 | 27 sites, 2–24 years after fire. Bog and wet heath resist severe burning. Recovery about 20–25 years, slower after higher severity. | abstract | yes | no |
| Kettridge, Turetsky, Sherwood, Thompson, Miller, Benscoter, Flannigan & Wotton 2015, *Sci. Rep.* | doi:10.1038/srep08063 | **The canonical "post-fire regime shift" paper:** drainage followed by fire turned moss bog into a shrub–grass, non-accumulating system | abstract | yes | no |
| Wilkinson, Tekatch, Markle, Moore & Waddington 2020, *Environ. Res. Lett.* | doi:10.1088/1748-9326/aba7e8 | Peat-depth threshold of 0.66 m for high burn severity, linked to water-table loss | abstract | yes | no |
| Wilkinson, Andersen, Moore, Davidson, Granath & Waddington 2023, *Nat. Clim. Change* | doi:10.1038/s41558-023-01657-w | Fire and degradation can tip northern peatlands from sink to source. FIRE BLANKET output. | abstract | yes (preprint) | no |
| Turetsky, Benscoter, Page, Rein, van der Werf & Watts 2015, *Nat. Geosci.* | doi:10.1038/ngeo2325 | Classic review of global peat fire vulnerability | search snippet (title only) | yes | no |
| Huang & Rein 2015, *Int. J. Wildland Fire* | doi:10.1071/wf14178 | Critical moisture for smouldering: ignition 117%, extinction up to 256% | abstract | yes | no |
| Prat-Guitart, Rein, Hadden, Belcher & Yearsley 2016, *Int. J. Wildland Fire* | doi:10.1071/wf15103 | Smouldering propagation thresholds in moisture and bulk density | abstract | yes | no |
| Little, Graham, Flannigan, Belcher & Kettridge 2024, *Fire Ecology* | doi:10.1186/s42408-024-00248-0 | Landscape factors control fuel moisture (up to 72% of variance). Thresholds: under 65% live fuel, under 250% organic layer. | abstract | yes | no |
| Ivison, Little, Orpin, Belcher, Clay, Doerr, Smith & Andersen 2025, *Commun. Earth Environ.* | doi:10.1038/s43247-025-02746-8 | The 2022 heatwave harmonised fuel-moisture controls across fuel layers | abstract | yes | no |
| Nikonovas, Santín, Belcher, Clay, Kettridge, Smith & Doerr 2024, *Int. J. Wildland Fire* | doi:10.1071/wf23205 | UK fire regime is phenology-controlled. A green-phase "fire barrier" breaks down in drought. | abstract | yes | no |
| De Jong, Wooster, Kitchen, Manley, Gazzard & McCall 2016, *Nat. Hazards Earth Syst. Sci.* | doi:10.5194/nhess-16-1217-2016 | UK calibration of the Canadian FWI; describes the Met Office Fire Severity Index | abstract | yes | no |
| Lees, Buxton, Boulton, Abrams & Lenton 2021, *Environ. Res. Commun.* | doi:10.1088/2515-7620/ac1a5f | **Recovery rate after muirburn from Sentinel-2 dNBR and NDVI, framed as a resilience indicator.** Hot, dry summers lengthen recovery. Exeter tipping-points group. | abstract | yes | no |
| Labenski, Millin-Chalabi, Pacheco-Pascagaza, Senn, Fassnacht & Clay 2024, *Environ. Sustain. Indic.* | doi:10.1016/j.indic.2024.100492 | Sentinel-2 harmonic phenology and post-fire spectral recovery in the South Pennines (graminoids under 1 year, shrubs up to 3 years) | abstract | yes | no |
| Millin-Chalabi, McMorrow & Agnew 2013, *Int. J. Remote Sens.* | doi:10.1080/01431161.2013.860658 | SAR intensity and coherence detect the Bleaklow 2003 fire scar | abstract | yes | no |
| Millin-Chalabi, Labenski, Pacheco-Pascagaza, Clay & Fassnacht 2023/2024, "Dynamic fuel mapping in the South Pennines..." (conference outputs) | https://research.manchester.ac.uk/en/publications/b09ca6ad-267d-474d-b137-0ba485755210 | Sentinel-1 intensity and coherence, 2017–2023: detectability, structural dynamics and recovery of burned land covers. UKFDRS work package. | search snippet | ? | no |
| Millard, Darling, Pelletier & Schultz 2022, *Remote Sens. Environ.* | doi:10.1016/j.rse.2022.113329 | **Seasonally decomposed Sentinel-1 backscatter as an indicator of peatland wildfire vulnerability (Canada). The nearest external precursor to "backscatter memory before fire".** | search snippet (title; abstract could not be retrieved) | yes (EarthArXiv) | no |
| Barber, Wilkinson & Millard 2026, *ISPRS Archives* | doi:10.5194/isprs-archives-xlix-m-1-2026-11-2026 | Pre-fire Sentinel-2 moisture anomalies before overwintering fires | abstract | yes | no |
| Memarian Sorkhabi 2024, *Geosystems and Geoenvironment* | doi:10.1016/j.geogeo.2024.100321 | Sentinel-1 deep learning for burnt peat in Ireland. Wicklow burned area rose 2018–2023. | abstract | yes | no |
| Davies, Gray, Power & Domènech 2023, *Ecol. Evol.* | doi:10.1002/ece3.9912 | UK peatland community resilience to wildfire depends on severity and pre-fire composition | abstract | yes | no |
| Shepherd, Catford, Steele, Dumont, Mills, Hughes & Robroek 2021, *Appl. Veg. Sci.* | doi:10.1111/avsc.12608 | Saddleworth recolonisation is set by propagule sources, so post-fire composition can diverge | abstract | yes | no |
| Mahdiyasa, Large, Muljadi & Icardi 2023, *Ecol. Model.* | doi:10.1016/j.ecolmodel.2023.110299 | MPeat: wet and dry attractors, drying tipping point and hysteresis, with InSAR-observable amplitude and timing. The theory link from fire to bog breathing. | abstract | yes | no |
| Davies, Kettridge, Stoof et al. 2016, *Phil. Trans. R. Soc. B* | doi:10.1098/rstb.2015.0342 | The muirburn evidence debate: severity and frequency matter. Calls for better characterisation of recovery. | abstract | yes | no |
| Brown & Holden 2020, *J. Appl. Ecol.* | doi:10.1111/1365-2664.13708 | Defends EMBER and finds an association between sponsor identity and conclusions | abstract | yes | no |
| Ashby & Heinemeyer 2021, *Wetlands* | doi:10.1007/s13157-021-01400-1 | Critique of the IUCN "Burning and Peatlands" position statement. The other side of the debate. | abstract | yes | no |
| Holden, Palmer, Johnston, Wearing, Irvine & Brown 2015, *Water Resour. Res.* | doi:10.1002/2014wr016782 | EMBER: burnt plots had deeper (+5.3 cm) and more variable water tables, recovering after about 10 years | abstract | yes | no |
| Harper, Doerr, Santín, Froyd & Sinnadurai 2018 (online Dec 2017), *Sci. Total Environ.* | doi:10.1016/j.scitotenv.2017.12.161 | Review of prescribed fire and ecosystem services in the UK | abstract | yes | no |
| Graham, Spracklen, Shewring, Douglas, Pope & Chipperfield 2026, *Environ. Res. Lett.* | doi:10.1088/1748-9326/ae5de3 | Satellite-derived annual muirburn area plus hotspots, 2017–2022: 2.3 million people exposed to PM₂.₅ increases | abstract | yes | no |
| Douglas et al. 2015, *Biol. Conserv.* | doi:10.1016/j.biocon.2015.06.014 | Muirburn is increasing and overlaps deep peat and protected sites (aerial imagery) | search snippet (title) | no | no |
| Staver, Archibald & Levin 2011, *Science* | doi:10.1126/science.1210465 | Fire-driven alternative states: bimodal tree cover. A template for a peat bimodality test. | abstract | no | no |
| Hirota, Holmgren, van Nes & Scheffer 2011, *Science* | doi:10.1126/science.1210657 | Resilience mapped from the frequency distribution of satellite tree cover (potential analysis analogue) | abstract | no | no |
| Liu et al. 2014, *Geophys. Res. Lett.* | doi:10.1002/2014gl060533 | InSAR detects post-fire subsidence of up to 8 cm (tundra) | abstract | yes | no |
| Lees et al. 2021 (above); Marcos, Gonçalves, Alcaraz-Segura, Cunha & Honrado 2023, *Remote Sens. Environ.* | doi:10.1016/j.rse.2022.113441 | Satellite resistance and recovery metrics of post-fire trajectories (MODIS, Iberia) | abstract | yes | no |
| Teleti & Andersen 2025, EGU25-1394 | doi:10.5194/egusphere-egu25-1394 | Peatland fire-risk statistical and ML models for Scotland from weather plus SPEI and NAO. In-house (UHI). | abstract | yes | no |
| Fernandez-Garcia et al. 2021, EIDC dataset | doi:10.5285/31d3b90b-ca4d-41db-bf29-c9f7a426a0cc | Peat cores 10 months after the 2019 fire: high, medium and low severity in drained vs near-natural bog. Ground truth for the EGU blind test. | record read | yes (OGL) | no |

## 5. Who is working on this

| Group or project | People | What | Closeness to our idea |
| --- | --- | --- | --- |
| **FIRE BLANKET** (NERC urgency grant). UHI lead award NE/T006528/1: £40,671, 1 September 2019 to 30 March 2021 (GtR API; dates converted from timestamps). Partner awards: NE/T006501/1 (NOC, Mayor; £7,992), NE/T00651X/1 and /2 (CEH, Pickard). Status: closed. | PI **Roxane Andersen** (UHI); Co-Is Mark Hancock (RSPB), Benjamin Williamson (UHI), **David Large** (Nottingham); researchers **Chris Marshall**, Jason McIlvenny | Burn severity, C loss and initial recovery across management types, using "ground measurements, UAV images and a newly validated method that uses satellite radar data to measure peat surface motion... By comparing data in the periods prior to and after the wildfire, we can examine the ability of peatland to recover" (GtR abstract) | **Direct precursor and in-house.** Outputs listed on GtR: Andersen et al. 2024 (*Fire Ecology*), Wilkinson et al. 2023 (*NCC*), Pickard et al. 2022 (*Biogeosciences*), Mena-Rivera et al. 2025 (*JGR-B*), Ivison et al. 2025, Teleti EGU25, and EGU21 abstracts. **No InSAR-and-fire paper appears among them.** The InSAR question (prior condition vs burn and recovery) seems unpublished, so our proposal could finish it with EWS methods. Ask Andersen, Large and Marshall what exists. |
| FIRE_RECOVER, NE/T006544/1 (James Hutton Institute) | Rebekka Artz, Susan Waldron, Neil Cowie | Greenhouse-gas flux on burnt vs unburnt restored bog at the 2019 Flow Country fire (fire stopped within 50 m of an eddy-covariance station) | Partner. Ground fluxes for a resilience-to-carbon link. |
| **UK Fire Danger Rating System**, NE/T003553/1 (£2.01M, 2020–2025, Manchester lead) | Gareth Clay (PI), Claire Belcher, Thomas Smith, Cristina Santín, Nicholas Kettridge, Mark Hardiman, Stefan Doerr; with Kerryn Little, Katy Ivison, Gail Millin-Chalabi, Pia Labenski | Fuel moisture databases, fire behaviour, Sentinel-1/2 fuel mapping and recovery | **Nearest competitor on fire danger and satellite fuel mapping**, but weather- and fuel-based with no InSAR. A good partner for validation data (Ivison et al. 2024 fuel-moisture database). |
| Exeter Global Systems Institute (Lenton, Boulton, Abrams, Buxton, Lees) | | Satellite resilience indicators, including recovery rate after moorland burning (Lees et al. 2021), and an EO-based tipping-point early-warning system (Abrams et al. 2026, *Rev. Geophys.*) | **Competitor on "resilience from satellite recovery rates"** (optical only). Could be a partner or reviewer. |
| Cambridge / Stanford / UEA (Pellegrini, Schoenecker, Baker, M. W. Jones) and Wildfire Research Centre / Exeter (Belcher, Baker) | | Dava and Langdale burn depth and emissions; UK peat fire emission modelling | Competitor on carbon accounting, complementary on state indicators. Their field burn-depth grids would be ideal validation for InSAR. |
| James Hutton Institute / Aberdeen (Pakeman, Naszarkowski, Hester, Woodin) | | dNBR severity at 92 sites; regeneration times | Partner. Severity and recovery ground truth. |
| McMaster / Simon Fraser / Carleton (Waddington, Wilkinson, Millard, Barber) | | Burn-severity thresholds; Sentinel-1 and Sentinel-2 pre-fire vulnerability signals | **External competitor on pre-fire satellite signals in peat** (Canada). Wilkinson already co-authors with Andersen. |
| University College Dublin (Holohan, Hrysiewicz) | | Sentinel-1 SAR and InSAR over Irish raised bogs, including fire | Methodological partner (open InSAR processing over peat). See [satellite data](06_satellite_data.md). |
| Imperial / Hong Kong PolyU (Rein, Huang, Lin) | | Smouldering physics and moisture thresholds | Theory input for thresholds. |
| Southampton (Robroek, Dumont) | RECOUP-Moor NE/S011943/1 | Post-fire recovery at Saddleworth | Recovery ground data. |
| UHI ERI (Teleti, Andersen) | | Statistical fire-risk models for Scottish peat | In-house; can be merged. |

## 6. Gaps

1. **Pre-fire peat state is not used to predict where peat smoulders.** UK danger rating uses weather (FWI/MOFSI; De Jong et al. 2016), and the best severity model explains only 25% of dNBR variance (Naszarkowski et al. 2024). FIRE BLANKET's InSAR result exists only as a 2021 abstract (EGU21-9505).
2. **Depth of burn (peat loss) is not observable from optical data.** The recent megafire carbon estimates rely on field grids (Schoenecker et al. 2026; Baker et al. 2026). No study has tested InSAR or backscatter against measured depth of burn in temperate blanket peat. The Ballynafagh fire was too shallow to show in InSAR (`hrysiewicz2023rse`).
3. **Recovery rate from radar is unmeasured.** Optical recovery rates exist (Lees et al. 2021; Labenski et al. 2024). Whether the amplitude and timing of bog breathing return after fire, and how fast, is not known (FIRE BLANKET aim B in `marshall2021naturescot`, p. 36).
4. **No landscape-scale test of fire-driven alternative states in UK peat.** Bistability is shown in models (Mahdiyasa et al. 2023) and in one boreal experiment (Kettridge et al. 2015). Field chronosequences suggest recovery on wet bog (Andersen et al. 2024; Naszarkowski et al. 2025). A Staver/Hirota-style bimodality or potential analysis of burnt vs unburnt satellite state has not been done (none found).
5. **No early-warning or critical-slowing-down analysis before peat fires.** We found no paper applying autocorrelation, variance or DFA-type indicators to satellite time series before peat fires. The nearest are seasonally decomposed Sentinel-1 backscatter (Millard et al. 2022) and pre-fire optical anomalies (Barber et al. 2026), both in Canada. Searches for critical slowing down before fire returned only general vegetation-resilience work (Forzieri et al. 2022).
6. **Spatial synchronisation of dryness during heatwaves has not been exploited as a warning.** Ivison et al. (2025) show controls harmonise. Spatial EWS such as variance and correlation have not been tested on this (none found).
7. **Muirburn is unmonitored at scale and new licensing needs evidence.** In Scotland, muirburn licensing under the Wildlife Management and Muirburn (Scotland) Act 2024, Part 2, commenced on **15 July 2026**. Peatland is defined as more than 40 cm of peat, and burning on peatland is allowed only for restoration, wildfire-risk reduction, research or training (legislation.gov.uk, ss. 13, 20, 22). In England, from **30 September 2025** a Defra licence is needed to burn on peat deeper than 30 cm within a Less Favoured Area (gov.uk guidance, "Heather and grass burning: apply for a licence"). The earlier Heather and Grass etc. Burning (England) Regulations 2021 restricted burning on deep peat (over 40 cm) in protected sites (**unverified here**: the legislation page could not be fetched). Satellite mapping of burns on deep peat, and of their ecological effect, is patchy (Douglas et al. 2015; Lees et al. 2021; Graham et al. 2026). The evidence debate (Davies et al. 2016; Brown and Holden 2020; Ashby and Heinemeyer 2021) lacks landscape-scale, condition-stratified recovery data.
8. **Fire-size records for even well-known fires are inconsistent** (Flow Country 2019: 5,000 to 8,100 ha). There is no authoritative UK peat-fire perimeter inventory with severity (from §2.1).

## 7. Candidate research directions

### A. "Was the fire foreseeable?": pre-fire resilience indicators from InSAR and backscatter

- **Question:** do EWS indicators computed in the 1–3 years before a fire predict where peat burned and how deep? The indicators are lag-1 autocorrelation and DFA/ACF/PS scaling exponents of the forcing-removed InSAR motion and Sentinel-1 VV, plus the number of potential wells.
- **Data:**
  - InSAR: the group's ISBAS series for the Flow Country before and after May 2019, under the data terms in CLAUDE.md; the open-pipeline Sentinel-1 (2015 onwards) elsewhere.
  - Fires: Dava 2025, Langdale 2025, Marsden 2019/2025, Galloway 2025, Saddleworth and Winter Hill 2018, Ballynafagh 2019, Wicklow.
  - Ground truth: FIRE BLANKET severity classes and peat cores (EIDC), and the Dava and Langdale burn-depth grids.
- **Method:** matched case–control pixels (burnt vs unburnt, same habitat and slope); degenerate fingerprinting and potential analysis (Livina); the scaling indicator (Prettyman); ROC/AUC against a weather-only baseline (FWI, VPD).
- **Why this team:** Andersen and Large ran FIRE BLANKET. Bradley and Large own the InSAR condition metrics. Livina, Sudakow and Prettyman own the EWS tools.
- **Risks:**
  - Ignition is human and random, so predict **severity** rather than occurrence.
  - There are few fires with pre-fire InSAR.
  - InSAR loses coherence in drought, so add backscatter as a drought-robust channel.
  - Pre-fire signals may reflect static condition (stiff vs soft) rather than dynamic slowing down. Test both.

### B. Peat burn-depth and fire-scar mapping from multivariate radar change detection

- **Question:** can the EGU blind-test method be turned into an automatic, all-weather UK peat-fire and muirburn inventory that separates surface (canopy) burns from peat-consuming burns?
- **Data:** Sentinel-1 VV/VH, coherence and InSAR motion; Sentinel-2 dNBR; MODIS/VIIRS and EFFIS for validation; Dava and Langdale burn depths.
- **Method:** multivariate abrupt-shift and changepoint detection (potential analysis, tipping-point detection), fused with dNBR. Test for a post-fire step or a change in the breathing cycle where peat was consumed (cf. Liu et al. 2014).
- **Why this team:** a direct extension of `sudakow2026egu`. NPL metrology adds uncertainty quantification for national reporting.
- **Motivation:** muirburn licensing compliance (Scotland from 15 July 2026; England from 30 September 2025), the UK GHG inventory, and Peatland Code reversal risk.
- **Risks:** low-severity burns are invisible in InSAR (`hrysiewicz2023rse`); muirburn patches are small relative to ISBAS pixels; sensitivity of using open-pipeline data near APSIS IP (see CLAUDE.md).

### C. Fire as a natural experiment: recovery rate as a resilience measure

- **Question:** after wildfire and muirburn, how fast do breathing amplitude and timing, backscatter seasonality and NDVI return? Does the recovery rate depend on pre-fire condition, restoration and drought (slower recovery means lower resilience)?
- **Data:** thousands of muirburn patches (the Lees et al. 2021 approach, extended to Scotland and to radar), plus the large wildfires; Sentinel-1/2 from 2015.
- **Method:** fit exponential recovery or estimate the AR(1) relaxation rate per patch. Compare recovery rates with the indicators that do not need a perturbation (autocorrelation, variance) to test the critical-slowing-down link, after removing rainfall forcing. Link to the interview-task idea of recovery rate after droughts.
- **Why this team:** EWS theory and InSAR condition classes. It answers the muirburn debate's call for "improved characterization of ecosystem health that incorporates the response and recovery of peatlands to fire" (Davies et al. 2016, abstract).
- **Risks:** confounding by grazing and re-burning; patch size vs pixel size; Exeter competition (optical). Our differentiators are radar and InSAR.

### D. Fire–peat bistability: theory plus a landscape test

- **Question:** are burnt, degraded and intact peat alternative attractors? Does fire act as a noise-induced jump between basins whose depth depends on drainage?
- **Data:** InSAR condition metrics across the Flow Country and the Pennines; fire history; restoration maps.
- **Method:** stochastic ecohydrological model (MPeat-type, Mahdiyasa et al. 2023) with a fire jump process (Sudakow: stochastic and bifurcation modelling). Empirical potential and bimodality analysis of satellite state stratified by time since fire (Hirota et al. 2011 style), and a hysteresis test with rewetting.
- **Why this team:** Sudakow (bifurcations, permafrost-carbon analogue), Livina (potential analysis), Large (MPeat).
- **Risks:** a single landscape may not give enough independent samples; bimodality can come from environmental heterogeneity rather than bistability (cf. Nijp et al. 2019).

### E. Peat-state-aware fire danger: adding InSAR and backscatter to the UK FDRS

- **Question:** does adding radar-derived peat wetness and stiffness to FWI/VPD improve prediction of smouldering-capable conditions (organic layer below about 250% moisture)?
- **Data:** UKFDRS fuel-moisture database (Ivison et al. 2024; EIDC 2025); Sentinel-1; SMAP; Met Office FWI.
- **Method:** calibrate radar indicators against measured organic-layer moisture. Use spatial EWS (loss of spatial heterogeneity) as a heatwave warning (Ivison et al. 2025).
- **Why this team:** Andersen co-authored Ivison et al. 2025 and Teleti 2025, so this is a natural UKFDRS collaboration. NPL brings calibration and metrology.
- **Risks:** overlap with UKFDRS. Frame it as the peat layer they lack.

## 8. Papers to download

**Priority 1**

- Andersen et al. 2024, *Fire Ecology*: doi:10.1186/s42408-024-00256-0
- Schoenecker et al. 2026, *Nat. Geosci.*: doi:10.1038/s41561-026-01994-3 (UEA eprint 103126)
- Baker et al. 2026, Langdale preprint: doi:10.21203/rs.3.rs-10626235/v1
- Millard et al. 2022, *RSE*: doi:10.1016/j.rse.2022.113329 (EarthArXiv 4598)
- Lees et al. 2021, *ERC*: doi:10.1088/2515-7620/ac1a5f
- Naszarkowski et al. 2024, *STOTEN*: doi:10.1016/j.scitotenv.2024.172746
- Kettridge et al. 2015, *Sci. Rep.*: doi:10.1038/srep08063
- Andersen et al. 2021, EGU21-9505: doi:10.5194/egusphere-egu21-9505
- Mahdiyasa et al. 2023, *Ecol. Model.*: doi:10.1016/j.ecolmodel.2023.110299
- Baker et al. 2025, *ERL*: doi:10.1088/1748-9326/adafc6

**Priority 2**

- Naszarkowski et al. 2025, *Ecol. Evol.*: doi:10.1002/ece3.71791
- Labenski et al. 2024: doi:10.1016/j.indic.2024.100492
- Little et al. 2024, *Fire Ecology*: doi:10.1186/s42408-024-00248-0
- Ivison et al. 2025, *CEE*: doi:10.1038/s43247-025-02746-8
- Wilkinson et al. 2023, *NCC*: doi:10.1038/s41558-023-01657-w
- Wilkinson et al. 2020, *ERL*: doi:10.1088/1748-9326/aba7e8
- Huang & Rein 2015: doi:10.1071/wf14178
- Millin-Chalabi et al. 2013, *IJRS*: doi:10.1080/01431161.2013.860658
- Nikonovas et al. 2024: doi:10.1071/wf23205
- Davies et al. 2016, *Phil. Trans. B*: doi:10.1098/rstb.2015.0342

**Priority 3**

- Turetsky et al. 2015: doi:10.1038/ngeo2325
- Prat-Guitart et al. 2016: doi:10.1071/wf15103
- Davies et al. 2023: doi:10.1002/ece3.9912
- Shepherd et al. 2021: doi:10.1111/avsc.12608
- Brown & Holden 2020: doi:10.1111/1365-2664.13708
- Ashby & Heinemeyer 2021: doi:10.1007/s13157-021-01400-1
- Holden et al. 2015: doi:10.1002/2014wr016782
- Graham et al. 2026, *ERL*: doi:10.1088/1748-9326/ae5de3
- Memarian Sorkhabi 2024: doi:10.1016/j.geogeo.2024.100321
- Barber et al. 2026: doi:10.5194/isprs-archives-xlix-m-1-2026-11-2026
- De Jong et al. 2016: doi:10.5194/nhess-16-1217-2016
- Staver et al. 2011: doi:10.1126/science.1210465
- Hirota et al. 2011: doi:10.1126/science.1210657
- Liu et al. 2014: doi:10.1002/2014gl060533
- Abrams et al. 2026, *Rev. Geophys.*: doi:10.1029/2025rg000900
- Rao et al. 2020: doi:10.1016/j.rse.2020.111797

## 9. Links

- [Hydrology, drought and carbon](02_hydrology_drought_carbon.md): drought preconditioning of fire (2018 to 2019); water-table and peat-depth thresholds; MPeat bistability; sink-to-source tipping (Wilkinson et al. 2023).
- [Vegetation and erosion](03_vegetation_erosion.md): post-fire Sphagnum loss, Molinia/Calluna/graminoid shifts, bare peat and erosion, optical recovery rates.
- [Wildlife and land use](04_wildlife_landuse.md): grouse-moor muirburn, grazing, forestry brash as fuel (FIRE BLANKET).
- [Restoration and policy](05_restoration_policy.md): the Muirburn Act licensing (2026), the English deep-peat licence (2025), rewetting as fire mitigation (Andersen et al. 2024; EGU21-9505), Peatland Code reversal risk.
- [Satellite data](06_satellite_data.md): coherence loss in drought, Sentinel-1 continuity, open InSAR for fire sites outside the ISBAS archive, SMAP.
- [EWS methods](07_ews_methods.md): recovery rate vs autocorrelation, removing forcing (rainfall, phenology), spatial EWS in heterogeneous landscapes (Nijp et al. 2019), potential analysis for bimodality.

### Research notes

- The web-search budget ran out part-way through. After that, facts were checked by fetching known pages: legislation.gov.uk, gov.uk, Wikipedia, UKRI Gateway to Research API, EIDC, and OpenAlex for abstracts.
- Event sizes quoted from Wikipedia are second-hand (BBC and other citations) and are marked unverified.
- Not verified:
  - the Royal Assent date of the Muirburn Act;
  - the text of the Heather and Grass etc. Burning (England) Regulations 2021;
  - EFFIS 2025 year totals;
  - the Langdale Moor end date.
