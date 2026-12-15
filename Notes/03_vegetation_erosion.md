# 03 Vegetation state shifts, erosion and bare peat, and vegetation resilience from satellites

Literature research note, December 2026. Back to the [context note](00_context.md).

**Status of this note.** The web search budget ran out partway through the work, after the core vegetation-resilience, Molinia, erosion and peat-mapping searches. Several classics named in the brief (Tallis and Chambers on Pennine *Sphagnum* loss, Bragazza and Limpens on nitrogen, Dise, Kuiper, Räsänen & Virtanen, Belyea & Lancaster on bog pools, and Alderson and Shuttleworth on Peak District restoration) could not be checked. They are listed in section 8b as "to locate" rather than cited. Every DOI in the table was seen in a search result, on a publisher or repository page, or in a Crossref metadata record.

## 1. Summary

Upland peat in the UK takes a small number of recognisable vegetation states: *Sphagnum*-rich bog; dwarf-shrub (*Calluna*/*Erica*) "dry" bog and heath; graminoid-dominated bog (*Molinia caerulea*, *Eriophorum*); and bare, eroding peat with gullies and haggs. Each is sustained by plausible positive feedbacks. *Sphagnum* acidifies, waterlogs and cools its own habitat (van Breemen 1995). *Molinia* tussocks warm and dry their own microclimate (Kemble 2026). Gullies drain the peat, which lowers water tables and promotes further erosion and carbon loss (`evans2010climres`).

Practitioners often describe the *Molinia* and bare-peat states as persistent or "alternative" states. However, the evidence for genuine bistability is mostly indirect: feedback mechanisms, persistence after intervention, and model studies (Eppinga et al. 2009). Field or remote-sensing tests of hysteresis are rare.

Three developments make this theme timely for the proposal:

- **National maps of vegetation and bare peat now exist.** The England Peat Map (Natural England, May 2025) and the Sentinel-2 bare-peat time-series methods (JNCC Report 674) give national vegetation, bare-peat and gully layers that can serve as covariates or validation.
- **There is a large literature on satellite-based vegetation resilience**, using critical slowing down (CSD) or recovery rates (Verbesselt et al. 2016; `smith2022natclim`; Forzieri et al. 2022; Boulton, Lenton & Boers 2022). It has been tested for reliability (`smith2023natecolevol`; `smith2023esd`). Yet it has **not been applied specifically to peatland vegetation**: no such study was found.
- **The closest precursors are by the Exeter Global Systems Institute group (Lees, Boulton, Lenton).** They measured recovery time after drought with Sentinel-1 (Lees et al. 2021, *STOTEN*) and after heather burning with Sentinel-2 NDVI (`lees2021erc`). They did not test autocorrelation-based indicators against those recovery rates, and they did not use InSAR.

*(Our reading.)* The opening for this team is to treat vegetation state (optical and backscatter) and surface motion (InSAR) as coupled observables of one system. The work would then:

- test for multiple states across the landscape with potential analysis;
- measure recovery rates after the 2018, 2022 and 2025 droughts and after fires;
- check whether rolling-window indicators agree with those rates once weather forcing is removed.

## 2. The regime shifts in this theme

### 2.1 States and transitions

| Transition | Drivers | Time-scale | Feedback that could make it bistable | Evidence for nonlinearity / hysteresis |
| --- | --- | --- | --- | --- |
| *Sphagnum* bog to vascular-plant (graminoid or shrub) dominance | Drying (drainage, drought, warming), N deposition, burning, grazing | Years to decades | *Sphagnum* engineers acidity, waterlogging and nutrient poverty, which exclude vascular plants (van Breemen 1995). Vascular plants raise evapotranspiration and nutrient accumulation (Eppinga et al. 2009, *Plant Ecology*) | Model: adding local *Sphagnum*/vascular interactions "sharpens" boundaries and enlarges the bistable region (Eppinga et al. 2009, *Plant Ecol.*, abstract). Mesocosm: nonlinear *Sphagnum* decline at +8 °C, *Carex* increase at +4 °C, and **rising variance** in community composition and pore-water pH before the shift (Dieleman et al. 2015). Palaeo: community-level tipping point at a water-table depth of about 11.7 cm in Polish bogs (`lamentowicz2019biollett`). Drought gradient: plant–fungal tipping point at −24 cm water table, with graminoids becoming prevalent (`jassey2018gcb`) |
| *Calluna*/blanket bog to *Molinia caerulea* dominance (UK uplands, Exmoor, Dartmoor, South Pennines, Wales) | Burning, grazing changes, drainage, N deposition, drought | Decades | Tussocks warm and dry the surrounding microclimate. Larger, denser tussocks amplify the effect, favouring *Molinia* over *Sphagnum*, especially on shallow peat with a fluctuating water table (Kemble 2026, thesis abstract) | Palaeoecology: *Molinia* dominance at Drygarn Fawr (Wales) is described as unprecedented and post-industrial (Chambers et al. 2007; search snippet). On Exmoor, *Molinia* has a longer local history than often assumed (Chambers et al. 1999). Persistence: after flailing, *Molinia* cover was only weakly reduced and then "completely recovered" (Pilkington et al. 2021; search snippet). That is resilience of the degraded state, not proof of bistability |
| Vegetated bog to bare, eroding peat (gullies, haggs) | Historic air pollution, overgrazing, fire, drainage, climate | Decades to centuries to initiate. Recovery takes years once treated | Gullies lower the water table at their margins, which increases decomposition and exposes more peat to erosion (`evans2010climres`). Bare peat lacks the vegetation needed to recolonise (our reading) | Bleaklow Plateau switched from a net carbon sink (about −20 g C m⁻² yr⁻¹) to a net source (about +29 g C m⁻² yr⁻¹) through millennial-scale gullying (`evans2010climres`). Recovery needs **active** intervention: Kinder Scout revegetation is reported to cut erosion by 98% within 18 months, and water tables rise about 7 mm yr⁻¹ for up to 17 years after treatment (Moors for the Future poster, IUCN 2022; search snippet). *(Our reading.)* The need for active intervention is consistent with hysteresis |
| Open bog to shrub- or tree-covered bog (shrubification, birch/pine colonisation) | Drying, drainage of surroundings, warming, N deposition | Decades | Trees and shrubs raise interception and evapotranspiration, lowering water tables further (our reading). Shading of *Sphagnum* (unverified this session) | Québec bogs: shrub cover rose in about three-quarters of plots (mean +37%) over 35 years, attributed to drainage, warming and N deposition (Pinceloup et al. 2020). A Polish Baltic raised bog lost area mainly to forest expansion, 1985–2020 (Bagna Izbickie Landsat RSEI dataset; search snippet). Widespread drying of European peatlands in recent centuries (`swindles2019natgeo`; see [hydrology](02_hydrology_drought_carbon.md)) |
| Patterned bog (hummock–hollow, ridges, pools) losing or reorganising pattern | Hydrology, nutrient redistribution | Centuries (slow) | Scale-dependent feedback: nutrients accumulate under ridges and water ponds in hollows (Eppinga et al. 2008, 2009; Rietkerk et al. 2004) | Theory says regular patterns can signal approaching catastrophic shifts (Rietkerk et al. 2004) **or** let systems evade tipping (`rietkerk2021science`). No remote-sensing test on bogs was found |

### 2.2 Grazing and burning (brief)

Grazing and burning are mainly covered in [fire](01_fire.md) and [wildlife and land use](04_wildlife_landuse.md).

- **Grazing.** At Moor House, removing sheep for 28–44 years had little effect on species composition. The authors suggest active intervention may be needed to reverse declines (Milligan, Rose & Marrs 2016).
- **Rotational heather burning and cutting** create a mosaic of recovering patches. Sentinel-2 NDVI recovery times after management vary with burn size and severity, summer weather and altitude, and are longer after hot, dry summers (`lees2021erc`).

### 2.3 Fast vs slow, and what this means for EWS

*(Our reading.)*

- The vegetation transitions are slow: years to decades. They are forced by slow drivers (drying, N, management) and punctuated by fast shocks (drought, fire, felling, ditch blocking).
- That favours **recovery-rate** measurements after natural shocks, and space-for-time comparisons of **how many states** exist across a landscape, over waiting for a transition within a 10-year Sentinel record.
- The bare-peat and gully transition is the most "tipping-like". It has a clear positive feedback, a carbon sink-to-source switch and a demonstrated need for active restoration. However, it played out over centuries, so in the satellite era we observe mainly **recovery trajectories** after restoration.

## 3. What satellites can see

| Observable | Sensor and resolution | What it tracks | Pitfalls |
| --- | --- | --- | --- |
| Greenness and phenology (NDVI, kNDVI, EVI) | Sentinel-2 (10–20 m, 5-day nominal), Landsat (30 m, from 1984), MODIS (250–500 m, from 2000) | Shrub vs graminoid vs bare cover; post-fire and post-burn regrowth (`lees2021erc`) | Cloud cover over UK uplands. Short growing season and snow make variance-based recovery estimates unstable at high latitudes (`smith2023natecolevol`). NDVI greenness ≠ full recovery (`lees2021erc`). kNDVI does not fix saturation problems (`smith2023natecolevol`) |
| SWIR moisture via the OPTRAM trapezoid | Sentinel-2, Landsat | Surface wetness and water-table dynamics through vegetation response (Burdun et al. 2020, 2023) | The relationship with the water table often disappears once it deepens, and the depth at which this happens is site-specific. Performance drops with tree cover above 50% (Burdun et al. 2023) |
| Bare peat cover | Very high resolution aerial or drone imagery used to train Sentinel-2 regressions (10 m, annual summer composites) | Bare peat fraction per pixel, and change over 2015–2020 (Trippier et al. 2021, JNCC 674) | Anomalous climate in the training year causes overprediction; multi-year training helps. Only summer imagery works well (JNCC 674). Small patches are missed at 10 m |
| National vegetation, bare peat, gullies, grips and haggs | England Peat Map (10 m; XGBoost and semantic segmentation on EO, LiDAR and over 300,000 field points; Natural England 2025) | Static condition layers. About 37% of English peatland is heather-dominated and about 1% *Sphagnum*-dominated (NE blog) | A predictive model, not to be used as stand-alone justification for site action (NE blog). Static, so not a time series |
| Condition from long MODIS records | MODIS (Artz et al. 2019, Scotland) | Favourable vs unfavourable habitat condition | Coarse resolution. Limited by sparse ground observations (Artz et al. 2019) |
| Floristic gradients | Airborne hyperspectral (Harris, Charnock & Lucas 2015); UAV | *Sphagnum*/shrub/graminoid gradients | Campaign-based, no time series |
| Surface motion (bog breathing) | Sentinel-1 InSAR (ISBAS/APSIS), 6–12 day revisit | Peat condition. *Molinia*, burning and bare peat are associated with condition class 2 at Cairnsmore of Fleet (`bradley2025naturescot`) | See [satellite data](06_satellite_data.md). Unreliable in drought (`marshall2022rs`) |
| Backscatter | Sentinel-1 C-band VV/VH | Wetness proxy for drought-recovery time (Lees et al. 2021, *STOTEN*). Vegetation structure | C-band attenuates in the moss layer (`hrysiewicz2023rse`) |
| Optical depth, SIF | Passive microwave VOD (coarse), SIF (coarse) | Global resilience studies (Boulton et al. 2022) | Pixels of tens of km mix peat with other land cover. Splicing several instruments biases AR(1) and variance trends when aggregated by land cover (`smith2023esd`) |
| Topography and gullies | Airborne LiDAR (Environment Agency in England, partial cover in Scotland) | Gully networks, hagg height | Repeat surveys are sparse (unverified this session) |

*(Our reading.)* Two methodological lessons from the global resilience literature carry over directly:

- **Multi-instrument bias.** `smith2023esd` show that combining sensors with different noise levels biases AR(1) and variance trends when aggregated. Sentinel-1 changed from two satellites to one after Sentinel-1B failed, and back to two with Sentinel-1C; Sentinel-2 has changed in the same way. The changing revisit and noise level is the same problem.
- **Low-biomass mid-latitudes are the favourable case.** `smith2023natecolevol` find resilience estimates reliable "for wide parts of the mid-latitudes—especially with low biomass density", but problematic in boreal forest and tundra. UK blanket bog at 50–59° N, with low biomass and maritime winters with little snow, probably sits on the favourable side. Their paper does not evaluate wetlands, so this needs checking.

## 4. Key literature

| Paper (authors, year, journal) | DOI/link | Why it matters | read | OA | in library? |
| --- | --- | --- | --- | --- | --- |
| van Breemen 1995, *Trends Ecol. Evol.* 10:270–275, "How *Sphagnum* bogs down other plants" | https://doi.org/10.1016/0169-5347(95)90007-1 | Classic statement of *Sphagnum* as ecosystem engineer: the positive feedback behind the *Sphagnum* state | search snippet | copy online (d.umn.edu) | no |
| Rydin & Jeglum 2013, *The Biology of Peatlands* (2nd edn, OUP) | https://doi.org/10.1093/acprof:osobl/9780199602995.001.0001 | Standard textbook on peat vegetation, microforms and succession | Crossref metadata only | no | no |
| Belyea & Baird 2006, *Ecol. Monogr.* 76:299–322, "Beyond 'the limits to peat bog growth': cross-scale feedback in peatland development" | https://doi.org/10.1890/0012-9615(2006)076[0299:BTLTPB]2.0.CO;2 | Cross-scale feedback framework (microform to bog); basis for spatial indicators | Crossref metadata only | ? | no |
| Rietkerk, Dekker, de Ruiter & van de Koppel 2004, *Science* 305:1926–1929, "Self-organized patchiness and catastrophic shifts in ecosystems" | https://doi.org/10.1126/science.1101867 | Regular patterns as indicators of imminent catastrophic shift (the snippet covers arid systems; whether bogs are reviewed needs checking) | search snippet | copy online (math.utah.edu) | no |
| Eppinga, Rietkerk, Borren, Lapshina, Bleuten & Wassen 2008, *Ecosystems* 11:520–536, "Regular surface patterning of peatlands: confronting theory with field data" | https://doi.org/10.1007/s10021-008-9138-z | Field test of the nutrient-accumulation mechanism for maze patterns (Great Vasyugan Bog) | search snippet | ? | no |
| Eppinga, de Ruiter, Wassen & Rietkerk 2009, *Am. Nat.* 173:803–818, "Nutrients and hydrology indicate the driving mechanisms of peatland surface patterning" | https://doi.org/10.1086/598487 | Different mechanisms give similar patterns but contrasting nutrient and hydrology signatures: a caution for pattern-based inference | search snippet | ? | no |
| Eppinga, Rietkerk, Wassen & de Ruiter 2009, *Plant Ecol.* 200:53–68, "Linking habitat modification to catastrophic shifts and vegetation patterns in bogs" | https://doi.org/10.1007/s11258-007-9309-6 | Bog bistability model: *Sphagnum*–vascular interactions widen the bistable range and sharpen boundaries | search snippet (abstract summarised in results) | ? | no |
| `rietkerk2021science`, *Science* 374:eabj0359, "Evasion of tipping in complex systems through spatial pattern formation" | https://doi.org/10.1126/science.abj0359 | Counterpoint: patterns may let systems avoid tipping. Needed to frame any spatial-EWS claim for patterned bogs | full text (evidence) | ? | yes |
| Kéfi et al. 2007, *Nature* 449:213–217, "Spatial vegetation patterns and imminent desertification in Mediterranean arid ecosystems" | https://doi.org/10.1038/nature06111 | Spatial vegetation patterns as an early warning of desertification (title only read; patch-size content is our recollection, so check), a template for bare-peat patches | Crossref metadata only | ? | no (`kefi2007tpb` and `kefi2014plosone` are in library) |
| Dieleman, Branfireun, McLaughlin & Lindo 2015, *Glob. Change Biol.* 21:388–395, "Climate change drives a shift in peatland ecosystem plant community" | https://doi.org/10.1111/gcb.12643 | Experimental *Sphagnum*-to-graminoid shift with nonlinear thresholds and **rising variance**: an empirical EWS precedent in peat vegetation | abstract (Crossref) | ? | no |
| Chambers, Mauquoy & Todd 1999, *J. Appl. Ecol.* 36:719–733, "Recent rise to dominance of *Molinia caerulea* in environmentally sensitive areas" | https://doi.org/10.1046/j.1365-2664.1999.00435.x | Palaeoecological baseline for *Molinia* on Exmoor | search snippet | no | no |
| Chambers, Mauquoy, Cloutman, Daniell & Jones 2007, *Biodivers. Conserv.* 16:2821–2846, "Recent vegetation history of Drygarn Fawr ... degraded blanket mires" | https://doi.org/10.1007/s10531-007-9169-3 | *Molinia* dominance unprecedented and post-industrial (Wales): evidence of a recent regime change | search snippet | ? | no |
| Pilkington et al. 2021, *Ecol. Solut. Evid.* 2:e12113, "Diversification of *Molinia*-dominated blanket bogs using *Sphagnum* propagules" | https://doi.org/10.1002/2688-8319.12113 | South Pennines: *Molinia* recovers after flailing, and *Sphagnum* plugs establish but more slowly in dense *Molinia* and under drought. Evidence that the degraded state is resilient | search snippet | yes (Wiley/DOAJ) | no |
| Kemble 2026, PhD thesis, University of Plymouth, "Evaluating blanket mire vegetation recovery following hydrological restoration, with specific focus on the influence of *Molinia caerulea*" | https://doi.org/10.24382/p2k9-6g11 | Dartmoor (near Bodmin): *Molinia* tussock warming and drying feedback; *Sphagnum* declines after dry springs and summers; recovery within about 10 m of restoration pools over 7–10 years | abstract (repository) | yes (embargo to Feb 2026) | no |
| Milligan, Rose & Marrs 2016, *Ecol. Indic.* 68:89–101, "Winners and losers in a long-term study of vegetation change at Moor House NNR" | https://doi.org/10.1016/j.ecolind.2015.10.053 | Removing grazing alone barely changes composition over 28–44 years: slow and possibly hysteretic dynamics | abstract (repository) | yes (Liverpool repository) | no |
| Field et al. 2014, *Ecosystems* 17:864–877, "The role of nitrogen deposition in widespread plant community change across semi-natural habitats" | https://doi.org/10.1007/s10021-014-9765-5 | UK N-deposition gradient study, including bog and heath: the slow driver | Crossref metadata only | ? | no |
| Pinceloup, Poulin, Brice & Pellerin 2020, *PLoS ONE* 15:e0229146, "Vegetation changes in temperate ombrotrophic peatlands over a 35 year period" | https://doi.org/10.1371/journal.pone.0229146 | Woody encroachment of bogs (Québec) attributed to drainage, warming and N | abstract (PMC) | yes | no |
| Evans & Warburton 2007, *Geomorphology of Upland Peat: Erosion, Form and Landscape Change* (Blackwell, RGS-IBG) | ISBN 9781405115070; https://durham-repository.worktribe.com/output/1126363 | Standard work on Pennine peat erosion and gully forms | search snippet | no | no |
| `evans2010climres`, *Clim. Res.* 45:31–41, "Impact of gully erosion on carbon sequestration in blanket peatlands" | https://doi.org/10.3354/cr00887 | Gullying turns a carbon sink into a source; reversible effects dominate, so restoration can recover function | full text (evidence) | yes (int-res.com) | yes |
| Li, Holden & Irvine 2016, *Clim. Change* 134:177–191, "Prediction of blanket peat erosion across Great Britain under environmental change" | https://doi.org/10.1007/s10584-015-1532-x | Projects erosion change to 2099 (largest in the North York Moors); management can mitigate | search snippet | yes (White Rose accepted ms) | no |
| Trippier et al. 2021, JNCC Report 674, "Monitoring change in peatland condition using analysis-ready Sentinel data" | https://hub.jncc.gov.uk/assets/66e8cb57-0113-4eea-82d0-1c26b20513eb | Sentinel-2 bare-peat time series, 2015–2020, at four GB sites; climate anomalies bias predictions | read summary (report text) | yes | no |
| Natural England 2025, England Peat Map (data and user guide) | https://naturalengland.blog.gov.uk/2025/05/12/a-new-peat-map-for-england ; https://www.data.gov.uk/dataset/5a2047b0-b1a4-4f5e-b0aa-1dae85c4c2eb/england-peat-map | National 10 m layers for vegetation, bare peat, gullies, grips and haggs: covariates and validation for Bodmin, Dartmoor and the Pennines | web page read | yes (open data) | no |
| Artz et al. 2019, *Sci. Total Environ.* 660:429–442, "The potential for modelling peatland habitat condition in Scotland using long-term MODIS data" | https://doi.org/10.1016/j.scitotenv.2018.12.327 | Scottish condition modelling from EO; Hutton group (potential partner or competitor) | search snippet | ? | no |
| Harris, Charnock & Lucas 2015, *Remote Sens. Environ.* 162:99–111, "Hyperspectral remote sensing of peatland floristic gradients" | https://doi.org/10.1016/j.rse.2015.01.029 | Vegetation composition from spectra; validation route for optical state variables | Crossref metadata only | ? | no |
| Burdun et al. 2020, *Remote Sens.* 12:2936, "Satellite determination of peatland water table temporal dynamics by localizing representative pixels of a SWIR-based moisture index" | https://doi.org/10.3390/rs12182936 | OPTRAM tracks the water table (best-pixel R ≈ 0.7, Landsat) | search snippet | yes (MDPI) | no |
| Burdun et al. 2023, *Remote Sens. Environ.* 296:113736, "Hidden becomes clear: optical remote sensing of vegetation reveals water table dynamics in northern peatlands" | https://doi.org/10.1016/j.rse.2023.113736 | OPTRAM on 53 Finnish peatlands; breaks down at deep water tables and under tree cover. An optical wetness variable for EWS | search snippet | yes (CC BY) | no |
| Lees, Artz, Chandler et al. 2021, *Sci. Total Environ.* 761:143312, "Using remote sensing to assess peatland resilience by estimating soil surface moisture and drought recovery" | https://doi.org/10.1016/j.scitotenv.2020.143312 | **Closest precursor**: Sentinel-1 water-table proxy (r ≈ 0.77). Recovery time after the 2018 drought at Dartmoor, the Peak District and the Flow Country; low resilience where drainage is high | search snippet | yes (Exeter ORE) | no |
| `lees2021erc`, *Environ. Res. Commun.* 3:085003, "Using satellite data to assess management frequency and rate of regeneration on heather moorlands in England as a resilience indicator" | https://doi.org/10.1088/2515-7620/ac1a5f | Sentinel-2 dNBR and NDVI recovery time after burning or cutting at four English moors; longer recovery after hot, dry summers | full text (evidence) | yes | yes |
| Verbesselt et al. 2016, *Nat. Clim. Change* 6:1028–1031, "Remotely sensed resilience of tropical forests" | https://doi.org/10.1038/nclimate3108 | Founding paper for satellite AR(1) as a resilience proxy | Crossref metadata only | ? | no |
| `smith2022natclim`, *Nat. Clim. Change* 12:477–484, "Empirical evidence for recent global shifts in vegetation resilience" | https://doi.org/10.1038/s41558-022-01352-2 | Shows empirically that AR(1) and variance approximate recovery rates after large shocks; resilience declining at high latitudes | full text (evidence) | yes (PIK) | yes |
| Boulton, Lenton & Boers 2022, *Nat. Clim. Change* 12:271–278, "Pronounced loss of Amazon rainforest resilience since the early 2000s" | https://doi.org/10.1038/s41558-022-01287-8 | Template for VOD AR(1) trend mapping | abstract (Crossref) | ? | no |
| Forzieri, Dakos, McDowell, Ramdane & Cescatti 2022, *Nature* 608:534–539, "Emerging signals of declining forest resilience under climate change" | https://doi.org/10.1038/s41586-022-04959-9 | Global forest resilience from satellite indices, 2000–2020 | search snippet | yes (PMC) | no |
| `smith2023natecolevol`, *Nat. Ecol. Evol.*, "Reliability of vegetation resilience estimates depends on biomass density" | https://doi.org/10.1038/s41559-023-02194-7 | **Key caveat**: optical resilience estimates are unreliable in boreal, tundra and tropical forest, but reliable in low-biomass mid-latitudes. Probably the "PIK preprint" in our notes | full text (evidence) | yes (PMC) | yes |
| `smith2023esd`, *Earth Syst. Dynam.* 14:173–183, "Reliability of resilience estimation based on multi-instrument time series" | https://doi.org/10.5194/esd-14-173-2023 | Sensor splicing biases AR(1) and variance trends; directly relevant to Sentinel-1A/B/C changes | full text (evidence) | yes (Copernicus) | yes |
| Smith & Boers 2023, *Nat. Commun.* 14:498, "Global vegetation resilience linked to water availability and variability" | https://doi.org/10.1038/s41467-023-36207-7 | Resilience lower where inter-annual rainfall variability is higher; relevant to drought-prone English moors | abstract (Crossref) | yes | no |
| `bathiany2025survgeophys`, *Surv. Geophys.* 46, "Ecosystem resilience monitoring and early warning using Earth observation data: challenges and outlook" | https://doi.org/10.1007/s10712-024-09833-z | State-of-the-art review (ISSI team). Mentions peatlands only once, as an example of spatial patterning (p.284), and wetlands only as coastal-wetland studies (p.286); reviews **no** peatland resilience study: a gap | full text (evidence) | yes | yes |
| Camps-Valls et al. 2021, *Sci. Adv.* 7:eabc7447, "A unified vegetation index for quantifying the terrestrial biosphere" (kNDVI) | https://doi.org/10.1126/sciadv.abc7447 | The kNDVI definition | Crossref metadata only | yes? | no |
| Knecht, Lotcheris, Fetzer & Rocha, EGU25-18547, "Limitations of early warning signals ... to predict forest die-back events from remote sensing data" | https://meetingorganizer.copernicus.org/EGU25/EGU25-18547.html | Out-of-sample test: EWS perform poorly for abrupt die-back. Supports the recovery-rate framing | abstract | yes | no |
| Liu et al. 2026, *Geogr. Sustain.* 7:100531, "Functional vegetation metrics are more reliable for remotely sensed resilience" | https://doi.org/10.1016/j.geosus.2026.100531 | **Retracted** (journal page, checked 14 Dec 2026). Compared LAI with SIF, not CSD per se. Do not cite as support | abstract (journal page) | ? | no |
| Gallego-Sala & Prentice 2013, *Nat. Clim. Change* 3:152–155, "Blanket peat biome endangered by climate change" | https://doi.org/10.1038/nclimate1672 | Climate envelope of blanket bog: the slow driver behind vegetation shifts | Crossref metadata only | ? | no |
| `swindles2019natgeo`, *Nat. Geosci.* 12:922–928, "Widespread drying of European peatlands in recent centuries" | https://doi.org/10.1038/s41561-019-0462-z | Context for drying-driven vegetation change; shared with [hydrology](02_hydrology_drought_carbon.md) | full text (evidence) | ? | yes |
| Limpens et al. 2008, *Biogeosciences* 5:1475–1491, "Peatlands and the carbon cycle: from local processes to global implications" | https://doi.org/10.5194/bg-5-1475-2008 | Synthesis of vegetation, N and carbon feedbacks | Crossref metadata only | yes (Copernicus) | no |
| `lamentowicz2019biollett`, *Biol. Lett.* | https://doi.org/10.1098/rsbl.2019.0043 | Palaeo tipping point in bog vegetation at a water table of about 11.7 cm | full text (evidence) | yes | yes |
| `jassey2018gcb`, *Glob. Change Biol.* | https://doi.org/10.1111/gcb.13928 | Tipping point at −24 cm water table; graminoids take over | full text (evidence) | ? | yes |
| `bradley2022esurf`, *Earth Surf. Dynam.*; `bradley2025naturescot`, NatureScot RR 1308 | https://doi.org/10.5194/esurf-10-261-2022 | InSAR condition classes by plant functional type (bare, forestry, *Molinia* grasses, shrub, *Sphagnum*); at Cairnsmore, *Molinia* and bare peat associated with class 2 | full text (evidence) | yes | yes |
| `sudakov2017rs`, *Remote Sens.* 9:1072, "The geometry of large tundra lakes observed in historical maps and satellite images" | https://doi.org/10.3390/rs9101072 | Ivan's precedent for fractal pool and lake geometry from Landsat in Google Earth Engine: transferable to Flow Country pools | full text (evidence) | yes | yes |

Also seen, not prioritised:

- **van Belzen et al. (2017), tidal marshes, *Nat. Commun.*** ([PMC5472773](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5472773/), search snippet). Measured recovery was more sensitive to resilience loss than statistical indicators: a wetland analogue.
- **Lenton et al. (2022), "A resilience sensing system for the biosphere", *Phil. Trans. R. Soc. B*** ([link](https://royalsocietypublishing.org/rstb/article/377/1857/20210383/109012/A-resilience-sensing-system-for-the-biosphereA), search snippet). The review table reportedly lists UK peatland Sentinel-1/2 recovery-time studies.
- **Critical slowing down in semiarid vegetation amplified by heatwaves (*Nat. Commun.* 2026)** ([link](https://www.nature.com/articles/s41467-026-75130-5), search snippet).
- **Bagna Izbickie Baltic raised-bog RSEI dataset, Landsat 1985–2020** ([Mendeley](https://data.mendeley.com/datasets/37tbj8455m/1), search snippet). A related *Scientific Reports* 2026 article appeared in results, but its bibliographic details are unverified.
- **JNCC Report 667, comparing machine-learning methods for Sentinel-2 bare-peat mapping** ([PDF](https://data.jncc.gov.uk/data/958df51f-2e7c-4d2b-92f0-eac84c2a86af/JNCC-Report-667-FINAL-WEB.pdf), search snippet).
- **Meade (ed.), *Managing Molinia?* Proceedings of a 2015 conference, Natural England JP017** ([Conservation Evidence](https://www.conservationevidence.com/individual-study/7328), search snippet).

## 5. Who is working on this

| Group | Work | Closeness to our idea |
| --- | --- | --- |
| **Exeter Global Systems Institute** (Lenton, Boulton, Abrams; K. J. Lees, whose later papers appear in the University of Derby repository) | Peatland recovery time from Sentinel-1 (drought) and Sentinel-2 (burning) at Dartmoor, the Peak District, the Flow Country, the North York Moors and the Yorkshire Dales. Boulton and Lenton also co-wrote the Amazon and multi-instrument CSD papers | **Closest competitor and precursor.** They have peat recovery-rate methods and CSD expertise, but no InSAR and no potential analysis. A possible partner or advisory link (unverified whether the peat line is still active) |
| **PIK / TUM** (Boers, Smith, Bathiany) | Global vegetation resilience methods and reliability tests; ISSI review | Methods leaders. Have not worked on peat; could be advisory |
| **Wageningen** (Verbesselt, Scheffer, van Nes) | Satellite AR(1) resilience | Methods |
| **Utrecht** (Rietkerk, Eppinga, Bastiaansen) | Bog patterning, bistability theory, spatial EWS vs evasion | Theory partner for patterned-bog work |
| **James Hutton Institute** (Artz, Poggio, Aitkenhead, Donaldson-Selby) | Scottish peat condition from EO; GPP from MODIS at Forsinard (with Lees) | Potential partner for Scottish condition layers; overlaps with Andersen's Flow Country work |
| **Natural England / UKCEH / JNCC** | England Peat Map; peat-motion cameras and an InSAR companion study (UKCEH); Sentinel-2 bare-peat monitoring | Data providers and end users. The UKCEH InSAR and camera study is adjacent to the Nottingham work (see [satellite data](06_satellite_data.md)) |
| **Moors for the Future / Manchester / Durham** (Evans, Pilkington, Warburton) | Bare-peat revegetation, gully blocking, *Molinia* diversification, long monitoring records | Ground truth for erosion recovery trajectories; stakeholders |
| **Plymouth** (Lunt, Davidson, Kemble) | Dartmoor *Molinia* and restoration-pool recovery | Ground truth for SW England (relevant to Bodmin) |
| **Leeds** (Holden) | Peat erosion modelling (PESERA-PEAT), hydrology | Process modelling |
| **Finland / Estonia** (Burdun, Mander, Lohila) | OPTRAM optical water-table monitoring | Methods for an optical wetness state variable |
| **Poznań** (Lamentowicz) | Palaeo tipping points in Polish bogs; tree encroachment | Long-term context; possible European partner |
| **Stockholm Resilience Centre** (Rocha, Knecht) | Out-of-sample tests of satellite EWS | Methods critique |

## 6. Gaps

1. **No CSD or AR(1) vegetation-resilience study was found for peatland vegetation specifically.** Searches for kNDVI, NDVI or Sentinel-2 combined with critical slowing down on bogs returned global or forest studies only. The ISSI review (`bathiany2025survgeophys`) mentions peatlands only as an example of spatial patterning (p.284) and reviews no peatland resilience study.
2. **Peatland recovery-rate studies have not been checked against indicator-based resilience.** Lees et al. (2021 *STOTEN*) and `lees2021erc` measure recovery time directly. `smith2022natclim` showed the AR(1)/recovery-rate link globally, but nobody has tested it on peat, where seasonal water-table forcing is strong.
3. **The *Molinia* "alternative stable state" is asserted but not tested.** The evidence is mechanistic (Kemble 2026) and anecdotal persistence (Pilkington et al. 2021). No hysteresis or bimodality test was found, and no time-series remote sensing of *Molinia* dynamics either (search coverage incomplete; see status note).
4. **Bare-peat monitoring is classification, not dynamics.** JNCC 674 produces annual maps and finds that climate anomalies cause overprediction. That is the same forcing-contamination problem EWS faces (JNCC 674 summary).
5. **Vegetation and surface motion have not been combined.** InSAR condition classes already separate *Molinia* and bare peat from *Sphagnum* sites (`bradley2025naturescot`). Optical recovery studies ignore InSAR, and InSAR studies ignore optical phenology.
6. **Sensor-change bias has not been addressed for Sentinel-1/2 peat time series.** `smith2023esd` show splicing biases aggregated trends. The Sentinel-1B loss and the arrival of Sentinel-1C change the revisit and noise (mission dates: see [satellite data](06_satellite_data.md)).
7. **Spatial EWS have not been applied to bog surface patterns or bare-peat patch statistics from EO.** Theory exists (Rietkerk 2004; Eppinga 2009; `kefi2014plosone`), but no application was found. `rietkerk2021science` warns that patterns may instead indicate evasion of tipping.
8. **Where optical resilience estimates are reliable, peat has not been assessed.** `smith2023natecolevol` map where estimates are reliable but do not treat wetlands separately; UK blanket bog's position is unknown.

## 7. Candidate research directions

**D1. How many vegetation and condition states? Potential analysis across the landscape.**

- *Question:* Do moorland pixels fall into discrete states (*Sphagnum* / shrub / *Molinia* / bare) in a joint space of InSAR bog-breathing amplitude and peak timing, Sentinel-1 backscatter seasonality and Sentinel-2 phenology? Does the number of states change along gradients (drainage, N deposition, burning) or over time?
- *Data:* APSIS or open InSAR; Sentinel-1 and Sentinel-2 from 2015; England Peat Map vegetation layer and Bradley condition classes as labels.
- *Method:* Livina's potential analysis (number of wells) on pixel distributions, as a space-for-time test of bimodality; multivariate EWS (`prettyman2019chaos`); a conceptual stochastic model of water table, vegetation and motion (Sudakow).
- *Why this team:* Potential analysis is Valerie's signature tool, and Nottingham's classes provide the states.
- *Risks:* Bimodality can come from mixing land-cover types or from management boundaries rather than true bistability, so a null model is needed. Space-for-time assumes ergodicity.

**D2. Recovery rate of bog vegetation and wetness after droughts and fires, validated against indicators.**

- *Question:* After the 2018, 2022 and later droughts and after fires, how fast do NDVI or kNDVI, OPTRAM wetness, backscatter and bog breathing return? Do rolling AR(1), variance, DFA and scaling indicators, computed after removing rainfall forcing, predict those rates?
- *Data:* Sentinel-1/2; ERA5 or HadUK rainfall; MODIS/VIIRS fire; restored vs degraded sites in a BACI design.
- *Method:* `smith2022natclim`-style comparison of recovery rate with AR(1); degenerate fingerprinting with forcing removed; corrections for multi-instrument bias.
- *Why this team:* It extends Lees et al. with formal EWS and InSAR, and fits Valerie's and Joshua's indicator work.
- *Risks:* The Exeter group's prior claim; cloud gaps; InSAR unreliable in drought.

**D3. Erosion and revegetation as a hysteretic transition.**

- *Question:* Do bare-peat patches and gully margins show spatial or temporal EWS before expansion? Is there a threshold in revegetation, a point after which the water table and motion recover on their own?
- *Data:* Bare-peat time series (JNCC 674 method, England Peat Map); LiDAR gully networks; InSAR motion; Moors for the Future treatment dates and dipwell records.
- *Method:* Spatial EWS (patch-size distributions, spatial variance and autocorrelation; `kefi2014plosone`); recovery trajectories fitted to a stochastic bistable model (Sudakow); potential analysis of bare fraction over time.
- *Why this team:* Spatial and gridded EWS (Joshua), modelling (Ivan) and InSAR (Nottingham).
- *Risks:* Erosion initiation is centuries-old, so the satellite era sees only recovery. English partners would be needed beyond the existing Nottingham and UHI groups.

**D4. Pattern geometry of Flow Country pool systems as a slow state variable.**

- *Question:* Do pool area–perimeter scaling, pool-size distributions and hummock–hollow texture differ between intact, restored (forest-to-bog) and degraded bog? Do they shift after drought?
- *Data:* Sentinel-2, aerial and UAV imagery; Andersen's Flow Country sites; InSAR.
- *Method:* Ivan's fractal and lake-geometry methods (`sudakov2017rs`); spatial EWS; interpretation through Eppinga and Rietkerk's theory.
- *Why this team:* It combines Ivan's direct precedent with Roxane's sites.
- *Risks:* Pools are smaller than 10 m pixels. Patterns change slowly. `rietkerk2021science` argues patterns may mean resilience rather than fragility.

**D5. Heather management cycles as repeated natural experiments.**

- *Question:* Use thousands of small burns and cuts (dNBR-detected) as pulse perturbations to map spatial variation in recovery rate, and test whether recovery slows with drought frequency or *Molinia* cover.
- *Data:* Sentinel-2 dNBR and NDVI (as in `lees2021erc`); Sentinel-1.
- *Method:* Recovery-rate estimation on many pulses; comparison with indicators.
- *Why this team:* Many independent shocks give statistical power for EWS validation.
- *Risks:* Overlaps strongly with the Exeter work; muirburn regulation may reduce future events (see [fire](01_fire.md)).

## 8. Papers to download

### 8a. Found this session

**Priority 1**

- Lees et al. 2021, *STOTEN* 761:143312. https://doi.org/10.1016/j.scitotenv.2020.143312
- Lees et al. 2021, *ERC* 3:085003. https://doi.org/10.1088/2515-7620/ac1a5f `lees2021erc` (filed)
- Smith, Traxl & Boers 2022, *NCC*. https://doi.org/10.1038/s41558-022-01352-2 `smith2022natclim` (filed)
- Smith & Boers 2023, *Nat. Ecol. Evol.* https://doi.org/10.1038/s41559-023-02194-7 `smith2023natecolevol` (filed)
- Smith et al. 2023, *ESD* 14:173. https://doi.org/10.5194/esd-14-173-2023 `smith2023esd` (filed)
- Trippier et al. 2021, JNCC Report 674. https://hub.jncc.gov.uk/assets/66e8cb57-0113-4eea-82d0-1c26b20513eb
- Eppinga et al. 2009, *Plant Ecol.* https://doi.org/10.1007/s11258-007-9309-6
- Dieleman et al. 2015, *GCB*. https://doi.org/10.1111/gcb.12643
- Pilkington et al. 2021, *Ecol. Solut. Evid.* https://doi.org/10.1002/2688-8319.12113
- Evans & Lindsay 2010, *Clim. Res.* https://doi.org/10.3354/cr00887 `evans2010climres` (filed)

**Priority 2**

- Bathiany et al. 2024, *Surv. Geophys.* https://doi.org/10.1007/s10712-024-09833-z `bathiany2025survgeophys` (filed)
- Burdun et al. 2023, *RSE*. https://doi.org/10.1016/j.rse.2023.113736
- Kemble 2026 thesis. https://doi.org/10.24382/p2k9-6g11
- Rietkerk et al. 2004, *Science*. https://doi.org/10.1126/science.1101867
- Rietkerk et al. 2021, *Science*. https://doi.org/10.1126/science.abj0359 `rietkerk2021science` (filed)
- Eppinga et al. 2009, *Am. Nat.* https://doi.org/10.1086/598487
- van Breemen 1995, *TREE*. https://doi.org/10.1016/0169-5347(95)90007-1
- Artz et al. 2019, *STOTEN*. https://doi.org/10.1016/j.scitotenv.2018.12.327
- Verbesselt et al. 2016, *NCC*. https://doi.org/10.1038/nclimate3108
- Boulton et al. 2022, *NCC*. https://doi.org/10.1038/s41558-022-01287-8
- England Peat Map user guide (via data.gov.uk record above)

**Priority 3**

- Chambers et al. 1999. https://doi.org/10.1046/j.1365-2664.1999.00435.x
- Chambers et al. 2007. https://doi.org/10.1007/s10531-007-9169-3
- Milligan et al. 2016. https://doi.org/10.1016/j.ecolind.2015.10.053
- Field et al. 2014. https://doi.org/10.1007/s10021-014-9765-5
- Li et al. 2016. https://doi.org/10.1007/s10584-015-1532-x
- Belyea & Baird 2006. https://doi.org/10.1890/0012-9615(2006)076[0299:BTLTPB]2.0.CO;2
- Eppinga et al. 2008. https://doi.org/10.1007/s10021-008-9138-z
- Harris et al. 2015. https://doi.org/10.1016/j.rse.2015.01.029
- Burdun et al. 2020. https://doi.org/10.3390/rs12182936
- Pinceloup et al. 2020. https://doi.org/10.1371/journal.pone.0229146
- Forzieri et al. 2022. https://doi.org/10.1038/s41586-022-04959-9
- Smith & Boers 2023, *Nat. Commun.* https://doi.org/10.1038/s41467-023-36207-7
- Camps-Valls et al. 2021. https://doi.org/10.1126/sciadv.abc7447

### 8b. To locate (named in the brief or expected to exist; not found or verified this session; no DOI given)

- Tallis, and Chambers et al. 2007 (regional): Pennine *Sphagnum* loss and heather contraction under historic SO₂ and N pollution.
- Bragazza et al. (2006, *PNAS*?): N deposition and carbon loss from bogs. A guessed DOI resolved to an unrelated paper, so the reference is unverified.
- Dise and Limpens: N effects on *Sphagnum*.
- Kuiper et al.: plant functional types and drought response in peat.
- Räsänen & Virtanen: vegetation mapping resolution requirements in peatlands.
- Alderson et al. (`alderson2019stoten`, filed) and Shuttleworth et al.: Peak District restoration trajectories and stormflow.
- Belyea & Lancaster: bog-pool scaling relationships.
- Flow Country pool mapping from UAV or satellite.
- NatureScot / Peatland ACTION Scotland-wide 10 m Sentinel-2 bare-peat map (mentioned in a search summary; the source page was not pinned down, so unverified).
- Any remote-sensing study mapping *Molinia* cover change over time.
- Tree and shrub encroachment of Fennoscandian and Polish bogs from aerial or satellite time series.

## 9. Links

- [Fire](01_fire.md): fire as the fast shock; post-fire vegetation recovery; muirburn as repeated perturbations (D5).
- [Hydrology, drought and carbon](02_hydrology_drought_carbon.md): the water-table feedbacks underlying every vegetation state; drying of European peatlands; peat bistability models.
- [Wildlife and land use](04_wildlife_landuse.md): grazing (Milligan et al. 2016), grouse-moor burning, forestry on peat and tree encroachment.
- [Restoration and policy](05_restoration_policy.md): bare-peat revegetation, *Molinia* management, England Peat Map and Peatland ACTION as end users.
- [Satellite data](06_satellite_data.md): Sentinel-1/2 continuity, InSAR over vegetated peat, multi-sensor splicing.
- [EWS methods](07_ews_methods.md): recovery rate vs AR(1) (`smith2022natclim`), reliability (`smith2023natecolevol`), spatial EWS (`kefi2014plosone`), and the retracted *Geography and Sustainability* paper.
