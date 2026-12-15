# Literature research: regime shifts on peat moorland

Notes from the first literature sweep for the proposal (December 2026): which regime shifts happen on peat moorland, what satellites can see of them, what early-warning (EWS) and tipping-point methods can do, who else is working on it, and where the gaps are. The project brief is in [`../CLAUDE.md`](../../CLAUDE.md); the earlier working notes are in [`../notes/`](../../notes/).

## Start here

1. [08 Synthesis: research areas, gaps and directions](08_directions.md): the ranked list of regime shifts, 11 cross-cutting gaps, four candidate project shapes, competitors, and questions for the team.
2. [09 Papers to download](09_download_list.md): one deduplicated, prioritised list with DOIs checked against Crossref.
3. **What filed papers actually say**, read in full, with verified quotes and page numbers: the `evidence` field of each paper in `Literature/Extracted/library.json`. List it with `Literature/.venv/bin/python .claude/skills/litsort/lit.py ev <key>`, or search it with `... lit.py search <terms>`.
4. [00 Context](00_context.md): what we start from (the EGU 2026 work, the team's toolkit, key facts from the local library, precursor projects).

## Theme notes

| Note | Covers |
| --- | --- |
| [01 Fire](01_fire.md) | UK and Irish peat fires (Flow Country 2019, Dava and Langdale 2025), burn severity, fire as a regime shift, the FIRE BLANKET project, muirburn regulation, fire danger |
| [02 Hydrology, drought, carbon](02_hydrology_drought_carbon.md) | Water-table thresholds, bistability models, droughts and recovery, bog breathing as a feedback, subsidence, sink-to-source, peat slides |
| [03 Vegetation and erosion](03_vegetation_erosion.md) | *Sphagnum*, *Molinia*, heather and shrub states; patterning; gullies and bare peat; vegetation resilience from satellites |
| [04 Wildlife and land use](04_wildlife_landuse.md) | Waders and craneflies, grouse, grazing, muirburn, forestry and forest-to-bog restoration |
| [05 Restoration and policy](05_restoration_policy.md) | Restoration outcomes and hysteresis, monitoring and MRV, policy targets, funders and calls, stakeholders |
| [06 Satellite data](06_satellite_data.md) | InSAR over peat beyond Nottingham, phase bias, open tools and products (EGMS, LiCSAR, HyP3, dolphin), Sentinel-1C/D, NISAR, optical, forcing data |
| [07 EWS methods](07_ews_methods.md) | Satellite resilience estimation and critiques, forced and periodic EWS, spatial and multivariate, ML, R-tipping, InSAR failure precursors |

Each theme note has the same sections:

1. summary;
2. regime shifts;
3. what satellites can see;
4. key literature (a table with read status);
5. who is working on it;
6. gaps;
7. candidate directions;
8. papers to download;
9. links.

The instructions given to the research agents are in [_brief_for_agents.md](_brief_for_agents.md). Reuse them when adding a theme.

## Headline findings (14 December 2026)

- **The gap is real.** No early-warning or critical-slowing-down analysis of SAR or InSAR time series over peat was found. Satellite resilience work is optical or VOD, coarse and global, and doesn't cover peat. A 2026 review says InSAR over peat monitors "ongoing degradation rather than providing early warning" (Abrams et al. 2026, p.31, verified; `abrams2026rog`, in library). The same review says, p.30: "No studies have explicitly applied early warning signal theory to detect wetland tipping points using EO data". See [07](07_ews_methods.md).
- **The closest prior work is partly in-house.**
  - FIRE BLANKET (NERC; Andersen, Large) set out to relate InSAR condition to the 2019 Flow Country fire, which is very likely the EGU blind-test fire (confirm). Only an abstract has appeared.
  - Andersen's Leverhulme Research Leadership Award (2020–25) covers blanket-bog resilience.
  - StAMP (NERC, Large) covers statistical change detection.
  - Marshall et al. (EGU 2019) measured recovery after the 2018 drought.
- **A Stirling NERC studentship** (2022–26) aims at radar tools to tell whether peat is "approaching un-reversible conditions". It is a direct conceptual overlap, so check its outputs.
- **The closest external group is Exeter** (Lees, Boulton, Lenton). Their work measures drought recovery from Sentinel-1 backscatter and recovery after burning from Sentinel-2, with ESA and ARIA tipping-point funding, but no InSAR and no forced or periodic EWS. They could be competitors or partners.
- **The most novel idea:** bog breathing is a periodically forced oscillator, so its amplitude and phase are natural early-warning indicators (Williamson et al. 2016; Livina et al. 2013). That needs a physical model to fix the sign.
- **A hard result for England.** Natural England's JP062 (2025, `williamson2025naturalengland`) found:
  - APSIS "could not quantitatively nor qualitatively reproduce" peat-camera motion at most English sites;
  - EGMS covers only 22% of England's peaty soils;
  - no InSAR method is ready for national mapping.
  It also found that bigger oscillation does not mean better condition across land uses.
- **Main technical risks:**
  - InSAR fails in droughts, exactly the stress periods;
  - the soil-moisture phase bias over peat;
  - the changes in Sentinel-1 revisit;
  - weather (red-noise) forcing creating false alarms.
- **Strong motivation:**
  - the 2025 Dava "megafire" (most of its carbon came from peat);
  - muirburn licensing (Scotland from 15 July 2026; England from 30 September 2025);
  - Flow Country World Heritage status (July 2024);
  - restoration MRV.

## Status and caveats

- **Thin spots.** The web-search budget ran out part-way through every theme, so some sub-topics are thin. Each note lists what was not covered.
- **Read status.** Each paper in the tables is marked by how it was read: "abstract", "search snippet" or "metadata only". **Everything found online is check-before-citing until filed with `/litsort` and read.**
- **DOIs.** All 200 DOIs in the notes were checked to resolve to the named paper (Crossref or doi.org, 14 December 2026). That confirms existence, not content.
- **Our reading.** Interpretation is labelled *(our reading)*. Facts about events, policy and missions carry a source or **(unverified)**.
