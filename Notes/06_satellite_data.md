# 06 Satellite data for peat moorland regime-shift research

*Written 14 December 2026 by a research agent, following `_brief_for_agents.md`. Everything found online is **check before citing** unless it is marked "in library". Web searching ran out partway through (a session-wide limit), so some facts about data products in section 3 are marked **(unverified)** and should be checked before they go into the proposal.*

## 1. Summary

Over peat, InSAR is no longer done only by the Nottingham/UHI group. There are now independent validations in Wales (`hrysiewicz2024rse`, UCD with UKCEH), Ireland (`hrysiewicz2023rse`) and Estonia (`tampuu2020rs`; Tampuu et al. 2023), as well as Sentinel-1 backscatter proxies for the water table (Lees et al. 2021, *Sci. Total Environ.*; `toca2023rs`; `williamson2026sustenv`). In 2025–26, the free European Ground Motion Service (EGMS) began to be mined for peat signals across Great Britain and Ireland (EGU 2026 abstracts by Del Soldato et al. and Ahmad et al.).

Four results matter most for an EWS proposal:

1. **C-band InSAR fails exactly when the system is stressed.** In droughts, phase unwrapping breaks, coherence drops and motion is underestimated (`marshall2022rs`; `hrysiewicz2024rse`).
2. **Part of the "motion" signal may be soil-moisture phase, not displacement.** This is the "fading signal" or closure-phase bias (`ansari2021tgrs`; `zheng2022tgrs`; `maghsoudi2022rse`), and `hrysiewicz2023rse` suspects it over peat but could not quantify it.
3. **Coherence and backscatter are state variables in their own right.** Both track soil moisture and water table (`walker2025rs`, with Andersen and Large; `tampuu2020rs`; `toca2022ijrs`).
4. **The observing system itself has regime shifts.** Sentinel-1 revisit went from 12 to 6 days (2016), back to 12 (Sentinel-1B failure, 23 December 2021) and back to 6 after the commissioning phase of Sentinel-1C ended in May 2025 (`crosetto2026rse`, p.2). Free L-band from NISAR became public in July 2026.

*(our reading)* Together these give a strong "why now":

- an 11-year C-band record with a newly restored 6-day revisit;
- the first free, global, 12-day L-band time series;
- open phase-linking tools (dolphin, MiaplPy) that did not exist when ISBAS was designed;
- a clear methodological gap. Nobody has asked how processing choices, sampling changes and moisture phase bias create or hide the autocorrelation and variance trends that EWS rely on.

## 2. The regime shifts in this theme

This theme is about what the data can see, not about the ecology itself. Ecological regime shifts are covered in [fire](01_fire.md), [hydrology](02_hydrology_drought_carbon.md) and [vegetation](03_vegetation_erosion.md). Two kinds of shift matter here.

**(a) Peat regime shifts that satellites can observe**

| Shift (states) | Driver | Time-scale | Satellite expression | Evidence of nonlinearity |
| --- | --- | --- | --- | --- |
| Wet, "breathing" bog → stiff or degraded peat (loss of seasonal surface oscillation, onset of subsidence) | Drainage, burning, drought, erosion | Years to decades | InSAR amplitude and timing of seasonal motion. The Good / Stiff / Degrading classes in NatureScot RR1356 (`large2025naturescot`) | Condition classes are discrete in the classification, but whether the underlying dynamics are bistable is untested *(our reading)*. Marshall et al. found bimodal peak timing, citing `bradley2022esurf` (`marshall2022rs`, p.17) |
| Wet → dry surface after drought; recovery or non-recovery | Drought (2018 European drought) | Weeks to months, with multi-year lags | Backscatter, coherence and motion | Some marginal sites did not recover to pre-drought height after 2018, with "rates of recovery much lower than observed within pool system sub-sites" (`marshall2022rs`, p.10). Lees et al. (2021, *Sci. Total Environ.*) used drought recovery of a Sentinel-1 moisture proxy as a resilience measure |
| Intact → burned (vegetation removal; possible switch in peat hydrology) | Wildfire, muirburn | Abrupt event, then years of recovery | VV backscatter rose after the fire, but InSAR coherence and displacement did not change noticeably at Ballynafagh (`hrysiewicz2023rse`, preprint lines 46–48) | Event detection rather than a tipping point. See [fire](01_fire.md) |
| Stable slope → peat landslide (bog slide) | Loading, wetness, slope | A precursor period of years, then abrupt failure | High range of vertical surface motion (RVSM) "detectable up to two years in advance of failure" (`islam2022mires`, abstract) | A genuine abrupt transition with a satellite precursor. A strong candidate for EWS testing |
| Peat accumulation → net subsidence (sink → source) | Drainage, land use | Decades | Long-term InSAR velocity (Hoyt et al. 2020 in SE Asia; Del Soldato et al. EGU26 in GB; Ahmad et al. EGU26 in Ireland, about −3 mm/yr in both active and degraded bogs) | Mostly gradual trends. EWS are less relevant here except as background |

**(b) "Regime shifts" in the observing system that can mimic or mask EWS** *(our reading, from the facts in section 3)*

- **Revisit changes.** The lag-1 autocorrelation of a process sampled every 6 days is not comparable with one sampled every 12 days. For an Ornstein–Uhlenbeck process, $\rho(\Delta t)=e^{-\Delta t/\tau}$, so going from 12 to 6 days raises $\rho$ with no change in resilience. The Sentinel-1 record over the UK has at least four sampling regimes (section 3.1).
- **Missing data that depend on state.** Coherence-gated methods (ISBAS/APSIS keeps a pixel's interferograms only above a coherence threshold; see [ISBAS licensing note](../../InSAR/ISBAS_licensing.md)) drop dry, decorrelated epochs. The gaps are therefore correlated with the stress that EWS should detect.
- **Processing filters.** Temporal smoothing, the choice of interferogram network (maximum temporal baseline) and unwrapping all impose correlation structure. ISBAS settings for the Flow Country were: maximum temporal separation 1 year, coherence threshold 0.25 (`marshall2022rs`, p.6, as summarised in the [licensing note](../../InSAR/ISBAS_licensing.md)).
- **Moisture phase bias.** It depends on the temporal baseline and on the moisture history (`ansari2021tgrs`; Zwieback search results), so "motion" variance can partly reflect rainfall variability.

## 3. What satellites can see

### 3.1 Sentinel-1 C-band (backbone of the proposal)

**Mission record (sources given):**

| Period | Satellites and revisit | Source |
| --- | --- | --- |
| Oct 2014 – 2016 | Sentinel-1A only, 12-day | GEE catalogue shows GRD from 3 Oct 2014. The 1B launch in 2016 is from an ESA page (search snippet) |
| 2016 – 23 Dec 2021 | 1A + 1B, 6-day over Europe | 1B anomaly on 23 Dec 2021, mission declared over in Aug 2022: [ESA](https://www.esa.int/Applications/Observing_the_Earth/Copernicus/Sentinel-1/Mission_ends_for_Copernicus_Sentinel-1B_satellite) |
| Dec 2021 – 2025/26 | 1A only, 12-day | As above |
| 5 Dec 2024 | Sentinel-1C launched on Vega-C (VV25) | [ESA](https://esa.int/Applications/Observing_the_Earth/Copernicus/Sentinel-1/Double_win_for_Europe_Sentinel-1C_and_Vega-C_take_to_the_skies). Commissioning ended in May 2025, restoring the 6-day repeat (`crosetto2026rse`, p.2) |
| 4 Nov 2025 | Sentinel-1D launched on Ariane 6 (VA265) | [ESA](https://www.esa.int/Applications/Observing_the_Earth/Copernicus/Sentinel-1D_reaches_orbit_on_Ariane_6) |
| 17 Apr – 9 Jun 2026 | 1A + 1C + 1D, with 1D one day behind 1C (irregular sampling) | [CDSE, 1D user data opening](https://dataspace.copernicus.eu/node/3210); CDSE [orbital reconfiguration](https://dataspace.copernicus.eu/node/3949) |
| 9–23 Jun 2026 | 1C suspended while it was moved | [CDSE](https://dataspace.copernicus.eu/node/3949) |
| From 24 Jun 2026 | 1C + 1D, 6-day. The 6-day pattern is "shift[ed] ... by 1 day" relative to the 1A/1B timeline. 1A operations ended 29 Jun 2026 | [CDSE](https://dataspace.copernicus.eu/node/3949) |

**Observables and their pitfalls:**

- **Backscatter (GRD, σ⁰ / γ⁰), VV and VH, 10 m pixels.** Proxy for surface moisture and the water table:
  - `toca2023rs` (Forsinard): random forest R² = 0.66 for water-table depth.
  - `asmuss2019rs`: Spearman 0.45 on drained grassland peat; weak correlation below about 60 cm water-table depth.
  - Lees et al. (2021, *Sci. Total Environ.*): mean Pearson 0.77 across Dartmoor, the Peak District and the Flow Country.
  - `williamson2026sustenv`: water-table depth over 0–20 cm on a 400 ha raised bog.
  - In the lab, about 7 dB decrease for 17 cm drawdown (`toca2022ijrs`).
  - Pitfalls: vegetation phenology, incidence angle, standing water, and changes after burning (VV rises after fire, `hrysiewicz2023rse`). Available in Google Earth Engine (`COPERNICUS/S1_GRD`, dB, thermal-noise removed, terrain-corrected; [GEE catalogue](https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S1_GRD)). **GEE has no SLC or phase.**
- **InSAR displacement (from SLC).** Seasonal "bog breathing" of 10–40 mm, recovered at Welsh bogs with Pearson 0.8–0.9 against in-situ cameras and an RMSE of about 3.5 mm per measurement (`hrysiewicz2024rse`).
  - Pitfalls: phase ambiguity. Marshall et al. attribute drought-period errors to "the rate of subsidence exceeding the 1.2 cm maximum resolvable displacement between adjacent radar images" (`marshall2022rs`, p.6). InSAR "can only qualitatively replicate peat movement in the most dynamic parts of the peatland" in extreme drought (p.1).
  - Systematic underestimation by about 1–2 mm/yr outside drought (p.16).
  - Tampuu et al. (2023, Mires and Peat) found distributed-scatterer series underestimate large changes. Using 6/12-day consecutive pairs improved the correlation (rs = 0.82–0.93 in hummocks; search snippet).
- **InSAR coherence.**
  - `walker2025rs` (Munsary and Knockfin Heights, 2015–2024): coherence follows soil moisture most strongly in spring and summer (R² up to 0.83). Its relationship with water level is weaker and often out of phase.
  - `tampuu2020rs`: coherence is preserved for more than six months in open bog and drops in dry summers.
  - `hrysiewicz2023rse`: "InSAR coherence is directly related to the change in soil moisture, with large changes causing coherence decrease or loss" (preprint lines 44–45).
  - *(our reading)* Coherence is usually thrown away as a quality mask. It may be the most EWS-friendly observable, because it exists for every pair and every pixel, including in droughts.
- **Closure phase / phase bias.** Non-zero closure phase signals moisture or vegetation processes that are not consistent in time (`zheng2022tgrs`). Short-baseline, multilooked interferograms carry a "fading signal" bias that can reach 6.5 mm/yr on Sentinel-1 (`ansari2021tgrs`, Table I). `maghsoudi2022rse` (Leeds/COMET) correct it empirically. Over peat, `hrysiewicz2023rse` found no significant closure phases but large phase residuals mapping "perfectly to the spatial extent of the bog". They suggest the phase "interpreted as displacement could therefore include part of unobserved soil moisture phase", causing underestimated oscillation amplitudes (preprint lines 636–644).
  - *(our reading)* For EWS this matters twice. A moisture-driven phase has its own memory (soil drying time), which would be read as peat "motion" autocorrelation. Short-baseline networks (as in ISBAS) are the ones most affected.

### 3.2 InSAR processing approaches and open tools

| Tool / product | What it is | Peat relevance and pitfalls | Source |
| --- | --- | --- | --- |
| ISBAS / APSIS (Nottingham, Terra Motion) | Intermittent SBAS that keeps pixels coherent in only some interferograms | Used for all Nottingham/UHI peat work, NatureScot RR1356 and Natural England JP062. Proprietary; see [ISBAS_licensing.md](../../InSAR/ISBAS_licensing.md). Original method in Sowter et al. (2013); precision vs intermittent coherence in Cigna & Sowter (2017) | DOIs in section 4 |
| StaMPS (+ SNAP2StaMPS) | PS and small-baseline MTI (Hooper 2004, 2008). SNAP2StaMPS is a SNAP→StaMPS bridge (Delgado Blasco et al. 2019) | PS density over bog expected to be low. MATLAB dependency **(unverified)** | 10.1029/2004GL021737; 10.1029/2008GL034654; 10.3390/rs11020129 |
| ISCE2 / ISCE3 (JPL) | Interferometric processors. ASF HyP3 burst InSAR uses ISCE2 | ISCE3 status and Sentinel-1 workflow **(unverified)** | [ASF HyP3 docs](https://hyp3-docs.asf.alaska.edu/guides/burst_insar_product_guide/) |
| ASF HyP3 | On-demand cloud InSAR: GAMMA full-scene or ISCE2 bursts (up to 15 contiguous bursts), with an SBAS pair-selection tool. Products kept for 14 days | `walker2025rs` used HyP3 (plugin v7.7.1) for Flow Country coherence. *(our reading)* This shows an open route already used inside the group | [HyP3 products](https://hyp3-docs.asf.alaska.edu/products/) |
| MintPy | Open SBAS time-series from unwrapped stacks (ISCE, ARIA, FRInGE, HyP3, GMTSAR, SNAP, GAMMA). GPLv3+. Yunjun et al. 2019. `zheng2022tgrs` say its closure-phase bias correction is in MintPy (search snippet; the README fetched did not show it) | Needs unwrapped interferograms, so it inherits unwrapping failures in drought | [GitHub](https://github.com/insarlab/MintPy) |
| MiaplPy (Miami) | Full-resolution phase linking for both distributed and persistent scatterers (Mirzaee et al. 2023). Per the dolphin paper, a superset of FRInGE | Phase linking uses all pairs, which reduces short-baseline bias (`ansari2021tgrs`). Untested on peat *(as far as found)* | [GitHub](https://github.com/insarlab/MiaplPy) |
| dolphin (JPL / OPERA) | Large-scale PS/DS phase linking in Python. Engine for OPERA DISP-S1. `staniewicz2024joss`. Sequential and compressed-SLC near-real-time mode (arXiv 2511.12051) | The best candidate core for an open peat pipeline *(our reading)*. Licence listed as "other" (check) | [GitHub](https://github.com/isce-framework/dolphin) |
| FRInGE (JPL) | Full-resolution InSAR with generalised eigenvectors (AGU 2019; NASA software NPO-51454-1) | Superseded in practice by MiaplPy and dolphin | [ADS](https://ui.adsabs.harvard.edu/abs/2019AGUFM.G11B0514F) |
| PyGMTSAR | Python wrapper of GMTSAR: SBAS and PSI. BSD-3. "New development continues in InSAR.dev" | A possible lightweight route; future maintenance uncertain | [GitHub](https://github.com/AlexeyPechnikov/pygmtsar) |
| ESA SNAP | Standard ESA toolbox for coregistration and interferograms | Not checked for peat **(unverified)** | — |
| COMET LiCSAR + LiCSBAS | Automatic Sentinel-1 interferograms and coherence at about 100 m (0.001°), processed on JASMIN. Priorities: Alpine–Himalayan belt, East African Rift, volcanoes. LiCSBAS is its open time-series package | **UK coverage not confirmed.** The LiCSAR paper does not mention the UK, and COMET "unable to allocate processing resources for external requests as a matter of course". 100 m is coarse for pools and hummocks | Lazecký et al. 2020; Morishita et al. 2020; [COMET portal](https://comet.nerc.ac.uk/comet-lics-portal/) |
| OPERA DISP-S1 (NASA/JPL) | 30 m Sentinel-1 displacement from 2016. **North America only** (USA, territories, Canada, Mexico to Panama) | Not available for the UK. Useful as a reference implementation and for validation analogues (e.g. Canadian peat) | [Earthdata](https://www.earthdata.nasa.gov/data/catalog/asf-opera-l3-disp-s1-v1-1) |
| EGMS (Copernicus Land) | PSI/DS products: Basic (L2A), Calibrated (L2B, 20 m, GNSS-calibrated) and Ortho (L3, 100 m, vertical and east-west). Annual updates over rolling 5-year windows (2018–22, 2019–23; the portal now lists 2020–24 and 2020–25 releases). **UK covered** (the "27 EU Member States + the United Kingdom, Norway and Iceland") | Coverage "not continuous ... most dense coverage in towns". Already used for GB peat (Del Soldato et al. EGU26; Fibbi et al. ESPL 2026) and Irish bogs (Ahmad et al. EGU26). *(our reading)* The 5-year windows are re-processed each year, so releases are not one continuous series, and the PSI point selection over bog is unknown | [Copernicus](https://www.copernicus.eu/en/node/9077); [EEA catalogue](https://sdi.eea.europa.eu/catalogue/srv/api/records/943e9cbb-f8ef-4378-966c-63eb761016a9); [EGMS](https://egms.land.copernicus.eu/); `crosetto2026rse` |

**Distributed-scatterer theory (classics):** SqueeSAR (Ferretti et al. 2011), CAESAR (Fornaro et al. 2015) and the Sequential Estimator (Ansari et al. 2017). The SBAS original is Berardino et al. (2002).

### 3.3 L-band and other SAR

- **Why L-band over vegetated peat.** Longer wavelength means more penetration and less decorrelation. The ambiguity limit is also larger, so drought subsidence would be less likely to exceed it *(our reading of `marshall2022rs`, p.16)*. Marshall et al. suggest L-band "can measure larger scale motion, but this is currently costly and comes at the expense of reduced sensitivity at lower rates of ground motion" (p.16).
  - In the tropics, PALSAR-2 L-band gave higher and more accurate subsidence rates than Sentinel-1 (Umarhadi et al., search snippet: 2.65 vs 1.41 cm/yr).
  - Hoyt et al. (2020) used ALOS-1 L-band to map subsidence over 2.7 Mha of SE Asian peat (2007–2011, 90 m).
- **NISAR** (NASA–ISRO; L-band and S-band). Launched 30 July 2025, 12-day repeat, ascending and descending. Science operations from early January 2026. **Public L-band products released 20 July 2026** for acquisitions from 17 June 2026, with "the full science record ... expected to be available by the end of 2026" ([ASF notice, 21 July 2026](https://asf.alaska.edu/notices/nisar-l-band-data-now-publicly-available/)). Free. S-band via ISRO Bhoonidhi.
  - UK acquisition modes not checked: see the observation-plan KMZ files on the [ASF NISAR docs](https://nisar-docs.asf.alaska.edu/observation-plan/) **(unverified for the UK)**.
- **ALOS-2 / ALOS-4 (PALSAR-3).** ALOS-4 launched 1 July 2024 (H3 F3). The JAXA Q&A says ALOS-4 wide-area data are **paid**, unlike ALOS-2 (search snippet, translated). No API.
- **SAOCOM-1 (L-band, Argentina).** Over Europe, distribution is exclusive to ASI through the ASI SAOCOM Data Hub ([ESA](https://earth.esa.int/eogateway/catalog/saocom-data-products)).
- **ROSE-L (Copernicus L-band).** Two satellites at 693 km, planned launch 2028 ([SentiWiki](https://sentiwiki.copernicus.eu/web/rose-l)). Current schedule **(unverified)**.
- **Biomass (ESA, P-band).** Launched 29 April 2025, but **acquisitions over Europe and North America are barred** by the US Space Object Tracking Radar ([ESA](https://earth.esa.int/eogateway/missions/biomass/description)). Not usable for UK peat.
- **Harmony (ESA EE10).** Two passive companions to a Sentinel-1, launch targeted for 2029 (ESA 2022 announcement) **(current date unverified)**.
- **Commercial X-band (ICEYE, Capella, COSMO-SkyMed, TerraSAR-X).** Not researched (search limit). X-band decorrelates fastest over vegetation **(unverified for peat)**. Costly; no long archive over UK moorland is known.

### 3.4 Optical, thermal, LiDAR

Not researched in depth (search limit). The key facts below are marked unverified unless a source is given.

- **Sentinel-2 MSI.** 10–20 m, 5-day revisit with two satellites, from 2015/2017 **(unverified)**. Vegetation indices (NDVI, NDWI/NDMI), burn severity (dNBR), and fire dating together with S1 (`hrysiewicz2023rse` used S2 and S1 to date the 2019 Ballynafagh fire). Cloud cover over northern peatlands makes sampling irregular (`toca2022ijrs`, Introduction).
- **Landsat 4/5/7/8/9.** 30 m, 16-day per satellite, continuous TM-class record from the mid-1980s **(unverified)**. *(our reading)* This is the only 40-year satellite baseline for vegetation regime shifts (Calluna, Molinia, bare peat) and the natural dataset for vegetation-resilience EWS, following global studies (Verbesselt et al. 2016; `smith2022natclim`; Forzieri et al. 2022). See [EWS methods](07_ews_methods.md) and [vegetation](03_vegetation_erosion.md).
- **MODIS / VIIRS.** Daily, 250 m–1 km; active fire, burned area and land surface temperature (LST). MODIS from 2000 **(unverified)**. The EGU 2026 blind test compared with MODIS-based fire products (`sudakow2026egu`).
- **ECOSTRESS** (on the ISS, since 2018). Thermal and evapotranspiration at about 70 m ([JPL](https://ecostress.jpl.nasa.gov/)). The ISS orbit may limit or exclude northern Scotland **(unverified)**.
- **LiDAR.**
  - Environment Agency National LiDAR Programme: 1 m DTM/DSM of all England in 302 blocks, flown in winters Jan 2017 – Feb 2023, with repeat surveys of some blocks only. Open Government Licence ([data.gov.uk](https://www.data.gov.uk/dataset/f0db0249-f17b-4036-9e65-309148c97ce4/national-lidar-programme)).
  - Scottish Remote Sensing Portal (JNCC / Scottish Government): LiDAR phases and coverage not checked **(unverified)** ([portal](https://remotesensingdata.gov.scot/)).
  - Use: microtopography, gullies, erosion, and the baseline for subsidence. Repeat surveys give decadal change, not EWS-grade time series.
- **UAV** (multispectral, thermal, LiDAR): site-scale validation of pixel heterogeneity. Marshall et al. note InSAR pixels mix microforms (`marshall2022rs`, p.16).

### 3.5 Forcing and in-situ data (needed for "forced" EWS)

| Dataset | What | Resolution / record | Status |
| --- | --- | --- | --- |
| HadUK-Grid (Met Office) | Gridded temperature, precipitation, sunshine, humidity, wind, etc. | 1 km; daily to annual; 1836–present (start varies by variable) | [Met Office](https://www.metoffice.gov.uk/research/climate/maps-and-data/data/haduk-grid/haduk-grid); Hollis et al. 2019, 10.1002/gdj3.78. Hosted on CEDA **(unverified)** |
| ERA5-Land (ECMWF) | Reanalysis land variables, including four soil-moisture layers (0–7, 7–28, 28–100, 100–289 cm) | 0.1° (about 9 km), hourly, Jan 1950–present, updated daily | [CDS](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-land); Muñoz-Sabater et al. 2021, 10.5194/essd-13-4349-2021. *(our reading)* Its soil model does not represent peat hydrology well; treat it as forcing, not as state |
| CHESS-met (UKCEH) | 1 km daily meteorology for land-surface modelling | **(unverified)**: resolution, record and latest year not checked | — |
| COSMOS-UK (UKCEH) | Cosmic-ray soil-moisture and hydrometeorology network | Cooper et al. 2021 ESSD, 10.5194/essd-13-1737-2021. Which sites are on peat (e.g. Moor House, Glensaugh) **(unverified)**; the API is at cosmos-api.ceh.ac.uk | — |
| Met Office rain radar (Nimrod, 1 km / 5 min) | Precipitation at storm scale, via CEDA | **(unverified)** | — |
| In-situ peat motion | Precise levelling, Flow Country 2017–2019 (`marshall2022rs`); peat cameras (Evans et al. 2021, *Front. Environ. Sci.*, cited in `hrysiewicz2023rse`); over 100 peat cameras in England (UKCEH presentation, search snippet) | Validation | — |
| Peat condition labels | NatureScot RR1356 (`large2025naturescot`) Good / Stiff / Degrading classes, from 8 years of APSIS over about 680,000 ha, with open download | [data.gov.uk](https://www.data.gov.uk/dataset/f3e4655b-aae2-48f0-8bc2-b7d76693fee2/peatland-condition-and-change-detection-from-insar-derived-surface-motion-time-series-rr1356) | Licence terms to check |

### 3.6 Compute and platforms

- **Google Earth Engine.** Sentinel-1 GRD only, no SLC (catalogue checked). Suits backscatter EWS, Sentinel-2 and Landsat.
- **Copernicus Data Space Ecosystem (CDSE).** Sentinel-1 SLC (Europe and the world, Oct 2014–present) and GRD. **Burst-level SLC download through OData**. GRD older than a year has deferred availability; the COG_SAFE archive is available immediately ([CDSE](https://dataspace.copernicus.eu/explore-data/data-collections/sentinel-data/sentinel-1)). *(our reading)* Burst access avoids downloading full scenes of hundreds of GB for a 400 km² site.
- **ASF DAAC / HyP3.** Sentinel-1 SLC and bursts, NISAR L-band, ALOS archive, and on-demand InSAR (section 3.2).
- **JASMIN / CEDA (UK).** LiCSAR runs on JASMIN-CEMS (COMET portal); Lawrence et al. 2013 describe JASMIN. *(our reading)* This is a natural NERC-funded home for an open peat pipeline. Access terms for non-NERC partners (NPL, OU) **(unverified)**.

## 4. Key literature

| Paper (authors, year, journal) | DOI/link | Why it matters | read | OA | in library? |
| --- | --- | --- | --- | --- | --- |
| `hrysiewicz2023rse` (Hrysiewicz, Holohan, Donohue & Cushnan 2023, *RSE*) | 10.1016/j.rse.2023.113516 | Ballynafagh bog: coherence controlled by soil-moisture change; wildfire changed VV backscatter but not InSAR; suspected moisture phase in "displacement" | full text (evidence) | yes (EarthArXiv) | yes |
| `marshall2022rs` (Marshall et al. 2022, *Remote Sensing*) | 10.3390/rs14020336 | Levelling vs APSIS in the Flow Country; drought unwrapping failure (1.2 cm limit); 1–2 mm/yr underestimation | full text (evidence) | yes | yes |
| `toca2022ijrs` (Toča et al. 2022, *IJRS*) | 10.1080/01431161.2022.2131478 | Lab C-band: phase and amplitude near-linear with water table (118°, 7 dB for 17 cm drawdown) | full text (evidence) | yes | yes |
| `toca2023rs` (Toča et al. 2023, *Remote Sensing*) | 10.3390/rs15071900 | S1 backscatter → water table at Forsinard (RF, R² 0.66) | full text (evidence) | yes | yes |
| `asmuss2019rs` (Asmuß et al. 2019, *Remote Sensing*) | (see library) | S1 σ⁰ vs water table at 60 wells; limits for deep water tables | full text (evidence) | yes | yes |
| `hrysiewicz2024rse` (Hrysiewicz, Williamson, Evans, Jovani-Sancho et al. 2024, *RSE* 311:114232) | 10.1016/j.rse.2024.114232 | Best non-ISBAS validation: Welsh bogs, mixed long and short baselines, cameras; r 0.8–0.9; worse in drought | full text (evidence) | yes ([NORA](https://nora.nerc.ac.uk/id/eprint/537682/)) | yes |
| `walker2025rs` (Walker, Boyd, Andersen & Large 2025, *Remote Sensing* 17:3507) | 10.3390/rs17213507 | Coherence vs soil moisture, water level and rain in the Flow Country 2015–24; uses open HyP3. **Our collaborators** | full text (evidence) | yes | yes |
| Lees, Artz, Chandler, Aspinall, Boulton, Buxton, Cowie & Lenton 2021, *Sci. Total Environ.* 761:143312 | 10.1016/j.scitotenv.2020.143312 | S1 water-table proxy (r 0.77) and **drought recovery as resilience** after 2018: closest precursor to SAR-based resilience | search snippet | yes ([Exeter](https://ore.exeter.ac.uk/repository/handle/10871/123898)) | no |
| `alshammari2018rs` (Alshammari et al. 2018, *Remote Sensing* 10:1103) | 10.3390/rs10071103 | ISBAS on ERS (1992–2000) and S1 (2015–16) in the Flow Country: trends right, magnitudes uncertain; a 1990s baseline | full text (evidence) | yes | yes |
| Alshammari et al. 2020, *JGR Biogeosciences* 125 | 10.1029/2018JG004953 | Surface-motion characteristics separate peat condition classes | search snippet | ? | no |
| `islam2022mires` (Islam et al. 2022, *Mires and Peat* 28:21) | 10.19189/MaP.2021.OMB.StA.2356 | RVSM high up to 2 years before three Irish peat landslides: **a satellite precursor to an abrupt transition** | full text (evidence) | yes | yes |
| `tampuu2020rs` (Tampuu, Praks, Uiboupin & Kull 2020, *Remote Sensing* 12:1566) | 10.3390/rs12101566 | Coherence persists for more than 6 months in open bog and falls in dry summers; relation to water table | full text (evidence) | yes | yes |
| Tampuu et al. 2023, *Mires and Peat* | [DOAJ](https://doaj.org/article/652026d8f09843ca8ec64d41327b4537) (DOI not found) | Consecutive 6/12-day S1 pairs vs levelling, two Estonian bogs; underestimates large changes | search snippet | yes | no |
| Fiaschi, Holohan, Sheehy & Floris 2019, *Remote Sensing* 11:348 | 10.3390/rs11030348 | First S1 multi-temporal InSAR in Ireland; related Clara Bog work found up to 1–2 cm/yr subsidence (AGU 2019) | search snippet | yes | no |
| Hoyt, Chaussard, Seppalainen & Harvey 2020, *Nature Geoscience* 13:435 | 10.1038/s41561-020-0575-4 | L-band ALOS InSAR subsidence over 2.7 Mha of SE Asian peat → CO₂ emissions; landmark | search snippet | author version ([NSF PAR](https://par.nsf.gov/servlets/purl/10174385)) | no |
| `mleczko2025rse` (Mleczko et al. 2025, *RSE* 331:115009) | 10.1016/j.rse.2025.115009 | C-band SBAS efficacy depends on hydrological state (wet-season flooding kills coherence); 34–60% coverage | full text (evidence) | ? | yes |
| Umarhadi et al. (2022?), *Sci. Total Environ.* | [IIASA](https://pure.iiasa.ac.at/17643) (DOI not verified) | PALSAR-2 SBAS in tropical peat; C-band coverage limited by decorrelation | search snippet | yes (IIASA PDF) | no |
| Sowter et al. 2013, *Remote Sensing Letters* | 10.1080/2150704X.2013.823673 | Original ISBAS method (prior art for the patent) | metadata only | ? | no |
| Cigna & Sowter 2017, *RSE* 202:177 | 10.1016/j.rse.2017.05.016 | Intermittent coherence vs precision of ISBAS velocities (ERS, UK): uncertainty model for gated pixels | metadata only | ? | no |
| `ansari2021tgrs` (Ansari, De Zan & Parizzi 2021, *IEEE TGRS* 59:1285) | 10.1109/TGRS.2020.3003421 | "Fading signal": systematic bias in short-baseline multilooked interferograms (up to 6.5 mm/yr) | full text (evidence) | ? | yes |
| `zheng2022tgrs` (Zheng, Fattahi, Agram, Simons & Rosen 2022, *IEEE TGRS* 60:5226611) | 10.1109/TGRS.2022.3167648 | Closure phase → estimate and correct systematic bias; in MintPy | full text (evidence) | yes ([Caltech](https://authors.library.caltech.edu/records/ksehb-esr90)) | yes |
| `maghsoudi2022rse` (Maghsoudi, Hooper, Wright, Lazecký & Ansari 2022, *RSE* 275:113022) | 10.1016/j.rse.2022.113022 | Empirical correction of phase bias for S1 (Leeds/COMET) | full text (evidence) | yes (CC BY) | yes |
| De Zan, Parizzi, Prats-Iraola & López-Dekker 2014, *IEEE TGRS* 52:418 | 10.1109/TGRS.2013.2241069 | Physical model of soil-moisture phase in InSAR | metadata only | ? | no |
| Zwieback et al. 2016, *IEEE TGRS* | 10.1109/TGRS.2016.2569435 | Statistical phase-closure test for non-displacement signals (high latitudes) | metadata only | ? | no |
| Mirzaee, Amelung & Fattahi 2023, *Computers & Geosciences* 171:105291 | 10.1016/j.cageo.2022.105291 | MiaplPy: open phase linking (DS + PS) | search snippet | yes (author PDF) | no |
| `staniewicz2024joss` (Staniewicz et al. 2024, *JOSS* 9:6997) | 10.21105/joss.06997 | dolphin: scalable open PS/DS phase linking behind OPERA | full text (evidence) | yes | yes |
| Yunjun, Fattahi & Amelung 2019, *Computers & Geosciences* 133:104331 | 10.1016/j.cageo.2019.104331 | MintPy: open SBAS time series | metadata only | ? | no |
| Lazecký et al. 2020, *Remote Sensing* 12:2430 | 10.3390/rs12152430 | LiCSAR: automatic S1 interferograms and coherence at about 100 m on JASMIN | abstract (MDPI) | yes | no |
| `crosetto2026rse` (Crosetto et al. 2026, *RSE* 339:115389) | 10.1016/j.rse.2026.115389 | EGMS: a decade of S1, the products, and plans for a global service with L-band | full text (evidence) | yes ([NORA](https://nora.nerc.ac.uk/id/eprint/541547/)) | yes |
| `williamson2026sustenv` (Williamson et al. 2026, *Sustainable Environment* 12:2735759) | 10.1080/27658511.2026.2735759 | S1 backscatter → water table → GHG MRV on a raised bog (UKCEH) | full text (evidence) | yes ([NORA](https://nora.nerc.ac.uk/id/eprint/542673/)) | yes |
| Millard & Richardson 2018, *RSE* 206:123 | 10.1016/j.rse.2017.12.011 | Separates vegetation and soil-moisture contributions to C-band polarimetric response on peat (Canada) | metadata only | ? | no |

**Reports and conference abstracts (grey literature):**

- `large2025naturescot` (Large, Bradley, Mitchell et al. 2025), **NatureScot RR1356**. Eight years of APSIS over about 680,000 ha, with Good / Stiff / Degrading classes. [NatureScot](https://www.nature.scot/doc/naturescot-research-report-1356-application-surface-motion-remote-sensing-quantify-condition-and). Full text (evidence).
  - Also RR1344 (`large2025naturescotb`; peat landslide susceptibility from RVSM, 20 sites), RR1355 (`mitchell2025naturescot`; summary of surface-motion methods) and RR1269 (`marshall2021naturescot`).
- `williamson2025naturalengland` (Williamson et al. 2025), **Natural England JP062** "Using peat surface motion to map peatland condition". UKCEH, UCD and Terramotion. Concludes none of the methods tested is a ready-to-operate national solution; first England-wide report of peat surface motion. [NE](https://publications.naturalengland.org.uk/file/5760677820760064). Full text (evidence).
- Del Soldato, Fibbi, Poggi & Medici, **EGU26-19543**. EGMS 2019–23 + PCA + k-means to find peat "breathing" and subsidence across GB (Hatfield Moors, New Forest). [EGU](https://meetingorganizer.copernicus.org/EGU26/EGU26-19543.html). Abstract read. A related paper is Fibbi et al. 2026, *ESPL* ([UniFi PDF](https://flore.unifi.it/retrieve/66553091-e46d-4a49-84a6-b3bcc83e2b8b/Fibbi%20et%20al%20ESPL%202026.pdf), search snippet; title not checked; DOI 10.1002/esp.70339).
- Ahmad, Habib & Liu, **EGU26-21222**. EGMS 2019–23, 52 paired active and degraded Irish raised bogs; about −3 mm/yr in both. Abstract read.
- Khouakhi, Patil, Girkin & Holman, **EGU26-10244**. S1 InSAR 2015–25 over the Great Fen (Cambridgeshire), restored vs undrained. Abstract read.
- Zhou 2013, PhD thesis, University of Glasgow. InSAR of UK upland and tropical peat, C- and L-band. [theses.gla.ac.uk/4875](https://theses.gla.ac.uk/4875). Search snippet.

## 5. Who is working on this

| Group | Focus | Relation to us |
| --- | --- | --- |
| Nottingham / UHI / Terra Motion (Large, Bradley, Boyd, Walker, Andersen; earlier Alshammari, Marshall, Islam; Sowter at Terra Motion) | APSIS peat condition, NatureScot national products, coherence (`walker2025rs`, with HyP3) | Our collaborators. Their open-tool use (HyP3) eases the open-pipeline discussion |
| UCD / iCRAG (Hrysiewicz, Holohan) + UKCEH (Evans, Williamson, Jovani-Sancho) + Terramotion | Independent InSAR validation with peat cameras (Wales, Ireland); Natural England JP062; S1 water-table MRV | The strongest independent InSAR-peat group in these islands. A potential partner for validation data (cameras); competitor for England-wide mapping |
| Exeter Global Systems Institute (Lees, Boulton, Lenton) + James Hutton Institute (Artz) | S1 water-table proxy and drought-recovery resilience (Lees et al. 2021) | **Closest to the EWS angle**. Boulton and Lenton work on resilience and EWS from satellite data. Potential partner or competitor; check for current grants **(unverified)** |
| Reading / Hutton (Toča, Morrison, Quaife, Artz, Gimona) | Lab and field C-band backscatter and phase vs water table | Physics of the signal. Potential partner |
| Florence (Del Soldato, Fibbi) | EGMS-based peat detection across GB | Competitor for "free product" peat mapping; no EWS |
| UCD / TCD / Rostock (Ahmad, Habib, Liu) | EGMS on Irish raised bogs | Same as above |
| Cranfield (Khouakhi, Holman) + Nottingham (Girkin) | InSAR over lowland fen restoration | Lowland, not moorland |
| Estonia / Aalto (Tampuu, Praks, Kull) | Coherence and DS InSAR vs levelling on raised bogs | Methods analogue |
| Thünen Institute (Bechtold, Tiemeyer, Asmuß) | S1 / S2 / SMAP water-table products for German peat (EGU25-15948) | Data-product analogue |
| Leeds COMET (Hooper, Wright, Lazecký, Maghsoudi) | LiCSAR on JASMIN, phase-bias correction (ESA project May 2023 – Oct 2024, search snippet) | **Key partner** for open processing and bias correction at UK scale |
| JPL / OPERA (Fattahi, Staniewicz, Agram), Miami (Amelung, Mirzaee) | dolphin, MiaplPy, MintPy, DISP-S1 | Tool providers |
| DLR (De Zan, Ansari) and Alaska Fairbanks (Zwieback) | Moisture phase, closure phase, fading signal | Theory of the non-deformation phase |
| MIT / Oregon (Hoyt, Harvey, Chaussard) | L-band tropical peat subsidence | Analogue; the NISAR era |

## 6. Gaps

1. **No open, validated InSAR pipeline for UK blanket bog.** National peat products rest on proprietary APSIS (RR1356 uses Terra Motion; JP062 includes Terramotion). The JP062 report (`williamson2025naturalengland`, p.6) says open-source InSAR maps do not fully meet the need. *(Source: NatureScot RR1356 page (`large2025naturescot`) and `williamson2025naturalengland`; [licensing note](../../InSAR/ISBAS_licensing.md).)*
2. **The moisture phase bias over peat is unquantified.** `hrysiewicz2023rse` (lines 647–649) calls for it to "be quantified" against in-situ displacement. The search found no peat-specific quantification.
3. **C-band InSAR is least reliable during droughts, when resilience is tested** (`marshall2022rs`, p.6 and p.17; `hrysiewicz2024rse`). EWS from motion alone would have data missing exactly at the stress points.
4. **No study treats Sentinel-1's sampling changes (6/12/6-day; three-satellite interlude in 2026) as a confounder for autocorrelation-based indicators.** *(our reading; nothing found.)*
5. **Coherence, closure phase and backscatter are used as masks or proxies, but never as joint state variables for resilience.** `walker2025rs` and `tampuu2020rs` stop at correlation with soil moisture.
6. **Recovery-rate resilience from SAR has been done for one drought (2018) on three areas** (Lees et al. 2021). It has not been done across the full 2015–2026 record, for multiple shocks, or against restoration status.
7. **L-band has not been tested on temperate blanket bog.** Marshall et al. suggest it (p.16); tropical results favour it (Umarhadi; Hoyt). NISAR data have been public since July 2026, but we found no NISAR peat study.
8. **EGMS, ISBAS/APSIS and open DS methods have not been cross-compared over the same UK bogs.** The EGMS point density over blanket bog is unknown. *(our reading; Del Soldato et al. and Ahmad et al. use EGMS without such a comparison, as far as their abstracts show.)*
9. **The fire-detection claim needs reconciling.** `hrysiewicz2023rse` found a wildfire did not noticeably affect InSAR coherence or displacement on a raised bog, whereas `sudakow2026egu` located a fire from InSAR series. *(our reading: this needs an explanation, e.g. blanket vs raised bog, fire severity, or which statistic responded.)*

## 7. Candidate research directions

**D1. An "EWS-grade" open InSAR pipeline for peat, with uncertainty and bias budgets.**

- **Question:** can open phase linking (dolphin or MiaplPy on CDSE bursts, ISCE-based coregistration) match APSIS over the Flow Country and Bodmin Moor? Can it deliver evenly sampled motion, coherence and closure-phase series with per-epoch uncertainty?
- **Data:** S1 SLC bursts 2015–2026 (CDSE/ASF); Marshall levelling; peat cameras (via UKCEH/UCD); NatureScot classes.
- **Method:** phase linking vs SBAS vs EGMS vs APSIS. Correct closure-phase bias (`zheng2022tgrs`; `maghsoudi2022rse`). Then test EWS on synthetic series pushed through each processing chain, to see how much autocorrelation the processing itself creates.
- **Why this team:** Livina's NPL metrology (traceable uncertainty) is unusual in InSAR. Nottingham/UHI hold the validation data.
- **Risks:** IP sensitivity with APSIS (frame it as an open alternative validated against APSIS); compute (JASMIN); low coherence over bog in summer.

**D2. Multi-observable resilience: motion + coherence + backscatter + closure phase as one state vector.**

- **Question:** does the forced-response memory of the peat surface (after removing rainfall and evaporative forcing) lengthen before degradation, burning or bog slides?
- **Data:** S1 2015–2026; HadUK-Grid and ERA5-Land forcing; COSMOS-UK where available.
- **Method:** forced or coloured-noise EWS (residual AR(1), DFA, Prettyman scaling indicator); multivariate and spatial EWS; potential analysis on condition classes (are Good / Stiff / Degrading distinct potential wells?).
- **Why us:** Livina (potential analysis, degenerate fingerprinting), Prettyman (scaling, multivariate EWS), Sudakow (stochastic models). Builds directly on `sudakow2026egu`.
- **Risks:** a short record for slow shifts, and confounding by moisture phase (mitigated by D1).

**D3. Recovery rates after drought shocks as a resilience map.**

- **Question:** do restored, degraded and near-natural bogs recover at different rates after droughts? Is the recovery rate falling over time?
- **Data:** S1 backscatter (GEE) and coherence (HyP3/own) across the Flow Country, Peak District, Dartmoor and Bodmin Moor; the 2018 drought (Lees et al. 2021; `marshall2022rs`) and later droughts (which years were droughts is **(unverified)**); NatureScot classes and restoration records.
- **Method:** recovery-rate estimation from impulse responses; compare with AR(1)-based resilience (a critical-slowing-down consistency check, cf. `smith2022natclim`).
- **Why us:** extends the interview-task findings (resistance vs resilience at Crowdy).
- **Risks:** few clean shocks; backscatter–moisture non-linearity.

**D4. L-band vs C-band over blanket bog in the NISAR era.**

- **Question:** does NISAR L-band (12-day, free from 2026) avoid the drought ambiguity and moisture-bias problems of C-band? Does it give a more faithful state variable for EWS?
- **Data:** NISAR GSLC/GUNW products over the Flow Country (check UK acquisition modes); ALOS-2 archive (cost); S1 for the overlap period.
- **Method:** a side-by-side comparison of motion, coherence and closure phase against ground data, then EWS indicator stability across sensors.
- **Why now:** the full NISAR science record is expected by the end of 2026 (ASF), so the proposal would be among the first to use it on temperate peat.
- **Risks:** UK acquisition plan unknown; short overlap; L-band less sensitive to mm-scale motion (`marshall2022rs`, p.16).

**D5. Observing-system-aware EWS (methods).**

- **Question:** how do revisit changes (12→6→12→6 days), coherence-gated gaps and temporal filtering bias the variance, AR(1) and scaling indicators? How can they be corrected?
- **Data:** synthetic peat models (Sudakow) sampled with the real S1 acquisition calendar over UK frames, then applied to real data.
- **Method:** irregular-sampling AR estimators (e.g. continuous-time OU fits), missing-not-at-random modelling, and the Prettyman scaling indicator under gaps.
- **Why us:** core team expertise; generalises to any satellite-EWS study. Links to [EWS methods](07_ews_methods.md).
- **Risks:** seen as "only methods". Pair it with D2 or D3 for application.

**D6 (secondary). Bog-slide early warning.** Extend `islam2022mires` RVSM to formal EWS (rising variance or autocorrelation in surface motion before failure) over all known UK and Irish peat slides since 2015. A rare, genuinely abrupt transition with a documented satellite precursor. See [hydrology](02_hydrology_drought_carbon.md).

## 8. Papers to download

**Priority 1**

- Hrysiewicz et al. 2024, *RSE*, 10.1016/j.rse.2024.114232 (OA on NORA): `hrysiewicz2024rse` (filed)
- Walker et al. 2025, *Remote Sensing*, 10.3390/rs17213507 (OA): `walker2025rs` (filed)
- Lees et al. 2021, *Sci. Total Environ.*, 10.1016/j.scitotenv.2020.143312 (OA at Exeter)
- Natural England JP062 (2025), "Using peat surface motion to map peatland condition" ([link](https://publications.naturalengland.org.uk/file/5760677820760064)): `williamson2025naturalengland` (filed)
- NatureScot RR1356 (2025), and RR1355 (summary of surface-motion methods): `large2025naturescot`, `mitchell2025naturescot` (filed)
- Islam et al. 2022, *Mires and Peat*, 10.19189/MaP.2021.OMB.StA.2356 (OA): `islam2022mires` (filed)
- Zheng et al. 2022, *IEEE TGRS*, 10.1109/TGRS.2022.3167648 (OA at Caltech): `zheng2022tgrs` (filed)
- Maghsoudi et al. 2022, *RSE*, 10.1016/j.rse.2022.113022 (OA): `maghsoudi2022rse` (filed)
- Ansari, De Zan & Parizzi 2021, *IEEE TGRS*, 10.1109/TGRS.2020.3003421: `ansari2021tgrs` (filed)
- Staniewicz et al. 2024, *JOSS*, 10.21105/joss.06997 (OA): `staniewicz2024joss` (filed)

**Priority 2**

- Tampuu et al. 2020, *Remote Sensing*, 10.3390/rs12101566: `tampuu2020rs` (filed)
- Tampuu et al. 2023, *Mires and Peat* (DOI to find; [DOAJ](https://doaj.org/article/652026d8f09843ca8ec64d41327b4537))
- Alshammari et al. 2018, *Remote Sensing*, 10.3390/rs10071103: `alshammari2018rs` (filed)
- Alshammari et al. 2020, *JGR Biogeosciences*, 10.1029/2018JG004953
- Cigna & Sowter 2017, *RSE*, 10.1016/j.rse.2017.05.016
- Mirzaee et al. 2023, *Computers & Geosciences*, 10.1016/j.cageo.2022.105291
- Crosetto et al. 2026, *RSE*, 10.1016/j.rse.2026.115389: `crosetto2026rse` (filed)
- Hoyt et al. 2020, *Nature Geoscience*, 10.1038/s41561-020-0575-4
- Mleczko et al. 2025, *RSE*, 10.1016/j.rse.2025.115009: `mleczko2025rse` (filed)
- Williamson et al. 2026, *Sustainable Environment*, 10.1080/27658511.2026.2735759: `williamson2026sustenv` (filed)
- Fibbi et al. 2026, *ESPL* (EGMS GB peat; DOI 10.1002/esp.70339)

**Priority 3**

- De Zan et al. 2014, 10.1109/TGRS.2013.2241069
- De Zan & Gomba 2018, *RSE*, 10.1016/j.rse.2018.08.034
- Zwieback et al. 2016, 10.1109/TGRS.2016.2569435
- Ansari et al. 2017, 10.1109/TGRS.2017.2711037
- Ferretti et al. 2011, 10.1109/TGRS.2011.2124465
- Fornaro et al. 2015, 10.1109/TGRS.2014.2352853
- Yunjun et al. 2019, 10.1016/j.cageo.2019.104331
- Lazecký et al. 2020, 10.3390/rs12152430
- Morishita et al. 2020, 10.3390/rs12030424
- Millard & Richardson 2018, 10.1016/j.rse.2017.12.011
- Millard et al. 2020, 10.3390/rs12152465
- Fiaschi et al. 2019, 10.3390/rs11030348
- Sowter et al. 2013, 10.1080/2150704X.2013.823673
- Hooper 2008, 10.1029/2008GL034654
- Cooper et al. 2021 (COSMOS-UK), 10.5194/essd-13-1737-2021
- Hollis et al. 2019 (HadUK-Grid), 10.1002/gdj3.78
- Muñoz-Sabater et al. 2021 (ERA5-Land), 10.5194/essd-13-4349-2021

## 9. Links

- [Fire](01_fire.md): the wildfire signal is in backscatter, not InSAR (`hrysiewicz2023rse`); MODIS/VIIRS fire products; how the EGU 2026 blind-test fire was detected.
- [Hydrology, drought, carbon](02_hydrology_drought_carbon.md): water-table proxies (backscatter, coherence), drought failures of C-band InSAR, subsidence → carbon (Hoyt 2020), bog slides (`islam2022mires`).
- [Vegetation and erosion](03_vegetation_erosion.md): Landsat 40-year baseline, Sentinel-2, LiDAR erosion mapping.
- [Wildlife and land use](04_wildlife_landuse.md): muirburn and grazing seen in backscatter or optical data.
- [Restoration and policy](05_restoration_policy.md): NatureScot RR1356 condition classes (`large2025naturescot`), Natural England JP062 (`williamson2025naturalengland`), MRV (`williamson2026sustenv`), Peatland Action monitoring.
- [EWS methods](07_ews_methods.md): sampling-aware indicators, recovery rates, satellite resilience studies (Verbesselt 2016; `smith2022natclim`; Forzieri 2022), multivariate and spatial EWS.
- Local context: [ISBAS/APSIS licensing](../../InSAR/ISBAS_licensing.md); `CLAUDE.md`, section "Open-source InSAR pipeline".
