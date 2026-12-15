# 07 EWS methods: the frontier for satellite time series of peat moorland

*Literature research note, December 2026. Written by a research agent following `_brief_for_agents.md`. Everything found online is "check before citing" until the paper itself has been read. The web-search budget ran out part-way through. Topics marked **not searched** below need a follow-up pass.*

## 1. Summary

Since 2016 a large literature has estimated "resilience" from satellite time series using critical slowing down (CSD). These studies use lag-1 autocorrelation (AR(1)) and variance, turned into a restoring rate λ, and sometimes check them against empirical recovery after big disturbances. Almost all of it uses **optical indices or passive-microwave VOD at coarse resolution (about 5 km), for forests and drylands**. The same group of authors (Boers at TUM/PIK; Lenton, Boulton and Buxton at Exeter) has also published the main reliability critiques:

- optical data fail in dense and high-latitude vegetation;
- switching between sensors biases AR(1);
- gaps and outliers distort the indicators;
- red-noise forcing gives false alarms.

A 2026 review (`abrams2026rog`) says plainly that for peatlands "InSAR applications detect subsidence associated with peat decomposition but monitor ongoing degradation rather than providing early warning of approaching thresholds" (p. 31).

We found **no published EWS or CSD analysis of SAR backscatter or InSAR surface-motion time series over peat**. The closest precursors are:

- Lees et al. 2021, *Sci. Total Environ.*: drought recovery rate from Sentinel-1 backscatter in the Flow Country, Peak District and Dartmoor;
- `lees2021erc`: recovery after burning on English heather moorland from Sentinel-2;
- landslide and tailings-dam InSAR precursor work, using inverse velocity, coherence loss and spectral methods.

*(our reading)* Five method threads line up well with the team:

- **forcing-aware** restoring-rate estimation, because peat is weather-driven;
- **periodically forced** EWS, because bog breathing is a seasonal oscillation with a measurable amplitude and phase;
- **spatial and multivariate** EWS over hundreds of thousands of pixels;
- **empirical recovery rates** after the 2018, 2022 and 2025 droughts and fires, as a check on CSD;
- **metrology** of EWS estimates under irregular, multi-sensor sampling.

The proposal must also be honest that fire is a shock, not a bifurcation. The EGU 2026 result (`sudakow2026egu`) is *detection after the event*, not early warning.

## 2. The regime shifts in this theme (methods view)

This note is about methods, so the regime shifts are classified by **what kind of transition a method can address**. Process detail is in [hydrology](02_hydrology_drought_carbon.md), [fire](01_fire.md) and [vegetation](03_vegetation_erosion.md).

| Transition type | Peat example (our reading) | Can CSD-type EWS anticipate it? | Source for the theory |
| --- | --- | --- | --- |
| B-tipping (slow drift through a fold) | Gradual drying that pushes a bog from a wet, *Sphagnum*-dominated state with high water table to a dry state dominated by shrubs or *Molinia* (bistability: `vandervelde2021pnas`, cited in `abrams2026rog`) | In principle yes, *if* forcing is slow and noise is white (`dakos2024esd` caveats) | `scheffer2009nature`, `lenton2012ptrsa`, `dakos2012plosone` |
| Shock-induced (large perturbation) | Wildfire, especially severe peat-consuming burns; muirburn; bog slide | No: an external shock has no precursor in the state variable. One can measure **recovery** afterwards instead | `abrams2026rog`, Table 1 (types of tipping); `ashwin2012ptrsa` |
| R-tipping (forcing too fast) | Rapid drainage or ditching, felling, a fast drought onset; the "compost-bomb" soil-carbon instability (Wieczorek et al. 2011) | Generally not with classical EWS; lag relationships may help | Ritchie et al. 2023; `ritchie2016chaos`; `radhakrishnan2025scirep` |
| N-tipping (noise-induced) | Extreme dry summer pushes a marginal site across a basin boundary | Limited; the probability of crossing rises with noise variance | `ashwin2012ptrsa`; Huang et al. 2024 |
| P-tipping (phase-dependent) | A drought or fire hits at the seasonal minimum of water table, when the system is nearest the basin boundary | Needs phase-resolved indicators | Alkhayuon et al. 2021; `abrams2026rog`, p. 16 |

**Time-scales.** Satellite records are short relative to peat dynamics. Sentinel-1 runs from 2014/15, Sentinel-2 from 2015 and MODIS from 2000 (`abrams2026rog`, Section 3). `abrams2026rog` give a transition timescale of about 10–100 years for peatlands, with reversibility over 100 years "No" (Table 3). *(our reading)* This favours space-for-time and spatial indicators, and recovery-rate experiments after natural shocks, over long rolling-window temporal EWS.

**Evidence for genuine bistability vs gradual change.** This is not the job of this note (see 02 and 03). For methods, the key point is from `dakos2024esd`: many indicators also respond to smooth, reversible transitions, so a rise in AR(1) is not evidence of bistability by itself.

## 3. What satellites can see (for EWS purposes)

| Variable | Sensor | EWS relevance | Known pitfalls for EWS |
| --- | --- | --- | --- |
| Surface motion ("bog breathing") | Sentinel-1 C-band InSAR (ISBAS/APSIS in the group's data) | Elastic response to water and gas content. Gives a seasonal amplitude, the timing of maximum swelling (bimodal: autumn for "stiff", degraded peat and winter for "soft", *Sphagnum* peat; `bradley2022esurf`), and a multi-annual trend | Phase decorrelation over vegetation. Unreliable during drought (`marshall2022rs`). Processing choices such as coherence threshold, temporal filtering and unwrapping can create or remove autocorrelation (our reading). Revisit changed when Sentinel-1B was lost (see [satellite data](06_satellite_data.md); unverified here) |
| InSAR coherence | Sentinel-1 | Coherence loss has been used as a landslide precursor (Tzouvaras 2021; `dini2026nhess`) | Sensitive to soil moisture and vegetation change as well as deformation |
| Backscatter σ⁰ (VV/VH) | Sentinel-1 | Surface wetness proxy. Lees et al. (2021, STOTEN) used it to infer water-table depth (r = 0.77 vs measured, per search snippet) and drought recovery rate | Orbit and incidence-angle effects. Sensor switches 1A/1B/1C can bias AR(1) (by analogy with `smith2023esd`) |
| NDVI/EVI/kNDVI, dNBR | Sentinel-2, Landsat, MODIS | Vegetation recovery after burning (`lees2021erc`); standard global CSD studies | Clouds (very bad in Scottish uplands; our reading) and snow give gaps. Optical CSD is reliable in low-biomass open landscapes but not in dense or boreal vegetation (`smith2023natecolevol`) |
| SIF, VOD, LAI | TROPOMI/GOME-2, passive microwave | Global functional resilience (Behera et al. 2026) | Coarse resolution (tens of km); no use at the moorland scale |
| Burned area and active fire | MODIS/VIIRS, Sentinel-2 | The shock date and extent, for recovery-rate experiments and for validation (the EGU blind test used MODIS-based fire products) | Small burns missed; see [fire](01_fire.md) |

## 4. Key literature

`read` codes:

- `abstract`: the abstract was read on a publisher or repository page.
- `full (sections)`: parts of the full text were read.
- `snippet`: only search results were seen.
- `ref list`: seen only in another paper's reference list (`abrams2026rog`).

### 4a. Satellite resilience and its critiques

| Paper (authors, year, journal) | DOI/link | Why it matters | read | OA | in library? |
| --- | --- | --- | --- | --- | --- |
| Verbesselt, Umlauf, Hirota, Holmgren, Van Nes, Herold, Zeileis & Scheffer 2016, *Nature Climate Change* | [10.1038/nclimate3108](https://doi.org/10.1038/nclimate3108) | The founding satellite CSD paper. Temporal autocorrelation of tropical forest greenness rises as rainfall falls towards critical levels | snippet | ? | no |
| `smith2022natclim` (Smith, Traxl & Boers 2022, *Nature Climate Change* 12, 477–484) | [10.1038/s41558-022-01352-2](https://doi.org/10.1038/s41558-022-01352-2) | Shows empirically that recovery rates from large perturbations "can be closely approximated from internal vegetation variability", which links AR(1)-derived λ to measured recovery. Global, 1992–2017. Resilience declining at higher latitudes | full text (evidence) | yes ([PIK](https://publications.pik-potsdam.de/pubman/item/item_27903)) | yes |
| `smith2023natecolevol` (Smith & Boers 2023, *Nature Ecology & Evolution* 7, 1799–1808) | [10.1038/s41559-023-02194-7](https://doi.org/10.1038/s41559-023-02194-7) (correction [10.1038/s41559-024-02410-y](https://doi.org/10.1038/s41559-024-02410-y)) | Optical CSD estimates are unreliable in dense tropical and boreal forest but reliable in low-biomass open landscapes. Recommends a rolling-mean plus harmonic deseasonalising, no gap-filling, and an agreement test between λ_AC1 and λ_Var. **This is the "PIK preprint on optical unreliability at high latitudes" mentioned in the project notes.** Does not mention peatlands | full text (evidence) | yes ([PMC10627832](https://pmc.ncbi.nlm.nih.gov/articles/PMC10627832/)) | yes |
| `smith2023esd` (Smith, Zotta, Boulton, Lenton, Dorigo & Boers 2023, *Earth System Dynamics* 14, 173–183) | [10.5194/esd-14-173-2023](https://doi.org/10.5194/esd-14-173-2023) | Switching between sensors with different noise biases AR(1) and variance, especially when averaged over many pixels. Directly relevant to Sentinel-1A/B/C | full text (evidence) | yes | yes |
| `liu2025arxiv` (Liu, Morr, Bathiany, Blaschke, Qian, Diao, Smith & Boers 2025, arXiv 2505.19034; published in *Sci. Adv.* 2026) | [arXiv:2505.19034](https://arxiv.org/abs/2505.19034) (arXiv lists a related DOI 10.1126/sciadv.aee1916) | Missing values weaken agreement between the AR(1) and variance indicators, and outliers bias AR(1) downwards, which overstates resilience. Relevant to drought-period InSAR gaps | full text (evidence) | yes | yes |
| Forzieri et al. 2022, *Nature* 608, 534–539 | [10.1038/s41586-022-04959-9](https://doi.org/10.1038/s41586-022-04959-9) | Global forest resilience from MODIS kNDVI using CSD. Reports that about 23% of forests have reached low resilience | snippet | yes ([PMC9385496](https://pmc.ncbi.nlm.nih.gov/articles/PMC9385496)) | no |
| Boulton, Lenton & Boers 2022, *Nature Climate Change* 12, 271–278 | [10.1038/s41558-022-01287-8](https://doi.org/10.1038/s41558-022-01287-8) | Amazon AR(1) from VOD (VODCA). The flagship CSD result. Shows the method is accepted in high-impact venues | snippet | ? | no |
| Lenton, Buxton, Armstrong McKay, Abrams, Boulton, Lees et al. 2022, *Phil. Trans. R. Soc. B* 377, 20210383 | [10.1098/rstb.2021.0383](https://doi.org/10.1098/rstb.2021.0383) | "Resilience sensing system". Treats slower recovery from disturbance as loss of resilience, nested from global to local scale for management. Lees (the peat author) is a co-author | snippet | yes (CC BY) | no |
| Rocha 2022, *Environmental Research Letters* 17, 065013 | [10.1088/1748-9326/ac73a8](https://doi.org/10.1088/1748-9326/ac73a8) | Up to 29% of terrestrial ecosystems show "symptoms of resilience loss" (GPP; variance, AR(1), skewness, kurtosis). Tundra and boreal are worst | snippet | yes ([arXiv](https://arxiv.org/abs/2107.03307)) | no |
| Behera, Diao, Bathiany, Boers & Dutta 2026, *Geophysical Research Letters* 53, e2025GL119875 | [10.1029/2025GL119875](https://doi.org/10.1029/2025GL119875) | SIF-based CSD recovery rates, 2000–2019. Fast recovery in boreal regions, but long-term resilience loss in the Eurasian high latitudes. Argues for functional rather than greenness indicators | abstract (PDF) | yes | no |
| Liu, Xiao, Zhang, Chen, Liu, Xu & Arani 2026, *Geography and Sustainability* 7(5), 100531 | [10.1016/j.geosus.2026.100531](https://doi.org/10.1016/j.geosus.2026.100531) | Argued that CSD resilience estimates are inconsistent and compared CSD with recovery rates (SIF vs LAI). **The journal mirror page states "This article has been retracted", and that the note was updated after "statements of disagreement from all authors".** Do not cite it as evidence. At most, mention it as a sign that the topic is contested | abstract + change history (HEP mirror) | ? | no |
| `abrams2026rog` (Abrams, Huntingford, Petrovskii, Buxton, Millman, Boulton, Parker, Ruiz Villena, Cunliffe, Clarke, Lucarini, Ghent, Cox & Lenton 2026, *Reviews of Geophysics* 64(4), e2025RG000900) | [10.1029/2025RG000900](https://doi.org/10.1029/2025RG000900) | **The most important new review.** EO-based tipping early warning for the terrestrial biosphere: spatial-temporal indicators, space-for-time, P-/R-/N-/B-tipping, and a peatland section (4.3.1, p. 31) saying InSAR is not yet used for early warning. Funded by ESA PREDICT, ARIA AdvanTip and Horizon Europe ClimTip (see Section 5) | full text (evidence) | yes ([NORA](https://nora.nerc.ac.uk/id/eprint/542743/)) | yes |
| `dakos2024esd` (Dakos, Boulton, Buxton, Abrams et al. 2024, *Earth System Dynamics* 15, 1117–1135) | [10.5194/esd-15-1117-2024](https://doi.org/10.5194/esd-15-1117-2024) | Review of 229 empirical EWS studies: about 68% "positive", but with hindsight and publication bias. Remote sensing makes up about 12% of the data. Warns about merging sensors | full text (evidence) | yes | yes |
| `huntingford2026egusphere` (Huntingford, Abrams, Ashwin, Boers, Boulton, … Williamson et al. 2026, EGUsphere preprint, under review for *ESD*) | [10.5194/egusphere-2026-5606](https://doi.org/10.5194/egusphere-2026-5606) | "Ideas for creating early warning systems in the climate sciences". Process-informed EWS combining EO, meteorological drivers and dynamical-systems theory. Open for comment until 19 Jan 2027 | full text (evidence) | yes | yes |
| Zhang, Wang, Berner, Goetz, Zhao & Liu 2024, *Nature Ecology & Evolution* 8, 2265–2276 | [10.1038/s41559-024-02551-0](https://doi.org/10.1038/s41559-024-02551-0) | Arctic-boreal resilience (NW North America). Notes that the uncertainty of AR(1) trends comes from missing data at high latitude | snippet | ? | no |
| `bathiany2025survgeophys` (Bathiany, Bastiaansen, Bastos, Blaschke, Lever, Loriani et al., *Surveys in Geophysics* 46, 265–301) | [10.1007/s10712-024-09833-z](https://doi.org/10.1007/s10712-024-09833-z) | "Ecosystem resilience monitoring and early warning using earth observation data: challenges and outlook". Methods review; read it before writing | full text (evidence) | ? | yes |

### 4b. Peat-specific precursors (closest to our idea)

| Paper | DOI/link | Why it matters | read | OA | in library? |
| --- | --- | --- | --- | --- | --- |
| Lees, Artz, Chandler, Aspinall, Boulton, Buxton, Cowie & Lenton 2021, *Science of the Total Environment* 761, 143312 | [10.1016/j.scitotenv.2020.143312](https://doi.org/10.1016/j.scitotenv.2020.143312) | **Direct precursor.** Sentinel-1 backscatter is used as a soil-surface moisture and water-table proxy. Resilience is the recovery timescale after the 2018 drought, at Dartmoor, the Peak District and the Flow Country. Lower resilience maps onto drained areas. No CSD or InSAR | snippet | yes ([Exeter ORE](https://ore.exeter.ac.uk/repository/handle/10871/123898)) | no |
| `lees2021erc` (Lees, Buxton, Boulton, Abrams & Lenton 2021, *Environmental Research Communications* 3, 085003) | [10.1088/2515-7620/ac1a5f](https://doi.org/10.1088/2515-7620/ac1a5f) | Sentinel-2 dNBR/NDVI recovery time after burning or cutting on English heather moorland as a resilience indicator. Hot, dry summers lengthen recovery | full text (evidence) | yes | yes |

### 4c. Forced, red-noise and periodically forced EWS

| Paper | DOI/link | Why it matters | read | OA | in library? |
| --- | --- | --- | --- | --- | --- |
| `morr2024prx` (Morr & Boers 2024, *Physical Review X* 14, 021037) | [10.1103/PhysRevX.14.021037](https://doi.org/10.1103/PhysRevX.14.021037) | Restoring-rate estimators valid under red (time-correlated) noise. Shows that a change in noise correlation gives spurious or masked alarms in AR(1) and variance. **Key for weather-driven peat** | full text (evidence) | yes (PRX is OA) | yes |
| Morr, Boers & Ashwin 2024, *SIAM J. Appl. Dyn. Syst.* 23(4), 2793–2806 | [10.1137/24M1669104](https://doi.org/10.1137/24M1669104) | "Internal noise interference to warnings of tipping points in generic multidimensional dynamical systems". Relevant to multivariate peat (water table, vegetation, motion) | ref list | ? | no |
| `clarke2023erl` (Clarke, Huntingford, Ritchie & Cox 2023, *Environmental Research Letters* 18, 035006) | [10.1088/1748-9326/acbc8d](https://doi.org/10.1088/1748-9326/acbc8d); [NORA 535448](https://nora.nerc.ac.uk/id/eprint/535448/) | ROSA: the ratio of the state variable's spectrum to the forcing's spectrum. Built for systems driven by time-correlated forcing, which is exactly the rainfall-to-peat case | full text (evidence) | yes | yes |
| `boers2021natclim` (Boers 2021, *Nature Climate Change* 11, 680–688) | [10.1038/s41558-021-01097-4](https://doi.org/10.1038/s41558-021-01097-4) | λ estimated from dx/dt ≈ λx + η, with a corrected restoring rate under correlated, non-stationary noise. Contested: a Matters Arising-type reply by Ditlevsen et al. ([arXiv 2312.13568](https://arxiv.org/abs/2312.13568)) | full text (evidence) | yes (PIK) | yes |
| `williamson2016esd` (Williamson, Bathiany & Lenton 2016, *Earth System Dynamics*) | `williamson2016esd` | Phase lag and amplification of the forced response, and harmonics, as EWS for periodically forced systems | full text (evidence) | yes | yes |
| `livina2013tc` (Livina et al. 2013, *The Cryosphere*) | `livina2013tc` | A tipping point in the *seasonal cycle amplitude* of Arctic sea ice. A precedent for treating the amplitude of an annual oscillation as the state variable | full text (evidence) | yes | yes |
| Alkhayuon, Tyson & Wieczorek 2021, *Proc. R. Soc. A* 477, 20210059 | [10.1098/rspa.2021.0059](https://doi.org/10.1098/rspa.2021.0059) | Phase tipping (P-tipping) in cyclic ecosystems | ref list | ? | no |
| Rodríguez-Sánchez, van Nes & Scheffer 2020, arXiv 2003.11595 | [arXiv:2003.11595](https://arxiv.org/abs/2003.11595) | EWS for loss of entrainment to a periodic forcing (a saddle-node of cycles), where plain CSD cannot be detected without a transformation | abstract | yes | no |

### 4d. Spatial and multivariate EWS

| Paper | DOI/link | Why it matters | read | OA | in library? |
| --- | --- | --- | --- | --- | --- |
| `clarke2026jpcomplex` (Clarke, Huntingford, Ritchie & Cox 2026, *J. Phys.: Complexity* 7, 025007) | [10.1088/2632-072X/ae6217](https://doi.org/10.1088/2632-072X/ae6217) | Spatial EWS stay skilful under rapid forcing *if spatial coupling is weak*. Temporal EWS need slow forcing. Gives a criterion for choosing spatial vs temporal indicators | full text (evidence) | yes | yes |
| Nijp, Temme, van Voorn, Kooistra, Hengeveld, Soons, Teuling & Wallinga 2019, *Global Change Biology* 25, 1905–1921 | [10.1111/gcb.14591](https://doi.org/10.1111/gcb.14591) | Practical framework for spatial EWS on heterogeneous real landscapes from remote sensing. Heterogeneity can make shifts more reversible | snippet | yes ([PMC6849843](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6849843/)) | no |
| `majumder2019ecology` (Majumder, Tamma, Ramaswamy & Guttal 2019, *Ecology* 100(7)) | [10.1002/ecy.2722](https://doi.org/10.1002/ecy.2722) | Estimates the *threshold* as the driver value where spatial variance and autocorrelation peak along gradients (EVI transects). A space-for-time template for degradation gradients in peat | full text (evidence) | yes (bioRxiv) | yes |
| Génin et al. 2018 (spatialwarnings R package) | [10.1111/2041-210X.13058](https://doi.org/10.1111/2041-210X.13058) | Spatial EWS toolbox (spatial variance, skewness, Moran's I, patch-size distributions) with significance tests. CRAN v3.1.2, 2026 | CRAN page only | ? | no |
| Weinans, Quax, van Nes & van de Leemput 2021, *Scientific Reports* | [10.1038/s41598-021-87839-y](https://doi.org/10.1038/s41598-021-87839-y) | Systematic comparison of multivariate resilience indicators: "not one method outperforming the others" | snippet | yes | no |
| Blaschke, Nian, Bathiany, Ben-Yami, Smith, Boulton & Boers 2023, arXiv 2310.18540 | [arXiv:2310.18540](https://arxiv.org/abs/2310.18540) | Spatial correlation from single-sensor VOD as a more robust resilience indicator than local AR(1) | abstract | yes | no |
| Bandara, Yu & Masuda 2026, arXiv 2608.06608 | [arXiv:2608.06608](https://arxiv.org/abs/2608.06608) | Baseline-referenced spatial EWS: subtracting each node's own early baseline before computing spatial variance fixes heterogeneity. Robust with 80% of nodes unobserved, which matters given InSAR pixel dropout | abstract | yes | no |
| Masuda 2026, arXiv 2608.15476 | [arXiv:2608.15476](https://arxiv.org/abs/2608.15476) | Theory: spatial variance splits into a structural heterogeneity term and a fluctuation term. Skewness, kurtosis and Moran's I have no universal warning direction on networks | abstract | yes | no |
| `prettyman2019chaos`, `kwasniok2018chaos` (Prettyman et al. 2019, *Chaos*; Kwasniok 2018, *Chaos*) | `prettyman2019chaos`, `kwasniok2018chaos` | EOF dimension reduction and the gridded power-spectrum indicator; POP analysis for spatially extended systems | full text (evidence) | | yes |

### 4e. Machine-learning EWS, R-tipping, forecasting skill

| Paper | DOI/link | Why it matters | read | OA | in library? |
| --- | --- | --- | --- | --- | --- |
| Bury, Sujith, Pavithran, Scheffer, Lenton, Anand & Bauch 2021, *PNAS* 118, e2106140118 | [10.1073/pnas.2106140118](https://doi.org/10.1073/pnas.2106140118) | CNN-LSTM trained on generic bifurcation normal forms. Gives an EWS and the bifurcation type | snippet | yes (PMC8488604) | no |
| Dablander & Bury 2022, *PNAS* 119, e2207720119 | [10.1073/pnas.2207720119](https://doi.org/10.1073/pnas.2207720119) | Caveat: the classifier flagged stationary AR(1) series unless they were detrended exactly as in training. "Preprocessing matters" | abstract (letter) | yes (PMC9477405) | no |
| Deb, Sidheekh, Clements, Krishnan & Dutta 2022, *R. Soc. Open Sci.* 9, 211475 | [10.1098/rsos.211475](https://doi.org/10.1098/rsos.211475) | EWSNet, which also tries to tell catastrophic from non-catastrophic transitions | abstract | yes | no |
| Dylewsky, Lenton, Scheffer, Bury, Fletcher, Anand & Bauch 2023, *J. R. Soc. Interface* 20, 20220562 | [10.1098/rsif.2022.0562](https://doi.org/10.1098/rsif.2022.0562) | Deep learning trained on 2D Ising-lattice phase transitions, for *spatial* EWS. (The research brief said *PNAS*; the search shows *JRSI*) | snippet | yes (PMC10072946) | no |
| Ma, Zeng, Zhang & Bury 2024, arXiv 2410.09707 | [arXiv:2410.09707](https://arxiv.org/abs/2410.09707) | Surrogate-data machine learning (SDML) trained on surrogates of a system's own past transitions. **First author is Ma, not Zeng** (correct the project notes) | abstract | yes | no |
| Huang, Bathiany, Ashwin & Boers 2024, *Nature Machine Intelligence* 6, 1556–1565 | [10.1038/s42256-024-00937-0](https://doi.org/10.1038/s42256-024-00937-0) | Deep learning predicts rate- and noise-induced tipping, where CSD fails | abstract (arXiv 2409.07590) | yes (arXiv) | no |
| Du Plessis, Volodina, Boulton, Fadera, Kachhara, Lenton, Ritchie & Ashwin 2026, arXiv 2610.01677 | [arXiv:2610.01677](https://arxiv.org/abs/2610.01677) | Turning trend-based EWS into **verifiable forecasts** with finite prediction windows, explicit costs of false alarms and missed warnings, and stated extrapolation assumptions. A natural bridge to metrology | abstract | yes | no |
| Ritchie, Alkhayuon, Cox & Wieczorek 2023, *Earth System Dynamics* 14, 669–683 | [10.5194/esd-14-669-2023](https://doi.org/10.5194/esd-14-669-2023) | R-tipping review: criteria for when it can occur (threshold or basin instability) rather than EWS | abstract | yes | no |
| Wieczorek, Ashwin, Luke & Cox 2011, *Proc. R. Soc. A* 467, 1243–1269 | [10.1098/rspa.2010.0485](https://doi.org/10.1098/rspa.2010.0485) | "Compost-bomb" instability: a rate-induced soil-carbon and heat instability. The R-tipping mechanism nearest to peat | ref list | ? | no |
| `radhakrishnan2025scirep`, `ritchie2016chaos`, `ashwin2012ptrsa` (Radhakrishnan et al. 2025, *Sci. Rep.*; Ritchie & Sieber 2016, *Chaos*; Ashwin et al. 2012, *PTRSA*) | `radhakrishnan2025scirep`, `ritchie2016chaos`, `ashwin2012ptrsa` | Fast parameter change makes EWS late. Indicators for R-tipping. B/N/R taxonomy | full text (evidence) | | yes |

### 4f. InSAR precursors to failure (relevant to peat slides)

| Paper | DOI/link | Why it matters | read | OA | in library? |
| --- | --- | --- | --- | --- | --- |
| Carlà et al. 2019, *Scientific Reports* (title in search: "Perspectives on the prediction of catastrophic slope failures from satellite InSAR"; full author list not captured) | [10.1038/s41598-019-50792-y](https://doi.org/10.1038/s41598-019-50792-y) | Sentinel-1 SqueeSAR stacks searched for precursory acceleration before catastrophic failures (e.g. Xinmo). Inverse-velocity (Fukuzono-type) forecasting. Noise and smoothing are critical | snippet | yes (UniFi repository) | no |
| `dini2026nhess` (Dini, Lacroix & Doin 2026, *Nat. Hazards Earth Syst. Sci.* 26, 863–879) | [10.5194/nhess-26-863-2026](https://doi.org/10.5194/nhess-26-863-2026) | Achoma landslide: Sentinel-1 **coherence** and wrapped phase show precursors years ahead and a regime shift about 2 months before failure. Displacement series underestimate motion because unwrapping fails | full text (evidence) | yes | yes |
| Tzouvaras 2021, *Sensors* 21, 6799 | [10.3390/s21206799](https://doi.org/10.3390/s21206799) | Statistical tests on Sentinel-1 coherence time series before a landslide in Cyprus. A single case | abstract | yes | no |
| Das, Priyadarshana & Grebby 2023, arXiv 2302.00781 | [arXiv:2302.00781](https://arxiv.org/abs/2302.00781) | **Spectral analysis of serially correlated InSAR displacement** gives risk periods at least 5 months before the Brumadinho collapse. Conceptually close to CSD and the power-spectrum indicator. Grebby is possibly at Nottingham (**unverified**: a potential in-house partner) | abstract | yes | no |

### 4g. Tools for estimation and change detection

| Tool / paper | DOI/link | Why it matters | read | OA | in library? |
| --- | --- | --- | --- | --- | --- |
| Bury 2023, ewstools, *JOSS* 8(82), 5038 | [10.21105/joss.05038](https://doi.org/10.21105/joss.05038) | Python package: CSD indicators, DFA, spectral metrics, deep-learning classifiers | GitHub README | yes | no |
| Rydin Gorjão & Meirinhos, kramersmoyal, *JOSS* | [10.21105/joss.01693](https://doi.org/10.21105/joss.01693) | Kramers–Moyal (drift and diffusion) estimation in any dimension by kernel methods. A route to Langevin and potential analysis at pixel level | GitHub README | yes | no |
| Rinn, Lind (Bastine), Langevin R package | [10.32614/CRAN.package.Langevin](https://doi.org/10.32614/CRAN.package.Langevin) | 1D/2D drift and diffusion estimation from time series (the "Langevin approach") | CRAN page | yes | no |
| Verbesselt, Hyndman, Newnham & Culvenor 2010, *Remote Sensing of Environment* 114, 106–115 (BFAST) | [10.1016/j.rse.2009.08.014](https://doi.org/10.1016/j.rse.2009.08.014) | Breaks in trend and season in satellite series. BFAST Lite handles missing data without interpolation. For dating shocks before measuring recovery | ref list + CRAN | ? | no |
| `perreault2000jhydrol`, `livina2010cp`, `livina2012physa` (Perreault et al. 2000, Bayesian change points; Livina et al., potential analysis) | `perreault2000jhydrol`, `livina2010cp`, `livina2012physa` | Team's own change-point and potential-analysis methods | full text (evidence) | | yes |

**Not searched (budget exhausted), to follow up:**

- Gaussian-process or state-space (Kalman) EWS for irregularly sampled data.
- Ditlevsen & Ditlevsen 2023 (AMOC, *Nature Communications*).
- Bathiany et al. 2020 / Terpstra et al. 2025 on abrupt-shift ("edge") detection in model output.
- Weinans et al. 2019 (direction of lowest resilience).
- Rinn et al. 2016 and Kramers–Moyal papers on high-dimensional gridded data.
- Any paper on the metrology or uncertainty budget of EWS.
- Seasonal-cycle EWS applied to land-surface phenology.

None of these is listed in the tables because none was found in a search.

## 5. Who is working on this

- **Exeter Global Systems Institute (Lenton, Boulton, Buxton, Abrams; formerly Lees).**
  - Satellite resilience sensing, including the only peatland resilience-from-satellite papers we found (Lees et al. 2021, *Sci. Total Environ.*, and `lees2021erc`).
  - Funding named in the acknowledgements of `abrams2026rog` (p. 39):
    - ESA **PREDICT** project (ESA Contract 4000146344/24/I-LR), for all authors;
    - UK **ARIA** grant SCOP-PR01-P003, "Advancing Tipping Point Early Warning (AdvanTip)" (Lenton, Cox, Lucarini, Huntingford, Boulton);
    - Horizon Europe **ClimTip** (grant 101137601).
  - **Closest competitor and the most natural partner** *(our reading)*. They have Sentinel-1 peat drought-recovery work but no InSAR and no forced or periodic EWS. ARIA's wider programme was not verified (the website fetch failed): **unverified**.
- **UKCEH / Exeter mathematics (Huntingford, Clarke, Cox, Ritchie, Ashwin).** ROSA, spatial vs temporal skill criteria, R-tipping, the compost bomb, and forecast skill (Du Plessis et al. 2026). Strong on theory. Potential collaborators on forced EWS.
- **Leicester / NCEO (Parker, Ruiz Villena, Ghent).** Co-authors of `abrams2026rog` with NCEO grants NE/Y006216/1 and NE/W004895/1, from the same acknowledgements. EO data side.
- **TUM / PIK (Boers group: Smith, Morr, Bathiany, Blaschke, T. Liu).** Reliability of satellite CSD, red-noise restoring rates, ML for R-tipping. Optical and VOD, global. No SAR or peat seen. A potential methods partner. They define the reliability tests reviewers will expect us to pass.
- **Wageningen (Scheffer, van Nes, van de Leemput, Verbesselt; Nijp at Utrecht/KWR).** Satellite CSD origins, multivariate indicators, spatial EWS framework. `vandervelde2021pnas` (forest–peatland bistability, cited in `abrams2026rog`).
- **Spatial EWS: Kéfi and Génin (spatialwarnings authors; affiliation not checked); Guttal and Majumder (IISc).** The spatialwarnings toolbox.
- **ML EWS: Bury (McGill), Bauch and Dutta (EWSNet); affiliations of Bauch and Dutta not checked.**
- **Landslide InSAR forecasting: Florence (Carlà, Intrieri; UniFi repository); Dini, Lacroix and Doin (coherence precursors); Grebby and Das (spectral InSAR precursors).** Grebby is possibly at Nottingham: unverified, check.
- **The team itself.** Livina (degenerate fingerprinting, potential analysis, NPL metrology) and Prettyman (scaling and power-spectrum indicators, gridded EWS) are the only group we found applying EWS to InSAR over peat (`sudakow2026egu`).

## 6. Gaps

1. **No EWS or CSD on SAR or InSAR time series over peat**, and almost none on any land-surface SAR series. Our searches for CSD with Sentinel-1 backscatter or InSAR found nothing. `abrams2026rog` (p. 31) state that InSAR "monitor[s] ongoing degradation rather than providing early warning of approaching thresholds".
2. **Satellite resilience work is optical or VOD, coarse (about 5 km) and global, and never peat-specific.** `smith2023natecolevol` find CSD reliable mainly in low-biomass open landscapes, a class that includes moorland *(our reading)*, but they do not test peatland or radar.
3. **No forcing-aware EWS for weather-driven peat.** Red-noise forcing gives spurious or masked AR(1) and variance alarms (`morr2024prx`). ROSA (`clarke2023erl`) and corrected restoring rates (`boers2021natclim`) exist but have not been applied to peat with rainfall or evapotranspiration as the forcing.
4. **Periodic-forcing EWS have not been connected to seasonal land-surface signals.** `williamson2016esd` and the seasonal-amplitude sea-ice tipping point (`livina2013tc`) give the theory. `abrams2026rog` (pp. 16–17) call for phase-resolved indicators. Bog breathing already has a measured amplitude and timing of peak swelling (`bradley2022esurf`) but nobody has treated them as EWS *(our reading; not exhaustively searched)*.
5. **CSD has not been validated against empirical recovery on peat.** `smith2022natclim` did this globally for vegetation. Lees et al. 2021 (*Sci. Total Environ.*) measured only drought recovery on peat. The 2018 drought was excluded from the InSAR analysis of `bradley2022esurf` (p.265), and InSAR is unreliable in drought (`marshall2022rs`).
6. **Sensor switching, irregular sampling and gaps.** Multi-instrument switching biases AR(1) (`smith2023esd`). Gaps and outliers distort it (`liu2025arxiv`, published in *Sci. Adv.* 2026). Sentinel-1A/B/C changes the revisit, and drought gaps are not handled in any peat EWS (our reading).
7. **Detection versus anticipation, and forecast skill.** The EWS literature suffers from hindsight and publication bias (`dakos2024esd`). There is a call for verifiable forecasts with error costs (Du Plessis et al. 2026). The EGU result is detection after a shock (`sudakow2026egu`).
8. **Uncertainty and metrology of EWS.** No standard uncertainty budget exists for an EWS estimate covering processing chain, sampling and sensor noise. The retraction of the Liu et al. 2026 critique (*Geography and Sustainability*) and the dispute over `boers2021natclim` show how contested the estimates are *(our reading; not searched systematically)*.

## 7. Candidate research directions

**D1. Forcing-aware peat resilience: separating the weather from the peat.**

- *Question:* after removing rainfall and evapotranspiration forcing, does the restoring rate λ of surface motion or backscatter differ between degraded, restored and near-natural peat, and does it change over time?
- *Data:* Sentinel-1 InSAR (group's APSIS data or the open pipeline), Sentinel-1 σ⁰, gridded rainfall and potential evapotranspiration (see [hydrology](02_hydrology_drought_carbon.md)).
- *Method:* a linear forced Langevin model, dx/dt = −λx + βF(t) + η, with red-noise η. `morr2024prx` estimators, ROSA spectra ratio (`clarke2023erl`), and the team's DFA and power-spectrum scaling indicators, compared with naive AR(1).
- *Why this team:* Livina (fingerprinting, potential analysis), Prettyman (spectral scaling indicator), Sudakow (stochastic modelling).
- *Risks:* forcing products are coarse relative to 20 m pixels; λ may be dominated by processing artefacts (link to D4).

**D2. Bog breathing as a periodically forced oscillator: amplitude, phase lag and harmonics as resilience indicators.**

- *Question:* do the seasonal amplitude, the phase lag behind the hydrological forcing and the harmonic content (`williamson2016esd`) separate "soft" from "stiff" peat? Do they shift before or after fire, drainage or restoration? Is there P-tipping vulnerability at the seasonal water-table minimum?
- *Data:* InSAR seasonal cycles (`bradley2022esurf` already maps timing and amplitude), backscatter, rainfall.
- *Method:* harmonic regression in rolling windows, transfer-function gain and phase, Floquet-style linearisation, and seasonal-amplitude tipping analysis as in `livina2013tc`.
- *Why this team:* Livina's sea-ice seasonal-cycle tipping precedent; Sudakow's sea-ice background; Bradley and Large own the bog-breathing metrics.
- *Risks:* the phase signal may reflect vegetation and soil-moisture phase bias in C-band InSAR rather than peat mechanics (see [satellite data](06_satellite_data.md)).

**D3. Spatial and multivariate EWS over hundreds of thousands of pixels, plus space-for-time.**

- *Question:* can EOF/POP projections and baseline-referenced spatial variance or correlation along degradation and drainage gradients locate thresholds (`majumder2019ecology`) where time series are too short?
- *Data:* the existing ~400 km² InSAR grid plus Bodmin and other sites; GIS layers of drainage, burning and restoration.
- *Method:*
  - `prettyman2019chaos` EOF projection and the gridded power-spectrum indicator;
  - `kwasniok2018chaos` POP analysis;
  - Bandara et al. 2026 baseline-referencing (it copes with unobserved pixels);
  - spatialwarnings indicators;
  - the coupling criterion of `clarke2026jpcomplex`, to decide between spatial and temporal indicators;
  - Nijp et al. 2019 framework for heterogeneous landscapes.
- *Why this team:* Prettyman's gridded EWS; the EGU work's "multivariate data flows".
- *Risks:* the space-for-time equivalence may fail because sites differ in topography and history (`abrams2026rog`, Section 2.2.3).

**D4. Metrology of EWS from radar: an uncertainty budget and a validated open chain.**

- *Question:* how much of a measured AR(1), λ or scaling exponent comes from processing choices (coherence threshold, temporal filtering, ISBAS-style relaxation), sampling (6/12-day revisit, drought gaps) and sensor switches (S1A/B/C)?
- *Data:* the open InSAR pipeline validated against ISBAS, synthetic injected signals with known λ, and surrogates.
- *Method:* Monte Carlo through the processing chain, the agreement tests of `smith2023natecolevol` (λ_AC1 vs λ_Var), `liu2025arxiv` gap/outlier corrections, surrogate significance, and forecast skill scoring (Du Plessis et al. 2026).
- *Why this team:* NPL metrology (Livina), plus the InSAR pipeline aim.
- *Risks:* IP sensitivity around APSIS (see `InSAR/ISBAS_licensing.md`); SLC data volume.

**D5. Natural experiments in recovery: droughts and fires as perturbations, validating CSD.**

- *Question:* does λ estimated from the variability before a shock predict the measured recovery rate after it? This repeats `smith2022natclim` at moorland scale with radar. Do restored sites recover faster (a BACI design)?
- *Data:* Sentinel-1 σ⁰ and InSAR through 2018, 2022 and later dry summers; fire scars, including the 60 km² EGU blind-test fire and the 2025 Dava Moor fire (see [fire](01_fire.md)); BFAST or Bayesian change points to date the shocks.
- *Method:* exponential recovery fits, then comparison with λ before the shock; Lees et al. 2021 as the baseline method to beat.
- *Why this team:* Perreault and Livina change-point methods; Andersen's Flow Country field data; Bradley and Large's condition classes.
- *Risks:* InSAR fails in drought (`marshall2022rs`); there are few severe shocks per site; fire is a shock, so this is resilience measurement, not early warning, and the proposal should say so.

**D6 (optional, higher risk). Peat-slide precursors and learned classifiers.**

- Apply inverse velocity (Carlà et al. 2019), coherence-loss precursors (`dini2026nhess`) and spectral precursors (Das et al. 2023) to surface motion on known Scottish and Irish bog slides (see [hydrology](02_hydrology_drought_carbon.md)).
- Train surrogate-based classifiers (Ma et al. 2024) on a physical peat model (Sudakow).
- *Risks:* there are few events, and slides are fast and possibly brittle.

## 8. Papers to download

**Priority 1**

- Abrams et al. 2026, *Rev. Geophys.*, [10.1029/2025RG000900](https://doi.org/10.1029/2025RG000900): `abrams2026rog` (filed)
- Lees, Artz et al. 2021, *STOTEN*, [10.1016/j.scitotenv.2020.143312](https://doi.org/10.1016/j.scitotenv.2020.143312)
- Lees, Buxton et al. 2021, *ERC*, [10.1088/2515-7620/ac1a5f](https://doi.org/10.1088/2515-7620/ac1a5f): `lees2021erc` (filed)
- Smith, Traxl & Boers 2022, *NCC*, [10.1038/s41558-022-01352-2](https://doi.org/10.1038/s41558-022-01352-2): `smith2022natclim` (filed)
- Smith & Boers 2023, *NEE*, [10.1038/s41559-023-02194-7](https://doi.org/10.1038/s41559-023-02194-7): `smith2023natecolevol` (filed)
- Morr & Boers 2024, *PRX*, [10.1103/PhysRevX.14.021037](https://doi.org/10.1103/PhysRevX.14.021037): `morr2024prx` (filed)
- Clarke et al. 2023, ROSA, *ERL* 18, 035006 ([NORA](https://nora.nerc.ac.uk/id/eprint/535448/); DOI 10.1088/1748-9326/acbc8d): `clarke2023erl` (filed)
- Smith et al. 2023, *ESD*, [10.5194/esd-14-173-2023](https://doi.org/10.5194/esd-14-173-2023): `smith2023esd` (filed)
- Bathiany et al. 2024, *Surv. Geophys.*, [10.1007/s10712-024-09833-z](https://doi.org/10.1007/s10712-024-09833-z): `bathiany2025survgeophys` (filed)
- Clarke et al. 2026, *J. Phys. Complexity*, [10.1088/2632-072X/ae6217](https://doi.org/10.1088/2632-072X/ae6217): `clarke2026jpcomplex` (filed)

**Priority 2**

- Liu et al. 2025, [arXiv:2505.19034](https://arxiv.org/abs/2505.19034): `liu2025arxiv` (filed)
- Du Plessis et al. 2026, [arXiv:2610.01677](https://arxiv.org/abs/2610.01677)
- Dakos et al. 2024, *ESD*, [10.5194/esd-15-1117-2024](https://doi.org/10.5194/esd-15-1117-2024): `dakos2024esd` (filed)
- Huntingford et al. 2026, [10.5194/egusphere-2026-5606](https://doi.org/10.5194/egusphere-2026-5606): `huntingford2026egusphere` (filed)
- Boers 2021, *NCC*, [10.1038/s41558-021-01097-4](https://doi.org/10.1038/s41558-021-01097-4): `boers2021natclim` (filed)
- Nijp et al. 2019, *GCB*, [10.1111/gcb.14591](https://doi.org/10.1111/gcb.14591)
- Majumder et al. 2019, *Ecology*, [10.1002/ecy.2722](https://doi.org/10.1002/ecy.2722): `majumder2019ecology` (filed)
- Bandara, Yu & Masuda 2026, [arXiv:2608.06608](https://arxiv.org/abs/2608.06608)
- Das, Priyadarshana & Grebby 2023, [arXiv:2302.00781](https://arxiv.org/abs/2302.00781)
- Dini et al. 2026, *NHESS*, [10.5194/nhess-26-863-2026](https://doi.org/10.5194/nhess-26-863-2026): `dini2026nhess` (filed)
- Lenton et al. 2022, *Phil. Trans. B*, [10.1098/rstb.2021.0383](https://doi.org/10.1098/rstb.2021.0383)

**Priority 3**

- Verbesselt et al. 2016, [10.1038/nclimate3108](https://doi.org/10.1038/nclimate3108)
- Forzieri et al. 2022, [10.1038/s41586-022-04959-9](https://doi.org/10.1038/s41586-022-04959-9)
- Boulton et al. 2022, [10.1038/s41558-022-01287-8](https://doi.org/10.1038/s41558-022-01287-8)
- Rocha 2022, [10.1088/1748-9326/ac73a8](https://doi.org/10.1088/1748-9326/ac73a8)
- Behera et al. 2026, [10.1029/2025GL119875](https://doi.org/10.1029/2025GL119875)
- Weinans et al. 2021, [10.1038/s41598-021-87839-y](https://doi.org/10.1038/s41598-021-87839-y)
- Génin et al. 2018, [10.1111/2041-210X.13058](https://doi.org/10.1111/2041-210X.13058)
- Bury et al. 2021, [10.1073/pnas.2106140118](https://doi.org/10.1073/pnas.2106140118)
- Dablander & Bury 2022, [10.1073/pnas.2207720119](https://doi.org/10.1073/pnas.2207720119)
- Huang et al. 2024, [10.1038/s42256-024-00937-0](https://doi.org/10.1038/s42256-024-00937-0)
- Ma et al. 2024, [arXiv:2410.09707](https://arxiv.org/abs/2410.09707)
- Ritchie et al. 2023, [10.5194/esd-14-669-2023](https://doi.org/10.5194/esd-14-669-2023)
- Alkhayuon et al. 2021, [10.1098/rspa.2021.0059](https://doi.org/10.1098/rspa.2021.0059)
- Wieczorek et al. 2011, [10.1098/rspa.2010.0485](https://doi.org/10.1098/rspa.2010.0485)
- Carlà et al. 2019, [10.1038/s41598-019-50792-y](https://doi.org/10.1038/s41598-019-50792-y)
- Verbesselt et al. 2010 (BFAST), [10.1016/j.rse.2009.08.014](https://doi.org/10.1016/j.rse.2009.08.014)
- Morr, Boers & Ashwin 2024, [10.1137/24M1669104](https://doi.org/10.1137/24M1669104)

**Corrections to the project notes (`notes/2026-12-04_project_start.md`)**

- The *Geography and Sustainability* 2026 paper is **retracted**.
- The "PIK preprint" on optical unreliability is `smith2023natecolevol`.
- arXiv 2410.09707 is by Ma, Zeng, Zhang & Bury, not "Zeng et al."
- Dylewsky et al. 2023 (named in the research brief) is in *J. R. Soc. Interface*, not *PNAS*.

## 9. Links

- [Fire](01_fire.md): fire as a shock, not a bifurcation; post-fire recovery rates (D5); MODIS/VIIRS for dating shocks.
- [Hydrology, drought and carbon](02_hydrology_drought_carbon.md): rainfall and evapotranspiration forcing for D1; drought natural experiments; bog-slide precursors (D6); bistability models.
- [Vegetation and erosion](03_vegetation_erosion.md): optical resilience (`lees2021erc`); low-biomass reliability (`smith2023natecolevol`).
- [Wildlife and land use](04_wildlife_landuse.md): muirburn and grazing as repeated perturbations for recovery-rate estimation.
- [Restoration and policy](05_restoration_policy.md): BACI on restored sites; the resilience-sensing-for-management framing (Lenton et al. 2022).
- [Satellite data](06_satellite_data.md): Sentinel-1 revisit changes, coherence and phase bias, open InSAR tools (D4).
