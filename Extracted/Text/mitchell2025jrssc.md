---
key: mitchell2025jrssc
title: "Object oriented data analysis of surface motion time series in peatland landscapes"
doi: 10.1093/jrsssc/qlae060
original_file: "mitchell2025jrssc.pdf"
extracted_with: "marker-pdf, version 2.2.1 (--mode fast), 20s"
extracted: 2026-12-14
---
## Object oriented data analysis of surface motion time series in peatland landscapes

Emily G. Mitchell(1), Ian L. Dryden(2,1), Christopher J. Fallaize(1) , Roxane Andersen(3), Andrew V. Bradley(4), David J. Large(5)

& Andrew Sowter(6)

(1) School of Mathematical Sciences, University of Nottingham, Nottingham NG7 2RD, UK (2) Department of Mathematics and Statistics, College of Arts, Sciences and Education, Florida International University, Miami, FL 33199, USA

(3) Environmental Research Institute, University of Highlands and Islands, Castle Street, Thurso, Scotland, KW14 7JD, UK (4) Department of Chemical and Environmental Engineering, Faculty of Engineering, Nottingham Geospatial Institute, Innovation Park, Jubilee Campus, Nottingham NG7 2TU, UK (5) Department of Chemical and Environmental Engineering, Faculty of Engineering, University of Nottingham, Nottingham, NG7 2RG, UK (6) Terra Motion Limited, Ingenuity Centre, Innovation Park, Jubilee Campus, University of Nottingham, Nottingham, NG7 2TU, UK

arXiv:2209.14187v1 [stat.AP] 28 Sep 2022

## Abstract

Peatlands account for 10% of UK land area, 80% of which are degraded to some degree, emitting carbon at a similar magnitude to oil refineries or landfill sites. A lack of tools for rapid and reliable assessment of peatland condition has limited monitoring of vast areas of peatland and prevented targeting areas urgently needing action to halt further degradation. Measured using interferometric synthetic aperture radar (InSAR), peatland surface motion is highly indicative of peatland condition, largely driven by the eco-hydrological change in the peatland causing swelling and shrinking of the peat substrate. The computational intensity of recent methods using InSAR time series to capture the annual functional structure of peatland surface motion becomes increasingly challenging as the sample size increases. Instead, we utilize the behavior of the entire peatland surface motion time series using object oriented data analysis to assess peatland condition. In a Gibbs sampling scheme, our cluster analysis based on the functional behavior of the surface motion time series finds features representative of soft/wet peatlands, drier/shrubby peatlands and thin/modified peatlands align with the clusters. The posterior distribution of the assigned peatland types enables the scale of peatland degradation to be assessed, which will guide future cost-effective decisions for peatland restoration.

## 1 Introduction

For over 25 years, global peatland restoration has been actively promoted in the hope that the degradation of peatlands can be reversed (Verhoeven, 2014). Accounting for one third of Earth’s soil carbon despite only covering 3% of the land area, peatlands contain up to 95% water and 5% organic matter and provide a full spectrum of ecosystem services such as flood regulation (Grayson et al., 2010), carbon sequestration (Pawson et al., 2012), and water quality (Evans and Lindsay, 2010). Erosion and organic matter loss have a detrimental impact on provision of these services as the peatland system state, or condition, is highly vulnerable to societal pressure, (e.g. grazing, burn-ing, agriculture, forestry, recreation, development and extraction) and susceptible to climate change (Ise et al., 2008; Andersen et al., 2017; Rochefort and Andersen, 2017).

The UK has 2 Mha of peatlands (10% land area), mostly as blanket bog, a globally rare type of peatlands. However, up to 80% of these peatlands are degraded to some degree (Bain et al., 2011). It is estimated that degraded UK peatlands emit 10 Mt C a−1 , a similar magnitude to oil refineries or landfill sites (DBEIS, 2019), placing the UK among the top 20 countries for emissions of carbon from degrading peat (Joosten, 2012).

To date, condition assessment of all UK peatlands has been impeded by the lack of cost-effective ways to monitor large and often remote areas of peatland. However recently the use of interferometry synthetic aperture radar (InSAR) signals (Sowter et al., 2013) to measure peatland surface motion has proved fruitful as a low cost alternative to taking ground measurements (Marshall et al., 2022). Recent literature has found peatland surface motion, a direct consequence of eco-hydrological change in the peatland, to be highly indicative of peatland condition (Alshammari et al., 2018, 2020; Marshall et al., 2022; Bradley et al., 2022). InSAR calculates surface deformation for 80 × 90m2 areas using Sentinel-1 satellites to produce surface motion time series. Surface motion of peatland is mostly driven by the seasonal fluctuation in the water table causing swelling and shrinking of the peat substrate manifesting as an up-down motion (e.g., Howie and Hebda (2017)). In particular, the characteristics (e.g. timing and amplitude of seasonal peaks, overall trend) of these time series are indicative of the peatland condition (Bradley et al., 2022). This annual cycle of peatland displacement has been termed “bog breathing” (Ingram, 1983), and we expect a single peak and a single trough each year in the annual cycle for peatland in good condition (Bradley et al., 2022). The large volume of data means that current hands-on approaches to data analysis become computationally challenging as study sites increase in area, and so it is of interest to develop a more objective statistical/machinelearning method that would bring more consistency and efficiency to mapping peatland condition.

In this paper we develop statistical methodology for the analysis of InSAR data to assess peatland condition, and in particular we use Object Oriented Data Analysis (OODA) (Wang and Marron, 2007; Marron and Alonso, 2014; Marron and Dryden, 2022) which provides a framework for analysing data sets of complex objects, such as functions, images and shapes. OODA has strong connections to functional data analysis (Ramsay and Silverman, 2005), and indeed the underlying data objects in our study will be a set of functions at distinct spatial locations.

## 2 The Flow Country and OODA

## 2.1 The Flow Country Data

Covering approximately 4, 000 km2 of land in the Caithness and Sutherland counties of northern Scotland, the Flow Country is known for being the largest expanse of blanket peatland in Europe (Lindsay et al., 1988; Andersen et al., 2018) and the largest carbon store naturally occurring in the UK (Chapman et al., 2009). The remote nature of the Flow Country also serves as a refuge for many bird species (Lindsay et al., 1988). The current consideration to make the Flow Country a World Heritage site highlights the conservation importance of this area. Compared to other UK peatlands, the Flow Country peatlands remains in good condition overall, however evidence of past interference from land use changes over the last centuries and more recently, including peat cutting, drainage, burning and afforestation still remain. The preservation of the current peatland condition and the reversal of peatland degradation in this region is key for the UK to reduce carbon emissions from peatland.

Classifying peatland condition for the Flow Country will indicate which areas are to be targeted for conservation, preservation and restoration according to assigned probabilities. Based on local expert field knowledge, a diverse range of near-natural peatland conditions are captured by five sub-sites in the Flow Country (Figure 1), each roughly 10-15 km2 with unique environmental and management properties (Bradley et al., 2022). We assess peatland condition for these five sub-sites using InSAR time series between 12th March 2015 and 1st July 2019. Cross Lochs (58.39◦N, −3.94◦E) at 180 metres above sea level (m.a.s.l), Loch Calium (58.44◦N, −3.68◦E) at 120 m.a.s.l and Balavreed (58.38◦N, −3.50◦E) at 180 m.a.s.l have evidence of low levels of grazing. Cross Lochs and Balavreed consist of flat pool systems whilst Loch Calium has gentle slopes leading down into a central loch. Munsary (58.39◦N, −3.35◦E) at 100 m.a.s.l has been more intensely drained and grazed in the past. Finally, Knockfin (58.32◦N, −3.80◦E) at a much higher altitude (360 m.a.s.l) is an upland plateau with pool systems amongst wind-eroded peat islands, with past grazing and drainage. These peatland areas spanning a wide range of naturally occurring peatlands make them ideal for our analysis based on peatland surface motion.

The coupling between ecohydrological condition and motion of the peat surface (Mahdiyasa et al., 2022; Marshall et al., 2022) make the characteristic time series of surface motion measured by the InSAR technique highly suited to quantifying peatland condition (Alshammari et al., 2018; Bradley et al., 2022). The InSAR signals that measure surface deformation are from the European Space Agency Sentinel-1A and Sentinel-1B satellites and are processed by Terra Motion Limited (Sowter et al., 2013) to generate a peatland surface motion time series. The surface motion time series are measured at high spatial  $( 8 0 \times 9 0 \mathrm { m ^ { 2 } }$  units) and temporal (every 6-12 days) resolution across the UK. From 12th March 2015, the surface motion time series are every 12 days and an increase in resources with two satellites in operation enabled measurements to be taken every 6 days from 26th September 2016 until 1st July 2019 (Figure 2). The characteristics of these surface motion time series are indicative of the peatland condition. In total there are N = 9662 spatial locations in the five regions.

<span id="page-3-0"></span>Figure 1: Location of five peatland sub-sites in the Flow Country, Scotland (inset): Cross Lochs (1), Knockfin (2), Loch Calium (3), Balavreed (4) and Munsary (5). Map grid units in decimal degrees. Base map data: ©2022 Google. Base map imagery: ©2022 TerraMetrics.

## 2.2

## Initial OODA questions and answers

An initial part of OODA often involves asking a set of questions to guide the statistical analysis (Marron and Dryden, 2022). In particular we consider the following questions, and provide plausible answers.

## 1. “What are the data objects?”

The recorded data are noisy ground displacement time series observed each 6-12 days at a set of spatial locations (where each location is a pixel of area  $8 0 \times 9 0 \mathrm { m ^ { 2 } } ) .$  However, these are just partial observations of the underlying continuously moving surface. We choose to consider the idealized data objects as functions of continuous time located at discrete locations in space. It is natural to consider the peatland bogs as analogous to “breathing” continuously in time, at discrete locations in space. In order to estimate a smooth function of ground displacement at each location we fit a smoothing cubic spline.

## 2. “In what space do the objects lie?”

The idealized object space is a product of function spaces, since at each discrete location we have an underlying function (ground displacement as a function of time). To assess the timing of the annual peaks in the functions we will warp the functions using derivatives with respect to time, and so a suitable object space is the product space of absolutely continuous functions (which are differentiable almost everywhere).

From past studies (Bradley et al., 2022) an overall trend and the timing and amplitude of peak displacements are important for determining peat condition. The overall trend is estimated by fitting a second smoothing cubic spline, with much more smoothing so that the annual cycles are negligible. The de-trended ground displacement function (termed “oscillations”) is then obtained by subtracting the trend from the original smoothing spline. In Figure 2 we see some example surface motion time series in the left-hand column; in the middle column are the oscillations for these example locations; and in the right-hand column we see the trends of peatland motion for these examples. The rows of Figure 2 indicate example locations of (1st row) soft and wet peatland, (2nd row) drier, shrubby peatland and (3rd row) thin, modified peatland. For brevity we denote these types of peatland as “soft/wet”, “drier/shrubby” and “thin/modified” throughout the paper. It can be seen that the soft/wet peatland has larger amplitude oscillations with earlier timed peaks (in February), the drier/shrubby peatland has smaller amplitude peaks with later timed peaks (in October/November). The thin/modified peaks do not have a consistent structure of oscillations. The trend is more downward for the thin/modified peatlands whereas it is more flat for the soft/wet and drier/thinner peat here. Hence, the features of amplitude, timing and trend in these examples indicate potential features of interest.

## 4. “What methods will be used?”

The main method that will be used is Bayesian cluster analysis, using a Gaussian model for features based on oscillation amplitude, peak timing and trends. A prior smoothing model for the cluster labels is specified at each location, and the posterior distribution is obtained by Markov chain Monte Carlo simulation. The aim is to produce a map of the area, with estimated class labels indicating similar types of peatland condition, and in addition a measure of the uncertainty in the estimates.

These OODA questions have been answered over a sustained period by numerous interactions and collaborations with experts on peatland monitoring. The responses to the questions are developed further in the rest of the paper.

## 2.3 Pre-processing

To extract the smooth function for each peatland location, two cubic splines (Green and Silverman, 1993; Hastie et al., 2008) are fitted to each time series: one cubic spline for the overall trend and one for the trend and oscillations combined. Furthermore, fitting cubic splines to the data collected every 6-12 days also allows for interpolated daily data to be estimated and outliers to be smoothed over.

Consider the surface motion at each peatland location j for j = 1, . . . , N, where the observations at times  $t _ { i } \in [ a , b ] , i = 1 , \dots , L _ { j }$  are given by  $g _ { i j }$ . The smooth function  $f _ { j }$  is found by fitting a natural cubic spline which satisfies

˜fj = arginf fj i=1 Lj X (gij − fj (ti))2 + ω Z b a f j 00 (t) 2 dt,

where the minimization is over functions  $f _ { j }$  which are twice differentiable, and  $\omega \geq 0$ . There is a trade-off between the first term which is small for a function  $f _ j$  which closely matches

<span id="page-5-0"></span>Displacement (m) −0.06 −0.02 0.02 Displacement (m) (attr. osc) −0.012 −0.006 0.000 0.006 Displacement (m) (attr. trend) −0.06 −0.02 0.02

## (a) Example locations of soft/wet peatland.

Displacement (m) −0.06 −0.02 0.02 Displacement (m) (attr. osc) −0.012 −0.006 0.000 0.006 Displacement (m) (attr. trend) −0.06 −0.02 0.02

## (b) Example locations of drier/shrubby peatland.

Displacement (m) −0.06 −0.02 0.02 Displacement (m) (attr. osc) −0.012 −0.006 0.000 0.006 Displacement (m) (attr. trend) −0.06 −0.02 0.02

## (c) Example locations of thin/modified peatland.

Figure 2: Left: InSAR time series of peatland surface motion in the Flow Country from 12th March 2015 to 1st July 2019, centre: examples of oscillations, right: examples of trends of peatland surface motion. Time series in each row share oscillatory or trend features, found to be important from past studies. The rows indicate example locations of (1st row) soft/wet peatland, (2nd row) drier/shrubby peatland and (3rd row) thin/modified peatland.

 $g _ { i j }$  at each time  $t _ { i }$  according to their Euclidean distance, and the latter term penalizes for the smoothness of function  $f _ { j }$  in the interval  $[ a , b ]$  , where  $\omega$  is a smoothing parameter. The cubic smoothing spline enables us to estimate  $\tilde { f } _ { j }$  daily.

For the surface motion time series in the Flow Country sub-sites, we smooth the function between 12th March 2015 (t1) and 1st July 2019 (t202), where for all locations Lj = 202 is the number of time points we have measurements for with either 6 or 12 day spacings.

The choices of smoothness penalty parameter  $\omega$  were made by experimenting with data at many locations. An example of the estimated smooth functions for the oscillations and trends is given in Figure 3. We use the smooth.spline command in R with parameter spar, which is a monotonic function of ω. When spar = 0.7 the estimated function fj (Figure 3a) captures the annual oscillations combined with an overall trend. When  ${ \mathfrak { s p a r } } = 1$  the estimated function  $f _ { j }$  estimates the overall trend for each function  $j$  (Figure 3b) without the annual oscillations. The difference between the two smoothed functions gives the de-trended oscillations attributed to bog breathing (Figure 3c). The smoothed functions of the oscillations and trends will be used throughout, and further examples can

<span id="page-6-0"></span>

| Displacement (m) 0.000 0.005 0.010 0.015 0.020 |      |           | Displacement (m) | 0.000 0.005 0.010 0.015 0.020 |                |     |           | Displacement (m) (attr. osc) −0.002 −0.001 0.000 0.001 0.002 |      |           |           |
|------------------------------------------------|------|-----------|------------------|-------------------------------|----------------|-----|-----------|--------------------------------------------------------------|------|-----------|-----------|
|                                                | 2015 | 2016 2017 | 2018 2019        |                               | 2015 2016 2017 |     | 2018 2019 |                                                              | 2015 | 2016 2017 | 2018 2019 |
|                                                |      | (a)       |                  |                               |                | (b) |           |                                                              |      | (c)       |           |

Figure 3: Example of a smoothed peatland surface motion time series. (a) small level of smoothing with spar = 0.7 to capture trends and oscillations combined, (b) large level of smoothing with spar = 1 to capture the overall trend, (c) oscillations extracted once the trend has been removed.

be seen in Figure 2. Note that we estimate the oscillation plus trend, and trend separately. An alternative approach is to estimate the seasonal and trend components simultaneously allowing for warping, which is the approach considered by Tai et al. (2017).

Since interest lies in the rise and fall of surface motion within the time series itself, the gradient function of the trend is used for the following analysis. The gradient accentuates features interrupting the constant rate accumulation/degradation of peatlands, such as their response to extreme weather events and restoration.

## 2.4 Square root velocity functions

Recall that the OODA approach has led to the data being treated as functions at discrete spatial locations. Functional data analysis (Ramsay and Silverman, 2005; Srivastava and Klassen, 2016) provides a powerful statistical framework to analyse data as functions of time, where possible warping of the time axis may be needed to register similar features of curves. In our case, functional data analysis allows us to capture the variability in peak timing as well as variability in the amplitude of both the oscillations and the trend gradients. This involves matching each peatland surface motion component to another function by time warping to minimise a distance metric such as the  $L _ { 2 }$  distance. A popular method for warping functions involves first converting to their respective square root velocity function (SRVF) (Srivastava et al., 2011b,a). As well as performing well in a wide variety of applications and being straightforward to calculate, the method has appealing theoretical properties. In particular the L2 distance between the SRVFs is equivalent to an elastic

metric which is right invariant under simultaneous warping of both functions.

Without loss of generality, time points t are assumed to lie in [0, 1] (Srivastava et al., 2011a). For each  $j \in \{ 1 , . . . , N \}$  , suppose the continuous function  $f _ j$  is defined by  $f _ j$  :  $[ 0 , 1 ] \to \mathbb { R }$  and the square-root velocity function (SRVF)  $q _ { j } : [ 0 , 1 ] \to \mathbb { R }$  of  $f _ { j }$  is given by

| qj (t) = q fj   ˙f(t)  (t) | (1) |
|----------------------------|-----|
|----------------------------|-----|

when  $| f _ { j } ( t ) | \neq 0$  and  $0$  otherwise, where  $f _ { j }$  is the derivative of  $f _ { j }$  (Srivastava et al., 2011a). Then the warping function  $\gamma _ { j } \in \Gamma$  is chosen by minimising the Euclidean distance between  $q _ { j }$  and a template square-root velocity function  $q ^ { * }$  , with a penalty placed on how far the warping function  $\gamma _ { j }$  is from the identity:

<span id="page-7-1"></span>
$$\hat { \gamma } _ j = \arcsin \left \| q ^ * - ( q _ j \circ \gamma _ j ) \sqrt { \gamma _ j } \right \| _ 2 ^ 2 + \lambda \left \| 1 - \sqrt { \gamma _ j } \right \| _ 2 ,$$

where  $\lambda \geq 0$  and the  $L _ { p }$  norm is  $\| f \| _ { p } = \{ \int _ { 0 } ^ { 1 } f ( t ) ^ { p } d t \} ^ { 1 / p } , \, p \geq 1 .$  Being a popular choice for penalization (Srivastava and Klassen, 2016), the penalty placed on the warping function is based on the squared  $L _ { 2 }$  distance between the first-order derivative of the warping function γj and 1, and so this captures the distance to the identity warp (where there is no warping). We denote the  $j ^ { t h }$  registered function to the template  $q ^ { * }$  as  $\tilde { q } _ { j } ,$  where

<span id="page-7-0"></span>
$$\tilde { q } _ j = ( q _ j \circ \hat { \gamma } _ j ) \sqrt { \frac { \gamma } { 7 } } , \quad j = 1 , \dots , L . \quad ( 3 )$$

In our context, the functions to be registered will be oscillation and trend components of the peatland surface motion time series transformed to their SRVF representations. For the oscillations, this will extract the variability in peak timing, captured by γj , from the variability in peak amplitude, captured by  $\tilde { q } _ { j }$  from (3).

In practice, the function  $f _ { j } , \, j \in \{ 1 , . . . , L \} ,$  is obtained by smoothing the raw data to give estimated values at discrete daily time points  $\{ 1 , . . . , 1 5 7 3 \}$  , with  $t = 1$  being the 12th March 2015 and t = 1573 being the 1st July 2019. To improve computational efficiency, each SRVF is sub-sampled at every 20th day when computing the warping and distances. Examples of the  $f _ { j }$  for oscillation and trend functions are seen in Figure 2 displayed at daily time points.

The warping penalty, i.e. the second term of Equation (2), restricts the level of warping permitted to closely match each component of peatland surface motion to their respective reference functions. This allows for some movement in the timings but avoids over-warping to depict the reference functions exactly, which may no longer represent the features in the original function (Wu and Srivastava, 2011). Recall that we expect one cycle each year, and over-warping can manifest itself by squeezing together peaks should more than one peak occur annually in the oscillation function. We choose  $\lambda = 0 . 1$  to fulfil the trade-off between over-warping to the reference function and negligible warping.

In order to find the warping function associated to each registered function, a choice needs to be made for the reference function q ∗ . For the oscillations, we use a sinusoidal wave with peaks occurring in the middle of astronomical spring every year and troughs appearing in the autumn (Figure 4a). According to the individual warping functions,

<span id="page-8-0"></span>

| Displacement (m) (attr. osc) −1.5 −1.0 −0.5 0.0 0.5 1.0 |  | Gradient (attr. trend) −1.0 −0.5 0.0 0.5 1.0 |                              |
|---------------------------------------------------------|--|----------------------------------------------|------------------------------|
| 2015 2016 2017 2018 2019 (a)                            |  |                                              | 2015 2016 2017 2018 2019 (b) |

Figure 4: (a) standardized sinusoidal template with peaks at the middle of astronomical spring (roughly 5th May) and troughs at the middle of autumn (roughly 5th November), (b) standardized trend gradient mean.

registering to peaks in spring will split those peaking in winter, indicative of soft/wet peatlands, and those peaking in summer, indicative of drier/shrubby peatlands responding to hydrological conditions (Bradley et al., 2022). Warping functions used to register to the reference function can be found using pair\_align\_functions in the R package fdasrvf (Tucker et al., 2013; Tucker, 2021). The corresponding registered SRVFs can be found by first converting each function to their SRVF using f\_to\_srvf, then warping the SRVF according to the warping function already found using warp\_q\_gamma. These functions are also included in the R package fdasrvf.

Since little is known about the overall trend for peatlands except there should be very little difference in the timing of the trends within the region, we take the template to be the arithmetic mean of the set of smooth trend gradients,  $q ^ { * } = \sum _ { j = 1 } ^ { n } q _ { j } / N$  (Figure 4b) and do not consider warping.

## 2.5 Distance measures

Registering each peatland surface motion time series oscillation function to the sinusoidal wave resulted in two functions: the warping function reflecting the difference in timing between the peatland oscillations and the sinusoidal wave and the registered oscillations once the difference in timing has been removed. A similar pair of functions is found for the gradient trends but using the arithmetic mean as the reference function. To classify peatland condition, we look to cluster the peatland locations according to measures computed based on these four functions (three for the oscillations, one for the gradient trends) by comparing each warping function to the identity warping function and comparing each

registered function to their respective reference function once standardized in q-space.

The first measure (oscillation amplitude distance) is the  $L _ { 1 }$  distance between the registered oscillation function and the sinusoidal wave once standardized in q-space which captures how peat reacts to water storage change (Roulet, 1991; Waddington et al., 2010). In order to provide comparable distances over the region each SRVF is standardized to have mean zero and standard deviation 1. An example of a curve, its warp to the template, and the respective standardized SRVF functions is given in Figure 5.

The second measure (oscillation warp distance) and third measure (oscillation warp indicator) capture the differences in timing between the oscillation functions and the sinusoidal wave with peaks in the spring, related to peatland ecohydrology (Alshammari et al. (2020); Tampuu et al. (2020)). The warp distance assesses the amount of warping required (Figure 6) using  $L _ { 1 }$  distance. The warp indicator captures whether the timing of the original peatland surface motion function is ahead, behind or approximately the same as that in the sinusoidal wave. In Figure 6 we see the estimated warp function and the identity warp  $\gamma _ { i d } ( t ) = t$  ; the warp distance is the hatched area and the warp indicator is the integral of the distance of all points above identity warp.

The fourth measure (trend gradient amplitude distance) measures how far the trend gradient SRVF is from the mean trend gradient SRVF, and we use  $L _ { 2 }$  distance so that large departures have more weight.

<span id="page-10-0"></span>

| Displacement (m) (attr. osc) −2 −1 0 1 2 |              |           |
|------------------------------------------|--------------|-----------|
| 2015                                     | 016 2017 (a) | 2018 2019 |

q(t)

−2 −1 0 1 2 201 016 2019

(b)

Figure 5: (a) the warped oscillations (black solid line) from the original oscillations (grey solid line) to the sinusoidal wave (black dashed line) in the original function space. (b) the warped SRVF (black solid line) from the original SRVF (grey solid line) to the SRVF representation of the sinusoidal wave (black dashed line). The distance measure is calculated between the SRVFs of the sinusoidal wave and the warped oscillations (vertical solid black lines). The L1 norm is taken between the two functions. All functions have been standardized.

<span id="page-11-0"></span>

2015 2016 2017 2018 2019

+1

| 2015 | 2016 | 2017 | 2018 | 2019 |
|------|------|------|------|------|
|------|------|------|------|------|

Figure 6: Warping function (black solid line) to register the time series to the sinusoidal wave, where the identity warping function (black dotted line) represents no warping. The warp distance measure (Table 1) calculates the distance between the identity warping function and the warping function to register the time series. This determines the extent to which the timing of the oscillations differ. The warp indicator measure (Table 1) indicates whether the registered oscillation function is ahead or behind the timing of the sinusoidal wave. For each time point where the timing is behind, add one. For each time point where the timing is ahead, add zero.

<span id="page-11-1"></span>

|                 | Oscillations       |                                                                |   |          |
|-----------------|--------------------|----------------------------------------------------------------|---|----------|
| 1               | Amplitude distance | (qosc sd(˜) − µ(qosc)) − (q osc sd( − µ(q ∗ ) osc))            | 1 | Figure 5 |
| 2               | Warp distance      | γid − γˆ  1                                                    |   | Figure 6 |
| 3               | Warp indicator     | I(γid < γˆ)  1                                                 |   | Figure 6 |
| Trend gradients |                    |                                                                |   |          |
| 4               | Amplitude distance | (qtre − µ(qtre)) − (q tre ∗ − µ(q tre)) ∗ sd(qtre) sd(q tre) ∗ |   |          |

Table 1: Distance measures based on the registered and warping functions for the oscillations and the registered functions for the trend gradients.

Table 1 gives details of each equation to compute each measure. The oscillation amplitude distances are calculated using the  $L _ { 1 }$  norm. This will not penalise a peatland surface motion function as a result of our choice of timing of the peaks of the sinusoidal wave as much as if the  $L _ { 2 }$  norm was used. The same applies for the warp distance measure for the oscillations.

Clustering can now be directly applied to these four measures for the peatland surface motion time series using a common clustering algorithm such as k-means clustering or

hierarchical clustering using Ward’s method (Ward, 1963). However, these clusters will not account for the spatial dependency between neighbouring peatland locations; an observed site is more likely to be in the same cluster as another one within its vicinity. To incorporate spatial dependency, we use a Bayesian framework for clustering.

## 3 Bayesian cluster and uncertainty analysis 3.1 Likelihood and prior distributions

Our aim is to carry out cluster analysis so that each peatland location can be assigned to one of several conditions, and also to provide a measure of uncertainty for cluster membership. Since the peatland conditions are expected to be similar in nearby locations we include a spatial prior that encourages nearby locations to be similar.

Let N be the number of peatland locations, K be the number of clusters and D be the number of measures used in our clustering. We assume the distribution of the features for the  $j ^ { t h }$  peatland location,  $j \in \{ 1 , . . . , N \}$  , given membership of cluster  $i , \, i \in \{ 1 , . . . , K \} ,$  is a D-dimensional multivariate Normal distribution with mean vector  $\boldsymbol { \mu } _ { i } \in \mathbb { R } ^ { D }$  and shared cluster variance matrix  $\sigma ^ 2 \boldsymbol { I } _ D , \sigma ^ 2 \in \mathbb { R } ^ +$  , with log density

$$\log p ( \mathbf { X } _ j | Z _ j = i , \mu _ i \sigma ^ 2 ) = - \frac { D \log ( 2 \pi \sigma ^ 2 ) } { 2 \sigma ^ 2 } - \frac { 1 } { 2 \sigma ^ 2 } ( \mathbf { X } _ j - \mu _ i ) ^ T ( \mathbf { X } _ j - \mu _ i ) .$$

In this paper, N = 9662 for the number of peatland locations in the five sub-sites in the Flow Country, D = 4 for the four measures used in the clustering and the number of clusters is fixed to be K = 3 to account for the expected types of soft/wet, drier/shrubby and thin/modified peatland observed in the examples of Figure 2.

To take account of spatial dependency between neighbouring peatlands, we place a Potts prior on the cluster assignment for peatland location j depending on its neighbours  $h$  in the neighbourhood  $\delta j$  (Besag, 1986)

log p(Zj = i) = η |δj| hδ X I(Zh = i) + constant, (5)

where  $\eta \geq 0$  is a fixed parameter determining how much influence the neighbours have in the analysis scaled by  $| \delta j |$  , the number of neighbours in the neighbourhood  $\delta j$ . For an observation  $h$  to belong in the neighbourhood  $\delta j$  of observation  $j , \, h$  must be within a specified radius from location  $j$ . Rescaling  $\eta$  to account for how many observations are within the neighbourhood keeps the balance between how much comes from the data and how much comes from the neighbours, such as those on the edge of the regions. In our context, peatlands considered in the neighbourhood of a single peatland location will be in the surrounding circular area of radius 0.00157 according to their latitude and longitude, on average containing 7 neighbouring peatlands in the neighbourhood. Furthermore, fixing  $\eta = 0 . 9$  is appropriate for the Flow Country data to make the trade-off between the spatial dependence of neighbouring peatlands and clustering according to the four features.

 $\log p ( \mathbf { X } , \mathbf { Z } | \boldsymbol { \mu } _ 1 , \dots , \boldsymbol { \mu } _ K , \sigma ^ 2 ) = \text { c o n s t a n t } - \frac { D N } { 2 } \log \left ( \sigma ^ 2 \right )$   $+ \sum _ { j = 1 } ^ N \sum _ { i = 1 } ^ K I ( Z _ j = i ) \left [ - \frac { 1 } { 2 \sigma ^ 2 } ( X _ j - \mu _ i ) ^ T ( X _ j - \mu _ i ) + \frac { \eta } { | \delta | } \sum _ { k \in J } I ( Z _ k = i ) \right ] .$  j =1 X i= X

Since little is known about the cluster centres  $\boldsymbol { \mu } _ i \in \mathbb { R } ^ D$  ,  $i \in \{ 1 , . . . , K \}$  , the prior for each cluster centre  $\boldsymbol { \mu } _ i$  is assumed to be a uniform distribution on a  $\mathbb { R } ^ D$  hypercube with boundaries defined by the minimum and maximum values of each measure, log  $p ( \boldsymbol { \mu } _ { i } ) =$  constant. This is absorbed into the overall constant term. Finally, for  $\sigma ^ 2 \in \mathbb { R } ^ +$  in the shared cluster variance matrix  $\sigma ^ 2 \boldsymbol { I } _ D$  , to avoid clusters mixing by favouring smaller values for  $\sigma ^ 2$  and the added convenience of working with a conjugate prior,  $\sigma ^ { 2 }$  is assumed to be distributed according to an inverse Gamma distribution,  $\log p ( \sigma ^ 2 ) = - ( \alpha + 1 ) \log ( \sigma ^ 2 ) - \beta / \sigma ^ 2$  , where  $\alpha \in \mathbb { R } ^ { + }$  and  $\beta \in \mathbb { R } ^ { + }$  are fixed. For large  $N$  and non-trivial  $K > 1$  , the choices for  $\alpha$  and  $\beta$  have negligible influence. Commonly used for variance parameters, these are set to be  $\alpha = \beta = 0 . 0 0 1$  (Spiegelhalter et al., 2004; Gelman, 2006).

After incorporating prior beliefs of the parameters in the mixture model, the log joint posterior distribution is

<span id="page-13-0"></span> $\log p ( \mathbf { X } , \mathbf { Z } | \mathbf { \mu } _ 1 , \dots , \mu _ K , \sigma ^ 2 ) + \log p ( \boldsymbol { \mu } _ 1 , \dots , \mu _ K , \sigma ^ 2 ) = - \frac { D N } { 2 } \log \sigma ^ 2 - ( \alpha + 1 ) \log \sigma ^ 2 - \frac { \beta } { \sigma ^ 2 }$   $+ \sum _ { j = 1 } ^ N \sum _ { i = 1 } ^ K I ( Z _ j = i ) \left [ - \frac { 1 } { 2 \sigma ^ 2 } ( \boldsymbol { X } _ j - \boldsymbol { \mu } _ i ) ^ T ( \boldsymbol { X } _ j - \boldsymbol { \mu } _ i ) + \frac { \eta } { | \delta | } \sum _ { k \in [ j ] } I ( \boldsymbol { Z } _ { k = i j } ^ 2 I ( \mathcal { Z } _ k = i ) \right ] + \cosh t \quad ( 6 )$  j which is then used to sample from the marginal distribution for each parameter in the model: cluster assignments  $Z _ { j }$  for  $j = 1 , . . . , N ,$  cluster means  $\boldsymbol { \mu } _ { i }$  for  $i = 1 , . . . , K$  and  $\sigma ^ { 2 }$  in the shared cluster variance matrix.

## 3.2 Gibbs sampling

Once initial clusters have been formed using Ward’s clustering algorithm (Ward, 1963), a Gibbs sampler (Geman and Geman, 1984) is constructed based on the four measures used for clustering and incorporates the spatial dependency of neighbouring peatlands, enabling samples to be generated from the marginal posterior distributions for the cluster centres and cluster labels.

There are actually three Gibbs steps in each iteration.

1. Cluster assignments: for the  $j ^ { t h }$  observation, log  p  Zj |Z−j , X, µ1 , ..., µK, σ2   $= \sum _ { i = 1 } ^ K I ( Z _ j = i ) \left [ - \frac { 1 } { 2 \sigma ^ 2 } ( X _ j - \mu _ i ) ^ T ( X _ j - \mu _ i ) + \frac { \eta } { | \delta | } \sum _ { k = 0 } I ( Z _ k = i \right ] ,$  i=1 X K + constant

and therefore,  $Z _ j | \text { r e s t } \sim \text { M u l t i n o m i a l } ( P ( Z _ j = 1 ) , . . . , P ( Z _ j = i ) , . . . , P ( Z _ j = K ) ) .$ 

This is repeated for each observation j in a randomised order resampled each time a cycle of the Gibbs sampler has been run.

2. Cluster means: Once all cluster labels have been updated, next the cluster means of these are updated for each cluster  $i , \, i = 1 , . . . , K$ . With the number of observations  $n _ { i }$  in cluster  $i ,$ 

$$\log ( p ( \mu _ i | X , Z , \sigma ^ 2 ) ) = - \frac { n _ i } { 2 \sigma ^ 2 } \left ( \mu _ i ^ T \mu _ i - \frac { 2 } { n _ i } \mu _ i ^ T \sum _ { j \in \Omega } X _ j + \frac { 1 } { n _ i } \sum _ { j \in \Omega } X _ j ^ T \mathbf { X } _ j \right ) + \cot \alpha$$

the log marginal distribution of  $\boldsymbol { \mu } _ { i }$  is a multivariate Normal distribution

$$\mu _ t \sim N \left ( \frac { 1 } { n _ { i j } } \sum _ { j = 0 } X _ { j j } , \frac { \sigma ^ 2 } { n _ { i j } } I _ { D } \right ) .$$

3. Cluster variance: The final step of the Gibbs sampler is to update the shared cluster covariance matrix  $\sigma ^ { 2 } \boldsymbol { I } _ { D }$  using the log marginal distribution for  $\sigma ^ { 2 } ,$ 

$$\log \left ( p ( \sigma ^ 2 | \boldsymbol { X } , \boldsymbol { Z } , \boldsymbol { \mu } _ 1 , . . . , \boldsymbol { \mu } _ K ) \right )$$

$$= - \left ( \frac { D N } { 2 } + \alpha + 1 \right ) \log \left ( \sigma ^ 2 \right ) - \frac { \beta } { \sigma ^ 2 } - \frac { 1 } { \sigma ^ 2 } \sum _ { i = 1 } ^ N \sum _ { i = 1 } ^ K \sum _ { i = 1 } ^ K \frac { I ( Z _ j - i ) } { 2 } ( X _ j - \mu _ i ) ^ T ( X _ j - \mu _ i )$$

+ constant

i.e. an inverse Gamma distribution,

$$\sigma ^ 2 \sim \text { I G } \left ( \frac { D N } { 2 } + \alpha , \beta + \sum _ { j = 1 } ^ N \sum _ { i = 1 } ^ K \sum _ { i = 1 } ^ K \frac { J ( Z _ j - i ) } { 2 } ( X _ j - \mu _ i ) ^ T ( X _ j - \mu _ i ) \right ) .$$

The Gibbs sampler is repeated  $T$  times to get parameter samples for  $Z _ { j }$  for  $j = 1 , . . . , N ,$   $\boldsymbol { \mu } _ { i }$  for  $i = 1 , . . . , K$  and  $\sigma ^ { 2 }$  which approximately come from the joint posterior distribution in Equation (6), and their respective marginal distributions. For the cluster allocations Z\_{j,  $j = 1 , . . . , N ,$  the approximation to the posterior distribution for  $Z _ { j }$  allows for probabilities of belonging to each cluster to be found and which cluster each j is likely to be assigned to, i.e. the maximum a posteriori (MAP) estimate. We shall also look at the means of the approximate posterior distributions for the cluster centres to assess what each cluster may represent.

## 3.3 Posterior Inference

We carry out Markov chain Monte Carlo simulation using the multinomial, Gaussian and inverse gamma Gibbs steps, and after many iterations the values of the chain will be (approximate) dependent samples from the posterior distribution. Trace plots are used to

identify an appropriate burn-in period, with the remainder of the simulated values used for inference.

The clustering is estimated by using the maximum a posterior (MAP) estimate, which is the labelling that gives the largest posterior density. In addition we estimate the probability of each location j being in cluster k by observing the proportion of time that that cluster label spends in each cluster after a burn-in period.

The results will be displayed graphically using a map of the MAP clusters, and individual maps for the probability of the location being in each cluster.

Note that there is a potential for label switching between the clusters, and hence it may be necessary to post-process the MCMC output using an appropriate loss function for the labels.

## 4 Results

We run the MCMC chain for 160,000 iterations and inspect trace plots of the parameters. For these data the burn-in period seems very short and the chains mix well quickly, but being cautious we take 10,000 as the burn-in period leaving 150,000 observations for the sample. We take every 5th sample to reduce dependency between the samples, which leaves 30,000 samples to base our analysis on. Plots of the sample paths can be found in Appendix A.

The posterior means for each cluster mean  $\mu _ { j }$  are given in Figure 7. These posterior means help us to identify the type of peatland which is expected in each cluster. The posterior mean indicated by the blue density and red density have similar amplitude distances on average for oscillations and trend gradient, but the timing measure by the warp indicator is clearly very different with the blue density being earlier in the year than the sine template peak at 05 May, and the red density being later in the year after 05 May. Hence the blue density cluster is indicative of soft/wet peatlands, whose peaks occur in winter due to hydrological recharge following the growing season (Alshammari et al., 2020). The red density cluster, with later peaks, is indicative of drier/shrubby peatlands. The gradient trends for the red density cluster are similar to those in the blue density cluster, both being close to the arithmetic mean and similar long-term change in peatland depth.

The posterior mean of the cluster represented by the white density has a large oscillation amplitude distance suggesting that regardless of how much warping is applied to the oscillations, the oscillations will not closely resemble the sinusoidal wave. The warping indicator is quite close to zero and the warp distance is small suggesting that warping will rarely achieve oscillations close to the sinusoidal wave and so there is little warping to avoid further penalization. There is a very large trend gradient amplitude distance, and so the trend gradient is far from the mean for the region. This cluster is indicative of thin/modified peatlands. Examples for each class can be found in the Figure 2.

Samples approximately drawn from the posterior distribution for the cluster labels are also found from the Gibbs sampling scheme. For each of the N = 9662 peatland locations, the proportion of samples assigned to each cluster will be the probability of being assigned to that peatland type. We also find the maximum a posteriori (MAP) estimate, the peatland type with the highest probability, for each peatland location. For Balavreed, one of the five sub-sites in the Flow Country, the MAP estimates and the corresponding probabilities for

<span id="page-16-0"></span>

Cluster centre

distance (oscillation) Warp distance Warp indicator Amplitude distance (trend)

Figure 7: Violin plots of the posterior means for each of the cluster centres. From the positioning of the posterior means, the blue density represents soft/wet peatland, the red density represents drier/shrubby peatland and the white density represents thin/modified peatland.

each peatland type are plotted in Figure 8. The plots for the remaining four sub-sites can be found in Appendix B. From extensive expert knowledge and observations that we have of the Flow Country, the identified regions of soft/wet peatlands, drier/shrubby peatlands and thin/modified peatlands, according to the MAP estimates, are very plausible.

## 5 Discussion and conclusions

Our analysis of peatland surface motion between 12th March 2015 and 1st July 2019 from InSAR data of five sub-sites in Flow Country identified areas of soft/wet, drier/shrubby and thin/modified peatland. Areas identified as thin/modified with a high level of certainty can be earmarked for future restoration and monitored in the meantime. Identified areas of soft/wet and drier/shrubby peatlands must be protected to continue to act as a carbon sink. The areas identified are sensible from ground observations whilst time and expense of conducting field studies are saved. Additionally, this method is far less computationally demanding for larger areas compared to previous methods to assess peatland condition (Bradley et al. (2022)).

The first part of the method involved constructing measures based on distances between the registered oscillations and an oscillatory template and the trend gradients and a trend template. To register the oscillations, a reference function was required to base our analysis on. From expert knowledge of peatlands, we used a sinusoidal template with peaks in the middle of astronomical spring and troughs in the middle of autumn which is known to be midway between distinct types of peat: shrubby marginal peats peak in late summer early autumn and soft wet sphagnum peaks in mid winter. It would be unusual for the peatland surface motion to be exactly represented by this wave once warped, nevertheless we would

<span id="page-17-0"></span>Figure 8: (a) Maximum a posteriori estimate for peatland condition in Balavreed, one of the five sub-sites in the Flow Country. Blue is indicative of soft/wet peatland, red is indicative of drier/shrubby peatland and white is indicative of thin/modified peatland. (b) probability of drier/shrubby peatland, (c) probability of soft/wet peatland, (d) probability of thin/modified peatland (here black is high probability and white low probability). Base map data: ©2022 Google. Base map imagery: ©2022 CNES/Airbus, Getmapping plc, Landsat/Copernicus, Maxar Technologies.

expect something close to this for the warped versions of the soft/wet and drier/shrubby peatlands due to the hydrological recharge of the shrubs in the dry peatlands during the summer growing season and the soft/wet peatlands during the winter.

To find the peatland oscillation motion attributed to the peat substrate and not the motion from the underlying hydrology, it would be useful to gather precipitation data for the area and incorporate this into our preconception of the local oscillations for specific years.

An alternative approach, which would avoid selecting the reference function, is to take the reference function as the Karcher mean (Srivastava et al., 2011b) of the set of oscillation SRVF functions. However some concerns include the influence non-oscillatory regions such as the thin/modified peat, and also the effect of outliers.

We restricted the level of warping for the oscillations using smoothness penalty  $\lambda =$  0.1 to allow peak timing to be shifted, at most, approximately half a year. It would be

unreasonable to suggest the timing between two peatland surface motion time series differed by over half a year since we expect the oscillatory cycle to repeat annually. Further work could entail switching to a Bayesian approach for functional data analysis (Cheng et al., 2016) and putting a prior such as half-Cauchy on 1/λ to favour larger levels of λ.

In addition to the oscillations, our analysis is also based on the trend gradients, where we chose to not include any warping. Little is known about the trends in the region except that there should be very little difference in the timing of the trends. Hence there is very little difference between taking the arithmetic mean or the Karcher mean as the reference function, but finding the Karcher mean is far more computationally demanding.

One important question is whether the OODA part of our method, based on the five sub-sites in the Flow Country, can be extended to other regions. These sites were selected because they contained varied blanket peatland conditions in a near-natural state. For other regions, the underlying analysis of the oscillations based on a fixed sinusoidal template can be transferred. The overall trend was based on the arithmetic mean of the trend gradients of the surface motion time series in the five sub-sites. The speed at which the overall trend declines within these regions increases until late 2017, where it continues to rapidly decrease at the same pace. This could be a result of extreme weather events during 2017 and 2018 from which the peatland has yet to recover (Fenner and Freeman, 2011; Stirling et al., 2020; Undorf et al., 2020). If the trend gradients were included in the clustering, a different region, which may not have exhibited such weather events, with different trend gradients would be classed as degraded when compared to the Flow Country. Topography, climatology and geography of a landscape can all influence peatland surface motion. A potentially fruitful area of research work would be to study different sites with varied peatland conditions, climate and topography and compare their means.

The second part involved clustering according to the distance measures based on the oscillations and the trend gradients. We fixed the number of clusters in this paper to be K = 3, to reflect our knowledge of the peatlands largely consisting of soft/wet peatlands, drier/shrubby peatlands and thin/modified peatlands. If we were to move to a different region, those which have a significantly different trend gradients may be classed as thin/modified, although they may still contain the oscillatory behavior found in soft/wet or drier/shrubby peatlands. A potentially fruitful area of work would be to investigate the number of clusters, either by penalizing for the number of clusters included or creating a tree structure, by first classifying according to trend gradients followed by classifying according to oscillations. Penalization can be incorporated as a Poisson or Gamma prior placed on the number of clusters in the MCMC sampler when smoothing to account for neighbours.

Another interesting question, which is beyond the scope of the present paper, is to assess the peatlands’ response to restoration by examining the behavior of the function before restoration and the behavior afterwards. Testing the success of restoration would instead require a sliding window approach to find if and when the functional behavior changes. In addition to restoration success, a sliding window would allow peatland condition to be assessed through time. If we continue to use a sinusoidal wave as the template for the oscillations and cluster according to the measures inside the sliding window, the changepoint could be identified as the point where the peatland type probabilities significantly change. This would not only enable reflection on the success of past restoration, it would also indicate best restoration practices for varied types of peatland environments, to support

future action.

We have provided a new method for the analysis of environmental time series which would also be appropriate in many more general applications, such as monitoring ocean temperatures, ENSO, phenology, and gas emissions, where seasonal cycles and trends are present. Using the same Object Oriented Data Analysis approach to building appropriate methodology is anticipated to be a valuable approach in such applications.

## Acknowledgements

This work has been funded by the Natural Environment Research Council (NERC), grant number NE/T010118/1, as part of the project “Developing a statistical methodology for the assessment and management of peatland (StAMP)” in the Landscape Decisions Programme. Roxane Andersen is also supported by a Leverhulme Leadership Award (RL-2019- 002).

<span id="page-19-7"></span><span id="page-19-6"></span><span id="page-19-5"></span><span id="page-19-4"></span><span id="page-19-3"></span><span id="page-19-2"></span><span id="page-19-1"></span><span id="page-19-0"></span>

## References

Alshammari, L., Boyd, D. S., Sowter, A., Marshall, C., Andersen, R., Gilbert, P., Marsh, S., and Large, D. J. (2020). Use of Surface Motion Characteristics Determined by InSAR to Assess Peatland Condition. Journal of Geophysical Research: Biogeosciences, 125(1):1– 15. Alshammari, L., Large, D. J., Boyd, D. S., Sowter, A., Anderson, R., Andersen, R., and Marsh, S. (2018). Long-term Peatland Condition Assessment via Surface Motion Monitoring Using the ISBAS DInSAR Technique over the Flow Country, Scotland. Remote Sensing, 10(7):1–24. Andersen, R., Cowie, N., Payne, R. J., and Subke, J. A. (2018). The Flow Country Peatlands of Scotland. Mires and Peat, 23:1–2. Andersen, R., Farrell, C., Graf, M., Muller, F., Calvar, E., Frankard, P., Caporn, S., and Anderson, P. (2017). An overview of the progress and challenges of peatland restoration in Western Europe. Restoration Ecology, 25(2):271–282. Bain, C. G., Bonn, A., Stoneman, R., et al. (2011). IUCN UK Commission of Inquiry of Peatlands. Technical report, IUCN UK Peatland Programme, Edinburgh. Besag, J. (1986). On the Statistical Analysis of Dirty Pictures. Journal of the Royal Statistical Society: Series B, 48(3):259–302. Bradley, A., Andersen, R., Marshall, C., Sowter, A., and Large, D. J. (2022). Identifcation of typical ecohydrological behaviours using InSAR allows landscape-scale mapping of peatland condition. Earth Surface Dynamics, 10:261–277. Chapman, S. J., Bell, J., Donnelly, D., and Lilly, A. (2009). Carbon stocks in Scottish peatlands. Soil Use and Management, 25(2):105–112.

Cheng, W., Dryden, I. L., and Huang, X. (2016). Bayesian registration of functions and curves. Bayesian Analysis, 11(2):447–475. DBEIS (2019). Final UK greenhouse gas emissions national statistics. Technical report, Department for Business, Energy & Industrial Strategy, available at www.data.gov.uk/dataset/9568363e-57e5-4c33-9e00-31dc528fcc5a/ final-uk-greenhouse-gas-emissions-national-statistics. Evans, M. and Lindsay, J. (2010). Impact of gully erosion on carbon sequestration in blanket peatlands. Climate Research, 45(1):31–41. Fenner, N. and Freeman, C. (2011). Drought-induced carbon loss in peatlands. Nature Geoscience, 4:895–900. Gelman, A. (2006). Prior distributions for variance parameters in hierarchical models. Bayesian Analysis, 1(3):515–533. Geman, S. and Geman, D. (1984). Stochastic Relaxation, Gibbs Distributions, and the Bayesian Restoration of Images. IEEE Transactions on Pattern Analysis and Machine Intelligence, 6:721–741. Grayson, R., Holden, J., and Rose, R. (2010). Long-term change in storm hydrographs in response to peatland vegetation change. Journal of Hydrology, 389(3–4):336–343. Green, P. J. and Silverman, B. W. (1993). Nonparametric Regression and Generalized Linear Models: A roughness penalty approach. Chapman and Hall, New York. Hastie, T., Tibshirani, R., and Friedman, J. (2008). The Elements of Statistical Learning: Data Mining, Inference, and Prediction. Springer, New York. Howie, S. A. and Hebda, R. J. (2017). Bog surface oscillation (mire breathing): A useful measure in raised bog restoration. Hydrological Processes, 32:1518–1530. Ingram, H. (1983). Hydrology. mires: swamp, bog, fen and moor-general studies. Ise, T., Dunn, A. L., Wofsy, S. C., and Moorcroft, P. R. (2008). High sensitivity of peat decomposition to climate change through water-table feedback. Nature Geoscience, 1:763–766. Joosten, H. (2012). The Global Peatland CO2 Picture. Technical report, Greifswald University. Lindsay, R., Charman, D. D., Everingham, F., O’Reilly, R. M., Palmer, M. A., Rowell, T. A., and Stroud, D. A. (1988). The Flow Country: The peatlands of Caithness and Sutherland. Technical report, Joint Nature Conservation Committee, https: //repository.uel.ac.uk/item/86qqv. Mahdiyasa, A. W., Large, D. J., Muljadi, B. P., Icardi, M., and Triantafyllou, S. (2022). MPeat - A fully coupled mechanical-ecohydrological model of peatland development. Ecohydrology, 15(1):1–18.

Marron, J. S. and Alonso, A. M. (2014). Overview of object oriented data analysis. Biometrical Journal, 56(5):732–753. Marron, J. S. and Dryden, I. L. (2022). Object Oriented Data Analysis. Chapman and Hall, New York. Marshall, C., Sterk, H. P., Gilbert, P. J., Andersen, R., Bradley, A. V., Sowter, A., Marsh, S., and Large, D. J. (2022). Multiscale Variability and the Comparison of Ground and Satellite Radar Based Measures of Peatland Surface Motion for Peatland Monitoring. Remote sensing, 14(336):1–22. Pawson, R. R., Evans, M. G., and Allott, T. E. H. A. (2012). Fluvial carbon flux from headwater peatland streams: significance of particulate carbon flux. Earth Surface Processes and Landforms, 37(11):1203–1212. Ramsay, J. and Silverman, B. (2005). Functional Data Analysis, Second Edition. Springer, New York. Rochefort, L. and Andersen, R. (2017). Global Peatland Restoration after 30 years: where are we in this mossy world? Restoration Ecology, 25:269–270. Roulet, N. T. (1991). Surface Level and Water Table Fluctuations in a Subarctic Fen. Arctic and Alpine Research, 23(3):303–310. Sowter, A., Bateson, L., Strange, P., Ambrose, K., and Syafiudin, M. F. (2013). DInSAR Estimation of Land Motion Using Intermittent Coherence With Application to the South Derbyshire and Leicestershire Coalfield. Remote Sensing Letters, 4(10):979–987. Spiegelhalter, D. J., Abrams, K. R., and Myles, J. P. (2004). Bayesian Approaches to Clinical Trials and Health-Care Evaluation. Wiley, Chichester. Srivastava, A. and Klassen, E. (2016). Functional and Shape Data Analysis. Springer, New York. Srivastava, A., Klassen, E., Joshi, S., and Jermyn, I. H. (2011a). Shape analysis of elastic curves in Euclidean spaces. IEEE Transactions on Pattern Analysis and Machine Intelligence, 33(7):1415–1428. Srivastava, A., Wu, W., Kurtek, S., Klassen, E., and Marron, J. S. (2011b). Registration of Functional Data Using Fisher-Rao Metric. Technical report, Florida State University. Stirling, E., Fitzpatrick, R. W., and Mosley, L. M. (2020). Drought effects on wet soils in inland wetlands and peatlands. Earth-Science Reviews, 210:1–15. Tai, L.-H., Srivastava, A., and Gallivan, K. A. (2017). Trend and Variable-Phase Seasonality Estimation from Functional Data. Technical report, arXiv, https://arxiv.org/ abs/1704.07358. Tampuu, T., Praks, J., Uiboupin, R., and Kull, A. (2020). Long Term Interferometric Temporal Coherence and DInSAR Phase in Northern Peatlands. Remote Sensing, 12(10):1–22.

Tucker, J. D. (2021). fdasrvf: Elastic Functional Data Analysis. R package version 1.9.7. Tucker, J. D., Wu, W., and Srivastava, A. (2013). Generative models for functional data using phase and amplitude separation. Computational Statistics and Data Analysis, 61:50–66. Undorf, S., Allen, K., Hagg, J., Li, S., Lott, F. C., Metzger, M. J., Sparrow, S. N., and Tett, S. F. B. (2020). Learning from the 2018 heatwave in the context of climate change: are high-temperature extremes important for adaptation in scotland? Environmental Research Letters, 15:1–11. Verhoeven, J. T. A. (2014). Wetlands in Europe: Perspectives for restoration of a lost paradise. Ecological Engineering, 66:6–9. Waddington, J. M., Kellner, E., Strack, M., and Price, J. S. (2010). Differential peat deformation, compressibility, and water storage between peatland microforms: Implications for ecosystem function and development. Water Resources Research, 46(7):1–12. Wang, H. and Marron, J. S. (2007). Object oriented data analysis: Sets of trees. The Annals of Statistics, 35(5):1849–1873. Ward, J. H. (1963). Hierarchical Grouping to Optimize an Objective Function. Journal of the American Statistical Association, 58(301):236–244. Wu, W. and Srivastava, A. (2011). An information-geometric framework for statistical inferences in the neural spike train space. Journal of Computational Neuroscience, 31:725– 748.

## Appendix

Appendix Section A gives some trace plots from the Gibbs sampler output used to approximate the joint and respective marginal posterior distributions. Appendix Section B presents plots of the landscape for the maximum a posteriori (MAP) estimates and probability plots for the sub-sites not given in the manuscript.

## A: Gibbs sampling chains

| 5000          | 10000 | 15000 | 20000 | 25000 | 30000 |
|---------------|-------|-------|-------|-------|-------|
| Sample number |       |       |       |       |       |

Figure 9: Thinned Gibbs samples for the cluster mean of the cluster aligned with soft/wet peatland, clustered according to the oscillation amplitude distance (line with mean −0.0656), warp distance (line with mean 0.0096), warp indicator (line with mean −0.8973) and the trend gradient amplitude distance (line with mean −0.4320). Left of the vertical dashed line at 2000 indicates the burnin period after thinning.

600

5000 10000 15000 20000 25000 30000 Sample number

Figure 10: Thinned Gibbs samples for the cluster mean of the cluster aligned with thin/modified peatland, clustered according to the oscillation amplitude distance (line with mean 0.2050), warp distance (line with mean −0.1685), warp indicator (line with mean 0.2933) and the trend gradient amplitude distance (line with mean 1.2141). Left of the vertical dashed line at 2000 indicates the burnin period after thinning.

I I -

Sample number

Figure 11: Thinned Gibbs samples for the cluster mean of the cluster aligned with drier/shrubby peatland, clustered according to the oscillation amplitude distance (line with mean −0.0751), warp distance (line with mean 0.1064), warp indicator (line with mean 0.7014) and the trend gradient amplitude distance (line with mean −0.3990). Left of the vertical dashed line at 2000 indicates the burnin period after thinning.

| 0 | 5000 | 10000 | 15000 | 20000 | 25000 | 30000 |
|---|------|-------|-------|-------|-------|-------|
|---|------|-------|-------|-------|-------|-------|

| I       |        |                                 |             |
|---------|--------|---------------------------------|-------------|
| I I I I |        |                                 |             |
| I I I I |        |                                 |             |
|         | 0 5000 | 10000 15000 20000 Sample number | 25000 30000 |

Figure 12: Thinned Gibbs samples for  $\sigma ^ { 2 }$  in the shared cluster variance matrix  $\sigma ^ { 2 } I _ { 4 }$ . Left of the vertical dashed line at 2000 indicates the burnin period after thinning.

## B: MAP and probability plots for remaining sub-sites

Figure 13: (a) Maximum a posteriori (MAP) estimate for peatland condition in Cross Lochs, (b) probability of drier/shrubby peatland, (c) probability of soft/wet peatland, (d) probability of thin/modified peatland. Base map data: ©2022 Google. Base map imagery: ©2022 CNES/Airbus, Getmapping plc, Landsat/Copernicus, Maxar Technologies.

Figure 14: (a) Maximum a posteriori (MAP) estimate for peatland condition in Knockfin, (b) probability of drier/shrubby peatland, (c) probability of soft/wet peatland, (d) probability of thin/modified peatland. Base map data: ©2022 Google. Base map imagery: ©2022 CNES/Airbus, Getmapping plc, Landsat/Copernicus, Maxar Technologies.

Figure 15: (a) Maximum a posteriori (MAP) estimate for peatland condition in Loch Calium, (b) probability of drier/shrubby peatland, (c) probability of soft/wet peatland, (d) probability of thin/modified peatland. Base map data: ©2022 Google. Base map imagery: ©2022 CNES/Airbus, Getmapping plc, Landsat/Copernicus, Maxar Technologies.

Figure 16: (a) Maximum a posteriori (MAP) estimate for peatland condition in Munsary, (b) probability of drier/shrubby peatland, (c) probability of soft/wet peatland, (d) probability of thin/modified peatland. Base map data: ©2022 Google. Base map imagery: ©2022 CNES/Airbus, Getmapping plc, Landsat/Copernicus, Maxar Technologies.
