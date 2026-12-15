---
key: clarke2023erl
title: "Seeking more robust early warning signals for climate tipping points: the Ratio of Spectra method (ROSA)"
doi: 10.1088/1748-9326/acbc8d
original_file: "10.1088_1748-9326_acbc8d.pdf"
extracted_with: "marker-pdf, version 2.2.1 (--mode fast), 10s"
extracted: 2026-12-15
---
## LETTERS

LETTER • OPEN ACCESS

Seeking more robust early warning signals for climate tipping points: the ratio of spectra method (ROSA)

| To cite this article: Joseph J Clarke | 2023 | 18 035006 |
|---------------------------------------|------|-----------|
|---------------------------------------|------|-----------|

View the article online for updates and enhancements.

## ENVIRONMENTAL RESEARCH

## LETTERS

## Costark LETTER

## OPEN ACCESS

RECEIVED

## Seeking more robust early warning signals for climate tipping points: the ratio of spectra method (ROSA)

30 November 2021

REVISED

16 November 2022 ACCEPTED FOR PUBLICATION 16 February 2023

PUBLISHED

28 February 2023

Original Content from

this work may be used

under the terms of the

Creative Commons

Joseph J Clarke1,∗, Chris Huntingford2, Paul D L Ritchie1 and Peter M Cox1

Attribution 4.0 licence.

<span id="page-1-0"></span>1 College of Engineering, Mathematics and Physical Sciences, University of Exeter, Exeter EX4 4QF, United Kingdom 2 UK Centre for Ecology and Hydrology, Wallingford OX10 8BB, United Kingdom

<span id="page-1-2"></span><span id="page-1-1"></span>∗ Author to whom any correspondence should be addressed.

Any further distribution

E-mail: j.j.clarke@exeter.ac.uk

Keywords: tipping points, climate, early warning signals, spectral analysis, Amazon dieback

Supplementary material for this article is available online

of this work must

maintain attribution to

## Abstract

Potential tipping points in the Earth System present challenges for society and ecosystems, especially as the global warming thresholds at which these may be triggered remain uncertain.

the author(s) and the title Fortunately, a theory of ‘critical slowing down’ has been developed which could warn of

of the work, journal citation and DOI.

(c)

approaching tipping points. Applications of this theory often implicitly assume stationary white-noise forcing, itself requiring a clean separation between forced trends and variability, which is especially difficult under contemporary climate change. This paper proposes a modified method to derive early warning signal in a system, such as the climate, which is forced by time correlated processes. The method looks at the ratio of spectra (ROSA) of a system state variable relative to a forcing variable. We demonstrate the ROSA method on an idealised forced dynamical system, before applying it to a particular challenging example from the Earth System: dieback of the Amazon rainforest. We show that ROSA identifies more examples of abrupt transitions in the Amazon than conventional early warning signals in state-of-the-art CMIP6 Earth System Models.

## 1. Introduction

The paleoclimate record contains numerous examples [1] of major components of the Earth system experiencing rapid change. Such changes can be caused by relatively small changes in external forcing, such as changes in incoming solar radiation or in greenhouse gas concentrations.

Over the last two hundred years humans have increasingly forced the climate system, primarily through the burning of fossil fuels, which has caused global warming and other related changes to the climate system. As a result there is now major scientific interest and public concern [2–4] that future temperature increases may also cause key Earth System components (so called ‘Tipping Elements’) to cross critical thresholds known as ‘Tipping Points’, undergoing rapid irreversible transitions [5]. Tipping points are typically triggered by a small change in a system parameter, such as one describing the forcing or relating to aspects of the internal

structure. Crossing some critical threshold associated with this parameter causes the system to be pushed into a qualitatively different state. Mathematically this can be described as a system passing through a bifurcation. Although different types of tipping exist [6], in the analysis here we will be concerned with so-called ‘Bifurcation-’ or ‘B-tipping’.

Pioneering work by Stommel suggested that the Atlantic Meridional Overturning Circulation (AMOC) [7] is such a tipping element, although his work predates widespread use of the term. Since then, numerous examples of potential tipping elements have been identified. For example, the Amazon Rainforest can undergo dieback [8], the Greenland icesheet can melt [9] and permafrost can thaw rapidly [3].

Sophisticated climate model simulations [10] provide evidence that tipping points can occur in the Earth System. For example, multiple instances of abrupt shifts were identified in the Coupled Model Intercomparison Project—Phase 5 [11] collection of

earth system models (ESMs) [12] and hysteresis has been found in simulations of the Antarctic Ice Sheet [13].

It is unsurprising that major transitions in important components of the Earth System would have significant impacts. As tipping points are not routinely included in integrated assessment models (IAMs) many of their impacts on society are not yet quantified, yet recent work [14] suggests including tipping points in IAMs substantially increases the Social Cost of Carbon. Impact studies of individual Tipping Points reveal significant challenges for many people. For instance, a collapse of the AMOC is projected to cause widespread cessation of arable farming in Great Britain [15]. High latitude communities face increased fire risks caused by the self-heating of soils [16] and infrastructure damage caused by a rapid increase in permafrost degradation [17].

Given the potential for major impacts, it would be useful to know the exact thresholds of these tipping points, however precision remains elusive [3]. There is almost no inter-ESM agreement on which tipping points are the most likely to happen, or on the levels of global warming that will trigger their occurrence [12]. However due to the mathematical theory of Normal Forms [18, 19], all systems approaching a B-tipping point share some common features.

For our purposes, the most important of these generic characteristics is critical slowing down. Systems generally revert to equilibrium after a small disturbance. The time to return to equilibrium is a characteristic timescale which, importantly, increases as the system approaches a tipping point, at which moment the timescale becomes infinite [20]—referred to as ‘critical slowing down’. For nearequilibrium systems, the variance of a system will increase and its autocorrelation (AC) will tend to unity as the system approaches a bifurcation [21, 22]. These statistical changes lead to the possibility of ‘Early Warning Signals’ (EWSs) of approaching Tipping Points.

Care is needed when using EWS, as we expect both AC and variance to increase as a tipping point is approached [23]. Whilst this is only strictly true in the case of near one dimensional systems (an approximation which is often made, such as by using principle component analysis to reduce the dimensionality of the system [22]), considering one quantity alone increases the chance of a false positive as that quantity may change for other reasons such as an increase in the noise variability. It should be noted that false positives can still occur even when considering both quantities. Additionally, if a transition is noise-induced (rather than bifurcation-induced) then critical speeding up is possible, where a decrease in the variance and AC can be signs of an approaching transition [24].

The technique of observing an increase in the variance and AC has been applied to the paleoclimate record, where it has been shown to give early warnings of tipping points [25]. It has also been used to suggest that for the present day, due to an increase in global temperatures, we are approaching tipping points in the Greenland Ice Sheet [26] and in the AMOC [27]. However, a key assumption when using the variance and AC as EWS is that the system is subject to a statistically stationary white-noise forcing. Unfortunately, for many components of the Earth System, the external drivers do not have variability that exhibits white noise characteristics, and so this assumption is not satisfied. For example, forcing factors in the Earth System are rarely well approximated by stationary white-noise, due to the many quasi-oscillatory modes of variability in the Earth System [28], which add peaks to the power spectrum of the forcing. For example, the Amazon Rainforest, which is of particular interest due to its risk of large-scale vegetation dieback in a potentially hotter and drier climate, experiences forcing which is coherent in space and in time, but is also strongly modulated by the El-Nino Southern Oscillation [ ˜ 29]. White noise forcing is also incompatible with long memory processes [30], such as the effect of sea ice changes on the AMOC [31]. Recently, it was shown [31] that traditional EWS can change their characteristics or disappear entirely when we relax these assumptions on the forcing. This motivates creating EWS that do not assume white noise.

There has been some investigations in using EWS with time correlated noise using generalised least squares [27, 32] and a Bayesian method [33, 34]. Here we examine a different method of estimating the critical slowing down that occurs near a bifurcation that works even in the presence of time-correlated noise.

<span id="page-2-1"></span>

## 2. Failure of early warning signals

In this section, we demonstrate how conventional EWS may fail in the presence of autocorrelated noise. Due to the fact that near a saddle node bifurcation all dynamical systems with such a bifurcation behave similarly [19], we ought to investigate the simplest bistable system exhibiting a saddle node bifurcation. Hence, we examine the system

<span id="page-2-0"></span> $\epsilon \frac { d x } { d t } = x - \frac { 1 } { 3 } x ^ 3 - \mu ( t ) + \eta ( t ) , \quad ( 1 )$  where we  $\epsilon$  defines the timescale of the system,  $\mu$  is a control parameter and  $\eta$  provides the noise. We note that there is a saddle node bifurcation when  $\mu = 2 / 3$ , corresponding to a tipping point where x transitions from a positive to a negative state. To ensure x remains in approximate equilibrium, we set ϵ to be small, we take  $\epsilon = 0 . 0 1$  throughout.

We define η by the following Ornstein–Uhlenbeck process [35]:

<span id="page-3-0"></span>
$$\frac { d \eta } { d t } = \frac { r - 1 } { \delta t } \eta + \sqrt { \frac { 1 - t ^ 2 } { \delta t } } \xi$$

where  $\xi$  is the derivative of a standard Weiner process. This choice is more transparent when looked at in discrete form, with timestep δt:

<span id="page-3-1"></span>
$$\eta _ { t + 1 } = r \eta _ t + \sqrt { 1 - r ^ 2 } \epsilon _ t$$

with  $\epsilon _ t \sim \mathcal { N } ( 0 , 1 )$ . When  $r = 0$  , this is the conventional white noise assumed in most EWS studies. However, as r approaches unity the process becomes more and more autocorrelated.

After discretizing with time step  $\delta t = 0 . 0 0 0 4$ , these equations are solved numerically using the Euler–Maruyama method [36].

## 2.1. False negatives

As a system approaches a tipping point, the conventional EWS suggest that the system should become more autocorrelated. However, if the system is subjected to autocorrelated noise, then this can act to mask the changes in the AC of the system so that such changes are no longer detectable. Furthermore, decreasing variability in the forcing can decrease the system variance even if the system is approaching a tipping point. This again acts to mask the approaching tipping point, which clearly poses problems for conventional EWS as these would present a ‘false negative’.

To illustrate this, we set  $\mu ( t ) = t$  so that system (1) has a tipping point at t = 2/3 and calculate the conventional Early Warning Signals after detrending with a second order polynomial, plotted in figure 1. Panel (A) of figure 1 shows two time series of the state variable of (1) approaching a tipping point. The series are similar, except that one of them (blue) is subject to white noise (r = 0), while the other (red) curve is driven by red noise (r = 0.99). To ensure the tipping occurs at a similar time in both cases, we reduce the magnitude of the red noise by half. Despite the qualitative similarity of the time series, the classical EWS plotted in panels (B) and (C), are very different. To assist with comparisons to the method of this paper, we plot  $\frac { 1 } { \delta t } \log A C$  instead of the AC directly. However, this transformation will have no effect on any trends.

The variance and AC show a clear rise in the white noise case, giving a clear Early Warning Signal. Whereas, for the red noise case there is no trend in the AC. The variance shows both increases and decreases. A positive trend occurs near the tipping point however this would give, if any, very little warning. Supplementary figure S3 repeats this test for 1000 different noise realisations, showing the challenge of getting EWS when the noise is very autocorrelated.

## 2.2. False positives

An additional problem with assuming the system is subject to stationary white noise is that it also implies that the variability and AC of the forcing is constant over time. However in the case of climate change, it is likely that the variability of the forcing, such as temperature, will change [37]. Increasing the variability, such as in [27], of the forcing will increase the variance of the system even if the system is not approach- (3) ing a tipping point. This is an example of a false alarm (i.e. a false positive).

An example of this phenomenon is plotted in figure 2. We have integrated (1) with  $\mu = - 1$ , hence there is no tipping point. The stochastic forcing η, described by (2), has its r value linearly increasing from  $r = 0 . 2$  at  $t = - 1$  to  $r = 0 . 7$  at  $t = 1$ . The state variable is plotted in panel (A). Although there is no tipping point crossed, because the forcing is becoming increasingly autocorrelated, the classical early warning indicators (panel (B)) falsely suggest a tipping point is approaching.

## 3. Theory

These issues motivate creating a generic early warning signal, for B-tipping, that is independent of the form of external forcing. Conceptually, the method is to ‘divide out the’ the noise process. While it is not clear how to do this directly from the time series, we show that this can be achieved if we move to the frequency domain, where it is has been shown to be possible to extract estimates of distances to bifurcation points [38], by taking a Fourier Transform of the data. Under white noise forcing, it is found that the spectrum reddens [39, 40], we look at the case where the forcing can mask this reddening.

We begin by modelling a tipping element with a state variable y that evolves in time t, and depends on a slowly evolving parameter µ. The tipping point occurs when  $\mu = \mu _ c$ . We can write this generically as:

$$\frac { d y } { d t } = f ( y , \mu ) , \quad ( 4 )$$

$$\frac { d \mu } { d t } = \epsilon g ( y , \mu ) . \quad ( 5 )$$

for some functions  $f$  and  $g$ , and  $\epsilon \ll 1$ . As  $\epsilon g ( y , \mu )$  is small, we can use the theory of fast-slow systems [41] to reduce to a one dimensional dynamical system depending only on the parameter  $\mu$ :

## dy dt = f(y,µ). (6)

At this point, we apply an additional time-dependent perturbation ξ(t), which can have a stochastic component. We now have:

<span id="page-4-0"></span>A - - -

0.3 D

- 0.0030 - 0.0025 § - 0.0020 - 0.0015 - 0.006 - 0.005 -0.004 -0.003 - 0.002 - 0.001

0.50 -0.25 0.00 0.25 0.50 0.75 1.00

Figure 1. Panel (A) shows two time series of system (1)–(3), with  $\mu ( t ) = t$  passing through a saddle node bifurcation at time  $t = 2 / 3$ . In the case of the blue curve the system is subject to white noise forcing  $( r = 0 )$ , the red curve is subject to red noise forcing (r = 0.99). Panels (B) and (C) show the classic EWS for the case of white and red noise, calculated after a quadratic detrend in a window of width 0.2 (in normalised time units or 500 data points). The AC is plotted with a solid curve and the variance with a dashed curve. The white noise case shows clear EWS, but the red noise case gives no indication of the approaching tipping point. Panel (D) shows λ calculated from ROSA, after a quadratic detrend in windows of length 0.2, in the white (blue curve) and red (red curve) noise case. The solid black line is the true value of λ. In both instances there is a clear early warning signal.

$$\frac { d y } { d t } = f ( y , \mu ) + \xi ( t ) .$$

The classical theory of EWS assumes ξ is a white noise process, however we make no such restriction. It may have both deterministic and stochastic components, we only require that its Fourier Transform exists. Linearising about a quasiequilibrium, x ∗ , (i.e. that is evolving on the slower timescale), we write y(t) =  $x ^ * + x ( t )$  to give:

<span id="page-4-1"></span> $\frac { d x } { d t } \approx - \lambda x + \xi ( t ) ,$  dt

(7) where  $\lambda = - f ' ( x ^ * , \mu )$  and the prime denotes a derivative with respect to  $x$ . Physically,  $\lambda$  represents the rate at which the system returns to equilibrium after a disturbance, and thus characterises the resilience of a system. Held and Kleinen [22] developed a technique to estimate λ under the assumption that ξ is Gaussian white noise. Here, we will relax that assumption. When  $\mu \rightarrow \mu _ c$ , which is to say that the system approaches the tipping point, then it turns out that  $\lambda \rightarrow 0$  [19]. This is the phenomenon of critical slow- (8) ing down. Our aim is to therefore identify changes in  $\lambda$ , and in particular discover any evidence of a

<span id="page-5-0"></span>A 2.3- 2.2 1.9 1.0 20 2.5 3.0 C 4.0 3.5 2.5 2.0 1.5

|             |           |      |      |      | 0.0050       |
|-------------|-----------|------|------|------|--------------|
|             |           |      |      |      | - 0.0045     |
|             |           |      |      |      | 0.0040       |
|             |           |      |      |      | - 0.0035 శ్ే |
|             |           |      |      |      | 0.0030       |
|             |           |      |      |      | 0.0025       |
|             |           |      |      |      | 0.0020       |
|             |           |      |      |      | 0.0015       |
| -0.50 -0.25 | 0.00 0.25 | 0.50 | 0.75 | 1.00 |              |

Figure 2. Panel (A) shows a time series obtained by integrating equation (1) with  $\mu = - 1$  when subject to noise described by (2) where the value of  $r$  linearly increases from  $r = 0 . 2$  to  $r = 0 . 7 .$  Panel (B) shows the classic early warning indicators: AC in the solid line and variance in the dashed line. They falsely indicate a tipping point is approaching. In panel (C) we plot λ obtained from ROSA, with the true value plotted in the dashed line. It shows no overall trend hence correctly avoiding the false positive.

decrease which would suggest an approaching tipping point, and to do this in a way that is not dependent on  $\xi$  being white noise. To achieve this, we move to the frequency domain.

We denote the Fourier transform of a function with a tilde, so that when taking the Fourier transform of (8) we have

We can rearrange equation (9), and then take the squared modulus to get:

<span id="page-5-1"></span>iω˜x(ω) = −λ˜x(ω) + ˜ξ(ω). |˜x(ω)| 2 = | ω2 + λ2 ˜ξ(ω)| 2 .

- We now define the ratio of spectra (ROSA) R(ω) =  $| \tilde { x } / \tilde { \xi } | ^ 2$  so that

<span id="page-5-2"></span>
$$R ( \omega ) = \frac { 1 } { \omega ^ 2 + \lambda ^ 2 } . \quad ( 1 1 )$$

We note that by construction R takes on a universal form for any forcing process, hence estimates of λ, (9) and thus of the distance to the tipping point, can be made from R regardless of whether the noise is time correlated or not. It also suggests an Early Warning Signal method.

The method is as follows. We now take a moving (10) window of length  $\tau _ w$ , smaller than the slow timescale 1/ϵ, but of sufficient length that we can calculate

the power spectrum of x, i.e. |˜x(ω)| 2 , and also of ξ, i.e. | ξ(ω)| 2 . With the knowledge of these power spectra, we perform a least-squares fit of equation (11) to obtain an estimate for |λ|. We then consider how |λ| varies over longer timescales, i.e. of size 1/ϵ, to see if its value changes. If our estimate for |λ| is decreasing towards zero in time this implies that a tipping point is approaching.

## 3.1. Choosing $\xi$

Unlike most EWS, our ROSA method requires knowledge of the driving process that controls the variability of the system. Therefore, using this method requires an understanding of the system. Furthermore the system must be of sufficient temporal resolution such that both  $x$  and  $\xi$  can be measured. If  $\xi$  is not chosen correctly then changes to the calculated λ could be driven by changes to the incorrectly chosen ξ, rather than a tipping point.

We argue that these requirements are not too restrictive, at least in the case of EWS for transitions caused by contemporary climate change. Many different Earth System quantities are regularly measured and many processes are understood. Furthermore to help guard against choosing the wrong ξ it could first be tested in an ESM. Note however that ESMs represent tipping elements poorly, with little agreement between models [12].

## 4. Test in simple models

We examine this ROSA method using the two test cases considered earlier in section 2; namely its ability to avoid false positives and false negatives. We calculate the power spectra of  $x$  and  $\eta$  using Welch’s method [42] after a quadratic detrend in moving windows of length 0.2. We perform a least squares fit to (11) and extract λ. We plot the results in panels (D) and (C) of figures 1 and 2 respectively.

## 4.1. Avoiding false negatives

In figure 1 we plot the case where the system is approaching a tipping point subject to white or red noise. Panel (D) provides the value of  $\lambda$  estimated from ROSA and shows a clear rise towards zero in both the white and red noise case indicating a successful warning, in contrast to the classical indicators. Furthermore, both the white and red noise estimates lie close to the true value of λ, plotted in the black curve.

## 4.2. Avoiding false positives

In figure 2 we look at the case where the system is not approaching a tipping point, but due to a reddening of the noise process the classic Early Warning Indicators give a false positive. In panel (C) we plot λ obtained from ROSA, which stays constant and close

to the true value (plotted in the dashed line). ROSA therefore avoids a false positive in this case.

## 5. Comparison to alternative methods

Recently, Boers [27] introduced a new technique, to avoid the problems introduced by noise that is not white.This was more rigorously analysed by Boettner and Boers [32]. The technique, which we refer to as the BB method, is essentially a way of regressing x˙ against x, to give an estimate for λ. This requires a model for the noise, for example that it is generated by an Ornstein–Uhlenbeck process. Significantly, the BB method makes a quasi-static assumption, such that the parameters of the noise model are assumed to be fixed in each window (although can change between windows). On the other hand, ROSA does not have such a restriction because the noise is analysed directly.

We compare the BB method with ROSA for a system defined by (1). We set  $\mu = t$  so that the system reaches a tipping point at t = 2/3. Furthermore we linearly decrease r from r = 0.99 to r = 0.0 between t = −1 and t = 1. This decreasing AC of the noise can feed through into the system’s AC, thus masking the conventional EWS. This test therefore combines the challenges of predicting a tipping point with dealing with non-stationary noise.

Both methods give estimates for −λ, which should rise to zero as the tipping point is approached. To compare the rise we compute a running Kendall  $\tau$  [43] for all data points up to that time. This quantity, bounded between −1 and 1 gives a measure of whether a sequence is increasing or decreasing. A strongly positive  $\tau$  suggests a tipping point is approaching, and a strongly negative  $\tau$  suggests one is not. To give the best Early Warning  $\tau$  should become large as long before the tipping point as possible.

We compute this for 10 noise realisations and plot the output in figure 3. Both indicators show a positive  $\tau$  near the tipping point. However, ROSA becomes positive substantially earlier than the BB method and there is less variance in the  $\tau$  values for the ROSA method, as required for a more reliable early warning indicator. This is indicative of an earlier and stronger warning than the BB method.

Nevertheless, the BB method has its advantages. It is flexible and straightforward to modify to different noise models and in many cases gives a good Early Warning Signal ahead of the tipping point. Its principle advantage over ROSA is that an explicit time series of the forcing is not required to use it. As a result, ROSA and BB should be seen as complementary methods: where data is scarce such as in paleoclimate studies, BB is more suitable but for contemporary climate change where the earliness of the warning is important ROSA is more suited.

<span id="page-7-0"></span>

| 1.00 |
|------|
| 0.75 |
| 0.50 |
| 0.25 |
| 0.00 |

| 0.6 | -0.4 | -0.2 | 0.0 | 0.2 | 0.4 | 0.6 |
|-----|------|------|-----|-----|-----|-----|
|-----|------|------|-----|-----|-----|-----|

Figure 3. A plot of running Kendall  $\tau$  values as a function of time for the ROSA (blue) and BB (red) methods. Individual realisations are plotted in faint lines and the mean value is plotted in the stronger colour. ROSA gives an earlier and more reliable warning than the BB method.

## 6. Complex models

The verification of our proposed early warning system with relatively simple conceptual models is important. However, the majority of components of the Earth System are complex, requiring highly detailed numerical models to emulate them. Hence, it is desirable to see if the technique is still successful in the case of a more complex model. The dimensionality of such models can be very high, due to their spatial extent and related heterogeneity, and because the forcing  $\xi$  is uncertain and may not be a single dominant forcing, but instead a combination of external fluctuating drivers. These individual components, when combined, make-up ‘full-form’ ESMs. There are a very large number of ESMs available, and additionally a substantial number of attributes of the Earth system amenable to investigation. Here we examine Amazon forest dieback in state-ofthe-art ESMs from the Coupled Model Intercomparison Project—Phase 6 [44] database. Recently, five (EC-Earth3-Veg, GFDL-ESM4, NorCPM1, SAM0- UNICON and TaiESM1) of seven models, which possess a Dynamic Global Vegetation Model, have been shown to feature abrupt local Amazon dieback shifts (in the IPCC defined North South American region) in an idealised run of increasing CO2 by 1% per year [45]. The algorithm used in the study (and here) detects an abrupt shift if the following three criteria are satisfied: (a) the abrupt change is fast such that

15 year period, (b) the abrupt shift contributes to at least a quarter of the total change in the run, and (c) the mean annual rate of change is more than three times the variability of the rate of changes observed in the unforced control run.

In every grid point identified as containing an abrupt shift, the time series of monthly vegetation carbon had its nonlinear trend and seasonal cycle removed using the seasonal and trend decomposition using Loess method [46]. In windows of length 50 years the conventional EWS and ROSA were calculated. We choose the 2 m air temperature as our forcing variable, which was detrended similarly to the vegetation carbon.

Although this choice of forcing variable is unlikely to capture all aspects of the forcing, there is a known connection between temperature and Amazon dieback. For example, increases in the temperature seasonal cycle amplitude reveal declines in the evaporative fraction and hence a drying over the Amazon basin [47]. Moreover, high sensitivities of the temperature seasonal cycle to global warming are more likely to incur abrupt forest dieback events [45] in CMIP6. Furthermore there is a link between temperature anomalies and Amazon productivity [48]. Therefore, the air temperature plays an important role in controlling the resilience of the forest.

For each of these indicators, we calculate the Kendall  $\tau$  statistic for the 20 year period prior to the

vegetation carbon drops by at least 2  $\mathrm { k g C m } ^ { - 2 }$  in a  $\mathrm { - }$  abrupt shift. If that  $\tau$  is above some threshold, we

<span id="page-8-0"></span>

All Models

EC-Earth3-Veg GFDL-ESM4

0.6 TaiESM1 0.8 1.0

Figure 4. The proportion of abrupt shifts in Amazon vegetation carbon detected, as a function of threshold Kendall  $\tau$  for three EWS across 5 ESMs. The blue line is the variance, the red is the AC and the black is ROSA.

count that as a detection. As we expect the variance in vegetation carbon to be higher in a high CO2 world, we only take increases in variance as a detection if the AC is not decreasing. The results, as a function of threshold value is plotted in figure 4.

We note that the algorithm will, in addition to examples of B-tipping, detect examples of N-tipping and rapid change which is not a true tipping point. As a result, no EWS will successfully detect all abrupt shifts. This also means that some of the warning signals will be false positives. However this possibility affects all the EWS so the comparison remains fair. All three EWS are capable of detecting substantial proportions of the identified abrupt shifts. Overall, we see that ROSA outperforms the traditional EWS. For individual models, ROSA detects more abrupt shifts than the AC alone and is often better than the variance. Hence, for most of the CMIP6 models considered, ROSA is able to give amore robust early warning for abrupt shifts.

## 7. Discussion and conclusions

The potential presence of tipping points in the climate system remains of particular concern. Tipping points imply that relatively small changes in forcing could trigger disproportionately large (and possibly irreversible) changes. For these reasons, it is essential to develop statistics that can identify approaching tipping points.

Although there has been much work on EWS for Tipping Points, this has tended to focus on the simple case that the system is subject to additive white noise. In this paper we have shown how EWS can be generalised to deal with more general noise characteristics. By normalising the power spectrum of the forcing, we are able to extract a time-evolving parameter λ, which robustly approaches zero as a tipping point is approached.

Approximating the driving noise as white is reasonable when r is small or when the window length

<span id="page-9-8"></span><span id="page-9-4"></span><span id="page-9-3"></span><span id="page-9-2"></span><span id="page-9-1"></span>can be chosen to be long relative to the noise’s decorrelation time. In these instances, conventional EWS will be useful. ROSA is most applicable to the cases where this choice is not possible. This is relevant to anthropogenic climate change given that the changes are fast. Our work relies on a couple of key assumptions: (a) that there is a separation of timescales; and (b) that the power spectrum of the forcing and the system is known. Assumption (b) requires having data for a sufficiently long period of time, which may prove challenging in practise. Assumption (b) is notable as other EWS, like the BB technique, do not require the forcing to be known. Although assumption (a) is typically assumed when dealing with EWS, its applicability to the rapidly changing modern climate is still an open question. As a result, future work should investigate EWS for systems without this timescale separation. Nevertheless, we believe our approach represents an increase in the flexibility and generality of EWS for tipping points in a changing climate.

<span id="page-9-10"></span><span id="page-9-9"></span><span id="page-9-7"></span><span id="page-9-6"></span><span id="page-9-5"></span>

## Data availability statement

<span id="page-9-11"></span>The data that support the findings of this study are openly available at the following URL: https://github. com/josephjclarke/BeyondWhiteNoiseEWS [49].

<span id="page-9-12"></span>

## Acknowledgments

<span id="page-9-15"></span><span id="page-9-14"></span><span id="page-9-13"></span>This work was supported by the European Research Council ‘Emergent Constraints on Climate-Land feedbacks in the Earth System (ECCLES)’ Project, Grant Agreement Number 742472 (JJC, PDLR and PMC). PMC was also supported by the European Union’s Framework Programme Horizon 2020 for Research and Innovation under Grant Agreement Number 821003, Climate-Carbon Interactions in the Current Century (4C) Project. CH acknowledges the Natural Environment Research Council National Capability Fund awarded to the UK Centre for Ecology and Hydrology.

<span id="page-9-24"></span><span id="page-9-23"></span><span id="page-9-22"></span><span id="page-9-21"></span><span id="page-9-20"></span><span id="page-9-19"></span><span id="page-9-18"></span><span id="page-9-17"></span><span id="page-9-16"></span><span id="page-9-0"></span>

## ORCID iDs

Joseph J Clarke  $\oplus$  https://orcid.org/0000-0002-6250- 1543 Chris Huntingford  https://orcid.org/0000-0002- 5941-7770 Paul D L Ritchie  https://orcid.org/0000-0002- 7649-2991 Peter M Cox  https://orcid.org/0000-0002-0679- 2219 References

[1] Brovkin V et al 2021 Past abrupt changes, tipping points and cascading impacts in the Earth system Nat. Geosci. 14 550–8

[2] Lenton T M, Rockström J, Gaffney O, Rahmstorf S, Richardson K, Steffen W and Schellnhuber H J 2019 Climate tipping points—too risky to bet against Nature 575 592–5 [3] Steffen W et al 2018 Trajectories of the Earth system in the anthropocene Proc. Natl Acad. Sci. 115 8252–9 [4] Ritchie P D L, Clarke J J, Cox P M and Huntingford C 2021 Overshooting tipping point thresholds in a changing climate Nature 592 517–23 [5] Lenton T M, Held H, Kriegler E, Hall J W, Lucht W, Rahmstorf S and Schellnhuber H J 2008 Tipping elements in the Earth’s climate system Proc. Natl Acad. Sci. USA 105 1786–93 6] Ashwin P, Wieczorek S, Vitolo R and Cox P 2012 Tipping points in open systems: bifurcation, noise-induced and rate-dependent examples in the climate system Phil. Trans.  
R. Soc. A 370 1166–84 [7] Stommel H 1961 Thermohaline convection with two stable regimes of flow Tellus 13 224–30 [8] Cox P M, Betts R A, Jones C D, Spall S A and Totterdell I J 2000 Acceleration of global warming due to carbon-cycle feedbacks in a coupled climate model Nature 408 184–7 [9] Feldmann J and Levermann A 2015 Collapse of the West Antarctic Ice Sheet after local destabilization of the Amundsen Basin Proc. Natl Acad. Sci. 112 14191–6 [10] Rahmstorf S 1995 Bifurcations of the Atlantic thermohaline circulation in response to changes in the hydrological cycle Nature 378 145–9 [11] Taylor K E, Stouffer R J and Meehl G A 2012 An overview of CMIP5 and the experiment design Bull. Am. Meteorol. Soc. 93 485–98 [12] Drijfhout S, Bathiany S, Beaulieu C, Brovkin V, Claussen M, Huntingford C, Scheffer M, Sgubin G and Swingedouw D 2015 Catalogue of abrupt shifts in Intergovernmental Panel on Climate Change climate models Proc. Natl Acad. Sci. 112 E5777–86 [13] Garbe J, Albrecht T, Levermann A, Donges J F and Winkelmann R 2020 The hysteresis of the Antarctic Ice Sheet Nature 585 538–44 [14] Dietz S, Rising J, Stoerk T and Wagner G 2021 Economic impacts of tipping points in the climate system Proc. Natl Acad. Sci. 118 e2103081118 [15] Ritchie P D L et al 2020 Shifts in national land use and food production in Great Britain after a climate tipping point Nat. Food 1 76–83 [16] Clarke J, Huntingford C, Ritchie P and Cox P 2021 The compost bomb instability in the continuum limit Eur. Phys.  
J. Spec. Top. 230 3335–41 [17] Teufel B and Sushama L 2019 Abrupt changes across the Arctic permafrost region endanger northern development Nat. Clim. Change 9 858–62 [18] Strogatz S H 2015 Nonlinear Dynamics and Chaos 2nd edn (Boca Raton, FL: CRC Press) [19] Guckenheimer J and Holmes P 1983 Nonlinear Oscillations, Dynamical Systems and Bifurcations of Vector Fields (Applied Mathematical Sciences vol 42) (New York: Springer)  $[ 2 0 ] \,$  Scheffer M  $e t \, a l$  2012 Anticipating critical transitions  $S c i e n c e$  338 344–8 [21] Scheffer M, Bascompte J, Brock W A, Brovkin V, Carpenter S R, Dakos V, Held H, Van Nes E H, Rietkerk M and Sugihara G 2009 Early-warning signals for critical transitions Nature 461 53–59 [22] Held H and Kleinen T 2004 Detection of climate system bifurcations by degenerate fingerprinting Geophys. Res. Lett. 31 1–4 [23] Ditlevsen P D and Johnsen S J 2010 Tipping points: early warning and wishful thinking Geophys. Res. Lett. 37 L19703 [24] Titus M and Watson J 2020 Critical speeding up as an early warning signal of stochastic regime shifts Theor. Ecol. 13 449–57 [25] Boers N 2018 Early-warning signals for Dansgaard–Oeschger events in a high-resolution ice core record Nat. Commun. 9 2556

[26] Boers N and Rypdal M 2021 Critical slowing down suggests that the western Greenland Ice Sheet is close to a tipping point Proc. Natl Acad. Sci. 118 1–7 [27] Boers N 2021 Observation-based early-warning signals for a collapse of the Atlantic meridional overturning circulation Nat. Clim. Change 11 680–8 [28] von der Heydt A S, Ashwin P, Camp C D, Crucifix M, Dijkstra H A, Ditlevsen P and Lenton T M 2021 Quantification and interpretation of the climate variability record Glob. Planet. Change 197 103399 [29] Jiménez-Munoz J C, Mattar C, Barichivich J, ˜ Santamaría-Artigas A, Takahashi K, Malhi Y, Sobrino J A and van der Schrier G 2016 Record-breaking warming and extreme drought in the Amazon rainforest during the course of El Nino 2015–2016 ˜ Sci. Rep. 6 33130 [30] Hurst H E 1957 A suggested statistical model of some time series which occur in nature Nature 180 494–494 [31] Kuehn C, Lux K and Neamtu A 2022 Warning signs for non-Markovian bifurcations: color blindness and scaling laws Proc. R. Soc. A 478 20210740 [32] Boettner C and Boers N 2022 Critical slowing down in dynamical systems driven by nonstationary correlated noise Phys. Rev. Res. 4 013230 [33] Heßler M and Kamps O 2022 Bayesian on-line anticipation of critical transitions New J. Phys. 24 063021 [34] Heßler M and Kamps O 2022 Quantifying resilience and the risk of regime shifts under strong correlated noise (arXiv:2204.03403) [35] Uhlenbeck G E and Ornstein L S 1930 On the theory of the Brownian motion Phys. Rev. 36 823–41 [36] Jacobs K 2010 Stochastic Processes for Physicists—Understanding Noisy Systems (Cambridge: Cambridge University Press) [37] Huntingford C, Jones P D, Livina V N, Lenton T M and Cox P M 2013 No increase in global temperature variability despite changing regional patterns Nature 500 327–30 [38] Kleinen T, Held H and Petschel-Held G 2003 The potential role of spectral properties in detecting thresholds in the Earth system: application to the thermohaline circulation Ocean Dyn. 53 53–63 [39] Kéfi S, Guttal V, Brock W A, Carpenter S R, Ellison A M, Livina V N, Seekell D A, Scheffer M, Van Nes E H and Dakos V 2014 Early warning signals of ecological transitions: methods for spatial patterns PLoS One 9 e92097 [40] Dakos V et al 2012 Methods for detecting early warnings of critical transitions in time series illustrated using simulated ecological data PLoS One 7 41010 [41] Kuehn C 2011 A mathematical framework for critical transitions: bifurcations, fastslow systems and stochastic dynamics Physica D 240 1020–35 [42] Welch P 1967 The use of fast Fourier transform for the estimation of power spectra: a method based on time averaging over short, modified periodograms IEEE Trans. Audio Electroacoust. 15 70–73 [43] Wilks D S 2019 Statistical Methods in the Atmospheric Sciences 4th edn (Amsterdam: Elsevier) [44] Eyring V, Bony S, Meehl G A, Senior C A, Stevens B, Stouffer R J and Taylor K E 2016 Overview of the Coupled Model Intercomparison Project Phase 6 (CMIP6) experimental design and organization Geosci. Model Dev. 9 1937–58 [45] Parry I, Ritchie P and Cox P 2022 Evidence of Amazon rainforest dieback in CMIP6 models EGUsphere 2022 1–11 [46] Cleveland R B, Cleveland W S, McRae J E and Terpenning I 1990 STL: a seasonal-trend decomposition J. Off. Stat. 6 3–73 [47] Ritchie P D L, Parry I, Clarke J J, Huntingford C and Cox P M 2022 Increases in the temperature seasonal cycle indicate long-term drying trends in Amazonia Commun. Earth Environ. 3 199 [48] Boulton C A, Good P and Lenton T M 2013 Early warning signals of simulated Amazon rainforest dieback Theor. Ecol. 6 373–84 [49] Clarke J J 2022 BeyondWhiteNoiseEWS Github (available at: https://github.com/josephjclarke/BeyondWhiteNoiseEWS)
