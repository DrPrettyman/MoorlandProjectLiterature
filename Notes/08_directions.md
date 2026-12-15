# 08 Synthesis: research areas, gaps and promising directions

Pulls the theme notes together: which regime shifts on peat moorland suit satellite early-warning work, the gaps that recur across themes, and candidate project shapes for the proposal. Written 14 December 2026, at the very start of the project, so this is a map of options, not a decision. Back to the [hub](README.md).

Anything here not tied to a source in a theme note is *(our reading)*. Papers found online are **check before citing** until filed via `/litsort`.

---

## 1. The regime shifts, ranked for this team

The question for each one: is it a real nonlinear transition, can satellites see the state (or its precursors) often enough and for long enough, does it suit EWS / tipping-point tools, and does it suit this team?

| Regime shift | Type of transition | Satellite observable (record) | EWS fit | Team fit | Competition | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| **Loss of hydrological resilience** (wet accumulating bog → dry decomposing bog) | Slow forcing (drainage, climate) plus shocks (droughts); bistability predicted by models (Hilbert et al. 2000) and water-table thresholds in data (`jassey2018gcb`, `lamentowicz2019biollett`, `evans2021nature`) | InSAR motion, coherence and Sentinel-1 backscatter, 2015–2026, 6–12 days | Good: slow change, repeated shocks, so critical slowing down *and* recovery rate are both testable | Excellent (Livina, Prettyman; Nottingham and UHI data) | Exeter (Lees et al. 2021, *Sci. Total Environ.*, backscatter recovery after the 2018 drought, no formal EWS) | **Core** ([02](02_hydrology_drought_carbon.md)) |
| **Loss of bog breathing** (elastic, self-regulating → stiff peat) | Probably gradual, possibly a threshold; breathing is "one of the key self-regulating feedback mechanisms" (`bradley2022esurf`, p.262) | InSAR seasonal amplitude and peak timing | Very good: a periodically forced system, so phase lag and amplification are the EWS (`williamson2016esd`) | Excellent (Sudakow modelling, Livina's seasonal-amplitude precedent `livina2013tc`) | None found | **Core, most novel** ([02](02_hydrology_drought_carbon.md), [07](07_ews_methods.md)) |
| **Fire** (intact → burnt; severe fire on drained peat → shrub/grass, non-accumulating state) | A shock (not a bifurcation) whose severity depends on prior state; recovery is the dynamical part (`andersen2024fireecol`; `kettridge2015scirep`) | Sentinel-1 VV and coherence, InSAR, Sentinel-2 dNBR, MODIS/VIIRS | Indirect: EWS of the pre-fire *state*, recovery rate after | Excellent (Andersen and Large ran FIRE BLANKET; the EGU blind test) | In-house precursor FIRE BLANKET; `millard2022rse` (Canada); UKFDRS (Manchester) | **Core case study, strong motivation** ([01](01_fire.md)) |
| **Restoration** (reverse transition: drained → rewetted; forest → bog) | Fast intervention, slow recovery; possible hysteresis (does restored peat return to the old state?) | All of the above; known intervention dates make it a natural experiment (BACI) | Good for recovery rate and trajectories; poor for anticipation (fast parameter change, `radhakrishnan2025scirep`) | Excellent (Andersen's forest-to-bog sites; Bradley's condition classes) | NatureScot/Nottingham condition products; UKCEH JP062 | **Core case study, stakeholder pull** ([05](05_restoration_policy.md), [04](04_wildlife_landuse.md)) |
| **Peat slides / bog bursts** | Abrupt mechanical failure, often after drying then heavy rain | InSAR motion (ascending and descending), coherence; `islam2022mires` saw a high range of vertical motion up to 2 years before 3 Irish slides | Failure-forecast type (accelerating creep, inverse velocity) plus variance and autocorrelation; few events | Very good (Livina's structural health monitoring; Large and Bradley's susceptibility work) | Nottingham's own static susceptibility maps (`large2025naturescotb`); landslide InSAR groups | **Optional high-impact work package** ([02](02_hydrology_drought_carbon.md), [07](07_ews_methods.md)) |
| **Vegetation state shifts** (*Sphagnum* → *Molinia*/heather/shrub; tree invasion) | Slow; bistability asserted for *Molinia* but untested | Sentinel-2/Landsat phenology (Landsat from the 1980s); InSAR condition classes already separate *Molinia* and bare peat (`bradley2025naturescot`) | Medium: optical resilience is reliable only in low-biomass open land (`smith2023natecolevol`), which includes moorland *(our reading)*; slow transitions need long records | Good (potential analysis for "how many states?") | Exeter (`lees2021erc`, recovery after burning) | **Secondary, mainly as covariate and "number of states" test** ([03](03_vegetation_erosion.md)) |
| **Erosion and bare peat** (vegetated → gullied, bare; revegetation) | Hysteretic (gullies drain and drive further loss; `evans2010climres`) | Sentinel-2 bare-peat maps (JNCC 674), LiDAR, InSAR | Spatial EWS on patch statistics (Kéfi), which are untested on peat | Good (Kéfi-type spatial indicators; Sudakow's geometry work, `sudakov2017rs`) | Moors for the Future, JNCC mapping (classification, not dynamics) | **Secondary; good for spatial EWS** ([03](03_vegetation_erosion.md)) |
| **Carbon sink → source** | A consequence of the hydrological state; seen in 2018 (Rinne et al. 2020) | Not directly; flux towers (Auchencorth Moss, Flow Country) | Validation target, not a state variable | Good (NPL metrology; UHI towers) | — | **Impact and validation layer** ([02](02_hydrology_drought_carbon.md)) |
| **Wildlife** (waders, craneflies, grouse) | Real but driven by habitat (drought → craneflies → birds; `carroll2015natcomms`) | Not visible; only through habitat proxies | Poor: short, annual, noisy counts (Clements et al. 2015) | Weak | — | **Motivation and impact layer only** ([04](04_wildlife_landuse.md)) |
| **Permafrost peat thaw** (palsas, peat plateaus; `fewster2022natclim`) | Genuine climatic tipping, already under way in Fennoscandia | InSAR (thaw subsidence), optical | Good | Excellent for Sudakow (permafrost carbon bifurcations) | Large international field | **Out of UK scope; possible international extension** |

## 2. Gaps that recur across themes

Each has a source in the theme notes. These are the candidate "gaps" for the case for support.

1. **Nobody has applied early-warning or critical-slowing-down analysis to SAR or InSAR time series over peat.** No such study was found in the [EWS methods](07_ews_methods.md), [satellite](06_satellite_data.md) or [hydrology](02_hydrology_drought_carbon.md) searches. A 2026 review says InSAR over peat monitors "ongoing degradation rather than providing early warning of approaching thresholds" (`abrams2026rog`, p.31, verified; also p.30: "No studies have explicitly applied early warning signal theory to detect wetland tipping points using EO data"). The EGU 2026 work is the only exception, and it is detection after the event.
2. **Satellite resilience work avoids peat.** It is optical or VOD, coarse (~5 km), forest and dryland (`smith2022natclim`; Forzieri et al. 2022; `bathiany2025survgeophys` review). The only peat-specific studies are two by Lees et al. (2021, *Sci. Total Environ.*; `lees2021erc`), using backscatter and NDVI recovery, without formal EWS.
3. **Weather forcing is not removed.** Peat is driven by rainfall and evapotranspiration, and red-noise forcing alone creates spurious AR(1) trends (`morr2024prx`). The available corrections (ROSA, `clarke2023erl`; corrected restoring rates) have not been applied to peat. This is gap 2 of the project-start notes, now with literature behind it.
4. **The seasonal cycle has not been used as an early warning.** Bog-breathing amplitude and peak timing are used as static condition classes (`bradley2022esurf`, `bradley2025naturescot`), not as Williamson-type phase-lag and amplification indicators. *Caveat:* healthy soft peat swings more and peaks later, which a naive linear reading would call *less* resilient. Interpreting the sign needs a physical model, e.g. MPeat (Mahdiyasa et al. 2022, *Ecohydrology*; `mahdiyasa2023ecolmodel`).
5. **Critical slowing down has not been validated against measured recovery on peat.** The recovery measurements exist only for single events: 2018 drought recovery of ~180 days in central bog vs ~600 days at margins (`marshall2019egu`); Lees et al. 2021 (*Sci. Total Environ.*). The Sentinel-1 record now covers several droughts (2018, 2022, and 2025, unverified) and several big fires (2019, 2025), so the drought-to-drought trend in recovery rate can now be tested.
6. **The data fail exactly when the system is stressed.** InSAR phase unwrapping fails in droughts (`marshall2022rs`); the soil-moisture phase bias over peat is unquantified (`hrysiewicz2023rse`). The Sentinel-1 revisit changed 12 → 6 → 12 → 6 days (1B lost 23 December 2021; 6-day repeat restored after Sentinel-1C commissioning ended in May 2025, `crosetto2026rse`, p.2), which no EWS study has treated as a confounder. `smith2023esd` show that switching between sensors biases AR(1).
7. **Bistability is asserted, not tested in data.** It comes from models (Hilbert et al. 2000; `mahdiyasa2023ecolmodel`; `vandervelde2021pnas`, which itself uses a rise in autocorrelation and log(1/probability) stability landscapes, but only on modelled biomass) and from gradient or palaeo thresholds. Landscape-scale bimodality (e.g. the bimodal peak timing in `bradley2022esurf`) has not been examined with potential analysis.
8. **Pre-fire peat state is not used for fire danger or severity.** UK danger rating is weather-based, and the best severity model explains R² = 0.25 of dNBR (`naszarkowski2024stoten`). FIRE BLANKET's InSAR result exists only as an abstract (EGU21-9505, `andersen2021egu`). Depth of burn is invisible to optical sensors.
9. **Peat-slide warning is static.** Susceptibility maps exist (`islam2022mires`; `large2025naturescotb`). Time-dependent warning is proposed but not done (`marshall2021naturescot`).
10. **There is no uncertainty budget for an EWS estimate.** Processing choices, sampling and sensor changes all affect the indicator, and no standard exists for quantifying that ([07](07_ews_methods.md)). This is a natural NPL contribution.
11. **There is no open, validated InSAR processing chain for UK blanket bog.** National products rest on proprietary APSIS ([06](06_satellite_data.md); [licensing](../../InSAR/ISBAS_licensing.md)).
    - Natural England JP062 (`williamson2025naturalengland`, pp.6, 43, 46, 65) found that open IPTA reproduced peat cameras where it had points, but its coverage was too sparse. APSIS had full coverage but did not reproduce the camera series at most English sites. EGMS covers 22% of peaty soils.
    - So in England *neither* route is validated. The pipeline is a research question, not a given, and the peat-camera network is the obvious validation set.

## 3. Candidate project shapes

Four shapes, not mutually exclusive. **Our current recommendation is A as the umbrella, with B and D as its case studies and C as an optional work package.** A uses every team member and fills gaps 1–6 and 10–11; B and D give the motivation and stakeholders.

### A. "Resilience radar": forcing-aware early warning of peatland resilience loss from Sentinel-1, 2015–2030

- **Question:** where is UK peat losing resilience, and does satellite radar show it before the damage?
- **State variables:**
  - InSAR motion (seasonal amplitude, phase, residual memory);
  - coherence;
  - VV/VH backscatter;
  - optionally NISAR L-band (public since July 2026).
- **Methods:**
  1. Remove the rainfall and evapotranspiration forcing (HadUK-Grid, ERA5-Land).
  2. Estimate restoring rates with red-noise-aware methods and the team's ACF, DFA and PS indicators.
  3. Compute periodic-forcing indicators (phase lag, gain, harmonics) for bog breathing.
  4. Apply multivariate and spatial EWS across hundreds of thousands of pixels (EOF projections, `prettyman2019chaos`).
  5. Use potential analysis to test whether the condition classes are separate states.
- **Validation:**
  - empirical recovery after each drought and fire (gap 5);
  - known restoration dates;
  - levelling, dipwells, UKCEH peat cameras;
  - flux towers.
- **Metrology:** an uncertainty budget for each indicator, covering processing, sampling gaps, and the Sentinel-1A/B/C/D switches (NPL).
- **Sites:**
  - Flow Country (ISBAS overlap for validation);
  - Cairnsmore of Fleet;
  - Pennines and North York Moors (fires);
  - Dartmoor and Bodmin (degraded; the interview task).
- **Why this team:** each method is someone's own: Livina, Prettyman, Sudakow, plus Bradley and Large's condition metrics, plus Andersen's sites.
- **Risks:**
  - InSAR gaps in drought, so fuse with backscatter and coherence;
  - the sign ambiguity in breathing indicators, so add a physical model;
  - overlap with Exeter, so collaborate or differentiate on InSAR, periodic and forced EWS, and potential analysis;
  - data terms for ISBAS.

### B. "Before and after the fire"

Takes up the last sentence of the EGU abstract and FIRE BLANKET's unpublished radar questions. Details in [fire](01_fire.md), directions A–C.

- **Questions:**
  - Did the pre-fire radar state and its indicators predict where peat burned and how deep?
  - How fast does breathing return after fire and after muirburn?
  - Can the blind-test method become an all-weather UK peat-fire inventory that separates surface burns from peat-consuming ones?
- **Fires:**
  - Flow Country, May 2019: >60 km², very likely the EGU blind-test fire *(our inference; confirm)*;
  - Dava Moor, June–July 2025: ~10,000 ha;
  - Langdale Moor, August 2025;
  - Saddleworth and Winter Hill, 2018;
  - Ballynafagh, 2019.
- **Motivation:** the Dava "megafire" emitted ~38,600 MgC, 84% from peat (`schoenecker2026natgeo`, p.764). Muirburn licensing started in Scotland on 15 July 2026 and in England on 30 September 2025 (sources in [01](01_fire.md)).
- **Honest framing:** fire is a shock, not a bifurcation. Anticipation applies to the state that sets severity, not to ignition.

### C. Early warning of peat slope failure

- **Question:** do motion, horizontal-motion and coherence series show rising variance, autocorrelation or acceleration before failures in the Sentinel-1 era? Can dynamic warning beat static susceptibility maps?
- **Sites:** `islam2022mires` and `large2025naturescotb`: Shass Mountain, Meenbog, Mount Eagle, and 20 Scottish sites.
- **Fit:** Livina's structural-health-monitoring work.
- **Stakeholders:** wind-farm consenting, roads, NatureScot.
- **Risks:** few events; failures may be too fast for 6–12 day sampling.
- Details in [02](02_hydrology_drought_carbon.md) D3 and [07](07_ews_methods.md).

### D. Restoration as a tipping point in reverse

- **Questions:** does rewetting or forest-to-bog restoration move peat back across the threshold, or into a different state (hysteresis)? How long does recovery take, and how fast is it, measured as a restoring rate?
- **Data:**
  - ~600 Forsinard felling blocks with known dates (`marshall2021naturescot`);
  - Peatland ACTION and Nature for Climate Peatland Grant Scheme sites;
  - BACI plots (Hughes et al. 2025; Hancock et al. 2018);
  - Bodmin (Crowdy).
- **Fit:** directly serves the funders' monitoring, reporting and verification (MRV) needs and Bradley et al.'s own stated next step: "statistically robust change detection against areas with a known history of intervention" (`bradley2025naturescot`).
- **Motivation** (from [05](05_restoration_policy.md)):
  - Scotland's target is 250,000 ha restored by 2030, against a record ~15,000 ha in 2024/25.
  - The NAO (March 2026) found England's grant scheme reached 67% of its target and asked Defra to improve outcome monitoring.
  - Natural England's JP062 (`williamson2025naturalengland`) found no method ready for national mapping.
  - Peatland Code verification is a field visit at years 5, 15 and 25.
- **Risks:** EWS can't anticipate fast interventions (`radhakrishnan2025scirep`), so the framing here is recovery dynamics, not early warning.
- Details in [05](05_restoration_policy.md) and [04](04_wildlife_landuse.md).

## 4. Precursors and competitors: what we must build on or set ourselves apart from

| Who | What | Relation |
| --- | --- | --- |
| FIRE BLANKET (NERC urgency grant NE/T006528/1; PI Andersen, Co-I Large; 2019–2021) | InSAR condition vs the 2019 Flow Country fire: severity and recovery | **In-house precursor.** InSAR results only in EGU21-9505 (`andersen2021egu`). Ask what exists. |
| Leverhulme Research Leadership Award (PI **Andersen**, UHI; £986k, 2020–25; Nottingham a partner) | "Blanket bog resilience – from molecules to landscapes", including a bog-breathing work package on climate extremes and restoration | **In-house precursor.** Outputs not found; ask Andersen. |
| NERC Landscape Decisions / StAMP (NE/T010118/1; PI Large, with Andersen, Fallaize, Dryden, Bradley) | Statistical change detection with confidence measures. Outputs: `mitchell2025jrssc`; RR1308 (`bradley2025naturescot`), RR1355 (`mitchell2025naturescot`), RR1356 (`large2025naturescot`) | **In-house precursor.** Complements EWS. |
| Stirling (Marino and others), NERC studentship 2739102 (2022–26) | "Assisting Peatland Restoration using Satellite Radar Data", whose aims include tools to tell whether peat is "approaching un-reversible conditions" | **Direct conceptual overlap.** Check its outputs. |
| Newcastle (Reed et al.), NERC "Peatland Tipping Points" (NE/P00783X/1, 2016–19) | Ecosystem-service tipping points and early warnings in UK blanket bog; social and economic, not satellite | Prior art on the phrase "peatland tipping points" |
| NPL Earth Observation (Reynolds, Mota, Nightingale) | 2025 review of open satellite data for UK peat restoration monitoring (`reynolds2025fenvs`) | **Partner inside Valerie's institution** |
| ESA WorldPeatland; commercial MRV (Terra Motion EMPIRES, Sylvera Peat-MOSS) | Integrated EO peat indicators; MRV products | Context. Possibly partners for an MRV route |
| `marshall2019egu` | Recovery after the 2018 drought: 180 vs 600 days | **In-house precursor.** Single event. |
| Exeter GSI (Lees, Boulton, Buxton, Abrams, Lenton) | Satellite resilience; peat drought recovery from Sentinel-1; recovery after muirburn from Sentinel-2. Funded by ESA PREDICT, ARIA AdvanTip and Horizon Europe ClimTip (`abrams2026rog` acknowledgements) | **Closest external competitor and most natural partner** |
| TUM/PIK (Boers group) | Reliability of satellite critical-slowing-down estimates; red-noise methods | Sets the standards reviewers will expect; possible methods partner |
| UKCEH, UCD, Terramotion (Natural England JP062, `williamson2025naturalengland`) | England-wide peat surface motion vs condition | Independent national-mapping competitor |
| Manchester (UK Fire Danger Rating System, NE/T003553/1) | Fuel moisture, SAR fire scars, danger rating | Partner for direction B |
| Florence (Del Soldato, Fibbi) and Ahmad et al. (EGU 2026) | Clustering EGMS data for peat breathing (Great Britain, Ireland) | Adjacent work; no EWS |

## 5. Questions to take to Ivan, Valerie and the collaborators

1. **The EGU analysis:**
   - Which fire was it (the 2019 Flow Country fire?), and over what window?
   - Which indicators were used, and which signal responded: motion, coherence or point density? `hrysiewicz2023rse` found a fire did not noticeably affect coherence or motion on a raised bog.
2. **FIRE BLANKET and the Leverhulme award (both Andersen's):** what InSAR analyses exist, are there unpublished results, and can we use them?
3. **Data:** can we use ISBAS/APSIS data for the Flow Country before and after 2019, and the RR1356 national product, and under what terms?
4. **Exeter:** collaborate or compete? Is a conversation with Lenton or Boulton welcome?
5. **Funder and call** (still open). Candidates from the [restoration and policy note](05_restoration_policy.md), all to verify:
   - **NERC Pushing the Frontiers:** up to £950k FEC. The January 2026 round has closed, and a snippet says it was the last under the current model.
   - **NERC Exploring the Frontiers 2026:** £100k–200k, pilot scale.
   - **NERC Large Grants:** consortium scale.
   - **Leverhulme Research Project Grants:** up to £500k, 5 years; already funded Andersen.
   - **Horizon Europe Cluster 6:** 2027 topics; the UK is associated.
   - **NatureScot or Natural England commissioned work:** contract scale.
   - **Eligibility:** NPL is listed as an independent research organisation on UKRI's eligibility page (updated 29 October 2026).
6. **Scope:** UK only, or include Ireland and permafrost peat (Ivan's background)?

## 6. Corrections to earlier notes found during this research

These concern `notes/2026-12-04_project_start.md`, section 7:

- The 2026 *Geography and Sustainability* critique (Liu et al., doi:10.1016/j.geosus.2026.100531) has been **retracted**. Do not cite it.
- The "PIK preprint" on optical unreliability at high latitudes is `smith2023natecolevol` (doi:10.1038/s41559-023-02194-7). It finds optical estimates reliable in low-biomass mid-latitude land and unreliable in boreal forest, tundra and dense tropical forest. It does not treat wetlands separately.
- arXiv 2410.09707 is by Ma, Zeng, Zhang & Bury, not "Zeng et al.".
