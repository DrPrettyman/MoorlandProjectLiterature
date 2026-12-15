# 00 Context: what we start from

What the proposal builds on, what the team brings, what the local library already covers, and the precursor projects that the partner group's own reports mention. Back to the [hub](README.md).

---

## 1. The initial research

Sudakow, Andersen, Large, Bradley & Livina (2026), "Tipping point analysis of the Scottish peatlands", EGU26-8560 (`sudakow2026egu`, in library).

- **Data:** InSAR surface motion with a 6–12 day revisit over about 400 km² of Scotland: "the order of hundreds of thousands of time series", combined with stakeholder GIS data.
- **Method:** "Early Warning Indicators (EWS), adapted to multivariate data flows", based on "autocorrelations and variability of the system potential". The references are Livina et al. (2010, 2013) and Prettyman et al. (2018).
- **Result:** in a blind test, "the area of a large fire (60km2) in Scottish peatlands was identified", matching ground observations and MODIS-based fire tools.
- **Framing:** methods that are "sensitive, computationally light", to "complement and augment field work", and "may be developed further to better understand peatland behaviour before and after such extreme events".

*(Our reading.)* The last sentence of the abstract is the opening for the proposal: **before** (anticipation, loss of resilience) and **after** (recovery) extreme events. The blind test is detection, not early warning. Which fire it was is still to be confirmed; the obvious candidate is the May 2019 Flow Country fire (see [fire](01_fire.md)).

## 2. The team's toolkit, mapped to questions

| Person | Tools | Natural questions |
| --- | --- | --- |
| Valerie Livina (NPL) | Degenerate fingerprinting (ACF-indicator), DFA-indicator, potential analysis (number of states, forecasting the potential), metrology | Is there a loss of stability? How many states are there, and does that number change? How certain is the indicator (uncertainty, traceability)? |
| Ivan Sudakow (OU) | Stochastic and physical models, bifurcations in permafrost carbon feedbacks, sea-ice geometry from imagery, climate emulation, statistical mechanics | A conceptual peat model with a water-table / vegetation / fire feedback; emulators; spatial geometry of pools and burn scars |
| Joshua Prettyman | Scaling (PS) indicator, EWS in multivariate and gridded data (EOF projections) | EWS on hundreds of thousands of pixels; spatial and multivariate indicators |
| Roxane Andersen (UHI ERI) | Flow Country peatland science, restoration (forest-to-bog), field sites and dipwell networks | Ground truth, the restoration chronosequence, stakeholder links |
| David Large, Andrew Bradley (Nottingham) | InSAR bog breathing (APSIS/ISBAS), peat condition classes, field validation | Surface motion as the state variable; condition classes as covariates |

## 3. What the local library already gives us (key facts)

**Bog breathing is a resilience mechanism.**

- Bradley et al. (2022, p.262, `bradley2022esurf`) call it "one of the key self-regulating feedback mechanisms in peatland, providing resilience and maintaining function during periods of hydrological stress".
- Soft, wet *Sphagnum* peat peaks in December–February with a higher amplitude. Stiff, drier, degraded peat peaks in August–October.
- Bradley et al. (2025, Table 1, `bradley2025naturescot`): "More resilient peat in good condition should have a higher amplitude".

**The seasonal cycle as an early-warning carrier.**

- Williamson et al. (2016, p.313, `williamson2016esd`): for periodically forced systems, "phase lag and amplification of the system response can provide early warning signals".
- *(Our reading.)* Bog-breathing **peak timing** is a phase lag and **amplitude** is an amplification, so the Bradley condition metrics are already, implicitly, periodic-forcing early-warning indicators. Nobody seems to have made that link explicit. This is a strong candidate for the methods core; see [EWS methods](07_ews_methods.md).
- Livina et al. (2013, `livina2013tc`) found an abrupt rise in the amplitude of the sea-ice seasonal cycle with potential analysis. That is Valerie's own precedent for treating the seasonal amplitude as the state variable.

**Water-table thresholds exist in the ecological literature.**

- Jassey et al. (2018, `jassey2018gcb`): a tipping point at a water level of −24 cm (plants, fungi, respiration).
- Lamentowicz et al. (2019, `lamentowicz2019biollett`): plant communities converge at about 11.7 cm, over 2000 years of records.
- Both were found with threshold indicator taxa analysis (TITAN) and moving-window structural equation models, not with critical slowing down. See [hydrology](02_hydrology_drought_carbon.md).

**Radar sees the water table.**

- Toca et al. (2022, 2023, `toca2022ijrs`, `toca2023rs`):
  - In the laboratory, a 17 cm drawdown produced a 7 dB drop.
  - Near-natural Flow Country sites have the most stable backscatter (about 3–4 dB amplitude). Drained or afforested sites show swings of up to about 6 dB.
- Asmuß et al. (2019, `asmuss2019rs`): Spearman ρ of about 0.45 between σ⁰ and water-table depth, with the link breaking down below about −0.6 m.

**Fire and radar (Hrysiewicz et al., 2023, `hrysiewicz2023rse`; Ballynafagh, Ireland).**

- VV backscatter rose after the 2019 fire.
- Coherence, displacement and soil moisture were not noticeably affected.
- Their inference: C-band penetrates the moss layer.
- *(Our reading.)* That puts the EGU fire detection in question: what in the surface-motion series changed? It may be the coherence or point density rather than the motion itself. We need to ask Ivan.

**InSAR fails in droughts.**

- Marshall et al. (2022, `marshall2022rs`): "InSAR motion during drought events can be highly unreliable".
- Bradley et al. (2022) dropped the 2018 drought from their analysis.
- This is the main technical risk for any "before the fire" or "recovery from drought" study.

**Hints of peat instability.**

- Marshall et al. (2021, `marshall2021naturescot`): "High amplitude shows a close correspondence with areas with past evidence of peat instability" (Dalchork).
- They suggest that ascending and descending orbits over failures "may provide a means of identifying early warning signs of large-scale failure". See [hydrology](02_hydrology_drought_carbon.md).

**Fast change limits early warning.** Radhakrishnan et al. (2025, `radhakrishnan2025scirep`): early warnings come too late when parameters change rapidly. Fire, felling and ditch blocking are all fast.

## 4. Precursor and parallel projects named by the partner group

Marshall et al. (2021, p.36–37, `marshall2021naturescot`) list:

- **NERC "Fire Blanket":** "examining the application of InSAR condition metrics to the 2019 Flow Country Fire in order to understand how prior condition affects A) the risk and intensity of burning and B) rate of recovery post fire."
- **Leverhulme Research Leadership Award:** "examine how events such as the 2018 drought event affected peatland resilience … identify which parts of the landscape are most vulnerable … how different peatland restoration techniques contribute to future climate resilience."
  - Held by **Roxane Andersen** (UHI), not Nottingham: "blanket bog resilience – from molecules to landscapes", £986k, 2020–25, with Nottingham as a partner.
  - Papers cite it as RL-2019-002 or 1466NS.
  - Source: [restoration and policy](05_restoration_policy.md).
- **NERC Landscape Decisions grant:** "novel statistical techniques to quantify peatland condition at the landscape scale and place confidence measures on spatial and temporal changes".
  - This is **StAMP**, NE/T010118/1, 2020–22: PI Large, co-investigators Andersen, Fallaize and Dryden, with Bradley.
  - Outputs: Mitchell et al. (2025, *JRSS C*) and NatureScot RR1308, RR1355 and RR1356.
- **NERC InSAR ToPS:** the validation project in the Flow Country (abstract of Marshall et al. 2021): NE/P014100/1, 2017–19, PI Large.

*(Our reading.)* These are the nearest neighbours of our idea, and some are our own collaborators' projects.

- The proposal must say clearly what it adds: dynamical-systems early-warning and resilience theory, forced and periodic early warnings, potential analysis, metrology-grade uncertainty, open processing.
- It should also build on, not duplicate, what these projects found.
- We need their outputs. The [fire](01_fire.md) and [restoration](05_restoration_policy.md) notes record what the web searches found.

## 5. What the library lacks (December 2026)

- Peat science beyond the Nottingham/UHI InSAR work: ecohydrological feedback models, vegetation state shifts, erosion, fire ecology, restoration outcomes.
- Recent methods for measuring resilience from satellites (2016–2026): Smith & Boers, Forzieri, Boulton, and the critiques of that work.
- Early-warning methods for systems driven by red noise or external forcing.
- InSAR over vegetated terrain: phase linking, soil-moisture and closure-phase bias, and L-band.
- Policy and funding sources for the motivation section.

The theme notes fill these gaps. [Papers to download](09_download_list.md) collects the priorities.
