---
key: smith2023natecolevol
title: "Reliability of vegetation resilience estimates depends on biomass density"
doi: 10.1038/s41559-023-02194-7
original_file: "smith2023nee.pdf"
extracted_with: "marker-pdf, version 2.2.1 (--mode fast), 13s"
extracted: 2026-12-14
---
https://doi.org/10.1038/s41559-023-02194-7

## Reliability of vegetation resilience estimates depends on biomass density

Received: 15 February 2023 Accepted: 8 August 2023

Published online: 14 September 2023

Taylor Smith 1 & Niklas Boers2,3,4

Check for updates

Concerns have been raised that the resilience of vegetated ecosystems may be negatively impacted by ongoing anthropogenic climate and land-use change at the global scale. Several recent studies present global vegetation resilience trends based on satellite data using diverse methodological set-ups. Here, upon a systematic comparison of data sets, spatial and temporal pre-processing, and resilience estimation methods, we propose a methodology that avoids different biases present in previous results. Nevertheless, we find that resilience estimation using optical satellite vegetation data is broadly problematic in dense tropical and high-latitude boreal forests, regardless of the vegetation index chosen. However, for wide parts of the mid-latitudes—especially with low biomass density—resilience can be reliably estimated using several optical vegetation indices. We infer a spatially consistent global pattern of resilience gain and loss across vegetation indices, with more regions facing declining resilience, especially in Africa, Australia and central Asia.

Vegetated ecosystems worldwide are threatened by both intensifying land use and the growing impacts of anthropogenic climate change such as the increasing frequency and severity of droughts and heat waves1 . Thoroughly monitoring the resilience of natural vegetation to changing shocks and stressors is therefore of crucial importance for anticipating and mitigating the impacts of ecosystem shifts, most importantly in terms of ecosystem services, food security and biodiversity loss2 .

A common approach to quantify the resilience of a given system is based on estimating its recovery rate from large perturbations3 ; the less resilient a system, the longer it will take to recover. A growing number of studies rely on satellite data to understand the climatic drivers of spatial variations in ecosystem resilience4,5 and to quantify resilience changes through time3,6–8 based on the concept of critical slowing down (CSD). CSD refers to the fact that, as a given system loses resilience, the restoring rate to its equilibrium state weakens, which can be measured in terms of rising variance and lag-one autocorrelation (AC1)9–12; the latter two CSD indicators have also been termed ‘early-warning signals’11. The core of the CSD framework is that indicators such as AC1 or variance are theoretically related to the recovery rate of the system from large

perturbations and in that sense to its resilience. CSD hence provides a theoretical framework to estimate resilience and variations thereof from time series data, even in cases without a catastrophic shift13; more direct ways to detect CSD—focusing directly on the restoring rate of the linearized dynamics—have also been proposed3,14–16.

CSD has been applied to quantify changes in resilience or system stability in a wide range of contexts, including paleoclimate10,17, present-day ice sheet dynamics18,19, ocean circulation systems15,20 and both global3,6,8 and regional7 vegetation systems. It should be emphasized, however, that CSD indicators are not the same as resilience but rather serve as proxies for resilience changes. In particular, there may in principle be other reasons for increasing variance or AC1 than CSD associated with resilience loss. This is why it is important to at least investigate both the AC1 and variance together and test whether their behaviour is consistent21. Note that, in situations with very high amplitudes of driving noise, CSD-based signs of resilience changes, or precursor signals of impending critical transitions, can be complemented or even replaced by investigations of so-called flickering, which arises when—in response to the strong noise forcing—the system begins to temporarily jump forth and back between alternative stable states22.

1 Institute of Geosciences, Universität Potsdam, Potsdam, Germany. 2 Earth System Modelling, School of Engineering and Design, Technical University of Munich, Munich, Germany. 3 Potsdam Institute for Climate Impact Research, Potsdam, Germany. 4 Department of Mathematics and Global Systems Institute, University of Exeter, Exeter, UK. e-mail: tasmith@uni-potsdam.de

The theoretical relationships between the CSD indicators variance and AC1 and empirical estimates of the recovery rate after large perturbations have recently been confirmed for vegetation systems using global vegetation optical depth data3 . However, the reliability of resilience estimates inferred from satellite vegetation data remains difficult to quantify, especially given the wide range of data sets available to monitor ecosystem health. The role of data aggregation (for example, spatial or temporal resolution) in biasing resilience estimates is also not well constrained. To obtain continuous records for longer periods, data are often constructed by combining signals from different satellites and sensors that were active across different time spans23–25. As different sensors generally have varying signal-to-noise ratios, this leads to non-stationary higher-order statistical characteristics even if means and trends are adjusted; this can therefore easily lead to spurious changes in CSD indicators that might be erroneously attributed to resilience changes26.

Even with single-sensor products—for example, the range of vegetation indices provided by the Moderate Resolution Imaging Spectroradiometer (MODIS) instrument—it is not a priori clear whether the data capture the underlying vegetation dynamics sufficiently to be suitable for measuring vegetation resilience. Moreover, the effect of the level of temporal and spatial aggregation on the reliability of inferred resilience changes remains an open question. It has recently been shown that resilience estimates cannot easily be compared across land-cover types due to different baseline values for CSD-based resilience indicators5 ; the suitability and reliability of resilience indicators may also vary across vegetation types. Finally, in addition to using different data sets and resilience indicators, most studies quantifying vegetation resilience at regional to global scales do not agree on the specific methods used to pre-process satellite vegetation data before the analyses (for example, how to handle data gaps), which may lead to additional biases in CSD-based resilience indicators.

In this work, we first compare different data pre-processing methods used in recent studies quantifying vegetation resilience from satellite data by using synthetic data with known properties. This allows us to identify optimal choices for removing long-term nonlinear trends and seasonality, both of which can lead to biases in CSD-based resilience indicators. We then use Google Earth Engine27 to process five MODIS vegetation indices—normalized difference vegetation index (NDVI), enhanced vegetation index (EVI), kernel NDVI (kNDVI)28, gross primary productivity (GPP) and leaf area index (LAI)—at a range of spatial resolutions to examine the impact of spatial aggregation. To do so, we use the optimal deseasoning and detrending scheme identified with synthetic data in the first step, followed by the calculation of the restoring rate λ from both the AC1 and variance. Theoretically, both AC1 and variance should lead to the same estimate of the recovery rate λ; deviations between the two estimates can thus be used to quantify the reliability of the corresponding resilience estimate. The translation of these methods to the Google Earth Engine27 environment allows us to explore the suitability of different vegetation indices for measuring the resilience of vegetation systems globally at MODIS-native sensor resolution. We then quantify the impacts of the specific vegetation index, spatial aggregation and land-cover type on the reliability of resilience estimates at the global scale. Finally, we use only those locations where we find robust resilience estimates to explore recent trends in vegetation resilience.

## Comparing data processing schemes

To estimate the resilience of a given ecosystem via CSD, the time series encoding its dynamics must be approximately stationary—that is, long-term nonlinear trends and seasonal signals need to be carefully removed. There exist several methods to decompose a time series into its long-term nonlinear trend, seasonal and residual components3,4,6,29, with commensurate strengths and weaknesses (Fig. 1).

While several recently used approaches remove the majority of the seasonal and long-term nonlinear trend, there remain key differences. First, removing a simple linear trend from data with a nonlinear trend does not yield a stationary time series; there remains a warping in the residual (Fig. 1e,f, black line). This is carried forward into time-explicit estimates of AC1; not only is the AC1 in this case higher than the ‘perfect’ baseline overall (Fig. 1g,h, blue line), but it also does not increase monotonically and shows considerable spurious variations towards the bifurcation-induced transition. Second, seasonal trend decomposition via Loess (STL) (Fig. 1g,h, purple line) has a similar AC1 slope as the perfect baseline when considering a simple seasonality model (STL slope = 0.9, perfect = 1.15) but overall lower AC1; we interpret this as STL overfitting the time series and thus removing too much of the actual signal. Finally, the rolling mean and harmonic fit approach very closely follows the perfect baseline in the simple example (harmonic slope = 1.08, perfect = 1.15) and is still closer to the perfect baseline than STL for the more complex example with variable seasonal timing and amplitude (Fig. 1b,d,f,h). Both the STL and the rolling mean detrender are unstable at the beginning and the end due to the well-known edge effects arising from rolling windows (that is, an incomplete number of data points are used to infer the slow nonlinear trend). We thus infer that, given a long data record (that is, where 2.5 year window can be discarded at the beginning and end for a 5 year rolling mean), the rolling mean followed by a harmonic fitting approach best reproduces the perfectly detrended and deseasoned data (Fig. 1g,h, red line).

It is important to note that optical remote sensing estimates of vegetation are highly dependent on surface cover. This means that data gaps are common, both over short (for example, clouds) and long (for example, winter snow) periods. Not all methods of removing trend and seasonality work equally well in the presence of gaps; for example, STL29 was not originally designed to handle gaps. While there exist gap-aware implementations of the STL algorithm, it remains much more sensitive to gaps than a harmonic deseasoning approach. Regardless of the specific deseasoning method, it has been common practice to interpolate over or fill in missing data to create continuous time series. For example, ref. 6 used climatological means to gap-fill their vegetation data and ref. 3 used an upwards smoothing approach to interpolate over short gaps due to cloud cover. However, such gap filling will have knock-on effects on the stability of deseasoning and detrending methods and can easily induce biases in CSD-based resilience indicators30. In particular, gap filling based on climatology may lead to biases in variance and potentially AC1 if the distribution of gaps is not stationary. It is also not clear whether gap-filling is truly necessary—for a simple synthetic system (Fig. 1a) it can be shown that adding gaps of varying lengths does not bias the AC1 estimate systematically (Methods and Supplementary Figs. 1–3).

Adding longer and longer gaps (for example, up to 9 months of the year) increases the variability of the relationship between the AC1 of gappy and gap-free data but does not bias the relationship between the true AC1 and the AC1 inferred from the gappy data (Supplementary Fig. 2); this also holds true for the variance (Supplementary Fig. 3). Further, temporal resampling—as is often done to time-aggregate optical satellite data—decreases uncertainties in AC1 estimation and implies focusing on longer recovery timescales without biasing the AC1 estimates (Supplementary Fig. 4). We thus conclude that resilience can in fact be well constrained—given sufficiently long data records— without relying on any complex interpolation or gap-filling schemes that might subsequently bias resilience estimators.

From this we can draw two important conclusions: (1) our proposed deseasoning and detrending methodology is robust against data gaps, and (2) data gaps of varying sizes and frequencies found in the spatio-temporal field of real satellite vegetation data are unlikely to produce a systematic bias in CSD-based resilience indicators, at least over sufficiently long time windows. It is important to note that this is not necessarily true for all methods of deseasoning or detrending;

| a                                           |      |                                 |      | Simple sinusoidal model                                       |      |      |                                                                                |      | b    |         |              |                  |      | Variable sinusoidal model                           |      |      |                   |      |
|---------------------------------------------|------|---------------------------------|------|---------------------------------------------------------------|------|------|--------------------------------------------------------------------------------|------|------|---------|--------------|------------------|------|-----------------------------------------------------|------|------|-------------------|------|
|                                             |      |                                 |      |                                                               |      |      |                                                                                |      |      | 1.00    |              |                  |      |                                                     |      |      |                   |      |
|                                             |      | 0.50 0.75 0 0.2) Synthetic data |      |                                                               |      |      |                                                                                |      |      |         |              | 0.50 0.75 = 0.2) |      |                                                     |      |      |                   |      |
|                                             |      |                                 |      |                                                               |      |      |                                                                                |      |      |         | nthetic time |                  |      |                                                     |      |      |                   |      |
| Noiseless synthetic time serie              |      |                                 |      |                                                               |      |      |                                                                                |      |      |         |              |                  |      |                                                     |      |      |                   |      |
|                                             | 1996 |                                 | 2000 | 2004                                                          | 2008 | 2012 | 2016                                                                           | 2020 |      |         | 1996         |                  | 2000 | 2004                                                | 2008 | 2012 | 2016              | 202  |
| d                                           |      |                                 |      |                                                               |      |      |                                                                                |      |      |         |              |                  |      |                                                     |      |      |                   |      |
| Perfectly deseasoned and detrended data     |      |                                 |      |                                                               |      |      |                                                                                |      | 0.05 |         |              |                  |      |                                                     |      |      |                   |      |
|                                             | 996  |                                 | 2000 | 2004                                                          | 2008 | 2012 | 2016                                                                           | 2020 |      |         | 1996         |                  | 2000 | 2004                                                | 2008 | 2012 | 2016              | 2020 |
| f                                           |      |                                 |      |                                                               |      |      |                                                                                |      |      |         |              |                  |      |                                                     |      |      |                   |      |
| Deseasoned and detrended data               |      |                                 |      |                                                               |      |      |                                                                                |      | 0.0  | 0.05    |              |                  |      |                                                     |      |      |                   |      |
|                                             |      |                                 |      | olling m detrend, harmonic deseason TL deseasoning/detrending |      |      |                                                                                |      |      |         |              |                  |      | ol in etrend, harmonic deseason des ning/detrending |      |      |                   |      |
|                                             | 1996 |                                 | 2000 | 2004                                                          | 2008 | 2012 | 2016                                                                           | 2020 |      |         | 1996         |                  | 2000 | 2004                                                | 2008 | 2012 | 2016              | 2020 |
| (n = 1,000) Average rolling autocorrelation |      |                                 |      |                                                               |      |      |                                                                                |      | h    |         |              |                  |      |                                                     |      |      |                   |      |
|                                             |      |                                 |      |                                                               |      |      | son/detrend detrend armonic de eason ong-term daily mean moved, linear detrend |      |      | 0.6 0.4 |              |                  |      |                                                     |      |      |                   | re   |
|                                             |      |                                 |      |                                                               |      |      | TL dese oning/detrending                                                       |      |      | 0.2     |              |                  |      |                                                     |      |      | TL des ing/detren |      |
|                                             | 1996 |                                 | 2000 | 2004                                                          | 2008 | 2012 | 2016                                                                           | 2020 |      |         | 1996         |                  | 2000 | 2004                                                | 2008 | 2012 | 2016              | 2020 |
|                                             |      |                                 |      |                                                               | Year |      |                                                                                |      |      |         |              |                  |      |                                                     | Year |      |                   |      |

<span id="page-2-0"></span>Fig. 1 | Comparison of three standard deseasoning and detrending methods based on two paradigmatic time series examples showing resilience loss. a,c,e,g, A simple sine curve is used for seasonality. b,d,f,h, A time- and amplitudevarying annual seasonality is used. a,b, Sample synthetic time series mimicking a seasonal vegetation curve (black line), moving towards a state transition (Methods). A version of the model without driving noise is plotted in blue. c,d, Stationary synthetic time series created by subtracting the noiseless model from the noisy model, that is, creating a ‘perfectly’ detrended and deseasoned residual. e,f, Resulting time series after applying standard statistical methods of deseasoning and detrending. Red, rolling mean then harmonic seasonality removal (Methods); black, remove long-term daily means, then fit a simple linear climatological means are sensitive to variable missing data (for example, if only one February during the full time series has data, all other February data will conform to that mean), and STL was not designed to concisely handle data gaps due to its nested local fitting approach.

## The reliability of resilience estimates

A system moving towards a bifurcation-induced transition will slow down critically; that is, the restoring forces that bring the system back to its equilibrium from continuous, small-scale and random disturbances become weaker and vanish at the critical transition point (Methods). This should be reflected by increases in both the AC1 and the variance; a trend in only one of these two parameters is not enough to confidently identify a change in resilience3,21,26.

Based on the theory of CSD and Ornstein–Uhlenbeck processes, both AC1 and variance can be used to infer estimates of restoring rate λ; we will refer to them as λAC1 and λVar in the following. Both estimates should be approximately equal if CSD is applicable and the restoring rate is to be interpreted in terms of resilience12,15,21. At the global scale, this relationship broadly holds; however, different land-cover types show widely varying λVar/λAC1 relationships (Fig. 2),

ramp detrender6 ; purple, remove trend and seasonality via STL29. Grey shading indicates the 2.5 year time spans at the beginning and end for which the rolling mean and STL residuals are unreliable because of edge effects inherent in rolling windows (that is, incomplete data windows in the beginning and end). g,h, Five-year rolling AC1 for each deseasoning/detrending method, showing that all methods correctly find overall increases, consistent with the model system approaching a transition, but with distinct differences in trend stability through time. Dashed lines indicate AC1 values based on residuals with less reliable detrending, that is, the first and last 2.5 years; shaded areas cover one standard deviation from the mean.

indicating that CSD is only appropriate to quantify resilience for certain vegetation types.

The degree to which different land-cover types follow the expected one-to-one relationship between λAC1 and λVar is closely related to biomass—high-biomass regions tend to have lower correlations between λ estimates (Fig. 2e and Extended Data Fig. 1). This pattern holds true for the different MODIS vegetation indices (Extended Data Fig. 2) and across spatial resolutions (Extended Data Fig. 3). Higher spatial resolution data tend to have more gaps overall (Supplementary Figs. 5 and 6); averaging over gappy or noisy data can improve the correlation between λAC1 and λVar, at the cost of reduced spatial resolution and potential mixing of disparate vegetation types within a single spatially aggregated pixel. For the examination of global-scale patterns, we choose 5 km data, which have also been used in recent publications4,6 (Fig. 3). Regional- or local-scale analyses may find sensor-native (250 m and 500 m) data more appropriate in some contexts; these data can be easily produced with our methodology31.

Our results show that CSD-based resilience estimates from MODIS vegetation indices (EVI, NDVI, kNDVI, GPP and LAI) are unreliable in many land covers—and especially in dense vegetation (Fig. 2 and

b d shrubland

|                                     |     | NDVI correlation = 0.218                                              | NDVI correlation |       |   |     |      |     |   | VI corre |    |      | 3 |   |
|-------------------------------------|-----|-----------------------------------------------------------------------|------------------|-------|---|-----|------|-----|---|----------|----|------|---|---|
|                                     |     | 2                                                                     | –2 –3            |       |   |     |      |     |   |          | –3 |      |   | 0 |
| λvar Correlation (λAC1 versus λVar) |     | λAC1                                                                  | λAC1             |       |   |     | λAC1 |     |   |          |    | λAC1 |   |   |
|                                     | .0  |                                                                       |                  |       |   |     |      |     |   |          |    |      |   |   |
|                                     | 0.8 |                                                                       |                  |       |   |     |      |     |   |          |    |      |   |   |
|                                     |     |                                                                       | •                |       |   |     |      |     |   |          |    |      |   |   |
|                                     |     |                                                                       |                  | A * * |   |     |      | • A |   |          |    |      |   |   |
|                                     |     |                                                                       |                  |       | > |     |      |     |   |          |    |      |   |   |
|                                     |     |                                                                       |                  |       |   |     |      | >   |   | • •      |    |      |   |   |
|                                     |     | EVI, n = 1 × 106 NDVI, n = 1 × 106 kNDVI, n = 1 × 106 PP, n = 1 × 106 |                  |       |   | A • |      |     | R | A A      |    |      |   |   |
| AI, n = 1 × 106                     |     |                                                                       |                  |       |   |     |      |     |   |          |    |      |   |   |

<span id="page-3-0"></span>Fig. 2 | Relationship between AC1- and variance-based estimates of the recovery rate λ using NDVI data at MODIS-native resolution (250 m).  $\mathbf { a } - \mathbf { d }$ , Evergreen broadleaf  $( n = 1 0 , 0 0 0 )$  (a), closed shrublands  $( n = 1 0 , 0 0 0 ) ( \mathbf { b } )$ , deciduous broadleaf  $( n = 1 0 , 0 0 0 )$  (c) andgrasslands  $( n = 1 0 , 0 0 0 ) \left ( \mathbf { d } \right )$  behave distinctly differently, with shrublands hewing closest to the expected one-to-one relationship between  $\lambda _ { \text { A c 1 } }$  and  $\lambda _ { \text { V a r } }$  (red dashed line). See Extended Data Fig. 2 for other vegetation indices. e, Pearson’s correlation for n = 100,000 points (n = 10,000 for each natural land-cover type), compared for all MODIS vegetation

Extended Data Figs. 1–3); hence, any inferences based on trends in AC1 or variance in those areas should be interpreted with caution (Fig. 3). Areas where λAC1 and λVar do not agree broadly cluster in the tropics and the high northern latitudes (Fig. 3). Note the particularly low agreement between the two λ estimates for evergreen broadleaf forests (Figs. 2 and 3 and Extended Data Figs. 1–3); hence, especially for tropical rainforests, one should be careful when interpreting CSD indicators as reflecting resilience. For wide regions in the tropics, the theoretical formulae to infer λ from AC1 and variance yield undefined resilience estimates due to taking logarithms of negative values (Methods). It is well known that using NDVI over dense tropical forests is problematic due to NDVI saturation32,33; signal saturation damps variability and thus leads to biased estimates of vegetation dynamics. However, our results show that this problem for tropical forests is present not only for the NDVI but also for kNDVI, EVI and LAI, as well as GPP to a somewhat lesser degree (Extended Data Figs. 1–3

indices at native sensor resolution (EVI/NDVI/kNDVI, 250 m; GPP/LAI, 500 m) (see Extended Data Fig. 3 for a comparison of spatial resolutions). Land covers sorted by average above-ground biomass density (AGB)47. Global percentages (at 5 km resolution) of natural land-cover types on x-axis label. While most natural land-cover types have an overall positive correlation between λAC1 and λVar, some land-cover types follow the expected one-to-one relationship much more closely than others. CSD-based resilience estimation is problematic for land-cover types with lower correlation values.

and Supplementary Fig. 7). While we use biomass here as an explanatory variable for poor resilience estimates, it is likely that other factors such as canopy closure could also explain this relationship; whenever the vegetation indices do a poor job of capturing ecosystem dynamics, resilience estimates will be less reliable.

To ensure that these inferences are robust across deseasoning approaches, we have repeated our analysis using STL (Supplementary Fig. 8). We find that the spatial patterns of λ estimates broadly agree, with the caveat that there are more undefined λ estimates when STL is used. This is due to the poor performance of STL when considering time series with a considerable number of gaps or too high noise levels; in many cases the STL fit results are too sparse to return a usable residual. Our detrending and deseasoning approach, based on rolling means and harmonic fitting, is somewhat more forgiving, but the overall spatial pattern of regions where signals are unreliable is very similar (compare Fig. 3 and Supplementary Fig. 8).

2.0 1.5 1.0 Recovery rate λAC1

2.5 –2.0 1.5 1.0 Recovery rate  $\lambda _ { \mathrm { V a r } }$ 

| 0.5                                                                               | 1.0 |  | 1.5 | 2.0 |
|-----------------------------------------------------------------------------------|-----|--|-----|-----|
| Ratio \$\lambda _ { V _ { \mathrm { a r } } } / \lambda _ { \mathrm { A C I } }\$ |     |  |     |     |

<span id="page-4-0"></span>Fig. 3 | Global patterns of the recovery rate λ. a,b, AC1-based λ (a) and variancebased λ (b) for NDVI at 5 km resolution. Grey areas indicate land-cover types that are removed from our analysis due to human activity or absent vegetation (Methods), magenta areas indicate undefined estimates of the recovery rate, for example, due to negative AC1 values (Methods). c, Ratio of λVar/λAC1, again showing land cover mask (grey) and undefined λ (magenta). Black areas indicate a large deviation (less than half or above a factor of 2) from the expected one-to-one relationship between λAC1 and λVar. Tropical rainforests and high-latitude boreal forest and tundra areas are unlikely to yield reliable estimates of changes in resilience based on MODIS vegetation indices. See Supplementary Fig. 7 for the same analysis using EVI, kNDVI, LAI and GPP, and Supplementary Fig. 8 for data processed with STL.

## Resilience trends

Despite the revealed limitations on resilience estimation at the global scale, there remains a large portion of the Earth’s surface where estimates of resilience and its changes via CSD metrics—based on MODIS vegetation indices—are viable. Further, we have shown that our method of deseasoning and detrending allows us to robustly estimate resilience despite gaps in the time series (Supplementary Figs. 2–4). A changing

number or length of gaps would modify the variance and AC1 through time, potentially biasing any inferred changes in resilience26. However, we do not find a noticeable increase or decrease in the number of gaps over a 5 year window size; trends in the number of data points per window are limited to ~0.1 point per decade (Supplementary Fig. 9). Hence, a changing number of data points should not influence global-scale resilience change estimates.

We infer resilience changes—via both the AC1- and variance-based estimates of the recovery rate λ—using time windows of 5 years that are shifted by 1 year at a time (Methods). We limit this analysis to those areas where λVar and λAC1 do not differ by more than a factor of 2; only where both  $\lambda _ { \mathrm { V a r } }$  and  $\lambda _ { \mathrm { A c i } }$  have the same trend sign do we consider changes in resilience reliable (Fig. 4).

While large parts of the globe fail to produce reliable resilience estimates using any tested vegetation index (NDVI, kNDVI, EVI, GPP, LAI), there remain substantial regions where trends can be considered reliable. Eastern and southern Africa have large areas of reduced resilience across all indices, potentially driven by drying trends and changing human land use34; a multi-index resilience loss is also found in Australia (Extended Data Figs. 4–6). Central Asia shows consistent resilience loss across indices over a large area spanning from the Caspian sea to Mongolia, with the exception of a contiguous region in Kazakhstan showing resilience gains. The Americas show a more complex spatial pattern of resilience gains and losses (Fig. 4).

To take into account the combined information from the different vegetation indices, we compute the number of indices that agree on trend direction (Extended Data Fig. 6). We further confirm these results using STL to deseason the data (Supplementary Fig. 10); the spatial pattern of resilience gains and losses is similar, albeit with fewer inconsistent trends and more undefined trends than when deseasoning using a harmonic fitting approach.

## Discussion

MODIS data are widely used in studies of vegetation resilience4–7,26,35–38. For studying temporal trends in resilience—for example, in the context of the impacts of anthropogenic climate and land use change— the MODIS vegetation indices (EVI, NDVI, kNDVI, GPP, LAI) have the substantial advantage that they are single-sensor products; possible biases in resilience trends caused by the merging of signals from different sensors as, for example, for other NDVI25, vegetation optical depth23 or radar-based24 data sets can hence be ruled out a priori26. However, systematic tests of the suitability of MODIS vegetation indices for resilience estimation are crucial, in particular regarding (1) specific detrending and deseasoning methods, (2) the role of spatial aggregation, (3) differences in baseline values of CSD-based resilience estimates (for example, due to plant physiology—grasses grow faster than trees), as well as in their reliability for specific land-cover types5 , and (4) differences in reliability of resilience estimates for different vegetation indices.

Our synthetic experiment (Fig. 1 and Supplementary Figs. 1–4) indicates that the specific means of detrending and deseasoning vegetation indices into stationary time series can exert strong effects on inferred resilience changes. Our proposed methodology is robust to multiple different seasonality models (Methods) and has the added benefit of working over data with gaps without the need for infilling those gaps which can, in turn, bias CSD indicators. For optical vegetation indices—like those from MODIS—gaps are common; a pre-processing method that does not rely on interpolation or infilling of climatology to handle data gaps hence minimizes potential induced biases in the resulting stationary time series30.

We find—at the global scale—very similar results regarding CSD-based resilience estimators and their trends when using STL instead of the harmonic deseasoning approach (Supplementary Figs. 8 and 10). However, STL is much more sensitive to data with frequent or large gaps or data with high noise levels. In this way it may

16.3% 4% Resilience gain Inconsistent λ 7% Undefined λ Resilience loss λ trend agreement (Kendall’s tau)

<span id="page-5-0"></span>Fig. 4 | Global patterns of resilience change in NDVI data, based on Kendall’s tau trend agreement between λAC1 and λVar. Grey areas indicate land-cover types that are removed from our analysis a priori (Methods), magenta areas indicate undefined λ estimates (Methods), and black areas indicate a high λVar/λAC1 ratio (Fig. 3c) or disagreement in the trends of the two λ estimates. Global patterns are broadly consistent across different vegetation indices, with a tendency towards loss of vegetation resilience globally (see Extended Data Fig. 4 for the same analysis using EVI, kNDVI, LAI and GPP, Extended Data Fig. 5 for the same analysis using linear trends and Supplementary Fig. 10 for data processed with STL).

be considered a more conservative approach; only well-behaved time series with minimal data gaps can be successfully processed with STL. Hence, the resilience trend maps produced using STL provide qualitatively similar outcomes but with fewer inconsistent trends and more undefined trends (Supplementary Fig. 10).

Satellite data are not always analysed at sensor-native resolution; in many cases some degree of spatial aggregation is desirable to reduce noise or ease processing constraints. We find that—in general—spatial aggregation does not strongly distort spatial patterns in the recovery rate (Extended Data Fig. 7). However, high spatial resolution data are more prone to data gaps (Supplementary Figs. 5 and 6) and have lower overall correlations between λAC1 and λVar (Extended Data Fig. 3). This effect is particularly strong in dense vegetation (for example, rainforests) and relatively weaker in open vegetation landscapes (for example, grasslands, shrublands). We posit this is due to a mixing effect—aggregated time series will, all else being equal, be smoother due to the averaging out of independent noise and some data gaps and will hence have more stable residuals. There is thus a trade-off with spatial resolution—high spatial resolution has more uncertain time series but also less mixing of vegetation types. Globally, there is no one ‘ideal’ spatial resolution—the degree of aggregation required for λ estimates to agree varies greatly.

We carefully excluded grid cells from our analysis where MODIS land-cover data indicate human activity, as well as any grid cells where the land-cover type has changed during the study period to ensure that our results, and especially the trends shown in Fig. 4, are not biased by anthropogenic land use change. Nevertheless, it should be noted that it is difficult to categorically exclude the possibility of anthropogenic influences, for example, under dense canopy cover where satellite-based estimates of human activity would be difficult.

Despite the robustness of our recovery rate estimates to both spatial resolution and data gaps, we find that MODIS vegetation indices are not appropriate for resilience estimation in all landscapes. In addition to the fact that vegetation types have different baseline values of CSD-based resilience estimates (AC1, variance or λ) 5 , we have shown here that the reliability of CSD-based resilience estimates inferred from optical satellite vegetation indices varies strongly across land covers, with generally increasing difficulties for denser vegetation types (Fig. 2 and Extended Data Figs. 1–3). In particular, resilience estimates and changes thereof should be treated with caution in tropical rainforests,

where most of the AC1-based recovery rate estimates are undefined (Fig. 3 and Extended Data Fig. 7). These undefined estimates in the tropics are most common for NDVI, for which the susceptibility to saturation in high-biomass regions is well known32,33; surprisingly, however, recent improvements such as the EVI and kNDVI28, and alternative metrics such as LAI, still show large and spatially coherent regions of undefined recovery rates in the tropics. Regions of undefined recovery rate in the densely vegetated tropical regions are smallest— but still considerable—for GPP (Supplementary Fig. 7). High-northern latitude boreal forests also produce undefined recovery rates, albeit primarily due to problems with λVar, rather than λAC1. This effect is likely due to short growing seasons followed by long periods of snow cover, which make λVar estimates unstable (Methods). To confidently predict resilience and trends therein, both λAC1 and λVar should be defined and furthermore should have similar values and trends (Methods).

We find that differences in the reliability of resilience estimates across land-cover types are broadly similar for each of the five MODIS vegetation indices considered here. As noted above, dense tropical forests and high-latitude regions including boreal forests present the greatest difficulties for resilience estimation. The general issues with NDVI saturation in tropical forests have been discussed widely32,33; any saturation will damp the dynamics measured by vegetation indices and hence lead to poor autocorrelation and variance estimates. We confirm that CSD-based resilience estimates perform poorly in high-biomass regions; our results imply that kNDVI and EVI are also impacted by saturation in high-biomass regions. GPP—while far from perfect—performs best in tropical forests and has the additional advantage of higher temporal resolution (8 days) compared to the EVI, NDVI and kNDVI indices (16 days). It should be emphasized that different indices perform better on different land covers; for example, EVI, NDVI and kNDVI outperform LAI and GPP in mixed and deciduous forests, as well as in woody and open savannas (Fig. 2). All five indices broadly perform better in low-biomass, ‘open’ landscapes such as shrub and grasslands than in high-biomass, ‘closed’ environments such as forests (Fig. 2). While further work is needed to fully constrain the reason for this difference, it is likely that optical vegetation indices do a better job of measuring ecosystem dynamics in low-biomass ecosystems.

The fact that CSD-based resilience estimation is particularly problematic in forests is unfortunate as both tropical and boreal forests have been suggested to be especially at risk of large-scale state transitions or even dieback in response to anthropogenic climate and land use change7,37–40. For these two crucial vegetation zones, other satellite vegetation data sets should generally be preferred. Given the issues in NDVI revealed here, we posit that Advanced Very High Resolution Radiometer NDVI data25 would be particularly problematic for inferring resilience changes, as it suffers from both the problems related to NDVI itself and potential biases due to the merging of different sensors26.

Nevertheless, we find that CSD-based resilience estimates are reliable in large parts of the world, especially in mid-latitude temperate and dryland environments with open vegetation cover (Fig. 3), and that there are many regions where trends agree across vegetation indices (Fig. 4 and Extended Data Figs. 4–6). Eastern and southern Africa, Australia and large parts of central Asia show a loss of resilience across all vegetation indices; however, parts of the southern United States and south-east Africa show a gain in resilience. Overall, losses in resilience outweigh gains; this finding is consistent across all MODIS vegetation indices. Based on our robustness checks, we conclude that resilience cannot be estimated reliably in some key regions, for example, in the higher northern latitudes or in the rainforests of the Amazon, Congo and Indonesia. In these regions, other vegetation metrics such as vegetation optical depth, which are less prone to saturation in dense vegetation23, are likely to provide more reliable resilience estimates3 .

Our work shows that global-scale optical vegetation data can be used to measure vegetation resilience in land covers with more open vegetation cover—across spatial resolutions and despite data

gaps—given appropriate data preparation methods. We find that NDVI, EVI and kNDVI perform best for less densely vegetated landscapes such as grasslands. While many high-biomass, densely vegetated regions such as tropical rainforests or boreal forests do not provide robust estimates when using any optical vegetation indices, GPP slightly outperforms the other indices in these regions. In regions where we confirm the reliability of resilience estimates, we infer a tendency towards loss of resilience during the period 2000–2022; there exist spatially coherent regions of both increasing and decreasing vegetation resilience across all continents.

## Methods and data

## Satellite data

We use MODIS EVI and NDVI data (products MOD13Q1 (250 m)41 and MOD13A2 (1 km)42, 2000–2022, 16 day composites), as well as GPP (MOD17A2, 500 m, 2000–2022, 8 day composites43) and LAI (MCD15A3H, 500 m, 2002–2022, 4 day composites44) to examine global vegetation dynamics. All vegetation data sets are available via Google Earth Engine27; we further generate our own 1 km, 5 km, 10 km and 25 km resolution products via spatial averaging. We only use data points flagged as ‘highest quality’ in our analysis. Finally, we also generate the recently introduced kNDVI metric28 for completeness. In contrast to previous publications3,6 , we do not gap-fill our vegetation data.

We use MODIS land-cover data (MCD12Q1, 500 m, 2001–202145) to both mask out non-vegetated areas (for example, urban areas) and to subdivide our results by land-cover type. We further mask out any land covers that have changed (for example, forest to agriculture) during the period 2001–2021 to limit the influence of ecosystem transitions or anthropogenic influence on our results. Land cover data at 250 m resolution uses a nearest-neighbour resampling; 1 km, 5 km, 10 km and 25 km data use the mode of input land covers. To minimize the impact of anthropogenic and changed land cover, we further remove any pixels which have more than 10% of their area masked out (for example, a pixel that is 89% forest and 11% urban or cropland is removed). Python code to reproduce our land-cover masking, data pre-processing and data exports can be found on Zenodo31.

To create Fig. 2, we use a stratified random sample of 100,000 locations covering the 10 relevant natural land-cover types with an equal number of samples (International Geosphere-Biosphere Programme type 145). Sample locations and script used to generate the random samples and export the data can be found on Zenodo31. A secondary sampling scheme based on 100,000 random points distributed evenly between World Wildlife Fund Ecoregions46 yielded similar results and is thus not shown here. Finally, we use a global above-ground biomass density estimate (2010 composite47) to assess how the reliability of the recovery rate λ depends on biomass, averaged by land-cover type (Fig. 2 and Extended Data Figs. 1 and 3).

## Synthetic time series

To estimate resilience using CSD, the time series in question must be approximately stationary, that is, without long-term (nonlinear) trends and seasonality. To provide an initial comparison of deseasoning and detrending methods, we create synthetic time series X(t) for which the ground truth is known by numerically integrating a paradigmatic example of a ‘double-well’ dynamical system that shows bistability for a certain parameter range and bifurcation-induced transitions between the two alternative stable states as the control parameter is varied, namely,

$$d X _ t = ( - X _ t ^ 3 + X _ t - p ) d t + \sigma d W$$

(1)

where Xt denotes the system state at time t, p is the control parameter which is gradually varied from −1 to +1 to produce a bifurcation-induced transition, W denotes a Wiener process that is used as the noise driving the system, and σ is the amplitude of that noise. We simulate these time series over a period of 31 years, using a daily time interval.

We introduce seasonality in a variety of ways to explore its influence on the different deseasoning procedures. In the simplest case (Fig. 1, left column), we use a stable sine curve for seasonality; we also perform a simulation where the seasonal amplitude and timing is randomized year-on-year (Fig. 1a,c,e,g). For further robustness checks, we also include seasonal models with separate time- or amplitude-randomization, additional noise and multiple annual peaks (Supplementary Figs. 11 and 12). Python code to reproduce our synthetic time series can be found on Zenodo31.

## Deseasoning and detrending

A wide body of literature discussing the best way to deseason and detrend time series exists; we do not focus here on an exhaustive inter-comparison of these methods. We tested three common deseasoning and detrending schemes on our synthetic data: (1) a rolling mean detrender followed by removing a third-order harmonic function fit to the data as a deseasoner, (2) removing long-term daily means, followed by a simple linear detrender6,8 and (3) STL3,29. We compare the performance of these methods on synthetic data with a ‘perfect’ deseasoner, which is created by running our synthetic model without the additional white noise, that is, σ = 0 and no added sine curve. Hence, we can create a control data set by perfectly removing the long-term drift and seasonal components, leaving only the stationary residual of interest for the CSD analysis (Fig. 1c,d). We note that other schemes—for example, using a rolling linear fit instead of a rolling mean, or using higher- or lower-order harmonic fits to deseason—perform similarly; to simplify our discussion, we only highlight these three methods. We compare the performance of these schemes by computing the 5 year rolling AC1 over 1,000 simulations and taking the average AC1 at each time point (Fig. 1g,h).

We find that removing long-term daily means and a linear detrender performs poorly across all model simulations (Fig. 1 and Supplementary Figs. 11 and 12); the resultant AC1 time series has several spurious jumps even for simple constant sinusoidal seasonality. STL performs well for simple or randomly varying seasonality; it does, however, tend to produce lower AC1 estimates than expected. We posit this is due to overfitting, where some random noise is incorrectly placed in the seasonality rather than the residual component.

Overall, our results suggest that a rolling-mean detrender followed by a harmonic fit deseasoner performs best when compared to the true underlying detrended and deseasoned data. As we perform a single harmonic fit to each time series, the long-term average seasonality will be removed from the time series. If seasonality changes randomly through time, there will not be a bias in the AC1 calculated over the residual. If the seasonal amplitudes increase monotonically through time, a trace of this may be left in the residual that could affect the CSD-based resilience indicators. In such cases, one would need to decide whether the monotonic changes in seasonality are part of the climatic forcing or of the vegetation response. In the first case, a deseasoning method designed for variable seasonal amplitudes would likely be preferable. In the latter case, the changing response to a constant climate forcing could be indicative of resilience changes and should be kept in the residual; in such cases, deseasoning via harmonic fitting over the entire time span should be preferred. As interpolation or gap-filling can bias CSD-based resilience metrics30, a key advantage of a harmonic deseasoner is that it is substantially less sensitive to data gaps than STL (Fig. 3 and Supplementary Fig. 8).

## Data gaps and spatial resolution

At very fine spatial scales (that is, 250 m), gaps in the different MODIS vegetation indices are very common; it is only when these data are aggregated to much larger spatial scales (we compared 1 km, 5 km, 10 km and 25 km for EVI, NDVI and kNDVI) that quasi-continuous time series are created (Supplementary Figs. 5 and 6). To test the impact of

variable data gaps on our long-term estimates of resilience, we return to our synthetic model (Fig. 1a). We first remove a random sample of data to simulate variable cloud-cover gaps and then remove increasingly long time periods to simulate summer or winter gaps, especially due to snow cover (see Supplementary Fig. 1 for an example time series). We also resample our data to a bi-weekly average; this is commonly done with satellite vegetation data to deal with cloud gaps or other missing data. We then calculate AC1 using a rolling 5 year window over the ~25 years of data.

Overall, the relationship between the AC1 of the gap-free and gappy time series is very close to being one-to-one; this holds true even for long gaps (Supplementary Figs. 1–3). For a higher number of gaps, variability around the one-to-one line increases, implying less certain AC1 estimates; however, the temporal resampling suppresses this variability and hence leads to more certain AC1 estimates (Supplementary Fig. 4).

For empirical vegetation data, we infer that within the reasonable bounds of 250 m and 25 km, our results remain qualitatively similar (Extended Data Fig. 3); however, in particular for the tropics, as expected there are fewer regions with undefined recovery rate estimates for coarser resolution due to higher amounts of spatial aggregation (Extended Data Fig. 7).

## Estimating vegetation resilience

Concerning resilience estimates, the fundamental quantity we are interested in is the recovery rate from perturbations. It can be shown that this is the same as the restoring rate λ of a linearized version of the dynamics around a given equilibrium3,12, which is technically given by an Ornstein–Uhlenbeck process48:

$$d X _ t = \lambda X _ t d t + \sigma d W$$

for deviations Xt from the equilibrium, where λ < 0 for stable dynamics, and increasing (decreasing) recovery rate λ indicates a loss (gain) of resilience; note that λ approaches 0 from below as the bifurcation points of the double-well system above (Fig. 1) are approached—this is the key characteristic of CSD. In order for the theory to be applicable in practice, the above Ornstein–Uhlenbeck process has to be discretized into equal time steps of size Δt (which we set to 1 for simplicity), which yields the characteristic order-one auto-regressive process49:

$$X _ { n + 1 } = a X _ n + \tilde { \sigma } \eta _ n$$

where  $X _ { n }$  denotes the system state at discrete time step  $n$  and  $\eta _ { n }$  is independent normally distributed white noise. Note that based on this equation, the autocorrelation a and σ̃ 2 can be inferred from empirical time series by regressing Xn + 1 onto Xn.

It can be shown that the autocorrelation at lag n is given by3,49

$$\alpha ( n ) = e ^ { \lambda n \Delta t }$$

where e is the exponential function, and thus in particular α(1) = a = eλΔt .

The variance of the discrete driving noise  $\tilde { \sigma } ^ { 2 }$  is given by

σ̃ 2 =− σ2 2λ (1 − e2λΔt ) .

The variance of the full discretized time series can then be shown to be3,15,18

Based on the above, we directly find an estimate of the recovery rate based on the AC1 via

Var[X]= σ̃ 1 − e2λΔt =− σ2 2 2λ (6)

$$\lambda _ { \text { A C I } } = \frac { 1 } { \Delta t } \log ( a ) \quad ( 7 )$$

Similarly, we can infer a second estimate of the recovery rate from the variance, namely,

## λVar = 1 2Δt log (1 − σ̃ Var[X] 2 ) . (8)

Note that, importantly, these two equations for λAC1 and λVar only contain quantities that can be directly inferred from a linear regression of Xn + 1 onto Xn for empirical time series X. It is clear that, if the theoretical conditions underlying the CSD theory hold, the two estimates for the recovery rate should agree. Deviations from a one-to-one relationship can therefore be used as a metric for the suitability of a given time series to be used for CSD-based resilience estimation (Figs. 2 and 3).

The two recovery rate estimates λAC1 and λVar are computed pixel-wise globally over the entire deseasoned/detrended time series for each of our EVI, NDVI, kNDVI, LAI and GPP data sets using the Google Earth Engine platform27 (code repository on Zenodo31). As a logarithm is present in both equations for the recovery rate estimates, λ cannot be inferred for regions where either  $a < 0$  (for AC1) or  $\frac { o } { v - v ^ { 2 } } > 1$  (for variance). For the AC1, these regions are mostly found in the tropics (Fig. 3), where signal saturation and noise reduce the AC1 (for example, Supplementary Fig. 7). In large parts of the high northern latitudes, large values of σ̃ lead to a (2) negative argument of the logarithm and thus undefined estimates of λVar. We posit that this is driven by short growing seasons, which increase σ̃ while reducing Var[X], leading to unconstrained λ estimates.

## Defining trends in resilience

To calculate trends in resilience, we construct overlapping 5 year windows between 2002 and 2020 to ensure that all windows have roughly the same number of data points. We then count the number of data points in each window and estimate both λAC1 and λVar for each pixel that is part of the analysis (excluding, for example, human-affected regions as described above) from the deseasoned and detrended data. We repeat this analysis for the different considered vegetation indi- (3) ces (EVI, NDVI, kNDVI, LAI, GPP) at 5 km spatial resolution. Trends in the resilience indicators are estimated via both Kendall’s tau statistics (Extended Data Fig. 4) and the slope of a simple linear regression (Extended Data Fig. 5). We only compare trend direction, not magnitude, to give a general picture of where resilience change estimates can be considered reliable (Fig. 4). Due to the well-known edge effects of rolling averages (Fig. 1g,h), we also check our trends over only the middle period of our data (2004–2017). We find broadly similar (4) spatial patterns globally, albeit with slight shifts regionally (Supplementary Fig. 13); we also find that the spatial pattern of trends is very similar when data are pre-processed using STL instead of harmonic deseasoning (Supplementary Fig. 10).

Moreover, we test whether the size of gaps in the data sets has (5) changed through time and find that changes in the density of data gaps in each window are negligible. In general, the amount of data has increased by one measurement per decade (that is, 0.5 measurements per window) in most of the world (Supplementary Fig. 9). We thus conclude that changes in data gaps do not have an outsize influence on our estimated resilience trends.

<span id="page-8-21"></span><span id="page-8-20"></span>The satellite data used in this study is publicly available41–45 and can be accessed offline or via Google Earth Engine27. Synthetic data can be reproduced via codes available on Zenodo31. The 100,000 random

<span id="page-8-38"></span><span id="page-8-37"></span><span id="page-8-36"></span><span id="page-8-35"></span><span id="page-8-34"></span><span id="page-8-33"></span><span id="page-8-32"></span><span id="page-8-31"></span><span id="page-8-30"></span><span id="page-8-29"></span><span id="page-8-28"></span><span id="page-8-27"></span><span id="page-8-26"></span><span id="page-8-25"></span><span id="page-8-24"></span><span id="page-8-23"></span><span id="page-8-22"></span><span id="page-8-19"></span><span id="page-8-18"></span><span id="page-8-17"></span><span id="page-8-16"></span><span id="page-8-15"></span><span id="page-8-14"></span><span id="page-8-13"></span><span id="page-8-12"></span><span id="page-8-11"></span><span id="page-8-10"></span><span id="page-8-9"></span><span id="page-8-8"></span><span id="page-8-7"></span><span id="page-8-6"></span><span id="page-8-5"></span><span id="page-8-4"></span><span id="page-8-3"></span><span id="page-8-2"></span><span id="page-8-1"></span><span id="page-8-0"></span>Python scripts to deseason/detrend and export MODIS vegetation data, as well as code to reproduce the synthetic data used in this study, can

Data availability sample locations used in Fig. 2 are also available via Zenodo31. Code availability be found on Zenodo31. References  
1. Masson-Delmotte, V. et al. Contribution of Working Group I to the Sixth Assessment Report of the Intergovernmental Panel on Climate Change (Cambridge Univ. Press, 2021).  
2. Global Assessment Report on Biodiversity and Ecosystem Services of the Intergovernmental Science-Policy Platform on Biodiversity and Ecosystem Services (IPBES, 2019); https://doi.org/10.5281/ zenodo.6417333  
3. Smith, T., Traxl, D. & Boers, N. Empirical evidence for recent global shifts in vegetation resilience. Nat. Clim. Change 12, 477–484 (2022).  
4. Verbesselt, J. et al. Remotely sensed resilience of tropical forests. Nat. Clim. Change 6, 1028–1031 (2016).  
5. Smith, T. & Boers, N. Global vegetation resilience linked to water availability and variability. Nat. Commun. 14, 498 (2023).  
6. Forzieri, G., Dakos, V., McDowell, N. G., Ramdane, A. & Cescatti, A. Emerging signals of declining forest resilience under climate change. Nature 608, 534–539 (2022).  
7. Boulton, C. A., Lenton, T. M. & Boers, N. Pronounced loss of Amazon rainforest resilience since the early 2000s. Nat. Clim. Change 12, 271–278 (2022).  
8. Feng, Y. et al. Reduced resilience of terrestrial ecosystems locally is not reflected on a global scale. Commun. Earth Environ. 2, 88 (2021).  
9. Carpenter, S. R. & Brock, W. A. Rising variance: a leading indicator of ecological transition. Ecol. Lett. 9, 311–318 (2006).  
10. Dakos, V. et al. Slowing down as an early warning signal for abrupt climate change. Proc. Natl Acad. Sci. USA 105, 14308–14312 (2008).  
11. Scheffer, M. et al. Early-warning signals for critical transitions. Nature 461, 53–59 (2009).  
12. Boers, N., Ghil, M. & Stocker, T. F. Theoretical and paleoclimatic evidence for abrupt transitions in the earth system. Environ. Res. Lett. 17, 093006 (2022).  
13. Kéfi, S., Dakos, V., Scheffer, M., Van Nes, E. H. & Rietkerk, M. Early warning signals also precede non-catastrophic transitions. Oikos 122, 641–648 (2013).  
14. Held, H. & Kleinen, T. Detection of climate system bifurcations by degenerate fingerprinting. Geophys. Res. Lett. https://doi.org/ 10.1029/2004GL020972 (2004).  
15. Boers, N. Observation-based early-warning signals for a collapse of the Atlantic Meridional Overturning Circulation. Nat. Clim. Change 11, 680–688 (2021).  
16. Boettner, C. & Boers, N. Critical slowing down in dynamical systems driven by nonstationary correlated noise. Phys. Rev. Res. 4, 013230 (2022).  
17. Boers, N. Early-warning signals for Dansgaard–Oeschger events in a high-resolution ice core record. Nat. Commun. 9, 2556 (2018).  
18. Boers, N. & Rypdal, M. Critical slowing down suggests that the western Greenland ice sheet is close to a tipping point. Proc. Natl Acad. Sci. USA 118, e2024192118 (2021).  
19. Rosier, S. H. R. et al. The tipping points and early warning indicators for Pine Island Glacier, West Antarctica. Cryosphere 15, 1501–1516 (2021).  
20. Michel, S. L. et al. Early warning signal for a tipping point suggested by a millennial Atlantic multidecadal variability reconstruction. Nat. Commun. 13, 5176 (2022).  
21. Ditlevsen, P. D. & Johnsen, S. J. Tipping points: early warning and wishful thinking. Geophys. Res. Lett. https://doi.org/10.1029/ 2010GL044486 (2010).  
22. Dakos, V., Nes, E. H. & Scheffer, M. Flickering as an early warning signal. Theor. Ecol. 6, 309–317 (2013).  
23. Moesinger, L. et al. The global long-term microwave Vegetation Optical Depth Climate Archive (VODCA). Earth Syst. Sci. Data 12, 177–196 (2020).  
24. Tao, S. et al. Increasing and widespread vulnerability of intact tropical rainforests to repeated droughts. Proc. Natl Acad. Sci. 119, e2116626119 (2022).  
25. Pinzon, J. E. & Tucker, C. J. A non-stationary 1981–2012 AVHRR NDVI3g time series. Remote Sens. 6, 6929–6960 (2014).  
26. Smith, T. et al. Reliability of resilience estimation based on multi-instrument time series. Earth Syst. Dyn. 14, 173–183 (2023).  
27. Gorelick, N. et al. Google Earth Engine: planetary-scale geospatial analysis for everyone. Remote Sens. Environ. 202, 18–27 (2017).  
28. Camps-Valls, G. et al. A unified vegetation index for quantifying the terrestrial biosphere. Sci. Adv. 7, eabc7447 (2021).  
29. Cleveland, R. B., Cleveland, W. S., McRae, J. E. & Terpenning, I. STL: a seasonal-trend decomposition procedure based on LOESS.  
J. Off. Stat. 6, 3–73 (1990).  
30. Ben-Yami, M., Skiba, V., Bathiany, S. & Boers, N. Uncertainties in critical slowing down indicators of observation-based fingerprints of the Atlantic Overturning Circulation. Preprint at https://arxiv. org/abs/2303.06448 (2023).  
31. Smith, T. & Boers, N. Reliability of vegetation resilience estimates depends on biomass density. Zenodo https://doi.org/10.5281/ zenodo.7550255 (2023).  
32. Huete, A., Liu, H. & van Leeuwen, W. In IGARSS’97. 1997 IEEE International Geoscience and Remote Sensing Symposium Proceedings. Remote Sensing—A Scientific Vision for Sustainable Development vol. 4, 1966–1968 (1997); https://ieeexplore.ieee. org/document/609169  
33. Huete, A. et al. Overview of the radiometric and biophysical performance of the MODIS vegetation indices. Remote Sens. Environ. 83, 195–213 (2002).  
34. Pricope, N. G., Husak, G., Lopez-Carr, D., Funk, C. & Michaelsen, J. The climate–population nexus in the East African Horn: emerging degradation trends in rangeland and pastoral livelihood zones. Glob. Environ. Change 23, 1525–1541 (2013).  
35. Hirota, M., Holmgren, M., Van Nes, E. H. & Scheffer, M. Global resilience of tropical forest and savanna to critical transitions. Science 334, 232–235 (2011).  
36. Scheffer, M., Hirota, M., Holmgren, M., Van Nes, E. H. & Chapin III, F. S. Thresholds for boreal biome transitions. Proc. Natl Acad. Sci. USA 109, 21384–21389 (2012).  
37. Abis, B. & Brovkin, V. Environmental conditions for alternative tree-cover states in high latitudes. Biogeosciences 14, 511–527 (2017).  
38. Ciemer, C. et al. Higher resilience to climatic disturbances in tropical vegetation exposed to more variable rainfall. Nat. Geosci. 12, 174–179 (2019).  
39. Lasslop, G., Brovkin, V., Reick, C. H., Bathiany, S. & Kloster, S. Multiple stable states of tree cover in a global land surface model due to a fire–vegetation feedback. Geophys. Res. Lett. 43, 6324–6331 (2016).  
40. Boers, N., Goswami, B. & Ghil, M. A complete representation of uncertainties in layer-counted paleoclimatic archives. Clim. Past 13, 1169–1190 (2017).  
41. Didan, K. MODIS/Terra Vegetation Indices 16-Day L3 Global 250m Sin Grid V061 (data set) (2021) (NASA EOSDIS Land Processes DAAC, accessed January 2023); https://doi.org/10.5067/MODIS/ MOD13Q1.061

42. Didan, K. MODIS/Terra Vegetation Indices 16-Day L3 Global 1km Sin Grid V061 (data set) (2021) (NASA EOSDIS Land Processes DAAC, accessed January 2023); https://doi.org/10.5067/MODIS/ MOD13A2.061  
43. Running, S., Mu, Q. & Zhao, M. Mod17a2h MODIS/Terra Gross Primary Productivity 8-Day L4 Global 500m Sin Grid V006 (data set) (2015) (NASA EOSDIS Land Processes DAAC, accessed January 2023); https://doi.org/10.5067/MODIS/MOD17A2H.006  
44. Myneni, R., Knyazikhin, Y. & Park, T. MODIS/Terra+Aqua Leaf Area Index/fpar 4-Day L4 Global 500m Sin Grid V061 (data set) (2021). (NASA EOSDIS Land Processes DAAC, accessed January 2023); https://doi.org/10.5067/MODIS/MCD15A3H.061  
45. Friedl, M. & Sulla-Menashe, D. MODIS/Terra+Aqua Land Cover Type Yearly L3 Global 500m Sin Grid V061 (data set) (2022) (NASA EOSDIS Land Processes DAAC, accessed January 2023); https://doi.org/10.5067/MODIS/MCD12Q1.061  
46. Olson, D. M. et al. Terrestrial ecoregions of the world: a new map of life on Earth: a new global map of terrestrial ecoregions provides an innovative tool for conserving biodiversity. BioScience 51, 933–938 (2001).  
47. Spawn, S. A., Sullivan, C. C., Lark, T. J. & Gibbs, H. K. Harmonized global maps of above and belowground biomass carbon density in the year 2010. Sci. Data 7, 112 (2020).  
48. Gardiner, C. Stochastic Methods: A Handbook for the Natural and Social Sciences. Springer Series in Synergetics (Springer, 2009).  
49. Djikstra, H. Nonlinear Climate Dynamics (Cambridge Univ. Press, 2013).

<span id="page-9-7"></span><span id="page-9-6"></span><span id="page-9-5"></span><span id="page-9-4"></span><span id="page-9-3"></span><span id="page-9-2"></span><span id="page-9-0"></span>

## Acknowledgements

The State of Brandenburg (Germany) through the Ministry of Science and Education and the NEXUS project supported T.S. for part of this study. T.S also acknowledges support from the BMBF ORYCS project, the DFG STRIVE project (SM 710/2-1), and the Universität Potsdam Remote Sensing Computational Cluster. N.B. acknowledges funding from the Volkswagen Stiftung, the European Union’s Horizon 2020 research and innovation programme under grant agreement number 820970 and under the Marie Sklodowska-Curie grant agreement number 956170, as well as from the Federal Ministry of Education and Research under grant number 01LS2001A. This is TiPES contribution #244.

## Author contributions

T.S. and N.B. conceived and designed the study and interpreted the results. T.S. processed the data and performed the numerical analysis. T.S. and N.B. wrote the paper.

<span id="page-9-1"></span>

## Funding

## Competing interests

## Additional information

Open access funding provided by Universität Potsdam. The authors declare no competing interests. Extended data is available for this paper at https://doi.org/10.1038/s41559-023-02194-7. Supplementary information The online version contains supplementary material available at https://doi.org/10.1038/s41559-023-02194-7. Correspondence and requests for materials should be addressed to Taylor Smith. Peer review information Nature Ecology & Evolution thanks Pierre Couteron, Alistair Seddon and the other, anonymous, reviewer(s) for their contribution to the peer review of this work. Peer reviewer reports are available.

Reprints and permissions information is available at www.nature.com/reprints.

Publisher’s note Springer Nature remains neutral with regard to jurisdictional claims in published maps and institutional affiliations.

Open Access This article is licensed under a Creative Commons Attribution 4.0 International License, which permits use, sharing, adaptation, distribution and reproduction in any medium or format, as long as you give appropriate credit to the original author(s) and the source, provide a link to the Creative Commons licence, and indicate if changes were made. The images or other third party material in this article are included in the article’s Creative Commons licence, unless indicated otherwise in a credit line to the material. If material is not included in the article’s Creative Commons licence and your intended use is not permitted by statutory regulation or exceeds the permitted use, you will need to obtain permission directly from the copyright holder. To view a copy of this licence, visit http://creativecommons. org/licenses/by/4.0/.

© The Author(s) 2023, corrected publication 2024

1.0 0.9 8 0.8

0.7

30.6

O \*

0.4 > 2 • > 0.3 0.2 • EVI, n=1e6 • NDVI, n=1e6 • kNDVI, n=1e6 \* GPP,n=1e6 ► LAI, n=1e6 0 200 400 600 800 Mean Biomass Averaged per Land Cover Type (Mg C/ha) \* 1000

Extended Data Fig. 1 | Comparison between biomass and λVar/λAC1 correlation coefficients. The floating x-scale emphasizes the strongly linear relationship between correlation and biomass across all indices; n=100,000 for each index, n=10,000 per land cover type.

|     | rgr en (broadleaf)     |               | (B) | Closed Shrublands        |             |         |         | s (broadle              |        |                    |                  | ds                    |
|-----|------------------------|---------------|-----|--------------------------|-------------|---------|---------|-------------------------|--------|--------------------|------------------|-----------------------|
|     |                        | 0 40          |     |                          | 200 150     |         |         |                         |        |                    |                  |                       |
|     |                        | 30 20         |     |                          | 100         |         |         |                         |        |                    |                  |                       |
|     | VI Correlation: 0.284  | 10            |     | EVI Correlation: 0.916   | 50          |         |         | EVI Correlation: 0.501  |        |                    |                  | VI Correlation: 0,739 |
|     | Evergreen (broadleaf)  | 50            | (F) | Closed Shrublands        | 700 600     |         | 800 (G) | Deciduous (broadleaf)   | 140    | Grasslands 160 (H) |                  |                       |
|     |                        |               |     |                          | 500         |         |         |                         | 100    |                    |                  |                       |
|     |                        |               |     |                          | 400         |         |         |                         |        |                    |                  |                       |
|     |                        |               |     |                          | 300         |         |         |                         | 0      |                    |                  |                       |
|     |                        |               |     |                          | 200         |         |         |                         |        |                    |                  |                       |
|     | : 0.202                | 10            |     | kNDVI Correlation: 0.891 | 100         |         |         | DVI C                   |        |                    |                  |                       |
| (1) | Evergreen (broadleaf)  | (d) 20.0 17.5 |     | Closed Shrublands b.     | 225 200 175 |         |         | Deciduous (broadleaf) K | (L) 70 |                    | Grasslands       |                       |
|     |                        | 15.0          |     |                          | 150         |         |         |                         |        |                    |                  |                       |
|     |                        | 12.5          |     |                          | 125         |         |         |                         |        |                    |                  |                       |
|     |                        | 10.0          |     |                          | 100 75      |         |         |                         |        |                    |                  |                       |
|     |                        |               |     |                          |             |         |         |                         | 30     |                    |                  |                       |
|     | LAI Correlation: 0.107 | 7.5 -5.0      |     | LAI Correlation: 0.888   | 50 25       |         |         | LAI Correlation: 0.357  |        |                    |                  | Correlat n: 0.725     |
| (M) | Evergreen (broadleaf)  | 35 30         | (N) | Closed Shrublands        | 300         | 350 (0) |         | Deciduous (broadleaf)   |        |                    | Grasslands 6 (P) |                       |

AAC1 AAC1 AACI Extended Data Fig. 2 | Comparison of λVar/λAC1 correlation by land cover type. Each row covers one vegetation index (n=10,000 per land cover type), from top to bottom: EVI (A,B,C,D), kNDVI (E,F,G,H), LAI (I,J,K,L), GPP (M,N,O,P). Correlation coefficients listed on charts, with red 1:1 line shown for reference. Minimum 3 points per bin.

| 0.0     | • • 250m, n=1e6 • 1k, n=1e6 • 5k, n=1e6 • 10k, n=1e6 • 25k, n=1e6 | NDVI • 8 •  |           |             | • • • |     |       |   |
|---------|-------------------------------------------------------------------|-------------|-----------|-------------|-------|-----|-------|---|
|         | (E B • •                                                          | EVI         |           |             |       |     |       |   |
| • 0.6   |                                                                   |             |           | • • • 2 • • |       |     |       |   |
| 0.0     | • 250m, n=1e6 • 1k, n=1e6 • 5k, n=1e6 • - 10k, n=1e6 • 25k, n=1e6 |             |           |             |       |     |       |   |
| 0.6     | ( 8                                                               | kNDVI •     |           |             |       |     |       |   |
|         |                                                                   |             |           |             | • • • |     |       |   |
| 0.0     | • 250m, n=1e6 • 1k, n=1e6 O 5k, n=1e6 • 10k, n=1e6 • 25k, n=1e6   |             |           |             |       |     |       |   |
|         | (D) • • • • •                                                     |             | LAI       |             |       |     |       |   |
| 0.6     |                                                                   | • • • • •   | •         | • • • •     |       | • • |       |   |
| 0.0     | • 500m, n=1e6 • 1k, n=1e6 • 5k, n=1e6                             | •           | • •       |             | •     |     | 2     | • |
|         | (E)                                                               |             | GPP       | • •         |       |     |       |   |
| 0.8 0.6 | •                                                                 | • • • • • • |           |             |       | •   |       |   |
|         |                                                                   |             | • • • • • |             |       |     | • • • |   |
| 0.2 0.0 | • 500m, n=1e6 1k, n=1e6 5k, n=1e6                                 |             |           |             |       |     |       |   |

Extended Data Fig. 3 | Comparison of λVar/λAC1 correlation by spatial aggregation. Each row covers one vegetation index (n=100,000, n=10,000 per land cover type). (A) NDVI, (B) EVI, (C) kNDVI, (D) LAI, (E) GPP. Land cover types sorted by above-ground biomass (AGB). 10 km and 25 km data not included for LAI/GPP due to processing constraints.

## NDVI

16.3% Resil. Gain 28.4% Inconsis. λ Undefined λ Resil. Loss λ Trend Agreement (Kendall-Tau)

kNDVI 19.2% Resil. Gain 26.8% Inconsis. λ Undefined λ Resil. Loss

λ Trend Agreement (Kendall-Tau)

## GPP

Resil. Gain

3

Inconsis. λ Undefined λ Resil. Loss

## (B)

## EVI

21% Resil. Gain 28.5% Inconsis. λ

Undefined λ λ Trend Agreement (Kendall-Tau) Resil. Loss

LAI

19.1% Resil. Gain 34.4% Inconsis. λ Undefined λ .4% Resil. Loss λ Trend Agreement (Kendall-Tau)

λ Trend Agreement (Kendall-Tau)

Extended Data Fig. 4 | Global Kendall-Tau trends in resilience across all vegetation indices at 5 km resolution. (A) NDVI, (B) EVI, (C) kNDVI, (D) LAI, (E), GPP. Grey areas masked for land cover (see Methods). Areas of agreement

between variance- and AC1-based λ marked as resilience gain or loss, others as inconsistent (high λVar/λAC1 ratio or trend disagreement, black) or undefined λ (magenta).

## (B)

## NDVI

16.4% Resil. Gain 28.2% Inconsis. λ Undefined λ Resil. Loss λ Trend Agreement (Linear)

EVI

21.2% Resil. Gain 27.9% Undefined λ λ Trend Agreement (Linear) Inconsis. λ

Resil. Loss

kNDVI 19.4% Resil. Gain 26.2% Inconsis. λ λ Trend Agreement (Linear) Undefined λ Resil. Loss

## LAI

19.3% Resil. Gain 33.8% Inconsis. λ λ Trend Agreement (Linear) Undefined λ

Resil. Loss

## GPP

23.1

Resil. Gain

Inconsis. λ Undefined λ Resil. Loss

λ Trend Agreement (Linear)

Extended Data Fig. 5 | Global linear trends in resilience across all vegetation indices at 5 km resolution. (A) NDVI, (B) EVI, (C) kNDVI, (D) LAI, (E), GPP. Grey areas masked for land cover (see Methods). Areas of agreement between variance- and AC1-based λ marked as resilience gain or loss, others as inconsistent (high λVar/λAC1 ratio or trend disagreement, black) or undefined λ (magenta).

C) 3 Nr. Inst. Pos. Trends (Kendall-Tau) Nr. Inst. Neg. Trends (Kendall-Tau)

Nr. Inst. Pos. Tre s ( n ar) Nr. Inst. Neg. Trends (Linear)

Extended Data Fig. 6 | Number of instruments agreeing on the direction of resilience trend (positive/negative). (A,B) Kendall’s tau statistics and (C,D) linear trends. Grey areas masked out due to anthropogenic or vegetation-free land cover.

## (B)

## NDVI 1k

| -2.5               | -2.0 | -1.5 -1.0 | -0.5 | 0.0 |
|--------------------|------|-----------|------|-----|
| Recovery Rate haci |      |           |      |     |

## (C)

## NDVI 5k

| -2.5              | -2.0 | -1.5 -1.0 | -0.5 | 0.0 |
|-------------------|------|-----------|------|-----|
| Recovery Rate aci |      |           |      |     |
| (D)               |      |           |      |     |

NDVI 10k

-2.5 -2.0 -1.5 -1.0 Recovery Rate Ac -0.5 0.0

NDVI 25k

| 2.5              | -2.0 | -1.5 | -1.0 | -0.5 | 0.0 |
|------------------|------|------|------|------|-----|
| Recovery Rate Ac |      |      |      |      |     |

Extended Data Fig. 7 | Long-term NDVI-based λAC1 over the Amazon showing the results of spatial aggregation on data gaps. (A) 1 km, (B) 5 km, (C) 10 km, (D) 25 km data. Grey areas masked for land-cover (see Methods), magenta areas show undefined λ estimates.

## nature portfolio

Last updated by author(s): Jul 26, 2023

## Reporting Summary

Nature Portfolio wishes to improve the reproducibility of the work that we publish. This form provides structure for consistency and transparency in reporting. For further information on Nature Portfolio policies, see our Editorial Policies and the Editorial Policy Checklist.

## Statistics

For all statistical analyses, confirm that the following items are present in the figure legend, table legend, main text, or Methods section.

nature portfolio | reporting summary April 2023

n/a Confirmed

□ The exact sample size (n) for each experimental group/condition, given as a discrete number and unit of measurement

A statement on whether measurements were taken from distinct samples or whether the same sample was measured repeatedly

Onlcommon tests should be described solelbnamedescribe more comlex techniues in the Methods section

A description of all covariates tested

A description of any assumptions or corrections, such as tests of normality and adjustment for multiple comparisons

A full description of the statistical parameters including central tendency (e.g. means) or other basic estimates (e.g. regression coefficient) AND variation (e.g. standard deviation) or associated estimates of uncertainty (e.g. confidence intervals)

X For null hypothesis testing, the test statistic (e.g. F, t, r) with confidence intervals, effect sizes, degrees of freedom and P value noted Give P values as exact values whenever suitable.

For Bayesian analysis, information on the choice of priors and Markov chain Monte Carlo settings

For hierarchical and complex designs, identification of the appropriate level for tests and full reporting of outcomes

Estimates of effect sizes (e.g. Cohen's d, Pearson's r), indicating how they were calculated

Our web collection on statistics for biologists contains articles on many of the points above

## Software and code

Policy information about availability of computer code

Data collection Data assimilation and processing was done using Python [v. 3.9.13] and Google Earth Engine, based on publicly available data.

Data analysis Data analysis was performed using the Python [v. 3.9.13] language. Analysis codes can be found on Zenodo: 10.5281/zenodo.7550255 For manuscripts utilizing custom algorithms or software that are central to the research but not yet described in published literature, software must be made available to editors and reviewers. We strongly encourage code deposition in a community repository (e.g. GitHub). See the Nature Portfolio guidelines for submitting code & software for further information.

## Data

Policy information about availability of data

All manuscripts must include a data availability statement. This statement should provide the following information, where applicable:

- Accession codes, unique identifiers, or web links for publicly available datasets  
- A description of any restrictions on data availability  
- For clinical datasets or third party data, please ensure that the statement adheres to our policy

We use MODIS EVI and NDVI data (products MOD13Q1 and MOD13A2), as well as GPP (MOD17A2) and LAI (MCD15A3H). We further use land-cover data from MODIS (MCD12Q1). The raw data used in this study are all available via Google Earth Engine. Codes to process these data are provided on Zenodo: 10.5281/ zenodo.7550255.

## Research involving human participants, their data, or biological material

Policy information about studies with human participants or human data. See also policy information about sex, gender (identity/presentation), and sexual orientation and race, ethnicity and racism.

| Reporting on sex and gender                                        | N/A |
|--------------------------------------------------------------------|-----|
| Reporting on race, ethnicity, or other socially relevant groupings | N/A |
| Population characteristics                                         | N/A |
| Recruitment                                                        | N/A |
| Ethics oversight                                                   | N/A |

Note that full information on the approval of the study protocol must also be provided in the manuscript.

## Field-specific reporting

Please select the one below that is the best fit for your research. If you are not sure, read the appropriate sections before making your selection.

| Life sciences                                                                                                  | Behavioural & social sciences | Ecological, evolutionary & environmental sciences |
|----------------------------------------------------------------------------------------------------------------|-------------------------------|---------------------------------------------------|
| For a reference copy of the document with all sections, see nature.com/documents/nr-reporting-summary-flat.pdf |                               |                                                   |

nature portfolio | reporting summary April 2023

## Ecological, evolutionary & environmental sciences study design

| All studies must disclose on these points even when the disclosure is negative. |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
|---------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Study description                                                               | In this study, we systematically compare the methods and data used in several recent publications for estimating vegetation resilience at the global scale. We first examine methodological techniques, before applying a chosen optimal method to several different vegetation data sets. We finally use only those regions with reliable resilience estimates to examine changes in vegetation dynamics through time.                                                                                                                                                                                                                                                                |
| Research sample                                                                 | We sampled all vegetated areas which had not been significantly influence by humans (e.g., farms, urban areas) and had not changed land-cover types (e.g., from Forest to Savanna) over the study period. We excluded human-influenced areas to study only natural changes in ecosystems (i.e. those not caused by e.g. agriculture). This analysis was global, and relied on multiple satellite data sets, all of which are publicly available (MOD13Q1, MOD13A2, MOD17A2, MCD15A3H, MCD12Q1). In a second step, we further sample 100,000 random locations for more in-depth analysis in order to compare different land cover types. These sample locations are availabe on Zenodo. |
| Sampling strategy                                                               | We have two samples. The first is all vegetated areas without human influence. The second is 100,000 samples, chosen by a stratified random sample to ensure an equal number of samples per land cover type (n=10,000 for each of 10 natural land cover types). Code to generate and duplicate our sampling approach is available on Zenodo.                                                                                                                                                                                                                                                                                                                                           |
| Data collection                                                                 | Data was collected by NASA (MODIS data) and was accessed via Google Earth Engine. We did not perform any further data collection.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Timing and spatial scale                                                        | We used available MODIS data from Oct 2000 to Oct 2022 to cover complete years. We used both native-resolution data (down to 250 m), as well as resampling our data spatially (1, 5, 10, 25 km) to mimic the data resolutions used in previous research and examine the role of spatial aggregation in resilience estimation.                                                                                                                                                                                                                                                                                                                                                          |
| Data exclusions                                                                 | Data was excluded if there was significant human land cover, as we could no longer look for relationships in natural vegetation in this case. E.g., farms do not follow a natural annual water cycle, but rather respond to human-induced watering changes.                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Reproducibility                                                                 | All codes needed to reproduce our results are available in Zenodo. All data is open source.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Randomization                                                                   | Data was divided primarily by land-cover type. This is a necessity when comparing vegetation with different basic functions -- the inherent speed of plant growth varies from place to place and by ecosystem. We used a random sample from each land cover type to ensure that all land cover types are sampled equally, despite covering different amounts of the Earth.                                                                                                                                                                                                                                                                                                             |
| Blinding                                                                        | Blinding was not relevant to our study.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Did the study involve                                                           | field work? Yes No                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

## Reporting for specific materials, systems and methods

We require information from authors about some types of materials, experimental systems and methods used in many studies. Here, indicate whether each material, system or method listed is relevant to your study. If you are not sure if a list item applies to your research, read the appropriate section before selecting a response.

Materials & experimental systems n/a Involved in the study Antibodies Eukaryotic cell lines Palaeontology and archaeology Animals and other organisms Clinical data Dual use research of concern Methods n/a Involved in the study ChIP-seq Flow cytometry MRI-based neuroimaging

Plants

nature portfolio | reporting summary April 2023
