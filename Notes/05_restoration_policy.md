# 05 Restoration, monitoring, policy and funding

*Theme note, December 2026. Written by a research agent following `_brief_for_agents.md`. Everything found online is "check before citing" unless marked as read in the local library. "read: abstract" means the abstract was read on a publisher, repository or metadata record (Crossref, Semantic Scholar, arXiv, GtR); "read: search snippet" means only search-result text was seen. Mid-session the web-search quota ran out, so a few items were checked only through metadata records or grant databases. nature.scot and gov.scot pages blocked automated fetching, so anything from those sites is "search snippet" unless it comes from a local copy.*

## 1. Summary

The UK is paying for peatland restoration at scale. Scotland has committed £250m to restore 250,000 ha by 2030 and restored a record ~14,900 ha in 2024/25. England's Nature for Climate Peatland Grant Scheme reached 67% of its 35,000 ha target (NAO, March 2026). Wales has raised its target to 1,800 ha/yr. Northern Ireland launched its Peatland Strategy to 2040 in September 2025. The Peatland Code sells carbon units against restoration. Yet every evaluation in this theme says the same thing: **outcomes are poorly monitored**.

- The NAO tells Defra to "further improve its monitoring of intended beneficial outcomes".
- IUCN says "Governments must take more responsibility for monitoring peatland recovery".
- Scotland's Official Statistics on peatlands (2026) assume that all rewetting improves condition equally.
- Peatland Code verification is a field visit at years 5, 15 and 25.

The partner group (Large, Bradley, Andersen, Marshall) has built the leading satellite answer: InSAR "bog breathing" condition classes. They went from NatureScot RR1269 (`marshall2021naturescot`) to RR1308 (`bradley2025naturescot`) to RR1356 (`large2025naturescot`; ~680,000 ha, public condition and change layers). The statistics came from the NERC Landscape Decisions grant **StAMP** (NE/T010118/1). Their own stated next step is "statistically robust change detection against areas with a known history of intervention" (`bradley2025naturescot`).

What is missing is a **dynamical** view of restoration. The questions are:

- Is a restored site *resilient*, i.e. does it recover faster from droughts?
- Has it crossed into the basin of the wanted state, or is it stuck in an alternative state, the hysteresis question raised by `kreyling2021natcomms`?
- Can we say so with a stated uncertainty that is good enough for MRV?

Those questions match Livina's tipping-point toolkit (potential analysis to count states, degenerate fingerprinting and recovery rates for resilience) and NPL's metrology remit. There is a ready motivation:

- **who:** NatureScot/Peatland ACTION, Defra/Natural England, the Peatland Code and its buyers, and water companies;
- **why now:** 2030 targets, the 2018/2022/2025 droughts and the record 2025 fire season, the 2026 Official Statistics in development, the Flow Country World Heritage Site (2024), and ten years of Sentinel-1 data.

## 2. The regime shifts in this theme: restoration as a regime shift in reverse

**States.** The states are as described in the restoration and InSAR literature:

1. drained, stiff, subsiding peat (InSAR: negative velocity, low amplitude);
2. actively eroding or bare peat;
3. shrub- or *Molinia*-dominated "modified" bog;
4. *Sphagnum*-dominated active bog, wet and spongy, with high-amplitude "breathing". The Flow Country shows two near-natural endmembers, wetter mesotope centres and drier margins, separated by the timing of the seasonal peak (`bradley2022esurf`; `bradley2025naturescot`);
5. novel rewetted states that are not the original: tall-graminoid "helophytised" fens (`kreyling2021natcomms`) and bare open-water pools (van der Heide et al. 2021).

**Transitions and their time-scales.** Restoration responses are phased. These are facts from the sources.

- **Water table.** It rises within months to a few years, but the effect can be small and very variable. Holden et al. (2017) found a time-weighted mean effect of under 2 cm where water tables were already shallow, and flow paths changed over several years. Menberu et al. (2016) found a rise in most of 24 restored boreal sites, using a before-after-control design against 19 pristine sites. Williamson et al. (2017) found a limited response in drained Welsh blanket bog, explained by historical peat loss: the surface had subsided towards the ditch-controlled water table.
- **Vegetation.** It takes decades. `allan2024restecol` meta-analysis: *Sphagnum* returns to intact-site levels in about 30–35 years with active revegetation, and about 45–55 years with rewetting alone. Passive restoration gives limited recovery even after several decades. `alderson2019stoten`, in the South Pennines, found that metrics differ in "timing of first response and the rate of change towards a new stable state": vegetation cover within ~2 years, water table rising gradually.
- **Carbon.** A sink can return within years at some sites (Nugent et al. 2018, a restored extracted bog in Canada). Restoration of formerly afforested Flow Country sites is still being measured (Hambley et al. 2019; Hermans et al. 2022).
- **Surface motion (InSAR).** Restoration first makes velocities "less negative", and they are "unlikely to become positive until restoration has progressed for many years" (`bradley2025naturescot`, citing `bradley2022esurf`). In forest-to-bog sites at Dalchork, Class 1 pixels converted quickly to Class 2 over five years; conversion to higher classes was "measurable but much slower" (`marshall2021naturescot`).

**Reversibility and hysteresis: the evidence.**

- **`kreyling2021natcomms`** compared 320 rewetted with 243 near-natural European fens. Rewetted fens still differed in plant communities and geochemistry, with no clear trend back for at least several decades at more than half of the sites. They also had *higher variance* than the near-natural sites. This is the strongest empirical case that rewetting leads to a different state, not the original one. It concerns fens, not blanket bog.
- **Eppinga et al. (2009, *Plant Ecology*)** set out theory and models of catastrophic shifts and hysteresis in bogs: restoring the conditions that held before a shift does not reverse it.
- **van der Heide et al. (2021, *Ecol. Appl.*)** treat open water and floating *Sphagnum* mats in rewetted bog pools as alternative stable states with a water-depth threshold. Temporary floating structures could tip pools into peat-forming vegetation. Many such pools stay bare for decades. *(read: search snippet)*
- **Path dependence through subsidence.** Williamson et al. (2017), and the note in RR1356 (`large2025naturescot`) that droughts cause "irreversible compaction" (data-portal text, search snippet), mean the system to be restored is not the one that was degraded.
- **Several endpoints.** `marshall2021naturescot` found that the choice of *Sphagnum*-dominated versus shrub-dominated reference endmember "greatly" changes which pixels show a positive trajectory. Their proposal was to compare both, to find "which end state is favourable at each site".

*(Our reading.)* The evidence for real bistability in UK blanket bog restoration is still mostly indirect. It rests on chronosequences, models and fen analogues, not on direct demonstrations of alternative attractors in bog surface dynamics. That gap is itself an opportunity: InSAR time series from 2015 onwards, over thousands of restored and reference pixels, are the first data set big enough to test for multimodality, meaning separate basins, and for recovery-rate differences between restored and reference peat. Two things in the data are suggestive and testable with potential analysis: the bimodal peak-timing distribution in the Flow Country and its absence at the more degraded Cairnsmore (`bradley2025naturescot`). So is the higher variance at rewetted sites in `kreyling2021natcomms`, a hint of weaker restoring forces.

**"Declaring success".** González & Rochefort (2019) argue that declaring success "is not a trivial task". They classify restoration outcomes from readily measured vegetation using LDA, with success defined beforehand as re-succession towards a target *Sphagnum* community. The Bradley/Marshall InSAR classification is the satellite equivalent, and RR1308 (`bradley2025naturescot`) even uses LDA for comparison. Andersen et al. (2017) found that published evidence on restoration in Western Europe often lacked baselines, clear goals and reference sites, and called for standardised long-term monitoring.

## 3. What satellites can see (for restoration monitoring)

| Observable | Sensor / product | Resolution, revisit | What it shows for restoration | Pitfalls |
| --- | --- | --- | --- | --- |
| Surface motion ("bog breathing"): velocity, amplitude, peak timing | Sentinel-1 InSAR, ISBAS/APSIS (Terra Motion; proprietary) | ~20 m points; 6–12 days; 2015 onwards | Condition classes (Good/Stiff/Degrading), long-term trend, change layer (`large2025naturescot`; `bradley2025naturescot`; `marshall2021naturescot`; `bradley2022esurf`) | Proprietary processing; decorrelation over vegetation; unreliable in drought (`marshall2022rs`); Natural England JP062 (`williamson2025naturalengland`) found "none of the methods tested" was a ready national solution (search snippet) |
| Backscatter as a proxy for water table or soil moisture | Sentinel-1 C-band σ⁰ | 10–20 m; 6–12 days | Lees et al. (2021): correlation 0.77 with measured water-table depth; **recovery time after the 2018 drought as a resilience measure** at Dartmoor, the Peak District and the Flow Country; `toca2022ijrs`, `toca2023rs` | Vegetation and roughness confounds; site-specific calibration |
| Vegetation recovery | Sentinel-2, Landsat (NIR, red, SWIR; OPTRAM) | 10–30 m; cloud-limited | Isoaho et al. (2024): before-after-control-impact vegetation change at 150 Finnish restored sites can be detected in open and pine mires; Burdun et al. (2020, 2023): optical estimates of water-table dynamics | Cloud cover in Scotland; unreliable under trees |
| Bare peat | Sentinel-2 upscaled from aerial imagery (JNCC CUU Report 674, 2021) | 10 m | Targets restoration; change 2015–2020 | Burn scars are confused with bare peat (`reynolds2025fenvs`) |
| Ditches, gullies, microtopography | LiDAR (airborne) | sub-metre | Baseline for restoration design | Not visible from satellites (`reynolds2025fenvs`) |
| Open-water pools | Optical/SAR time series (NERC Antheia, Leeds, 2025–28) | — | Pool expansion or infill, a marker of the novel-state pathway | — |
| Fire (a reversal of restoration) | MODIS/VIIRS, Sentinel-2, Sentinel-3 | daily to 5-day | Reversal events for Peatland Code risk buffers | See [fire](01_fire.md) |

The NPL review (`reynolds2025fenvs`) recommends combining SAR and optical data with ground and UAV calibration. It recommends seasonal-to-annual InSAR monitoring and 5+ years for carbon accumulation, and warns that Sentinel-1 may not resolve mm-scale annual accumulation. It notes that the Peatland Code's field protocol is resource-intensive. *(read: partial full text via the Frontiers page)*

## 4. Key literature

| Paper (authors, year, journal) | DOI/link | Why it matters | read | OA | in library? |
| --- | --- | --- | --- | --- | --- |
| `marshall2021naturescot`, NatureScot RR1269 | https://www.nature.scot/doc/naturescot-research-report-1269-using-peatland-surface-motion-bog-breathing-monitor-peatland-action | InSAR evaluation of 10 Peatland ACTION sites; ranks restoration techniques (e.g. Flanders Moss); lists future work: "statistical methods to quantify investment outcome", Leverhulme drought resilience, NERC Fire Blanket | full text (evidence) | yes | yes |
| `bradley2025naturescot`, NatureScot RR1308 | https://www.nature.scot/doc/naturescot-research-report-1308-analysis-insar-bog-breathing-based-classification-peatland-condition | Cairnsmore validation; revised velocity–amplitude classes; proposed link to Tier 2 emission factors; next step: "statistically robust change detection against areas with a known history of intervention" | full text (evidence) | yes | yes |
| `large2025naturescot`, NatureScot RR1356, "Application of surface motion remote sensing to quantify the condition and trajectory of change of c.680,000 ha of peatland" | https://www.nature.scot/doc/naturescot-research-report-1356-application-surface-motion-remote-sensing-quantify-condition-and ; data: https://www.data.gov.uk/dataset/f3e4655b-aae2-48f0-8bc2-b7d76693fee2/peatland-condition-and-change-detection-from-insar-derived-surface-motion-time-series-rr1356 | 8 years of InSAR over 12,800 km²; statistical machine-learning classes plus a **public change layer**; some near-natural peat took **two years to recover** its dynamics after the 2018 drought (portal text). Precursor to a national product | full text (evidence) | report yes; data OGL? | yes |
| `mitchell2025naturescot`, NatureScot RR1355 (2025), "A summary of surface motion remote sensing methods for the monitoring of peatland" | https://www.nature.scot/doc/naturescot-research-report-1355-summary-surface-motion-remote-sensing-methods-monitoring-peatland | Methods summary; records Landscape Decisions funding history | full text (evidence) | yes | yes |
| `mitchell2025jrssc`, *JRSS C* 74(2):406–428 | https://doi.org/10.1093/jrsssc/qlae060 (arXiv 2209.14187) | StAMP output: object-oriented data analysis with Bayesian clustering of whole InSAR time series into soft/wet, drier/shrubby and thin/modified; the closest statistical competitor or complement to EWS | full text (evidence) | yes (CC BY) | yes |
| `alshammari2018rs`, *Remote Sensing* 10:1103 | https://doi.org/10.3390/rs10071103 | First ISBAS peat condition assessment, Flow Country (not the Pennines) | full text (evidence) | yes | yes |
| Alshammari et al. 2020, *JGR Biogeosciences* | https://doi.org/10.1029/2018JG004953 | Surface-motion characteristics vs condition, Flow Country | abstract | ? | no |
| Lees, Artz, Chandler, Aspinall, Boulton, Buxton, Cowie & Lenton 2021, *STOTEN* 761:143312 | https://doi.org/10.1016/j.scitotenv.2020.143312 | **Resilience measured as recovery time** of an S1-backscatter water-table proxy after the 2018 drought, at three UK peatlands, linked to management. Closest methodological precursor or competitor (Exeter tipping-points group) | abstract | yes (ORE Exeter) | no |
| `reynolds2025fenvs`, *Front. Environ. Sci.* 13 | https://doi.org/10.3389/fenvs.2025.1685165 | **NPL** review of open satellite data for UK peatland restoration monitoring; recommendations by indicator; Peatland Code context | full text (evidence) | yes | yes |
| `kreyling2021natcomms`, *Nat. Commun.* 12:5693 | https://doi.org/10.1038/s41467-021-25619-y | Rewetting does not return fens to their former state; novel states; higher variance | full text (evidence) | yes | yes |
| `allan2024restecol`, *Restoration Ecology* 32(3) | https://doi.org/10.1111/rec.14015 | Meta-analysis (28 studies, 275 sites): recovery times by technique | full text (evidence) | yes (UCL AAM) | yes |
| Andersen et al. 2017, *Restoration Ecology* 25:271–282, "An overview of the progress and challenges of peatland restoration in Western Europe" | https://doi.org/10.1111/rec.12415 | The "Andersen 2017" in the brief: no paper with "indicators" in its title was found, and this appears to be the one. Lack of baselines, goals and reference sites; calls for standardised monitoring | abstract | yes (MMU e-space) | no |
| González & Rochefort 2019, *Mires and Peat* 24:19 | https://doi.org/10.19189/MaP.2017.OMB.305 | "Declaring success": outcome classification from simple descriptors | abstract | yes | no |
| `alderson2019stoten`, *STOTEN* 665:785–796 | https://doi.org/10.1016/j.scitotenv.2019.02.095 | 15-year restoration trajectories in the South Pennines; different time-scales towards a "new stable state" | full text (evidence) | yes | yes |
| Shuttleworth, Evans, Pilkington et al. 2019, *J. Hydrol. X* 2:100006 | https://doi.org/10.1016/j.hydroa.2018.100006 | Rigorous **BACI** of blanket-bog restoration (Moors for the Future) | abstract | yes | no |
| Holden, Green, Baird et al. 2017, *Hydrological Processes* | https://doi.org/10.1002/hyp.11031 | Ditch blocking: small, variable water-table effect; monitor for more than one year | abstract | yes (White Rose) | no |
| Wilson, Wilson, Holden, Johnstone, Armstrong & Morris 2010, *J. Hydrol.* 391:377–386 | https://doi.org/10.1016/j.jhydrol.2010.07.042 | Water-table recovery time-scales after drain blocking (Wales) | title only (Crossref) | no | no |
| Williamson et al. 2017, *J. Environ. Manage.* 188:278 | https://doi.org/10.1016/j.jenvman.2016.12.018 | Historical peat loss limits short-term rewetting response: path dependence | search snippet | ? | no |
| Menberu et al. 2016, *Water Resources Research* | https://doi.org/10.1002/2015wr018578 | Before-after-control water-table analysis of 43 boreal sites: a template for satellite BACI | abstract | ? | no |
| `evans2021nature`, *Nature* 593:548–552 | https://doi.org/10.1038/s41586-021-03523-1 | Water-table depth controls GHG; ~3 t CO2e/ha/yr per 10 cm. Links a satellite water-table proxy to climate benefit | full text (evidence) | yes (White Rose AAM) | yes |
| Wilson, Blain, Couwenberg, Evans et al. 2016, *Mires and Peat* 17:04 | https://doi.org/10.19189/MaP.2016.OMB.222 | Emission factors for rewetted organic soils (IPCC Tier 1) | abstract | yes | no |
| `loisel2022cee`, *Commun. Earth Environ.* 3:208 | https://doi.org/10.1038/s43247-022-00547-x | Review: resilience of restored peat to fire, drought and flood is poorly understood | full text (evidence) | yes | yes |
| Glenk, Faccioli, Martin-Ortega, Schulze & Potts 2021, *Global Environ. Change* 70:102323 | https://doi.org/10.1016/j.gloenvcha.2021.102323 | Cost of delaying restoration, valued through resilience to climate change (up to £191m/yr in Scotland) | abstract | yes | no |
| Hancock, Klein, Andersen & Cowie 2018, *Applied Vegetation Science* 21:167 | https://doi.org/10.1111/avsc.12367 | Forsinard forest-to-bog vegetation trajectory 1998–2011 vs intact and afforested plots | abstract | ? | no |
| Hermans, McKenzie, Andersen, Teh, Cowie & Subke 2022, *Biogeosciences* 19:313 | https://doi.org/10.5194/bg-19-313-2022 | Soil carbon balance of afforested peat (Flow Country), the baseline for forest-to-bog | abstract | yes | no |
| Hambley, Andersen, Levy, Saunders et al. 2019, *Mires and Peat* | https://doi.org/10.19189/MaP.2018.DW.346 | NEE of restored forest-to-bog sites, Flow Country | abstract | yes | no |
| Gaffney, Hancock, Taggart & Andersen 2018, *J. Environ. Manage.* 219:239 | https://doi.org/10.1016/j.jenvman.2018.04.106 | Restoration chronosequence (water chemistry), Flow Country | title only (Crossref) | ? | no |
| Nugent, Strachan, Strack, Roulet & Rochefort 2018, *GCB* | https://doi.org/10.1111/gcb.14449 | Return to a carbon sink after restoration (multi-year NEE) | abstract | ? | no |
| `gatis2023scirep`, *Sci. Rep.* | https://doi.org/10.1038/s41598-023-40285-4 | Dartmoor: restoration raises water storage but "does not guarantee an immediate reversal" of degradation (relevant to SW England and Bodmin) | full text (evidence) | yes | yes |
| Isoaho, Elo, Marttila, Rana, Lensu & Räsänen 2024, *STOTEN* 957:177697 | https://doi.org/10.1016/j.scitotenv.2024.177697 | Satellite BACI of post-restoration vegetation (150 sites) | search snippet | yes | no |
| Eppinga, Rietkerk, Wassen & De Ruiter 2009, *Plant Ecology* | https://doi.org/10.1007/s11258-007-9309-6 | Catastrophic shifts and hysteresis in bogs (theory) | search snippet | ? | no |
| van der Heide et al. 2021, *Ecol. Appl.*, "Overcoming establishment thresholds for peat mosses in human-made bog pools" | https://pmc.ncbi.nlm.nih.gov/articles/PMC8459249 | Alternative stable states and a water-depth threshold in rewetted pools | search snippet | yes | no |
| Wauchope et al. 2021, *TREE* | https://doi.org/10.1016/j.tree.2020.11.001 | Evaluating impact with time series (BACI and counterfactuals): method for "robust change detection" | title only (Crossref) | ? | no |
| Christie et al. 2019, *J. Appl. Ecol.* | https://doi.org/10.1111/1365-2664.13499 | Simple designs (before-after or control-impact only) bias impact estimates; argues for BACI | abstract | ? | no |
| `tampuu2020rs`, *Remote Sensing* 12:1566 | https://doi.org/10.3390/rs12101566 | Sentinel-1 coherence and phase over Estonian bogs vs water table | full text (evidence) | yes | yes |
| Burdun et al. 2020, *Remote Sensing* 12:2936 | https://doi.org/10.3390/rs12182936 | OPTRAM optical water-table dynamics | abstract | yes | no |
| `islam2022mires`, *Mires and Peat* | https://doi.org/10.19189/map.2021.omb.sta.2356 | InSAR range of vertical motion for peat-landslide hazard (StAMP and ToPS output) | full text (evidence) | yes | yes |

Grey literature and policy (facts used below):

| Document | Link | Note | read |
| --- | --- | --- | --- |
| Peatland Code v2.1 Guidance (IUCN UK PP, October 2024) | https://www.iucn-uk-peatlandprogramme.org/sites/default/files/2025-08/Peatland%20Code%20V2.1%20Guidance%20-%20WebFINAL.pdf | p. 16: "Verification will take place as a minimum at year 5 of the project 'Start date' and thereafter every 10 years." Evidence is a site visit, a condition-change report and fixed-point photographs or drone imagery. No mention of satellites (text search) | full text |
| Peatland Code overview (v2 2023; v2.1 Nov 2024) | https://www.iucn-uk-peatlandprogramme.org/peatland-code-0 | v2 added fens and updated emission factors, "aligned with the UK Greenhouse Gas Inventory" | page read |
| Evans et al. 2017/2019, *Implementation of an Emissions Inventory for UK Peatlands* (CEH for BEIS) | https://uk-air.defra.gov.uk/assets/documents/reports/cat07/1904111135_UK_peatland_GHG_emissions.pdf | UK peat emissions could be >20 Mt CO2e/yr; Tier 2 condition-category emission factors | search snippet |
| Evans et al. 2022/2023, *Aligning the Peatland Code with the UK Peatland Inventory* | https://nora.nerc.ac.uk/id/eprint/534668/ | Updated emission factors for all Tier 2 condition categories | search snippet |
| `williamson2025naturalengland`: Natural England JP062 (May 2025), *Using peat surface motion to map peatland condition* (Williamson et al.; NE and UKCEH) | https://publications.naturalengland.org.uk/file/5760677820760064 | Tested InSAR (APSIS and others; IPTA mentioned) and peat cameras in England. "None of the methods tested" is ready for national mapping; a partial solution for raised and blanket bog | full text (evidence) |
| NatureScot RR1362 (2025), toolkit for monitoring restoration success with remote sensing and wireless sensor networks (Forth Valley; Stirling and SIEC) | https://www.nature.scot/doc/naturescot-research-report-1362-developing-toolkit-monitoring-success-peatland-restoration-projects | Operational, real-time EO monitoring "rarely used" | search snippet |
| Peatland ACTION Partnership Monitoring Strategy 2024–2030 | https://www.nature.scot/doc/peatland-action-monitoring-strategy | One priority is to "develop new tools"; RR1356 (`large2025naturescot`) is placed under it | search snippet |
| Official Statistics on Scotland's Peatlands 2026 (in development) | https://www.gov.scot/publications/official-statistics-on-scotlands-peatlands-2026-methodology-report/ | Condition is "indicative" and comes from historical land cover, "rather than direct observations". The restoration time series assumes all rewetting contributes equally | search snippet |
| Artz et al. (James Hutton Institute) 2021/2023, ClimateXChange, *Scoping a national peatland monitoring framework* | https://www.climatexchange.org.uk/publications/scoping-a-national-peatland-monitoring-framework/ | Indicator framework for Scotland | search snippet |
| JNCC Report 674 (2021), CUU: peatland condition from a Sentinel-2 time series | https://jncc.defra.gov.uk/news/cuu-peatland-report-published/ | Bare-peat change, four UK sites | page read |

## 5. Who is working on this

**Partner group (precursors to the EGU 2026 work; the details matter for positioning).** Grant details are verified on UKRI Gateway to Research.

| Project | Ref, dates, value | People | Relevance |
| --- | --- | --- | --- |
| **InSAR ToPS**: "InSAR as a Tool to evaluate Peatland Sensitivity to global change" (NERC, Soil Security) | NE/P014100/1; ~Mar 2017 to Jul 2019; £234,546 | PI Large; co-Is Andersen, Marsh, Parry; partners NatureScot, Plantlife, RSPB, FLS, Geomatic Ventures | Field validation of ISBAS; outputs: `alshammari2018rs`, Alshammari 2020, `bradley2022esurf`, `marshall2022rs`, RR1269 (`marshall2021naturescot`). Its aim includes "the ability of peat to resist, recover and adapt to climate perturbations" |
| **StAMP**: "Developing a statistical methodology for the assessment and management of peatland" (NERC Landscape Decisions, SPF) | NE/T010118/1; Feb 2020 to Oct 2022; £294,570 | PI Large; co-Is Andersen, Fallaize, Dryden; researcher co-I Bradley; partners IUCN UK, FAO, NatureScot, Geomatic Ventures, FLS | The grant `marshall2021naturescot` describes ("novel statistical techniques ... confidence measures on spatial and temporal changes"). Uses object-oriented data analysis; outputs: `mitchell2025jrssc`, RR1308 (`bradley2025naturescot`), RR1355 (`mitchell2025naturescot`), RR1356 (`large2025naturescot`), `islam2022mires` |
| **Leverhulme Research Leadership Award**, "Developing a new understanding of blanket bog resilience – from molecules to landscapes" | £986,000; 2020–2025; RL-2019-002 in `bradley2025naturescot` and 1466NS in `bradley2022esurf` and `marshall2022rs` (*our reading:* probably the same award under two reference formats; verify) | PI **Andersen** (UHI ERI), **not Large**; partners James Hutton Institute, RSPB, Nottingham, others | Satellite bog-breathing work package: how breathing "change[s] in response to climate extremes and restoration activities" (UHI news, Feb 2020). `marshall2021naturescot`: drought 2018 resilience with InSAR. No list of outputs found |
| **FIRE BLANKET** (NERC urgency) | NE/T006501/1 and linked grants; Oct 2019 to Sep 2020 | Led by Andersen (UHI) with NOC and others | InSAR condition before and after the **May 2019 Strathy / Flow Country fire, ~60 km²** (UHI news, search snippet). *Our reading:* this may be the 60 km² blind-test fire in the EGU abstract (`sudakow2026egu`); confirm with Ivan (an open question in CLAUDE.md) |
| **MOTHERSHIP** (NERC) | NE/V018310/1 and others; Apr 2022 to Mar 2027 | UHI lead Andersen | Thresholds and range shifts in peatland models |
| **Global Peat Creep Partnership** (NERC) | UKRI3242; Feb 2026 to Feb 2028 | PI Andersen, co-I Large | Peat creep as a missing process; same team |

**Other UK groups (competition or partners).**

- **Exeter (Lenton, Boulton; Brazier, Anderson).** Lees et al. 2021 did resilience as drought-recovery time from Sentinel-1; it is the closest to our idea. The Exeter group also evaluates NCPGS restoration with the South West Peatland Partnership, including Bodmin, and has Exmoor Mires results (Grand-Clement 2015) and Dartmoor results (`gatis2023scirep`). *Potential partner for an England arm, and the main methodological competitor.*
- **NPL Earth Observation (Reynolds, Mota, Nightingale).** UK satellite peatland-monitoring review (`reynolds2025fenvs`). *Valerie's own institution: natural internal partner for metrology and uncertainty.*
- **Newcastle (Mark Reed et al.).** "Peatland Tipping Points" (NERC NE/P00783X/1, 2016–2019, £369,575). Regime shifts and ecosystem-service tipping points in UK blanket bog, including "early warnings"; social and economic, not satellite. Prior art on the phrase "peatland tipping points".
- **Stirling (Armando Marino and others).** NERC studentship 2739102, "Assisting Peatland Restoration using Satellite Radar Data" (Oct 2022 to Mar 2026). Its objectives include "real time tools to assess if peatland are approaching un-reversible conditions" (GtR abstract). Also RR1362 (Forth Valley sensors and EO toolkit) and L-band quad-pol water-table work. *Direct conceptual overlap: check its outputs.*
- **James Hutton Institute (Artz, Gimona) and Reading (Toča, Quaife).** SAR water-table modelling (`toca2022ijrs`, `toca2023rs`; NERC studentship 2286072 on "resilience of restored peatlands to drought"). Hutton also wrote the monitoring-framework scoping paper.
- **UKCEH (Chris Evans and others).** Emission factors, inventory, the Peatland Code alignment and JP062 (`williamson2025naturalengland`) with Natural England, including a peat-camera network (>100 cameras in England per a UKCEH presentation, search snippet).
- **Leeds (Morris, Quincey; Gimona at Hutton).** NERC **Antheia** (NE/Z504178/1, Apr 2025 to Oct 2028, £833,019): multi-decadal EO of open-water pools on northern peatlands.
- **Moors for the Future and Manchester (Evans, Allott, Shuttleworth, Alderson).** Long-term BACI restoration data in the South Pennines.
- **Commercial MRV.** Innovate UK grants: Terra Motion "EMPIRES" (10048787, InSAR-based peat MRV, 2022–23, £74k); Sylvera "Peat-MOSS" (2023–24, £312k); Caledonian Climate Partners with the Peatland Code and others (2024–25, £253k). UKSA climate-services awards (March 2026) include a peatland-survey integration with "Calterra" (search snippet).
- **International.** ESA **WorldPeatland** (launched Sept 2023; Assimila, KU Leuven, Leicester, INGV, Durham; integrated EO indicators of hydrology, surface motion and vegetation; search snippet) and the follow-on ESA "Rewetting of Peatland" use case. Finland (Räsänen, Isoaho, Marttila, Menberu): satellite BACI. Estonia (Tampuu): InSAR over bogs. Ireland (Hrysiewicz, Holohan; `hrysiewicz2023rse`). Greifswald (Kreyling, Tanneberger).

## 6. Gaps

1. **Restoration success is scored as a static class, not as dynamics.** RR1308 (`bradley2025naturescot`) and RR1356 (`large2025naturescot`) give condition classes and a long-term-trend change layer. Nobody yet routinely reports *resilience*, such as recovery rate after droughts or autocorrelation and variance of the detrended signal, for restored vs reference pixels. The evidence that this matters exists: `large2025naturescot` portal text says near-natural peat took two years to recover after 2018; Lees et al. 2021 measured recovery time; `loisel2022cee` says the resilience of restored peat is "poorly understood".
2. **No statistically robust attribution of change to interventions.** This is `bradley2025naturescot`'s own stated next step. StAMP produced clustering (`mitchell2025jrssc`), not BACI or counterfactual inference. Christie et al. 2019 and Wauchope et al. 2021 show that simpler designs bias estimates. Peatland ACTION site polygons with intervention dates exist (`marshall2021naturescot` used them).
3. **Hysteresis and alternative end-states are untested in bog surface dynamics.** `kreyling2021natcomms` (fens) and Eppinga/van der Heide (models, pools) suggest them. `marshall2021naturescot` shows the endpoint choice changes the verdict. `bradley2022esurf` and `bradley2025naturescot` show multimodality (two near-natural endmembers) that potential analysis could formalise.
4. **MRV is sparse in time and blind between visits.** Peatland Code verification is at years 5, 15, 25 by field visit (Guidance v2.1, p. 16). Reversals such as fire, drought or dam failure are dealt with through a risk buffer after the event, and satellites are not mentioned. Continuous satellite "reversal early warning" is missing.
5. **National statistics do not observe condition.** Scotland's 2026 Official Statistics derive condition from historical land cover and treat all rewetting as equal (methodology report). `bradley2025naturescot` proposes, but has not tested, a link from InSAR class to Tier 2 emission factors.
6. **England and Wales have no operational InSAR condition product** (JP062, `williamson2025naturalengland`: "none of the methods tested" is ready). Thin and shallow peats, such as Bodmin and Exmoor, are under-studied (Exeter NCPGS project page; `gatis2023scirep`).
7. **No uncertainty or traceability for EO restoration indicators.** StAMP aimed for "confidence measures". No metrological uncertainty budget exists for InSAR-derived condition change (*our reading*; consistent with the NPL review's call for calibration and validation).
8. **Processing is proprietary.** APSIS/ISBAS is licensed (see `InSAR/ISBAS_licensing.md`). This limits reproducibility and transfer, and `large2025naturescot`'s data are layers, not open time series (data.gov.uk page).

## 7. Candidate research directions

**A. Resilience of restored peatland: do restored bogs recover faster from drought?**

- *Question:* After the 2018, 2022 and 2025 droughts, do the InSAR and backscatter recovery rates of Peatland ACTION restored pixels converge on those of near-natural reference pixels, and how does this depend on time since intervention and technique?
- *Data:* APSIS InSAR from 2015 onwards (the group's data, terms to be checked) and/or an open pipeline; Sentinel-1 σ⁰; ERA5/HadUK rainfall; Peatland ACTION polygons with dates.
- *Method:* Remove the rainfall forcing (as in the interview task), then compute rolling lag-1 autocorrelation and variance (degenerate fingerprinting), the DFA/scaling indicator (`prettyman2018epl`), and direct recovery rates after each drought. Compare restored, unrestored and reference pixels in a BACI-style panel.
- *Why this team:* Livina and Prettyman EWS methods; Bradley/Large/Andersen own the data and the site knowledge; extends Lees et al. 2021 from three sites and one drought to Scotland-wide, multi-drought InSAR.
- *Risks:* InSAR is unreliable in drought (`marshall2022rs`); short records (about 10 years); confounding by site selection (restored sites are not random).

**B. Restoration as a regime shift in reverse: counting states and detecting crossings.**

- *Question:* Are there distinct dynamical states (basins) in the InSAR velocity, amplitude and timing space, and do restored pixels *cross* into a good basin, stall in an intermediate state, or move to a novel state?
- *Data:* As in A, plus `bradley2025naturescot`/`large2025naturescot` classes and field validation (the Cairnsmore app data).
- *Method:* Livina's potential analysis on pixel-level and ensemble distributions (number of wells, and how it changes over time); step and changepoint detection on individual trajectories; tests of hysteresis comparing degradation pathways (fire, drainage) with recovery pathways.
- *Why this team:* potential analysis is Livina's core method; the Flow Country bimodality is Bradley's finding (`bradley2022esurf`); Andersen leads the Leverhulme resilience programme; Sudakow's bifurcation modelling.
- *Risks:* multimodality could reflect landscape position, not alternative attractors, so landscape covariates are needed (`marshall2021naturescot` shows topographic control).

**C. Robust, metrologically traceable change detection for restoration MRV (Peatland Code, Official Statistics).**

- *Question:* Can we state with a known confidence that a given area changed condition *because of* an intervention, with a full uncertainty budget, and flag reversals between Peatland Code verifications?
- *Data:* As above, plus Peatland Code registry project areas (public registry) and UKCEH emission factors.
- *Method:* satellite BACI and synthetic-control designs; Bayesian change-point models; uncertainty propagation from InSAR to class to emission factor (NPL); EWS as "reversal early warning".
- *Why this team:* NPL metrology plus Livina; Nottingham statistics links (Dryden, Fallaize); Bradley's stated next step (`bradley2025naturescot`).
- *Risks:* needs data access agreements; the Peatland Code's institutional appetite is unknown; overlap with Terra Motion's commercial MRV (EMPIRES).
- *Stakeholder pull:* NAO, IUCN and Official Statistics all name monitoring as the gap.

**D. An open InSAR and backscatter pipeline transferred to English moorland (Bodmin, Dartmoor, Exmoor, the Peak District).**

- *Question:* Do the Scottish condition and resilience signatures transfer to thin, southern, *Molinia*-dominated peat, and can an open pipeline match APSIS?
- *Data:* Sentinel-1 SLC (open); JP062 peat cameras (`williamson2025naturalengland`; UKCEH and Natural England); SWPP and Exeter restoration records; Moors for the Future BACI catchments.
- *Method:* open SBAS-type processing validated against APSIS where data overlap; the EWS from A.
- *Why this team:* Joshua's Bodmin interview task; the England gap identified by JP062 (`williamson2025naturalengland`).
- *Risks:* the IP sensitivity with Nottingham; decorrelation over vegetation; the size of the SLC data.

**E. Early warning of restoration failure and reversal from fire and drought (links to [fire](01_fire.md) and [hydrology](02_hydrology_drought_carbon.md)).**

- *Question:* Do pre-fire InSAR resilience indicators predict burn severity or slow post-fire recovery on restored vs unrestored peat? The FIRE BLANKET question, extended to the 2025 fire season (Dava ~11,800 ha; search snippet).
- *Method:* indicators from A computed before the event, then a survival or recovery analysis.
- *Stakeholders:* SFRS (the Scottish Government's wildfire strategic action plan), the Peatland Code risk buffer.
- *Risks:* few large fires; fire also overlaps with [01_fire](01_fire.md).

## 8. Papers and documents to download

**Priority 1**

- NatureScot RR1356 (Large et al. 2025; `large2025naturescot`, filed): https://www.nature.scot/doc/naturescot-research-report-1356-application-surface-motion-remote-sensing-quantify-condition-and, with the data portal https://www.nature.scot/climate-change/nature-based-solutions/nature-based-solutions-practice/peatland-action/peatland-action-data-research-and-monitoring/insar-peatland
- NatureScot RR1355 (2025): https://www.nature.scot/doc/naturescot-research-report-1355-summary-surface-motion-remote-sensing-methods-monitoring-peatland `mitchell2025naturescot` (filed)
- Mitchell et al. 2025, *JRSS C*: 10.1093/jrsssc/qlae060 `mitchell2025jrssc` (filed)
- Lees et al. 2021, *STOTEN*: 10.1016/j.scitotenv.2020.143312
- Reynolds, Mota & Nightingale 2025, *Front. Environ. Sci.*: 10.3389/fenvs.2025.1685165 `reynolds2025fenvs` (filed)
- Kreyling et al. 2021, *Nat. Commun.*: 10.1038/s41467-021-25619-y `kreyling2021natcomms` (filed)
- Natural England JP062 (2025): https://publications.naturalengland.org.uk/file/5760677820760064 `williamson2025naturalengland` (filed)
- Alderson et al. 2019, *STOTEN*: 10.1016/j.scitotenv.2019.02.095 `alderson2019stoten` (filed)
- Allan et al. 2024, *Restoration Ecology*: 10.1111/rec.14015 `allan2024restecol` (filed)
- Loisel & Gallego-Sala 2022, *Commun. Earth Environ.*: 10.1038/s43247-022-00547-x `loisel2022cee` (filed)
- Peatland Code v2.1 Guidance and Field Protocol v2.1 (IUCN UK PP), links in section 4

**Priority 2**

- Andersen et al. 2017: 10.1111/rec.12415
- González & Rochefort 2019: 10.19189/MaP.2017.OMB.305
- Shuttleworth et al. 2019: 10.1016/j.hydroa.2018.100006
- Menberu et al. 2016: 10.1002/2015wr018578
- Wauchope et al. 2021: 10.1016/j.tree.2020.11.001
- Christie et al. 2019: 10.1111/1365-2664.13499
- Alshammari et al. 2018: 10.3390/rs10071103 `alshammari2018rs` (filed)
- Alshammari et al. 2020: 10.1029/2018JG004953
- Isoaho et al. 2024: 10.1016/j.scitotenv.2024.177697
- Eppinga et al. 2009: 10.1007/s11258-007-9309-6
- Holden et al. 2017: 10.1002/hyp.11031
- Evans et al. 2021: 10.1038/s41586-021-03523-1 `evans2021nature` (filed)
- Glenk et al. 2021: 10.1016/j.gloenvcha.2021.102323
- Gatis et al. 2023: 10.1038/s41598-023-40285-4 `gatis2023scirep` (filed)
- NatureScot RR1362 (link in section 4)

**Priority 3**

- Wilson et al. 2010: 10.1016/j.jhydrol.2010.07.042
- Williamson et al. 2017: 10.1016/j.jenvman.2016.12.018
- Wilson D. et al. 2016: 10.19189/MaP.2016.OMB.222
- Hancock et al. 2018: 10.1111/avsc.12367
- Hermans et al. 2022: 10.5194/bg-19-313-2022
- Hambley et al. 2019: 10.19189/MaP.2018.DW.346
- Gaffney et al. 2018: 10.1016/j.jenvman.2018.04.106
- Nugent et al. 2018: 10.1111/gcb.14449
- Tampuu et al. 2020: 10.3390/rs12101566 `tampuu2020rs` (filed)
- Burdun et al. 2020: 10.3390/rs12182936
- Islam et al. 2022: 10.19189/map.2021.omb.sta.2356 `islam2022mires` (filed)
- van der Heide et al. 2021 (PMC8459249)
- Evans et al. 2017/2019 inventory report and the 2022/2023 emission-factor alignment (links in section 4)
- ClimateXChange monitoring-framework paper (link in section 4)

## Policy and money (with sources)

**Scotland**

- **Target and funding.** £250m over 10 years to restore 250,000 ha by 2030, with "at least 20,000 hectares" a year. Source: NatureScot press release, July 2021 (page read). An interim target of 110,000 ha by 2026 appears in a search snippet.
- **Delivery.** 10,360 ha in 2023/24 and ~14,860 ha in 2024/25, a record; the 2024/25 commitment was 10,000 ha. The 2025/26 ambition is ≥14,000 ha with £35.5m. *(gov.scot news and partnership-plan pages; search snippet.)*
- **Cumulative figures conflict.** ~75,000 ha towards the 2030 target; 90,000 ha "since 1990"; Peatland ACTION alone >51,000 ha by March 2024. *(search snippet)*
- **The rate needed is not being met** *(our reading)*. 250,000 ha by 2030 needs well over 20,000 ha/yr, while the record year is ~15,000 ha.
- **Draft Climate Change Plan (2025/26).** It proposes +10% a year to 2030 and >400,000 ha by 2040. The Scottish Government's response to the CCC says the ambition will be set at a "realistic level". *(search snippet)*
- **CCC.** *Progress in reducing emissions in Scotland – 2025* (published February 2026) calls for a "significant and sustained increase" in restoration and notes that restoration almost doubled to 14,900 ha in 2024/25. *(search snippet)* The 2023 report page was read but its peat text was not reached.
- **Monitoring.** Peatland ACTION Partnership Monitoring Strategy 2024–2030; Official Statistics on Scotland's Peatlands, first edition 2026/27 *(search snippets)*.
- **Flow Country World Heritage Site.** Inscribed in July 2024 at the 46th World Heritage Committee session as the world's first peatland World Heritage Site (gov.uk press release, search snippet).

**England**

- **England Peat Action Plan** (18 May 2021; page read): the Nature for Climate Peatland Grant Scheme, an end to peat in amateur horticulture, and a new peat map. The hectare targets are in the PDF, not read.
- **NAO, *The Nature for Climate Fund*** (23 March 2026; press release read): 23,526 ha restored, 67% of the 35,000 ha target; 26,426 ha (76%) counting all restoration. It recommends Defra "Further improve its monitoring of intended beneficial outcomes".
- **Forward targets.** A Defra blog (April 2026, search snippet) cites 40,000 ha by 2030 and 280,000 ha by 2050 under the 2025 Environmental Improvement Plan, and an NCPGS extension to 2026–27. The England Peat Map (NERR149, May 2025) exists.
- Overall 80% of England's peatland is dry or degraded (NAO).

**Wales**

- National Peatland Action Programme: 600–650 ha/yr in 2020–25; 3,600 ha against a 3,000 ha five-year target; the 2025–30 plan targets **1,800 ha/yr**. The Wales Peatland Data Portal exists. *(NRW and Welsh Government pages; search snippet)*

**Northern Ireland**

- Peatland Strategy to 2040: Executive approval 4 September 2025, launched 17 September 2025; first Delivery Plan April 2026 to December 2027. PEACEPLUS nature funding (~€40m) includes ~12,500 ha of peat restoration to 2028. *(DAERA; search snippet)*

**UK-wide**

- **IUCN UK Peatland Strategy Progress Report** (17 September 2024; page read): ~250,000 ha restored over ~30 years, ~10% of damaged peat; ~1.7 Mha still degraded; the 2 Mha by 2040 goal is "unlikely to be met". Emma Hinchliffe: "Governments must take more responsibility for monitoring peatland recovery".
- **Inventory.** Peat has been in the UK GHG inventory using the Evans et al. methodology since about 2019; the IUCN page headline is "Peatland addition to the UK GHG inventory adds 3.5% to national emissions" (search snippet).
- **CCC UK-level recommendations** (Seventh Carbon Budget, 2025): **unverified**, not checked.

**Who needs cheap restoration monitoring, and why now** *(our synthesis of the sources above)*

- **NatureScot/Peatland ACTION** must show outcomes for £250m and a Monitoring Strategy that asks for new tools. They have already commissioned and published InSAR reports and data (`marshall2021naturescot`, `bradley2025naturescot`, `mitchell2025naturescot`, `large2025naturescot`, RR1362).
- **Scottish Government statisticians** have Official Statistics whose condition data are not observed.
- **Defra/Natural England** are under NAO criticism over outcome monitoring and have the JP062 conclusion that no method is ready (`williamson2025naturalengland`).
- **The Peatland Code, buyers and investors** face sparse field verification and reversal risk; Innovate UK has funded several MRV projects.
- **Water companies:** South West Water Upstream Thinking part-funded ~5,000 ha on Dartmoor, Exmoor and Bodmin (SWW news, search snippet); Yorkshire Water and Scottish Water (a Peatland ACTION delivery partner) are also involved.
- **Fire services:** SFRS, after the record 2025 season with 241 wildfire incidents (Scottish Government wildfire strategic action plan, search snippet).
- **Forestry and Land Scotland and RSPB Forsinard:** forest-to-bog; partners in ToPS and StAMP.
- **Moors for the Future, estates and land managers.**
- **Timing:** ten years of Sentinel-1 (2015–2025) spanning the 2018, 2022 and 2025 droughts; Sentinel-1C was launched on 5 December 2024 and restored the 6-day repeat from May 2025 (`crosetto2026rse`, p.2; see [satellite data](06_satellite_data.md)).

## Funders and calls (verify before planning)

| Funder / scheme | Status found | Fit | Source / read |
| --- | --- | --- | --- |
| NERC Pushing the Frontiers (discovery) | Up to £950k FEC (80% funded), usually 3–4 years; the January 2026 round **closed** 21 January 2026. A snippet said it was the "final round under the current model" | High fit for an EWS-on-InSAR project | https://www.ukri.org/opportunity/pushing-the-frontiers-of-environmental-research-january-2026/ (page read) |
| NERC "Exploring the Frontiers 2026" (successor?) | £100k–£200k awards, £8m total, published ~27 August 2026 | A pilot or proof-of-concept scale | https://ukerc.ac.uk/funding/exploring-the-frontiers-of-environmental-research-2026/ (search snippet) |
| NERC Large Grants | Outlines February 2026; full applications November 2026 by invitation | Multi-institution consortium | https://www.ukri.org/opportunity/large-grant-outlines-february-2026/ (search snippet) |
| NERC/UKRI Landscape Decisions (SPF) | **Closed** programme (funded StAMP) | Precedent only | GtR |
| Leverhulme Trust Research Project Grants | Up to £500k, up to 5 years; UK universities and eligible independent research organisations; outline rounds recur (dates vary by source) | Good for "fundamental" maths of resilience in peat; the Trust already funded Andersen | https://www.leverhulme.ac.uk/research-project-grants (search snippet; verify) |
| UK Space Agency | Climate Services calls (small, pre-commercial), Commercial Climate Services Call 4, ESA–UKSA InCubed (commercial; deadline 21 August 2026), EO Missions and Technology Innovation Call 1 (low-TRL instruments) | Mostly commercial or instrument; poor fit for the core science, possible for an MRV spin-off | gov.uk pages (search snippet) |
| ESA | WorldPeatland (ongoing, Assimila-led); EO Science for Society; the 2026 Horizon Europe call for EU–ESA coordinated science actions | Partner with existing consortia rather than lead | sef.apex.esa.int, eo4society.esa.int (search snippet) |
| Horizon Europe | UK associated (the 2026–27 calls say the UK is eligible); Cluster 6 2027 topics open February 2027 (deadlines March to September 2027); Soil Deal mission two-stage call (8 April and 14 September 2027). No peat-specific topic confirmed | A consortium with Greifswald, Finland, Estonia, Ireland | iuk-business-connect, UKRO (search snippet) |
| NatureScot Peatland ACTION Data & Evidence | Commissioned `marshall2021naturescot`, `bradley2025naturescot`, `mitchell2025naturescot`, `large2025naturescot`, RR1362 | Applied, contract-scale; good for the stakeholder letter and data | Reports above |
| Defra / Natural England / UKCEH | Commissioned JP062 (`williamson2025naturalengland`) and NERR149; NCPGS evaluation | England arm, validation data | Natural England publications |
| EPSRC mathematical sciences | **Unverified**: no current "maths for the environment" call checked | Possible for the methods-only part | — |

**Eligibility notes**

- **NPL:** "National Physical Laboratory" is listed under **Independent research organisations (standard eligibility)** on UKRI's "Research organisations eligible for UKRI funding" page (updated 29 October 2026; page read): https://www.ukri.org/publications/organisation-eligibility/research-organisations-eligible-for-ukri-funding/ . Eligibility also depends on each opportunity; check the NERC call text.
- **The Open University:** not on that page, which lists non-HEI organisations. *Our reading:* as a UK higher-education provider it has standard UKRI eligibility; verify.
- **UHI and Nottingham:** both have led NERC grants (UHI: Global Peat Creep, MOTHERSHIP; Nottingham: ToPS, StAMP; GtR), so they are eligible.
- **Leverhulme:** "UK universities and UK-based independent research institutes/organisations" (2025 guidance, search snippet). Check NPL's status with the Trust.

## 9. Links to other notes

- [Fire](01_fire.md): FIRE BLANKET, the 2019 Strathy fire (possibly the EGU blind-test fire), 2025 fires, post-fire recovery as a restoration reversal.
- [Hydrology, drought and carbon](02_hydrology_drought_carbon.md): water-table thresholds (`evans2021nature`), drought recovery (`large2025naturescot`, Lees et al. 2021 *STOTEN*), emission factors, subsidence and path dependence.
- [Vegetation and erosion](03_vegetation_erosion.md): *Sphagnum* vs *Molinia* endpoints, bare-peat revegetation (Moors for the Future), novel helophyte states.
- [Wildlife and land use](04_wildlife_landuse.md): forest-to-bog (Forsinard, Dalchork), grazing, grouse-moor burning.
- [Satellite data](06_satellite_data.md): APSIS vs open pipelines, EGMS and LiCSAR, Sentinel-1C/D, NISAR and ROSE-L (the NPL review, `reynolds2025fenvs`, recommends L-band).
- [EWS methods](07_ews_methods.md): recovery rates, forced systems, potential analysis for counting states, spatial EWS over pixel ensembles.
