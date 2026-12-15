# 09 Papers to download

One deduplicated list, compiled from section 8 of each theme note. Every DOI below was **checked against Crossref (or doi.org) on 14 December 2026**. Papers already filed in `Literature/` are marked in the hub: it resolves, and the title and first author match. That confirms the paper exists. It does **not** confirm what the notes say about its content: read before citing.

How to add them: drop PDFs into `Literature/Unsorted/` and run `/litsort`. Items marked *(report)* or *(abstract)* have no journal PDF; save the web page or PDF as it is. OA = an open-access copy was seen by the research agent (check).

**Filed papers** are in `Literature/`. What each says that matters for the proposal is in its `evidence` field in `library.json`: see it with `lit.py ev <key>`, or search it with `lit.py search <terms>`.

**Still to download by hand** (publishers or repositories block automated download):

- Lees et al. 2021, *STOTEN* (10.1016/j.scitotenv.2020.143312), the closest precursor. The Exeter repository refused automated download.
- Andersen et al. 2021, EGU21-9505 (FIRE BLANKET).
- Mahdiyasa et al. 2022, *Ecohydrology* (10.1002/eco.2361), via the Nottingham repository.
- Not open access: Hilbert et al. 2000.

Back to the [hub](README.md).

---

## Priority 1: read first (about 30)

### Closest precursors and competitors (read before anything else)

| Paper | DOI / link | Why | Note |
| --- | --- | --- | --- |
| Lees, Artz, Chandler, Aspinall, Boulton, Buxton et al. 2021, *Sci. Total Environ.* 761:143312 | 10.1016/j.scitotenv.2020.143312 | Sentinel-1 backscatter as a water-table proxy and drought-recovery resilience after 2018, at Flow Country, Peak District and Dartmoor. **The nearest external work.** OA (Exeter) | [02](02_hydrology_drought_carbon.md), [07](07_ews_methods.md) |
| Lees, Buxton, Boulton, Abrams & Lenton 2021, *Environ. Res. Commun.* 3:085003 | 10.1088/2515-7620/ac1a5f | Sentinel-2 recovery rate after heather burning or cutting on English moorland. OA | [01](01_fire.md), [03](03_vegetation_erosion.md) |
| Abrams, Huntingford, Petrovskii, Buxton, Millman, Boulton et al. 2026, *Rev. Geophys.* | 10.1029/2025RG000900 | Review of science needs for a biosphere tipping-point EWS. States the InSAR-over-peat gap (p.31) and names the funders (ESA PREDICT, ARIA AdvanTip) | [07](07_ews_methods.md) |
| Andersen et al. 2021, EGU21-9505 *(abstract)* | 10.5194/egusphere-egu21-9505 | FIRE BLANKET: land management, fire resilience, 2019 Flow Country fire | [01](01_fire.md) |
| Andersen, Fernandez-Garcia, Martin-Walker, Klein, Marshall, Large et al. 2024, *Fire Ecology* | 10.1186/s42408-024-00256-0 | 2019 Flow Country fire: wet bog resilient to low-severity fire, drained bog not. OA | [01](01_fire.md) |
| Marshall et al. 2019, EGU2019-4246 *(abstract)* | https://meetingorganizer.copernicus.org/EGU2019/EGU2019-4246.pdf | Our collaborators: InSAR and levelling recovery after the 2018 drought (~180 vs ~600 days); "thresholds beyond which blanket peatlands are not able to recover" | [02](02_hydrology_drought_carbon.md) |
| Islam, Bradley, Sowter et al. 2022, *Mires and Peat* | 10.19189/MaP.2021.OMB.StA.2356 | APSIS-InSAR range of vertical motion before 3 Irish peat slides. OA | [02](02_hydrology_drought_carbon.md), [06](06_satellite_data.md) |
| Walker, Boyd, Andersen & Large 2025, *Remote Sensing* | 10.3390/rs17213507 | Our collaborators: InSAR coherence vs soil moisture, water level and rain in the Flow Country, using open HyP3 processing. OA | [06](06_satellite_data.md) |
| NatureScot RR1356 (Large, Bradley et al. 2025) and RR1355; RR1344 (Large et al. 2025, landslide susceptibility) *(reports)* | nature.scot (fetch was blocked; download by hand) | National APSIS condition product (~680,000 ha, 8 years); peat-slide susceptibility at 20 Scottish sites | [02](02_hydrology_drought_carbon.md), [06](06_satellite_data.md) |
| Natural England JP062 (2025), "Using peat surface motion to map peatland condition" *(report)* | https://publications.naturalengland.org.uk/file/5760677820760064 | England-wide surface motion vs condition (UKCEH, UCD, Terramotion) | [06](06_satellite_data.md), [03](03_vegetation_erosion.md) |

### Motivation: recent fires

| Paper | DOI / link | Why |
| --- | --- | --- |
| Schoenecker, Baur, Kohli, Baker, Jones, Veraverbeke et al. 2026, *Nat. Geosci.* | 10.1038/s41561-026-01994-3 | Dava Moor 2025 "megafire": peat carbon losses. UEA eprint 103126 (OA) |
| Baker et al. 2026, Research Square preprint | 10.21203/rs.3.rs-10626235/v1 | Langdale Moor 2025: burn depth and carbon |
| Baker et al. 2025, *Environ. Res. Lett.* | 10.1088/1748-9326/adafc6 | Spikes in UK wildfire emissions driven by peatland fires |
| Naszarkowski et al. 2024, *Sci. Total Environ.* 931:172746 | 10.1016/j.scitotenv.2024.172746 | Severity drivers at 92 Scottish wildfires (dNBR) |

### Methods: satellite resilience and its pitfalls

| Paper | DOI | Why |
| --- | --- | --- |
| Smith, Traxl & Boers 2022, *Nat. Clim. Change* | 10.1038/s41558-022-01352-2 | AR(1) vs empirical recovery rate, globally: the validation logic we need |
| Smith & Boers 2023, *Nat. Ecol. Evol.* | 10.1038/s41559-023-02194-7 | Where optical resilience estimates are reliable (and an author correction: 10.1038/s41559-024-02410-y) |
| Smith et al. 2023, *Earth Syst. Dynam.* 14:173 | 10.5194/esd-14-173-2023 | Switching between sensors biases resilience estimates (Sentinel-1A/B/C/D) |
| Liu et al. 2026, *Sci. Adv.* | 10.1126/sciadv.aee1916 | Data gaps and outliers distort CSD-based resilience estimates (InSAR drought gaps) |
| Morr & Boers 2024, *Phys. Rev. X* | 10.1103/PhysRevX.14.021037 | Critical transitions in systems driven by red noise (weather forcing) |
| Clarke, Huntingford, Ritchie & Cox 2023, *Environ. Res. Lett.* 18:035006 (ROSA) | DOI not captured; NORA eprint 535448 | Ratio-of-spectra EWS, robust to forcing |
| Bathiany et al. 2024, *Surv. Geophys.* | 10.1007/s10712-024-09833-z | Review of EO resilience monitoring (no peat: a gap) |
| Clarke et al. 2026, *J. Phys. Complexity* | 10.1088/2632-072X/ae6217 | When spatial EWS beat temporal ones |
| Dakos et al. 2024, *Earth Syst. Dynam.* | 10.5194/esd-15-1117-2024 | Review of tipping detection; hindsight bias |

### Peat dynamics and bistability

| Paper | DOI | Why |
| --- | --- | --- |
| Hilbert, Roulet & Moore 2000, *J. Ecol.* | 10.1046/j.1365-2745.2000.00438.x | Peatlands as dynamical systems: the classic bistability model |
| Waddington et al. 2015, *Ecohydrology* | 10.1002/eco.1493 | Hydrological feedbacks in northern peatlands |
| Mahdiyasa et al. 2022, *Ecohydrology* (MPeat) | 10.1002/eco.2361 | Nottingham's coupled mechanical–ecohydrological peat model |
| Mahdiyasa et al. 2023, *Ecol. Model.* | 10.1016/j.ecolmodel.2023.110299 | Mechanical feedbacks and peat response to disturbance (including fire) |
| Evans et al. 2021, *Nature* | 10.1038/s41586-021-03523-1 | Water table controls GHG emissions: breakpoints |
| Kettridge et al. 2015, *Sci. Rep.* | 10.1038/srep08063 | A moderate water-table drop raises vulnerability to severe fire: the fire regime shift |
| van der Velde et al. 2021, *PNAS* | 10.1073/pnas.2101742118 | Emerging forest–peatland bistability in Europe |

### Data processing (for the open pipeline and gap 6)

| Paper | DOI | Why |
| --- | --- | --- |
| Hrysiewicz et al. 2024, *Remote Sens. Environ.* | 10.1016/j.rse.2024.114232 | InSAR displacement on peat validated against ground data. OA (NORA) |
| Maghsoudi et al. 2022, *RSE* | 10.1016/j.rse.2022.113022 | Phase bias in short multilooked interferograms, and its correction. OA |
| Zheng et al. 2022, *IEEE TGRS* | 10.1109/TGRS.2022.3167648 | Closure phase and systematic bias |
| Staniewicz et al. 2024, *JOSS* (dolphin) | 10.21105/joss.06997 | Open PS/DS phase-linking software |

### Restoration and monitoring (added from [05](05_restoration_policy.md))

| Paper | DOI | Why |
| --- | --- | --- |
| Mitchell et al. 2024/25, *J. R. Stat. Soc. C* | 10.1093/jrsssc/qlae060 | StAMP output: object-oriented data analysis of peat surface-motion time series. Our collaborators' statistics |
| Reynolds, Mota & Nightingale 2025, *Front. Environ. Sci.* | 10.3389/fenvs.2025.1685165 | NPL review of open satellite data for UK peat restoration monitoring (Valerie's institution) |
| Kreyling et al. 2021, *Nat. Commun.* | 10.1038/s41467-021-25619-y | Rewetting does not return drained fens to their old selves: hysteresis |
| Loisel & Gallego-Sala 2022, *Commun. Earth Environ.* | 10.1038/s43247-022-00547-x | Ecological resilience of restored peatlands to climate change |
| Allan et al. 2023/24, *Restor. Ecol.* | 10.1111/rec.14015 | Meta-analysis: time to recover vegetation by technique |
| Alderson et al. 2019, *STOTEN* | 10.1016/j.scitotenv.2019.02.095 | Trajectories of change in restored blanket peat (South Pennines) |

## Priority 2: soon

**Fire**
- Millard et al. 2022, *RSE*, 10.1016/j.rse.2022.113329: seasonally decomposed Sentinel-1 as a peat-fire vulnerability indicator (Canada).
- Naszarkowski et al. 2025, *Ecol. Evol.*, 10.1002/ece3.71791.
- Ivison et al. 2025, *Commun. Earth Environ.*, 10.1038/s43247-025-02746-8: a heatwave harmonised fuel-moisture drivers.
- Wilkinson et al. 2023, *Nat. Clim. Change*, 10.1038/s41558-023-01657-w.
- Wilkinson et al. 2020, *ERL*, 10.1088/1748-9326/aba7e8.
- Davies et al. 2016, *Phil. Trans. B*, 10.1098/rstb.2015.0342: the muirburn evidence debate.
- Labenski et al. 2024, *Ecol. Indic.*, 10.1016/j.indic.2024.100492.
- Little et al. 2024, *Fire Ecology*, 10.1186/s42408-024-00248-0.
- Huang & Rein 2015, *Int. J. Wildland Fire*, 10.1071/WF14178: critical moisture for peat smouldering.
- Millin-Chalabi et al. 2013, *IJRS*, 10.1080/01431161.2013.860658.

**Hydrology, drought, carbon**
- Rinne et al. 2020, *Phil. Trans. B*, 10.1098/rstb.2019.0517.
- Furukawa et al. 2025, *Ecohydrology*, 10.1002/eco.70158.
- Swindles et al. 2019, *Nat. Geosci.*, 10.1038/s41561-019-0462-z.
- Loisel et al. 2021, *Nat. Clim. Change*, 10.1038/s41558-020-00944-0.
- Gallego-Sala & Prentice 2013, *Nat. Clim. Change*, 10.1038/nclimate1672.
- Ferretto et al. 2019, *Reg. Environ. Change*, 10.1007/s10113-019-01550-3.
- Mahdiyasa et al. 2024 (MPeat2D), *Earth Surf. Dynam.*, 10.5194/esurf-12-929-2024.
- Helfter et al. 2015, *Biogeosciences*, 10.5194/bg-12-1799-2015 (Auchencorth Moss).
- Morris et al. 2015, *GRL*, 10.1002/2015GL066824.
- Howie & Hebda 2018, *Hydrol. Process.*, 10.1002/hyp.11622: bog breathing as a measure.
- Morton & Heinemeyer 2019, *Wetl. Ecol. Manag.*, 10.1007/s11273-019-09672-5.

**Vegetation, erosion, restoration**
- Andersen et al. 2017, *Restor. Ecol.*, 10.1111/rec.12415: progress and challenges of peatland restoration in Western Europe.
- Shuttleworth et al. 2019, *J. Hydrol. X*, 10.1016/j.hydroa.2018.100006.
- Menberu et al. 2016, *WRR*, 10.1002/2015WR018578: water-table changes after restoration (Finland, BACI).
- Wauchope et al. 2021, *TREE*, 10.1016/j.tree.2020.11.001: evaluating impact with time-series data (BACI, synthetic control).
- Gatis et al. 2023, *Sci. Rep.*, 10.1038/s41598-023-40285-4: Exmoor restoration and water storage.
- Eppinga et al. 2009, *Plant Ecol.*, 10.1007/s11258-007-9309-6.
- Dieleman et al. 2015, *GCB*, 10.1111/gcb.12643: *Sphagnum*-to-graminoid shift.
- Pilkington et al. 2021, *Ecol. Solut. Evid.*, 10.1002/2688-8319.12113 (*Molinia*).
- Evans & Lindsay 2010, *Clim. Res.*, 10.3354/cr00887: gullying turns sink into source.
- Trippier et al. 2021, JNCC Report 674 *(report)*, https://hub.jncc.gov.uk/assets/66e8cb57-0113-4eea-82d0-1c26b20513eb: Sentinel-2 bare-peat change.
- Artz et al. 2019, *STOTEN*, 10.1016/j.scitotenv.2018.12.327: Scottish peat condition from EO.
- Rietkerk et al. 2021, *Science*, 10.1126/science.abj0359: patterns can let systems evade tipping.
- Hancock et al. 2018, *Appl. Veg. Sci.*, 10.1111/avsc.12367: Flow Country restoration vegetation.
- Rydgren et al. 2025, *Ecol. Appl.*, 10.1002/eap.70138: recovery time of formerly afforested bog.
- Hughes et al. 2025, *J. Appl. Ecol.* 62:2357 (forest-to-bog BACI; DOI not found), https://pure.uhi.ac.uk/en/publications/hydrological-and-vegetation-change-during-peatland-restoration-at/. Data: Dryad 10.5061/dryad.qjq2bvqt2. Ask Andersen.

**Wildlife (motivation)**
- Carroll et al. 2015, *Nat. Commun.*, 10.1038/ncomms8851: water table → craneflies → birds.
- Wilson et al. 2014, *J. Appl. Ecol.*, 10.1111/1365-2664.12173: forest-edge effects on waders.

**EWS methods**
- Boers 2021, *Nat. Clim. Change*, 10.1038/s41558-021-01097-4: restoring-rate estimation.
- Nijp et al. 2019, *GCB*, 10.1111/gcb.14591: spatial EWS in real landscapes.
- Majumder et al. 2019, *Ecology*, 10.1002/ecy.2722: thresholds from spatial data.
- Lenton et al. 2022, *Phil. Trans. B*, 10.1098/rstb.2021.0383: a resilience-sensing system.
- Huntingford et al. 2026, EGUsphere, 10.5194/egusphere-2026-5606: process-informed EWS (open for comment until 19 January 2027).
- Du Plessis et al. 2026, arXiv:2610.01677: forecast skill of EWS.
- Dini et al. 2026, *NHESS*, 10.5194/nhess-26-863-2026: InSAR coherence precursors to slope failure.
- Das, Priyadarshana & Grebby 2023, arXiv:2302.00781: InSAR precursors of a tailings-dam failure.

**Satellite data**
- Alshammari et al. 2018, *Remote Sensing*, 10.3390/rs10071103.
- Alshammari et al. 2020, *JGR Biogeosci.*, 10.1029/2018JG004953.
- Tampuu et al. 2020, *Remote Sensing*, 10.3390/rs12101566.
- Cigna & Sowter 2017, *RSE*, 10.1016/j.rse.2017.05.016.
- Ansari, De Zan & Parizzi 2021, *IEEE TGRS*, 10.1109/TGRS.2020.3003421.
- Crosetto et al. 2026, *RSE*, 10.1016/j.rse.2026.115389 (EGMS decade).
- Mleczko et al. 2025, *RSE*, 10.1016/j.rse.2025.115009: tropical peat hydrology and C-band SBAS.
- Hoyt et al. 2020, *Nat. Geosci.*, 10.1038/s41561-020-0575-4.
- Williamson et al. 2026, *Sustain. Environ.*, 10.1080/27658511.2026.2735759: MRV of peat water table.
- Fibbi et al. 2026, *ESPL*: EGMS peat breathing across Great Britain (DOI to find).

## Priority 3: background and classics

See section 8 of each theme note. These include:

- the muirburn debate (Brown & Holden 2020; Ashby & Heinemeyer 2021);
- the savanna–forest bistability analogues (Staver et al. 2011; Hirota et al. 2011);
- DigiBog and Belyea;
- the InSAR method classics (Ferretti 2011; Hooper 2008; De Zan 2014; Zwieback 2016);
- the open InSAR tools (MintPy, LiCSBAS, LiCSAR papers);
- the forcing datasets (HadUK-Grid, ERA5-Land, COSMOS-UK);
- ML EWS (Bury 2021; Dablander & Bury 2022; Huang 2024);
- the EWS software (`ewstools` JOSS 10.21105/joss.05038; `kramersmoyal` JOSS 10.21105/joss.01693; R `Langevin` 10.32614/CRAN.package.Langevin).

## Not to cite

- Liu et al. 2026, *Geography and Sustainability*, 10.1016/j.geosus.2026.100531: **retracted** (journal page, seen 14 December 2026).

## Ask the collaborators rather than download

- FIRE BLANKET outputs and any unpublished InSAR-fire analysis (Andersen, Large, Marshall).
- Leverhulme Research Leadership Award outputs on blanket bog resilience and the 2018 drought (PI Andersen; Nottingham a partner).
- The follow-up paper to EGU2019-4246 (Marshall, Bradley).
- Hughes et al. 2025 and Hambley et al. 2019 (*Mires and Peat*; NORA 522756), the restored-forest carbon source-to-sink switch at 10–16 years (Andersen).
