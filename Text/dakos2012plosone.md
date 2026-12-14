---
key: dakos2012plosone
title: "Methods for Detecting Early Warnings of Critical Transitions in Time Series Illustrated Using Simulated Ecological Data"
doi: 10.1371/journal.pone.0041010
original_file: "dakos2012methods.pdf"
extracted_with: "marker-pdf, version 2.2.1 (--mode fast), 13s"
extracted: 2026-12-14
---
## Methods for Detecting Early Warnings of Critical Transitions in Time Series Illustrated Using Simulated Ecological Data

Vasilis Dakos1,2\*, Stephen R. Carpenter3 , William A. Brock4 , Aaron M. Ellison5 , Vishwesha Guttal6 , Anthony R. Ives7 , Sonia Ke´fi8 , Valerie Livina9 , David A. Seekell10, Egbert H. van Nes1 , Marten Scheffer1 1 Department of Aquatic Ecology and Water Quality Management, Wageningen University, Wageningen, The Netherlands, 2 Integrative Ecology Group, Estacio´n Biolo´gica de Don˜ ana, Sevilla, Spain, 3 Center for Limnology, University of Wisconsin, Madison, Wisconsin, United States of America, 4Department of Economics, University of Wisconsin, Madison, Wisconsin, United States of America, 5 Harvard Forest, Harvard University, Petersham, Massachusetts, United States of America, 6 Centre for Ecological Sciences, Indian Institute of Science, Bangalore, India, 7Department of Zoology, University of Wisconsin, Madison, Wisconsin, United States of America, 8 Institut des Sciences de l’Evolution, CNRS, Universite´ de Montpellier II, Montpellier, France, 9 School of Environmental Sciences, University of East Anglia, Norwich, United Kingdom, 10 Department of Environmental Sciences, University of Virginia, Charlottesville, Virginia, United States of America

## Abstract

Many dynamical systems, including lakes, organisms, ocean circulation patterns, or financial markets, are now thought to have tipping points where critical transitions to a contrasting state can happen. Because critical transitions can occur unexpectedly and are difficult to manage, there is a need for methods that can be used to identify when a critical transition is approaching. Recent theory shows that we can identify the proximity of a system to a critical transition using a variety of so-called ‘early warning signals’, and successful empirical examples suggest a potential for practical applicability. However, while the range of proposed methods for predicting critical transitions is rapidly expanding, opinions on their practical use differ widely, and there is no comparative study that tests the limitations of the different methods to identify approaching critical transitions using time-series data. Here, we summarize a range of currently available early warning methods and apply them to two simulated time series that are typical of systems undergoing a critical transition. In addition to a methodological guide, our work offers a practical toolbox that may be used in a wide range of fields to help detect early warning signals of critical transitions in time series data.

Citation: Dakos V, Carpenter SR, Brock WA, Ellison AM, Guttal V, et al. (2012) Methods for Detecting Early Warnings of Critical Transitions in Time Series Illustrated Using Simulated Ecological Data. PLoS ONE 7(7): e41010. doi:10.1371/journal.pone.0041010

Editor: Bu¨lent Yener, Rensselaer Polytechnic Institute, United States of America

Received January 30, 2012; Accepted June 15, 2012; Published July 17, 2012

Copyright: - 2012 Dakos et al. This is an open-access article distributed under the terms of the Creative Commons Attribution License, which permits unrestricted use, distribution, and reproduction in any medium, provided the original author and source are credited.

Funding: VD, EHvN and MS are supported by a Spinoza Award and a European Research Council Advanced Grant both awarded to MS. WAB is grateful for financial and scientific support from the Vilas Trust and the Center for Robust Decision Making in Climate and Energy Policy funded by the National Science Foundation (NSF) through the Decision Making Under Uncertainty Program. SRC’s work is supported by the NSF and the Hilldale Fund of UW-Madison. VNL was supported by the Natural Environment Research Council project ‘Detecting and classifying bifurcations in the climate system’ (NE/F005474/1) and by the AXA Research Fund through a postdoctoral fellowship. VNL’s research was carried out on the High Performance Computing Cluster at the University of East Anglia. DS is supported by the US National Science Foundation (GRFP). AME’s work on critical transitions is supported by the US National Science Foundation through its LTER program (DEB 06-20443). The funders had no role in study design, data collection and analysis, decision to publish, or preparation of the manuscript. Competing Interests: The authors have declared that no competing interests exist.

\* E-mail: vasilis.dakos@gmail.com

## Introduction

The Earth’s past has been characterized by rapid and often unexpected punctuated shifts in temperature and climatic conditions [1], lakes and coral reefs have shifted among alternative states [2], neural cells move regularly between different dynamical regimes [3], and financial markets are notorious for abrupt shifts. The gradual change in some underlying condition (or driver), such as the accumulation of phosphorus in a lake or the increasing flux of freshwater from melting ice sheets into the ocean, can bring a system closer to a catastrophic bifurcation point (a ‘tipping point’) causing a loss of resilience in the sense that even small perturbations can invoke a shift to an alternative state [2,4]. In most cases, however, information about the drivers or the values at which systemic responses are so easily triggered (critical thresholds) is difficult to acquire (but see [5]). Nonetheless, these sudden transition incur large costs as restoration to the previous conditions is difficult or sometimes even impossible [2].

To overcome these challenges, numerous studies have suggested the use of generic early warning signals (or leading indicators) that can detect the proximity of a system to a tipping point [6]. Such indicators are based on common mathematical properties of phenomena that appear in a broad range of systems as they approach a catastrophic bifurcation [6]. An important application of these leading indicators is their potential real-time use as warnings of increased risk for upcoming transitions. However, they also may be used to rank instances of a system (e.g. different patients, individual coral reefs, different markets etc.) according to their proximity to a critical threshold.

Several empirical studies have now demonstrated that leading indicators can be found in a variety of systems. Increases in autocorrelation has been documented prior to past climatic transitions [7,8], increased variability has been shown before extinction in zooplankton lab experiments [9], and before an experimentally induced regime shift in a lake food web [10],

Table 1. Early warning signals for critical transitions.

|         |                                                | Phenomenon    |                    |            |              |
|---------|------------------------------------------------|---------------|--------------------|------------|--------------|
|         | Method/Indicator                               | Rising memory | Rising variability | Flickering | Ref.         |
| metrics | Autocorrelation at-lag-1                       |               |                    |            | [23]         |
|         | Autoregressive coefficient of AR(1) model      |               |                    |            | [19]         |
|         | Return rate (inverse of AR(1) coefficient)     |               |                    |            | [23]         |
|         | Detrended fluctuation analysis indicator       |               |                    |            | [7]          |
|         | Spectral density                               |               |                    |            | [20]         |
|         | Spectral ratio (of low to high frequencies)    |               |                    |            | [25]         |
|         | Spectral exponent                              |               |                    |            | [this paper] |
|         | Standard deviation                             |               | x                  |            | [28]         |
|         | Coefficient of variation                       |               | x                  |            | [28]         |
|         | Skewness                                       |               | x                  |            | [29]         |
|         | Kurtosis                                       |               | x                  | x          | [25]         |
|         | Conditional heteroskedasticity                 |               | x                  | x          | [32]         |
|         | BDS test                                       |               | x                  | x          | [10]         |
| models  | Time-varying AR(p) models                      | x             | x                  |            | [38]         |
|         | Nonparametric drift-diffusion-jump models      |               | x                  | x          | [16]         |
|         | Threshold AR(p) models                         |               |                    | x          | [38]         |
|         | Potential analysis (potential wells estimator) |               |                    | x          | [43]         |

Leading indicator or method, the primary underlying dynamical phenomenon associated with it, and the original reference in which it was developed.

doi:10.1371/journal.pone.0041010.t001

whereas decreases in recovery rates have been demonstrated in chemical reactions [11], lasers [12], or in the plankton [13]. However, the statistical detection of leading indicators in both past events and in real time remains challenging for at least two reasons. First, there is a lack of appropriate data. High frequency sampling and designed experimentation have been proposed as potential solutions that can improve the detection of leading indicators [6,10]. In many important cases, however, high frequency sampling or experiments are impossible. Furthermore, in many systems, sampling schemes are designed explicitly to avoid temporal autocorrelation, which is, in fact, needed for the accurate application and assessment of leading indicators (see worked examples below).

Second, there is no clear framework for the application and detection of leading indicators. Different approaches have emerged in different fields [14] and have been applied to different types of transitions [15]. For instance, most leading indicators are based on detecting changes in the stability properties of a system around its equilibrium under a weak stochastic regime [6], whereas alternative approaches have been developed for systems experiencing highly noisy regimes [16]. As the literature is rapidly expanding, there is an urgent need for a coherent methodological framework and a comparison between approaches.

Here we present a methodological guide for using leading indicators for detecting critical transitions in time series. For this, we apply available leading indicators to two example datasets generated from a simple ecological model that is known to undergo a critical transition to an alternative state. While most of these methods have been applied to real-world data in papers that we cite, such applications inevitably depend on specific details (e.g. missing values, data transformation, coping with too-long sampling intervals or too-short time series) that make it difficult to compare the methods themselves. The exact location and nature of the critical transition is also ambiguous for real-world

data. Therefore we gather issues of data preprocessing in a separate section (see ‘‘Step 1. Preprocessing’’ below), and illustrate the methods using simulated data with known, clearly defined critical transitions. The structure of the paper is as follows. First, we describe two categories of leading indicators: metric-based and model-based indicators. Second, we present the ecological model we use to generate the time series we use to detect critical transitions. Third, we show how each indicator is applied to the two simulated time series. We provide computer code alongside the worked-out examples. Last, we review the sensitivity and limitations of each indicator and discuss their interpretation. We trust that the framework and the tools we provide will encourage testing the ability of these indicators to detect upcoming transitions in real systems.

## Methods

We group leading indicators of critical transitions into two broad categories: metric-based and model-based indicators (Table 1). Both types of indicators reflect changes in the properties of the observed time series of a system that is generated by a general process:

dx~f (x,h)dtzg(x,h)dW ð1Þ where  $x$  is the state of the system,  $f ( x , \theta )$  describes the deterministic part of the system, and g(x,h)dW determines how stochasticity interacts with the state variable; dW is a white noise process. A slow change in the underlying conditions (drivers),  $\theta$ , moves the system close to a threshold where a transition may occur. Metricbased indicators quantify changes in the statistical properties of the time series generated by equation 1 without attempting to fit the data with a specific model structure. Model-based methods quantify changes in the time series by attempting to fit the data to a model

10

critical transition

critical slowing down dataset

verexploitated equilibirum grazing rate c 2.5 3 flickering datase

time

time

Figure 1. Two simulated paths towards a critical transition to overexploitation that resulted in the critical slowing down and flickering datasets used in the study. (A) Bifurcation diagram of an ecological model of a logistically growing resource under harvesting. As grazing rate c increases (x axis), resource biomass gradually declines up to a critical grazing threshold that the resource undergoes a critical transition through a fold bifurcation (F1). At this bifurcation the resource collapses to the alternative overexploited state. If grazing rate c is restored, resource biomass returns to the previous underexploited state at another threshold (F2). [solid lines represent equilibria, dashed line marks the boundary between the two basins of attraction between the underexploited (cyan) and overexploited (yellow) states] (B) Critical slowing down simulated dataset of resource biomass (blue line) for gradually increasing grazing rate (green line). (C) Flickering simulated dataset of resource biomass (blue line) for gradually increasing grazing rate (green line). doi:10.1371/journal.pone.0041010.g001

that is based on the general structure of equation 1. The ultimate goal of both types of indicators is to capture changes in the ‘memory’ (i.e. correlation structure) and variability of a time series and to determine if they follow patterns as predicted by models of critical transitions, while the system is approaching a transition into an alternative dynamic regime (Table 1).

## Metric-based Indicators

Autocorrelation and spectral properties. The rate of return to equilibrium following a (small) perturbation slows down as systems approach critical transitions [17]. This slow return rate has been termed ‘‘critical slowing down’’ [18] and can be detected by changes in the correlation structure of a time series. In particular, critical slowing down causes an increase in the ‘shortterm memory’ ( = correlation at low lags) of a system prior to a transition [19,20].

Autocorrelation is the simplest way to measure slowing down: an increase in autocorrelation at-lag-1 indicates that the state of the system has become increasingly similar between consecutive observations [19]. There are at least three alternative ways to measure autocorrelation at-lag-1. The most straightforward is to

estimate the first value of the autocorrelation function,

E½(zt{m)(ztz1{m)- , where m is the mean and s the  $\rho _ 1 =$  s2 z variance of variable zt [21]. Alternatively one can use a conditional least-squares method to fit an autoregressive model of order 1 (linear  $\text { A R } ( 1 )$ -process) of the form;  $z _ { t + 1 } = \alpha _ { I } z _ t + \varepsilon _ t$  , where  $\textit { \varepsilon } _ t$  is a Gaussian white noise process, and  $\alpha _ I$  is the autoregressive coefficient [21].  $\rho _ I$  and  $\alpha _ I$  are mathematically equivalent [21]. Slowing down can also be expressed as return rate: the inverse of the first-order term of a fitted autoregressive AR(1) model [1/a1] [22,23]. The return rate has also been expressed as [1-a1], which reflects the proportion of the distance from equilibrium that decays away at each time step [10].

Whereas autocorrelation at-lag-1 ignores changes in correlation structure at higher lags, power spectrum analysis can reveal changes in the complete spectral properties of a time series prior to a transition. Power spectrum analysis partitions the amount of variation in a time series into different frequencies [21]. A system close to a transition tends to show spectral reddening: higher variation at low frequencies [20]. Changes in the power spectra of a time series also can be expressed in different ways: by estimating

III

flickering dataset B

rolling window

| esiduals autocọrrelation at-lag-1 (AR(1)) 2- |   |                                                      |     |           |      |       |
|----------------------------------------------|---|------------------------------------------------------|-----|-----------|------|-------|
| 2-                                           |   | E                                                    |     |           |      |       |
| 3-                                           |   | standard deviation Kendall t= 0.939 Kendall t= 0.705 |     |           |      |       |
|                                              | 0 | 200 time                                             | 800 | 6000 time | 8000 | 10000 |

D standardized-log-transformed data autocorrelation at-lag-1 (AR(1) 4 Kendall t= 0.937 Kendall t= 0.618 F standard deviation Kendall t= Kendall

Figure 2. Metric-based rolling window indicators estimated on the critical slowing down and flickering datasets. (A, B) Time series of the state variable. (C) Residual time series after applying Gaussian filtering. (D) Standardized time series after log-transforming the flickering dataset. (E–I) Autocorrelation at-lag-1 (AR1), standard deviation, and skewness estimated within rolling windows of half the size of either the original, filtered or transformed time series. The Kendall t indicate the strength of the trend in the indicators along the time series. [red line is the Gaussian filtering; black lines correspond to the metrics estimated on the original data, blue lines correspond to the metrics estimated on the residual or transformed data]. doi:10.1371/journal.pone.0041010.g002

the entire power spectrum and observing a shift in the power of spectral densities to lower frequencies [20]; by estimating the spectral exponent of the spectral density based on the slope of a linear fitted model on a double-log scale of spectral density versus frequency [24]; or by estimating the spectral ratio of the spectral density at low frequency (e.g. 0.05) to the spectral density at high frequency (e.g. 0.5) [25].

Detrended fluctuation analysis. Detrended fluctuation analysis (DFA) can be used to measure increases in short- and mid-term ‘memory’ in a time series of a system close to transition. Instead of estimating correlations at a given lag (like autocorrelation at-lag-1), DFA estimates a range of correlations by extracting the fluctuation function of a time series of size s. If the time series is long-term power-law correlated, the fluctuation function F(s) increases as a power law;  $F ( s ) \infty s ^ { a }$  , where a is the DFA fluctuation exponent [26]. The DFA fluctuation exponent is then rescaled to give a DFA indicator, which is usually estimated in time ranges between 10 and 100 time units, and which reaches

value 1 (rescaled from 1.5) at a critical transition [7]. Although, the DFA captures similar information as autocorrelation at-lag-1, it is more data demanding (it requires .100 points for robust estimation) [27].

Variance. Slow return rates back to a stable state close to a transition also can make the system state drift widely around the stable state. Moreover, strong disturbances potentially can push the system across boundaries of alternative states – a phenomenon termed flickering. Both slowing down and flickering will cause variance to increase prior to a complete transition [6]. Variance is the second moment around the mean  $\mu$  of a distribution and serves as early warning measured either as standard deviation:  $S D = \frac { 1 } { n - 1 } \sum ( z _ t - \mu ) ^ 2$  or alternatively as the cogficient of variation

CV~SD [28].

Skewness and Kurtosis. In some cases disturbances push the state of the system towards values that are close to the boundary between the two alternative states. Because the

5. E

04 100 200 300 400 500 time 600 700 800 900 flickering dataset -0.5 0 Kendall t 0.5

A 6.

0.95 1000 2000 3000 4000 5000 6000 time 7000 8000 9000 10000 Kendall

Figure 3. Detrended fluctuation analysis exponents (DFA) estimated on the critical slowing down and flickering datasets. (A, C) Time series of the state variable. (B, D). DFA estimated within rolling windows of half the size of the original time series applied after linear detrending. (E, F) Distributions of Kendall t rank correlations indicate a positive trend in the indicators along the time series for different sizes of rolling windows. doi:10.1371/journal.pone.0041010.g003

dynamics at the boundary become slow [6], we may observe a rise in the skewness of a time series- the distribution of the values in the time series will become asymmetric [29]. Just like variance, skewness can also increase because of flickering [6]. Skewness is the standardized third moment around the mean of a distribution and it is given by -c~ n t~1 ffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffi : Note that skewness may increase, or decrease, depending on whether the transition is towards an alternative state that is larger or smaller than the present state.

$$\sqrt { \frac { 1 } { n } } \sum _ { i = 1 } ^ { n } ( x _ { i } - \mu ) ^ { 2 }$$

Flickering or strong perturbations also make it more likely that the state of a system may reach more extreme values close to a transition. Such effects can lead to a rise in the kurtosis of a time series prior to the transition [25]; the distribution may become ‘leptokurtic’: the tails of the time series distribution become fatter due to the increased presence of rare values in the time series. Kurtosis is the standardized fourth moment around the mean of a

P (zt-m) distribution estimated as: k~  r n 1 Pn (zt-m) 2

heteroskedasticity. Conditional heteroskedasticity means that variance at one time step has a positive relationship with variance at one or more previous time steps. This implies that periods of high variability will tend to follow periods of high variability and periods of low variability will tend to follow periods of low variability [30,31]. As variability tends to increase prior to a transition, conditional heteroskedasticity can serve as a leading indicator because the portion of a time series near an impending shift will appear as a cluster of high variability while the portion of the time series away from the shift will appear as a cluster of low variability [32]. Conditional heteroskedasticity is based on a Langrange multiplier test [30,31], which is calculated by first extracting the residuals of a fitted model to the time series. Usually an autoregressive model of selected order is selected according to a measure of relative goodness of fit (e.g. the Akaike Information Criterion); then the residuals are squared, and finally the residuals are regressed on themselves lagged by one time step. A positive slope of the linear regression of the lagged residuals suggests conditional heteroskedasticity. The coefficient of determination of the regression  $r ^ 2$  is compared with a  $\chi ^ 2$  distribution of one degree of freedom to assign the significance for the  $r ^ 2$ . The  $\chi ^ 2$  value can be divided by the sample size to make it directly comparable to the  $r ^ 2$  value.

BDS test. The BDS test (after the initials of W. A. Brock, W. Dechert and J. Scheinkman) detects nonlinear serial dependence in time series [33].The BDS test was not developed as a leading

flickering dataset

A B 20 5 C → rolling window 0 0.20 - D 0.15 – 0.10 - 4 rolling window

| 200 | 400 |      | 600 | 800 | 1000 | 0 | 2000 | 4000 | 6000 | 8000 | 10000 |
|-----|-----|------|-----|-----|------|---|------|------|------|------|-------|
|     |     | time |     |     |      |   |      |      | time |      |       |

Figure 4. Conditional heteroskedasticity estimated on the critical slowing down and flickering datasets. (A, B) Time series of the state variable. (C, D) CH estimated within rolling windows of 10% the size of the original time series. CH was applied to the residuals of the best fit AR(p) on the original datasets. Values of CH above the dashed red line are significant (P = 0.1). doi:10.1371/journal.pone.0041010.g004

indicator, but it can help to avoid false detections of critical transitions due to model misspecification. After detrending (or first-differencing) to remove linear structure from the time series by fitting any linear model (e.g. ARMA(p,q), ARCH(q) or GARCH(p,q) models), the BDS tests the null hypothesis that the remaining residuals are independent and identically distributed (i.i.d.) [10]. Rejection of the i.i.d. hypothesis implies that there is remaining structure in the time series, which could include a hidden nonlinearity, hidden nonstationarity or other type of structure missed by detrending or model fitting. As critical transitions are considered to be triggered by strong nonlinear responses, the BDS test is expected to reject the i.i.d. hypothesis in the residual time series from a system that is approaching a critical transition. The BDS test can be helpful as an ad-hoc diagnostic test to detect nonlinearities in time series prior to transitions: if the

BDS test rejects the i.i.d. hypothesis and there is another strong leading indicator, then the detected early warning is less likely to be a false positive.

## Model-based Indicators

Nonparametric drift-diffusion-jump models (DDJ models). Often we do not know the underlying processes that generate the time series that we are analyzing for early warnings. Nonparametric drift-diffusion-jump models address this problem by fitting a general model that can approximate a wide range of nonlinear processes without the need to specify an explicit equation. Drift measures the local rate of change. Diffusion measures relatively small shocks that occur at each time step. Jumps are large intermittent shocks. Total variance combines the contributions of diffusion and jumps.

Table 2. BDS statistic estimated on the critical slowing down and flickering datasets with measurement error.

| BDS statistic                 |   | First-difference detrending |         |         | AR(1) residuals |         |         | GARCH(0,1) residuals |         |         |
|-------------------------------|---|-----------------------------|---------|---------|-----------------|---------|---------|----------------------|---------|---------|
|                               |   | e (standard deviation)      |         |         |                 |         |         |                      |         |         |
|                               |   | 0.5                         | 0.75    |         | 0.5             | 0.75    |         | 0.5                  | 0.75    |         |
| critical slowing down dataset |   |                             |         |         |                 |         |         |                      |         |         |
| embedding dimension           | 2 | 9.434*                      | 9.013*  | 8.424*  | 9.499*          | 8.911*  | 8.462*  | 6.748*               | 6.343*  | 5.605*  |
|                               | 3 | 8.346*                      | 8.042*  | 7.497*  | 8.379*          | 7.639*  | 7.307*  | 6.089*               | 5.469*  | 4.802*  |
| flickering dataset            |   |                             |         |         |                 |         |         |                      |         |         |
| embedding dimension           | 2 | 16.033*                     | 16.33*  | 16.754* | 15.476*         | 5.866*  | 16.332* | 1.087                | 0.974   | 0.820   |
|                               | 3 | 17.599*                     | 17.821* | 18.039* | 16.999*         | 17.304* | 17.577* | 3.472**              | 3.389** | 3.155** |
| *P,0.001,                     |   |                             |         |         |                 |         |         |                      |         |         |

In all cases, the BDS test was significantly identifying nonlinearity after 1,000 bootstrapping iterations, except for GARCH residuals from the flickering dataset.

\*\*P = 0.001.

doi:10.1371/journal.pone.0041010.t002

The approach is to estimate terms of a drift-diffusion-jump model as a surrogate for the unknown data generating process [16]:

$$d x _ t = f ( x _ t , \theta _ t ) d t + g ( x _ t , \theta _ t ) d w + d J _ t$$

ð2Þ

Here x is the state variable, f(?) and g(?) are nonlinear functions, dW is white noise, and J is a jump process. Jumps are large, onestep, positive or negative shocks that are uncorrelated in time. Equation 2 is assumed to be subject to a critical transition at a critical parameter valuehC, just as in equation 1. We assume that xt can be observed at discrete intervals of time  $\Delta t$  that can be short, i.e. very high-frequency observations are possible.

The data-generating process (eq 2) is unknown in the sense that the expressions for  $f ( \cdot )$  and  $g ( \cdot )$  are not known,  $\theta _ t$  is neither known nor measured, the critical value hc where x undergoes a catastrophic change is not known, and the parameters of the jump process are not known. From the time series, however, we can estimate drift, diffusion and jump statistics that may serve as leading indicators of the transition. We do this by assuming that high-frequency observations of the system in equation 2 can be approximated by fitting the drift-diffusion-jump model

$$d x _ t = \mu ( x _ t - , \theta _ t ) d t + \sigma _ D ( x _ t - , \theta _ t ) d W + d ( \sum _ { n = 1 } ^ M Z _ { n } ) \quad ( 3 )$$

yields estimates of drift  $\hat { \mu } ( x , \theta _ t )$  , total variance  $\hat { \sigma } _ t ( x , \theta _ t )$  , jump  $\hat { \sigma } _ { D } ^ { 2 } ( x , \theta _ { t } ) \! = \! \hat { \sigma } _ { T } ^ { 2 } ( x , \theta _ { t } ) \! - \! \hat { \lambda } ( x , \theta _ { t } ) \hat { \sigma } _ { Z } ^ { 2 } ( x , \theta _ { t } ) , \quad$  where  $\hat { \sigma } _ { Z } ^ { 2 } ( x , \theta _ { t } )$  is the

In this fitted model (eq. 3), the drift, diffusion, and jump functions track the slow and unknown changes in ht . The drift function m(xt{,ht)measures the instantaneous deterministic change in the time series. The diffusion function  $\sigma _ D ( x _ { t - } , \theta _ t )$  measures the standard deviation of relatively small shocks that occur at each time step. Jumps, the last term of equation 3, are relatively large shocks that occur intermittently. Jumps are characterized by an average magnitude sZ(ht) (where Fn,N(0,s2 Z(ht))) and the probability of a jump arriving in a small time increment  $d t$  is  $\lambda ( x _ { t } , \theta _ { t } ) d t$ . The subscript  $t$  in  $\mu ( \cdot )$  and  $\sigma _ D ( \cdot )$  indicates that these functions are evaluated just before the time step. In practice, the drift, diffusion, and jump functions are estimated using nonparametric regression [34,35]. The regression

intensity l(x,ht), and the diffusion variance is given by jump-variance function. In addition, we can estimate the conditional variance of x using standard nonparametric regression techniques. This conditional variance rises to infinity at a critical point caused by bifurcation in f(?), g(?) or both. The conditional variance function,  $\hat { S } _ n ( a _ i ; \Delta _ n )$ , can be estimated as the difference between the second conditional moment and the square of the first conditional moment as  $\hat { S } _ n ( a _ i ; \Delta _ n ) \equiv \{ \hat { M } _ n ^ 2 ( a _ i ; \Delta _ n ) \} - \{ \hat { M } _ n ^ 1 ( a _ i ; \Delta _ n ) \} ^ 2$  [16,36]. An interesting feature of the drift-diffusion-jump model is that conditional variance and diffusion estimates may be useful for distinguishing bifurcations that occur in the drift from bifurcations that occur in the diffusion (so-called noise-induced transitions: an abrupt shift in the shape of the stationary distribution as in [37]). A bifurcation in the drift only may be indicated in advance by conditional variance but not diffusion. A bifurcation in the diffusion may be indicated by increases in both conditional variance and diffusion.

Time-varying AR(p) models. Time-varying autoregressive models provide a model-based approach for estimating timedependent return rates in time series [38], which as we noted in the earlier section can act as an early warning of a critical transition. In time-invariant AR(p) models, the inverse of the characteristic root,  $\lambda$ , of a fitted  $\text { A R } ( p )$  model [39] is similar in magnitude to the dominant eigenvalue of the Jacobian matrix computed at a stationary point of a deterministic discrete-time model [18]. Values of l near zero imply that the state variable returns rapidly towards the mean; this central tendency diminishes as values approach one [22].

Time-varying AR(p) models assume that the coefficients of the AR(p) model can change through time, thereby allowing estimation of the time-dependent characteristic root as it varies along a time series up to a transition [38]. The general form of time-varying AR(p) models is

$$x ( t ) = b _ 0 ( t - 1 ) + \sum _ i b _ i ( t - 1 ) ( x ( t - i ) - b _ 0 ( t - 1 ) ) + s ( t ) \quad ( 4 a )$$

20- 1.8- .6 0.006- 0.004 B 02- AP 0.0016- 0.0012 0.00015 0.00005

G H

0 00 n 600 800 1000 1.6 1.8 2.0 resource biomass 2.2

Figure 5. Nonparametric drift-diffusion-jump metrics in the critical slowing down dataset. (A) Time series of the state variable (resource biomass). (B, F) Conditional variance versus time and resource biomass respectively. (C, G) Total variance versus time and resource biomass respectively. (D, H) Diffusion versus time and resource biomass respectively. (G, I) Jump intensity versus time and resource biomass respectively. doi:10.1371/journal.pone.0041010.g005

 $b _ i ( t ) = b _ i ( t - 1 ) + \phi _ i ( t )$  - - ð4bÞ

Equation 4a is a standard AR(p) model with coefficient b0 determining the mean of the time series, autoregressive coefficients  $b _ { \mathrm { i } }$  determining the dynamics around the mean, and  $\varepsilon ( t )$  giving the environmental variability associated with changes in the state variable; e(t) is assumed to be a Gaussian random variable with mean zero and variance  $\sigma _ { \mathrm { ~ c ~ } } ^ { 2 }$  Equation 4b allows the coefficients  $b _ { \mathrm { i } }$  to vary as random walks, with rates dictated by the variances  $\sigma ^ 2 _ i$  of  $\phi ( t ) .$ 

We incorporate measurement error using the measurement equation

$$x * ( t ) = x ( t ) + a ( t ) \quad ( 5 )$$

in which  $x ^ * ( t )$  is the observed value of the state variable,  $x ( t )$  is the “true” modeled value, and  $\alpha ( t )$  is a Gaussian random variable with mean zero and variance  $\sigma _ { \infty } ^ 2$  This makes it possible to factor out measurement error that could potentially obscure underlying dynamical patterns [38].

Together, equations 4a and 4b are a state-space model that can be fit using a Kalman filter [40]. Although we present the model

## flickering dataset

F

|        | G |
|--------|---|
| 01 18  |   |
| 0.014  |   |
| 0.006- |   |
|        | H |
| 0.004  |   |
| 0.002- |   |

2000 4000 6000 time 8000 10000 1.6 1.8 2.0 resource biomass 2.2

Figure 6. Nonparametric drift-diffusion-jump metrics in the flickering dataset. (A) Time series of the state variable (resource biomass). (B, F) Conditional variance versus time and biomass respectively. (C, G) Total variance versus time and resource biomass respectively. (D, H) Diffusion versus time and resource biomass respectively. (G, I) Jump intensity versus time and resource biomass respectively. doi:10.1371/journal.pone.0041010.g006

assuming that data are sampled at equidistant points through time, the state-space structure allows for missing points. Fitting with a Kalman filter gives maximum likelihood parameter estimates, and likelihood ratio tests (LRT) can be used for statistical inference about the parameter estimates. Likelihood-based model selection such as Akaike’s Information Criterion (AIC) can also be used [38]. Because the variance components of the model,  $\sigma _ { i } ^ 2$  are constrained to be zero, a standard LRT is overly conservative; the calculated P-values are too large, leading to acceptance of the null hypothesis that  $\sigma ^ 2 _ i \! = \! 0$  even when it is false. To correct for this, the LRT can be performed using the relationship that the twice the difference in log likelihoods between models differing by q in the

number of terms  $\sigma ^ 2 _ i$  they contain is given asymptotically by a 50:50 mixture distribution of  $\chi ^ 2 _ { ( q ^ { - 1 } ) }$  and  $\chi ^ { - 2 } q$ . [41,42]. Therefore, the corrected P-value is the average of P-values calculated from the two  $\chi ^ 2$  distributions. Since  $P ( \chi ^ 2 _ { ( q ^ - 1 ) } \! < \! x )$  is less than  $P ( \chi ^ 2 , q ^ 2 < x )$ , this always leads to lower P-values than would be obtained from a standard LRT based on  $\chi ^ 2 _ q$  alone.

Threshold AR(p) models. As described above, flickering occurs when a time series repeatedly crosses the domains of attraction of two alternative states. Identifying flickering can serve as an early warning for a permanent shift to an alternative state [6]. The difficulty lies in robustly estimating that a time series is jumping among two (or more) distinct states. Threshold AR(p)

pr source biomass edicted resource bio

00 300 400 500 time 600 700 100 200 300 400 500 time 600 700 800 900

Figure 7. Fitting time-varying AR(n) models to the critical slowing down and flickering datasets. (A) Time-varying AR(1) model fit to the critical slowing down dataset. Differences between the fitted trajectory (blue line) and the simulated data (black dots) are attributed to measurement error. The green line gives the time-varying estimate of  $b _ 0 ( t )$  from the AR(1). Parameter estimates are:  $b _ 0 = 1 . 2 6 3 , \, b _ 1 = 0 . 2 7 8 , \, \sigma _ c = 0 . 1 5 4 , \, \sigma _ c = 0 . 1 1 3 ,$  and s1 = 0.015, and the log likelihood is 150.838. (B) Time-varying AR(3) model fit to the critical slowing down dataset. Parameter estimates are: b0 = 1.284,  $b _ 1 = 0 . 3 4 2 , \ b _ 2 = 0 . 0 2 , \ b _ 3 = 0 . 1 3 9 , \ \sigma _ c = 0 . 1 1 6 , \ \sigma _ n = 0 . 1 4 1 , \ \sigma _ 1 = 0 . 0 1 9 , \ \sigma _ 2 = 0 . 0 1 5 , \ a n d \ t h e \ l o g$  likelihood is 154.102. (C, D) The inverse of the characteristic root for the AR(1) and AR(3) time-varying models respectively. doi:10.1371/journal.pone.0041010.g007

models are designed to identify these occasional transitions [38].

These models assume there are two underlying processes governing the dynamics in a time series, with the possibility that the state variable switches between them when it crosses a threshold. The two processes are described by two AR(p) models

 $x ( t ) = b _ 0 + \sum b _ i ( x ( t - i ) - b _ 0 ) + \varepsilon ( t )$  when  $x ( t - 1 ) \leq c$  ð6aÞ

## flickering dataset

|      |      | resource biomass |      |      | b0 |      | = = C | • predicted resource biomass |      |      |      |
|------|------|------------------|------|------|----|------|-------|------------------------------|------|------|------|
| 7200 | 7250 | 7300             | 7350 | 7400 |    | 7450 | 7500  | 7550                         | 7600 | 7650 | 7700 |

time

Figure 8. Fitting a threshold AR(3) model to the flickering dataset. Differences between the fitted trajectory (blue line) and the simulated data (black dots) are attributed to measurement error. The green line gives the estimates of b0(t) and b0’(t), and the yellow line gives the threshold c which separates the two AR(3) processes. Parameter estimates are:  $b _ 0 = - 0 . 9 4 1 , \, b _ 0 ^ \prime = 1 . 1 9 2 , \, b _ 1 ^ \prime = 1 . 2 2 , \, b _ 2 = 0 . 0 6 9 , \, b _ 2 ^ \prime = - 0 . 2 3 1 , \, b _ 3 = - 0 . 3 2 6 ,$   $b _ 3 ' = - 0 . 1 3 5 , \, c = 0 . 1 , \, \sigma _ c = 0 . 1 2 5 , \, \text { a n d } \, \sigma _ c = 0 . 0 5 4 , \, \text { a n d }$  the log likelihood = 238.954.

| 400  |         | critical slowing down dataset |                      |      |         |                   |
|------|---------|-------------------------------|----------------------|------|---------|-------------------|
| 200  |         |                               |                      |      |         | Number of wells 1 |
| 0    | 100 200 | 300                           | 400 500 600 700 time |      | 800 900 | 2 ■ 3 • 4         |
|      |         | flickering dataset            |                      |      |         | B >5              |
| 4000 |         |                               |                      |      |         |                   |
| 2000 |         |                               |                      |      |         |                   |
|      | 2000    |                               | 4000 6000 time       | 8000 |         | 10000             |

Figure 9. Potential analysis for the critical slowing down and flickering datasets. The potential contour plot represents the number of detected wells (states) of the system potential (x-axis corresponds to the time scale of the series, and y-axis is the size of the rolling window for detection). A change in the color of the potential plot along all time scales (vertically) denotes a critical transition in the time series. doi:10.1371/journal.pone.0041010.g009

 $x ( t ) = b ' _ 0 + \sum _ { i = 1 } ^ p b ' _ i ( x ( t - t ) - b ' _ 0 ) + c ( t ) \text { w h e n } x ( t - 1 ) > c$  where  $b _ { i }$  and  $b _ { i } ^ { \prime }$  (i=0, ...,  $p )$  denote separate sets of coefficients. As with the time-varying AR(p) models (eqs 4), equation 5 is used to incorporate measurement error, and the Kalman filter is used to compute likelihoods in eqs 6, which in turn can be used for parameter estimation and model selection. In addition to the two sets of autoregression parameters  $b _ i$  and  $b _ i '$  , parameters to be estimated are the threshold c, and the variance of the process error s2 e.

Potential analysis. An alternative way of probing the existence of alternative regimes in a time series is potential analysis. Just like threshold AR(p) models, this method in essence identifies flickering and serves as warning of the existence of alternative states. Potential analysis [43,44] is a technique for deriving the shape of the underlying potential of a system. Potential analysis assumes that a time series may be approximated by a stochastic potential equation

$$d Z = - \frac { d U } { d z } d t + \sigma d W \quad ( 7 )$$

where dU/dz is a polynomial potential of even order (2nd for onewell potential, 4th for double-well potential, etc.), dW is white noise of unit variance and intensity s. The order of the best-fit polynomial in essence reflects the number of potential system states identified along the time series [43,44].

Threshold AR(p) models and potential analysis are not, strictly speaking, early warnings for critical transitions, as flickering implies that the system already has undergone repeated state changes. Nonetheless flickering detection methods can robustly indicate the presence of alternative regimes during the period that the system has not permanently shifted to the alternative attractor.

## Datasets

We applied all methods to simulated time series - in which we are certain that a critical transition was crossed - rather than on real-world time series to illustrate the application of the methods across identical datasets. There are few available real-world time series that exhibit transitions, and for most of them there is no clear evidence that the transition is of the critical type we are treating here. Thus, for the illustrative purposes of our methodological paper, simulated datasets allowed us to compare the methods independently of uncertainties in the presence of a critical transition, data limitations, or insufficient data resolution that are common in empirical time series.

The two time series used were generated by a well-studied ecological model that describes the shift of a harvested resource to overexploitation [45,46]. In the model, resource biomass x grows logistically and is harvested according to

 $d x = ( r x ( 1 - \frac { x } { K } ) - c \frac { x ^ 2 } { x ^ 2 + h ^ 2 } ) d t + \sigma x d W \quad ( 8 )$  where r is the growth rate, K is the population’s carrying-capacity, h is the half-saturation constant, c is the grazing rate and dW is a white noise process with intensity (sx)2 /dt. In the deterministic

| A     | B   |                          |        |     |
|-------|-----|--------------------------|--------|-----|
|       | 120 |                          |        |     |
|       | 100 | autocorrelation at-lag-1 |        |     |
| AR(1) |     |                          |        |     |
|       | 80  |                          |        |     |
|       | 60  |                          |        |     |
|       | 40  |                          |        |     |
|       | 20  |                          |        |     |
|       | 0   |                          |        |     |
|       |     |                          | -0.5 0 | 0.5 |

| 300 400 500 600 |                 |                     | rolling window size | 700 |    |           |                    | Kendall τ       |
|-----------------|-----------------|---------------------|---------------------|-----|----|-----------|--------------------|-----------------|
|                 |                 |                     |                     |     |    | D 250 200 | standard deviation |                 |
|                 |                 |                     |                     |     |    | 150 100   |                    |                 |
|                 |                 |                     |                     |     | .5 | 50        |                    |                 |
|                 | 300 400 500 600 | rolling window size |                     | 700 |    | F         | -0.5               | 0 0.5 Kendall t |
|                 |                 |                     |                     |     |    | 100       |                    | skewness        |
|                 |                 |                     |                     |     |    | 80        |                    |                 |

40 0 500 600 700 rolling window size

0 Kendall τ 0.5

Figure 10. Sensitivity analysis for rolling window metrics (autocorrelation (AR1), standard deviation, and skewness) for the critical slowing down dataset. Contour plots show the effect of the width of the rolling window and Gaussian filtering on the observed trend in the metrics as measured by the Kendall’s t (A, C, E). Upside triangles indicate the parameter choice used in the analyses presented in the text. The histograms give the frequency distribution of the trend statistic (B, D, F). doi:10.1371/journal.pone.0041010.g010

| A   |                                     |     | 0.025 0.02 | 8    | autocorrelation at-lag-1 AR(1) |               |       |
|-----|-------------------------------------|-----|------------|------|--------------------------------|---------------|-------|
|     |                                     |     | 0.015      |      |                                |               |       |
|     |                                     |     | 0.01       | § 9  |                                |               |       |
|     |                                     |     | 0.005      | 8    |                                |               |       |
|     | 300 400 500 600 rolling window size | 700 |            | D 3- | 1.0 .5 standard deviation      | 0.0 Kendall t | 1.0 ס |
|     |                                     |     | 0.8        |      |                                |               |       |
|     |                                     |     | 0.6        |      |                                |               |       |
|     |                                     |     | 0.4        |      |                                |               |       |
|     |                                     |     | 0.2        |      |                                |               |       |
| 300 | 400 500 600 rolling window size     | 700 |            |      | 1.0 -0.5 skewness              | 0.0 Kendall t | 1.0   |
|     |                                     |     | 0.9        | 8-   |                                |               |       |
| 300 | 400 500 600 700 rolling window size |     |            |      |                                | Kendall τ     | 1.0   |

Figure 11. Significance testing for rolling window metrics (autocorrelation at-lag-1 (AR1), standard deviation, and skewness) for the critical slowing down dataset. (A, C, E) Contour plots of P values estimated from distributions of Kendall trend statistics derived from surrogate datasets for different rolling window lengths and sizes of Gaussian filtering. The surrogate datasets were produced from the best-fit ARMA model on the residual records of the critical slowing down dataset. P values were derived from probability distributions of the estimated trend statistic for a set of 1,000 surrogate datasets for a combination of a rolling window size and Gaussian filtering. For example, panels B, D, F show the distribution of Kendall trends estimated on 1,000 surrogates of the original residual dataset for rolling window size and Gaussian filtering as the one presented in the text. Black vertical lines indicate the P = 0.1 significance level and the upside open triangle is the actual Kendall trend estimated on the original residual dataset for rolling window size and Gaussian filtering as the one presented in the text (upside solid triangle in A, C, E). doi:10.1371/journal.pone.0041010.g011

| 3 Drivers                    |                                                                    |                                                                             |                                                     | etri based sign |  | Sig ignifican null m Step 5 |
|------------------------------|--------------------------------------------------------------------|-----------------------------------------------------------------------------|-----------------------------------------------------|-----------------|--|-----------------------------|
| Monitoring quency time span  | Timeseries response of interest single variable multiple variables |                                                                             |                                                     | bing the S Sign |  | Sensitivity analysis Step 4 |
| Measurement error            |                                                                    |                                                                             |                                                     |                 |  |                             |
| based signals Step 3         |                                                                    |                                                                             |                                                     |                 |  |                             |
| External variability (noise) |                                                                    | Preprocessing data transformations interpolation                            | residuals from original data from preprocessed data |                 |  |                             |
|                              |                                                                    | Filtering-Detrending gaussian smoothing linear detrendig first-differencing | Step 1-2                                            |                 |  |                             |

Figure 12. Flowchart for detecting early warning signals for critical transitions in time series. Solid arrows represent the procedure presented in the text. Dotted arrows represent interactions that affect different steps in the detection of early warning and that need to be taken into account in the interpretation of the signals. doi:10.1371/journal.pone.0041010.g012

case, when c reaches a certain threshold value (c < 2.604), the ecosystem undergoes a critical transition to overexploitation through a fold bifurcation (Fig. 1A).

We simulated time series for two cases. In the first case (which we henceforth call the critical slowing down or CSD dataset), we increased grazing rate c linearly in 1,000 time steps from 1 to 2.6771 (just after the bifurcation). At approximately time step 970 the system shifted to overexploitation (Fig. 1B). Parameter values used were  $r = 1 , ~ h = 1 , ~ K = 1 0 , ~ \sigma = 0 . 0 3$ . The values were not parameterized for specific cases, but are similar to ones typically

used in the literature (e.g. [45,47,48]). In the second case (which we henceforth call the flickering dataset), we again increased grazing rate c linearly from 1 to 2.6771 but in 10,000 time steps (Fig. 1C). In the flickering dataset, we additionally assumed a small time-correlated inflow i of resource biomass that was generated by a simple equation for red noise scaled to the resource biomass x [49]:  $i _ { t + 1 } = ( ( 1 - \frac { 1 } { T } ) i _ t + \beta \eta _ t ) x _ t$ , where  $T$  is a parameter that represents the time scale over which noise becomes uncorrelated (=20), and  $\beta$  the standard deviation (=0.07) of the normally distributed error term  $\eta _ t$ . Parameter values used were  $r = 1 , h = 1$ ,

Table 3. Rules of thumb for avoiding bottlenecks in detecting early warning signals in time series.

| Method/Indicator                          | Preprocessing |                 | Filtering/ Detrending | Sensitivity         |           | Significance       |
|-------------------------------------------|---------------|-----------------|-----------------------|---------------------|-----------|--------------------|
|                                           | interpolation | transformations |                       | rolling window size | filtering |                    |
| Autocorrelation at-lag-1                  | necessary1    | depends on data | +                     | +                   | +         | null model3        |
| Detrended Fluctuation Analysis            | necessary1    | no              | +                     | +                   | 25        | null model3        |
| Standard deviation                        | no            | depends on data | +                     | +                   | +         | null model3        |
| Skewness                                  | no            | depends on data | +                     | +                   | +         | null model3        |
| Kurtosis                                  | no            | depends on data | +                     | +                   | +         | null model4        |
| Conditional Heteroskedasticity            | no            | depends on data |                       | +                   |           | built-in           |
| BDS test                                  | no            | no              | +                     | 22                  | +         | bootstrapping      |
| Time-varying AR(p) models                 | no            | log-transform   | +                     |                     |           | built-in           |
| Nonparametric Drift-Diffusion-Jump models | no            | log-transform   |                       |                     | 24        | MC error estimates |
| Threshold AR(p) models                    | no            | log-transform   |                       |                     |           | built-in           |
| Potential Analysis                        | no            | no              | n/a                   | +                   |           | null model3        |

2 to be applied only for rolling windows of .500 points.

1 only when there are too many missing values.

3 choice of null model contingent on system.

4 depends on bandwidth of Gaussian kernel smoother.

5 only polynomial detrending within rolling window.

[+: sensitive to; –: insensitive to; n/a: not applicable].

doi:10.1371/journal.pone.0041010.t003

 $K = 1 0 , \ \sigma = 0 . 1 5$ . For both scenarios we also included measurement error in the derived time series  $x _ { o b s , t } = x _ t + \sigma _ { o b s e r } \varepsilon _ t$  where sobserr is the standard deviation of the normally distributed error term  $\varepsilon _ t$ . We used  $\sigma _ { o b s e r } = 0 . 1$  for both the CSD and flickering datasets.

All simulated time series were produced in MATLAB R2011a using the software package GRIND (freely available at http:// www.aew.wur.nl/UK/GRIND/). The estimation of the leading indicators was performed in R v.2.12.0 (http://www.r-project. org/) using R package earlywarnings (that can be downloaded at http://earlywarnings.r-forge.r-project.org/), except for the DFA and potential analysis, which were performed in MATLAB R2011a using Fortran and C computational kernels with shell scripts (can be obtained from VNL V.Livina@uea.ac.uk), and the time-varying AR(p) and threshold AR(p) models that were performed in MATLAB R2011a (and are available as supporting information in [38]). Further worked out examples can be also found at http://www.early-warning-signals.org.

## Results

We present results here assuming that the only available information to a practitioner is a time series derived from a system, which may be approaching a critical transition. The analysis is presented as a step-by-step procedure that starts with the preparation of the simulated time series (step 1, 2), the estimation of the leading indicators (step 3), and the testing of their sensitivity (step 4) and significance (step 5).

## Step 1 Preprocessing

To sensibly apply leading indicators, we first selected the part of the time series that preceded the potential transition. For most methods the estimation of the indicators takes place within rolling windows of predetermined size up to the end of the time series prior to the transition. We selected data up to time-step 970 in the CSD dataset (Fig. 1B). We used the whole time series of the ‘flickering dataset, as it was difficult to clearly identify when the transition took place. We ensured that there were no missing values and that all data were equally spaced in time (i.e. a regular time series). Regular time series are especially important in the case of leading indicators such as autocorrelation that estimate memory in time series. Interpolation can solve issues of missing values and irregular time series, but it can also result in spurious correlations, and checking interpolated records against the original time series to ensure that the density of interpolated points is constant along the time series should be considered [8]. Alternatively, points can also be dropped to obtain a regular time series. However, all the methods we used in this paper can also be applied to irregular time series as well as regular ones.

Equally important is the frequency of observations, that is, the time interval between values in the time series. In many cases data are recorded at different frequencies from the ones needed for the methods we illustrate. In principle, one needs data that are sampled at intervals shorter than the characteristic time scales of the slowest return rate of the system, especially when measuring indicators of critical slowing down [19,50]. Averaging within nonintersecting windows of a given length results in records of longer time scales that may match the underlying dynamics of interest in the studied system [19,27]. Choosing the length of the window to aggregate, however, depends on a fairly deep understanding of the dynamics of the system. In addition, aggregation also may solve the issue of missing values, although at the cost of losing data. Here, we did not need to aggregate our datasets because both were

sampled in time scales that represented the characteristic time scale of the system we simulated.

We also transformed data where necessary. For example, we log-transformed (using log(z+1)) and in some cases also standardized [ztrans~ ] the flickering dataset, because of the presence of values close to zero or extreme values, respectively. We checked that data transformations did not change fundamentally the distribution of the original data, as it is exactly the deviations from constant normal distributions that the early warnings are sensitive to.

## Step 2 Filtering-detrending

Non-stationarities in the mean of the time series can cause spurious indications of impending transitions, especially for the metrics that are estimated within rolling windows. Additionally, time series may be characterized by strong seasonal periodicities, which, if not removed, impose a strong correlation structure on the time series. For all metrics that were estimated within rolling windows, we removed trends or filtered out high frequencies using Gaussian smoothing (autocorrelation, variance, skewness), simple linear detrending (DFA), or by fitting linear autoregressive models (conditional heteroskedasticity). When applying these or any other type of detrending or filtering (i.e. first-differences, removing running means, loess smoothing), care should be taken to not overfit or filter out the slow dynamics (of interest) from the dataset [8]. Alternatively, one could also detrend within the rolling windows rather than the entire dataset. Lenton et al [27] have shown that results from the two approaches do not significantly differ.

## Step 3 Probing the Signals: Metric-based Indicators

Autocorrelation, variance and skewness. We estimated autocorrelation, variance (as standard deviation), and skewness within rolling windows half the size of the datasets (window sizeCSD = 485 points, window sizeflickering= 5,000 points) (Fig. 2). We did that after detrending the CSD dataset using Gaussian smoothing with bandwidth size 10% of the time series length (Fig. 2A). We used a sliding (overlapping) moving window based on the idea that indicators should be estimated as data are becoming available. Using nonoverlapping moving windows, however, would give similar results [27]. Autocorrelation at-lag-1 increased almost linearly up to the transition with a strong trend as estimated by Kendall’s t (rank correlation) both for the original  $( \tau = 0 . 9 1 1 )$  and the residual (after detrending) datasets  $( \tau = 0 . 9 4 4 )$  (Fig. 2E). Standard deviations also increased in both original and detrended records as expected (Fig. 2G), while skewness generally decreased (t = -0.436 for the original data, t = 20.475 for the residuals after detrending), but in a somewhat irregular fashion (Fig. 2I). All indicators behaved according to our expectations for systems gradually approaching a critical transition, as may be seen in detail for all rolling window metrics associated to critical slowing down in Figures S1, S2 in the Supporting Information.

We estimated the same indicators for the flickering dataset on raw and log-transformed and standardized data (Fig. 2B, D). Autocorrelation (Fig. 2F) and skewness (Fig. 2J) increased, whereas standard deviation increased up to near time-step 8,000, after which it started to decline (Fig. 2H). In the flickering dataset, as the system was approaching the transition, excursions to the alternative attractor became more frequent (after time-step 2,000; Fig. 2B). The time series consisted of segments belonging to one or the other state (Fig. 1A). Autocorrelation was close to 1 and increased weakly (Fig. 2F). Progressively, segments belonging to the overexploited state became longer. As a result, standard deviation increased, but only up to the point where frequent

transitions across the two attractors persisted (approx. up to timestep 8,000). After this point, the standard deviation decreased as only few points belonged to the underexploited state. Standardizing the data did not change the declining trend towards the end of the dataset, but only reduced its magnitude (Fig. 2H). The same few excursions to the underexploited state in the last part of the time series were responsible for the rise in skewness.

Autocorrelation at-lag-1 captured in a parsimonious way the changes in the correlation properties of a time series approaching a transition with respect to critical slowing down. A more complete picture of the changes in the spectral properties of the two datasets was also obtained by estimating the full variance spectrum using wavelet analysis (Fig. S3, S4 in the Supporting Information).

Detrended fluctuation analysis. The DFA indicator signaled an increase in the short-term memory for both datasets (Fig. 3B, D). It was estimated in rolling windows of half the size of the original record after removing a simple linear trend for both datasets. Despite oscillations, we could quantify its trend using Kendall’s t. The values of the DFA indicator suggested that the CSD dataset was approaching the critical value of 1 (transition), whereas it was just below and above 1 in the flickering dataset (at the transition) implying that the latter system had exceeded the critical point and was nonstationary. These values resembled the approaching 1 (Fig. 2E) and close to 1 (Fig. 2F) values of autocorrelation at-lag-1.

Conditional heteroskedasticity. Conditional heteroskedasticity (CH) was estimated in rolling windows of 10% the size of the time series (Fig. 4). Within each rolling window we fit an autoregressive model selected using AIC from a suite of AR(p) models applied to the original data (Fig. 4A, B). Although measurement and process error remained constant in our datasets, we chose a relatively small rolling window size to minimize the chance of estimating an artificially large CH caused by increasing noise along the time series. We found significant CH (at P = 0.1) along the CSD dataset, which became consistently significant at the last part of the record (close to the transition) (Fig. 4C). In the flickering dataset, CH was always significant and its value even showed an increasing trend towards the end of the record (Fig. 4D).

BDS test. We removed the underlying linear structure by first-differencing, fitting an AR(1), or fitting a GARCH(0,1)) to the entire datasets after log-transforming. The remaining detrended data or the residuals were used to estimate the BDS statistic for embedding dimensions 2 and 3, and  $\varepsilon$  values 0.5, 0.75, and 1 times the observed standard deviation of the time series (Table 2). For each case, the significance of the BDS statistics was calculated using 1,000 bootstrap iterations. Results for both datasets showed significant BDS tests based on bootstrapping (Table 2). The only exception was the case of the residuals from the GARCH(0,1) model with embedding dimension 2 in the flickering dataset (Table 2). Thus, in general, the BDS statistic provided strong evidence for nonlinearity. In principle, we could have also applied the BDS statistic within rolling windows to flag a potentially increasing nonlinearity in a time series that is approaching a transition. However, when we tested this hypothesis, we did not get consistent results (not shown). The fact that the BDS test requires a large number of observations for a reliable estimate and that it is sensitive to data preprocessing and filtering choices are the main reasons that limit its use as a rolling window metric.

## Step 3 Probing the Signals: Model-based Indicators

Nonparametric drift-diffusion-jump models. The nonparametric DDJ model was not applied on rolling windows, but to the entire time series after log-transforming the data. We found an increase in conditional and total variance as well as in jump

intensity in the CSD dataset (Fig. 5B, C, E) and a decrease in the diffusion term (Fig. 5D). The trends were noisy, but they became very clear when plotted against biomass values (due to smoothing) (Fig. 5F–I). For log-transformed values between 1.6 and 1.8, the indicators started to signal the upcoming transition. In the flickering dataset the indicators were very noisy and quite uninformative when plotted against time (Fig. 6B–E). However, after time-step 2,000, conditional variance, total variance, and jump intensity peaked and fluctuated between their maximum and minimum values. When we plotted the indicators versus biomass; the nonparametric variance related functions (Fig. 6F, G, I) increased as biomass declined from 2 to 0. These values corresponded roughly to the limit between the two alternative states (log biomass of zero and 2) (Fig. 6A). This example shows that plotting nonparametric indicators versus the monitored variable may be more informative than plotting indicators over time.

Time-varying  $\mathbf { A R } ( \mathbf { p } )$  models. We fitted time-varying  $\text { A R } ( \theta )$  models with p= 1, 2, and 3 to the CSD dataset after logtransforming and standardizing the data. For all cases, we computed time-varying AR(p) models for which only the mean, b0, was allowed to vary through time and compared them to AR(p) models for which both the mean and the autoregressive coefficients  $( b _ \mathrm { i } , \, i \geq 1 )$  were allowed to vary with time. The loglikelihood ratio test (LRT) indicated that the models with varying autoregressive coefficients were significantly better than the meanvarying-only models  $( \chi ^ 2 _ { 0 } + \chi ^ { 2 } _ { 1 } = 3 7 . 1$ ,  $P$   $\chi ^ { 2 } _ { 2 } = 4 4 . 3 , \, P < 0 . 0 0 0 1 ,$  for AR(2); and  $\chi ^ { 2 } _ { 2 } + \chi ^ { 2 } { } _ { 3 } = 4 6 . 1 , \, P < 0 . 0 0 0 1 ,$  for AR(3)). Comparing across models, the best fit was derived with the time-varying AR(1) model (DAIC = 2.2758 and 0.8059 for p= 2 and 3, respectively) (Fig. 7A); the difference in the AIC between the time-varying AR(1) and AR(3) models, however, was small (Fig. 7B). We therefore computed the inverse of the characteristic root  $\lambda$  of both time-varying  $\text { A R } ( 1 )$  and  $\text { A R } ( 3 )$  models at each point in the time series from the estimates of their autoregressive coefficients  $b _ { \mathrm { i } } ( t )$  (Fig. 7C, D). Values of  $\lambda$  approaching 1 imply critical slowing down, while values of  $\lambda > 1$  imply loss of stationarity. We found a clear increasing trend in l (t = 0.736) in the case of the time-varying AR(1) model (Fig. 7C), as the time series approached the transition. The trend in l for the timevarying  $\text { A R } ( 3 )$  model was weaker  $( \tau = 0 . 1 6 4 )$  , less smooth, and in some cases exceeded 1, indicating strong excursions to nonstationarity (Fig. 6D). This suggests that the results of fitting timevarying AR(p) models might be more clear if simpler models (with lower p) are used.

Threshold  $\mathbf { A R } ( \boldsymbol { p } )$  models. We fitted the threshold  $\text { A R } ( \theta )$  model to only the flickering dataset as the method was developed to detect transitions in time series that jump between multiple states (Fig. 1B) [38]. The threshold AR(p) model was applied on log-transformed and standardized data. To simplify the analysis, we only used a subset of the original dataset, specifically observations between time step 7,200 and 7,700 (n = 500 points) (Fig. 8). We assumed that the time series was produced by two AR(p) processes of the same order. We tested orders of p= 1, 2, and 3 and found that the best-fitting model was an AR(3), with less-good fits for  $p = 1$  ( $\Delta \text { A I C } = 3 6 . 6 7$ ) and  $p = 2$  ( $\Delta \text { A I C } = 1 . 7 5$ ). The fit of the threshold AR(3) model was significantly better than the same comparison were similarly significant for the AR(1) (x2 2+ (Fig. 8). The consistent results from the fitted threshold AR(p) models confirmed that the dataset was characterized by two distinct states, which suggests that in the future the system may eventually stabilize in the alternative state.

the fit of a simple  $\operatorname { A R } ( 3 ) \left ( \chi ^ { 2 } _ { 4 } + \chi ^ { 2 } _ { 5 } = 2 7 . 7 9 , \, P { < } 0 . 0 0 0 1 \right ) .$  The tests of  $\chi ^ 2 _ 3 = 1 8 . 0 7 , P < 0 . 0 0 0 4 ) \text { a n d A R } ( 2 ) ( \chi ^ 2 _ 3 + \chi ^ 2 _ 4 = 2 0 . 8 8 , P < 0 . 0 0 0 3 )$ 

Potential analysis. Contrary to the threshold AR(p) model fitting, potential analysis was performed within rolling windows of different size (ranging from 10 to half the size of the dataset). We applied it on untransformed data for both CSD and flickering datasets (Fig. 9). In the CSD dataset, we found that the method detected predominantly 1 state along the entire time series regardless of window size (red color Fig. 9A), but, interestingly, also identified two states especially for large size rolling windows (green color Fig. 9A). In the flickering dataset, one state was largely identified for most of the time series, except from the last 2,000 points onwards when multiple states where identified (Fig. 9B). Such high number of detected states meant that, in principle, the data were on the edge of having no clear potential.

## Step 4 Sensitivity Analysis

The utility of each of the leading indicators depends on the characteristics of the particular datasets we explored, and the specific choices made when performing the analyses, e.g., data transformations or detrending/filtering. Thus, it is necessary to check the robustness of our results to such choices. Here we did this for autocorrelation, standard deviation and skewness in the CSD dataset to illustrate that assumptions over specific parameters in the estimation of leading indicators need to be accompanied by a sensitivity analysis. In particular, we investigated the robustness of our rolling window metric results to the size of rolling windows and the degree of smoothing (filtering bandwidth). For this, we estimated autocorrelation, standard deviation and skewness in window sizes ranging from 25% to 75% of the time series length in increments of 10 points, and for bandwidths ranging from 5 to 200 in increments of 20 [8]. We quantified trends for all combinations of these two parameters using Kendall’s t - although other quantifications of the trends can also be used. It is important to note that increasing but oscillating trends in the indicators can produce weak or even negative t’s, and thus special care should be taken in the interpretation of the results of the sensitivity analysis.

We found that autocorrelation at-lag-1 increased rapidly regardless of the bandwidth choice and the size of the rolling window (Fig. 10A, B). We found similar strong trends for standard deviation, even if there were negative trends identified for small bandwidths (Fig. 10C, D). This was probably due to the fact that small bandwidths over-fit the data and removed most of the variability, which the standard deviation was expected to capture. Trends in skewness were weaker, but mostly as expected (Fig. 10E, F). Although such sensitivity plots can guide in selecting the bandwidth and rolling window size to maximize the estimated trend, the specific choices of these two parameters should always be done according to the characteristics of the time series used. For instance, the choice of the rolling window size depends on a tradeoff between availability of data and reliability of the estimation of the indicators [8]. We also did a sensitivity analysis for DFA exponents for both datasets (Fig. 3 E, F). The DFA exponent showed strong positive trends for both datasets. Similar sensitivity analysis on specific choices of parameters used should be conducted for any leading indicator applied to any time series.

## Step 5 Significance Testing

Although sensitivity analysis was important for testing the robustness of our results, it was equally important to test the significance of our results. Significance testing is especially relevant for identifying false positives (or type I errors): that trends in the indicators are not due to random chance. Some of the methods have built-in significance testing procedures (like conditional heteroskedasticity and the BDS test). The model-based indicators also allow for formal significance testing and model selection (e.g.,

the time-varying and threshold AR(p) models, and the potential analysis). The nonparametric DDJ model can be simulated after fitting to produce pseudo-data in Monte Carlo simulations that can be refitted to compute error estimates for total variance and jump intensity from the ensemble of fits [16].

For the remainder of the rolling window metrics, there is no built-in way to test a null hypothesis. The problem lies in the difficulty of specifying the exact null hypothesis, as it is not clear which particular data generating process could be used as the null model. Here, we suggest that the simplest null hypothesis one could imagine is that the trend estimates of the indicators are due to chance alone. To test this null hypothesis, we produced surrogate datasets to compare trend estimates in the original record with trend estimates obtained from records that have the same correlation structure and probability distribution as the original dataset, but that were produced by linear stationary processes [8]. Surrogate datasets can be obtained by different approaches, including generating data with the same Fourier spectrum and amplitudes [8,51], or generating data from the simplest fitted linear first-order autoregressive model. Although these are only some of the ways surrogate data can be produced to test for trends [52], we used here a more general approach. We fit the best linear autoregressive moving average model (ARMA(p,q)) based on AIC to residuals (after detrending/filtering), then generated 1,000 simulated datasets of the same length as the residual time series. For each simulated dataset, we estimated the trend of the rolling window metric (in particular we only tested for autocorrelation at-lag-1, standard deviation, and skewness) using Kendall’s t. We compared the Kendall t of the original data to the number of cases in which the statistic was equal to or smaller than the estimates of the simulated records,  $P ( \tau ^ * \leq \tau )$ . We estimated this probability for all combinations of bandwidth and rolling window size as we did for the sensitivity analysis (Fig. 10).

We found that the increasing trends for autocorrelation at-lag-1 were significant (P,0.025) for any combination of rolling window size and filtering bandwidth (Fig. 11A, B), and P#0.001 for the parameters we used in Fig. 1. Similar significant trends were estimated for the standard deviation with a few exceptions (Fig. 11C, D, P = 0.073 for original choice of parameters in the CSD dataset). Skewness trends were not significant, however (Fig. 11E, F, P = 0.8 for original choices of CSD dataset).

Whatever statistical testing is used, the conclusions will depend on the specific model chosen either to fit data in the case of modelbased approaches, or to produce simulated records for metricbased approaches. Thus, when interpreting significance testing of leading indicators estimates, one needs to take these considerations into account.

## Discussion

In this paper we applied a range of proposed early warning signals for critical transitions to two simulated time series. We presented a framework of combining metric-based indicators and model-based indicators to time series data to successfully identify an upcoming critical transition (Fig. 12). We found that there was no single best indicator or method for identifying an upcoming transition in line with previous studies [16,48,53]. Also, all methods required specific data-treatment to yield sensible signals (Table 3). This observation across all methods for the same datasets stresses that a combination of approaches is the best way to determine whether there is a robust signal of an imminent transition in a time series.

We only analyzed time series of a simulated ecological variable (resource biomass), however, our methods can equally be applied

for time series representing any other response of interest: biological (e.g. gene expression), climatic (e.g. daily temperature), physiological (e.g. respiratory rhythm), social (e.g. numbers of tweets), or financial (i.e. price of a stock). In all these cases, if the system in question undergoes a critical transition through a fold bifurcation, we expect the indicators to behave in a similar way as we presented here. It is worthwhile testing this expectation on simulated data from such disparate systems, or even testing the indicators for other types of critical transitions than the ones we treated here. The big challenge for the future, though, is to test the indicators on real-world time series. Most studies so far have treated only subsets of indicators on real time series. Using our framework to test indicators on real-world time series will highlight limitations in the application and interpretation of the indicators other than the ones we presented here. Future work is needed towards this direction.

Nonetheless, our framework of combining metric-based and model-based indicators to detect critical transitions is encouraging as it may reduce the chance of false alarms. For instance, a systematic increase in the external noise over the period leading up to a shift can signal an increase in variance indicators [29], but not memory indicators (Table 1). However, cross-validation does not exclude the possibility of ‘missed alarms’ - cases where the indicators will not signal an approaching transition. Missed alarms can occur especially for transitions between attractors induced by major perturbations, or chaotic dynamics far from local bifurcation points [15]. Importantly, early warnings can only signal an upcoming transition if conditions slowly move the system towards a bifurcation. This excludes their applicability for instance to situations in which external forcing changes are faster than the response rate of the system [14].

Clearly the possibility of false alarms or missed signals is difficult to eliminate. Even in the case of a simulated time series that is known to be approaching a transition, certain methods may not be very informative [48]. By using single realizations from modelgenerated time series, we have been able to compare different methods on typical dynamical behaviors that occur before a critical transition. It will be worthwhile to robustly evaluate the performance of the different methods to quantify their reliability in signaling upcoming transitions. This could be done either statistically, by estimating indicators on multiple realizations of model generated time series, or by blind-testing the different methods on multiple datasets (e.g. [54]). Our results caution, however, that in all cases the performance of any method, as well as the interpretations based on them, will strongly depend on the characteristics of the actual time series tested.

In view of the limited scope of generic early warning signals, specific knowledge of the system may be of great use to reduce uncertainty. For instance, information about the noise level can help correct early warning estimates [55], or information on measurement error can be incorporated in the time-varying and threshold AR(p) model-based methods to improve estimation [38]. However, the most important source of information is insight about the drivers (or slow variables) that affect the stability properties of the system. For example, incorporating dynamics of drivers in the general model structure of time-varying AR(p) or Drift-Diffusion-Jump nonparametric model-based methods can greatly improve the estimation of early warnings. In other cases, information on drivers may offer evidence in support of concordant indicators, or can help explain why different indicators give different results [5].

In addition, driver-response relationships can help build mechanistic models of how the system works. On the one hand, such models can be used for estimating early warnings directly.

For instance, generalized models in the presence of limited data can help measure critical slowing down [56]. Early warnings combined with dynamic linear modeling also can improve the estimation of indicators when information on mechanisms is limited [28]. On the other hand, such models can be used for building null models to statistically test the significance of most indicators.

Unfortunately, knowledge to build such specific mechanistic models is limited in most cases. In the extreme case, the only source of information available is a time series of a response variable, as in the datasets we analyzed here. Of course, in practice there are typically some other available data on drivers, triggers, or other processes, but mechanistic understanding differs widely between systems. The families of metric- and model-based generic early warnings offer the opportunity to identify upcoming transitions even in the absence of any specific knowledge over the underlying generating process. Moreover, advances in data collection and high frequency monitoring can increase confidence in the potential of using early warnings in cases where mechanistic understanding is limited.

Such high frequency observations might also lead to considering alternative methods. For instance, for high frequency data with inherent periodicities, such as electroencephalogram (EEG) time series of neural activity, Fourier decomposition or wavelet analysis may prove useful. In the Supporting Information (Fig. S4), we illustrate the potential application of wavelet analysis for such data, but such period decomposition techniques have not yet been fully tested for detecting critical transitions.

In other cases, observations of multiple time series may be available. Monitoring .1 species in a community, or measuring the activity of numerous neural cells yields multivariate time series that could enhance our ability to detect approaching transitions. In such case, multivariate indices (like covariances) can be used [23], or extensions of the univariate time-varying AR(p) models to multivariate analogs have been proposed [38]. Similarly, spatial data can be of added value as spatial information may also provide early warning signals. Some of these signals are in fact mathematical analogs of the signals in time series indicators (spatial variance [57], spatial skewness [58], spatial autocorrelation [59]), while others can be system-specific, such as patch shape [60] and patch size distribution [61,62]. These spatial indicators can be combined with the indicators for time series presented here to provide more reliable signals [53]. We treat spatial indicators in depth in a separate paper.

Clearly we face formidable uncertainty when it comes to making decisions in the prospect of potential upcoming transitions. This uncertainty stems from multiple factors including imprecise forecasts, insufficient data, and hidden nonlinearities [63,64] as well as from the peculiarities in perception and tolerance of risk. Our framework for using early warning signals may help pave the way to a more robust evaluation of the risk of imminent transitions. Testing our framework in real world datasets is the next step towards that direction.

## Supporting Information

Figure S1 Rolling Window Metrics: Autocorrelation atlag-1 (ACF(1) and AR(1)), Spectral ratio, Return rate, Standard Deviation, Coefficient of Variation, Skewness, Kurtosis for the filtered critical slowing down dataset. (TIF)

Figure S2 Rolling Window Metrics: Autocorrelation atlag-1 (ACF(1) and AR(1)), Spectral ratio, Return rate, Standard Deviation, Coefficient of Variation, Skewness,

Kurtosis for the unfiltered (original) critical slowing down dataset. (TIF)

Figure S3 Spectral densities and spectral exponent for the critical slowing down and flickering datasets. (TIF)

Figure S4 Wavelet analysis for the critical slowing down and flickering datasets. (TIF)

## Acknowledgments

This paper was based on the workshop ‘Practical Methods for Analysis of Early Warnings for Regime Shifts’ organized by VD, SRC and MS in the

## References

Santa Fe Institute, in Santa Fe, New Mexico, USA, from 10 to 12 of October 2011. We are grateful to the Santa Fe Institute and the Arizona State University for the financial support, and in particular to Sander van der Leeuw for the invitation to organize the workshop as part of the Complex Adaptive Systems Initiative. We are also grateful to Marty Anderies serving as our critical observer during the workshop. We thank Tim Cline for writing the R code for the Conditional Heteroskedasticity.

## Author Contributions

Conceived and designed the experiments: VD SRC EHvN MS. Analyzed the data: VD SRC AME VG ARI SK VL DAS EHvN. Contributed reagents/materials/analysis tools: VD SRC WAB ARI VL DAS. Wrote the paper: VD SRC AME VG ARI SK VL DAS EHvN MS.

1. Lenton TM, Held H, Kriegler E, Hall JW, Lucht W, et al. (2008) Tipping elements in the Earth’s climate system. Proc Nat Acad Sci USA 105: 1786–1793.  
2. Scheffer M, Carpenter S, Foley JA, Folke C, Walker B (2001) Catastrophic shifts in ecosystems. Nature 413: 591–596.  
3. McSharry PE, Smith LA, Tarassenko L, Martinerie J, Le Van Quyen M, et al. (2003) Prediction of epileptic seizures: Are nonlinear methods relevant? Nat Med 9: 241–242.  
4. Scheffer M (2009) Critical Transitions in Nature and Society. Princeton, New Jersey: Princeton University Press.  
5. Bestelmeyer BT, Ellison AM, Fraser WR, Gorman KB, Holbrook SJ, et al. (2011) Analysis of abrupt transitions in ecological systems. Ecosphere 2: 129.  
6. Scheffer M, Bascompte J, Brock WA, Brovkin V, Carpenter SR, et al. (2009) Early-warning signals for critical transitions. Nature 461: 53–59.  
7. Livina VN, Lenton TM (2007) A modified method for detecting incipient bifurcations in a dynamical system. Geophys Res Lett 34.  
8. Dakos V, Scheffer M, van Nes EH, Brovkin V, Petoukhov V, et al. (2008) Slowing down as an early warning signal for abrupt climate change. Proc Nat Acad Sci USA 105: 14308–14312.  
9. Drake J, Griffen B (2010) Early warning signals of extinction in deteriorating environments Nature 467: 456–459.  
10. Carpenter SR, Cole JJ, Pace ML, Batt R, Brock WA, et al. (2011) Early warnings of regime shifts: a whole-ecosystem experiment. Science 332: 1079– 1082.  
11. Kramer J, Ross J (1985) Stabilization of unstable states, relaxation, and critical slowing down in a bistable system. J Chem Phys 83: 6234–6241.  
12. Tredicce JR, Lippi GL, Mandel P, Charasse B, Chevalier A, et al. (2004) Critical slowing down at a bifurcation. Am J Phys 72: 799–809.  
13. Veraart AJ, Faassen EJ, Dakos V, van Nes EH, Lurling M, et al. (2012) Recovery rates reflect distance to a tipping point in a living system. Nature 481: 357–359.  
14. Lenton TM (2011) Early warning of climate tipping points. Nature Clim Change 1: 201–209.  
15. Hastings A, Wysham DB (2010) Regime shifts in ecological systems can occur with no warning. Ecol Lett 13: 464–472.  
16. Carpenter SR, Brock WA (2011) Early warnings of unknown nonlinear shifts: a nonparametric approach. Ecology 92: 2196–2201.  
17. Wissel C (1984) A universal law of the characteristic return time near thresholds. Oecologia 65: 101–107.  
18. Strogatz SH (1994) Nonlinear Dynamics and Chaos - With Applications to Physics, Biology, Chemistry and Engineering. Reading: Addison-Wesley Publishing Company.  
19. Held H, Kleinen T (2004) Detection of climate system bifurcations by degenerate fingerprinting. Geophys Res Lett 31.  
20. Kleinen T, Held H, Petschel-Held G (2003) The potential role of spectral properties in detecting thresholds in the Earth system: application to the thermohaline circulation. Ocean Dynamics 53: 53–63.  
21. Box GEP, Jenkins GM, Geinsel GC (2008) Time Series Analysis Forecasting and Control. New Jersey: Wiley.  
22. Ives AR, Dennis B, Cottingham KL, Carpenter SR (2003) Estimating community stability and ecological interactions from time-series data. Ecol Monogr 73: 301–330.  
23. Carpenter SR, Brock WA, Cole JJ, Kitchell JF, Pace ML (2008) Leading indicators of trophic cascades. Ecol Lett 11: 128–138.  
24. Schroeder M (1991) Fractals, Chaos, Power Laws: Minutes from an Infinite Paradise: Freeman.  
25. Biggs R, Carpenter SR, Brock WA (2009) Turning back from the brink: Detecting an impending regime shift in time to avert it. Proc Nat Acad Sci USA 106: 826–831.  
26. Peng C-K, Buldyrev S, Havlin S, Simons M, Stanley H, et al. (1994) Mosaic organization of DNA nucleotides. Phys Rev E 49: 1685–1689.  
27. Lenton TM, Livina VN, Dakos V, van Nes EH, Scheffer M (2012) Early warning of climate tipping points from critical slowing down: comparing methods to improve robustness. Philos Transact A Math Phys Eng Sci 370: 1185–1204.  
28. Carpenter SR, Brock WA (2006) Rising variance: a leading indicator of ecological transition. Ecol Lett 9: 311–318.  
29. Guttal V, Jayaprakash C (2008) Changing skewness: an early warning signal of regime shifts in ecosystems. Ecol Lett 11: 450–460.  
30. Engle RF, Hendry DF, Trumble D (1985) Small-sample properties of ARCH estimators and tests. Can J Econ 18: 66–93.  
31. Engle RF (1982) A general approach to Lagrange multiplier model diagnostics. J Econom 20: 83–104.  
32. Seekell DA, Carpenter SR, Pace ML (2011) Conditional heteroscedasticity as a leading indicator of ecological regime shifts. Am Nat 178: 442–451.  
33. Brock WA, Dechert W, Scheinkman J, LeBaron B (1996) A test for independence based upon the correlation dimension. Econom Rev 15: 197–235.  
34. Johannes M (2004) The statistical and economic role of jumps in continuoustime interest rate models. J Finance 59: 227–260.  
35. Bandi F, Nguyen T (2003) On the functional estimation of jump-diffusion models. J Econom 116: 293–328.  
36. Hardle W (1990) Applied Nonparametric Regression. Cambridge, England: Cambridge University Press.  
37. Horsthemke W, Lefever R (2006) Noise-Induced Transitions : Theory and Applications in Physics, Chemistry, and Biology. Berlin: Springer.  
38. Ives AR, Dakos V (in press) Detecting dynamical changes in nonlinear time series using locally linear state-space models. Ecosphere.  
39. Box GEP, Jenkins GM, Reinsel GC (1994) Time Series Analysis: Forecasting and Control. Englewood Cliffs, New Yersey USA: Prentice-Hall.  
40. Harvey AC (1989) Forecasting, structural time series models and the Kalman filter: Cambridge University Press.  
41. Self SG, Liang KY (1987) Asymptotic properties of maximum-likelihood estimators and likelihood ratio tests under non-standard conditions. J Am Stat Assoc 82: 605–610.  
42. Stram DO, Lee JW (1984) Variance-components testing in the longitudinal mixed effects model. Biometrics 50: 1171–1177.  
43. Livina VN, Kwasniok F, Lenton TM (2010) Potential analysis reveals changing number of climate states during the last 60 kyr. Clim Past 6: 77–82.  
44. Livina VN, Kwasniok F, Lohmann G, Kantelhardt JW, Lenton TM (2011) Changing climate states and stability: from Pliocene to present. Climate Dynam 37: 2437–2453.  
45. May RM (1977) Thresholds and breakpoints in ecosystems with a multiplicity of stable states. Nature 269: 471–477.  
46. Noy-Meir I (1975) Stability of grazing systems an application of predator prey graphs. J Ecol 63: 459–482.  
47. van Nes EH, Scheffer M (2007) Slow recovery from perturbations as a generic indicator of a nearby catastrophic shift. Am Nat 169: 738–747.  
48. Dakos V, van Nes EH, D’Odorico P, Scheffer M (2011) Robustness of variance and autocorrelation as indicators of critical slowing down. Ecology 93: 264–271.  
49. Hasselmann K (1976) Stochastic climate models, Part I: Theory. Tellus 28: 473– 485.  
50. Thompson JMT, Sieber J (2011) Predicting climate tipping as a noisy bifurcation: a review. Int J Bifurcat Chaos, 21: 399–423.  
51. Theiler J, Eubank S, Longtin A, Galdrikian B, Farmer JD (1992) Testing for nonlinearity in time-Series - the method of surrogate data. Physica D 58: 77–94.  
52. Halley JM, Kugiumtzis D (2011) Nonparametric testing of variability and trend in some climatic records. Clim Change 109: 549–568.  
53. Dakos V, Ke´fi S, Rietkerk M, van Nes EH, Scheffer M (2011) Slowing down in spatially patterned ecosystems at the brink of collapse. Am Nat 177: E153–E166.  
54. Livina VN, Ditlevsen PD, Lenton TM (2012) An independent test of methods of detecting system states and bifurcations in time-series data. Phys A 391: 485– 496.  
55. Thompson JMT, Sieber J (2011) Predicting climate tipping as a noisy bifurcation: a review. Int J Bifurcat Chaos 21: 399–423.

56. Lade SJ, Gross T (2012) Early warning signals for critical transitions: A generalized modeling approach. PLoS Comput Biol, 28: e1002360.  
57. Oborny B, Meszena G, Szabo G (2005) Dynamics of populations on the verge of extinction. Oikos 109: 291–296.  
58. Guttal V, Jayaprakash C (2009) Spatial variance and spatial skewness: leading indicators of regime shifts in spatial ecological systems. Theor Ecol 2: 3–12.  
59. Dakos V, van Nes E, Donangelo R, Fort H, Scheffer M (2010) Spatial correlation as leading indicator of catastrophic shifts. Theor Ecol 3: 163–174.  
60. Rietkerk M, Dekker SC, de Ruiter PC, van de Koppel J (2004) Self-organized patchiness and catastrophic shifts in ecosystems. Science 305: 1926–1929.  
61. Ke´fi S, Rietkerk M, Alados CL, Pueyo Y, Papanastasis VP, et al. (2007) Spatial vegetation patterns and imminent desertification in Mediterranean arid ecosystems. Nature 449: 213–217.  
62. Maestre FT, Escudero A (2009) Is the patch size distribution of vegetation a suitable indicator of desertification processes? Ecology 90: 1729–1735.  
63. Carpenter SR (2002) Regime Shifts in Lake Ecosystems: Pattern and Variation. Oldendorf/Luhe, Germany.  
64. Clark JS, Carpenter SR, Barber M, Collins S, Dobson A, et al. (2001) Ecological forecasts: An emerging imperative. Science 293: 657–660.
