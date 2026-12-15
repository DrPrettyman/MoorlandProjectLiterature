# 02 Hydrology, drought, carbon and peat instability

*Literature research note, December 2026. Everything found online is "check before citing" unless marked as in the library. "read: abstract" means the abstract was read on a publisher, repository or indexing page; "read: search snippet" means only search-result text was seen; "read: metadata" means only Crossref metadata (title, authors, venue) was confirmed. The web search budget ran out partway through this note, so some entries were confirmed only through their DOI metadata or the reference lists of papers already in the library.*

## 1. Summary

Water is the master variable of peat moorland. The depth of the water table sets the thickness of the aerated layer, and through it decomposition, CO2 and CH4 balance, Sphagnum function, fire risk and mechanical stability. Theory going back to Hilbert, Roulet & Moore (2000) predicts **alternative stable states**: a wet, shallow, accumulating bog and a dry, deep, decomposing one, coexisting over a range of water balances. Field and experimental work finds sharp **water-table thresholds**, for example −24 cm for ecosystem respiration (`jassey2018gcb`, in library), about 11.7 cm for plant community composition (`lamentowicz2019biollett`, in library), and 30 cm and 10 cm breakpoints in the net warming effect of drained peat (Evans et al. 2021). The **2018 European drought** is the natural experiment. It turned three of five Nordic mires from CO2 sinks into sources (Rinne et al. 2020). It dropped the Flow Country peat surface by 2–10 cm. Recovery took about 180 days in central lowland areas and an estimated 600 days at peatland edges (Marshall et al., EGU 2019, an abstract by our own collaborators). The **bog-breathing** oscillation that the InSAR pipeline measures is described by Bradley et al. (2022, in library) as "one of the key self-regulating feedback mechanisms in peatland, providing resilience". That makes its amplitude, phase and recovery after droughts natural resilience indicators. They also fit directly with EWS theory for periodically forced systems (`williamson2016esd`, in library). **Peat landslides** (bog bursts) are the most abrupt transition in the theme. Our collaborators have already shown that a high range of vertical surface motion from APSIS-InSAR marked the failure points of three Irish landslides in 2020 up to two years in advance (Islam et al. 2022). They have also produced a 20-site Scottish susceptibility report (Large et al. 2025, NatureScot RR1344). Nobody has yet applied time-dependent EWS (rising autocorrelation, variance, phase lag or recovery time) to these satellite records. That is the clearest opening for this team. The main competitor framing is "SAR-based drought recovery as resilience" (Lees et al. 2021, with Lenton and Boulton as co-authors). It uses backscatter, not InSAR, and not formal EWS.

## 2. The regime shifts in this theme

| Transition | States | Drivers | Time-scale | Reversibility / hysteresis | Evidence of nonlinearity |
| --- | --- | --- | --- | --- | --- |
| **Wet to dry bog (hydrological state)** | Shallow water table, Sphagnum, net C accumulation, versus deep water table, shrubs/graminoids, net C loss | Drought, warming, drainage, burning, grazing; reduced net water input | Slow (decades to centuries) for the state; fast (weeks to months) for the drawdown events that push it | Theory predicts hysteresis: two equilibria at intermediate water balance (Hilbert et al. 2000). Restoration by rewetting is slow, which suggests hysteresis in practice *(our reading)* | Model bistability (Hilbert et al. 2000; van der Velde et al. 2021 forest–peatland bistability). Thresholds in respiration at −24 cm (`jassey2018gcb`) and in community composition at ~11.7 cm (`lamentowicz2019biollett`). Palaeo drying away from 2,000-year baselines (Swindles et al. 2019) |
| **Carbon sink to source** | Net CO2 uptake versus net loss (annual NEE sign) | Low summer water table, heat, late growing season | Annual (flips in individual years); trend over decades | Single-year flips are reversible. Repeated flips may signal a persistent shift *(our reading)* | 3 of 5 Nordic mires became CO2 sources in 2018 (Rinne et al. 2020). Auchencorth Moss (Scotland) was a consistent sink in 2002–2012, with net losses "on several occasions since 2013" (Yeung et al., EGU 2020). WTDe breakpoints at 30 cm and 10 cm (Evans et al. 2021). Expert elicitation expects the global sink to become a source this century (Loisel et al. 2021) |
| **Loss of self-regulation (bog breathing)** | "Soft" peat with large, late (winter) swelling that tracks the water table, versus "stiff" peat with small, early (autumn) peaks | Drainage, erosion, burning, drought legacies, afforestation | Seasonal oscillation; condition changes over years | Partly reversible with restoration (`marshall2021naturescot`, in library) | Bimodal distribution of peak timing (`bradley2022esurf`, in library), consistent with two behavioural classes. Slower recovery after 2018 at margins than in pool systems (`marshall2022rs`, in library; Marshall et al. EGU 2019) |
| **Climate-envelope exit (blanket bog biome)** | Climatically suitable versus unsuitable for active blanket bog | Warming, lower summer rainfall | Decades (2050s–2080s projections) | Probably slow and, once eroding, hard to reverse *(our reading)* | Bioclimatic-envelope models (Gallego-Sala & Prentice 2013; Ferretto et al. 2019 for Scotland). Correlative, not dynamic: no feedbacks modelled |
| **Subsidence (gradual) versus abrupt collapse** | Stable or accreting surface versus long-term subsidence | Drainage, oxidation, consolidation, fire, drought | Gradual (mm–cm yr⁻¹); can step down after a drought | Largely irreversible (C lost) | 2018 drought produced a 3–3.5 cm drop in peak surface height, with limited recovery at margins (`marshall2022rs`). Long-term subsidence of an intact raised bog in Ireland (`hrysiewicz2023rse`, in library). Tropical: over 90% of 2.7 Mha subsiding, mean 2.2 cm yr⁻¹ (Hoyt et al. 2020) |
| **Peat slope failure (bog slide, bog burst)** | Intact peat mass on slope versus failed, evacuated scar | Heavy rain (often after dry spells), loading by construction, drainage, cracking | Abrupt (minutes to hours); preparation over years | Irreversible | A true threshold failure. Derrybrien 2003 (450,000 m³) "after days of dry weather" (Wikipedia, unverified). InSAR range of motion high at failure points up to two years before (Islam et al. 2022) |
| **Post-fire regime shift (link to fire)** | Moss-dominated peat recovering after fire versus shrub/tree system | Moderate water-table drop before fire | Years to decades | Self-reinforcing (more frequent fire) | Kettridge et al. 2015: drained part of a burned Alberta peatland shifted to a shrub/broadleaf system. See [fire](01_fire.md) |

**Fast vs slow.** *(Our reading.)* The fast variables are water table, surface height and surface moisture, with weekly to seasonal dynamics. The slow variables are acrotelm thickness, vegetation composition, peat hydraulic properties and bulk density. Waddington et al. (2015) and Furukawa et al. (2025) frame peatland resilience as a balance of negative (regulatory) and positive (destabilising) ecohydrological feedbacks. Furukawa et al. separate fast feedbacks (moss surface resistance, albedo, transmissivity, peat deformation, specific yield) from slow ones (vegetation change, decomposition). Surface motion (bog breathing) is one of the fast negative feedbacks. Peat deformation keeps the water table near the surface. Its weakening is therefore a candidate leading indicator of slow-variable degradation.

**How strong is the evidence for real bistability?** *(Our reading.)* It is moderate. The bistability evidence is mostly model-based (Hilbert et al. 2000; van der Velde et al. 2021). The thresholds come from gradient or palaeo analyses (TITAN, segmented regression). They show sharp responses, but they do not demonstrate hysteresis. Morris et al. (2015) find that simulated water tables *recover* from rainfall changes, while temperature changes cause lasting shifts. So rainfall-driven drawdown is usually reversible, and the irreversible component lies in the slow variables. This suggests that the right EWS target is **recovery rate after drought** and the **slow drift of the breathing response**, not a flip in the water table itself. Peat slides are the exception. They are genuine threshold failures, closer to a structural failure than to an ecological regime shift.

## 3. What satellites can see

| Sensor / variable | What it observes | Resolution / revisit | Evidence | Pitfalls |
| --- | --- | --- | --- | --- |
| **InSAR surface motion (Sentinel-1 C-band, ISBAS/APSIS)** | Bog breathing: amplitude, peak timing, multi-annual velocity. Proxy for water storage, peat "softness", subsidence and pre-failure motion | 20 m (RR1356 product) to 80 × 90 m; 6–12 day revisit (6 days lost after the Sentinel-1B failure in Dec 2021, unverified here, see [satellite data](06_satellite_data.md)) | `bradley2022esurf`, `marshall2022rs`, `marshall2021naturescot`, `bradley2025naturescot` (all in library); Alshammari et al. 2018, 2020; Islam et al. 2022 | **Phase unwrapping fails in extreme droughts**: motion exceeded ambiguity thresholds in June–August 2018 at the most dynamic Munsary sites (`marshall2022rs`). Line-of-sight only. Proprietary processing (see `InSAR/ISBAS_licensing.md`) |
| **InSAR coherence** | Change in soil moisture and surface (large moisture changes cause coherence loss); fire; pre-failure structure (non-peat) | As above | `hrysiewicz2023rse` (in library): "coherence is directly related to the change in soil moisture". Tampuu et al. 2020. Dini et al. 2026 (Achoma landslide: coherence precursors up to five years ahead, behaviour shift three months ahead) | Coherence loss during drought is itself the signal, which is a usable marker where displacement fails *(our reading)* |
| **Sentinel-1 backscatter (VV/VH)** | Surface soil moisture, which correlates with water-table depth (WTD) | 10–20 m, 6–12 days | `toca2023rs` (Forsinard; near-natural 3–4 dB annual amplitude, restored up to ~6 dB); `asmuss2019rs`; Lees et al. 2021 (mean r = 0.77 with measured WTD); `toca2022ijrs` (laboratory drought) | Vegetation and roughness effects (Bechtold et al. 2018). Räsänen et al. 2022 find C-band SAR clearly weaker than optical for WTD (R² 21.8% vs 42.4%) in Finland. Possible saturation in very wet conditions |
| **Optical SWIR moisture index (OPTRAM; Landsat, Sentinel-2)** | Vegetation and surface moisture, which correlate with WTD | 10–30 m, cloud-limited | Burdun et al. 2020 (Landsat best pixels, mean R 0.7); Burdun et al. 2023 (53 Finnish sites; poorer with >50% tree cover; better for interannual than short-term change); Räsänen et al. 2022 | Clouds over Scottish uplands; needs calibration pixels; trees degrade it |
| **L-band passive (SMOS, SMAP) and PEAT-CLSM assimilation** | Large-scale peat WTD and brightness temperature | ~36–40 km, 2–3 days | Bechtold et al. 2020 (RSE) assimilation framework (in reference lists of `toca2022ijrs`) | Far too coarse for individual moorland sites; useful as regional forcing context *(our reading)* |
| **GRACE gravimetry** | Total water storage | ~300 km | none for peat moorland | Irrelevant at moorland scale |
| **Eddy covariance (ground, for calibration)** | NEE, CH4 | Tower footprint | Auchencorth Moss (ICOS site; Helfter et al. 2015; Yeung et al. EGU 2020); Evans et al. 2021 (16 UK CO2 sites) | Few towers; Marshall et al. (2021) note that tower sites do not sample the end-member conditions seen in surface motion |
| **Satellite proxies for NEE** | GPP from optical indices; respiration from moisture and temperature | various | Lees et al. 2018 review (`10.1016/j.scitotenv.2017.09.103`, cited in library papers) | No direct satellite NEE sign; sink/source must be inferred via WTD (the route Marshall et al. 2021 propose: calibrate InSAR metrics to water level, then use emission–WTD relations) |

**Implication.** *(Our reading.)* InSAR motion and backscatter respond in opposite directions to the same drying. Motion shows the surface dropping; backscatter falls as the surface dries. The two also fail at different times. InSAR unwrapping fails at drought peaks, while backscatter is affected by vegetation in summer. A combined state estimate, plus coherence as a third channel, is the robust way to get a continuous water-storage series through droughts. This matches the interview-task conclusion in `CLAUDE.md`.

## 4. Key literature

| Paper (authors, year, journal) | DOI/link | Why it matters | read | OA | in library? |
| --- | --- | --- | --- | --- | --- |
| Hilbert, Roulet & Moore 2000, *J. Ecology* 88: 230–242, "Modelling and analysis of peatlands as dynamical systems" | 10.1046/j.1365-2745.2000.00438.x | Classic bistability model. Two equilibria (deep/dry, shallow/wet) at intermediate water balance; small precipitation shifts can flip sink/source | search snippet | ? | no (cited in `toca2022ijrs`) |
| Belyea 2009, AGU Geophys. Monogr. 184, "Nonlinear dynamics of peatlands and potential feedbacks on the climate system" | 10.1029/2008GM000829 | Review of nonlinearity and feedbacks; theoretical framing | metadata | no | no |
| Belyea & Baird 2006, *Ecol. Monogr.* 76, "Beyond 'the limits to peat bog growth': cross-scale feedback in peatland development" | DOI not confirmed (Crossref rate-limited); check | Peatlands as complex adaptive systems; cross-scale feedbacks | search snippet | ? | no |
| Morris, Baird & Belyea 2012, *Ecohydrology* 5: 256–268, "The DigiBog peatland development model 2" | 10.1002/eco.229 | Process model (DigiBog) for testing which observables show EWS | metadata | ? | no |
| Morris, Baird, Young & Swindles 2015, *GRL* 42: 10788–10797, "Untangling climate signals from autogenic changes in long-term peatland development" | 10.1002/2015GL066824 | Water tables recover from rainfall change, but temperature causes lasting shifts; feedbacks act as high- and low-pass filters. This bears on what EWS can detect | abstract | yes (White Rose) | no |
| Waddington et al. 2015, *Ecohydrology* 8: 113–127, "Hydrological feedbacks in northern peatlands" | 10.1002/eco.1493 | Standard synthesis of autogenic feedbacks and resilience; cited by Bradley 2022 | search snippet | ? | no (cited in `bradley2022esurf`) |
| Furukawa et al. 2025, *Ecohydrology* 18: e70158, "Hydrological feedbacks in northern peatlands 2: peat depth as a control on peatland resilience" | 10.1002/eco.70158 | Update of Waddington 2015: fast vs slow feedbacks; shallow peat (<~40 cm) as early indicator | abstract | ? | no |
| Mahdiyasa, Large et al. 2022, *Ecohydrology* 15: e2361, "MPeat: a fully coupled mechanical–ecohydrological model" | 10.1002/eco.2361 | Poroelastic peat model from **Nottingham (Large)**; links surface motion to water storage; basis for interpreting breathing physically | search snippet | yes (UGM copy) | no (cited in `bradley2022esurf`) |
| Mahdiyasa et al. 2024, *Earth Surf. Dynam.* 12: 929–952, "MPeat2D" | 10.5194/esurf-12-929-2024 | 2D version; could simulate slope, margins and failure | search snippet | yes | no |
| van der Velde et al. 2021, *PNAS* 118: e2101742118, "Emerging forest–peatland bistability and resilience of European peatland carbon stores" | 10.1073/pnas.2101742118 | Explicit bistability mapped across Europe; ~10% of Europe where "forests may overgrow peatlands" | abstract | yes (PMC) | no |
| Swindles et al. 2019, *Nat. Geosci.* 12: 922–928, "Widespread drying of European peatlands in recent centuries" | 10.1038/s41561-019-0462-z | 31 sites: 60% drier in 1800–2000 CE than over the previous 600 years; includes British and Irish sites | search snippet | yes (White Rose AAM) | no (cited in `toca2022ijrs`) |
| Loisel et al. 2021, *Nat. Clim. Change* 11: 70–77, "Expert assessment of future vulnerability of the global peatland carbon sink" | 10.1038/s41558-020-00944-0 | Expert elicitation: sink projected to become a source this century; motivation | search snippet | yes (White Rose) | no |
| Gallego-Sala & Prentice 2013, *Nat. Clim. Change* 3: 152–155, "Blanket peat biome endangered by climate change" | 10.1038/nclimate1672 | Blanket bog climate space shrinks markedly; motivation for UK uplands | search snippet | ? (Exeter repository) | no (cited in `bradley2022esurf`) |
| Ferretto et al. 2019, *Reg. Environ. Change* 19, "Potential carbon loss from Scottish peatlands under climate change" | 10.1007/s10113-019-01550-3 | More than half of Scottish blanket bog C "at risk" by the 2050s under envelope models | search snippet | yes (Aberdeen PDF) | no |
| Evans et al. 2021, *Nature* 593: 548–552, "Overriding water table control on managed peatland greenhouse gas emissions" | 10.1038/s41586-021-03523-1 | WTDe overrides other controls; breakpoints at 30 cm and 10 cm; UK flux network. This is the bridge from a satellite WTD proxy to carbon | search snippet | yes (NORA) | no (cited in `toca2022ijrs`) |
| Jassey et al. 2018, *GCB*, tipping point at −24 cm WTD | 10.1111/gcb.13928 | Abrupt rise in respiration below −24 cm (moving-window SEM) | full text | — | yes `jassey2018gcb` |
| Lamentowicz et al. 2019, *Biol. Lett.*, ~11.7 cm community tipping point | 10.1098/rsbl.2019.0043 | Palaeo threshold; Sphagnum functions stable through hydrological shifts | full text | — | yes `lamentowicz2019biollett` |
| Rinne et al. 2020, *Phil. Trans. R. Soc. B* 375: 20190517, "Effect of the 2018 European drought on methane and CO2 exchange of northern mire ecosystems" | 10.1098/rstb.2019.0517 | 5 mires (Degerö, Kaamanen, Lompolojänkkä, Mycklemossen, Siikaneva); 3 turned from CO2 sinks to sources; carry-over from dry 2016–17 at Mycklemossen | abstract | yes (CC BY) | no |
| Helfter et al. 2015, *Biogeosciences* 12: 1799, Auchencorth Moss NEE 2002–2013 | 10.5194/bg-12-1799-2015 | 11-year sink, variable; drought enhanced respiration and depressed GPP; winter temperature explains following summer's sink | search snippet | yes | no |
| Yeung, Helfter, Mullinger, Coyle & Nemitz, EGU 2020, "From sink to source: long-term (2002–2019) trends ... Scottish temperate peatland" | https://meetingorganizer.copernicus.org/EGU2020/EGU2020-5967.html | Sink 2002–2012, net losses on several occasions since 2013; 2018 net loss of 47.4 t CO2-C km⁻². A satellite-comparable sink-to-source record | abstract (conference) | yes | no |
| Marshall, Gilbert, Sterk, Bradley, Andersen, Parry, Sowter, Marsh & Large, EGU 2019, "Peat surface response to the 2018 European drought event. Evidence from InSAR and levelling" | https://meetingorganizer.copernicus.org/EGU2019/EGU2019-4246.pdf | **Our collaborators.** Surface fell 2–10 cm; water level 10–20 cm; recovery about 180 days (central) to 600 days (edges); explicitly about "thresholds beyond which blanket peatlands are not able to recover" | full text (abstract) | yes | no |
| Marshall et al. 2022, *Remote Sens.* 14: 336 | 10.3390/rs14020336 | Levelling vs InSAR; unwrapping failure in 2018; drought subsidence of 3–3.5 cm; slow recovery at margins | full text | — | yes `marshall2022rs` |
| Bradley et al. 2022, *Earth Surf. Dynam.* 10: 261 | 10.5194/esurf-10-261-2022 | Bog breathing as self-regulating feedback; bimodal peak timing (soft vs stiff) | full text | — | yes `bradley2022esurf` |
| Morton & Heinemeyer 2019, *Wetl. Ecol. Manage.* 27: 467–482, "Bog breathing..." | 10.1007/s11273-019-09672-5 | Blanket bog shrinkage/swelling vs WTD and heather management (Yorkshire Dales) | search snippet | yes | no (cited in `bradley2022esurf`) |
| Howie & Hebda 2018, *Hydrol. Process.* 32: 1518–1530, "Bog surface oscillation (mire breathing)..." | 10.1002/hyp.11622 | Oscillation 2–34 cm across 8 communities over 4–12 years; proposed as restoration metric | search snippet | ? | no (cited in `bradley2022esurf`) |
| Fritz et al. 2008, *Hydrol. Process.*, "Oscillating peat surface levels in a restiad peatland, New Zealand" | 10.1002/hyp.6912 | Classic breathing field study | not read | ? | no (cited in library papers) |
| Lees et al. 2021, *Sci. Total Environ.* 761: 143312, "Using remote sensing to assess peatland resilience by estimating soil surface moisture and drought recovery" | 10.1016/j.scitotenv.2020.143312 | **Closest competitor/precursor.** Sentinel-1 WTD proxy (r = 0.77) and a SAR-based hydrological resilience (drought recovery) metric; co-authors include Lenton and Boulton (Exeter) | search snippet | yes (Exeter repository) | no (cited in `toca2023rs`) |
| Toca et al. 2023, *Remote Sens.* 15: 1900 | 10.3390/rs15071900 | Sentinel-1 backscatter vs WTD at Forsinard (UHI area) | full text | — | yes `toca2023rs` |
| Burdun et al. 2020, *Remote Sens.* 12: 2936, OPTRAM for peat WTD | 10.3390/rs12182936 | Optical route to WTD, independent of SAR | search snippet | yes | no |
| Burdun et al. 2023, *Remote Sens. Environ.* 296: 113736, OPTRAM at 53 Finnish sites | 10.1016/j.rse.2023.113736 | Tree cover limits; better for interannual variability | search snippet | ? | no |
| Räsänen, Tolvanen & Kareksela 2022, *Int. J. Appl. Earth Obs. Geoinf.* 112: 102866 | 10.1016/j.jag.2022.102866 | Optical beats C-band SAR for WTD at 50 Finnish sites | abstract | yes (JYX) | no |
| Hoyt, Chaussard, Seppalainen & Harvey 2020, *Nat. Geosci.* 13: 435–440 | 10.1038/s41561-020-0575-4 | ALOS InSAR subsidence across 2.7 Mha of SE Asia, 2.2 cm yr⁻¹; template for InSAR carbon loss | abstract | ? | no (cited in `marshall2022rs`) |
| Alshammari et al. 2018, *Remote Sens.* 10: 1103; Alshammari et al. 2020, *JGR Biogeosci.* | 10.3390/rs10071103; 10.1029/2018JG004953 | First ISBAS peat condition studies, Flow Country | not read | yes / ? | no (cited in library papers) |
| Hrysiewicz et al. 2023, *Remote Sens. Environ.* | 10.1016/j.rse.2023.113516 | Coherence tracks soil-moisture change; long-term subsidence of an intact raised bog; wildfire | full text | — | yes `hrysiewicz2023rse` |
| Kettridge et al. 2015, *Sci. Rep.* 5: 8063, "Moderate drop in water table increases peatland vulnerability to post-fire regime shift" | 10.1038/srep08063 | Hydrology–fire regime shift; link to [fire](01_fire.md) | abstract | yes | no |
| Dykes & Warburton 2007, *Geomorphology* 86: 73–93, "Mass movements in peat: a formal classification scheme" | 10.1016/j.geomorph.2006.08.009 | Standard classification of bog bursts and peat slides | metadata | ? | no |
| Islam, Bradley, Sowter, Andersen, Marshall, Long, Bourke, Connolly & Large 2022, *Mires and Peat* 28: 21 | 10.19189/MaP.2021.OMB.StA.2356 | **Our collaborators.** InSAR range of vertical surface motion (RVSM) high at 3 Irish 2020 failures (incl. Shass Mountain, Meenbog), detectable up to two years ahead | abstract | yes (CC BY) | no |
| Large, Bradley, Islam, Mitchell, Dryden, Fallaize, Andersen & Marshall 2025, NatureScot Research Report 1344, "Use of satellite measures of surface motion to improve the assessment of peat landslide susceptibility" | https://www.nature.scot/doc/naturescot-research-report-1344-use-satellite-measures-surface-motion-improve-assessment-peat | **Our collaborators.** InSAR susceptibility screening at 20 Scottish sites; initial failure points above the 95th percentile of RVSM | search snippet | yes (page blocked our fetch) | no |
| Dini, Lacroix & Doin 2026, *NHESS* 26: 863 | 10.5194/nhess-26-863-2026 | Non-peat, but shows coherence and wrapped-phase precursors where displacement unwrapping fails, which is exactly the peat problem | abstract | yes | no |
| Williamson et al. 2016, *Earth Syst. Dynam.* 7: 313 | 10.5194/esd-7-313-2016 | Phase lag, amplification and harmonics as EWS under periodic forcing, applicable to bog breathing | full text | — | yes `williamson2016esd` |
| Fewster et al. 2022, *Nat. Clim. Change* | 10.1038/s41558-022-01296-7 | Climatic tipping point for permafrost peatlands; contrast case | full text | — | yes `fewster2022natclim` |

Further papers seen only in reference lists of library papers, all check before citing: Fenner & Freeman 2011 *Nat. Geosci.* "Drought-induced carbon loss in peatlands" (10.1038/ngeo1323); Wang et al. 2015 *Nat. Clim. Change* "Dual controls on carbon loss during drought in peatlands" (10.1038/nclimate2643); Harris, Roulet & Moore 2020 "Drainage reduces the resilience of a boreal peatland" (10.1088/2515-7620/ab9895); Swindles et al. 2012 GRL "Ecohydrological feedbacks confound peat-based climate reconstructions" (10.1029/2012GL051500); Bechtold et al. 2018 (Envisat backscatter vs WTD, 10.3390/rs10040536) and 2020 (SMOS/PEAT-CLSM, 10.1016/j.rse.2020.111805); Buras et al. 2020 "Quantifying impacts of the 2018 drought on European ecosystems in comparison to 2003" (10.5194/bg-17-1655-2020); Holden et al. 2011 "Water table dynamics in undisturbed, drained and restored blanket peat" (10.1016/j.jhydrol.2011.03.010); Gallego-Sala et al. 2018 "Latitudinal limits to the predicted increase of the peatland carbon sink with warming" (10.1038/s41558-018-0271-1); Glaser et al. 2004 "Surface deformations as indicators of deep ebullition fluxes" (10.1029/2003GB002069); Tampuu et al. 2020 (10.3390/rs12101566); Isoaho, ..., Räsänen 2024 *RSE*, "Multi-sensor satellite imagery reveals spatiotemporal changes in peatland water table after restoration" (DOI not confirmed).

**Policy and event sources (unverified unless stated).**
- **Global Tipping Points Report 2023** (Lenton et al., https://report-2023.global-tipping-points.org/). We fetched section 1.3.2 (biosphere) and found no mention of peat. Whether the report treats peatlands as a tipping system is **unverified**. Check the full PDF (copy at https://edepot.wur.nl/644766). The **2025 report** (https://global-tipping-points.org/) uses case studies of the Amazon, AMOC, coral reefs and mountain glaciers, not peatlands (search snippet). *(Our reading.)* The absence of peatlands as a named tipping element is itself a gap the proposal can point to.
- **UK droughts.**
  - 2018: Buras et al. 2020, and the Marshall EGU 2019 abstract ("Prolonged drought across Western Europe during the period May 2018-July August 2018 had substantial impact on UK peatland, triggering widespread drawdown of water tables, sphagnum bleaching and a series of large peatland fires").
  - 2022: Wikipedia "2022 United Kingdom drought" says the Environment Agency declared drought in 8 of 14 areas on 12 August 2022 and that July 2022 was "the driest July in England since 1935" (secondary; verify with Environment Agency and Met Office sources).
  - 2025: drought conditions in England and water scarcity in Scotland are **unverified** (no source retrieved).
- **Peat slides.**
  - Derrybrien, Co. Galway, 31 October 2003: 450,000 m³, "after days of dry weather", at a wind farm under construction. The European Court of Justice ruled against Ireland in 2008 over the missing EIA. Source: Wikipedia "2003 Derrybrien landslide", which cites Lindsay & Bragg 2004, *Wind farms and blanket peat*, University of East London; verify.
  - Meenbog, Co. Donegal, 12 or 13 November 2020: at a wind farm site under construction (planning documents at pleanala.ie, Donegal County Council press release; dates differ between sources).
  - Shass Mountain, 28 June 2020 (Islam et al. 2022 poster).
  - Shetland, 19 September 2003, and Pollatomish, Co. Mayo, 2003: **unverified** here.

## 5. Who is working on this

- **Nottingham (Large, Bradley, Islam, Mahdiyasa, Sowter, Marsh) with UHI ERI (Andersen, Marshall)**: our collaborators. They lead InSAR bog breathing, condition mapping (NatureScot RR1269, RR1355, RR1356, RR1344), peat landslide susceptibility, and the MPeat poroelastic models. Statisticians **Ian Dryden and Chris Fallaize** work on change detection with confidence measures, under a NERC Landscape Decisions grant (`marshall2021naturescot`). Marshall et al. (2021) also state: "As part of the Leverhulme Research Leadership Award, we will examine how events such as the 2018 drought event affected peatland resilience". **This is the closest internal precursor.** The proposal must build on it, not duplicate it, and should ask Large what came of it. The NERC **FireBlanket** project (Andersen) covers prior condition and fire. See [fire](01_fire.md).
- **Exeter Global Systems Institute (Lenton, Boulton) with James Hutton Institute (Artz) and RSPB (Cowie)**: Lees et al. 2021 SAR drought-recovery resilience. Lenton and Boulton are leading figures in satellite resilience/CSD methods. This is the **main external competitor** for "resilience from SAR", and also a natural partner or reviewer. Gallego-Sala (Exeter) works on climate envelopes and peatland carbon.
- **Reading (Toca and colleagues)**: Sentinel-1 backscatter WTD at Forsinard; laboratory SAR drought experiments.
- **UKCEH (Evans, Helfter, Nemitz)**: the UK flux network, Auchencorth Moss (ICOS), the WTDe–GHG synthesis. Essential for any sink-to-source validation.
- **Leeds / QUB (Morris, Baird, Swindles, Young)**: DigiBog; palaeo drying; ecohydrological feedback theory.
- **McMaster (Waddington, Moore) with Birmingham (Kettridge)**: feedback syntheses (2015, 2025), fire–hydrology regime shifts.
- **Finland (Räsänen, Luke/Oulu; Burdun, Aalto)**: optical/SAR WTD at many sites, restoration monitoring.
- **Netherlands (van der Velde, VU Amsterdam; Teuling, Dekker, Wageningen and Utrecht)**: forest–peatland bistability modelling.
- **Ireland (Hrysiewicz, Holohan, UCD; Connolly, Bourke, TCD; Long, UCD)**: InSAR coherence and subsidence on raised bogs; peat landslide geotechnics (co-authors of Islam et al. 2022).
- **KU Leuven (Bechtold)**: PEAT-CLSM, SMOS assimilation, backscatter–WTD.

*(Our reading.)* No group found applies **formal EWS** (ACF/DFA trends, potential analysis, phase-lag indicators) to InSAR peat time series, apart from the EGU 2026 work itself. Lees et al. 2021 is the nearest, but it uses recovery from a single drought.

## 6. Gaps

1. **No EWS-based resilience monitoring of peat hydrology from InSAR.** Resilience is invoked qualitatively (`bradley2022esurf`, `bradley2025naturescot`) or as a single-event recovery time (Marshall et al. EGU 2019; Lees et al. 2021), never as a trend in recovery rate or autocorrelation. Source: the literature in section 4.
2. **Recovery across successive droughts is untested.** The Sentinel-1 record now spans several droughts (2018, 2022, and probably 2025, unverified). Nobody has asked whether recovery is slowing from one drought to the next, which is the defining signature of critical slowing down. The 2018 recovery estimates (180–600 days) come from one event (Marshall et al. EGU 2019).
3. **Bog breathing has not been analysed as a periodically forced system.** Amplitude and peak timing are already used as condition metrics (`bradley2022esurf`), but not as Williamson-type phase-lag and amplification indicators relative to the hydro-climatic forcing (`williamson2016esd`). *(Our reading.)* Here the physics may invert the naive sign. Healthy "soft" peat has *larger* amplitude and *later* peaks, which a linear relaxation model would read as *lower* resilience. This needs a physically grounded transfer function, e.g. from MPeat (Mahdiyasa et al. 2022).
4. **Drought gaps in the InSAR record.** Unwrapping fails exactly when the system is most stressed (`marshall2022rs`). No published method fuses backscatter, coherence and motion to bridge the gap. Dini et al. 2026 show coherence markers carry precursors when displacement fails (non-peat).
5. **Peat landslide work is static, not dynamic.** RVSM is a susceptibility map (Islam et al. 2022; Large et al. 2025). Marshall et al. (2021) explicitly propose, but have not done, using "time series of E-W horizontal ... and vertical motion over areas known to have failed within the Sentinel 1 Era" as "early warning signs of large-scale failure" (`marshall2021naturescot`, "Locating areas of peat instability").
6. **Bistability is asserted from models but not tested in data.** Hilbert et al. 2000 and van der Velde et al. 2021 are models. Thresholds are from gradients or palaeo records without hysteresis tests. Landscape-scale bimodality in satellite metrics (e.g. bimodal peak timing, `bradley2022esurf`) has not been examined with potential analysis.
7. **No link from satellite resilience indicators to carbon sink-to-source.** The flux record shows sink-to-source flips (Rinne et al. 2020; Yeung et al. EGU 2020), and Evans et al. 2021 give the WTD–GHG relation. Nobody has tested whether satellite hydrological indicators predict flux anomalies.
8. **Peatlands are missing from Earth system models** (Loisel et al. 2021) and apparently from global tipping-point assessments (GTP 2023 biosphere section, our check; unverified). The motivation gap: blanket bog is a candidate *regional* tipping system without a monitoring framework.
9. **Climate-envelope projections lack dynamics.** Gallego-Sala & Prentice 2013 and Ferretto et al. 2019 are correlative. Satellite resilience maps could show where the envelope projections are already being felt.

## 7. Candidate research directions

**D1. Is peat recovery from drought slowing? Critical slowing down across successive droughts, 2015–2026.**
- *Question:* Across the Sentinel-1 era, is the recovery rate of surface motion and moisture after each summer drawdown declining, and where?
- *Data:* InSAR motion (ISBAS/APSIS from Nottingham, or the open pipeline), Sentinel-1 backscatter, coherence, ERA5/HadUK rainfall and PET; levelling and dipwells for validation (`marshall2022rs` datasets at EIDC).
- *Method:* Remove forcing (regress on effective rainfall); estimate the recovery rate per event and per year (lag-1 ACF, DFA exponent, Prettyman scaling indicator, fitted relaxation times). Then fit trends in these, pixel by pixel and pooled by condition class; use potential analysis for state changes.
- *Why this team:* Livina (degenerate fingerprinting, DFA), Prettyman (scaling indicator), Nottingham/UHI (data and the 2018 recovery work).
- *Risks:* Few events per pixel; unwrapping gaps in droughts; overlap with the Leverhulme project and with Lees et al. 2021. Mitigate by co-designing with Large and by using event-pooled statistics.

**D2. Bog breathing as a periodically forced oscillator: phase lag, gain and harmonics as resilience indicators.**
- *Question:* Do the phase lag and gain of the seasonal surface-motion response to hydro-climatic forcing, and the growth of higher harmonics, change before degradation, fire or failure? Which sign corresponds to lost resilience?
- *Data:* Multi-year InSAR series; forcing from ERA5 or HadUK; Bradley et al. 2022 condition classes; fire scars ([fire](01_fire.md)).
- *Method:* Williamson et al. 2016 indicators; transfer-function and system identification; a Sudakow-style stochastic poroelastic conceptual model, calibrated against MPeat, to map indicators onto recovery rate.
- *Why this team:* Sudakow (physical and stochastic modelling), Livina (time series), Nottingham (MPeat, data). The direction is novel, with little competition found.
- *Risks:* The amplitude–resilience relation may be non-monotonic (see Gap 3). Short records (about 10 annual cycles).

**D3. Early warning of peat slope failure from InSAR time series.**
- *Question:* Before known failures in the Sentinel-1 era, do motion, horizontal motion (ascending and descending), coherence or wrapped-phase markers show rising variance, autocorrelation or acceleration? Can a dynamic indicator improve on static RVSM susceptibility?
- *Data:* The Islam et al. 2022 and Large et al. 2025 sites (Shass Mountain, Meenbog, Mount Eagle, 20 Scottish sites), plus other failures since 2015; rainfall.
- *Method:* Moving-window EWS; inverse-velocity (Fukuzono-type) failure forecasting; potential analysis; coherence markers (Dini et al. 2026); a false-alarm analysis on non-failed high-RVSM slopes.
- *Why this team:* Livina's tipping-point analysis has been applied to **structural health monitoring**, and peat slope failure is a structural failure in a poroelastic material. Large and Bradley already lead the susceptibility work. There is strong stakeholder pull: wind-farm consenting, roads, NatureScot (see [restoration and policy](05_restoration_policy.md)).
- *Risks:* Few events; failures can be too fast and shallow for 6–12 day sampling; the unwrapping limit. This is high impact if successful.

**D4. Testing peat bistability in the satellite record: potential analysis of the state distribution.**
- *Question:* Are the distributions of satellite hydrological state variables (WTD proxy, peak timing, amplitude) multimodal across landscapes and over time? Do pixels switch between modes after droughts or fire, and with what hysteresis?
- *Data:* Gridded InSAR metrics at national scale (RR1356 product, where available), backscatter and OPTRAM WTD proxies, climate envelopes (Gallego-Sala, Ferretto).
- *Method:* Livina's potential analysis (number of wells, and their changes); space-for-time with controls for topography and landscape position (Bradley 2022 links states to slope and margins); compare with Hilbert-type and van der Velde-type model predictions.
- *Why this team:* Potential analysis is Livina's signature method. Sudakow brings bifurcation modelling, including the permafrost-carbon analogue.
- *Risks:* Multimodality may be caused by landscape setting rather than by dynamics (Bradley et al. 2022 say landscape setting determines the optimal endpoint).

**D5. Do satellite resilience indicators anticipate carbon sink-to-source years?**
- *Question:* At flux-tower sites, do anomalies in InSAR or backscatter recovery rate precede or predict annual NEE flips?
- *Data:* Auchencorth Moss (ICOS) and Flow Country towers (UHI), UKCEH network sites (Evans et al. 2021), Sentinel-1.
- *Method:* Cross-correlation and Granger-type tests; WTDe calibration to emissions (Marshall et al. 2021 route).
- *Why this team:* The NPL metrology angle (uncertainty in a satellite carbon proxy) and UHI towers. It ties the project to UK carbon accounting and the Peatland Code (see [restoration and policy](05_restoration_policy.md)).
- *Risks:* Few towers; footprint mismatch; NEE also depends on temperature and phenology (Helfter et al. 2015).

**D6 (methods support). Gap-free drought-time state estimation by fusing InSAR, coherence and backscatter.**
- Needed by D1–D3, given unwrapping failure in drought. It connects to the open pipeline (`InSAR/`) and to [satellite data](06_satellite_data.md) and [EWS methods](07_ews_methods.md).

## 8. Papers to download

**Priority 1**
- Lees et al. 2021, STOTEN, 10.1016/j.scitotenv.2020.143312
- Islam et al. 2022, Mires and Peat, 10.19189/MaP.2021.OMB.StA.2356
- Large et al. 2025, NatureScot RR1344 (report; nature.scot)
- Marshall et al. EGU 2019 abstract, https://meetingorganizer.copernicus.org/EGU2019/EGU2019-4246.pdf (and ask Large for the follow-up paper)
- Hilbert, Roulet & Moore 2000, 10.1046/j.1365-2745.2000.00438.x
- Waddington et al. 2015, 10.1002/eco.1493
- Furukawa et al. 2025, 10.1002/eco.70158
- Mahdiyasa et al. 2022, 10.1002/eco.2361
- Evans et al. 2021, 10.1038/s41586-021-03523-1
- Rinne et al. 2020, 10.1098/rstb.2019.0517

**Priority 2**
- van der Velde et al. 2021, 10.1073/pnas.2101742118
- Swindles et al. 2019, 10.1038/s41561-019-0462-z
- Loisel et al. 2021, 10.1038/s41558-020-00944-0
- Gallego-Sala & Prentice 2013, 10.1038/nclimate1672
- Ferretto et al. 2019, 10.1007/s10113-019-01550-3
- Morris et al. 2015 GRL, 10.1002/2015GL066824
- Mahdiyasa et al. 2024 MPeat2D, 10.5194/esurf-12-929-2024
- Dini et al. 2026, 10.5194/nhess-26-863-2026
- Helfter et al. 2015, 10.5194/bg-12-1799-2015
- Kettridge et al. 2015, 10.1038/srep08063

**Priority 3**
- Belyea 2009, 10.1029/2008GM000829
- Morris, Baird & Belyea 2012, 10.1002/eco.229
- Morton & Heinemeyer 2019, 10.1007/s11273-019-09672-5
- Howie & Hebda 2018, 10.1002/hyp.11622
- Burdun et al. 2020, 10.3390/rs12182936
- Burdun et al. 2023, 10.1016/j.rse.2023.113736
- Räsänen et al. 2022, 10.1016/j.jag.2022.102866
- Hoyt et al. 2020, 10.1038/s41561-020-0575-4
- Alshammari et al. 2018, 10.3390/rs10071103
- Alshammari et al. 2020, 10.1029/2018JG004953
- Dykes & Warburton 2007, 10.1016/j.geomorph.2006.08.009
- Harris, Roulet & Moore 2020, 10.1088/2515-7620/ab9895
- Global Tipping Points Report 2023 and 2025 (check how peatlands are treated)

## 9. Links

- [Fire](01_fire.md): drought sets fire risk, and fire causes the post-fire hydrological regime shift (Kettridge et al. 2015). The EGU 2026 blind-test fire detection is probably a hydrological signal in surface motion *(our reading)*.
- [Vegetation and erosion](03_vegetation_erosion.md): the slow variables (Sphagnum vs shrubs/graminoids, `jassey2018gcb`, `lamentowicz2019biollett`); erosion at margins.
- [Wildlife and land use](04_wildlife_landuse.md): drainage, afforestation (forest–peatland bistability), muirburn effects on breathing (Morton & Heinemeyer 2019).
- [Restoration and policy](05_restoration_policy.md): rewetting as a reversal test (hysteresis), Peatland Action monitoring, wind-farm peat stability assessment.
- [Satellite data](06_satellite_data.md): unwrapping in drought, coherence, backscatter–WTD, open InSAR pipeline.
- [EWS methods](07_ews_methods.md): periodically forced EWS (`williamson2016esd`), recovery rates, removing forcing, false alarms.
