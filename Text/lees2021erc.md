---
key: lees2021erc
title: "Using satellite data to assess management frequency and rate of regeneration on heather moorlands in England as a resilience indicator"
doi: 10.1088/2515-7620/ac1a5f
original_file: "lees2021erc.pdf"
extracted_with: "marker-pdf, version 2.2.1 (--mode fast), 9s"
extracted: 2026-12-14
---
## ENVIRONMENTAL RESEARCH COMMUNICATIONS

PAPER • OPEN ACCESS

Using satellite data to assess management frequency and rate of regeneration on heather moorlands in England as a resilience indicator

| To cite this article: K J Lees | 2021 | 3 085003 |
|--------------------------------|------|----------|
|--------------------------------|------|----------|

View the article online for updates and enhancements.

## Environmental Research Communications

## ) Crossarik

## PAPER

OPEN ACCESS

RECEIVED

8 February 2021

REVISED

30 July 2021

ACCEPTED FOR PUBLICATION 3 August 2021 PUBLISHED

24 August 2021

Original content from this

work may be used under

the terms of the Creative

Commons Attribution 4.0

licence.

Any further distribution of Abstract

this work must maintain

attribution to the

author(s) and the title of

the work, journal citation

and DOI.

## Using satellite data to assess management frequency and rate of regeneration on heather moorlands in England as a resilience indicator

K J Lees∗ , J Buxton, C A Boulton, J F Abrams and T M Lenton

Global Systems Institute, University of Exeter, Laver Building, North Park Rd., Exeter EX4 4QE, United Kingdom ∗ Author to whom any correspondence should be addressed.

E-mail: k.lees@exeter.ac.uk

Keywords: NDVI, dNBR, peatland, google earth engine, burn, fire, remote sensing

(cc)

Supplementary material for this article is available online

Peatland resilience, defined here as the rate of recovery from perturbation, is crucial to our understanding of the impacts of climate change and land management on these unique ecosystems. Many peatland areas in the UK are managed as grouse moors using small burns(or increasingly, heather cutting)to encourage heather growth and limit fuel load. These small burns or cuts are distinct disturbance events which provide a useful means of assessing resilience. Until now, it has been difficult to monitor the area affected by management each season due to the remoteness and size of moorland sites. Newer satellite sensors such as those on Sentinel-2 are now collecting data at a spatial resolution that is fine enough to detect individual burns or cut areas, and at a temporal resolution which can be used to monitor occurrence and recovery each year. This study considered four areas of moorland; the North Pennines, Yorkshire Dales, North York Moors, and the Peak District. For each of these areas Sentinel-2 optical data was used to detect management areas using the dNBR (differenced Normalized Burn Ratio), and to monitor vegetation recovery using the NDVI(Normalised Difference Vegetation Index). Significant differences were found between the four selected sites in management repeat interval, with the North York Moors having the shortest repeat interval of 20 years on average (compared to 40–66 years across the other three study sites). Recovery times were found to be affected by burn size and severity, weather during the summer months, and altitude. This suggests that the interactions between peatland management and climate change may affect the future resilience of these areas, with hot, dry summers causing longer management recovery times.

## 1. Introduction

Monitoring the resilience of different ecosystems in response to anthropogenic stressors is a topic of growing scientific and policy interest (Côté and Darling 2010). In simple terms, resilience refers to the rate at which a system recovers from perturbations, which is a measure of the strength of feedbacks maintaining a particular stable ecosystem state (or configuration)(Pimm 1984). Loss of resilience can signal the approach to a ‘regime shift’where an ecosystem transitions to a different stable state. Peatlands can exhibit alternative stable states, and their resilience to anthropogenic disturbances and climate change is of particular interest, as they are major stores of carbon and can become a significant source of greenhouse gases(Pastoret al 2002, Page and Baird 2016, Harris  $e t \, a l \, 2 0 2 0$ , Lees  $e t \, a l \, 2 0 2 1$ , Milner  $e t \, a l \, 2 0 2 1$ ). In the UK, peatlands are projected to be under threat from warming and drying caused by climate change (Gallego-Sala et al 2010, Leeset al 2021). UK peatlands are also already subject to a range of anthropogenic disturbances including deliberate drainage for grazing or forestry (and rewetting to reverse previous drainage), intensive livestock grazing, managed burns and heather cutting (JNCC 2011). Deliberate perturbations can provide a way to measure the resilience (i.e. recovery rate) of an

ecosystem (Díaz-Delgado et al 2002, Chamberset al 2019). Fires are particularly promising in this respect as they are temporally and spatially discrete, readily-detectable perturbations.

Many upland peatlands in the UK are managed using small burns to encourage new heather(Calluna vulgaris) growth and thereby create the mosaic of stand ages preferred by red grouse (Lagopus lagopus scoticus). Burn management of peatland is a controversial subject with many areas of the science currently debated (Davies et al 2016a). Post-fire changes in pH, nutrient availability, erosion, hydrology, carbon balances, and vegetation communities have all been observed, but reviews of the literature often prove inconclusive (Tucker 2003, Worrallet al 2010, Grantet al 2012). It is also argued that regular burning limits the fuel load and thereby decreases the potential for large wildfires, although this is contested by others who suggest that a hydrologically restored peatland ecosystem would have a higher water table and a different vegetation community with a lower fuel load (Mcmorrow and Lindley 2006, Marrset al 2019, Glaveset al 2020). In some areas heather cutting is becoming more widely used as an alternative to burning, although this has raised other concerns(Heinemeyer et al 2019).

Regular burning to encourage heather growth has been a management practice since the early 1800s (Tucker 2003), and estimates suggest that up to 50% of dwarf shrub heath and blanket bog in England and Wales may be managed as grouse moors through regular burning (Worrallet al 2010, Grantet al 2012). Management frequency is difficult to calculate accurately due to the paucity of available data, and spatial and temporal variability of annual burn coverage (Tucker 2003). An oft-cited calculation based on an ideal heather height for burning of 20–30 cm suggests a burn repeat interval of 10–20 years(Tucker 2003, Defra 2007). Estimates based on observations, however, suggest that management frequency is much more variable, ranging from 7 to over  $1 0 0$  years across England (Grant  $e t \, a l \, 2 0 1 2$ , Allen  $e t \, a l \, 2 0 1 6 ) .$ 

Aerial photography has previously been used by Allen  $e t \, a l \, ( 2 0 1 6 )$ , Thacker  $e t \, a l \, ( 2 0 1 4 )$ , and Yallop  $e t \, a l$  (2006) to map managed burns over small areas. Earlier satellite imagery spatial resolution was too coarse to accurately map the small burns typical of peatland fire management, although burn detection has previously been attempted using MODIS data (Douglaset al 2015). Google Earth imagery has also been previously used to estimate the areal extent of managed burning, but does not have the temporal frequency to map annual burns (Anderson et al 2009, Douglaset al 2015). Newer satellite sensors such as Sentinel-2, however, have both fine scale resolution and a frequent return interval combined with large-scale coverage. The processing power of Google Earth Engine (GEE) enables detailed time series analysis over large areas using these newer fine resolution satellites.

In this study we trial the potential of Sentinel-2 data to map heather management across large managed moorland areas in England, and thereby calculate the managed percentage area and repeat interval at different sites. We also estimate vegetation recovery times following management with Sentinel-2 image series, and consider the factors that may affect the length of post-management recovery. Firstly, we hypothesized that management frequency would have an effect on regeneration period (i.e. resilience), as the management repeat interval affects the dominance of heather in the vegetation community and the stand age before the management (Tucker 2003, Nilsen et al 2005, Davieset al 2010). Secondly, we hypothesized that variations in weather conditions following the burn season, in combination with altitude, could affect recovery rate in different locations, as peatland vegetation needs cool and wet conditions to thrive (Clark et al 2010). Thirdly we hypothesized that burn size and severity would affect recovery times where burning was the management method used, as a larger and more severe fire would potentially destroy the buried shoots of heather which can facilitate regeneration (Tucker 2003). Throughout this article we use the term ‘fire severity’ to refer to the immediate change in vegetation caused by the burn, following Keeley (2009).

## 2. Methods

## 2.1. Selected sites and satellite imagery

Four landscapes which include large areas of managed heather moorland in England were selected; the North York Moors(NYM), Peak District (PD), Yorkshire Dales(YD), and North Pennines(NP)(Anderson et al 2009, Douglaset al 2015). ESRI and Google RGB satellite imagery was used to visually assess areas which showed evidence of recent management in the form of observed burn or cut scars within these landscapes, and shapefiles covering these areas were created in QGIS (QGIS Development Team 2018)(see figure 1).

Sentinel-2 satellite imagery processed in GEE (Gorelick et al 2017)was used throughout the study, as it has a spatial resolution of 10 m in the red and near-infrared (NIR) bands, and 20 m in the short-wave infrared (SWIR) bands. It also has a return interval of 2–3 days at the latitudes of our study sites. We used level 1C throughout to maintain consistency, as level 2 data were not available for the earlier years of our study period. We removed all images with a cloud cover percentage of over 60%, and filtered the remaining images for both opaque and cirrus cloud cover using the QA60 band.

Sample areas North Pennines North York Moors Peak District Yorkshire Dales

<span id="page-3-0"></span>

Figure 1. Map of manually drawn areas with evidence of recent burn management shown in Northern England. Sample areas used in section 2.4.1. are also shown.

## 2.2. Managed area detection

The differenced Normalised Burn Ratio (dNBR) can be calculated using the NBR from a pre-fire and post-fire image (Key and Benson 2006). The NBR is the normalized difference between a near-infrared band (Sentinel-2 Band 8) and a short-wave infrared band (Band 12) as follows:

NBR NIR SWIR NIR SWIR = + ( - )( )

$$d N B R = N B R _ { p r e } - N B R _ { p o s t }$$

Healthy vegetation shows a peak in the NIR range and a trough in the SWIR, but this is reversed in areas affected by fire. The post-fire image is subtracted from the pre-fire image to show the change.

Many previous studies have shown good correlations between the NBR or dNBR and fire severity field measures such as twig diameter and variations of the Composite Burn Index (CBI) in a range of shrubland and grassland ecosystems(Epting et al 2005, Keeley et al 2008, Boelman et al 2011). The dNBR is usually used to assess the severity of single large fires, but we found that it can also be a useful tool for detecting multiple small fires such as those used for managing heather moorland, following Scheperset al (2014)who found that the NBR was the best index for distinguishing between burned and unburned areas, and also had an R2 value of 0.55 when compared to ground measures of severity in heather-dominated heathland. Bare soil and dead vegetation also have lower NIR and higher SWIR reflectance than healthy vegetation, meaning that areas of heather cutting can also be detected by the dNBR. Our results are similar to those recently achieved by Natural England using an alternative method (Natural England 2021).

The burn season is 1st October to 15th April each year(Tucker 2003, Defra 2007), to avoid burning during the summer when the peat is likely to be at its driest and therefore vulnerable to fires getting out of control. To use the dNBR to detect managed burns annually, we selected Sentinel-2 images from the start of the burn season and the end of the burn season (see table 1). For some sites, particularly in 2017, images after the start of the burn season in October were used as the pre-fire image. This could lead to some burns being missed if they occurred at the start of the burn season, but this effect is likely to be minor as most burns occur in the spring. This is due to the gamekeepers being busy during the grouse shooting season which ends in December, and also due to the dead plant matter being drier and easier to burn later in the burn season (GWCT 2021). Where cloud-free images within a month of the start or end of the burn season were unavailable, a cloud-free image further from the burn season start or end date was selected. If there were no completely cloud free images of the area between April and October then several partially cloud-free images were mosaiced together. In some cases it was

| Burn season |
|-------------|
| 2015-16     |
| 2016-17     |
| 2017-18     |
| 2018-19     |
| 2019-20     |

<span id="page-4-0"></span>

Figure 2. Detected burns in the fire seasons beginning 2015 to 2019, on an area of the North York Moors(westernmost sample area as shown in figure 1). If there is an overlap the most recent year is shown. The blue point marker shows the point used to give the graphs in figure 3.

Table 1. Pre and post burn season image dates. In some cases mosaiced images were used; these are indicated by an asterisk. 2015–16 is shown in figure 2, although not included in the analysis, and the image dates are therefore included for only the NYM.

| Fire season | NYM        | PD                   | YD                   | NP                   |
|-------------|------------|----------------------|----------------------|----------------------|
| 2015–16     | 2015-09-30 |                      |                      |                      |
|             | 2016-04-20 |                      |                      |                      |
| 2016–17     | 2016-07-16 | 2016-07-19           | 2016-04-20           | 2016-04-09 to 04–21* |
|             | 2017-05-05 | 2017-10-27           | 2017-05-25           | 2017-05-04 to 05–26* |
| 2017–18     | 2017-10-27 | 2017-10-27           | 2017-10-27           | 2017-10-27           |
|             | 2018-05-27 | 2018-05-05           | 2018-06-24           | 2018-06-27           |
| 2018–19     | 2018-10-22 | 2018-10-10           | 2018-07-01 to 07-30* | 2018-09-27           |
|             | 2019-04-22 | 2019-04-17           | 2019-04-19 to 04–26* | 2019-05-12           |
| 2019–2020   | 2019-10-17 | 2019-09-30 to 10–03* | 2019-10-01 to 10–03* | 2019-10-02           |
|             | 2020-04-14 | 2020-04-16           | 2020-05-28 to 06–02* | 2020-04-25 to 05–30* |

impossible to find a completely cloud-free image using either of these methods, and so there were small areas of managed moorland which were excluded from analysis in some years.

Where the dNBR is used to assessfire severityfor larger wildfires, it is regarded as best practice to select images from the same season pre- and post-fire, and in some cases to select the post-fire imagefrom the year after the fire to include fire-induced mortality in the assessment of severity (Key and Benson 2006, Chen et al 2020).We decided to use images immediately preceding andfollowing the burn season (where possible)instead due to the short repeat intervals between burns, thefast regeneration of moorland vegetation, and the likelihood of pixel overlap where burns in consecutive years were very close together. In these overlapping pixels the vegetation regenerationfollowing an initial burn (causing a negative dNBR) could counteract the fire severity (positive dNBR)resultingfrom a nearby burn thefollowing year, if the growing season was included in the time period between the pre- and post-fire images.

Once the dNBR was calculated, a threshold value of 0.4 was visually assessed to be the optimum in retaining only management-affected pixels. We found that threshold values of 0.35 or lower included areas of vegetation change along watercourses and in other areas not affected by burning. On the other hand, threshold values of 0.45 or higher missed smaller, less severe burns. A threshold of 0.4 was accordingly used to extract the managed areas for each burn season. High dNBR values not due to moorland management (e.g. field harvesting)were excluded through the use of shapefiles covering the managed moorland areas(see figure 1). Some of the areas detected as burnt areas may actually show vegetation change as a result of heather cutting rather than burns. This is discussed further in section 4, and we have used terms such as‘managed area’ and ‘management repeat interval’ throughout to indicate that some of the detected management may not be burns. As both burns and cutting are employed for the same purpose, we considered it acceptable to include both in this study.

There were appropriate cloud-free images to calculate the dNBR for 2015–16 across the North York Moors (NYM), but not for the other three sites due to there being fewer images in that period before the second

April: DoY 106

## 22

Date average Nov uals sal cycle an

<span id="page-5-0"></span>Figure 3.Graphs showing the NDVI recovery calculations for point -1.02409, 54.41982 (WGS84, see figure 2) on the NYM which was burnt in the 2017–2018 burn season (this graph therefore shows data from 2018). The recovery time is 166 days(the difference between the 16th of April and the cross-over point).

Sentinel-2 satellite had been launched. The 2015–16 dNBR for the NYM is therefore shown in figure 2, but is excluded from all other analysis to allow fair comparisons with the other three sites.

Management coverage and frequency were calculated following Yallop et al (2006)who estimated burn repeat intervals by calculating the percentage of managed moorland area which was burnt each year. Using QGIS we created a grid of 500 m by 500 m squares within the managed moorland polygons, and used these grid squares to calculate percentage area managed for each year. Management repeat intervals in years were then calculated by estimating how long it would take for the whole area to be subject to management if the average percentage managed area remained constant (see figure 5). A 500 m grid was selected as the optimum grid size as smaller grid sizes(100 m)were of similar size to individual areas of management, and larger grid sizes(1 km)would in some cases have had different management styles within grid cells, thereby losing some of the spatial variation.

## 2.3. NDVI recovery rate

The Normalised Difference Vegetation Index (NDVI)is the normalised difference between the red band (Sentinel-2 Band 4) and the near infrared (Band 8A) as follows:

$$\mathrm { N D V I } = ( \mathrm { N I R } - \mathrm { r e d } ) / ( \mathrm { N I R } + \mathrm { r e d } )$$

The NDVI detects vegetation health and coverage, and has been successfully used tomeasurefire recovery in shrubland (Malak and Pausas 2006, Hope et al 2007, Sankey et al 2013, Ireland and Petropoulos 2015, Storey et al 2016) andwetland ecosystems(Potter 2018, Sinyutkina et al 2019). First the NDVI sequencefrom June 2015 (when the first Sentinel-2 satellite was launched)to the end of 2020 was calculatedfrom Sentinel-2 Level 1C data. This dataset was averaged over each of themanaged moorland areas(see supplementary material(available online atstacks.iop.org/ ERC/3/085003/mmedia)forfurther details of why thismethod was used), and smoothed using an average of the images within 20 days of each DoY(Day of Year), to give an average annual cycle. A 20-daywindow was used to capture thefull seasonal range whilst removingmost of the noisefrom the cycle. This average annual cycle was then subtracted from the NDVI valuesfor each burnt pixel,from the 16th Aprilfollowing the burn season to the end of the year. The residuals were smoothed using a 20-daymoving average, and the time takenfor these residuals to reach zero (i.e. to recover to the average seasonal cycle)was then calculated (seefigure 3). If the NDVI residuals had not reached the average seasonal cycle by the end of the year, i.e. after 259 days, the recovery period was automatically set to 260 days.

A two-way ANOVA followed by Tukey HSD statistical analysis was used to consider the differences between recovery times across the four sites and the four years which had useable data from all sites(2016–17; 17–18; 18–19, 19–20). All statistical analysis was completed in RStudio (R Core Team 2019).

## 2.4. Factors affecting recovery times

Management frequency, fire severity, weather conditions, and altitude were assessed as potential factors affecting recovery times. Fire severity was assessed using the results of the dNBR datasets which were initially used to detect the burns(see section 2.2.).

To test whether climatic conditions had an effect on recovery timescales, the ERA5 reanalysis dataset was used (Munoz Sabater 2019). Following Clark et al (2010)we hypothesised that water availability and temperature were likely to be the most important weather factors. We therefore downloaded mean 2 m air temperature and total precipitation data for the study sites. Data averages across the moorland areas were used for longer-term site comparisons, and preliminary analysis in comparison to recovery results. This preliminary

<span id="page-6-0"></span>

Table 2. Managed area statistics for the four areas. The individual burn seasons are given as percentage managed area, the total is given as the

overall repeat interval calculated using the four burn seasons.

| Burn season                      | North York Moors(NYM) | Peak District(PD) | Yorkshire Dales(YD) | North Pennines(NP) |
|----------------------------------|-----------------------|-------------------|---------------------|--------------------|
| 2016–17                          | 6.67%                 | 1.58%             | 0.23%               | 0.62%              |
| 2017–18                          | 2.11%                 | 3.44%             | 1.53%               | 0.51%              |
| 2018–19                          | 4.32%                 | 1.06%             | 5.59%               | 3.95%              |
| 2019–20                          | 6.92%                 | 2.88%             | 2.70%               | 0.94%              |
| Total management repeat interval | 19.99 years           | 44.69 years       | 39.81 years         | 66.42 years        |

analysis suggested that summer(JJA)weather had the greatest impact on recovery times, and ERA5 datasets at the original spatial resolution of 0.25 arc degrees covering this period for each year were therefore downloaded and analysed by extraction using the grid. To test the effect of altitude, SRTM (Shuttle Radar Topography Mission) 1 Arc-Second Global dataset was downloaded from USGS for the four sites. This 30 m resolution elevation data was then extracted using the grid.

All variables were correlated using the Corrplot package (Wei & Simko 2017). Multiple linear regressions were used to assess the significance of the factors affecting recovery times, and interactions between factors were included in the models to determine the R2 values. Weighted Least Squares(WLS)was used where the initial model residuals were non-normal. All statistical analysis was completed in RStudio (R Core Team 2019).

## 2.4.1. Individual fires analysis

We hypothesized thatfire size is a largefactor in both severity and recovery. It was challenging, however, to develop a method tomeasurefire size, as the resolution of the satellite dataoften caused burns close to one another to be conflated into a singlefire if only a threshold valuewas used (see figures 2 and 10).We therefore decided to undertake a smaller case study on three areas of the NYM andmanually outline individualfires using visual assessment of the dNBR and RGBimagery. This smaller case study also alleviates potential concerns about comparing fire severities calculated using different images(Chen et al 2020), as all three areas selectedwerewithin the same satellite imagesfor calculation of the dNBR.

The individual burns to manually detect were selected by drawing three rectangles over areas of the NYM following the 2017–18 fire season (the NYM was selected due to the high density of managed burns, and the 2017–18 season was selected due to the longer recovery times in that year—see section 3). The three rectangles were drawn in areas where there were many burns of different sizes and severities apparent (see figures 1 and 2). The burnt areas were manually detected and converted to shapefiles, and the average and maximum severity and recovery time for each fire were then extracted. The area of each burn was calculated using QGIS, and the area was also divided by the perimeter to give a variable we have named ‘shape’. This variable distinguishes between fires which are more circular in shape, and those which are elongated (see figure 10). All these variables were correlated using the Corrplot package (Wei and Simko 2017). Multiple linear regressions were then used to assess the significance of the factors affecting recovery times, and interactions between factors were included in the models to determine the R2 values. Weighted Least Squares(WLS)was used where the initial model residuals were non-normal. All statistical analysis was completed in RStudio (R Core Team, 2019).

## 3. Results

## 3.1. Management occurrence and frequency

The percentage areasmanaged are different between sites, but also vary year to year(table 2 andfigure 4). The average management repeat intervalwasfound to be shortest on the NYM(20 years),followed by the YD(40 years), then the PD (45 years),with the NP having the lowest percentage areamanaged each year, and the longest repeat interval(66 years). A one-way ANOVA on the averagemanaged area percentages showed that all sites apartfrom YD and PD were significantly different. The results shown in table 2 andfigure 4 appear different because table 2 shows the percentage areamanaged and repeat intervals calculated across thewhole of eachmoorland area,whereas figure 4 shows the ranges of the repeat intervalsfor each of the grid squares within themoorland areas. Some repeat intervals appear unrealistically high(>100 years)due to grid squareswhere veryfew pixelswere burnt during thefour-year study period.

The large spatial variation in management repeat intervals across the four sites is also worth noting (figure 5). Some grid squares had high percentage management coverages in several years of the study, and therefore calculated management repeat intervals of less than ten years.

NDVI recovery rates also varied between years and sites, and within sites(figures 6 and 7). The results of the twoway ANOVA showed that both year and site had a significant effect (p < 0.001) on recovery times, and that the

site ENP E NYM • Po

site YD

<span id="page-7-0"></span>

Figure 4. Box plot of the differences in management repeat intervals between the four managed moorland sites, shown on a log scale. Each point is a grid square (n = 1537, 1927, 439, 2082).

nagement peat interval

Figure 5. Management repeat intervals over(a)the Yorkshire Dales, (b) the North Pennines, (c) the Peak District, and (d) the North York Moors.

interaction between year and site was also significant(P < 0.001). The Tukey HSD post-hoc testing showed that the recovery times for all four years were significantly different, and that all the sites were significantly different to each other. The linear model including site and year gave an adjusted R2 value of 0.28 (p < 0.001).

Recovery times were generally longer in 2018 than in the other years of the study. The NP and YD had longer recovery times than the NYM and PD in general, although this varied between years(figure 7).

A multiple linear regression model combining all factors(severity, average percentage managed area, altitude, precipitation, temperature, year, and site)showed that all factors were highly significant (p < 0.001) except percentage managed area (p < 0.1) and altitude (not significant). Table 3 shows the results of the linear models

| Recovery period |
|-----------------|
| 2019 (days)     |
| <50             |
| 50-100          |
| 100-130         |
| 130-160         |
| 160-200         |
| 200-260         |

<span id="page-8-0"></span>

Figure 6. Mean recovery rates across(a) the Yorkshire Dales,(b)the North Pennines, (c) the Peak District, and (d) the North York Moors in 2019, displayed on the SRTM digital elevation data.

site NP E NYM EB Po o

| 2017 | 2018 |  | 2019 | 2020 |
|------|------|--|------|------|
| year |      |  |      |      |

Figure 7. Box plots showing the differences in mean NDVI recovery period (days from 16th April) for the grid squares within each of the four managed moorland sites across the four years of the study period.

used to analyse the strength of influence of each of the factors on the recovery times, and figure 8 shows the correlations between factors. The model containing all factors had the highest R2 value of 0.42. Year was the most influential factor, followed by site, as these have comparatively higher R2 values when modelled independently (0.097 (0.11) and 0.052 respectively) and removing them from the total model has the greatest impact(R2 values of 0.28 and 0.33 respectively). The other factors are all relatively similar in terms of their explanation of variance, apart from percentage managed area which has minimal effect, and they all add in small but significant ways to the overall model, as shown by the reduced R2 value when each is removed (see table 3). Further investigation into the high R2 value of percentage managed area when using WLS revealed that a few fragments of grid cells with unrealistically high percentage managed areas(>20%)were having a disproportionate impact on the model. When these were removed the model was no longer significant and explained almost no variance.

<span id="page-9-0"></span>

|               | 5             |          |             |       |       |
|---------------|---------------|----------|-------------|-------|-------|
| severity 0.05 | -0.01         | -0.23    | 0.18        | 0.33  | 0.8   |
|               |               |          |             |       | 0.6   |
|               | recovery -0.2 | 0.11     | 0.06        | -0.02 | - 0.4 |
|               |               |          |             |       | 0.2   |
|               | precipitation | 0.27     | -0.68       | -0.14 | 0     |
|               |               |          |             |       | -0.2  |
|               |               | altitude | -0.34       | -0.23 | -0.4  |
|               |               |          |             |       | -0.6  |
|               |               |          | temperature | 0.16  | -0.8  |

Figure 8.Correlation plot of the factors affecting recovery. Blank squares show correlations that are not significant at the 99% level. Darker colours and larger squares show stronger correlations; blue shows positive correlations, red shows negative.

Table 3. Linear models showing the impact of the different factors affecting recovery. Numbers in brackets show values for Weighted Least Squares(WLS) models where the residuals of the original model were non-normal and WLS improved the fit.

| Model factors affecting recovery           | Adjusted R2    | p-value  |
|--------------------------------------------|----------------|----------|
| Severity                                   | 0.0027 (0.087) | 0        |
| Percentage managed area                    | 0.00033 (0.14) | 0.02 (0) |
| Altitude                                   | 0.013          | 0        |
| Precipitation                              | 0.041 (0.045)  | 0        |
| Temperature                                | 0.0035         | 0        |
| Year                                       | 0.097 (0.11)   | 0        |
| Site                                       | 0.052          | 0        |
| All factors                                | 0.42           | 0        |
| Factors apart from severity                | 0.37           | 0        |
| Factors apart from percentage managed area | 0.41           | 0        |
| Factors apart from altitude                | 0.38           | 0        |
| Factors apart from precipitation           | 0.39           | 0        |
| Factors apart from temperature             | 0.39           | 0        |
| Factors apart from site                    | 0.33           | 0        |
| Factors apart from year                    | 0.28           | 0        |

The JJA precipitation across the study period clearly shows that 2018 had much lower summer rainfall than the other years, and the JJA temperatures of 2018 were also slightly higher than those of the other three years (figure 9). Precipitation and temperature have a negative correlation of −0.68 (figure 8), as higher temperatures are associated with lower rainfall in the summer.

## 3.3.1. Individual fires analysis

Individual fires were manually detected from three areas on the NYM following the burn season 2017–2018 in order to analyse the effects of fire size and shape (figure 10). The burn sizes across the three sample rectangles ranged from 365 to 27,823 m2 ; 211 to 8,889 m2 ; and 364 to 18,249 m2 , with means of 3,859 m2 (0.39 ha), 1,921 m2 (0.19 ha), and 2,499 m2 (0.25 ha)(for sample rectangles west to east respectively).

Figure 11 shows a correlation plot of fire size, shape, severity, and recovery. Both severity and recovery are positively correlated with area and shape, and the strongest correlations in each case are between maximum

NP NYM B E Po o

<span id="page-10-0"></span>Figure 9. JJA total precipitation and average temperature over the four years of the study. Data from ERA5.

| Severity (dNBR)        | Management repeat interval  |
|------------------------|-----------------------------|
| 0.4 moderate           | (years)                     |
| severity               | <10                         |
|                        | 10-20                       |
|                        | 20-25                       |
| 0.6 higher             | 25-40                       |
| severity               | 40-80                       |
|                        | >80                         |
| Shape (area/perimeter) | Recovery period 2018 (days) |
| Less                   | <50                         |
| circular               | 50-100                      |
|                        | 100-130                     |
|                        | 130-160                     |
| More                   | 160-200                     |
| circular               | 200-260                     |

Figure 10. Westernmost sample square as shown in figures 1 and 2 showing burns in the 2017–18 burn season. Clockwise from top left the images show: burn severity calculated using dNBR; grid square management repeat intervals as shown in figure 5; grid square and individual burn recovery times as shown in figure 6; burn shapes.

values and fire shape (0.74 and 0.41 respectively). This indicates that larger, more circular fires have higher severities and take longer to recover. There is also a positive correlation between fire severity and recovery time (0.45 between maximum values).

A multiple linear regression model analysing the impacts of the factors(severity mean and max, area, and shape) on the mean recovery showed that mean severity and shape were significant (<0.01)whilst maximum severity and area were not significant.. The R2 value of the linear model including all factors and interactions was 0.18, and remained the same when only mean severity and shape were included. When a multiple linear regression model was fitted for maximum recovery only the maximum severity was significant (p < 0.05). The R2 value of the linear model including all factors and interactions was 0.23, and 0.20 when only maximum severity was used. A multiple linear regression model analysing the impacts of area and shape on severity showed that only shape was significant (p < 0.001) in relation to both mean and maximum severity, and the linear

<span id="page-11-0"></span>

| 0.75 recovery_mean | 0.42          | 0.39         | 0.3  |      | 0.36 |     |
|--------------------|---------------|--------------|------|------|------|-----|
| recovery_max       | 0.43          | 0.45         | 0.36 |      | 0.41 | 0.4 |
|                    |               |              |      |      |      | 0.2 |
|                    | severity_mean | 0.94         | 0.61 |      | 0.67 | 0   |
|                    |               |              |      |      |      | 0.2 |
|                    |               | severity_max | 0.65 |      | 0.74 |     |
|                    |               |              |      | area | 0.9  | 0.8 |

Figure 11.Correlation plot of the individual fire variables. All correlations are significant at the 99% level. Darker colours and larger squares show stronger correlations; blue shows positive correlations, red shows negative.

model using only shape gave an R2 of 0.45 for mean severity (0.40 using WLS) and 0.54 for maximum severity (0.50 using WLS).

## 4. Discussion

## 4.1. Management occurrence and frequency

We found that management frequencies varied greatly between and within the four moorland study areas used in this work. The averages across the four sites gave management repeat intervals ranging from 20 to 66 years, but within the sites some areas were found to have repeat intervals of less than ten years.

Yallop et al (2006) used aerial imagery collected in 2000 to calculate that approximately 4% of managed heather moorland area in England was burnt each year, and the average repeat interval was approximately 20 years. The results from the NYM in the current study give very similar results, with 5% being managed per year on average over the four-year study period, and therefore a repeat interval of 20 years. The other three sites, however, show lower management percentage areas and therefore longer repeat intervals. Following a similar method to Yallop et al (2006), Thackeret al(2014) found a repeat interval of 26.6/25.1 years(deep peat/other soils)in England, with 11.3/13.8 for the NYM, 19.8/21.2 for the YD, 23.7/27.0 for the PD, and 28.0/26.3 for the NP. They used aerial imagery from years 1999–2009, but coverage was not complete over all sites. These results agree with our study in the order of most frequent to least frequently managed over the four areas, but suggest shorter repeat intervals. Using satellite data allows much larger areas to be assessed, and also has a much more frequent return interval, allowing individual years to be considered rather than a visual estimation of burn scars.

Allen et al(2016) found a rate of only 0.9% (0.7%–2.4% of the ‘potentially burnable’ area) per year on Howden Moor in the Peak District, giving repeat intervals of 42–142 years. However, they also noted that 13% of burnt area during the study period had been burnt less than 10 years previously (the actual figure was likely to be higher due to the limitations of the 21-year study period), and that some areas were burned five times during the period. This suggests that the frequency of management is not even, with some areas being burnt very frequently and some very infrequently, and agrees with the results from our gridded datasets which show repeat intervals ranging from less than 10 years to more than 80. Our results show that 11.1% of the NYM area with evidence of heather management had repeat intervals of ten years or less, but across the PD this was only 1.1%. This estimate is much lower than Allen et al’s(2016) 13%, but includes areas which were not managed at all during our study period. Allen et al’s(2016)study covered a much smaller area over a longer time period, ensuring that areas with burn management were accurately defined. In contrast, the current study relied on a cruder visual estimation of management areas from RGB imagery from a limited date range. Over the area of Howden Moor used in Allen et al’s(2016)study, only some of the areas of burn management shown in their work were included in our method, and the areas we included showed repeat intervals of 16–980 years. Applying our method over longer

timescales would improve the reliability of repeat interval estimates, although changes in management regimes between different study periods are also a factor(Thackeret al 2014).

The differences between sites and years may be partly due to image selection, as in some cases there were no cloud-free images available within a month of the start or end of the burn season. In these cases, images further from the burn season, mosaiced images, or images with minor cloud cover were used. A longer gap between preand post- images may have caused only more severe fires to be detected, as less severe fires may have been obscured by the natural changes in vegetation over the seasons(Chen et al 2020), whilst using images with some cloud cover may have led to a slightly lower burned area percentage. Using data from multiple years helped to minimise the potential effects of image selection in calculating the differences between sites. Another potential concern was that the fire severity calculated by the dNBR can vary depending on the vegetation structure and phenology of the site, and previous studies have used adaptive thresholding rather than a specific value to overcome this(Chasmeret al 2017, Chen et al 2020). We considered this a minor issue in our use of the dNBR however, as the areas used in this study were all heather-dominated managed moorland, and so we made the assumption that they have similar vegetation.

This study was limited by the short time period of available data, with only four years with imagery suitable to calculate the dNBR and the recovery rate for all four managed moorland sites. This may lead to some misrepresentation of management repeat intervals at individual grid squares, as areas where large areas were subject to management in the years preceding the study might not have been managed so heavily during the period when imagery was available, leading to a lower repeat interval. Conversely, areas which were only minimally managed in the years preceding, but where large areas were subject to management during the study period, may have a falsely high repeat interval.

Weather conditions through the burn season have a large impact on the percentage land area which can be burnt each year, as wet weather can make the vegetation difficult to ignite, snow cover can prevent burns, and high winds can increase the risk of fires getting out of control (Tucker 2003). In the early part of 2018, for example, there was unusually heavy snowfall across much of the UK, which would have prevented burning during this period. This can be seen particularly well in the 2017–18 burn season on the NYM, where the percentage burnt was only 2.1% compared to the average of 5%. In contrast, the area managed on the YD and NP appears to have been particularly high during the burn season of 2018–19, perhaps due to the warmer weather in the early months of 2019.

In recent years heather cutting has become an increasingly popular alternative to burn management (Heinemeyeret al 2019). Our method using dNBR thresholding may in some cases mis-identify heather cutting as(lower severity) burns due to the change in vegetation, and there is a need for further work to develop remote sensing methods that can distinguish between these management methods. The inclusion of heather cutting areas in the study may also have had some effect on recovery times(see below).

Our developed method for detecting burns using high resolution satellite data is useful for gaining overviews of heather moorland management rapidly and remotely. We hope that this technique will be useful for land managers mapping and monitoring management locations and repeat intervals, and for researchers seeking to analyse changes in management across moorland areas.

## 4.2. Management recovery rate

We hypothesised that management frequency, weather, altitude, and fire size and severity would all affect vegetation recovery times. The results explored in section 3.2 can support most of these hypotheses, although the interactions between them are complex. Additionally, the differences in recovery times between the four selected sites are not fully explained by these factors alone, and it is likely that there are other factors playing a role such as stand age (Nilsen et al 2005, Davieset al 2008), slope aspect(Ireland and Petropoulos 2015), heather beetle damage (Rosenburgh and Marrs 2016), pollution levels or grazing densities(Milneret al 2021).

The recovery times shown in the results of this study should not be taken as absolute values; that is, it should not be assumed that the vegetation of a managed area is likely to recover completely within a year from the end of the burn season, although the greenness may recover quickly due to young heather shoots and fast growing species such as grasses and bilberries. The NDVI is also far more sensitive to horizontal vegetation spread than vertical growth with age (Storey et al 2016). In reality, fire scars can be seen on the landscape for several years after a burn, and vegetation communities can be different even when the NDVI recovers(Noble et al 2018, Grau- Andréset al 2019). Noble et al (2019) found that on many sites one-year post-burn there was high vegetation cover and few areas of bare peat, suggesting that recovery in terms of greenness is plausible on such short timescales. Similarly, Grau-Andréset al(2017)showed that the photosynthetic capacity of fire-affected Sphagnum capillifolium recovered after less than two years. Nilsen et al (2005)studied burn-managed heather specifically, and noted that percentage cover reached up to 50% after one year. Sinyutkina et al (2019) found that NDVI and vegetation of a drained bog in West Siberia recovered two to three years post-fire. This was a larger

and most likely more severe fire than managed burns, however. It must also be considered that the small size of many areas of management relative to the size of the Sentinel-2 pixels means that the NDVI of detected managed areas is likely to also include some edges where there was still untouched vegetation, as well as areas within the managed area where some vegetation survived. The results displayed in figures 6 and 7 are averages of whole grid squares, which include small, fast-recovering management areas, as well as larger burn scars which may take longer than a year to recover. There may also be areas where fires earlier in the burn season (October) could already have seen some vegetation recovery by the end of the burn season (April)(Sankey et al 2013), although we assume this effect to be minimal given that most recovery is likely to occur during the spring and summer growing season. A different vegetation index, or combination of indices and other remote sensing data, might give more accurate recovery timescale results, but validation with ground data is needed.

The method used to calculate the seasonal NDVI cycle has an impact on the resulting recovery times, and was therefore carefully considered. The four different managed moorland areas selected in this study have similar seasonal cycles, with the NP having the highest summer peak in NDVI at 0.56, and the YD the lowest at 0.53. We decided to include the recently managed areas in the calculation of the seasonal cycle in order to get a complete picture of the moorland area (see supplementary material for further explanation). Given the assumptions made in the calculation of the seasonal cycle, it is important to stress that the recovery times used in this study are an estimate of the resilience of each site in its current state. The longer recovery times of the NP, for instance, may be partly a result of the vegetation communities across those sites having a lower resilience to disturbance. The inclusion of some areas of heather cutting may also affect the recovery times of areas where this method is becoming more popular and the use of managed burns is decreasing. Future work could use this method to compare areas of managed burns to areas of heather cutting to assess the recovery times of each, which could add to our understanding of the pros and cons of each management strategy.

The weak relationships between recovery and percentage managed area suggest that management frequencies(repeat intervals) have limited impact on recovery times. This is a somewhat surprising result, as it had been hypothesised that a higher management frequency would mean lower stand ages and therefore faster recovery (G.M Sedláková and Chytrý 1999, Nilsen  $e t \, a l \, 2 0 0 5$ , Davies  $e t \, a l \, 2 0 1 0$ , Davies et al2016b). It may be the case that the impact of stand age on recovery times is limited by other factors also affected by management frequency, such as changes in the vegetation community. It is also likely that the correlation between percentage managed area and severity (see figure 8) impacts on the relationship between management and recovery, as areas with larger fires will have higher management percentages, and are also likely to have higher average severities.

The calculated recovery times have significant relationships with weather conditions, particularly summer rainfall, agreeing with Clark et al (2010)who found that peatland areas are more vulnerable where maximum summer temperatures are higher and annual moisture availability is lower. The differences in summer weather conditions between sites and years contributed to the differences observed in recovery times(figure 7), such as the summer of 2018, when the summer was hot and dry and recovery times were longer(see figure 8). More detailed statistical analysis of the relationships between recovery and weather is needed, but is currently limited by the short duration of the satellite data available, and by the coarse spatial resolution of the ERA5 dataset. It is likely that the relationship between weather and resilience is more complicated than a simple linear relationship with summer rainfall and temperature, as indicated by the difference in recovery times between the years of the study period which was not fully explained by the precipitation and temperature data included in the model. Previous studies have found that drought can have long-term impacts on peatland vegetation (Leeset al 2019), and it may be the case that vegetation recovery times are affected by preceding weather conditions as well as patterns in the summer following management. The positive relationship between altitude and recovery times indicates that factors such as growing season length and exposure to higher winds may also have an impact.

Manual detection of individual fires showed fairly strong correlations between fire size, severity, and recovery. The shape of the burn also had an impact, with larger, more circular burns having higher severities, and in particular higher maximum severities at the centre of the burnt area. It must be noted, however, that this may be partly a result of the satellite pixel size, which includes some unburnt vegetation in the edges of the managed areas. Higher fire severity has previously been associated with larger burn sizes, particularly burns wider than 30 m (Tucker 2003). There are limitations to using this method of individual fire analysis, including the difficulty of visually distinguishing between small, clustered burns. There is also the potential for large burns of lower severity to be missed or to appear smaller than they truly were, as the threshold value of the dNBR used to detect fires may mean that very low severity areas are excluded from analysis. This potential issue was minimised by visually comparing threshold-selected images of burns with the raw dNBR data for the whole area, and also RGB imagery, to consider patterns. Machine learning object detection methods, such as regional convolutional neural networks, could help to minimise user error. Machine learning would also enable larger volumes of data to be analysed cost-effectively, especially as finer resolution optical images become available. Fire recovery times, especially maximum recovery times, were related to the severity of the burn, and therefore to fire size and shape. Higher fire severities can destroy buried shoots, thereby affecting the regeneration period

(Tucker 2003). Grau-Andréset al (2017) found that photosynthetic capacity in Sphagnum capillifolium was lower following higher severity fires, but recovered at the same pace as areas affected by lower severity fire, whilst Davieset al (2010)showed that heather regeneration is highly dependent on stand age preceding the fire, and only minimally affected by fire severity. The current study adds to our knowledge of the effect of fire severity on peatland vegetation regeneration by suggesting that higher severity fires may take longer to recover, but that other factors also play an important role. There is potential for future studies to consider in more depth the relationships between managed burn size, severity, and recovery, which could have important management implications regarding recommended burn sizes.

There is a need for further studies to compare ground data with remote sensing measures of fire severity and management recovery. Previous studies have shown that the methods used in this article are viable for estimating severity and recovery in these environments(Scheperset al 2014, Sinyutkina et al 2019), but there is still work needed on the detail of these relationships. In particular, research comparing the range of field measures of fire severity to the dNBR and other severity indices, and comparing recovery in vegetation cover, height, and species composition to NDVI and other vegetation indices, would be very useful for reliable application of these methods. Comparison between field and remote sensing data over longer-term recovery of post-fire vegetation communities spanning several years would be especially useful. Future studies could also consider combining Synthetic Aperture Radar(SAR) or Light Detection and Ranging (Lidar) data with Sentinel- 2 optical data to study management recovery (Chasmeret al 2017). Stand-age has previously been found to affect recovery of managed heather moorland, and there is the potential for SAR or Lidar data to be used to estimate stand-age (Davieset al 2010, Grau-Andréset al 2019). In the case of SAR data, however, there are complex interactions between surface roughness and soil moisture content(Zhou et al 2019, Leeset al 2021)which would require comprehensive post-fire ground truthing to analyse accurately. Future work should also consider the interaction of managed burns with wildfire and the effect of limiting the fuel load by regular burning or cutting. At the time of writing there have not been enough wildfires on managed moorland during the period covered by Sentinel-2 data for this to be studied in depth.

The results of this study have implications for moorland management. The heather and grass burning code (Defra 2007)recommends avoiding burn repeat intervals of less than 10 years, especially on deep peat. It also recommends smaller burns with a maximum width of 30–55m and an area of less than 2ha (20,000m2 ), and our results provide further evidence that larger fires are detrimental to the resilience of moorland ecosystems. Our findings regarding the impacts of weather on resilience suggest that the impacts of climate change, especially on summer rainfall, should be taken into account in decisions on how to manage upland peatlands in the future.

## 5. Conclusions

This study has demonstrated the potential of finer resolution satellite sensors such as those of Sentinel-2 to monitor management frequency and vegetation regeneration on managed heather moorland. Remote sensing is becoming more widely used amongst conservation practitioners in peatland landscapes, and this work provides further evidence of the value of satellite data in monitoring these large and remote ecosystems.

Using satellite data allowed us to compare the four selected study sites and consider the variations in management coverage and frequency between them. This would have been difficult and costly to achieve using aerial imagery, and provides valuable new information on management frequencies across England. Our results show that the North York Moors had shorter management repeat intervals than the other three sites, but that the vegetation recovery times varied widely between sites and years.

Sentinel-2 NDVI time series provide an efficient way to estimate vegetation recovery following management. We found that recovery times were affected by weather, particularly summer rainfall when peatland areas can be susceptible to drought. Altitude also played a role, as vegetation in higher areas recovered more slowly. Regeneration was also affected by fire severity, with larger and more severe fires taking longer to recover fully. These results add to our growing knowledge of the effects of management on heather moorland, and suggest potential interactions with ongoing climate change. Recovery rates can be used as a resilience indicator, suggesting that areas where summer weather is becoming hotter and drier may lose resilience in the future. This agrees with previous studies(Clark et al 2010, Gallego-Sala et al 2010), and indicates that management in peatland areas could be adapted to limit future vulnerability.

<span id="page-15-0"></span>

## Data availability statement

No new data were created or analysed in this study.

## Funding

K Lees, T Lenton, C Boulton & J Buxton were funded by Leverhulme grant no. RPG-2018–046.

## ORCID iDs

K J Lees https://orcid.org/0000-0001-9254-2103

## References

Allen K A, Denelle P, Ruiz F M S, Santana V M and Marrs R H 2016 Prescribed moorland burning meets good practice guidelines: a monitoring case study using aerial photography in the peak district, UKEcol. Indic. 62 76–85 Anderson B J, Arroyo B E, Collingham Y C, Etheridge B, Fernandez-De-Simon J, Gillings S and Redpath S M 2009 Using distribution models to test alternative hypotheses about a species’ environmental limits and recovery prospects Biological Conservation 142 488–99 Boelman N T, Rocha A V and Shaver G R 2011 Understanding burn severity sensing in arctic tundra: exploring vegetation indices, suboptimal assessment timing and the impact of increasing pixel size Int. J. Remote Sens. 32 7033–56 Chambers J C, Allen C R and Cushman S A 2019 Operationalizing ecological resilience concepts for managing species and ecosystems at risk Frontiers in Ecology and Evolution 7 241 Chasmer L E, Hopkinson C D, Petrone R M and Sitar M 2017 Using multitemporal and multispectral airborne lidar to assess depth of peat loss and correspondence with a new active normalized burn ratio for wildfiresGeophys. Res. Lett. 44 11851–9 Chen D, Loboda T V and Hall J V 2020 A systematic evaluation of influence of image selection process on remote sensing-based burn severity indices in North American boreal forest and tundra ecosystemsISPRS J. Photogramm. Remote Sens. 159 63–77 Clark J, Gallego-Sala A, Allott T, Chapman S, Farewell T, Freeman C and Smith P 2010 Assessing the vulnerability of blanket peat to climate change using an ensemble of statistical bioclimatic envelope models Climate Research 45 131–50 Côté I M and Darling E S 2010 Rethinking ecosystem resilience in the face of climate change PLoS Biol. 8 e1000438 Davies G M, Kettridge N, Stoof C R, Gray A, Ascoli D, Fernandes P M and Vandvik V 2016a The role of fire in UK peatland and moorland management: the need for informed, unbiased debate Philosophical Transactions of the Royal Society B: Biological Sciences 371 20150342 Davies G M, Adam Smith A, MacDonald A J, Bakker J D and Legg C J 2010 Fire intensity, fire severity and ecosystem response in heathlands: factors affecting the regeneration of Calluna vulgarisJ. Appl. Ecol. 47 356–65 Davies G M, Domènech R, Gray A and Johnson P C D 2016b Vegetation structure and fire weather influence variation in burn severity and fuel consumption during peatland wildfires Biogeosciences 13 389–98 Defra 2007 The Heather and Grass Burning Code 2007 version DEFRA Díaz-Delgado R, Lloret F, Pons X and Terradas J 2002 Satellite evidence of decreasing resilience in mediterranean plant communities after recurrent wildfires Ecology 83 2293–303 Douglas D J T, Buchanan G M, Thompson P, Amar A, Fielding D A, Redpath S M and Wilson J D 2015 Vegetation burning for game management in the UK uplands is increasing and overlaps spatially with soil carbon and protected areas Biological Conservation 191 243–50 Epting J, Verbyla D and Sorbel B 2005 Evaluation of remotely sensed indices for assessing burn severity in interior Alaska using Landsat TM and ETM Remote Sens. Environ. 96 328–39 Gallego-Sala A V, Clark J M, House J I, Orr H G, Prentice I C, Smith P and Chapman S J 2010 Bioclimatic envelope model of climate change impacts on blanket peatland distribution in Great Britain Climate Research 45 151–62 Glaves D J, Crowle A, Bruemmer C and Lenaghan S 2020 The causes and prevention of wildfire on heathlands and peatlands in England - NEER014 Natural England Gorelick N, Hancher M, Dixon M, Ilyushchenko S, Thau D and Moore R 2017 Google Earth engine: planetary-scale geospatial analysis for everyone Remote Sens. Environ. 202 18–27 Grant M C, Mallord J, Stephen L and Thompson P S 2012 The costs and benefits of grouse moor management to biodiversity and aspects of the wider environment: a review RSPB Research Report Number 43 Grau-Andrés R, Davies G M, Waldron S, Scott E M and Gray A 2019 Increased fire severity alters initial vegetation regeneration across calluna-dominated ecosystemsJ. Environ. Manage. 231 1004–11 Grau-Andrés R, Gray A and Davies G M 2017 Sphagnum abundance and photosynthetic capacity show rapid short-term recovery following managed burning Plant Ecolog. Divers. 10 353–9 GWCT 2021 Heather burning - Game and Wildlife Conservation Trust. Retrieved January 19, 2021 (https://www.gwct.org.uk/policy/ briefings/driven-grouse-shooting/heather-burning/) Harris L I, Roulet N T and Moore T R 2020 Drainage reduces the resilience of a boreal peatland Environmental Research Communications 2 065001 Heinemeyer A, Berry R and Sloan T J 2019 Assessing soil compaction and micro-topography impacts of alternative heather cutting as compared to burning as part of grouse moor management on blanket bog PeerJ 2019 e7298 Hope A, Tague C and Clark R 2007 Characterizing post-fire vegetation recovery of California chaparral using TM/ETM + time-series data Int. J. Remote Sens. 28 1339–54 Ireland G and Petropoulos G P 2015 Exploring the relationships between post-fire vegetation regeneration dynamics, topography and burn severity: A case study from the Montane Cordillera Ecozones of Western Canada Appl. Geogr. 56 232–48 JNCC 2011 Towards an assessment of the state of UK peatlands 445 JNCC Keeley J E 2009 Fire intensity, fire severity and burn severity: a brief review and suggested usage International Journal of Wildland Fire 18 116

Keeley J E, Brennan T and Pfaff A H 2008 Fire severity and ecosytem responses following crown fires in California shrublands Ecological Applications 18 1530–46 Key C H and Benson N C 2006 Landscape Assessment: Ground measure of severity, the Composite Burn Index; and Remote sensing of severity, the Normalized Burn Ratio FIREMON: Fire Effects Monitoring and Inventory System (Rocky Mountain Research Station, Ogden, UT: USDA Forest Service) Lees K J, Artz R R E, Chandler D, Aspinall T, Boulton C A, Buxton J and Lenton T M 2021 Using remote sensing to assess peatland resilience by estimating soil surface moisture and drought recovery Sci. Total Environ. 761 143312 Lees K J, Clark J M, Quaife T, Khomik M and Artz R R E 2019 Changes in carbon flux and spectral reflectance of Sphagnum mosses as a result of simulated drought Ecohydrology. 12 e2123 Malak D A and Pausas J G 2006 Fire regime and post-fire Normalized Difference Vegetation Index changes in the eastern Iberian peninsula (Mediterranean basin) International Journal of Wildland Fire 15 407–13 Marrs R H, Marsland E L, Lingard R, Appleby P G, Piliposyan G T, Rose R J and Chiverrell R C 2019 Experimental evidence for sustained carbon sequestration in fire-managed, peat moorlands Nat. Geosci. 12 108–12 Mcmorrow J and Lindley S 2006 Modelling the spatial risk of Moorland wildfire The University of Manchester Milner A M, Baird A J, Green S M, Swindles G T, Young D M, Sanderson N K and Gałka M 2021 A regime shift from erosion to carbon accumulation in a temperate northern peatland Journal of Ecology 109 125–38 Munoz Sabater J 2019 ERA5-Land monthly averaged data from 1981 to present. Copernicus Climate Change Service (C3S)Climate Data Store (CDS) Natural England 2021 The Moorland Change Map - TIN179. Nilsen L S, Johansen L and Velle L G 2005 Early stages of Calluna vulgaris regeneration after burning of coastal heath in central Norway Appl. Veg. Sci. 8 57–64 Noble A, Palmer S M, David Glaves, J, Crowle A and Holden J 2019 Peatland vegetation change and establishment of re-introduced Sphagnum moss after prescribed burning Biodiversity and Conservation 28 939–52 Noble A, Palmer S M, Glaves D J, Crowle A, Brown L E and Holden J 2018 Prescribed burning, atmospheric pollution and grazing effects on peatland vegetation composition J. Appl. Ecol. 55 559–69 Page S E and Baird A J 2016 Peatlands and global change: response and resilience Annual Review of Environment and Resources 41 35–57 Pastor J, Peckham B, Bridgham S, Weltzin J and Chen J 2002 Plant community dynamics, nutrient cycling, and alternative stable equilibria in peatlands Am. Nat. 160 553–68 Pimm S L 1984 The complexity and stability of ecosystems Nature 307 321–6 Potter C 2018 Recovery rates of wetland vegetation greenness in severely burned ecosystems of Alaska derived from satellite image analysis Remote Sensing 10 1456 QGIS Development Team (2018) QGIS Geographic Information System. Open Source Geospatial Foundation Project. QGIS Geographic Information System. Open Source Geospatial Foundation Project. R Core Team (2019) R: A language and environment for statistical computing. R: A language and environment for statistical computing. Vienna, Austria Rosenburgh A and Marrs R 2016 The Heather Beetle: a review The Heather Trust (https://doi.org/10.13140/RG.2.1.4360.8565) Sankey J B, Wallace C S A and Ravi S 2013 Phenology-based, remote sensing of post-burn disturbance windows in rangelands Ecol. Indic. 30 35–44 Schepers L, Haest B, Veraverbeke S, Spanhove T, Borre J V and Goossens R 2014 Burned area detection and burn severity assessment of a heathland fire in belgium using airborne imaging spectroscopy (APEX) Remote Sensing 6 1803–26 Sedláková I and Chytrý M 1999 Regeneration patterns in a Central European dry heathland: effects of burning, sod-cutting and cutting Plant Ecology 143 77–87 Sinyutkina A A, Gashkova L P and Ivanova E S 2019 Mapping post fire recovery in bakchar bog with landsat time series data IOP Conference Series: Earth and Environmental Science 381 012084 Storey E A, Stow D A and O’leary J F 2016 Assessing postfire recovery of chamise chaparral using multi-temporal 1 spectral vegetation index trajectories derived from Landsat imagery Remote Sensing of Environment 183 53–64 Thacker J I, Yallop A R and Clutterbuck B 2014 Burning in the English Uplands - A Review, Reconciliation and Comparison of Results of Natural England’s Burn Monitoring: 2005–2014 - IPENS055. Natural England Tucker G 2003 Review of the impacts of heather and grassland burning in the uplands on soils, hydrology and biodiversity - ENRR550 Natural England Wei T and Simko V 2017 R package‘corrplot’: Visualization of a Correlation Matrix (Version 0.84). Worrall F, Clay G D, Marrs R and Reed 2010 Impacts of Burning Management on PeatlandsIUCN UK Peatland Programme Yallop A R, Thacker J I, Thomas G, Stephens M, Clutterbuck B, Brewer T and Sannier C A D 2006 The extent and intensity of management burning in the English uplandsJ. Appl. Ecol. 43 1138–48 Zhou Z, Liu L, Jiang L, Feng W and Samsonov S V 2019 Using long-term SAR backscatter data to monitor post-fire vegetation recovery in tundra environment Remote Sensing 11 2230
