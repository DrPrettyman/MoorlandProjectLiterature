---
key: smith2022natclim
title: "Empirical evidence for recent global shifts in vegetation resilience"
doi: 10.1038/s41558-022-01352-2
original_file: "smith2022ncc.pdf"
extracted_with: "marker-pdf, version 2.2.1 (--mode fast), 11s"
extracted: 2026-12-14
---
## OPEN

## Empirical evidence for recent global shifts in vegetation resilience

Taylor Smith 1 ✉, Dominik Traxl 2 and Niklas Boers 2,3,4

The character and health of ecosystems worldwide is tightly coupled to changes in Earth’s climate. Theory suggests that ecosystem resilience—the ability of ecosystems to resist and recover from external shocks such as droughts and fires—can be inferred from their natural variability. Here, we quantify vegetation resilience globally with complementary metrics based on two independent long-term satellite records. We first empirically confirm that the recovery rates from large perturbations can be closely approximated from internal vegetation variability across vegetation types and climate zones. On the basis of this empirical relationship, we quantify vegetation resilience continuously and globally from 1992 to 2017. Long-term vegetation resilience trends are spatially heterogeneous, with overall increasing resilience in the tropics and decreasing resilience at higher latitudes. Shorter-term trends, however, reveal a marked shift towards a global decline in vegetation resilience since the early 2000s, particularly in the equatorial rainforest belt.

atural ecosystems are severely threatened by climate change and biodiversity loss; the Amazon, African and southeast Asian rainforests are key examples that have attracted substantial recent attention1–3 . These tropical vegetation systems have been inferred to exhibit multistability for broad ranges of mean annual precipitation4,5 ; within the same precipitation ranges, both the rainforest state and an alternative savannah state are simultaneously stable. This implies that, even absent long-term changes in local or regional precipitation, transitions from the current rainforest state to the savannah state are possible and may be triggered by external perturbations such as droughts, forest fires and deforestation6 . Although ecosystem transitions in tropical rainforests have received widespread attention, the risk of transitions to alternative ecosystem states appears to be a global characteristic that extends to high-latitude7,8 and dryland ecosystems9 . Given that ecosystem transitions could turn net carbon sinks into carbon sources3 and the tremendous potential of vegetation to reduce atmospheric carbon dioxide concentrations10, the mitigation of anthropogenic climate change and the maintenance of global biodiversity are strongly dependent on the resilience of vegetation systems worldwide.

Ecosystem resilience is typically defined as the capacity to resist and recover from external disturbances11–13. Unfortunately, this definition only allows for the empirical measurement of resilience either in controlled experiments (by applying an artificial disturbance) or by waiting for occurrences of large external disturbances to natural vegetation systems. Due to the scarcity of suitably strong external perturbations, it is difficult to quantify the resilience of natural ecosystems at a global scale, and in particular to investigate resilience changes over time.

Theoretically, the fluctuation–dissipation theorem (FDT) from statistical mechanics14–17 suggests that for specific classes of systems, the response to external perturbations can be expressed in terms of the characteristics of natural fluctuations around the equilibrium state. In other words, the FDT states that the rate at which a system will return to equilibrium following an external disturbance can be determined from its internal natural fluctuations. The tremendous

practical value of the FDT comes from the fact that, if it can be shown to hold for a given system, the response to external perturbations can be predicted on the basis of the internal variability of the system in question. Evidence that the FDT holds has been revealed in several real-world systems17, ranging from financial market data18,19 to atmospheric and climate dynamics20,21.

Several studies have suggested that the lag-one autocorrelation (AC1)—a measure of how strongly correlated neighbouring time spans of a given time series are—and variance of a system can be used as measures of vegetation resilience1,22–27. The variability of natural fluctuations can be estimated in terms of the variance22,27,28, while the strength of the system’s memory can be measured using the AC11,23–25,28. Low-dimensional dynamical system frameworks and designed experiments justify this choice by showing that variance and AC1 increase as the system approaches a critical threshold beyond which a bifurcation-induced transition—a jump to an alternative stable state—occurs, which is interpreted as a loss of resilience29,30. The increase in AC1 together with a corresponding increase in variance have been termed early-warning signals for critical transitions; the underlying change in dynamics is referred to as ‘critical slowing down’22,28. It has been shown that early-warning signals can be identified before abrupt climate transitions evidenced in palaeoclimate records31–33 as well as in ecosystem28 and climate34,35 model simulations. However, although the AC1 and variance have been used to quantify the stability or resilience of different systems, their actual suitability as measures of ecosystem, and in particular vegetation, resilience has not been confirmed outside of controlled and model-based experiments36,37, and in particular not based on empirical evidence.

In this article, we use empirical remotely sensed vegetation data to test for the correspondence between theoretical vegetation resilience—AC1 and variance—and the rates of recovery from perturbations. We first use large perturbations to derive empirical recovery rates for diverse landscapes, vegetation types and climate zones using two independent vegetation datasets based on optical (advanced very-high-resolution radiometer (AVHRR) normalized difference

1 Institute of Geosciences, Universität Potsdam, Potsdam, Germany. 2 Potsdam Institute for Climate Impact Research, Potsdam, Germany. 3 Earth System Modelling, School of Engineering and Design, Technical University of Munich, Munich, Germany. 4Department of Mathematics and Global Systems Institute, University of Exeter, Exeter, UK. ✉e-mail: tasmith@uni-potsdam.de

vegetation index (NDVI), 1981–201538) and passive microwave (vegetation optical depth (VOD), 1992–201739) data; these data measure changes in vegetation with different methods and thus provide complementary information for our analysis. We then show that for VOD, the empirically estimated recovery rates from large external perturbations are indeed closely related to the continuously measurable response to small natural fluctuations, quantified here by AC1 and variance. We further show that the AC1 and variance of NDVI are not well matched to empirically estimated recovery rates from large disturbances and conclude that VOD is a more suitable basis for measuring vegetation resilience. We emphasize that while both AC1 and variance have previously been used to estimate vegetation resilience1 , their theoretically expected relationships with recovery rates from perturbations, and thus with resilience, have yet to be confirmed empirically for vegetation systems. Moreover, temporal changes in AC1 and variance of remotely sensed vegetation indices, as we investigate here, have rarely been studied40,41.

By comparing with the empirical rates of recovery from external perturbations, we demonstrate using VOD that both AC1 and variance provide robust, empirically verified global resilience measures. On the basis of this relationship, we further quantify global-scale changes in vegetation resilience since 1992 and find coherent resilience loss across land-cover types that has accelerated in the past two decades.

## Quantifying vegetation recovery from external

## perturbations

Vegetation in the natural world is constantly subject to disturbances that vary greatly in frequency and intensity. Many of these signals are subtle, and identifying minor and short-term disturbances is difficult. Large excursions from the typical vegetation state of an ecosystem can, however, be identified by abrupt transitions in time series of vegetation indices. The empirical local recovery rate can then be estimated after each abrupt negative transition by fitting an exponential function to the time series as it recovers towards its previous state (Fig. 1, see Methods for details).

Both VOD (Fig. 1) and NDVI (Extended Data Fig. 1) are subject to the same types of major external disturbances (for example, droughts or fires) that can rapidly reduce both vegetation density (VOD) and vegetation productivity or greenness (NDVI). It is important to note that while both datasets measure vegetation, the data do not describe the same vegetation parameters and hence do not respond identically to external shocks; this can in some cases mean that the number of detected transitions differs between the two vegetation datasets over the same period. In addition, while vegetation recovery is measurable in both data, the time frame of those recoveries, and hence the fitted exponential function, can be dramatically different for the same perturbation (Fig. 1 and Extended Data Fig. 1). Further discussion of the limitations of the disturbance detection procedure can be found in Methods.

## Estimating resilience from intrinsic variability

We find globally well-distributed recovery rates from diverse external shocks (Fig. 2 and Extended Data Fig. 2). Not all landscapes have experienced rapid and drastic changes in vegetation over the satellite measurement period; for such regions, it is impossible to directly measure vegetation resilience in terms of recovery from an external shock. Even in regions where perturbations are relatively frequent, they are too sparsely distributed to allow for an estimation of changes in the recovery rate, and thus resilience changes, through time (Fig. 2a).

The FDT suggests that the rate of a system’s recovery from large external perturbations is related to the variability (quantified by variance22,27,28) and memory timescale (quantified by AC11,23–25,28) of natural fluctuations around the equilibrium16. Theory predicts an exponential relationship between the AC1 and the negative recovery

rate  $r$ , that is,  $A C 1 = e ^ { r \Delta t }$ , and a power-law relationship between the variance of the VOD time series x and the recovery rate r, that is,  $\langle x ^ 2 \rangle = - \sigma ^ 2 / 2 r \Delta t$ , where  $\sigma$  is the standard deviation of the driving noise,  $r < 0$ , and we set the time steps to  $\Delta t = 1$  (see Methods for details). For the set of locations where empirical recovery rates can be estimated (Fig. 2a), both AC1 and variance can be derived directly from the corresponding time series. For areas where it was possible to empirically estimate the recovery rate from large perturbations (Fig. 2a), there is broad spatial agreement with the AC1 (Fig. 2b) and variance (Fig. 2c) estimates (see also zoomed-in maps, Supplementary Figs. 1 and 2). Moreover, the two theoretical recovery rate estimates themselves, which are available for all vegetated grid cells, exhibit similar spatial distributions (compare Fig. 2b,c), especially if the relative order of values is considered (see the rank comparison in Supplementary Fig. 3). Note that the AC1-based estimate for the recovery rate r mostly underestimates the recovery rate (Fig. 2d), especially in parts of North America, central Europe and Southern Africa, while the variance-based estimate for the recovery rate mostly overestimates the recovery rate (Fig. 2e).

To more concisely compare the empirical (Fig. 2a) with the two theoretical recovery estimates (Fig. 2b,c), we compare them on a point-by-point basis (Fig. 3). For the VOD, the expected relationships hold remarkably well; for NDVI, the link between empirical and theoretical resilience metrics is much weaker (see Extended Data Fig. 3).

When considering the AC1 and variance values directly as functions of the recovery rates for all available grid cells together, the theoretically expected relationships are overall corroborated by the observational data, although differences between geographical regions are neglected when investigating the relationship in this way. As expected, some differences are therefore visible (compare Fig. 2). We note that the correspondence between theoretical and empirical estimates becomes substantially better if only recovery rates from exponential fits with R2>0.5 are considered, compared with recovery rates from all fits with  $R ^ 2 \! > \! 0 . 1$  (Fig. 3). This indicates that the poor exponential fits to the recovering time series after transitions are a key reason for the differences between measurement and theory and suggests in turn that the more reliable the recovery rate estimate, the closer is the match between empirical and theoretical estimates of the recovery rates. We also note that for the variance, uncertainties in estimating the standard deviation of the driving noise σ also probably play a role. Estimating the variance from the empirically determined recovery rate via 〈x2 〉=−σ2 /2rΔt requires an estimate of  $\sigma$ . We calculate each individual  $\sigma _ i$  and then bin the resulting data points to obtain the orange curve in Fig. 3b, while we use the globally averaged  $\sigma$  to obtain the black curve.

## Global shifts in vegetation resilience

Rapid large-scale perturbations are not evenly distributed in space and time (compare Fig. 2), which renders a reliable estimation of temporal resilience changes in terms of empirical recovery rates impossible. As justified by the relationship between recovery rates and theoretical resilience metrics (compare Fig. 3), we instead calculate resilience in terms of both the AC1 and variance in rolling five-year windows over all vegetated areas (Fig. 4). In the following, we define resilience loss (gain) if at least one of the two indicators (AC1 or variance) shows a statistically significantly increasing (decreasing) trend while the other indicator does not exhibit a significant trend in the other direction (Fig. 4).

Over the period 1992–2017, the spatial pattern of resilience trends in terms of AC1 and variance is complex (Fig. 4a and Extended Data Fig. 5) but follows consistent latitudinal patterns where equatorial (for example, Amazon and Congo basins) and monsoon-driven (for example, southeast Asia) areas show generally increasing resilience (negative trends in both indicators), and high-latitude areas typically show decreasing resilience trends, especially for the Northern

|              |               |      |           |           |                                      |      |      |      |      |       |                                                                           |      |      | 1.6   |
|--------------|---------------|------|-----------|-----------|--------------------------------------|------|------|------|------|-------|---------------------------------------------------------------------------|------|------|-------|
|              |               |      |           |           |                                      |      |      |      |      |       |                                                                           |      |      | 1.4   |
|              |               |      |           |           |                                      |      |      |      |      |       |                                                                           |      |      | 1.2   |
| 1.0 VOD      |               |      |           |           |                                      |      |      |      |      |       |                                                                           |      |      |       |
|              |               |      |           |           |                                      |      |      |      |      |       |                                                                           |      |      | 0.8   |
|              | 30°           |      |           |           |                                      |      |      |      |      |       |                                                                           |      |      | 0.6   |
|              |               |      |           |           |                                      |      |      |      |      |       |                                                                           |      |      | 0.4   |
|              |               |      |           |           |                                      |      |      |      |      |       |                                                                           |      |      | 0.2   |
|              |               | 180° |           |           | 120° W 60° W                         |      |      |      |      | 60° E | 120° E                                                                    | 180° |      |       |
|              | 1.2           |      |           |           |                                      |      |      |      |      |       |                                                                           |      |      | 0.10  |
|              | 1.1 1.0 VOD   |      |           |           |                                      |      |      |      |      |       |                                                                           |      |      | 0.05  |
|              | 0.9           |      |           |           |                                      |      |      |      |      |       |                                                                           |      |      |       |
|              | 0.8           |      |           |           | Raw VOD Deseasoned and detrended VOD |      |      |      |      |       |                                                                           |      |      | –0.05 |
|              | 0.7           |      |           |           |                                      |      |      |      |      |       |                                                                           |      |      | –0.10 |
|              |               | 1992 |           |           | 1996 2000                            |      |      | 2004 |      | 2008  | 2012                                                                      |      | 2016 |       |
|              | 0.050         |      |           |           |                                      |      |      |      |      |       |                                                                           |      |      |       |
| Residual VOD | 0.025         |      | 0 regaret |           |                                      |      |      |      |      |       |                                                                           |      |      |       |
|              | –0.025 –0.050 |      |           |           |                                      |      |      |      |      |       | Residual subset                                                           |      |      |       |
|              | –0.075        |      |           |           |                                      |      |      |      |      |       | Exp. fit exponent = –0.342 R = 0.322 Exp. fit exponent = –0.407 R = 0.435 |      |      |       |
|              | –0.100        |      |           |           |                                      |      |      |      |      |       |                                                                           |      |      |       |
|              | –0.125        |      |           |           |                                      |      |      |      |      |       |                                                                           |      |      |       |
|              | –0.150        |      |           |           |                                      |      |      |      |      |       |                                                                           |      |      |       |
|              |               |      |           | 2008 2009 |                                      | 2010 | 2011 |      | 2012 | 2013  | 2014 2015                                                                 |      |      |       |
| Date         |               |      |           |           |                                      |      |      |      |      |       |                                                                           |      |      |       |

<span id="page-2-0"></span>Fig. 1 | Global vegetation data. a, Global long-term mean of VOD39 (1992–2017). b, VOD time series for a given location in the Brazilian Amazon (8.375° S, 50.875° W). Raw time series in black, with deseasoned and detrended time-series residual in blue (see Methods for details). c, Recovery of the exemplary time series to the previous mean state after a rapid transition, with commensurate exponential fits. Rare large disturbances, such as those in 2007 and 2010, can be used to track the recovery of vegetation and assign a recovery rate using an exponential fit. See Extended Data Fig. 1 for a corresponding figure based on the NDVI. Exp., exponential.

Hemisphere. The global picture for long-term resilience trends is thus mixed; there is only a slight majority of grid cells with resilience losses (54.2%) compared with the number of grid cells with resilience gains (41.6%) over the whole period 1992–2017. The given percentages refer to the set of grid cells that have at least one statistically significant trend in either of the two indicators; the unconfined class with significant yet opposing trends contributes the remaining ~4%. When we restrict the analysis to the first half of our study period (1992–2004), trends are again mixed, with increasing resilience in the tropics and decreasing resilience at higher latitudes (Fig. 4b); these trends are stronger for variance than for AC1 (Extended Data Fig. 5).

From the early 2000s onward, however, we observe a marked increase in resilience loss in terms of both indicators (that is, significantly positive trends in AC1 and variance; Fig. 4c and Extended Data Figs. 5–7). We observe an increase from 28.2% to 59.4% of pixels with resilience loss between the periods 1992– 2004 and 2004–2017; the percentage of pixels showing resilience gains decreased from 37.9% to 33.8%. Areas with significant yet opposing trends contribute the remaining 33.8% and 6.8%, respectively; many regions with opposing significant trends until 2004

show coherent resilience loss in both indicators for the period since 2000, 2002 or 2004 (Fig. 4c and Extended Data Fig. 7). Some regions, such as the high northern latitudes, southern Africa and parts of Australia, show consistent resilience losses throughout the study period, which broadly agrees with previous findings based on alternative resilience metrics and AVHRR NDVI data41. Many regions, in particular the equatorial rainforest belt, have reversed from gaining resilience (blue regions, 1992–2004) to losing resilience (orange and red regions, 2000s onwards). Long-term (1992– 2017) trends thus conceal a strong reversal from gains to losses in resilience in many regions.

When changes in AC1 and variance are aggregated by land cover42, we infer that evergreen broadleaf forests show overall lower AC1 and variance (higher resilience) than other land-cover types (Extended Data Fig. 6); nevertheless, the global tendency is towards aggregate decreases in resilience (in terms of AC1) across all land-cover classes. These trends maintain a similar form if a three-year or seven-year rolling window is used to calculate continuous changes in resilience (Extended Data Fig. 6). It should be noted, however, that this approach conceals considerable spatial trend variability (Extended Data Fig. 5) and will (although

60° –0.8 –0.6 Empirically estimated recovery rate 0.4 –0.2

80

0.4 0.2 0.4 Relative deviation of recovery rate (from AC1)

0.4 0.2 0.2 0.4 Relative deviation of recovery rate (from variance)

<span id="page-3-0"></span>

Fig. 2 | Global distribution of recovery rates. a, Recovery rate (for well-determined exponential fits, R2> 0.2) for VOD (n= 11,538 perturbations for 10,620 unique locations). b, Theoretical estimate of the recovery rate computed via r AC1= log[AC1] (Methods) from the AC1 of the detrended and deseasoned VOD time series at each location. c, Theoretical estimate of the recovery rate computed via r Var=σ2 /(2〈x2 〉) (Methods) from the variance 〈x2 〉 of the detrended and deseasoned VOD time series at each location. Bare earth, snow and anthropogenic land covers are excluded from the analysis42 (Methods). Note the sparsity of grid cells where there have been abrupt shocks that can be exploited to estimate the recovery rate (a), as opposed to theoretical measures (b,c) that can be computed for all grid cells with vegetation. Also note the similarity of the spatial patterns in b and c and their resemblance to the spatial pattern shown in a as far as there are values for the recovery rate available. d,e, Relative deviation d of theoretical recovery rate estimated from AC1 (d) and variance (e) (for example, d= (r−r AC1)/r). Clear patterns of over- and underestimation of recovery rate indicate that the theoretical framework does not perform equally in all locations. See Extended Data Fig. 2 for a corresponding figure based on the NDVI.

confined to single land-cover types) smooth over vast differences in biomes worldwide; hence, these aggregated time series should be carefully interpreted in the context of the global trend maps (Fig. 4 and Extended Data Fig. 5). Variance presents a more mixed picture when aggregated by land-cover class, with losses of resilience being expressed more strongly since the early 2000s (Extended Data Fig. 6).

Previous work proposed that AC1 will always increase towards a critical transition, but variance can in some cases decrease27; the two metrics are also not guaranteed to change at the same rate. This is also to some degree expressed in our global trends (Extended Data Fig. 5), where variance trends, particularly for the tropics, are more strongly negative than for AC1 over both the whole period

| a 0.8   |                                                |      |          | 0.006          |   |      |                                        |                                                      |           |      |
|---------|------------------------------------------------|------|----------|----------------|---|------|----------------------------------------|------------------------------------------------------|-----------|------|
| 0.7     | Binned medians inned means tial fit (R 2 > 0.3 |      |          |                |   |      | Binned medians                         |                                                      |           |      |
|         |                                                |      |          | 0.005          |   |      | Binned means Mean theoretical variance |                                                      |           |      |
| 0.6     |                                                |      |          | 0.004          |   |      | Power-law fit (R 2 > 0.3) σ 2 /2r      |                                                      |           |      |
| 0.5 AC1 |                                                |      |          | Variance 0.003 |   |      |                                        |                                                      |           |      |
|         |                                                |      |          | 0.002          |   |      |                                        |                                                      |           |      |
|         |                                                |      |          | 0.001          |   |      |                                        |                                                      |           |      |
|         |                                                |      |          |                | 0 |      |                                        |                                                      |           |      |
|         | .8 0.6                                         | –0.2 |          |                |   | –1.2 | –1.0 –0.8                              | –0.6                                                 | –0.4 –0.2 |      |
|         | very rate                                      |      |          |                |   |      |                                        | Recovery rate                                        |           |      |
|         |                                                |      |          | 0.006          |   |      |                                        |                                                      |           |      |
| 0.      |                                                |      |          | 0.005 .0       |   |      | Binned medians Binned in               | Binned medians (R > 0.1) Binned medians ( 0.2) 3 0.4 |           |      |
| AC1 0.  |                                                |      | Variance |                |   |      |                                        |                                                      |           |      |
|         | .8 0.6 0.4                                     | –0.2 |          |                |   |      | 1.0 –0.8                               | –0.6                                                 | –0.4      | –0.2 |
|         | R very rate                                    |      |          |                |   |      |                                        | Recovery rate                                        |           |      |

<span id="page-4-0"></span>

Fig. 3 | Empirical confirmation of recovery rates. Comparison between empirically measured recovery rates and theoretical resilience metrics calculated over the five years preceding each transition, for VOD data39. a, AC1 versus recovery rates r from exponential fits to recovering time series with R2> 0.3; the magenta (blue) line shows binned medians (means), which are close to the exponential fit of the empirical relationship between recovery rate and AC1 values (red line). Grey shading shows data interquartile range. The AC1 thus shows the expected exponential relationship with the recovery rate, but quantitatively, some deviations from the theoretically expected AC1 =er (black line) are apparent. b, Same as a but for the variance. The variance indeed shows the expected power-law relationship with the recovery rate, but as for the AC1, there are some deviations from the theoretically expected ⟨x2⟩ = −σ2 r /2r relationship (black line), where we use the spatial mean of the driving noise σr . The mean variance and corresponding interquartile range are also shown for the case where the individual σr values for each grid cell are used to compute the variance (orange line, with shaded interquartile range). c, Binned medians of AC1 as a function of the empirically measured recovery rate r, for increasing thresholds on R2 of the exponential fit to the recovering time series after abrupt transitions, as indicated in the legend. d, Same as c but for the variance. Note that the match between empirical and theoretical estimates of the recovery rate improves the more restrictive the empirical estimation of the recovery rate is; low R2 variance medians in d plot on top of each other until R2> 0.3. Bare earth, snow and anthropogenic land covers are excluded from the analysis42 (Methods). See Extended Data Fig. 3 for a corresponding figure based on the NDVI and Extended Data Fig. 4 for a corresponding figure using the whole time series to compute AC1 and variance with VOD. See Supplementary Fig. 4 for alternative measures of theoretical variance based on different σ estimates.

1992–2017 and the early period 1992–2004. Both AC1 and variance trends, however, are majority positive for the recent period ~2000– 2017 (Fig. 4c and Extended Data Figs. 5–7).

Note that many regions where we observe strong vegetation resilience loss are also fire prone (for example, Siberia, Canada and western North America); increasing fire frequencies due to drier conditions in these regions could explain some of the observed recent vegetation resilience loss43. Increases in temperature, alongside changes in precipitation and weather extremes, could also be a potential driver of changing vegetation resilience; we emphasize, however, that a detailed analysis of the different potential causes for the inferred resilience loss (and in particular its acceleration during the past two decades) is still lacking and is an important topic for future research.

## Discussion

Our results provide empirical evidence that both AC1 and variance are directly related to vegetation resilience, defined as the recovery rate from external perturbations. The AC1 and variance can hence be used to estimate resilience in situations where controlled experiments are not possible and external perturbations are rare. Our findings, therefore, justify the usage of AC1 and variance as vegetation resilience metrics1,41,44 and provide an empirical basis for future studies based on these theoretical resilience metrics. However, our

results also show that the resilience estimates derived from the common AC1 and variance metrics directly using theoretical relationships may be slightly biased, and instead the modified empirical relationships revealed in Fig. 3 should be used to translate AC1 and variance into the recovery rate as a measure of resilience. On the basis of the thus empirically confirmed relationship between AC1/ variance and vegetation resilience, we infer a heterogeneous spatial pattern of resilience gains and losses; resilience losses in the high northern latitudes are consistent since the early 1990s, but in the tropics, we detect gains during the 1990s and pronounced resilience losses since around the year 2000. While the directions of AC1 and variance trends broadly agree (Fig. 4 and Extended Data Figs. 5–7), there remains considerable spatial heterogeneity.

We find marked differences in our results when using the NDVI instead of the VOD data. While we cannot say with complete certainty what drives this disparity, it is likely that differences in the parameters measured by the satellites play a critical role. VOD is primarily sensitive to vegetation density and, thus, will respond to changes in both leafy and woody biomass39. NDVI, however, is sensitive to ‘greenness’, which is often interpreted as vegetation productivity or chlorophyll content; it is well known that NDVI is a poor estimator of biomass45. Recovery in NDVI after a disturbance can thus be rapid, even if a completely new species mix accounts for the post-disturbance vegetation growth (for example, forest replaced by

| a 60° |     |                             |                             |                                                  |                          |                                                  |                             |      |
|-------|-----|-----------------------------|-----------------------------|--------------------------------------------------|--------------------------|--------------------------------------------------|-----------------------------|------|
| 0     |     |                             |                             |                                                  |                          |                                                  |                             |      |
|       | 60° | 180°                        | 120° W                      | 60° W                                            | 0°                       | 60° E                                            | 120° E                      | 180° |
| b     |     |                             | 6.1%                        | 35.5%                                            | 4.3%                     | 43.4%                                            | 10.8%                       |      |
|       |     |                             | Both significantly negative | One significantly negative                       | Mixed significant trends | One significantly positive                       | Both significantly positive |      |
|       | 60  | 180°                        | 120° W                      | 60° W                                            | 0°                       | 60° E                                            | 120° E                      | 180° |
|       |     |                             | 37.9%                       | ~0.0%                                            | 33.8%                    | ~0.0%                                            | 28.2%                       |      |
|       |     | Both significantly negative |                             | One significantly negative                       | Mixed significant trends | One significantly positive                       | Both significantly positive |      |
|       |     | 180°                        | 120° W                      | 60° W                                            | 0°                       | 60° E                                            | 120° E                      | 180° |
|       |     |                             | 8.3%                        | 25.5%                                            | 6.8%                     | 43.9%                                            | 15.5%                       |      |
|       |     |                             | Both significantly negative | One significantly negative Increasing resilience | Mixed significant trends | One significantly positive Decreasing resilience | Both significantly positive |      |

<span id="page-5-0"></span>Fig. 4 | Global resilience trends. a–c, Direction (+/–) of global resilience trends for AC1 and variance using VOD data39 for 1992–2017 (a), 1992–2004 (b) and 2004–2017 (c). Bare earth, snow and anthropogenic land covers are excluded from the analysis42 (white areas) (Methods). Linear trends are calculated on the basis of five-year rolling-window AC1 and variance estimates; only trends with P< 0.05 in either AC1 or variance are shown in colour (see Methods for details on significance testing). Pixels with mixed significant trends (for example, AC1 positive, variance negative) are shown in grey. See Supplementary Table 1 for raw pixel counts. See Extended Data Fig. 5 for global AC1 and variance trends for all three periods, and Supplementary Fig. 5 for latitude-aggregated trends. Note the increases in the strength of resilience loss since the 2000s, especially in the tropics (Extended Data Figs. 5–7).

grass). VOD, however, will remain suppressed until vegetation density (for example, leaves and stems) returns. It is thus likely that the empirically derived recovery rates for NDVI contain much higher levels of noise and that some recoveries to previous NDVI values represent a transition to a new vegetation mix rather than a return to the actual previous vegetation state. The relatively poor constraint on vegetation type provided by NDVI is a major barrier to its use in assessing ecosystem state and stability; we therefore propose to rather employ VOD data for such purposes.

A few potential caveats should be kept in mind when interpreting our results. (1) We do not have a strong constraint on the type and cause of the vegetation perturbations used to calculate recovery rates. Sufficient data on all types of disturbances, their spatial extent and their magnitude do not exist; we thus rely on a data-driven approach to estimate the timing and magnitude of a given disturbance. We note, however, that since we determine the empirical recovery rates using only parts of the time series following an abrupt transition, we can estimate a recovery rate without knowing what kind of event (for example, fire, drought) caused the abrupt transition. (2) Possible spurious or missed time-series transitions are carried forward into our analysis of the global relationship between empirical and theoretical vegetation resilience; this probably accounts for some of the scatter seen in Fig. 3 (see Methods for further details). (3) Some changes in variance and autocorrelation are not necessarily related directly to vegetation resilience, for example, in the case of time-lagged vegetation response to water deficits46 that could modify the measured AC1. At the global scale of our analysis, however, we posit that our empirical confirmation of resilience metrics and long-term trends remain robust. (4) We are limited by the mathematical framework to studying only systems that return to the previous state and therefore probably miss many important ecosystem transitions from which there has been no recovery to the original state. Finally, (5) it is important to note that we cannot say for certain whether the acceleration of resilience loss observed in the past decades (Fig. 4) will continue into the future; indeed, it is possible that global vegetation resilience is responding to a (multi-)decadal climate variability mode (compare Extended Data Fig. 6), which could in principle drive a global-scale reversal towards renewed resilience gains. Theoretically, a critical transition will occur when the AC1 reaches a value of one, corresponding to a vanishing recovery rate; in practice, however, extrapolating AC1 trends into the future is not feasible. Our results are based on empirical data and are thus not predictive; they show only how vegetation resilience has changed in recent decades. We have also not assessed changes in the magnitude or frequency of external disturbances (for example, droughts47), which also play a key role in controlling global vegetation health; a comparison between vegetation resilience and contemporaneous changes in external disturbances would provide key context for the attribution of observed resilience changes to explicit drivers. Despite these caveats, our work represents the first empirical confirmation of previously proposed vegetation resilience metrics in terms of variance and AC1 and thus provides the basis for further investigations.

<span id="page-6-19"></span><span id="page-6-18"></span><span id="page-6-17"></span><span id="page-6-16"></span><span id="page-6-15"></span><span id="page-6-14"></span><span id="page-6-13"></span><span id="page-6-12"></span>Our study shows that the satellite-derived VOD data can be used to establish a global empirical manifestation of the FDT for vegetated ecosystems. Vegetation resilience, defined as the capacity to recover from external perturbations, can hence be approximated from the characteristics of natural internal variability in terms of AC1 and variance. On the basis of this correspondence, we identify a global loss in vegetation resilience over the course of the past decades, although the spatial pattern is heterogeneous and the inferred resilience changes depend on climate zones. The spatial pattern is complex for the full period for which reliable VOD data are available (1992–2017), with overall resilience gains in the tropical belts and losses in the higher northern and southern latitudes. From the 2000s onwards, however, we find globally almost coherent resilience

loss; further work is required to constrain the causes of this loss and especially to investigate whether the observed resilience losses can be attributed to anthropogenic climate and land-use change. Our results establish a firm basis for a global, satellite-driven monitoring system of ecosystem resilience.

## Online content

Any methods, additional references, Nature Research reporting summaries, source data, extended data, supplementary information, acknowledgements, peer review information; details of author contributions and competing interests; and statements of data and code availability are available at https://doi.org/10.1038/ s41558-022-01352-2.

Received: 30 August 2021; Accepted: 25 March 2022;

Published online: 28 April 2022

<span id="page-6-20"></span><span id="page-6-11"></span><span id="page-6-10"></span><span id="page-6-9"></span><span id="page-6-8"></span><span id="page-6-7"></span><span id="page-6-6"></span><span id="page-6-5"></span><span id="page-6-4"></span><span id="page-6-3"></span><span id="page-6-2"></span><span id="page-6-1"></span><span id="page-6-0"></span>

## References

1. Verbesselt, J. et al. Remotely sensed resilience of tropical forests. Nat. Clim. Change 6, 1028–1031 (2016).  
2. Lovejoy, T. E. & Nobre, C. Amazon tipping point. Sci. Adv. 4, eaat2340 (2018).  
3. Hubau, W. et al. Asynchronous carbon sink saturation in African and Amazonian tropical forests. Nature 579, 80–87 (2020).  
4. Hirota, M., Holmgren, M., Van Nes, E. H. & Scheffer, M. Global resilience of tropical forest and savanna to critical transitions. Science 334, 232–235 (2011).  
5. Ciemer, C. et al. Higher resilience to climatic disturbances in tropical vegetation exposed to more variable rainfall. Nat. Geosci. 12, 174–179 (2019).  
6. Boers, N., Marwan, N. & Barbosa, H. M. J. A deforestation-induced tipping point for the South American monsoon system. Sci. Rep. 49, 41489 (2017).  
7. Lasslop, G., Brovkin, V., Reick, C. H., Bathiany, S. & Kloster, S. Multiple stable states of tree cover in a global land surface model due to a fire– vegetation feedback. Geophys. Res. Lett. 43, 6324–6331 (2016).  
8. Abis, B. & Brovkin, V. Environmental conditions for alternative tree-cover states in high latitudes. Biogeosciences 14, 511–527 (2017).  
9. Bastiaansen, R. et al. Multistability of model and real dryland ecosystems through spatial self-organization. Proc. Natl Acad. Sci. USA 115, 11256–11261 (2018).  
10. Lewis, S. L., Wheeler, C. E., Mitchard, E. T. & Koch, A. Restoring natural forests is the best way to remove atmospheric carbon. Nature 568, 25–28 (2019).  
11. Peterson, G., Allen, C. R. & Holling, C. S. Ecological resilience, biodiversity, and scale. Ecosystems 1, 6–18 (1998).  
12. Folke, C. et al. Regime shifts, resilience, in ecosystem management. Annu. Rev. Ecol. Evol. Syst. 35, 557–581 (2004).  
13. Arani, B. M., Carpenter, S. R., Lahti, L., van Nes, E. H. & Scheffer, M. Exit time as a measure of ecological resilience. Science 372, eaay4895 (2021).  
14. Einstein, A. Über die von der molekularkinetischen Theorie der Wärme geforderte Bewegung von in ruhenden Flüssigkeiten suspendierten Teilchen. Ann. der Phys. 322, 549–560 (1905).  
15. Nyquist, H. Thermal agitation of electric charge in conductors. Phys. Rev. 32, 110–113 (1928).  
16. Kubo, R. The fluctuation–dissipation theorem. Rep. Prog. Phys. 29, 255–284 (1966).  
17. Marconi, U. M. B., Puglisi, A., Rondoni, L. & Vulpiani, A. Fluctuation– dissipation: response theory in statistical physics. Phys. Rep. 461, 111–195 (2008).  
18. Groth, A., Ghil, M., Hallegatte, S. & Dumas, P. The role of oscillatory modes in US business cycles. J. Bus. Cycle Meas. Anal. https://doi.org/10.1787/ jbcma-2015-5jrs0lv715wl (2015).  
19. Groth, A., Dumas, P., Ghil, M. & Hallegatte, S. in Extreme Events: Observations, Modeling, and Economics (eds Chavez, M. et al.) 343–360 (Wiley, 2015).  
20. Gritsun, A. & Branstator, G. Climate response using a three-dimensional operator based on the fluctuation-dissipation theorem. J. Atmos. Sci. 64, 2558–2575 (2007).  
21. Majda, A. J., Abramov, R. & Gershgorin, B. High skill in low-frequency climate response through fluctuation dissipation theorems despite structural instability. Proc. Natl Acad. Sci. USA 107, 581–586 (2010).  
22. Carpenter, S. R. & Brock, W. A. Rising variance: a leading indicator of ecological transition. Ecol. Lett. 9, 311–318 (2006).  
23. Seddon, A. W., Macias-Fauria, M., Long, P. R., Benz, D. & Willis, K. J. Sensitivity of global terrestrial ecosystems to climate variability. Nature 531, 229–232 (2016).

24. van der Bolt, B., van Nes, E. H., Bathiany, S., Vollebregt, M. E. & Scheffer, M. Climate reddening increases the chance of critical transitions. Nat. Clim. Change 8, 478–484 (2018)  
25. Liu, Y., Kumar, M., Katul, G. G. & Porporato, A. Reduced resilience as an early warning signal of forest mortality. Nat. Clim. Change 9, 880–885 (2019).  
26. Van Nes, E. H. & Scheffer, M. Slow recovery from perturbations as a generic indicator of a nearby catastrophic shift. Am. Nat. 169, 738–747 (2007).  
27. Dakos, V., Van Nes, E. H., d’Odorico, P. & Scheffer, M. Robustness of variance and autocorrelation as indicators of critical slowing down. Ecology 93, 264–271 (2012).  
28. Scheffer, M. et al. Early-warning signals for critical transitions. Nature 461, 53–59 (2009).  
29. Carpenter, S. R. et al. Early warnings of regime shifts: a whole-ecosystem experiment. Science 332, 1079–1082 (2011).  
30. Veraart, A. J. et al. Recovery rates reflect distance to a tipping point in a living system. Nature 481, 357–359 (2012).  
31. Dakos, V. et al. Slowing down as an early warning signal for abrupt climate change. Proc. Natl Acad. Sci. USA 105, 14308–14312 (2008).  
32. Rypdal, M. Early-warning signals for the onsets of Greenland interstadials and the Younger Dryas-preboreal transition. J. Clim. 29, 4047–4056 (2016).  
33. Boers, N. Early-warning signals for Dansgaard–Oeschger events in a high-resolution ice core record. Nat. Commun. 9, 2556 (2018).  
34. Lenton, T. M., Livina, V. N., Dakos, V., van Nes, E. H. & Scheffer, M. Early warning of climate tipping points from critical slowing down: comparing methods to improve robustness. Phil. Trans. R. Soc. A 370, 1185–204 (2012).  
35. Boulton, C. A., Allison, L. C. & Lenton, T. M. Early warning signals of Atlantic Meridional Overturning Circulation collapse in a fully coupled climate model. Nat. Commun. 5, 5752 (2014).  
36. De Keersmaecker, W. et al. How to measure ecosystem stability? An evaluation of the reliability of stability metrics based on remote sensing time series across the major global ecosystems. Glob. Change Biol. 20, 2149–2161 (2014).  
37. De Keersmaecker, W. et al. A model quantifying global vegetation resistance and resilience to short-term climate anomalies and their relationship with vegetation cover. Glob. Ecol. Biogeogr. 24, 539–548 (2015).  
38. Pinzon, J. E. & Tucker, C. J. A non-stationary 1981–2012 AVHRR NDVI3g time series. Remote Sens. 6, 6929–6960 (2014).  
39. Moesinger, L. et al. The global long-term microwave vegetation optical depth climate archive (vodca). Earth Syst. Sci. Data 12, 177–196 (2020).  
40. Boulton, C. A., Lenton, T. & Boers, N. Pronounced loss of Amazon rainforest resilience since the early 2000s. Nat. Clim. Change 12, 271–278 (2022).  
41. Feng, Y. et al. Reduced resilience of terrestrial ecosystems locally is not reflected on a global scale. Commun. Earth Environ. 2, 88 (2021).  
42. Friedl, M. & Sulla-Menashe, D. MCD12C1 MODIS/Terra+Aqua Land Cover Type Yearly L3 Global 0.05 Deg Version 006 (NASA, 2015).  
43. Wang, W., Chen, Y., Becker, S. & Liu, B. Linear trend detection in serially dependent hydrometeorological data based on a variance correction Spearman rho method. Water 7, 7045–7065 (2015).  
44. Boulton, C. A., Good, P. & Lenton, T. M. Early warning signals of simulated Amazon rainforest dieback. Theor. Ecol. 6, 373–384 (2013).  
45. Box, E. O., Holben, B. N. & Kalb, V. Accuracy of the AVHRR vegetation index as a predictor of biomass, primary productivity and net CO2 flux. Vegetatio 80, 71–89 (1989).  
46. Liu, L., Zhang, Y., Wu, S., Li, S. & Qin, D. Water memory effects and their impacts on global vegetation productivity and resilience. Sci. Rep. 8, 2962 (2018).  
47. Schwalm, C. R. et al. Global patterns of drought recovery. Nature 548, 202–205 (2017). Publisher’s note Springer Nature remains neutral with regard to jurisdictional claims in published maps and institutional affiliations. (cc) (4) Open Access This article is licensed under a Creative Commons Attribution 4.0 International License, which permits use, sharing, adaptation, distribution and reproduction in any medium or format, as long as you give appropriate credit to the original author(s) and the source, provide a link to the Creative Commons license, and indicate if changes were made. The images or other third party material in this article are included in the article’s Creative Commons license, unless indicated otherwise in a credit line to the material. If material is not included in the article’s Creative Commons license and your intended use is not permitted by statutory regulation or exceeds the permitted use, you will need to obtain permission directly from the copyright holder. To view a copy of this license, visit http://creativecommons. org/licenses/by/4.0/. © The Author(s) 2022

## Methods

Data preparation. We use two vegetation datasets in our analysis to provide a holistic view of vegetation response to shocks and stresses. (1) VOD at 0.25° spatial resolution; specifically, we employ the Ku-band and use daily values for the period 1992–201739. Note that we do not use the entire VOD data record (1987–) as some pixels exhibit extreme discontinuities before 1992 (Extended Data Fig. 6). We posit that this is due to the change from Special Sensor Microwave/ Imager satellite F08 to F11 in the VOD dataset39. While we observe these discontinuities only in the tropics, we choose to discard all data before 1992 for consistency; it should be noted, however, that our global-scale results are robust whether we use 1987 or 1992 as our first year of data (Extended Data Fig. 6). (2) NDVI (from AVHRR) at 1/12° spatial and 15-day temporal resolution for the period 1981–2015; specifically, we use GIMMSv3g38. We further use the moderate-resolution imaging spectroradiometer (MODIS) MCD12C1 land-cover database (2014 annual composite, resampled via the mode of land covers in each VOD/NDVI pixel)42 to break our analyses into distinct land-cover types (for example, Extended Data Fig. 6).

To limit the impact of anthropogenic land use on our results, we further use MODIS MCD12Q1 (500m, annually 2001–2017) land-cover data to identify any pixels that were at any point during the period 2001–2017 subject to human land use (for example, urban, cropland). We then remove any NDVI/VOD pixels that had one or more anthropogenic land-cover pixels (at least one 500m pixel) in at least one year between 2001 and 2017. This step helps to remove pixels that, for example, were once logged and then returned to grasslands; those pixels would not be classified as ‘anthropogenic’ for the entire period following the logging and thus might introduce spurious results. While this does not completely eliminate anthropogenic influence from our results (we do not have sufficient land-cover data before the MODIS sensing period), it conservatively removes all 0.25° (~25×25 km) regions where human use occurred. We thus cannot completely rule out the influence of human-driven land-cover change on our results at the global scale but have endeavoured to remove it to the furthest extent possible given data limitations. As a final robustness check, we have also used the ref. 48 global deforestation dataset to remove any pixels from our long-term trend data (Fig. 4) that suffered forest loss (Supplementary Figs. 6 and 7); as this dataset also includes non-anthropogenic forest loss—for example, due to natural fires—it serves as an even more conservative land-cover removal step. Removing these additional pixels does not substantially impact our reported long-term trend results or our inferred conclusions.

Cloud cover and other data artefacts are removed from the NDVI data using an upward-smoothing approach to gap filling49. VOD data are resampled to a twice-monthly time step to match the temporal resolution of the NDVI data by taking the median of each time window; this step ensures that divergent results between the two vegetation datasets are not due to spatial or temporal sampling differences. Using these cleaned and evenly sampled time series, we then deseason and detrend the data using seasonal trend decomposition by loess (STL50–52). We decompose the full-year signal using a period of 24 (one year at bi-monthly time sampling) and an adaptive loess filter. We use a value of 47 for the trend smoother (one point less than two years) and 25 for the low-pass filter (one point more than one year), according to the rules of thumb originally presented by ref. 50 (see code archive53 for details). We then maintain the residual (deseasoned and detrended) time-series term for analysis.

Note that the VOD dataset is a multi-satellite composite, with variable overlap between different input Ku-band datasets39. As multiple datasets are averaged in different configurations throughout the VOD period, there is the potential for changes in noise levels that could influence the computed AC1 and variance values if the underlying signal (for example, vegetation) changes on a slower timescale than the measurement noise. Stronger averaging associated with an increasing number of satellites would lead to step-wise increases in AC1 and step-wise decreases in variance.

For the period we consider, we do not see step changes in AC1 or variance as would be expected if the noise level or character changed with the introduction or removal of a new satellite; indeed, we see consistent resilience loss during long periods of constant satellite configurations (for example, 2002–2009, Extended Data Fig. 6). Furthermore, there are no contemporaneous jumps in the variance, which would also be expected to change with shifts in data averaging. We posit that the changes in AC1 and variance that we observe are highly unlikely to be driven by data aggregation and are instead representative of a global change in vegetation resilience.

Perturbation detection and recovery analysis. We use two methods to detect perturbations in our residual time series: (1) a moving-average54 and (2) a linear-fit approach55. For both methods, we use an 18-point (9 month) moving window over our residual time series and calculate either the simple mean difference between the first and second halves of our moving window (method 1) or a linear trend over the moving window (method 2). We then smooth these resultant derivative time series with a Savitzky–Golay filter (7 points, first order) to remove high-frequency noise56. Finally, we isolate any derivative values above the 99th percentile and label consecutive time steps as individual disturbance periods. We then use the highest peak within each disturbance as the perturbation date. Note

that the results of our analysis are nearly identical whether we use method (1) or method (2) to detect perturbations; thus, we present here only data based on method (1). In our tests, a comparable set of disturbances was found using 12-, 24-, 36- and 72-point moving windows, which resulted in similar spatial (for example, Fig. 2) and global (for example, Fig. 3) patterns; for simplicity, we present only results using the 18-point moving window here.

As we use a percentile approach to delineate large perturbations, we will not always capture each perturbation for a given time series; our detected perturbations will be biased towards the largest excursion within each individual time series. We acknowledge that not all events will be equally represented in both the VOD and NDVI datasets; in the case where a much stronger response is engendered in one dataset than the other, the percentile threshold may not identify the same event in both time series. Furthermore, we will by construction detect some non-significant perturbations, in particular for the case where a given time series does not experience a strong disturbance. We thus impose the condition that the raw time series must descend more than 0.01 to be considered a valid perturbation. While we do not identify every perturbation over the entirety of both datasets, we generate a large and diverse set of recovery rates that are well distributed in space and time. To ensure that our estimated recovery rates represent a return to the previous state, and not a transition to a new vegetation regime, we further apply the condition that the five years of data before and after the disturbance must pass a two-sample Kolmogorov– Smirnov test (P<0.05). We choose five years as our baseline to minimize the impact of long-term (for example, decadal) changes in vegetation state while maintaining enough data on both sides of the transition for a robust comparison.

For each detected time-series perturbation, we then find the local minimum of the residual time series with a two-month constraint to account for the fact that disturbances are often detected before the residual time series reaches its lowest point. We then take a period of five years after the local minimum and fit an exponential function, capturing both the exponent r and the coefficient of determination R2 . To create the map for Fig. 2, if there is more than one transition at a given pixel location, we use the average recovery rate of all transitions. For Fig. 3, we maintain all recovery rates (for example, a single time series could contribute more than one recovery rate). We note that most locations studied have only one significant transition during the study period, and it is a relatively small number that have two or more. The computed transition points and recovery rates can be found in our data repository53.

Resilience estimation. Resilience is defined as the capacity to recover from external perturbations11,12. Quantitatively, it can be determined in terms of the recovery rate r after a perturbation to some value  $x _ 0$ :

$$x ( t ) \approx x _ 0 e ^ { r t }$$

where x(t) is the state of the system at time t after the perturbation. If r is negative, the system will recover to its equilibrium state at rate ∣r∣. The characteristic recovery time is given by  $| r | ^ { - 1 }$ . Note that for positive  $r$ , the initial perturbation would instead be amplified, indicating that the system is not resilient. Empirically, we estimate r for each perturbation in each residual NDVI and VOD time series as described in the previous section.

The AC1, a measure of how strongly correlated neighbouring time spans of a time series are, has been suggested as a measure for resilience1,23–25,57 and more generally as an early-warning indicator for forthcoming critical transitions28,31. Theoretically, this can be motivated from a linearization of the stochastic dynamics around a given equilibrium point  $x ^ *$ . For the fluctuations  $\bar { x } = x - x ^ *$   $\frac { d x } { d t } = \kappa \bar { x } + \sigma \eta ,$ 

which defines an Ornstein-Uhlenbeck process with linear damping rate  $\kappa \! < \! 0$  and white-noise forcing with standard deviation  $\sigma > 0$ . It can be shown that the variance  $\langle \bar { x } ^ { 2 } \rangle$  and lag- $n$  autocorrelation  $\alpha ( n )$  of the stochastic process obtained from a discretization of the Ornstein–Uhlenbeck process into time steps Δt are given by58 ⟨x ¯2 ⟩ = σ2 1 − e2κΔt ≈− σ2 2κΔt

and

$$\alpha ( n ) = e ^ { n \kappa \Delta t } \, .$$

If the stability of an equilibrium state gradually decreases, κ will approach zero from below, and correspondingly, the variance  $\langle \bar { x } ^ { 2 } \rangle$  will diverge to positive infinity and the AC1 α(1) will increase towards+1. These increases in the damping rate  $\kappa$ , as well as the variance of the fluctuations  $\langle \bar { x } ^ 2 \rangle$  and the AC1  $\alpha ( 1 )$  can thus serve as precursor signals for a forthcoming critical transition and, in relative terms, as measures for stability or resilience changes.

The theoretical estimates for the recovery rates shown in Fig. 2b for AC1 and in Fig. 2c for the variance are given in terms of the damping rate  $\kappa$ , obtained by inverting the preceding equations. For the variance, an estimate of the driving noise  $\sigma _ r$  is also needed, which we obtain from

<span id="page-9-3"></span>
$$\frac { d \bar { x } } { d t } = r \bar { x } + \sigma _ r \eta ,$$

where we used the empirically estimated recovery rate r rather than the damping rate κ on the right-hand side. Practically, we obtain very similar theoretical expressions for the variance when computed using the  $\sigma _ { x }$  obtained when putting  $\kappa$ 

For an empirical confirmation of the FDT, we thus have to show that for the observed vegetation data, an exponential relationship between the AC1 and the recovery rate r, as well as a power-law (1/r) relationship between the variance and the recovery rate r, hold. It is important to note that for the comparison between empirical recovery rates and AC1 or variance, we consider only time series that eventually return to their pre-disturbance state, implying that the residual time series under study are, apart from infrequent large perturbations, approximately stationary. Long-term trend estimation. To better understand temporal changes in vegetation resilience, we calculate the AC1 and variance on moving windows (with a size of 3, 5 and 7 years) over each entire residual time series. Using these windowed AC1 and variance measurements, we calculate Kendall–Tau59 statistics to check for increasing or decreasing trends. As our rolling-window data are by construction serially correlated, we test for statistical significance based on a set of 10,000 phase-shuffled surrogates, which preserve the variance and autocorrelation function of the original time series31–33. These phase surrogates are obtained by computing the Fourier transform of the original time series, uniformly randomly shuffling their phases and then applying an inverse Fourier transform to each of them. We then calculate the probability that our measured AC1 Kendall–Tau trends are significant using a threshold of P<0.05. Finally, we discard six months of data at either end of each time series before calculating trends, as the variance and autocorrelation of the residual produced by the STL procedure are less reliable within one half of the length of the seasonal decomposition window. The python codes to replicate our trend estimation procedure can be found in our code repository53.

The satellite data used in this study are publicly available38,39,42. The data used for Figs. 2 and 3 are available via Zenodo: https://doi.org/10.5281/zenodo.5816934.

<span id="page-9-2"></span><span id="page-9-1"></span><span id="page-9-0"></span>The Python codes used in this study are available via Zenodo: https://doi. org/10.5281/zenodo.5816934.

instead of r into the preceding equation (Supplementary Fig. 4). Data availability Code availability References  
48. Hansen, M. C. et al. High-resolution global maps of 21st-century forest cover change. Science 342, 850–853 (2013).  
49. Chen, J. et al. A simple method for reconstructing a high-quality NDVI time-series data set based on the Savitzky–Golay filter. Remote Sens. Environ. 91, 332–344 (2004).  
50. Cleveland, R. B., Cleveland, W. S., McRae, J. E. & Terpenning, I. Stl: a seasonal-trend decomposition procedure based on loess. J. Off. Stat. 6, 3–73 (1990).  
51. Donner, R. et al. Spatial patterns of linear and nonparametric long-term trends in Baltic sea-level variability. Nonlinear Process. Geophys. 19, 95–111 (2012).

52. Smith, T. & Bookhagen, B. Changes in seasonal snow water equivalent distribution in high mountain Asia (1987 to 2009). Sci. Adv. 4, e1701550 (2018).  
53. Smith, T., Boers, N. & Traxl, D. Global vegetation resilience estimation. Zenodo https://doi.org/10.5281/zenodo.5816934 (2022).  
54. Rousseau, D.-D. et al. (MIS3 & 2) millennial oscillations in Greenland dust and Eurasian aeolian records—a paleosol perspective. Quat. Sci. Rev. 196, 99–113 (2017).  
55. Boulton, C. A. & Lenton, T. M. A new method for detecting abrupt shifts in time series. F1000Research 8, 746 (2019).  
56. Savitzky, A. & Golay, M. J. Smoothing and differentiation of data by simplified least squares procedures. Anal. Chem. 36, 1627–1639 (1964).  
57. Scheffer, M., Carpenter, S. R., Dakos, V. & van Nes, E. H. Generic indicators of ecological resilience: inferring the chance of a critical transition. Annu. Rev. Ecol. Evol. Syst. 46, 145–167 (2015).  
58. Djikstra, H. Nonlinear Climate Dynamics (Cambridge Univ. Press, 2013).  
59. Kendall, M. G. Rank Correlation Methods (Griffin, 1948).

<span id="page-9-10"></span><span id="page-9-9"></span><span id="page-9-8"></span><span id="page-9-7"></span><span id="page-9-6"></span><span id="page-9-5"></span><span id="page-9-4"></span>

## Acknowledgements

The State of Brandenburg (Germany) through the Ministry of Science and Education supported T.S. and D.T. for part of this study. T.S. also acknowledges support from the BMBF ORYCS project. D.T. acknowledges funding from the ClimXtreme project of the BMBF (German Federal Ministry of Education and Research) under grant 01LP1902J. N.B. acknowledges funding by the Volkswagen foundation. This is TiPES contribution no. 144; the TiPES (Tipping Points in the Earth System) project has received funding from the European Union’s Horizon 2020 research and innovation programme under grant agreement no. 820970.

## Author contributions

N.B. conceived the study. All authors designed the study methodology. T.S. processed the data and performed the numerical analysis with contributions from N.B. and D.T. All authors interpreted the results. T.S. and N.B. wrote the manuscript with contributions from D.T.

## Funding

Open access funding provided by Universität Potsdam.

Competing interests The authors declare no competing interests.

Additional information Extended data is available for this paper at https://doi.org/10.1038/s41558-022-01352-2. Supplementary information The online version contains supplementary material available at https://doi.org/10.1038/s41558-022-01352-2. Correspondence and requests for materials should be addressed to Taylor Smith. Peer review information Nature Climate Change thanks Ingrid van de Leemput and the other, anonymous, reviewer(s) for their contribution to the peer review of this work. Reprints and permissions information is available at www.nature.com/reprints.

a

0.8 .7

| 30 30°              |           |                                        |            |      |             |       |                                        |    |       |
|---------------------|-----------|----------------------------------------|------------|------|-------------|-------|----------------------------------------|----|-------|
|                     |           |                                        |            |      |             |       |                                        |    | 0     |
| 180°W               |           | 120°W                                  | 60°W       |      | 60°E        | 120°E | 180°E                                  |    |       |
| (b) 0.9 0.7 0.6 0.5 |           |                                        | m or 1 M M |      |             |       |                                        |    | 0.1   |
|                     |           |                                        |            |      | V           |       |                                        |    | 0.05  |
|                     |           | Raw NDVI Deseasoned and Detrended NDVI |            |      |             |       |                                        |    | -0.05 |
| 0.4 0.05 (c)        | 1984 1988 |                                        | 1992       | 1996 | 2000 - 2004 | 2008  | 2012                                   | 20 | .1    |
| .0                  |           |                                        |            |      |             |       | Residual Subset                        |    |       |
| 0.10                |           |                                        |            |      |             |       | Exp. Fit Exponent = -0.734 R^2 = 0.176 |    |       |
| 15                  |           |                                        |            |      |             |       | Exp. Fit Exponent = -1.14 R 2 = 0.317  |    |       |

| -0.20 | 2008 | 2009 | 2010 | 2011 |  | 2012 | 2013 | 2014 | 2015 |
|-------|------|------|------|------|--|------|------|------|------|
| Date  |      |      |      |      |  |      |      |      |      |

Extended Data Fig. 1 | Global vegetation data. (a) Global long-term mean of normalized difference vegetation index (NDVI, 1981-2015). (b) Time series for a given location (8.375∘ S, 50.875∘ W). Raw time series in black, with deseasoned and detrended time series residual in blue (see Methods for details). (c) Recovery of the exemplary time series to the previous mean state after a rapid transition, with commensurate exponential fit. Rare large disturbances can be used to track the recovery of vegetation and assign a recovery rate using an exponential fit.

(a) 60 °

Empirically Estimated Recovery Rate

60 0 1.2 120°W -1.0 60°W -0.8 0 -0.6 60°E 120°E 180 -0.4 -0.2 180° -0.6 90°W 0 90°E -0.4 -0.2 AC1-based Recovery Rate 180° 180° -0.6 90°W 0 90°E -0.4 -0.2 Variance-based Recovery Rate 180

c)

-0.4 -0.2 0.0 0. 0.4

Relative Deviation of Recovery Rate (from AC1)

-0.4 -0.2 Relative Deviation of Recovery Rate (from Variance)

Extended Data Fig. 2 | Global distribution of recovery rates. (a) Recovery rate (for well-determined exponential fits, R2> 0.2) for Normalized Difference Vegetatation Index (NDVI, n=256,807 perturbations for 227,079 unique locations). (b) Theoretical estimate of the recovery rate computed from the AC1 of the detrended and deseasoned NDVI time series at each location (c) Theoretical estimate of the recovery rate computed from the variance of the detrended and deseasoned NDVI time series at each location. Bare earth, snow, and anthropogenic landcovers have been excluded from the analysis using MODIS landcover data. Note the sparsity of grid cells where there have been abrupt shocks that can be exploited to estimate the recovery rate (a), as opposed to theoretical measures (b,c) which can be computed for all grid cells with vegetation. Also note the similarity of the spatial patterns in (b) and (c), and their resemblance to the spatial pattern shown in (a) as far as there are values for the recovery rate available. Relative deviation of theoretical recovery rate estimated from (d) AC1 and (e) variance.

| 0.90 (a) 0.85 | Binned Medians ed Means                                   |
|---------------|-----------------------------------------------------------|
| 0.80          | xponential Fit (R^2 > 0.3)                                |
| 0.75          |                                                           |
| 0.7           |                                                           |
| 0.            |                                                           |
| 0.60          |                                                           |
| 0.55          |                                                           |
| 0.5           | 1.0 -0.8 0.6 -0.4 -0.2 0.0 Recovery Rate                  |
| 0.90          | Binned Medians (R^{2 > 0.1) - Binned Medians (R^2 > 0.2)  |
| 0.85          |                                                           |
| 0.80          | Binned Medians (R^ 2 > 0.3) - Binned Medians (R^ 2 > 0.4) |
|               |                                                           |
| 0.75          | Binned Medians (R^2 > 0.5)                                |
| 0.70          |                                                           |

| 0.006 (b)     | Binned Medians                                                |           |     |
|---------------|---------------------------------------------------------------|-----------|-----|
| 0.005         | - Binned Means - Mean Theoretical Variance                    |           |     |
| 0.004         | Power Law Fit (R^ 2 > 0.3) - 22                               |           |     |
| 0.003         |                                                               |           |     |
| 0.00          |                                                               |           |     |
| 0.001         |                                                               |           |     |
| 0.000         | -1.0 -0.8 -0.6 Recovery Rate                                  | -0.4 -0.2 | 0.0 |
| 0.006 (d)     | Binned Medians (R^ 2 > 0.1)                                   |           |     |
| 0.005         | Binned Medians (R^ 2 > 0.2) - Binned Medians (R^2 > 0.3)      |           |     |
| 0.004 o 0.003 | - Binned Medians (R^ 2 > 0.4) Binned Medians (R^2 > 0.5) - 22 |           |     |

| 0.60 |    |            |     |   |      |     |      |      |     |
|------|----|------------|-----|---|------|-----|------|------|-----|
| 0.55 |    |            |     |   |      |     |      |      |     |
|      | .6 | 0 0.4 -0.2 | 0.0 | 0 | -0.8 | 0.6 | -0.4 | -0.2 | 0.0 |

Recovery Rate

Recovery Rate

Extended Data Fig. 3 | Empirical confirmation of recovery rates. Comparison between measured recovery rates and theoretical resilience metrics for NDVI data. (a) AC1 versus recovery rates r from exponential fits to recovering time series with R2> 0.3; the magenta (blue) line shows binned medians (means), which are close to the exponential fit of the empirical relationship between recovery rate and AC1 values (black line). Gray shading shows data interquartile range. (b) Same as (a) but for the variance. The variance does not show the expected power-law relationship with the recovery rate; there are substantial deviations from the theoretically expected ⟨x2⟩ = −σ2 r /2r relationship (black line), where we use the spatial mean of the driving noise σr . The mean variance and corresponding interquartile range is also shown for the case where the individual σr values for each grid cell are used to compute the variance (orange line, with shaded interquartile range). (c) Binned medians of AC1 as a function of the empirically measured recovery rate r, for increasing thresholds on R2 of the exponential fit to the recovering time series after abrupt transitions, as indicated in the legend. (d) Same as (c) but for the variance. Low R2 variance medians in (d) plot on top of each other until R2> 0.3.

| 64 (a)  | inn d Medians eans ntial Fit (R^ 2 > 0.3)               |      |     |
|---------|---------------------------------------------------------|------|-----|
|         | 1.0 -0.8 0.6 -0.4 Recovery Rate                         | -0.2 | 0.0 |
| 0.8 (c) | Binned Medians (R^ 2 > 0.1)                             |      |     |
| 0.7     | Binned Medians (R^ 2 > 0.2)                             |      |     |
|         | Binned Medians (R^ 2 > 0.3)                             |      |     |
|         | Binned Medians (R^ 2 > 0.4) Binned Medians (R^{2 > 0.5) |      |     |

| 0006 (b)  | Binned Medians                                                 |      |     |
|-----------|----------------------------------------------------------------|------|-----|
| 0.005     | - Binned Means — Mean Theoretical Variance                     |      |     |
| 0.004     | - Power Law Fit (R^ 2 > 0.3) - 22                              |      |     |
| 0.003     |                                                                |      |     |
| 0,002     |                                                                |      |     |
| 0.001     |                                                                |      |     |
| 0.000     | 1.0 -0.8 0.6 -0.4 Recovery Rate                                | -0.2 | 0.0 |
| 0.006 (d) | Binned Medians (R^2 > 0.1)                                     |      |     |
| 0.005     | - Binned Medians (R 2 > 0.2) -- Binned Medians (R2 > 0.3)      |      |     |
| 0.004     | – Binned Medians (R^ 2 > 0.4) - Binned Medians (R^2 > 0.5) 212 |      |     |

0.0

## Recovery Rate

## Recovery Rate

Extended Data Fig. 4 | Empirical confirmation of recovery rates. Comparison between measured recovery rates and theoretical resilience metrics for VOD data when using the entire time series to calculate theoretical resilience. (a) AC1 versus recovery rates r from exponential fits to recovering time series with R2> 0.3; the magenta (blue) line shows binned medians (means), which are close to the exponential fit of the empirical relationship between recovery rate and AC1 values (black line). Gray shading shows data interquartile range. (b) Same as (a) but for the variance. The variance indeed shows the expected power-law relationship with the recovery rate; there remain deviations from the theoretically expected ⟨x2⟩ = −σ2 r /2r relationship (black line), where we use the spatial mean of the driving noise σr . The mean variance and corresponding interquartile range is also shown for the case where the individual σr values for each grid cell are used to compute the variance (orange line, with shaded interquartile range). (c) Binned medians of AC1 as a function of the empirically measured recovery rate r, for increasing thresholds on R2 of the exponential fit to the recovering time series after abrupt transitions, as indicated in the legend. (d) Same as (c) but for the variance. Low R2 variance medians in (d) plot on top of each other until R2> 0.3.

(a) 60°

Vari

Extended Data Fig. 5 | Global resilience trends by metric. Statistically significant (p < 0.05) trends in vegetation optical depth (VOD) (a,c,e) AC1 and (b,d,f) variance for the time periods (a,b) 1992–2017, (c,d) 1992–2004, and (e,f) 2004–2017.

(a)

|      |    |           | 0.00250 (1) 0.00225 |    |
|------|----|-----------|---------------------|----|
|      |    |           | 0.0020 001 0.0015   |    |
|      |    |           | 50.00125            |    |
|      |    |           | 0.0010              |    |
|      |    |           | 0.00075             |    |
|      |    |           | 0.0005              |    |
|      |    |           | 0.00250 (1)         |    |
|      |    |           | 0.00225             |    |
|      | an |           | 0.0020 0.0017       |    |
|      |    |           | \$ 0.00150          |    |
|      |    |           | 5 0.00125           |    |
| Date |    |           | 0.00100             |    |
|      |    |           | 0.00075             |    |
|      |    | 2012 2016 | 0.000               | 16 |
|      |    |           | 0.00250 (f)         |    |
|      |    |           | 0.0022              |    |
|      |    |           | 0.00200             |    |
|      |    |           | 0.00175             |    |
|      |    |           | 0.00150 5 0.0012 01 |    |

016

| verg                   |                      |
|------------------------|----------------------|
| Evergreen              | 24980)               |
| Decid nee              | (n=13714)            |
| Decid                  | 83)                  |
| Mixed Forests (n=6358) | Grasslands (n=24611) |

Extended Data Fig. 6 | Global resilience time series by land-cover. Rolling-window AC1 for different land cover types in vegetation optical depth (VOD) data. Top row: three-year window, middle row: five-year window, bottom row: seven-year window. AC1 in left column and variance in right column. Each line covers one land-cover type. 1992 shown as black dashed line, with light colors representing data potentially contaminated by discontinuities before 1992. Note that only the broadleaf evergreen class shows a distinct drop before 1992. Globally coherent changes in resilience are visible across all land-cover types and with different moving window sizes.

## (a) g

80° 120° 60 6.7% Both Sig. Negative 28.9% One Sig. Negative

0 2.6% Mixed Sig. Trends 60° 7.6% 120° 4 80

(b)

One Sig. Positive Both Sig. Positive

80° -120° -60° 7% Both Sig. Negative 27% One Sig. Negative 0 3.5% Mixed Sig. Trends 60° 7.2% One Sig. Positive 120° 180 15.2% Both Sig. Positive

(c)

30 60

0

Both Sig. Negative One Sig. Negative

6.8%

Mixed Sig. Trends

60° 43.9% One Sig. Positive 120° 180 15.5% Both Sig. Positive

Extended Data Fig. 7 | Global resilience trends. Direction (+/-) of global resilience trends (a: 2000-2017, b: 2002-2017, c: 2004-2017) for AC1 and variance, using vegetation optical depth (VOD) data. Bare earth, snow, and anthropogenic land covers are excluded from the analysis (white areas, see Methods). Linear trends are calculated based on five-year rolling window AC1 and variance estimates; only trends with p <0.05 in either AC1 or variance are shown in color (see Methods for details on significance testing). Pixels with mixed significant trends (for example, AC1 positive, variance negative) are shown in gray.
