---
key: vanderbolt2021jrsi
title: "No warning for slow transitions"
doi: 10.1098/rsif.2020.0935
original_file: "10.1098_rsif.2020.0935.pdf"
extracted_with: "marker-pdf, version 2.2.1 (--mode fast), 7s"
extracted: 2026-12-17
---
royalsocietypublishing.org/journal/rsif

## Research

Cite this article: van der Bolt B, van Nes EH, Scheffer M. 2021 No warning for slow transitions. J. R. Soc. Interface 18: 20200935. https://doi.org/10.1098/rsif.2020.0935

Received: 20 November 2020

Accepted: 5 March 2021

Downloaded from https://royalsocietypublishing.org/ on 03 May 2021

## Subject Category:

Life Sciences–Earth Science interface

Subject Areas:

Bregje van der Bolt, Egbert H. van Nes and Marten Scheffer

environmental science

Department of Environmental Sciences, Wageningen University, Wageningen, The Netherlands

## Keywords:

critical transitions, resilience, critical slowing down, dynamic indicators of resilience, regime shifts, rate of forcing

## Author for correspondence:

Bregje van der Bolt

e-mail: bregje.vanderbolt@wur.nl

BvdB, 0000-0002-5601-8475

A rise in fragility as a system approaches a tipping point may be sometimes estimated using dynamical indicators of resilience (DIORs) that measure the characteristic slowing down of recovery rates before a tipping point. A change in DIORs could be interpreted as an early warning signal for an upcoming critical transition. However, in order to be able to estimate the DIORs, observational records need to be long enough to capture the response rate of the system. As we show here, the required length of the time series depends on the response rates of the system. For instance, the current rate of anthropogenic climate forcing is fast relative to the response rate of some parts of the climate system. Therefore, we may expect difficulties estimating the resilience from modern time series. So far, there have been no systematic studies of the effects of the response rates of the dynamical systems and the rates of forcing on the detectability trends in the DIORs prior to critical transitions. Here, we quantify the performance of the resilience indicators variance and temporal autocorrelation, in systems with different response rates and for different rates of forcing. Our results show that the rapid rise of anthropogenic forcing to the Earth may make it difficult to detect changes in the resilience of ecosystems and climate elements from time series. These findings suggest that in order to determine with models whether the use of the DIORs is appropriate, we need to use realistic models that incorporate the key processes with the appropriate time constants.

## 1. Introduction

Complex systems can have a tipping point: a threshold point in the conditions after which a self-enforcing feedback brings the system to a new stable state [1–3]. As a result of this feedback, systems with a tipping point have two alternative stable states over a range of conditions. For example, in the tropics, both savannahs and forest-tree cover can be found under a range of mean annual precipitation [4]. In a savannah state, grass fuels fires, thereby maintaining the open landscape. Once the tree cover becomes sufficiently dense, however, the growth of grasses and the resulting fires are suppressed, leading to a self-enforcing shift to a closed canopy state [5–7]. Similar abrupt transitions have been observed in other complex systems, such as shallow lakes [1], coral reefs [1,8] and climate systems [9]. These critical transitions can have long-term dire consequences, because the new state is stabilized by the self-enforcing feedback, making these transitions difficult to reverse [10]. As a result, a wide range of studies try to identify indicators that signal an upcoming transition [11–17]. Most of these indicators are based on the phenomenon that close to the tipping point, the system’s resilience to perturbations decreases [18]; close to the tipping point, a system recovers more slowly from a perturbation or disturbance than when it is far from a tipping point. For example, tidal marsh vegetation recovers more slowly from perturbations when inundation stress increases and the system moves closer to a tipping point [19].

A way to quantify the resilience of a system is to estimate the return rate to equilibrium [20,21]. The return rate can be determined using perturbation experiments, but this is often not possible for complex systems such as the climate system. Instead, every system is permanently subject to natural perturbations

Electronic supplementary material is available online at https://doi.org/10.6084/m9.figshare. c.5354828.

© 2021 The Authors. Published by the Royal Society under the terms of the Creative Commons Attribution License http://creativecommons.org/licenses/by/4.0/, which permits unrestricted use, provided the original author and source are credited.

Downloaded from https://royalsocietypublishing.org/ on 03 May 2021

from the environment. When one monitors the system and its relevant parameters, the system’s dynamic responses to these perturbations can be captured and used to estimate the resilience of the system. The resilience is reflected by an increase in the dynamical indicators of resilience (DIORs) variance [22] and temporal autocorrelation [23] of the system state. DIORs have been applied to time series of various complex systems, such as the climate [24], oxygen dynamics in the Mediterranean Sea [25], cyanobacteria populations [26], fresh water lakes [27] and microbial communities [28].

To estimate the DIORs, one needs observational records that are long enough to capture the slowest response time scale of the system [29]. For instance, ‘slow’ parts of the climate system, like the deep ocean and ice sheets, respond relatively slowly to changes in the forcing that is on the time scale of humans [29]. A time series of some decades may still be too short to characterize the dynamics of such slow systems.

The sampling frequency—the interval between values in the time series—is also important. Systems need to be sampled at intervals shorter than the characteristic time scales of the slowest return rate [30,31]. At one point, however, it does not help to sample at shorter intervals. For instance, sampling the temperature of the ocean every millisecond does not give more information, because the system does not respond on such short time scales.

These considerations about the length of the time series and the sampling interval are about relative rather than absolute time scales. For instance, the resilience of the postural balance of a person can be determined from a time series with a total length of just 30 s. The typical response rate for physiological meaningful postural control processes is of the order of 3 Hz (0.333 s) [32]. This implies that a time series of 30 s covers many ‘micro-recoveries’ of the system. On the other hand, the sampling frequency of 1000 Hz (1 ms) of the equipment is an overkill, as it does not carry meaningful information on the systems response [33].

While such limitations are straightforward, the problem of estimating return times as an indicator of resilience becomes more complicated if the resilience of the system is a moving target, i.e. changing in time. A particularly important example is the situation in which a change in the conditions is slowly moving the system towards a tipping point, where the system shifts to the alternative stable state, such as a lake that is slowly losing resilience due to eutrophication [1]. The typical way to monitor such changing resilience is to calculate the DIORs within a sliding moving window. This method is based on the idea that the DIORs should be estimated as the data are becoming available [12].

A decrease in the resilience of the system could be interpreted as an early warning signal for an upcoming critical transition at the tipping point [34]. This is, however, possible only under a limited set of conditions [35,36]. Otherwise, the probability of false negatives and false positives tends to become very high. In addition, strong environmental perturbations may obscure the trends in the DIORs [37] and can force a system to another state far from the tipping point. For example, when coral reefs shift due to tropical cyclones [38] or when fires cause rapid shifts in vegetation cover [39]. These limitations have led to the suggestion to abandon the term ‘early warning signal’ in this context altogether [11].

Nonetheless, there is an obvious demand for early warning signals for critical transitions. For instance, early warning for climate tipping points could have considerable social and

economic value for societies [29]. The DIORs have been shown to increase before abrupt climate transitions in the past [24]. However, how abrupt were those transitions really? And how much time would be needed to detect a loss of resilience? The rates of change in the current anthropogenic climate forcing are much faster than in the times for which we studied the ‘early warning signals’ for past transitions [40,41]. As the response rates of the oceans and icecaps are rather slow (in contrast to atmospheric systems) we may expect difficulties when it comes to assessing return rates from modern time series.

So far, there have been no systematic studies of the intertwined effects of the slowness of the dynamical system and the rates of ‘forcing’ on our chances to detect trends in the resilience from time series. Therefore, we use model-generated data of systems that gradually move towards a tipping point, to quantify how the response rate of the system affects the strength of the resilience indicators prior to a critical transition.

royalsocietypublishing.org/journal/rsif J. R. Soc. Interface 18: 20200935

## 2. Methods

## 2.1. Models description

We used four well-studied minimal models with alternative stable states to generate data with different assumptions about the system’s response rate (see electronic supplementary material, table S1, for model equations). The first model describes the logistic growth of a resource N that is harvested following a sigmoidal functional response [42]. It describes the transition from an underexploited to an overexploited state as the harvesting pressure crosses a threshold. The second model describes the nutrient dynamics of a lake [43]. At low nutrient input rates, the lake loses nutrients to the sediment or hypolimnion. Once a threshold in the nutrient input rates is passed, there is a high recycling from the sediment or hypolimnion as a result of lower oxygen levels and the lake becomes eutrophic. The third model describes a population with an Allee effect [10,44]. It describes the extinction of a population as the harvest, or loss rate, increases. The fourth model describes the dynamics of tree cover as a function of precipitation [45]. For a range of precipitation levels, this model can be in a high, intermediate or low tree cover state.

In all models, we introduced a parameter, ε, to control the speed of the system’s response. We also assume that each model is subject to random additive independent disturbances, so the general form of each model is

$$\mathrm { d } X = \varepsilon \ ( f ( X , c ) \mathrm { d } t + \sigma \mathrm { d } W ) ,$$

where f is the deterministic equation that governs the dynamics of the state variable X as a function of c, the control parameter which causes the system to switch between stable states. dW is a white noise process with a scaling factor σ.

## 2.2. Generation of the time series

In order to test whether resilience indicators signal an upcoming transition in slow systems, we ran the model for different values of ε: ranging from 0.1 to 1 with a step of 0.1. We started from equilibrium and slowly increased the control parameter to make sure that the system crosses the tipping point. We ran the model for an additional 2000 time steps with a constant value of the driver to make sure that the system has enough time to reach the new equilibrium. For each value of ε, we simulated 100 replicates.

In the main text, we focus on the results from the overharvesting model, but we analysed the effect of the time scale ε also for three other minimal models with alternative stable states (see the electronic supplementary material for details).

Downloaded from https://royalsocietypublishing.org/ on 03 May 2021

resource biomass resource biomass (N) 500 1000

|      |      | 1500 |
|------|------|------|
| 500  | 1000 | 1500 |
| time |      |      |

Figure 1. Example time series for a system that responds (a) slowly (ε = 0.1) and (b) quickly (ε = 1). The green lines indicate the threshold value, and the grey area indicates the part of the time series that is selected for standardizing. Time series are generated using the overharvesting model (see electronic supplementary material, table S1).

(N) royalsocietypublishing.org/journal/rsif J. R. Soc. Interface 18: 20200935

We used only the points in the simulated time series that correspond to the period before the transition. It is important to exclude points that are part of the transition, because due to increased serial correlation and increased variance, including these points would bias the estimate of the resilience indicators [12]. In systems with a low response rate, however, it is difficult to determine the exact onset of the transition, because the decline in the system state is more gradual than in a fast-responding system (figure 1). We defined the transition as the first point where the state variable was smaller than a specific threshold (see electronic supplementary material, table S1) for 10 consecutive time points. The threshold value is based on model runs without external perturbations in a quickly responding system (ε = 1). In these model runs the system shifts exactly at the tipping point and the moment the transition starts is clearly visible, so one can choose a threshold value for the state variable that is reached before the onset of the transition.

The response rate of the system alters not only the detectability of the resilience indicators but in practice also the length of the time series prior to the regime shift: a lower response rate increases the length of the time series prior to the regime shift, because the shift is delayed. As we focus on the slowness of the system, we standardized the generated time series and selected the 2500 data points prior to the transition. Standardizing the time series removed the statistical effects of differences in time series length of the different response rates of the system. In addition, we compared the performance of the resilience indicators for different levels of time-correlation in the noise process for the overharvesting model (see electronic supplementary material). In these scenarios, the system becomes slow to respond to changes in the forcing and the noise process, because  $\varepsilon$  scales both the deterministic equation and the noise process. When only the rate of change of the deterministic part of the model increases, however, this does not necessarily mean that the system also responds more slowly to perturbations. Therefore, we also tested for the overharvesting model how the resilience indicators perform when only the rate of change of the deterministic equations increases (see electronic supplementary material).

To show that a decrease of the response rate of the system is similar to an increase in the rate of change of the driver for discerning a change in DIORs, we performed simulations with the overharvesting model in which we kept  $\varepsilon$  constant  $( \varepsilon = 1 )$ , but changed the rate at which we changed the control parameter. In each of these simulations, we increased the value of the control parameter linearly from 1.6 to 2.8 by a fixed rate (0.0024, 0.0012, 0.0006, 0.003) per time step. We include the statistical effect that

the time series will likely be shorter when the driver changes rapidly. We take a fixed sampling interval, so if the environmental change is rapid, the system shifts earlier and we have fewer observations prior to the shift (figure 1).

All the simulated time series were produced with the software package GRIND for MATLAB (accessed at http://sparcs-center. org/grind), which used an Euler–Maruyama method to solve the stochastic equation. The estimation of the resilience indicators was performed in R v. 3.4.3 (http://www.r-project.org/) using an adapted version of the R package earlywarnings [12].

## 2.3. Resilience indicators

We calculated two different DIORs: the autocorrelation at the first lag and the standard deviation of the data. To filter out long trends that may cause autocorrelation, we subtracted a Gaussian kernel smoothing function with a predefined bandwidth from the data [12]. The remaining residuals were used for the estimation of the resilience indicators. We estimated the DIORs on the data points within a sliding window of half the size of the time series. We tested for evidence of a trend in the indicators by estimating the nonparametric Kendall rank-correlation tau statistic of the estimates of the DIORs. A strong positive correlation between time and the DIORs indicates a strong trend, which we would expect to occur when approaching a tipping a point [12].

## 2.4. Significance testing

To test whether the trends in the indicators are significant, we calculated the chance that the estimates of the indicators are due to chance alone. We produced the surrogate time series with the same power spectrum and variance as the original time series, but with random phases [46]. For each parameter setting, we generated 100 surrogate time series based on the first replicate of the generated datasets. For each of these surrogate records, we estimated the trend of the resilience indicators (as Kendall’s tau) in the same way as the original records. The 97.5th percentiles of the distributions of tau values of each set of surrogate records were considered the lower bound of the confidence interval  $( p = 0 . 0 2 5 , \text { s i n g l e - t a i l e d } ) .$ 

## 3. Results

In all models, we find consistent patterns in the trend of the resilience indicators (DIORs) for the different time scales of

| fixed change       |     |     |     |     | autocorrelation |     | fast system, fixed change |
|--------------------|-----|-----|-----|-----|-----------------|-----|---------------------------|
|                    | 0.2 |     | 0.4 |     | 0.6             | 0.8 |                           |
| Kendal             |     |     |     |     |                 |     |                           |
|                    |     | 42% |     | 65% | 82%             | 89% | 94%                       |
| standard deviation |     |     |     |     |                 |     |                           |
|                    | 0.2 |     | 0.4 |     | 0.6             | 0.8 |                           |

Downloaded from https://royalsocietypublishing.org/ on 03 May 2021 royalsocietypublishing.org/journal/rsif J. R. Soc. Interface 18: 20200935 Kendal 9% 80% 93% 96%

Figure 2. Strength of the trends in autocorrelation for the overharvesting model in the original time series ( purple) and null models (orange). The violin plots indicate the distribution of Kendall tau values for the 100 replicates for each level of ε. The size of the generated datasets is standardized to 2500 points (see Methods). The percentages represent the fraction of trends in the original time series that are significantly higher than the null models (p = 0.025, single-tailed).

the system’s response  $( \varepsilon )$ . Higher  $\varepsilon ^ { \prime } \mathrm { s }$  produce stronger positive trends for both autocorrelation and standard deviation (figure 2 and electronic supplementary material, figures S1 and S2). As the speed of the system’s response becomes slower, the number of time series that do not show a significant increase in the resilience indicators increases (electronic supplementary material, table S2). Note that we keep the lengths of the datasets fixed. These results indicate that critical transitions are indeed harder to detect when the response rate of the system is low.

When the noise process is not scaled with the system’s response (ε), the timing of the shift becomes less predictable, but on average the system shifts earlier (electronic supplementary material, figure S3). An earlier transition decreases the predictability of the transition, because the time series before the transition is shorter, and the system shifts further away from the tipping point, where the resilience of the system is higher. When the noise is weaker, the perturbations bring the system less far away from the equilibrium, and the system shifts on average closer to the tipping point, and the variation in the moment if shifting is smaller. In addition, the pattern in the DIORs is similar to the time series in which the noise process is scaled with  $\varepsilon$  (electronic supplementary material, figure S4).

When the noise process is time-correlated, the pattern in DIORs is similar for systems with noise processes that are and are not time-correlated (electronic supplementary material, figure S5). When the standard deviation of the noise process is higher, however, the system shifts earlier in a time-correlated environment than in an environment without time-correlation (electronic supplementary material, figure S6), decreasing the predictability of the transition.

The response rate of the system should be measured relative to the rate of change in the environmental driver. Therefore, we expect a similar effect of an increase in the rate of change in the environment as a decrease in the response rate of the system. To show this, we generated datasets in which the response rate of the system is the same (ε = 1), but the rate of change of the driver changes. We included here the statistical effect of a faster change on the length of the datasets, assuming that a system is usually sampled at a fixed rate. It is clear that in this scenario the indicators are indeed much harder to detect when the rate of change of the driver increases (figure 3). Also if this statistical effect is excluded by fixing the number of points in the period where the resilience decreases, we still find that DIORs are harder to detect when the rate of the driver is high (electronic supplementary material, figure S7).

## 4. Discussion

The idea that we can use DIORs to detect changes in resilience is based on the assumption that the state of a system is in some kind of equilibrium state [11]. This requires, among other things, that the environmental drivers change slowly compared to the response rate of the system. Clearly, this assumption does not always hold. Some ecosystems respond relatively slowly to changes in the environment [47,48]. Critical slowing down may be difficult to observe in such systems because the response rate of the system is slow to begin with. In this study, we studied the intertwined effects of the response rate of the system and the rate of forcing on our chances to detect critical slowing down from time series. Our analysis

<span id="page-4-0"></span>

| fixed system                                                              |        | autocorrelation |        | fixed system |  | 5 |
|---------------------------------------------------------------------------|--------|-----------------|--------|--------------|--|---|
| 0.0024                                                                    | 0.0012 |                 | 0.0006 | 0.0003       |  |   |
| royalsocietypublishing.org/journal/rsif J. R. Soc. Interface 18: 20200935 |        |                 |        |              |  |   |

Downloaded from https://royalsocietypublishing.org/ on 03 May 2021

|                    |        |     | 4 o Kendall |        |     |        |     |        |      |
|--------------------|--------|-----|-------------|--------|-----|--------|-----|--------|------|
|                    |        | 60% |             |        | 83% |        | 94% |        | 100% |
| standard deviation |        |     |             |        |     |        |     |        |      |
|                    | 0.0024 |     |             | 0.0012 |     | 0.0006 |     | 0.0003 |      |
| Kendall            |        |     |             |        |     |        |     |        |      |
|                    |        | 68% |             |        | 83% |        | 98% |        | 100% |

Figure 3. Strength of the trends for the resilience indicators for different rates of change. The violin plots indicate the distribution of Kendall tau values of the indicators determined with the hundred time series ( purple) compared to the ones determined with the null model (orange). We fixed the sampling interval so with fast change there are fewer sampling points.

shows that the statistical power at slow systems is weaker; therefore, we need more data to detect the resilience indicators in slow systems. Our analysis confirms the suspicion that the rapid rise of anthropogenic forcing to the Earth system may make it difficult to detect changes in the resilience of ecosystems and climate elements from natural time series. In our slowest models, there was still a shift visible. In more extreme cases the tipping point may unfold so slowly that it is hard to distinguish the shift. Such a system may seem to be in equilibrium, but in fact it is unstable and moving on a long transient trajectory to the alternative equilibrium. For instance, fragmented forests in England did not reach their new equilibrium after 1000 years [49]. In ecology, there are systems that have a slow time scale because their key species, like corals and trees, have long lifespans [47], and there are systems that have a delayed response because of an extinction debt that results from habitat destruction [50,51], even if the generation times of the key species are short. For example, plant species diversity in seminatural grasslands in Sweden is significantly related to past habitat connectivity with a time lag of 10–100 years [52], and changes in patterns of certain climatic variables in the early Holocene were so rapid that changes in the climatic limits for certain species exceeded their rates of dispersal and establishment. As a result, some species reached their climatic limits after thousands of years [53,54].

For a system that responds slowly, the period to monitor the system might be too short to detect critical slowing down. Long observational records are needed to determine the slowest response rate of slow systems [29]. For some systems these long records are available. For example, observational records of hundreds to thousands of years have been used to analyse long-term trends in annual growth rates of trees in response

to climatic change [55,56]. For other systems, such as the Atlantic Thermohaline Circulation, these records may need to be longer than those that are currently available [29]. Because the climate varies continuously on all time scales, the response rate of the system also depends on the time scale of climatic change on which one focuses [53]. To come back to the example of trees, monthly and annual changes in the climate induce changes in the response rate that can be recorded in tree rings, but to observe decadal to century-scale changes in the climate, long records of pollen data are needed to observe changes in abundance [53]. Since the response rate of a system should be considered relative to the speed of environmental change rather than absolute [53], the effect of the slowness of the system on the DIORs is system and situation specific. In order to assess the specific limitations in more detail, it would be important to use realistic models that incorporate the key processes in any system with the appropriate time constants.

Although the slowness of ecosystems and climate elements may be a problem when it comes to assessing their resilience when limited time is available, there is potentially a bright side to slowness when it comes to our options for managing such change. When the response is slow enough, it may be that even though the theoretical tipping point is already passed, the system responds sufficiently slowly to allow ‘catching it in free fall’ and reversing the change [47]. Again, all considerations of time scales are relative. Even extremely rapid quantum jumps in atoms can be caught using real-time monitoring and reversed during their completion [57].

The difference between this example of quantum jumps and the challenge for societies to respond to critical transitions in climate elements or ecosystems is two-fold and contradicting. On the one hand, change unfolds much more

<span id="page-5-0"></span>slowly, giving us more time. On the other hand, the social response may be slowed down by a complex set of mechanisms [58,59]. For instance, it can be hard to recognize the urgency of a problem if the change is not yet obvious and there are other, more urgent problems on the public agenda. There is also a danger that the change goes so slowly that it is invisible to society because people get used to slowly deteriorating environmental conditions. This socalled shifting baseline syndrome [60] will become especially important if the changes span several human generations. Most importantly, it requires time to reach consensus on action, especially if evidence is weak and urgency is unclear [59]. The latter point is relevant for our line of enquiry as indicators of resilience will be less reliable for slow systems.

materials. Additional data related to this paper may be requested from the authors.

Data accessibility. All data needed to evaluate the conclusions in the paper are present in the paper and/or the electronic supplementary

Authors’ contributions. All authors contributed to the design of the study. B.v.d.B. executed the study, with contributions to the code from E.H.v.N. All authors discussed the results and implications and commented on the manuscript at all stages.

Competing interests. We declare we have no competing interests. Funding. This work was carried out under the programme of the Netherlands Earth System Science Centre (NESSC), financially supported by the Ministry of Education, Culture and Science (OCW) and this work was supported by funding from the European Union’s Horizon 2020 research and innovation programme for the ITN CRITICS under grant agreement number 643073. Acknowledgements. We would like to thank Sebastian Bathiany, Ingrid van de Leemput, Pablo Rodriguez Sanchez, Jelle Lever, Usman Mirza, Sanne Gijzel and Els Weinans for detailed and helpful discussions. Arie Staal is acknowledged for ‘fueling’ the thought processes that led to this paper. Finally, we are very grateful for the useful comments of our reviewers who helped to improve the manuscript.

## References

Downloaded from https://royalsocietypublishing.org/ on 03 May 2021 royalsocietypublishing.org/journal/rsif J. R. Soc. Interface 18: 20200935  
1. Scheffer M, Carpenter S, Foley J, Folke C, Walker B. 2001 Catastrophic shifts in ecosystems. Nature 413, 591–596. (doi:10.1038/35098000)  
2. Scheffer M, Carpenter SR. 2003 Catastrophic regime shifts in ecosystems: linking theory to observation. Trends Ecol. Evol. 18, 648–656. (doi:10.1016/j.tree. 2003.09.002)  
3. Folke C, Carpenter S, Walker B, Scheffer M, Elmqvist T, Gunderson L, Holling CS. 2004 Regime shifts, resilience, and biodiversity in ecosystem management. Annu. Rev. Ecol. Evol. Syst. 35, 557–581. (doi:10.1146/annurev.ecolsys.35.021103. 105711)  
4. Hirota M, Holmgren M, Van Nes EH, Scheffer M. 2011 Global resilience of tropical forest and savanna to critical transitions. Science 334, 232–235. (doi:10.1126/science.1210657)  
5. Bond WJ. 2008 What limits trees in C₄ grasslands and savannas? Annu. Rev. Ecol. Evol. Syst. 39, 641–659. (doi:10.1146/annurev.ecolsys.39.110707.173411)  
6. Warman L, Moles AT. 2009 Alternative stable states in Australia’s Wet Tropics: a theoretical framework for the field data and a field-case for the theory. Landsc. Ecol. 24,1–13. (doi:10.1007/s10980-008- 9285-9)  
7. Liedloff AC, Cook GD. 2007 Modelling the effects of rainfall variability and fire on tree populations in an Australian tropical savanna with the Flames simulation model. Ecol. Modell. 201, 269–282. (doi:10.1016/j.ecolmodel.2006.09.013)  
8. Bellwood DR, Hughes TP, Folke C, Nyström M. 2004 Confronting the coral reef crisis. Nature 429, 827–833. (doi:10.1038/nature02691)  
9. Lenton TM, Held H, Kriegler E, Hall JW, Lucht W, Rahmstorf S, Schellnhuber HJ. 2008 Tipping elements in the Earth’s climate system. Proc. Natl Acad. Sci. USA 105, 1786–1793. (doi:10.1073/pnas. 0705414105)  
10. Scheffer M. 2009 Critical transitions in nature and society. Princeton Studies in Complexity. Princeton, NJ: Princeton University Press.  
11. Scheffer M, Carpenter SR, Dakos V, van Nes EH. 2015 Generic indicators of ecological resilience: inferring the chance of a critical transition. Annu. Rev. Ecol. Evol. Syst. 46, 145–167. (doi:10.1146/ annurev-ecolsys-112414-054242)  
12. Dakos V et al. 2012 Methods for detecting early warnings of critical transitions in time series illustrated using simulated ecological data. PLoS ONE 7, e41010. (doi:10.1371/journal.pone.0041010)  
13. Wang R, Dearing JA, Langdon PG, Zhang E, Yang X, Dakos V, Scheffer M. 2012 Flickering gives early warning signals of a critical transition to a eutrophic lake state. Nature 492, 419–422. (doi:10.1038/ nature11655)  
14. Brock WA, Carpenter SR. 2012 Early warnings of regime shift when the ecosystem structure is unknown. PLoS ONE 7, e45586. (doi:10.1371/ journal.pone.0045586)  
15. Dakos V. 2018 Identifying best-indicator species for abrupt transitions in multispecies communities. Ecol. Indic. 94, 494–502. (doi:10.1016/j.ecolind. 2017.10.024)  
16. van de Leemput IA et al. 2014 Critical slowing down as early warning for the onset and termination of depression. Proc. Natl Acad. Sci. USA 111, 87–92. (doi:10.1073/pnas.1312114110)  
17. Lenton TM, Livina VN, Dakos V, van Nes EH, Scheffer  
M. 2012 Early warning of climate tipping points from critical slowing down: comparing methods to improve robustness. Phil. Trans. R. Soc. A 370, 1185–1204. (doi:10.1098/rsta.2011.0304)  
18. Holling CS. 1973 Resilience and stability of ecological systems. Annu. Rev. Ecol. Syst. 4,1–23. (doi:10.1146/annurev.es.04.110173.000245)  
19. Van Belzen J et al. 2017 Vegetation recovery in tidal marshes reveals critical slowing down under increased inundation. Nat. Commun. 8, 15811. (doi:10.1038/ncomms15811)  
20. Wissel C. 1984 A universal law of the characteristic return time near thresholds. Oecologia 65, 101–107. (doi:10.1007/BF00384470)  
21. van Nes EH, Scheffer M. 2007 Slow recovery from perturbations as a generic indicator of a nearby catastrophic shift. Am. Nat. 169, 738–747. (doi:10. 1086/516845)  
22. Carpenter SR, Brock WA. 2006 Rising variance: a leading indicator of ecological transition. Ecol. Lett. 9, 311–318. (doi:10.1111/j.1461-0248.2005.00877.x)  
23. Ives AR. 1995 Measuring resilience in stochastic systems. Ecol. Monogr. 65, 217–233. (doi:10.2307/ 2937138)  
24. Dakos V, Scheffer M, van Nes EH, Brovkin V, Petoukhov V, Held H. 2008 Slowing down as an early warning signal for abrupt climate change. Proc. Natl Acad. Sci. USA 105, 14 308–14 312. (doi:10.1073/pnas.0802430105)  
25. Hennekam R, van der Bolt B, van Nes EH, de Lange GJ, Scheffer M, Reichart G. 2020 Early-warning signals for marine anoxic events. Geophys. Res. Lett. 47, e2020GL089183. (doi:10.1029/2020GL089183)  
26. Veraart AJ, Faassen EJ, Dakos V, van Nes EH, Lürling M, Scheffer M. 2012 Recovery rates reflect distance to a tipping point in a living system. Nature 481, 357–359. (doi:10.1038/nature10723)  
27. Carpenter SR et al. 2011 Early warnings of regime shifts: a whole-ecosystem experiment. Science 332, 1079–1082. (doi:10.1126/science.1203672)  
28. Dai L, Vorselen D, Korolev KS, Gore J. 2012 Generic indicators for loss of resilience before a tipping point leading to population collapse. Science 336, 1175–1177. (doi:10.1126/science.1219805)  
29. Lenton TM. 2011 Early warning of climate tipping points. Nat. Clim. Chang. 1, 201–209. (doi:10.1038/ nclimate1143)  
30. Held H, Kleinen T. 2004 Detection of climate system bifurcations by degenerate fingerprinting. Geophys. Res. Lett. 31, L23207. (doi:10.1029/2004GL020972)  
31. Thompson JMT. 2011 Predicting climate tipping as a noisy bifurcation: a review. Int. J. Bifurc. Chaos 21, 399–423. (doi:10.1142/S0218127411028519)  
32. Kanekar N, Lee Y-J, Aruin AS. 2014 Frequency analysis approach to study balance control in

individuals with multiple sclerosis. J. Neurosci. Methods 222, 91–96. (doi:10.1016/j.jneumeth. 2013.10.020)  
33. Gijzel SMW et al. 2018 Dynamical indicators of resilience in postural balance time series are related to successful aging in high-functioning older adults.  
J. Gerontol. A Biol. Sci. Med. Sci. 74, 1119–1126. (doi:10.1093/gerona/gly170)  
34. Scheffer M et al. 2009 Early-warning signals for critical transitions. Nature 461, 53–59. (doi:10. 1038/nature08227)  
35. Dakos V, Carpenter SR, van Nes EH, Scheffer M. 2015 Resilience indicators: prospects and limitations for early warnings of regime shifts. Phil. Trans. R. Soc. Lond. B 370, 20130263. (doi:10.1098/ rstb.2013.0263)  
36. Boettiger C, Ross N, Hastings A. 2013 Early warning signals: the charted and uncharted territories. Theor. Ecol. 6, 255–264. (doi:10.1007/s12080-013- 0192-6)  
37. Perretti CT, Munch SB. 2012 Regime shift indicators fail under noise levels commonly observed in ecological systems. Ecol. Appl. 22, 1772–1779. (doi:10.1890/11-0161.1)  
38. Roff G, Doropoulos C, Zupan M, Rogers A, Steneck RS, Golbuu Y, Mumby PJ. 2015 Phase shift facilitation following cyclone disturbance on coral reefs. Oecologia 178, 1193–1203. (doi:10.1007/ s00442-015-3282-x)  
39. Falk DA. 2017 Restoration ecology, resilience, and the axes of change. Ann. Missouri. Bot. Gard. 102, 201–216. (doi:10.3417/2017006)  
40. Zeebe RE, Ridgwell A, Zachos JC. 2016 Anthropogenic carbon release rate unprecedented during the past 66 million years. Nat. Geosci. 9, 325–329. (doi:10.1038/ngeo2681)  
41. Joos F, Spahni R. 2008 Rates of change in natural and anthropogenic radiative forcing over the past 20,000 years. Proc. Natl Acad. Sci. USA 105, 1425–1430. (doi:10.1073/pnas.0707386105)  
42. May RM. 1977 Thresholds and breakpoints in ecosystems with a multiplicity of stable states. Nature 269, 471–477. (doi:10.1038/269471a0)  
43. Carpenter SR, Ludwig D, Brock WA. 1999 Management of eutrophication for lakes subject to potentially irreversible change. Ecol. Appl. 9, 751. (doi:10.1890/1051-0761(1999)009[0751:MOEFLS]2. 0.CO;2)  
44. Courchamp F, Clutton-Brock T, Grenfell B. 1999 Inverse density dependence and the Allee effect. Trends Ecol. Evol. 14, 405–410. (doi:10.1016/S0169- 5347(99)01683-3)  
45. van Nes EH, Hirota M, Holmgren M, Scheffer M. 2014 Tipping points in tropical tree cover: linking theory to data. Glob. Chang Biol. 20, 1016–1021. (doi:10.1111/gcb.12398)  
46. Ebisuzaki W. 1997 A method to estimate the statistical significance of a correlation when the data are serially correlated. J. Clim. 10, 2147–2153. (doi:10.1175/1520-0442(1997)010<2147:AMTETS> 2.0.CO;2)  
47. Hughes TP, Linares C, Dakos V, van de Leemput IA, van Nes EH. 2013 Living dangerously on borrowed time during slow, unrecognized regime shifts. Trends Ecol. Evol. 28, 149–155. (doi:10.1016/j.tree. 2012.08.022)  
48. Karssenberg D, Bierkens MFP, Rietkerk M. 2017 Catastrophic shifts in semiarid vegetation-soil systems may unfold rapidly or slowly. Am. Nat. 190, E145–E155. (doi:10.1086/694413)  
49. Vellend M, Verheyen K, Jacquemyn H, Kolb A, Van Calster H, Peterken G, Hermy M. 2006 Extinction debt of forest plants persists for more than a century following habitat fragmentation. Ecology 87, 542–548. (doi:10.1890/05-1182)  
50. Tilman D, May RM, Lehman CL, Nowak MA. 1994 Habitat destruction and the extinction debt. Nature 371, 65–66. (doi:10.1038/371065a0)  
51. Krauss J et al. 2010 Habitat fragmentation causes immediate and time-delayed biodiversity loss at different trophic levels. Ecol. Lett. 13, 597–605. (doi:10.1111/j.1461-0248.2010.01457.x)  
52. Lindborg R, Eriksson O. 2004 Historical landscape connectivity affects present plant species diversity. Ecology 85, 1840–1845. (doi:10.1890/ 04-0367)  
53. Webb T. 1986 Is vegetation in equilibrium with climate? How to interpret late-Quaternary pollen data. Vegetatio 67, 75–91. (doi:10.1007/ BF00037359)  
54. Davis MB, Woods KD, Webb SL, Futyma RP. 1986 Dispersal versus climate: expansion of Fagus and Tsuga into the Upper Great Lakes region. Vegetatio 67, 93–103. (doi:10.1007/BF00037360)  
55. Salzer MW, Hughes MK, Bunn AG, Kipfmueller KF. 2009 Recent unprecedented tree-ring growth in bristlecone pine at the highest elevations and possible causes. Proc. Natl Acad. Sci. USA 106, 20 348–20 353. (doi:10.1073/pnas.0903029106)  
56. Andreu-Hayles L, Planells O, Guttierez E, Muntan E, Helle G, Anchikaitis K, Schleser G. 2011 Long treering chronologies reveal 20th century increases in water-use efficiency but no enhancement of tree growth at five Iberian pine forests. Glob. Change Biol. 17, 2095–2112. (doi:10.1111/j.1365-2486. 2010.02373.x)  
57. Minev ZK et al. 2019 To catch and reverse a quantum jump mid-flight. Nature 570, 200–204. (doi:10. 1038/s41586-019-1287-z)  
58. Biggs R, Carpenter SR, Brock WA. 2009 Turning back from the brink: detecting an impending regime shift in time to avert it. Proc. Natl Acad. Sci. USA 106, 826–831. (doi:10.1073/pnas.0811729106)  
59. Scheffer M, Westley F, Brock W. 2003 Slow response of societies to new problems: causes and costs. Ecosystems 6, 493–502. (doi:10.1007/PL00021504)  
60. Soga M, Gaston KJ. 2018 Shifting baseline syndrome: causes, consequences, and implications. Front. Ecol. Environ. 16, 222–230. (doi:10.1002/fee. 1794) royalsocietypublishing.org/journal/rsif J. R. Soc. Interface 18: 20200935 Downloaded from https://royalsocietypublishing.org/ on 03 May 2021
