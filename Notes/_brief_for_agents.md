# Shared brief for the literature-research notes (December 2026)

This file holds the instructions given to each research agent so that the notes are consistent. Keep it for reference when adding new theme notes.

## The project in brief

- Joshua Prettyman (postdoc, 6 months) is writing a **research proposal for a multi-year funded project** building on Sudakow, Andersen, Large, Bradley & Livina, "Tipping point analysis of the Scottish peatlands", EGU 2026 (`sudakow2026egu`). That work applied early-warning-signal (EWS) / tipping-point analysis (degenerate fingerprinting, potential analysis, scaling indicators) to InSAR surface-motion time series (Sentinel-1, ISBAS/APSIS processing, 6–12 day revisit, ~400 km² of Scotland, hundreds of thousands of pixels) and, in a blind test, located a 60 km² fire scar.
- Team expertise: Valerie Livina (NPL; time-series tipping-point analysis, degenerate fingerprinting, potential analysis, metrology); Ivan Sudakow (Open University; applied maths, stochastic and physical modelling, sea ice, permafrost carbon bifurcations, climate emulation); Joshua Prettyman (scaling indicator of EWS, multivariate/gridded EWS); Roxane Andersen (UHI, Environmental Research Institute, Flow Country peatland science); David Large and Andrew Bradley (Nottingham; InSAR "bog breathing", peat condition mapping).
- The proposal must use **satellite data**, identify **gaps**, have a clear **motivation** (why now, for whom), and suit this team.
- At this stage we want **research areas and promising directions** on peat moorland where **regime changes / tipping points / abrupt transitions** occur that EWS methods could anticipate, detect, or characterise (resilience, recovery rate).

## What is already in the local library

`Literature/Extracted/library.json` (keys of the form `<firstauthor><year><journal>`). Full text in `Literature/Extracted/Text/<key>.md`. Peat-relevant ones: `bradley2022esurf`, `bradley2025naturescot`, `marshall2021naturescot`, `marshall2022rs`, `hrysiewicz2023rse`, `toca2022ijrs`, `toca2023rs`, `asmuss2019rs`, `jassey2018gcb`, `lamentowicz2019biollett`, `lamentowicz2020egu`, `fewster2022natclim`. The rest are mainly EWS theory (Scheffer, Dakos, Lenton, Livina, Kéfi, Williamson, Ritchie, Radhakrishnan, etc.). Check with `jq -r 'keys[]' Literature/Extracted/library.json` and `grep -il <term> Literature/Extracted/Text/*.md`. When a paper is already in the library, cite it by key and say "(in library)".

## Conventions (strict)

- **Never invent a reference, DOI, author, figure, number or quote.** Only list a paper if you found it in a search result or on a web page. Give a DOI or URL for each one.
- Everything found online is **"check before citing"** unless you actually opened the paper page and read the abstract. Mark each paper as `read: abstract` (you read the abstract on the publisher/repository page) or `read: search snippet` (only seen in search results).
- Mark whether a free full text seems available (`OA: yes (link)` / `OA: no` / `OA: ?`).
- Keep **facts from sources** separate from **our reading**; label interpretation *(our reading)*.
- Claims about events, policy, funding, satellite missions: give a source or mark **(unverified)**.
- British English. Plain markdown. No emojis.
- Do not download PDFs or write files anywhere except your own note file in `Literature/Notes/`.
- Do not include the user's name or any project details in web search queries beyond the scientific topic terms (searching for collaborators' published work by name is fine).

## Note template

Write one file, `Literature/Notes/<NN_theme>.md`, with these sections:

1. **Title and one-paragraph summary** of the theme as it bears on the proposal.
2. **The regime shifts in this theme**: what states, what transitions, what drivers, time-scales (fast vs slow), reversibility/hysteresis, and the evidence that they are genuinely nonlinear/bistable (vs gradual).
3. **What satellites can see**: which sensors/variables (Sentinel-1 backscatter, InSAR motion/coherence, Sentinel-2/Landsat indices, MODIS/VIIRS fire, thermal, L-band, LiDAR) observe the state or its precursors, at what resolution and revisit, and known pitfalls.
4. **Key literature**: a table `| Paper (authors, year, journal) | DOI/link | Why it matters | read | OA | in library? |`. Aim for 15–30 well-chosen entries, recent (2018–2026) work prioritised, plus the essential classics.
5. **Who is working on this** (groups, projects, UK and international; funded projects such as NERC grants) and how close they are to our idea (competition or potential partners).
6. **Gaps** visible from the literature, each with a one-line justification and a source.
7. **Candidate research directions** for the proposal (3–6), each: question, data, method (which EWS/tipping tools), why this team, risks.
8. **Papers to download** (priority 1/2/3), with DOI.
9. **Links**: relative markdown links to the other theme notes where themes connect, e.g. `[fire](01_fire.md)`. The theme notes are:
   - `01_fire.md` — wildfire, burn severity, fire regimes, post-fire recovery, muirburn
   - `02_hydrology_drought_carbon.md` — water table, drying/wetting, droughts, ecohydrological feedbacks and peat bistability models, subsidence, carbon sink/source shifts, peat instability (bog slides)
   - `03_vegetation_erosion.md` — vegetation state shifts (Sphagnum, Molinia, Calluna, shrubs, trees), erosion and bare peat, vegetation resilience from satellites
   - `04_wildlife_landuse.md` — wildlife and biodiversity, grazing, deer, grouse moor management, land-use change, forestry on peat
   - `05_restoration_policy.md` — restoration and rewetting, monitoring schemes, policy and funding, motivation and stakeholders
   - `06_satellite_data.md` — InSAR over peat beyond the Nottingham group, open processing tools, coherence and phase bias, missions (Sentinel-1C/D, NISAR, ROSE-L), data products (EGMS, LiCSAR), backscatter and optical
   - `07_ews_methods.md` — methods frontier: resilience from satellite time series, recovery rates, forced and coloured-noise EWS, periodically forced systems, spatial and multivariate EWS, machine-learning EWS, critiques and false alarms

Finish your reply to the caller with: (a) the file path, (b) the 5 most promising directions in one line each, (c) the 10 highest-priority papers to download with DOIs, (d) anything that looks like direct competition with or a precursor to the EGU 2026 work.
