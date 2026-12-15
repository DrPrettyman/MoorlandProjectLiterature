---
key: williamson2026sustenv
title: "Monitoring, reporting and verification of peatland water table and greenhouse gas balance using Sentinel 1 radar"
doi: 10.1080/27658511.2026.2735759
original_file: "10.1080_27658511.2026.2735759.pdf"
extracted_with: "marker-pdf, version 2.2.1 (--mode fast), 8s"
extracted: 2026-12-15
---
An international journal of environmental health and sustainability

SUSTAINABL ENVIRONMEN

ISSN: 2765-8511 (Online) Journal homepage: www.tandfonline.com/journals/oaes21

## Monitoring, reporting and verification of peatland water table and greenhouse gas balance using Sentinel 1 radar

Jennifer Williamson, Aneurin O’Neil , Alice Fitch , Jake White & Christopher D. Evans

To cite this article: Jennifer Williamson, Aneurin O’Neil , Alice Fitch , Jake White & Christopher D. Evans (2026) Monitoring, reporting and verification of peatland water table and greenhouse gas balance using Sentinel 1 radar, Sustainable Environment, 12:1, 2735759, DOI: 10.1080/27658511.2026.2735759

To link to this article: https://doi.org/10.1080/27658511.2026.2735759

8

© 2026 UK Centre for Ecology & Hydrology.

Published online: 15 Oct 2026.

Submit your article to this journal

Article views: 244

View related articles

<span id="page-1-0"></span>

## ENVIRONMENTAL POLICY AND PRACTICE | RESEARCH ARTICLE

O OPEN ACCESS R chektorundates

## Monitoring, reporting and verification of peatland water table and greenhouse gas balance using Sentinel 1 radar

Jennifer Williamsona , Aneurin O’Neilb , Alice Fitcha , Jake Whitec and Christopher D. Evansa aUK Centre for Ecology & Hydrology, Bangor, UK; bUK Centre for Ecology & Hydrology, Lancaster, UK; cCyfoeth Naturiol Cymru/Natural Resources Wales, Tregaron, Ceredigion, UK

ABSTRACT Recognition of the global significance of peatland GHG emissions has led to growing investment in peatland restoration. However, a lack of robust, affordable measurement, reporting and verification (MRV) methods for reporting outcomes at scale acts as a barrier to wider investment. Here, we demonstrate a novel MRV solution based on Sentinel 1 radar backscatter data, which provides a detailed estimate of water table depth. The approach correctly identifies areas of periodic inundation and estimates the water table depth within the 0–20 cm range across a 400-ha raised bog complex. Combining satellite-derived water table predictions with published relationships between water table and CO2 , and CH4 fluxes showed modelled uptake of 2.9–3.2 t CO2 ha−1 yr−1 compared to measured uptake of 1.8–3.5 t CO2 ha−1 yr−1 . With further development, such an approach has the potential to facilitate a more detailed approach to restoration, MRV and GHG emissions reporting.

ARTICLE HISTORY Received 16 April 2026 Accepted 15 September 2026 KEYWORDS Remote sensing; net zero; peatlands; water table; GHG; synthetic aperture radar

## Introduction

Peatlands are among the largest carbon stores and strongest long-term carbon sinks in the terrestrial biosphere, but human activity meansthat many are now carbon and greenhouse gas(GHG)sources(e.g. Joosten et al., 2016). This is primarily the result of accelerated aerobic decomposition following drainage, and water table depth istherefore a strong predictor of whether a peatland is a carbon source orsink (Evans et al., 2021). The importance of peatlands for carbon storage and sequestration has led to increasing funding available for restoration in the hope ofsafeguarding existing carbon stockswithin the peat(e.g. NPAP, 2025) and initiating further carbon sequestration as natural peat-forming vegetation recolonises, thus contributing to the longterm attainment of net-zero greenhouse gas (GHG) emissions. To date, restoration effectiveness in the UK has been primarily reported through the completion ofrestoration actions(for example, the length of ditches blocked, orthe area ofscrub vegetation removed), with comparatively little long-term monitoring of changes in conditions,such as vegetation cover andwatertable depth, or direct monitoring of GHG fluxes(e.g. NPAP, 2025). The Intergovernmental Panel on Climate Change’s (IPCC) Tier 1 emissions reporting methodology for peatlands, set out in the 2013 Wetlands Supplement (Hiraishi et al., 2014), applies a relatively simple, categorical approach based on broad land-use classes.While appropriate for baseline nationalreporting,these categorical approaches cannot capture emission changes associated with management interventions within categories, such as reducing drainage depths in agricultural peatlands or restoring the hydrological function of degraded semi-natural areas. This limits the utility of the approach at smaller scales, such as for individual ecological restoration projects or carbon offsetting schemes. Part of the reason for this is the relative lack of low-cost, spatially comprehensive data that can be used to regularly record peatland condition variables at temporalscales of interest forrestoration. Reliable, low-cost measurement,reporting, and verification (MRV) solutions that can operate at scale are required to quantify projected carbon benefits following restoration and thus drive investment (West et al., 2023).

<span id="page-2-0"></span>While thewatertable depth (WTD)relationshipwith peatland carbon and GHG balance iswell established (e.g. Couwenberg et al., 2011; Evans et al., 2021),reliable and low-cost MRV solutions have not been resolved at a regional to national scale. Directly measuring carbon stock changes in peatlands is effectively impossible, because of the size and intrinsic heterogeneity of existing peat carbon pools (Hiraishi et al., 2014), and direct measurement of GHG fluxes between the land and the atmosphere is limited to relatively few locations due to cost and accessibility. As a result, most MRV methods use the categorical approach developed by the IPCC (Hiraishi et al., 2014), which is based on indirect proxies for peat conditions, such as land-use and land use change, the vegetation community within semi-natural peat areas, and other condition metrics such as bare peat extent. These categorical approaches form the basis for the UK Peatland Code (IUCN Peatland Programme, 2022) and for similar schemes applied in other countries, such as the greenhouse gas emission site types (GEST) approach in Germany (Couwenberg et al., 2011). No large-scale approach has been developed to date that uses direct or indirect measurements of water table depth as a predictor of emissions.

One area of research that makes large-scale, long-term MRV of peatland restoration possible is satellitebased remote sensing. The increasing deployment of high-resolution spectral, hyperspectral and synthetic aperture radar(SAR)satellites, and platformsthat allowrapid extraction and analysis of large volumes of data covering areas of interest, means that large-scale remote sensing of peatland restoration is now achievable. Optical remote sensing data have been used to classify peatland vegetation (e.g. Ball et al., 2023; Williamson and Morton, 2018) and to infer water table depth, for example, using the normalized difference water index (NDWI) metric (Kalacska et al., 2018) or the Optical Trapezoid Model (OPTRAM) (e.g. Burdun et al., 2023). The use of optical data is typically limited by high levels of cloud cover over most peatlands, as well as issues such as phenological variations in the optical properties of vegetation and seasonally varying light levels and angles.

Unlike optical data, satellite synthetic aperture radar (SAR) is less affected by cloud cover, although corrections may be needed in the event of heavy precipitation at the time of image acquisition (Carrasco et al., 2019). Increasing numbers of studies have demonstrated a relationship between Sentinel-1 SAR backscatter data and soil wetness (e.g. Hrysiewicz et al., 2023), and several global SAR-based soil moisture products exist (e.g. Beale et al., 2021; Das et al., 2019) and have been used to infer peat wetness (e.g. FAO, 2021). However, these products tend to saturate at high moisture levels characteristic of natural or even modified peatlands, limiting their utility for this purpose. SAR-based approaches specifically for estimating peatland WTD have been developed for a range of management contexts, including near-natural and restored blanket bogs (Lees et al. 2021; Toca et al., 2023), lowland raised bogs (Reddin et al., 2025), and lowland grazing meadows and pastures (Asmuss et al. 2019). Other studies report stronger WTD–signal relationships using optical data (Räsänen et al. 2022) or optical and radar datasets (Isoaho et al., 2024; Reddin et al., 2025).

In thisstudy,we describe a simple, empirically based approach to site-scale WTD monitoring in peatlands, based on a single satellite data source (Sentinel 1 SAR) and readily available ground-data metrics, following the approach outlined in Williamson et al. (2025). We demonstrate the effectiveness of the approach based on detailed spatial and temporal WTD data from a large, heterogenous and historically modified raised bog complex that is now under restoration management. We combine the approach with empirical functions linkingWTD with GHG emissionsto produce detailed maps and an overall annual balance of GHG emissions for the study area.

## Methods

## Site characteristics

Cors Caron National Nature Reserve (52° 15’ 12” N, 3° 55’ 59” W) is the largest remaining raised bog complex in Wales, UK, with approximately 400 ha of raised bog within the wider 800 ha reserve. The site consists of three peat domes (hereafter called the west bog (236 ha), north-east bog (71 ha), and south-east bog (102 ha)) that are each hydrologically isolated from each other, with the River Teifi separating the west bog from the two eastern bog domes (Figure 1). The peat depths at the site reach up to 10 m in the center of the bog domes (Godwin & Mitchell, 1938). Although the three bog domes at Cors Caron have retained their semi-natural bog vegetation, human activities, including historic domestic peat cutting, have modified large parts of the site, removing most of the margins of each dome (nutrient-rich ‘lagg’ fen), and encroaching onto the bog

N

S • Dipwell locations

<span id="page-3-0"></span>C15 concez cen cc Ccs Co 0013 CC14

NE-T3

## Kilometers

Figure 1. Cors Caron and the dipwell locations acrossthe site. Bund lines, installed as part of the restorationwork, are visible on the aerial imagery, as well as deeper pools at the edge of the SE bog dome in the former peat-cutting area.

<span id="page-4-0"></span>domes in some areas. Much of the area has been affected by drainage and grazing. These pressures have resulted in large areas ofthe site becoming dominated by Molinia caeruleawith encroachment ofscrub species such as Betula pendula (Lindsay & Reed, 2024).

Since 2018, an EU LIFE-funded restoration project has aimed to return the sites to a condition enabling the development of active raised bog habitat.Restorationactions atthe site have included lowcontour bunding (visible in Figure 1), mowing of Molinia caerulea, drain blocking, and clearance of encroaching scrub vegetation.

## Datasets used

## • SAR data

Annual Sentinel-1 high-resolution Level-1 ground range detected (GRD)imagery for Cors Caron between 2018 and 2022 at a 10 m resolution was downloaded through the Google Earth Engine (GEE). The imagery was pre-processed, radiometrically calibrated, and corrected for terrain (GEE, 2023). These data were multi-looked and projected to the ground range using an Earth ellipsoid model (ESA, 2023). Once downloaded, median monthly VV and VH polarisation (the method of pulses being emitted and received from the sensor,  $\mathrm { V V } = \mathrm { v e r t i c a l t r a n s m i t , v e r t i c a l }$  receive;  $\mathrm { V H } = \mathrm { v e r t i c a l t r a n s m i t , }$  horizontal receive) backscatter values for each month of the year were calculated for both ascending and descending orbits and were analysed further using ArcMap v10.7.1 and R (v4.2.1). The median monthly values were used because of the limited number of available acquisitions per month and to avoid the influence of extremes due to a single anomalous image (Carrasco et al., 2019; Marston et al., 2023).

## • Water table data

Twenty-eight continuously logging dipwellswere installed acrossCorsCaron between 2019 and 2021,with the aim of capturing the range of hydrological and vegetation conditions seen on site (Figure 1). Principal component analysis demonstrated that the locations of the dipwells occupied the central portion of the predictor space, broadly capturing the principal environmental gradients. Unvented Solinst level loggers (stated accuracy 0.05%) provide hourly pressure data from January 2019 onwards, which are converted to water table depths by correcting for atmospheric pressure using barometric logger data collected adjacent to the bog, and the height of the dipwell tube above the bog surface. The mean water table depth for each month was calculated from the hourly water table depth data for comparison with the SAR data.

## • Height and slope

The NextMap UK 5 m pixel digital elevation model (DEM) provided elevation data for each of the dipwell locations acrossthe three bogdomes.The elevationat eachpointlocation(verticalRMSE1 m)was extracted in ArcMap v10.7.1. The DEM was used to calculate the mean slope for each pixel using the ‘slope’ function in ArcMap v10.7.1. Datasets were resampled to 10 m to align with Sentinel-1 data.

## • Peat location

The unified peat map of Wales (Evans et al., 2020) was used to estimate the distance from the edge of the peat dome for all the water table monitoring locations. Distance from peatland edge was calculated from points in a 10 m x 10 m grid to the nearest boundary of the dataset and converted to a 10 m raster.

## Random forest modelling

To determine whether Sentinel-1 backscatter data can be used to provide an MRV solution to allow remote monitoring of peatland restoration, the relationship between water table depth as the response variable and VV and VH polarisation backscatter data (ascending and descending orbits assessed separately), elevation, slope, and distance from peatland edge as explanatory variables was assessed using a random forest (RF) machine learning approach.

Random forest regression is a machine learning technique that establishes multi-variate regression relationships. RF is an ensemble machine learning technique training multiple decision trees, outputting the

<span id="page-5-0"></span>mean response across all the trees as the result (Kuhn & Johnson, 2013; Meinshausen & Ridgeway, 2006). These have been used in classification and regression analyses across a range of habitats, urban environments, and soil classification mapping (Belgiu & Drăguţ, 2016; Veronesi & Schillaci, 2019). RF models have produced the most consistent results out of several for upscaling bare peat coverage (Trippier et al., 2020; Williamson and Morton, 2018).

The datasetwas a-priorisplit into calibration (70%) and validation (30%)subsets by site and month of year. To account as best as possible for the spatial and temporal autocorrelation, while accounting for the limited replication of site conditions, the water table data were split into blocks by location within each peat dome and time of year, with 6 months of the yearin each block. Random blocks of data were selected for calibration and validation. All the statistical modelling was conducted in R v4.2.1 (R Core Team, 2022) using the RandomForest package (Breiman, 2001) and input variables are listed in Table 1. The model was restricted to 500 decision trees, and the number of variables to sample at each split was calculated as per model defaults. RF regression runs on one component at a time but needstraining areasthatrepresentthe componentin question with a representative mix of the other components, i.e. the training areas need to represent the areas that the method is being applied to,so thatthe model is not being used to extrapolate beyond the bounds ofthe training data. Model performance was evaluated using out-of-bag testing, whereby (30%) of the dataset was withheld while training the model and then used to test the model performance by comparing the measured values with the predicted output. The model feature importance was also calculated using the ‘feature\_importance’ attribute in the RandomForest package.

## Upscaling

The outputs of the RF regression modelling were applied across the whole site using 10 m gridded input data. Each raster input dataset was tabulated in R, and the RF regression equation was applied across the tabulated dataset. Outputs were converted to a 10 m raster using ArcMap v 10.7.1. Carbon dioxide (as net ecosystem production (NEP)) and methane fluxes were modelled from the whole-site water table model using the empiricalrelationships betweenannualmeanwatertable depthandmeasuredGHGfluxes developed byEvans et al. (2021) across all UK peatland condition categories with measured GHG flux data, as shown in Equations (1) and (2). Modelled emission outputs were limited by the range of water table data used in Evans et al. (2021) in order to minimise assumptions of the relationships continuing outside of the published data. The uncertainty in the upscaled annual water table depth model was derived from the 25th and 75th centiles reported from the Random Forest modelling, while the uncertainty in the modelled GHG fluxes is based on the water table depth uncertainty multiplied by the uncertainty ranges in the water table depth responses described in Evans et al. (2021). The modelled annual CO2 flux was compared to the site-wide measured CO2 flux, as derived from data in D’Acunha et al. (2024) and previous personal communication from the author.

 $\mathrm { N E P } = 0 . 1 3 4 1 * \mathrm { W T D } - 1 . 7 3$  - -  $\text { C H 4 } = 0 . 3 3 4 * 0 . 5 ^ { ( \text { W T D + 5 } ) / 6 . 3 1 ) }$ 

(1) (2)

## Results

## Time series:

An initial assessment of the performance of the relationship between SAR backscatter and water table data using linear regression showed a closer relationship between descending orbits and water table; hence, from

Table 1. Increase in MSE and variable importance for the random forest

| 1. Increase in MSE and variable regression. |                   |                     |
|---------------------------------------------|-------------------|---------------------|
| Variable                                    | % Increase in MSE | Variable importance |
| B1 (VV)                                     | 22.3              | 0.776               |
| B2 (VH)                                     | 18.2              | 0.623               |
| Month                                       | 12.7              | 0.400               |
| Distance from peat edge                     | 35.8              | 0.611               |
| Elevation                                   | 37.2              | 0.667               |
| Slope                                       | 37.9              | 0.579               |

here on, the analysis used the VV and VH polarisation from the descending orbits only. The random forest model described 56% of the variance in the spatio-temporal water table dataset. The explanatory variables were VV and VH descending backscatter data, distance from the edge of the peat, elevation,slope, and month. The highest percentage RMSE was seen for slope, distance from the peat edge, and elevation, followed by the VV and VH polarisation datasets (Table 1), indicating that the environmental variables were influential components of the regression analysis. However, band 1 (VV polarisation) was the variable with the highest feature importance, as measured by the residual sum of squares (Table 1), followed by band 2 (VH polarisation), distance from the edge of the peat dome, elevation, and slope. Using the out-of-the-bag (OOB) crossvalidation estimatesthe RMSEwas 0.067, and the comparison between observed and OOB estimatesisshown in Figure 2a. Meanwhile, using the validation subset, the model also showed a positive relationship between measured and modelled water table depth, also with an R 2 of 0.52 (Figure 2b). Note that this similarity in variance explained suggests that there is an element of spatial and temporal autocorrelation in the datasets. When the model was converted to a comparison of the mean monthly water table depths for each location, the model was able to accurately predict water table fluctuations until the water table depth dropped to more than 20 cm below the peat surface. (Figures 3–5).

The measured dipwell locationsshowa range ofwatertable depths and differing temporal variations across the three bogdomes.Thewatertabledepthmodelreproducedthe temporaltrends across allthe sites,including those where the water table depths rose above the surface, those where it was at the surface, and those where the water table dropped to approximately 20 cm below the surface. None of the locations used in this work showed prolonged watertable drawdowns below 40 cm below the surface at any time, and the deepest annual mean WTD was 28 cm, on the edge of the NE bog dome. When looking at dome-wide water table depth metrics, comparing modelled and measured watertable depths at the measured locations, the modelled mean watertabledepthclosely reproducedthemeandepthoverthewholemeasurementperiod,thoughthe standard deviation of the modelled data was smaller in all the cases. This is reflected by the comparison of the data extremes (Table 2). The model also successfully reproduced the temporal variability within and between locations, for sites with both large and small water table variations (Figures 3–5).

Predicting spatial variations in the mean annual water table and GHG fluxes.

fitted vs actual water table, Random Forest

Validation data

0 -0.1 0.0 0.1 0.2 0.3 measured water table (m) 0.4 0. 0.0 0.1 0.2 0.3 measured water table (m) 0.4

Figure 2. Comparison of measured and modelled water table depths for the out-of-bag validation ((a), R 2 = 0.56) and independent validation data only ((b), R2 = 0.52). The 1:1 relationship between measured and modelled data is shown by the dashed line on the graphs.

<span id="page-7-0"></span>

| CC1 |      | CC14 | CC15 |
|-----|------|------|------|
|     | 3- 7 |      |      |

|          | TTTTTTTTTTTTTTT                 |      | TTT TTTTTTTT |                                                                  |          |     | TTTTTTTTTTTTTTTTT              |
|----------|---------------------------------|------|--------------|------------------------------------------------------------------|----------|-----|--------------------------------|
| Jun 2020 | Mar 2021 Jan 2022 CC16          |      | Jun 2020     | Apr 2021 Feb 2022 CC17                                           | Mar 2021 |     | Oct 2021 May 2022 CC18         |
| g 3-     |                                 |      |              |                                                                  |          |     |                                |
|          | TTTTTT FTTTTT Oct 2021 Apr 2022 |      |              | T T T T T T T T T T T T T T T T T Apr 2021 Oct 2021 Apr 2022 CC2 |          | TIT | Jun 2020 Apr 2021 Feb 2022 CC3 |
|          |                                 | 3 3- |              |                                                                  | 3        |     |                                |

Jun 2020 Apr 2021 Feb 2022 Jun 2020 Mar 2021 Jan 2022 CC6 TTTTTTTTTTTTTT Jun 2020 Mar 2021 Jan 2022

measured

modelled

Jun 2020 Mar 2021 Jan 2022 TTTTTTTTTTTTTTTT Jun 2020 Mar 2021 Jan 2022

Figure 3. West bog time series plots. The measured monthly water table depth is in blue, while the modelled is in green. See Figure 1 for dipwell locations.

The 2021 modelledwatertable depth showsthat thewatertables acrossthe three peat domes at Cors Caron were deepest in a ring around the shoulder of each dome (Figure 6), which approximately corresponds to the steepest areas of the domes caused by the inward extent of domestic peat cutting during the 19th and early 20th century. Within these areas, where the peat is relatively undamaged by human activity, water tables are nearer the surface. The largest remaining dome, the west bog, is generally wetter than the north-east and south-east bog domes. The areas of peat where the surface level has been lowered, either by peat cutting or through erosion and subsequent flooding by the River Teifi, are the wettest parts of the site, with annual mean water levels at or above the peat surface.

When GHG fluxes for the site were modelled based on water tables, the majority of the site was predicted to be sequestering CO2 , but the driest areas were predicted to be net CO2 sources (Figure 7). Modelled CO2 sequestration was higher in the wetter west bog dome compared to the others. The predicted rate of CO2 uptake for this area, between 2.9 and 3.2 t CO2 ha−1 yr−1 (Table 3), is consistent with the rate of CO2 uptake measured by eddy covariance at the same location of 1.8–3.5 t CO2 ha−1 yr−1 (D’Acunha et al., 2024). Little CH4 emission was modelled from the steeper, drier areas of the peat, and modelled emissions were

|                            | Allt Ddu 1                   |               | Allt Ddu 2                   |             |          | Allt Ddu 3                   |
|----------------------------|------------------------------|---------------|------------------------------|-------------|----------|------------------------------|
|                            |                              | 8-            |                              | 1 8-        |          |                              |
| 021                        | Aug 2021 Jan 2022 Allt Ddu 4 | Jun 2019 3 3  | Jun 2020 Jun 2021 Allt Ddu 6 | Apr 2021 3- |          | Aug 2021 Jan 2022 Allt Ddu 7 |
|                            | Aug 2021 Jan 2022 Allt Ddu 8 | Apr 2021 3 3- | Aug 2021 Dec 2021 NE-T       | Apr 2021    |          | Aug 2021 Dec 2021 NET2       |
| Sep 2021                   | Nov 2021 Jan 2022            | Mar 2021      | Jul 2021 Nov 2021 NE-T4      |             | Feb 2019 | Apr 2020 Jun 2021            |
| Mar 2021 Jul 2021 Nov 2021 |                              | Feb 2019      | TIT III Apr 2020 Jun 2021    |             |          |                              |

Figure 4. NE bog time series plots. The measured monthly water table depth is in blue, while the modelled is in green. See Figure 1 for dipwell locations.

modest for the relatively intact areas at the centre of each peat dome. However, the inundated areas around the fringes of the peatland showed high predicted CH4 emissions, of up to 0.3 t C ha−1 yr−1 (Figure 8). Across the whole of the Cors Caron peat domes, the EO-based model suggested that in 2021, there was net sequestration of just over 1200 t CO2 . However, the high water levels in areas affected by historic peat cutting meant that (based on Equation (2)) the site was predicted to be a substantial netsource of methane emissions, in the region of 1450 t CO2 equivalents over the year (Table 3), when calculated using the 100-year GWP for methane of 28.

## Discussion

Our analysis demonstrated that Sentinel-1 backscatter data, alongside simple and readily available topographic data, can be used to model temporal and spatial water table dynamics, on a monthly timestep, in raised bog systems, with 53% of the variance in the dataset being described by the model. The results suggest that at these sites, the use of SAR data offers a site-wide MRV option to estimate annual water table depths

<span id="page-9-0"></span>

| SE | SE2 | SE3 |
|----|-----|-----|
|----|-----|-----|

| Jur 2021 | Sep 2021 Dec 2021 SE4 |   | Jun 2021 | Sep 2021 Dec 2021 SE5 |   | Jun 2021 | Sep 2021 Dec 2021 SE6 |
|----------|-----------------------|---|----------|-----------------------|---|----------|-----------------------|
|          |                       | g |          |                       | 3 |          |                       |

Jun 2021 Sep 2021 Dec 2021

Jun 2021 Sep 2021 Dec 2021

Jun 2021 Sep 2021 Dec 2021

measured modelled

Figure 5. SE bog time series plots. The measured monthly water table depth is in blue, while the modelled is in green. See Figure 1 for dipwell locations. Note the shorter duration of observations from this area compared to those shown above.

Table 2. Measured andmodelledwatertable depthmetricsforthemeasurementlocations at Cors Caron.

Note these cover the whole measured period and are not mean annual values.

| metric                                     | North-east bog | South-east bog | West bog    |
|--------------------------------------------|----------------|----------------|-------------|
| Mean measured WTD (m) ± standard deviation | 0.07 ± 0.13    | 0.11 ± 0.09    | 0.05 ± 0.10 |
| Mean modelled WTD (m) ± standard deviation | 0.07 ± 0.10    | 0.12 ± 0.07    | 0.05 ± 0.07 |
| Maximum and minimum measured WTD (m)       | 0.50, −0.15    | 0.32, −0.01    | 0.36, −0.21 |
| Maximum and minimum modelled WTD (m)       | 0.38, −0.07    | 0.28, 0.01     | 0.26, −0.12 |

and hence estimates of GHG emissions. Further work remains to understand the extent to which the methodology could be upscaled to provide annual national mapping of water table depths in semi-natural peatlands, including the extent to which structural peat properties affect the SAR signal and what approach could be used for more deeply drained peatlands.

Sentinel 1 backscatter data can be used alongside simple location metrics to detect water table depth relationshipsin both restored and near natural bogs(Isoaho et al., 2024; Reddin et al., 2025; Toca et al., 2023). Among the additional environmental predictors, distance to the peat-dome edge, slope, and elevation were the most influential. Slope has been found to be important in peatland condition monitoring (Trippier et al., 2020), asshallowerslopeswill holdwater betterthan steeperslopes, meaning that thewatertablewill be closer to the surface (Daniels et al., 2008).The approach described in thiswork aimsto reproduce the broad monthly trends in water table dynamics, enabling both annual means and seasonal amplitudes to be calculated. This approach offers a remote MRV solution to the unresolved challenge of quantifying GHG fluxesfrom peatland

<span id="page-10-0"></span>

## Modelled water table depth (m)

Value -0.061 - 0 0.001 - 0.05 0.051 - 0.1 0.101 - 0.15 0.151 - 0.25

Esri, HERE, Garmin, INCREMENT P, USGS, METI/NASA

Figure 6. Mean annual modelled water table depth for 2021.

systems atscale. Previous methods have focused on replicating individual measurements at the six-day return frequency of the Sentinel 1 satellites (Toca et al., 2023), whereas adopting a monthly timestep reduces some of the effects of short-term variability in water table depths, and provides a means of upscaling reporting of site-wide effects. A limitation of methodologies linking both radar and optical data is the need to acquire cloud-free data (Reddin et al., 2025),which inevitably meansthatwet day data isremoved from the modelling, potentially biasing the outputs.

For raised bogs (as well as other peat types such as tropical peat swamps), the elevation and distance from the edge of the dome are linked, particularly in undisturbed systems where the centre of the bog dome will typically be the highest point(Cobb et al., 2024).In modified systems,this may not always be the case, however, depending on the location and impacts of past land use (Cobb et al., 2024). Another potentially relevant predictor variable would be proximity to a ditch or canal, which (although not present at our site) would be

<span id="page-11-0"></span>

## Modelled CO2

$$( t \mathrm { ~ C ~ h ~ a ~ } ^ { - 1 } \text { y r } ^ { - 1 } )$$

Value < -1.5 -1.499 - -1 -0.999 - 0 0.001 - 1 > 1

Esri UK, Esri, HERE, Garmin, INCREMENT P, USGS

Figure 7. Mean annual modelled CO2 balance for 2021.

Table 3. Mean modelled water table, total CO2 flux and total CH4 flux for 2021.

| Bog dome   | Area (ha) | Mean annual water table (modelled) | Total CO2 flux (t CO2 -e/yr) | Total CH4 flux (t CO2 -e/yr) |
|------------|-----------|------------------------------------|------------------------------|------------------------------|
| West       | 236       | 0.06 (0.03–0.09)                   | −764 (−601–−2200)            | 927 (333–1930)               |
| North East | 71        | 0.07 (0.04–0.10)                   | −204 (−205–−634)             | 256 (92–530)                 |
| South      | 102       | 0.07 (0.04–0.10)                   | −300 (−315–−891)             | 362 (130–751)                |
| East       |           |                                    |                              |                              |

expected to exert an impact on localWTD (Evans et al. 2019).Anumber ofrecentstudies have shown promise in mapping peat ditchesfrom remote sensing data (e.g.Connolly & Holden, 2017, Robb et al., 2023), although this is typically a data-intensive process. As with all empirically based models, adding additional variables increases complexity and may limit model transferability to other areas, for which equivalent data (such as

<span id="page-12-0"></span>

## Modelled CH4

## (t Cha-1 yr 1)

Value < 0.05 0.051 - 0.1 0.101 - 0.15 0.151 - 0.2 >0.2

Garmin, INCREMENT P, USGS, METI/NASA

Figure 8. Mean annual modelled methane emissions for 2021.

high-resolution landcover or ditch maps) may not be available, orwhere (particularly across country borders) the resolution or classification of land-cover may differ. Reliable maps of peat extent may also not be available in all areas, restricting the application of our method, although a number of promising approaches to remote mapping of peat presence/absence are now being developed (Minasny et al., 2023; O’Leary, 2021).

The relationship between modelled and observed water table depth became increasingly non-linear once the water table fell beyond ~20 cm below the surface. A key question is which component of the system is detected by Sentinel-1 backscatter. Although previous studies have proposed that SAR data can be used to directly model peatland water table depth (Bechtold et al. 2018; Asmuss et al. 2019; Toca et al., 2023), evidence indicates that the signal is primarily driven by surface and near-surface soil moisture (Millard and Richardson 2018;Hrysiewicz et al., 2023),ratherthan thewatertable position itself, given thatC-band SARpenetrates only a fewcentimetresinto the soil(Hrysiewicz et al., 2023). During drier periods,the backscatterintensity declines

as both the water table depth and surface moisture decrease (Hrysiewicz et al., 2023). Bechtold et al. (2018) reported an approximately linear relationship between water table depth and SAR backscatter down to 1 m, butbecause thewatertables atoursitesdidnot approachsuchdepths,we cannot assesswhethersimilarlyrobust relationships would hold in more deeply drained peatlands. This uncertainty is particularly relevant if the method is to be applied to predict WTD and associated GHG emissions in peatlands under drainage, such as cropland or grassland agriculture.

The spatial modelling of mean annual water table depths across Cors Caron shows a similar pattern across the three bog domes, with relatively wet centres of the bogs, drier areas that correspond to past limits of peat extraction (peat ‘banks’) and very wet areas on the bog periphery. The modelled spatial variation in WTD shows clear consistency with the land-use history of the area, although it is noteworthy that itshows evidence of both large-scale drying in areassuch assteep slopes around the central domes, and artificiallywet conditions in other areas where the peat cutting took place. Both these human modifications to the natural hydrological function of the peatland appear to have had detrimental impacts on GHG emissions, based on the implementation of the equations given in Evans et al. (2021). While the less impacted central domes appear to remain strong CO2 sinks, and only modest CH4 sources, the dry dome-edge areas are thought to be CO2 sources, while the waterlogged areas affected by peat cutting are suggested to be artificially large CH4 sources. Although ground validation for the GHG data is limited to CO2 , our results thus suggest that from a GHG perspective, it might be appropriate to include measures to reduce the extent of waterlogging in former peat cut areas, as well as to re-wet the dry areas.

Our approach has so far been evaluated in semi-natural raised bogs, where the water table remains near the surface, and vegetation is dominated by low-stature, slow-growing perennial species. Extending the methodology to other peatland types, and particularly to highly modified agricultural peatlands characterised by deep drainage and annual cropping, will require further investigation. For raised bogs, our results demonstrate that median monthly Sentinel-1 backscatter, combined with simple spatial metrics, can reproduce both the spatial and temporal variability of monthly water table depth. These spatially explicit water table estimates can then be translated into site-level annual GHG fluxes. Collectively, this provides evidence that such methods could underpin an MRV framework capable of supporting long-term, landscape-scale monitoring of peatland restoration and mapping GHG emissions for reporting purposes.

## Conclusion

Our analysis demonstratesthat Sentinel 1 SARbackscatter data can provide a spatially explicit monthly record of watertable depth in semi-naturalraised bogs. This allows the calculation of annual mean watertable depth across a site, from which GHG fluxes can be estimated. We believe that the approach outlined in this work could have the potential to transform the MRV of peatland restoration and management by providing a relatively simple and cost-effective tool to determine peatland restoration outcomes. With further research to develop a model across the range of peatland habitats in the UK, this approach could facilitate a more robust approach to national emissions inventory reporting and provide the clarity needed to drive private investment in peatland-based carbon credits.

## Acknowledgements

This work was funded by an internal UKCEH grant. Water table data collection was funded through the EU LIFE programme, grant no. LIFE16 NAT/UK/000646. We are grateful to Becca Roberts, Osian Fudge and Ben Soanesfortheir work in collecting the water table data from Cors Caron. The methodology described in this paper has been previously described in the non-peer reviewed England Peat Map report JP062: Using peat surface motion to map peatland conditions (Williamson et al., 2025).

The authors confirm contribution to the paper as follows: study conception and design: JWilliamson, AO; data collection: JWhite, AO; analysis and interpretation of results: JWilliamson, AF, AO; draft manuscript preparation: JWilliamson, AO CE. All authors reviewed the results and approved the final version of the manuscript.

CRediT: Jennifer Williamson: Conceptualization, Data curation, Formal analysis, Funding acquisition, Investigation, Methodology, Project administration, Software, Writing – original draft; Aneurin O’Neil: Funding acquisition,

<span id="page-14-0"></span>Investigation, Methodology, Writing – review & editing; Alice Fitch: Funding acquisition, Methodology, Project administration, Software, Validation, Writing – review & editing; Jake White: Data curation, Funding acquisition, Investigation, Writing – review & editing; Christopher D. Evans: Conceptualization, Funding acquisition, Methodology, Writing – review & editing.

## Disclosure statement

No potential conflict of interest was reported by the author(s).

## Funding

Water table data collection was funded through the EU LIFE programme, grant no. LIFE16 NAT/UK/000646.

## ORCID

Jennifer Williamson https://orcid.org/0000-0001-8216-5885 Christopher D. Evans https://orcid.org/0000-0002-7052-354X

## Data availability statement

The data that support the findings of this study are available from Natural Resources Wales. Restrictions apply to the availability ofthesedata,whichwereusedunderlicense forthisstudy.Data are available fromtheWelshNationalPeatland Action Program with the permission of Natural Resources Wales.

## References

Asmuss, T., Bechtold, M., & Tiemeyer, B.(2019). On the Potential of Sentinel-1 for High Resolution Monitoring ofWater Table Dynamics in Grasslands on Organic Soils. Remote Sensing, 11. Ball, J., Gimona, A., Cowie, N., Hancock, M., Klein, D., Donaldson-Selby, G., & Artz, R. R. E. (2023). Assessing the potential of using Sentinel-1 and 2 or high-resolution aerial imagery data with machine learning and data science techniques to model peatland restoration progress - a Northern scotland case study. International Journal of Remote Sensing, 44, 2885–2911. https://doi.org/10.1080/01431161.2023.2209916 Beale, J., Waine, T., Evans, J., & Corstanje, R. (2021). A method to assess the performance of Sar-Derived surface soil moisture products. IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing, 14, 4504–4516. https://doi.org/10.1109/JSTARS.2021.3071380 Bechtold, M., Schlaffer, S., Tiemeyer,, B., & Lannoy, G. De (2018). Inferring Water Table Depth Dynamics from ENVISAT-ASAR C-Band Backscatter over a Range of Peatlandsfrom Deeply-Drained to Natural Conditions. Remote Sensing, 10, 536. Belgiu, M., & Drăguţ, L. (2016). Random forest in remote sensing: A review of applications and future directions. ISPRS Journal of Photogrammetry and Remote Sensing, 114, 24–31. https://doi.org/10.1016/j.isprsjprs.2016.01.011 Breiman, L. (2001). Random forests. Machine Learning, 45, 5–32. https://doi.org/10.1023/A:1010933404324 Burdun, I., Bechtold, M., Aurela, M., De Lannoy, G., Desai, A. R., Humphreys, E., Kareksela, S., Komisarenko, V., Liimatainen, M., Marttila, H., Minkkinen, K., Nilsson, M. B., Ojanen, P., Salko, S.-S., Tuittila, E.-S., Uuemaa, E., & Rautiainen, M. (2023). Hidden becomes clear: Optical remote sensing of vegetation reveals water table dynamics in Northern peatlands. Remote Sensing of Environment, 296, 113736. https://doi.org/10.1016/j.rse.2023.113736 Carrasco, L., O’Neil, A. W., Morton, R. D., & Rowland, C. S. (2019). Evaluating combinations of temporally aggregated Sentinel-1, Sentinel-2 and landsat 8 forland cover mapping with google earth engine. Remote Sensing, 11, 288. https:// doi.org/10.3390/rs11030288 Cobb, A. R., Dommain, R., Yeap, K., Hannan, C., Dadap, N. C., Bookhagen, B., Glaser, P. H., & Harvey, C. F. (2024). A unified explanation for the morphology of raised peatlands. Nature (London), 625, 79–84. https://doi.org/10.1038/ s41586-023-06807-w Connolly, J., & Holden, N. M. (2017). Detecting peatland drains with object based image analysis and Geoeye-1 imagery. Carbon Balance and Management, 12, 7. https://doi.org/10.1186/s13021-017-0075-z Couwenberg, J., Thiele, A., Tanneberger, F., Augustin, J., Bärisch, S., Dubovik, D., Liashchynskaya, N., Michaelis, D., Minke, M., Skuratovich,A., & Joosten, H.(2011).Assessing greenhouse gas emissionsfrom peatlands using vegetation as a proxy. Hydrobiologia, 674, 67–89. https://doi.org/10.1007/s10750-011-0729-x D’Acunha, B., Arnold, S., Blake, K., Bray, G., Bodo, A., Cooper, H., Crabtree, D., Cumming, A., Evans, C. D., Field, R. H., Hudson, M., Jovani-Sancho, A. J., Rylett, D., & Morrison, R. (2024). Meteorology, soil physics, and eddy covariance measurements of carbon dioxide, energy and water exchange from a distributed network of sites across England and Wales. 2023–2024. NERC EDS Environmental Information Data Centre. https://doi.org/10.5285/b50e7291-b668- 49bb-8226-f6371e707714

Daniels, S. M., Agnew, C. T., Allott, T. E. H., & Evans, M. G. (2008). Water table variability and runoff generation in an eroded peatland, south pennines, UK. Journal of Hydrology, 361, 214–226. https://doi.org/10.1016/j.jhydrol. 2008.07.042 Das, N. N., Entekhabi, D., Dunbar, R. S., Chaubell, M. J., Colliander, A., Yueh, S., Jagdhuber, T., Chen, F., Crow, W., O'Neill,P.E.,Walker,J.P.,Berg,A.,Bosch,D.D.,Caldwell,T.,Cosh,M.H.,Collins,C.H.,Lopez-Baeza,E.,&Thibeault,  
M. (2019). The SMAP and copernicus sentinel 1A/B microwave active-passive high resolution surface soil moisture product. Remote Sensing of Environment, 233, 111380. https://doi.org/10.1016/j.rse.2019.111380 ESA. (2023). ESA: Sentinel-1 Data Products. https://sentinel.esa.int/web/sentinel/missions/sentinel-1/data-products Evans, C. D., Scholefield, P., Rawlins, B., Grebby, S., Jones, P., & Williamson, J. L. (2020). Unified peat map for Wales. NERC Environmental Information Data Centre. Evans, C. D., Peacock, M., Baird, A. J., Artz, R. R. E., Burden, A., Callaghan, N., Chapman, P. J., Cooper, H. M., Coyle, M., Craig, E., Cumming, A., Dixon, S., Gauci, V., Grayson, R. P., Helfter, C., Heppell, C. M., Holden, J., Jones, D. L., Kaduk, J., …Morrison, R. (2021). Overriding water table control on managed peatland greenhouse gas emissions. Nature (London), 593, 548–552. https://doi.org/10.1038/s41586-021-03523-1 Evans, C., Williamson, J., Kacaribu, F., Irawan, D., Suardiewrianto, Y., Hidayat, M., Lauren, A., & Page, S. (2019). Rates and spatial variability of peat subsidence in Acacia plantation and forest landscapes in Sumatra, Indonesia. Geoderma, 338, 410–421. FAO.(2021). Practical guidance for peatland restorationmonitoring in Indonesia - a remote sensing approach using.Rome: FAO-SEPAL platform. Technical working paper. GEE. (2023). GEE Guide: Sentinel-1 Algorithms. https://developers.google.com/earth-engine/guides/sentinel1 Godwin, H., & Mitchell, G. F. (1938). Stratigraphy and development of two raised bogs near tregaron, cardiganshire. New Phytologist, 37(5), 425–454. https://doi.org/10.1111/j.1469-8137.1938.tb06957.x Hiraishi, T., Krug, T., Tanabe, K., Srivastave, N., Baasanuren, J., Fukuda, M., & Troxler, T. G. (2014). 2013 Supplement to the 2006 IPCC Guidelines for National Greenhouse Gas Inventories: Wetlands. Switzerland: IPCC. Hrysiewicz, A., Holohan, E. P., Donohue, S., & Cushnan, H. (2023). Sar and InSAR data linked to soil moisture changes on a temperate raised peatland subjected to a wildfire. Remote Sensing of Environment, 291, 113516. https://doi.org/ 10.1016/j.rse.2023.113516 Isoaho, A., Ikkala, L., Päkkilä, L., Marttila, H., Kareksela, S., & Räsänen, A. (2024). Multi-sensor satellite imagery reveals spatiotemporal changesin peatland watertable afterrestoration. Remote Sensing of Environment, 306, 114144. https:// doi.org/10.1016/j.rse.2024.114144 IUCN Peatland Programme. (2022). https://www.iucn-uk-peatlandprogramme.org/https://www.iucn-uk-peatlandprog ramme.org/ Joosten, H., Sirin, A., Couwenberg, J., Laine, J., & Smith, P. (2016). The role of peatlands in climate regulation. In A. Bonn, T. Allott, M. Evans, H. Joosten, & R. Stoneman (Eds.), Ecological Reviews (pp. 63–76). Cambridge University Press. Kalacska, M., Arroyo-Mora, J. P., Soffer, R. J., Roulet, N. T., Moore, T. R., Humphreys, E., Leblanc, G., Lucanus, O., & Inamdar,D.(2018).Estimatingpeatlandwatertabledepthandnet ecosystemexchange:Acomparisonbetweensatellite and airborne imagery. Remote Sensing, 10, 687. https://doi.org/10.3390/rs10050687 Kuhn, M., & Johnson, K. (2013). Applied Predictive Modeling. Springer. New York. Lees, K. J., R. R. E. , Artz, Chandler, D., Aspinall, T., Boulton, C. A., Buxton, J., Cowie, N. R., & Lenton, T. M. (2021). Using remote sensing to assess peatland resilience by estimating soil surface moisture and drought recovery. Science of the Total Environment, 761. Lindsay, R. A., & Reed, D. (2024). New LIFE for Welsh raised bogs: Habitat condition monitoring using synusial phytosociology, University of East London Sustainability Research Institute Research Report. University of East London. London. Marston, C., Rowland, C., O’Neil, A., Irish, S., Wat’senga, F., Martín-Gallego, P., Aplin, P., Giraudoux, P., & Strode, C. (2023). Developing the role of earth observation in spatio-temporal mosquito modelling to identify malaria hotspots. Remote Sensing, 15(1), 43. https://doi.org/10.3390/rs15010043 Meinshausen, N., & Ridgeway, G. (2006). Quantile regression forests. Journal of machine learning, 7, 983–999. Millard, K., & Richardson, M. (2018). Quantifying the relative contributions of vegetation and soil moisture conditions to polarimetric C-Band SAR response in a temperate peatland. Remote Sensing of Environment, 206, 123–138. Minasny, B., Adetsu, D. V., Aitkenhead, M., Artz, R. R. E., Baggaley, N., Barthelmes, A., Beucher, A., Caron, J., Conchedda, G., Connolly, J., Deragon, R., Evans, C., Fadnes, K., Fiantis, D., Gagkas, Z., Gilet, L., Gimona, A., Glatzel, S., Greve, M. H., …Zak, D. (2023). Mapping and monitoring peatland conditions from global to field scale. Biogeochemistry, 167, 383–425. https://doi.org/10.1007/s10533-023-01084-1 NPAP. (2025). National Peatland Action Programme 2020−2025: summary of the first 5 years of delivery. Natural Resources Wales. O’Leary, D. (2021). Mapping peat using radiometrics. Nature Reviews Earth & Environment, 2, 523–523. https://doi. org/10.1038/s43017-021-00200-9 R Core Team. (2022). R: A language for statistical computing. R Foundation for Statistical Computing. Vienna, Austria. Rasanen, A., Tolvanen, A., & Kareksela, S. (2022). Monitoring peatland water table depth with optical and radar satellite imagery. International Journal of Applied Earth Observation and Geoinformation, 112.

Reddin, E., Hanafin, J., Tong, M., Gill, L., & Healy, M. G. (2025). Modelling water table depth at rewetted peatlands with Sentinel-1 and Sentinel-2. Science of Remote Sensing, 11, 100238. https://doi.org/10.1016/j.srs.2025.100238 Robb, C., Pickard, A., Williamson, J. L., Fitch, A., & Evans, C. (2023). Peat drainage ditch mapping from aerial imagery using a convolutional neural network. Remote Sensing, 15, 499. https://doi.org/10.3390/rs15020499 Toca, L., Artz, R. R. E., Smart, C., Quaife, T., Morrison, K., Gimona, A., Hughes, R., Hancock, M. H. H., & Klein, D. (2023). Potential for peatland water table depth monitoring using Sentinel-1 Sar backscatter: Case study of forsinard flows, scotland, UK. Remote Sensing, 15, 1900. https://doi.org/10.3390/rs15071900 Trippier,B.,Robinson,P.,Colson,D.,&Hutchison,J.(2020).Developing a framework for usingEarthObservation imagery to monitor peatland condition. JNCC. Peterborough. Veronesi, F., & Schillaci, C. (2019). Comparison between geostatistical and machine learning models as predictors of topsoil organic carbon with a focus on local uncertainty estimation. Ecological Indicators, 101, 1032–1044. https:// doi.org/10.1016/j.ecolind.2019.02.026 West, T. A. P., Wunder, S., Sills, E. O., Börner, J., Rifai, S. W., Neidermeier, A. N., Frey, G. P., & Kontoleon, A. (2023). Action needed to make carbon offsets from forest conservation work for climate change mitigation. Science (New York, N.Y.), 381, 873–877. https://doi.org/10.1126/science.ade3535 Williamson, J., Morton, R. D., Artz, R., Burden, A., Rowland, C. S., Carrasco, L., O'Neil, A. W., Poggio, L., Khomik, M., Donnelly, D., & Evans, C. D. (2018). The role of earth observation in an integrated framework for assessing peatland habitat conditionanditsimpact ongreenhouse gas accountingThe role of earthobservationinanintegratedframework for assessing peatland habitat condition and its impact on greenhouse gas accounting. Report to JNCC and Defra by UKCEH. Williamson, J., Jovani, J., Hrysiewicz, A., Holohan, E., Sowter, A., O’Neil, A., Spill, J., Callaghan, N., Cooper, H., Kitson, E., Tso, M., Monkman, G., McKenzie, R., Dixon, S., Webb, A., & Evans, C. (2025). Using peat surface motion to map peatland condition, Joint Publication JP (Vol. 062). Natural England and UK Centre for Ecology & Hydrology.
