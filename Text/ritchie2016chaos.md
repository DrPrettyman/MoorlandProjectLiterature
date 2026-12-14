---
key: ritchie2016chaos
title: "Early-warning indicators for rate-induced tipping"
doi: 10.1063/1.4963012
file_version: "arXiv preprint arXiv:1509.01696; page numbers differ from the published version"
original_file: "ritchie2016.pdf"
extracted_with: "marker-pdf, version 2.2.1 (--mode fast), 16s"
extracted: 2026-12-14
---
## Early-warning indicators for rate-induced tipping

Paul Ritchie1, a) and Jan Sieber1, b)

Centre for Systems, Dynamics and Control, College of Engineering, Mathematics and Physical Sciences, Harrison Building, University of Exeter, Exeter, EX4 4QF, United Kingdom

(Dated: 26 September 2016)

arXiv:1509.01696v5 [math.DS] 23 Sep 2016

A dynamical system is said to undergo rate-induced tipping when it fails to track its quasi-equilibrium state due to an above-critical-rate change of system parameters. We study a prototypical model for rate-induced tipping, the saddle-node normal form subject to time-varying equilibrium drift and noise. We find that both most commonly used early-warning indicators, increase in variance and increase in autocorrelation, occur not when the equilibrium drift is fastest but with a delay. We explain this delay by demonstrating that the most likely trajectory for tipping also crosses the tipping threshold with a delay and therefore the tipping itself is delayed. We find solutions of the variational problem determining the most likely tipping path using numerical continuation techniques. The result is a systematic study of the most likely tipping time in the plane of two parameters, distance from tipping threshold and noise intensity.

Keywords: Tipping point, rate-induced, noise-induced, early-warning indicators

The notion of tipping describes the phenomenon that at certain critical levels or rates the output of a system changes disproportionately compared to the change in input. Two particular examples in climate science are the possible collapse of the Atlantic Meridional Overturning Circulation (AMOC) due to increasing freshwater input or the sudden release of carbon in peatlands due to an external temperature increase above a critical rate (the compost bomb instability1 ). There is an ongoing debate, for example, in climate science2 and ecology3 whether it is possible to find earlywarning indicators robustly in time series of system outputs before tipping occurs.

This paper focuses on the case of rate-induced tipping, which describes the scenario where a system fails to track its equilibrium due to a rapid change in parameters. We show that two popular candidates for early-warning indicators in time series, an increase in autocorrelation and an increase in variance, appear to give a delayed warning signal for tipping. We study the phenomenon by looking at the interaction of rate-induced tipping and noise. We find that the most likely time for the noise to kick the system over the threshold (which is a curve in phase space) is after the point where the threshold is closest to the equilibrium. We investigate this tipping (and, correspondingly, early-warning) delay systematically depending on two parameters: the distance of the parameter drift speed from its critical value and the noise intensity. We find that the delay is larger for smaller noise-intensity.

## I. INTRODUCTION

Tipping events are often described as sudden, disproportionate changes in output levels caused by small changes to input levels4 . These can be irreversible events that have huge, unwanted consequences. Therefore, the study of early-warning indicators is of great interest and so recent research has developed and analyzed early-warning indicators, see Lenton 5 for a review up to 2011 and Williamson and Lenton 6 for references to later results. A few currently debated examples of complex systems deemed vulnerable to tipping from climate science, ecology and financial markets are: the abrupt reductions in Arctic summer sea ice7 , the collapse of the Atlantic Meridional Overturning Circulation (AMOC)8 , the dieback of the Amazon rainforest9 , Australian ecosystems10, the light-driven regime shifts in polar ecosystems11, the collapse of coral reefs due to global warming and ocean acidification12, and crashes and rebounds of financial markets13. See also Lenton et al. 14 for a list of policy-relevant tipping elements in the climate system. Ashwin et al. 15 identified a few mathematical mechanisms behind the observed phenomena, attempting a classification:

• Bifurcation-induced tipping (Slow passage through a bifurcation)  
• Noise-induced tipping (Transition between attractors due to random fluctuations)  
• Rate-induced tipping (Failure to track a continuously changing quasi-steady state).

This paper studies how a system that is close to a rate-induced tipping event behaves under the influence of additive noise. We look at a prototypical system, the saddle-node normal form with additive noise and a ramped shift of the equilibrium as proposed by Ashwin et al. 15 . (A more general definition and further properties of rate-induced tipping are given by Ashwin,

<span id="page-0-1"></span><span id="page-0-0"></span>

a)pdlr201@exeter.ac.uk b)J.Sieber@exeter.ac.uk

Perryman, and Wieczorek 4 .) Two early-warning indicators that are commonly used for bifurcation-induced tipping with noise are an increase of autocorrelation and an increase in variance in observed time series of system outputs16. The most common argument, why a generic output time series of a system approaching bifurcationinduced tipping should show an increase in autocorrelation and variance assumes that the bifurcation of the deterministic part is a saddle-node bifurcation. Far away from the bifurcation one can think of the state of the system as the position of an overdamped particle at the bottom of a slowly softening potential well. Any small perturbation or disturbance will relax back to the equilibrium with a large decay rate17. As the bifurcation is approached, the potential well will become shallower, that is, the decay rate will decrease18. Thus, any disturbance or perturbation will have an increased and more longlasting effect such that, in the presence of noise, autocorrelation and variance in observed time series increases.

In practice, the early-warning indicators are used on observational time series data of systems where quantitatively accurate models are unavailable, such as palaeoclimate temperature and CO2 proxies19 and lake eutrophication20. In the cited cases the early-warning indicators were not used for prediction (as they were about events in the past), but as evidence for (or against) the presence of underlying tipping mechanisms. For example, Dakos et  $a l . ^ { 2 1 }$  used an increase in autocorrelation in a sequence of palaeoclimate time series as evidence for bifurcation-induced tipping while Ditlevsen and Johnsen 19 used the absence of the increase in variance (and the inconclusive behavior of the autocorrelation) as evidence that the Dansgaard-Oeschger events are a case of noise-induced tipping. Similarly, the presence of earlywarning indicators in simulation data from a global circulation model showing a collapse of the Atlantic Meridional Overturning circulation (AMOC) through freshwater input was used as evidence for a bifurcation-induced tipping event2 . All of the cited studies base their arguments on the knowledge that, close to a bifurcationor noise-induced tipping point the system (after detrending) behaves like an Ornstein-Uhlenbeck (OU) process. For the OU process one can infer from observed autocorrelation and variance the underlying linear decay rate, thus, permitting conclusions about the approach (or lack of it) of the equilibrium to a saddle-node bifurcation. This paper studies the effect of noise on the third mechanism from the list by Ashwin et al. 15 , rate-induced tipping, with the goal to aid identification of this type from time series.

In contrast to bifurcation-induced tipping, rateinduced tipping is failure of the system to track the continuously changing quasi-steady state15. Unlike bifurcation-induced tipping, at each moment in time there exists a stable (quasi-)equilibrium but the rate at which this steady state shifts determines whether the system tips or not.

The effect of rate-induced tipping has been described only relatively recently. In particular, within climate science Wieczorek et al. 1 considered a model for carbon storage and release in peatland soil, which showed the compost bomb instability. In their model an increase in temperature above a critical rate results in a release of carbon into the atmosphere from combustion of compost heaps. A higher CO2 concentration in the atmosphere, creates further warming and thus triggering a positive feedback loop within the system22. This is an example of rate-induced tipping as for every fixed atmospheric temperature there exists a globally stable steady state but the rapidity of the temperature increase causes sharp peaks of carbon release. Other examples of rate-induced tipping include the switching off of the AMOC due to the rate of increase of CO2 in the atmosphere23. Scheffer  $e t \ a l . ^ { 2 4 }$  find in a plant-herbivore model the critical rates of plant growth causing a rate-induced transition from a herbivore controlled state to a vegetated state.

Rate-induced tipping is not associated to a loss of stability of equilibrium and thus cannot be explained using stability theory for equilibria25. An appropriate analogue to the“overdamped particle in a softening well” illustration for bifurcation-induced tipping is to think of an overdamped particle in a moving well. In contrast to bifurcation-induced tipping, the shape of the potential well remains constant but instead shifts at varying rates. The faster the shift the further the particle drifts away from the bottom of the well, up the side and thus closer to the saddle and escaping. Hence, there is no change in stability of the potential well, only the location of where the state is in terms of the potential. As a consequence, Ashwin  $\textit { e t a l . } ^ { 1 5 }$  remarked there is no reason to assume why the early-warning indicators: autocorrelation and variance can still give useful predictions.

This paper builds on the work of Ashwin et al. 15 , which introduced a prototypical model for deterministic rate-induced tipping. We will consider the effect of additive white noise on this prototype model of rate-induced tipping. This models fluctuations/uncertainties that exist in various systems, for example the climate system. It also permits us to study early-warning indicators. The aim of this paper is to demonstrate that autocorrelation and variance will show an increase. However, this increase occurs with a delay, which is related to a delay in the actual tipping.

The paper is structured as follows: Section II describes the basic properties of the deterministic prototype model for rate-induced tipping introduced by Ashwin et al. 15 . Section III explores the apparent delay of the earlywarning indicators for noise and rate-induced tipping. In Section IV we set up a boundary-value problem for most likely tipping paths, the sequence of continuation steps to solve this boundary-value problem are presented in Section V. In Section VI the most likely tipping path is discussed for a fixed set of system parameters, and in Section VII analysis of most likely paths for all relevant system parameters using numerical continuation is cov-

ered. Section VIII discusses results of delay in the context of autonomous systems before, Section IX presents some concluding remarks.

<span id="page-2-0"></span>

## II. THE DETERMINISTIC BACKBONE — A

## PROTOTYPE FOR RATE-INDUCED TIPPING

A prototype model for rate-induced tipping was introduced by Ashwin  $e t a l . ^ { 1 5 }$ . The model is a scalar ordinary differential equation (ODE) for the variable  $x ( t ) \in \mathbb { R }$ :

<span id="page-2-1"></span> $\dot { x } = f ( x , \lambda ) = ( x + \lambda ) ^ 2 - 1 .$  (1) which, is the normal form for the saddle-node bifurcation. We have set the normal form parameter equal to 1 w.l.o.g. (corresponding to a choice of scale for x and time). The ODE (1) has two \lambda-dependent families of equilibria, one stable at  $x _ { \text { e q } } ^ { ( S ) } ( \lambda ) = - \lambda - 1$  and one unstable at  $x _ { \text { e q } } ^ { ( u ) } ( \lambda ) =$  -\lambda + 1. The equilibria are separated by a distance of 2. These families of equilibria  $x _ { \mathrm { e q } } ^ { ( s ) } ( \lambda )$  and  $x _ { \mathrm { e q } } ^ { ( u ) } ( \lambda )$  form straight lines in the  $( \lambda , x )$  - plane and will be referred to as  $W _ { 0 } ^ { s }$  and  $W _ { 0 } ^ { u }$  respectively (see Figure 2). Equation (1) is the saddle-node normal form shifted by \lambda, for which we assume dependence on time in the form of a ramp (see Figure 1):

<span id="page-2-4"></span>
$$\lambda ( t ) = \frac { \lambda _ { \max } } { 2 } \left [ \tan \left ( \frac { \lambda _ { \max } d ^ 2 } { 2 } \right ) + 1 \right ] \quad ( 2 )$$

<span id="page-2-3"></span>where  $\lambda _ { \mathrm { m a x } }$  (distance) and  $\epsilon$  (speed) are the shape parameters of the ramp-like shift. The time-derivative of

10

ODE in the (x,\lambda) phase plane (as done by Ashwin et al. 15):

<span id="page-2-6"></span>= 0, 0) = (+) - 1

<span id="page-2-2"></span>Notice that (5) is coupled to (4), but there is no coupling in the other direction. Figure 2 displays all qualitatively

10

FIG. 1: Time profile of shift parameter  $\lambda ( t ) ,$  equation (2), where the black dashed lines indicate the transition period for  $\lambda _ { \max } = 3 , \epsilon = 1$ 

 $\lambda ( t )$  is of most interest here as this determines the rate of shift for the (now quasi-) equilibria  $x _ { c _ 1 } ^ { ( s ) }$  and  $x _ { c _ 1 } ^ { ( a ) }$ . The time derivative of \lambda is

<span id="page-2-5"></span>
$$\frac { d \lambda } { d t } = \frac { e \lambda _ { \max } ^ 2 } { 4 } \left [ \sec h ^ 2 \left ( \frac { \lambda _ { \max } e t } { 2 } \right ) \right ] = \epsilon \lambda ( \lambda _ { \max } - \lambda ) . \quad ( 3 )$$

This time derivative reaches its maximum at t = 0 and so, for a fixed ramp height \lambda\_{mak, \epsilon is directly proportional to the maximal rate of shift at t = 0.

We note that (3) is also an ODE for \lambda such that the prototype model can be considered as a two-dimensional

(0

(a) (b) (S.) , W W

(e)

(f)

FIG. 2: Time profiles (a),(c),(e) and phase planes (b),(d),(f) of system (4)–(5) for  $\epsilon < \epsilon _ { c }$  - (a),(b),  $\epsilon = \epsilon _ { c }$  - (c),(d) and  $\epsilon > \epsilon _ { c }$  - (e),(f). Black dashed curves are the stable  $W _ 0 ^ { s }$  and unstable  $W _ 0 ^ { u }$  equilibria in the limit  $\epsilon = 0$ , blue and red curves are the unstable and stable manifolds,  $W ^ { u } ( S _ { - } )$  and  $W ^ { s } ( U _ { + } )$  , respectively  $( \lambda _ { \max } = 3 ) .$ 

different phase portraits possible for (4)–(5) in panels 2b, 2d and 2f. The system has 4 equilibria, S. (a saddle) and  $U _ { - }$  (a source) on the  $\lambda = 0$  line, and  $S _ { + }$  (a sink) and  $U _ { + }$  (a saddle) on the  $\lambda = \lambda _ { \max }$  line. The upper and lower black dashed lines represent the family of unstable W\_}^ and stable  $W _ { 0 } ^ { s }$  quasi-equilibria in the limit  $\epsilon = 0$ , respectively. The blue curve is the unstable manifold W"(S-.) of the saddle S-, and the red curve is the stable manifold  $W ^ { s } ( U _ { + } )$  of the saddle  $U _ { + } .$  The panels 2a, 2c and 2e show the time profiles for x on the invariant manifolds  $W ^ u ( S _ - )$  and  $W ^ s ( U _ + )$  (using the same color coding).

One can see that the time profile and the phase portrait of the unstable manifold W " (S-) and the stable manifold  $W ^ { s } ( U _ { + } )$  (Figures 2a and 2b) deviate increasingly from the quasi-equilibrium families  $W _ { 0 } ^ { u }$  and  $W _ { 0 } ^ { s }$  for increasing  $\epsilon$ . For small  $\epsilon , W ^ u ( S _ - )$  is close to  $W _ 0 ^ s$  , but, for increasing  $\epsilon , W ^ u ( S _ - )$  moves further apart from  $W _ 0 ^ s$ . The unstable manifold  $W ^ { u } ( S _ { - } )$  converges for  $t \, \rightarrow \, \infty$  to the stable node  $S _ +$  for  $\epsilon < \epsilon _ c$ . The red curve is the stable manifold W \*(U\_+), which forms a separatrix partitioning the plane into two regions. In the region below the separatrix all trajectories are attracted to the stable node S\_4, but in the region above the repelling stable manifold W\*(U\_+), all trajectories will escape to +\infty in finite time. Notice that the two manifolds  $W ^ { u } ( S _ { - } )$  and  $W ^ { s } ( U _ { + } )$  are closest at  $\lambda = \lambda _ { \max } / 2$  , when the time-derivative  $\lambda$  (equation (3)) is at its maximum. This is due to the reflection symmetry within the system (4), (5)

around the point  $( x _ c , \lambda _ c ) = ( - 1 . 5 , 1 . 5 )$ .

At a critical  $\epsilon ,$  denoted  $\epsilon _ c , W ^ s ( U _ + )$  and  $W ^ u ( S _ - )$  form a heteroclinic connection between the two saddles S\_. and U\_4, as depicted in Figures 2c, 2d. Perryman and Wieczorek 26 observed that the critical value  $\epsilon _ c$  equals 4/3 and that the connecting orbit is the line

 $x = - \frac { \lambda } { 3 } - 1 \quad ( 6 )$  in the phase plane. For  $\epsilon > \epsilon _ c$ ,  $W ^ u ( S _ - )$  and  $W ^ s ( U _ + )$  change their arrangement, as displayed by Figures 2e, 2f. The unstable manifold W"(S-) no longer converges to the stable node  $S _ { + }$  such that trajectories from all initial conditions close to  $S _ -$  with  $\lambda > 0$  diverge  $( x ( t ) \rightarrow + \infty )$ . In this case the parameter \lambda is shifted at a rate that is too large for the unstable manifold W 4(S\_) to track the quasi-steady state W0 s For  $\epsilon > \epsilon _ c$  but close to  $\epsilon _ c$  this escape does not occur until \lambda is close to 3 such that one would observe the escape only when \lambda is coming to rest again, and so there appears to be a lag in the timing of escape.

In summary, for this prototype model rate-induced tipping corresponds to a global bifurcation at parameter value \epsilon\_{2, a heteroclinic connection from the stable equilibrium before the parameter ramp to the unstable equilibrium after the ramp.

<span id="page-3-0"></span>

## III. DELAY OF EARLY-WARNING INDICATORS AND DELAY OF TIPPING

For the remainder of this paper we will consider the following scenario: the speed of the parameter ramp \epsilon is less than its critical value  $\epsilon _ c = 4 / 3$  such that without noise the system will not tip. The influence of noise, which we add to the dynamics (4) of x, will cause the system to tip with a certain probability. We can control

this probability by varying noise intensity and \epsilon. We choose our parameters such that an escape of  $x$  from  $W _ { 0 } ^ { s }$  beyond  $W _ { 0 } ^ { u }$  to  $+ \infty$  is extremely unlikely for  $t$  far away from 0 (and, thus,  $\lambda$  far away from  $\lambda _ { \max } / 2$ ). We expect this escape probability to increase during the ramp of \lambda (for t 0).

The realizations of x for the prototype system (4)- (5) are governed by the stochastic differential equation (SDE):

<span id="page-3-1"></span> $\mathrm { d } X _ t = [ ( X _ t + \lambda ( t ) ) ^ 2 - 1 ] \mathrm { d } t + \sqrt { 2 D } \mathrm { d } W _ t \qquad ( 7 )$  where W\_{t is standard Brownian motion. The intensity of the noise is given by  $\sqrt { 2 D }$  where  $D$  is the diffusion coefficient. The probability density P(x, t) of the random variable  $X _ t$  in the SDE (7) is governed by the Fokker-Planck equation; a linear partial differential equation (PDE):

<span id="page-3-2"></span> $\frac { \partial P ( x , t ) } { \partial t } = D \frac { \partial ^ 2 P ( x , t ) } { \partial x ^ 2 } - \frac { \partial } { \partial x } \left ( f ( x , t ) P ( x , t ) \right ) , \quad ( 8 )$  which includes the diffusion coefficient D and drift term  $f ( x , t ) = ( x + \lambda ( t ) ) ^ { 2 } - 1 . ~ \mathrm { A p p l y i n g }$  Dirichlet boundary conditions at some  $[ x _ { \text { s t a r t } } , x _ { \text { e n d } } ]$  will cause the probability density to decay over time as realizations escape the domain. The probability of escape,  $p _ { \text { e s c } } ( t _ n )$  at time step  $t _ n$  is therefore defined as:

$$p _ { \max } ( t _ n ) = 1 - \frac { f P ( x _ 1 t _ 2 ) d x } { \int P ( x _ 1 t _ 2 t _ 2 t _ 2 ) ) d x }$$

In addition, we use (8) to compute two characteristic quantities of the density P(x, t) for (7), the lag-1 autocorrelation and the variance, shown in Figure 3. These quantities are commonly monitored in time series where one suspects an underlying parameter drift that approaches a bifurcation-induced (specifically saddle-node induced) tipping point. Both, autocorrelation and variance, should increase along the time series as the parameter comes closer to its saddle-node value (see Williamson and Lenton6 for other cases such as Hopf bifurcation). But what happens for the rate-induced tipping model?

The lag-1 autocorrelation  $a _ { n }$  is defined to be the correlation between successive  $X _ { n \Delta t }$  , separated by a time step  $\Delta t$  (we choose  $\Delta t = 0 . 0 1$ ):

- 3 • where  $X _ { n \Delta t }$  is the solution of (7) with density  $P ( \cdot , n \Delta t )$  at time step  $n \Delta t$ .

The initial condition for (8) is the stationary density of (7) with  $\lambda _ 0 = \lambda ( t _ 0 )$  restricted to the fixed domain  $x \in [ x _ { \text { s t a r t } } , x _ { \text { e n d } } ] = [ - 6 , 2 ]$ , which corresponds to the assumption that the ramp-up of \lambda starts from a stationary state. See Appendix A(a) for a study of dependence on  $x _ { \text { e n d } }$ . For this stationary starting point the system can be approximately modeled by the Ornstein-Uhlenbeck process

<span id="page-4-0"></span>

| Autocorrelation | Variance |
|-----------------|----------|
|-----------------|----------|

## (a) Autocorrelation

(b) Variance

FIG. 3: Traditional early-warning indicators; lag-1 autocorrelation and variance show a delayed response for rate-induced tipping if tipping point is assumed to be at the time t = 0 (green dashed line), the closest encounter of the stable and unstable manifolds,  $W ^ u ( S _ - )$  and  $W ^ s ( U _ + )$ . However, both indicators increase before the tipping point if assumed to be at t ≈ 1.5 (red dashed line) calculated from the peak of the escape rate in Figure 4. Parameters:  $\epsilon = 1 . 2 5$  and  $D = 0 . 0 0 8 \ ( \Delta t = 0 . 0 1 \ \mathrm { f o r \ p a n e l \ 3 a } )$ 

$$d X _ t = - \theta X _ t d t + \sqrt { 2 D } d W _ t$$

where  $\theta = - f ^ { \prime } ( - 1 , 0 ) = 2$  is the decay rate at  $S _ { - }$ . The Ornstein-Uhlenbeck process has autocorrelation and variance given by27:

Autocorrelation:  $\ \ \ \ a = \exp ( - \theta \Delta t ) \approx 1 - \theta \Delta t$ 

## Variance: V = D θ

where we set  $\Delta t = 0 . 0 1 ,$  thus, giving  $a = 0 . 9 8$  and  $V =$  0.004 in Figure 3.

We highlight that for starting at  $t _ 0 = - \infty$  the system will tip with probability one before the ramping shift begins. The time of tipping for a stationary system is approximated by Kramers’ time,  $\tau _ { K } ^ { 2 8 } , ~ ( U ( x ) =$  − R f(x)dx):

$$\tau _ K = C \exp \left ( \frac { \Delta U } { D } \right )$$

where  $\Delta U$  is the height of the potential barrier and the prefactor C depends on the curvature at the minimum and maximum of the potential. In our case for equation (7), we have constant values for  $\Delta U = 4 / 3$  and  $C = \pi .$  We consider the regime where the probability of escape from the well,  $p _ { \mathrm { e s c } } ( t ) ,$  increases by an order of magnitude during the ramping of the parameter λ:

$$\frac { 1 } { \tau _ K } \ll \max _ { t \in \mathbb { N } } p _ { \text { e s c } } ( t ) .$$

corresponds to the closest encounter of the stable and unstable manifolds,  $W ^ { u } ( S _ { - } )$  and  $W ^ { s } ( U _ { + } )$  , due to the symmetry in the deterministic part.

Figure 3 displays the lag-1 autocorrelation and variance for the time interval of most interest, namely  $t \in$  [−3, 2] when system (4), (5) is non-stationary. We observe that there is a delay in the warning for approaching the tipping point, if we take the tipping point as the time t = 0 (green dashed line). The autocorrelation (Figure 3a) has only just started to increase at t = 0. The variance (Figure 3b) shows an even longer delay in the signal. It increases noticeably only after t = 0. Ditlevsen and Johnsen 19 concluded for saddle-node induced tipping that only the presence of both indicators, increase of autocorrelation and variance, is sufficient evidence for the approach of a tipping point. When applied to rateinduced tipping, one would conclude initially that the warning will be significantly delayed from when we would expect the tipping. This warrants a systematic investigation to see when escape is most likely in close encounters with rate-induced tipping.

## A. Escape rate over time

To investigate when the escape is likely to occur we initially consider the escape rate per unit time calculated using the Fokker-Planck equation (8). The escape rate per unit time is defined as the fraction of realizations that cross a known threshold curve  $\tilde { x } ( t )$  divided by the time step  $\Delta t$ . We choose a threshold curve  $\tilde { x } ( t )$  (bright blue in Figure 4) beyond which we classify a realization as having escaped. The threshold curve is chosen such as  $\tilde { x } ( t ) = x ^ u ( t ) + y$  , where  $x ^ u ( t )$  is the unique trajectory of the deterministic part of (7) that starts at x(−10) =  $x _ 0 = - 1$  (thus,  $( x ^ u ( t ) , \lambda ( t ) )$  is close to  $W ^ u ( S _ - ) )$  and  $y = 1 . 5$  is a fixed sufficiently large deviation from  $x ^ u ( t )$ . Appendix A 2 studies systematically how the choice of threshold  $\tilde { x } ( t )$  affects the results.

Figure 4 displays the time profile (4a) and the phase portrait (4b) of the deterministic trajectory x u (t), the threshold curve  $\tilde { x } ( t )$  and the escape rate (over time and versus  $\lambda )$  obtained via (8).

In this example, we have chosen  $\epsilon = 1 . 2 5$ , which is close to  $\epsilon _ c = 4 / 3$  , and a small noise level  $D = 0 . 0 0 8$ . For this choice of ramping speed parameter , tipping would not occur in the deterministic case (D = 0). However, with a noise level of D = 0.008, roughly 36% of realizations that start with initial condition  $x ( - 1 0 ) = x _ 0$  go on to escape. As in Figure 2, the dark blue curve is the unstable manifold  $W ^ u ( S _ - )$  (the deterministic solution  $x ^ u ( t )$  , starting at  $x ( - 1 0 ) = x _ 0$  , is extremely close to it). The bright blue curve is our threshold curve  $\tilde { x } ( t )$  (see Figure 13 in Appendix A 2 how the escape time depends on the threshold).

Figure 4 shows that the escape is most likely to occur at about t = 1.5, hence, it is delayed, too. The red dashed line in Figure 3 represents the most likely time of

<span id="page-5-1"></span>

| Escape rate |                  | Escape rate |                 |   |
|-------------|------------------|-------------|-----------------|---|
| x           |                  | x           |                 |   |
|             | −10              |             |                 | 3 |
|             | (a) Time profile |             | (b) Phase plane |   |

FIG. 4: Time profile and phase plane and escape rate obtained via (8) for  $\epsilon = 1 . 2 5$  and  $D = 0 . 0 0 8$ . Dashed curves represent stable  $W _ { 0 } ^ { s }$  and unstable  $W _ { 0 } ^ { u }$  equilibria, the dark blue curve is the unstable manifold Wu (S−), the bright blue curve is the threshold curve  $\tilde { x } ( t )$  for y = 1.5.

tipping, given by the peak of the escape rate in Figure 4. Therefore taking this as our tipping point we see that there is an increase in both the autocorrelation and the variance on the approach to tipping. We conclude that for this example at least that the tipping is delayed and thus the early-warning signals can still offer forewarning of rate-induced tipping.

For a systematic study of how the time of most likely escape depends on the system parameters we formulate a variational optimization problem for the optimal path of escape.

<span id="page-5-0"></span>IV.

## MOST LIKELY (OPTIMAL) ESCAPE PATHS

## THE GENERAL VARIATIONAL PROBLEM

In this section we will formulate the ODE boundaryvalue problem (BVP) determining locally most likely paths for escape.

We define the most likely escape path as the path going maximizing the functional

from given  $x _ { 0 }$  to a given  $x _ { T }$  in a time interval  $[ t _ { 0 } , T _ { \mathrm { e n d } } ]$ 

<span id="page-5-2"></span>
$$F = \exp \left [ \frac { U _ 0 - U _ T } { 2 D } - \int _ 0 ^ { T _ { 0 , m } } \left ( \frac { x ^ 2 } { 4 D } + V _ s \right ) d t \right ] \quad ( 1 0 )$$

along the path. The terms in F are

$$U ( x , t ) = - \int f ( \vec { x } , t ) d \bar { x } ,$$

$$V _ s ( x , t ) = \frac { 1 } { 4 D } \left ( \frac { \partial U } { \partial x } \right ) ^ 2 - \frac { 1 } { 2 } \frac { \partial ^ 2 U } { \partial x ^ 2 } - \frac { 1 } { 2 D } \frac { \partial U } { \partial t ^ 2 } , \quad ( 1 1 )$$

U0 = U(x0, t0), UT 2 = U( ∂x2 xT , Tend).

The quantity U is the potential of the deterministic part f of the SDE (7) such that (7) can be written in terms of U(x, t):

<span id="page-5-3"></span>(12  $d X _ t = - \frac { \partial U ( X _ t , t ) } { \partial X _ t } d t + \sqrt { 2 D d W _ t } . \quad ( 1 2 )$ 

For a differentiable path x the functional F equals the probability of a realization  $X _ t$  following a sequence of infinitesimally small intervals  $[ x ( k \Delta t ) - \delta / 2 , x ( k \Delta t ) + \delta / 2 ]$  in the limit  $0 < \delta \ll \Delta t \ll 1$  (up to a constant factor independent of x). Recall, that the random variable  $X _ t$  had a probability density function P(x, t) given by the linear Fokker-Planck equation (8), from which the functional F is derived. See Zhang 29 , (p. 25-31) for a detailed derivation of the functional F from equations (10)-(12) for a time independent potential U(x) (a simple extension is made for a time dependent potential U(x, t) in Lin and  $\text { H o } ^ { 3 0 }$  and Ho and Dai 31).

Assuming a fixed time interval  $[ t _ 0 , T _ { \mathrm { e n d } } ]$  and fixed start and end points x0 and  $x _ T$ , local critical points of  $F$  are given by the Euler-Lagrange equation, a 2nd order BVP29:

<span id="page-5-4"></span>

## x¨ = 2D ∂Vs ∂x (x, t), ( x(Tend) = xT . x(t0) = x0, (13)

We would like to point out that the BVP (13) used to calculate the locally optimal path is valid for a scalar time-dependent system and for finite (non-small) noise variance 2D. In the small noise limit, one can use minimum action methods to find the optimal path, which can be applied to multiple dimensions32. Furthermore, according to Ren, Vanden-Eijnden et al. 32 , in gradient systems, over an infinite time interval, the optimal path becomes a minimum energy (where ‘energy’ refers to the functional F that is optimized) path that forms a heteroclinic orbit between the two local minima of the potential. However, Figure 5 demonstrates that even for relatively small noise levels D (such as D = 0.008 as chosen for previous illustrations) we are far away from the small noise limit such that  $T _ { \text { e n d } }$  is of order 1: Figure 5a shows the (locally) optimal path  $x ( t )$  for  $T _ { \mathrm { e n d } } = 2 0$ . We observe that for a long time (1 < t < 18) the path x(t) stays close to the saddle  $U _ +$  before eventually escaping to the chosen  $x _ T = 4$ . As Figure 5b shows, the lingering of x(t) close to the saddle is only optimal for the fixed large  $T _ { \text { e n d } } = 2 0$ . The functional  $M = \log ( F )$  increases for decreasing  $T _ { \text { e n d } }$ .

This implies that for positive (even small) noise variance 2D the functional F should also be optimized with respect to the traveling time  $T _ { \mathrm { e n d } }$  of the path. We formulate the extended BVP corresponding to critical points with respect to path and traveling time in rescaled time on the base interval [0, 1]. The BVP will then be solved with standard continuation software AUTO33. The BVP (13), rescaled to [0, 1] is (split into two components):

<span id="page-5-7"></span>

## x1 = x2end − 0, x1= x0, ˙ = (t)(T− t)(1) = (15)

where  $t _ 0$  (fixed) and  $T _ { \mathrm { e n d } }$  (free) are the start and end  $t$  values and

<span id="page-5-6"></span><span id="page-5-5"></span>
$$g ( x _ 1 , t ) = 2 D \frac { \partial V _ 2 } { \partial x } ( x _ 1 ( t ) , t ) .$$

The solution of (14)–(15) is a critical point of F, given in (10), among all possible paths connecting from  $x _ { 0 }$  to  $x _ { T }$  in a fixed time  $T = T _ { \mathrm { e n d } } - t _ { 0 } .$  The function  $M = \log ( F ) ,$  written for the rescaled path is

$$M = \int \frac { U _ 0 - U _ T } { 2 D } - \left [ \frac { x _ 2 ( t ) ^ 2 } { 4 D } + V _ s ( x _ 1 ( t ) , t ) \right ] ( T _ { \text { c n d } } - t _ 0 ) d t$$

where  $U _ 0 = U ( x _ 0 , t _ 0 ) , \quad U _ T = U ( x _ T , T _ { \text { e n d } } )$ .

<span id="page-6-1"></span>

## Paths maximizing F (and, hence, M) also maximize

| x       | M |   |    |
|---------|---|---|----|
| −10     |   | 0 | 20 |
| (b) (a) |   |   |    |

FIG. 5: (a) Optimal path for  $T _ { \mathrm { e n d } } = 2 0 .$  (b) Plot of function  $M$  that needs to be maximized w.r.t.  $T _ { \mathrm { e n d } }$ .  $t _ 0 = - 1 0 , \, \epsilon = 1 . 2 5 , \, D = 0 . 0 0 8 .$ 

the probability of realizations of SDE (7) following it. Figure 5b plots M along paths satisfying (14)–(15) for a range of end times Tend. Its maximum corresponds to the time  $T _ { \mathrm { e n d } }$  for which the functional  $M$  is (locally) maximal among the range of  $T _ { \text { e n d } }$  shown (this is for the fixed positive but small noise variance 2D = 0.016). We now extend the BVP (14)–(15) to include the criticality of  $T _ { \text { e n d } }$  into the optimization problem. We outline the BVP of the variational problem for the general case here. The specific case for this example is in Appendix B.

Introducing the derivatives of  $x _ { 1 }$  and  $x _ { 2 }$  w.r.t.  $T _ { \mathrm { e n d } }$  as

Therefore, have to solve the four-dimensional BVP (14), (15), (17) for  $x _ 1 ( t ) , x _ 2 ( t ) , z _ 1 ( t ) , z _ 2 ( t )$  with the additional integral condition (18) and the additional parameter Tend. We use AUTO (Version: AUTO-07P)34 to study the solutions of (14), (15), (17), (18) in dependence of the system parameters  $D$  and  $\epsilon$ .

$$z _ 1 ( t ) = \frac { \partial x _ 1 ( t ) } { \partial T _ { \text { P a } } ( t ) } , \quad z _ 2 ( t ) = \frac { \partial x _ 2 ( t ) } { \partial T _ { \text { m a d } } } ,$$

## these derivatives satisfy

$$\dot { z } _ 1 = x _ 2 + z _ 2 ( T _ { \text { e n d } } - t _ 0 ) ,$$

$$z _ 1 ( 0 ) = 0 ,$$

<span id="page-6-3"></span>z˙2 = g(x1, t) + ∂g(x1, t) ∂x z1(Tend − t0), z1(1) = 0. (17)

Critical points of  $M ( x _ 0 , t _ 0 , x _ T , T _ { \mathrm { e n d } } , x _ 1 ( \cdot ) , x _ 2 ( \cdot ) )$ , given in equation (16), w.r.t.  $T _ { \text { e n d } }$  satisfy

## ∂T ∂M + ∂M ∂ ∂T ∂x1 + ∂M ∂ ∂T ∂x2 = 0,

which produces the integral condition:

0 = m := Z 1  2D 1 ∂U(xT , Tend) ∂Tend + x2(t) 4D 2 + Vs(x1(t), t)

<span id="page-6-2"></span><span id="page-6-0"></span>

## (16) V. SEQUENCE OF CONTINUATION STEPS FOR THE OPTIMAL PATH TO ESCAPE IN OPTIMAL TIME

$$+ \left ( \frac { x _ 2 ( t ) z _ 2 ( t ) + g ( x _ 1 ( t ) , t ) z _ 1 ( t ) } { 2 D } \right ) ( T _ { \text { c n d } } - t _ 0 ) \Big ] d t \quad ( 1 8 )$$

Since (14), (15), (17), (18) is nonlinear we need a sequence of initialization steps to arrive at the optimal path for particular desired values of ramping speed parameter (initially  $\epsilon = 1 . 2 5$  , close to critical value  $\epsilon _ { c } = 4 / 3 )$  and noise variance (initially 2D = 0.1). An advantage of using continuation is that once we have obtained an optimal path in an optimal time for a particular set of parameters we are free to perform a systematic parameter study of solutions of (14), (15), (17), (18) varying the ramping speed  $\epsilon$  and noise level  $D$ .

## A. List of free parameters

First we discuss some of the parameters used and reasoning for their initial values, as given in Table I. We

<span id="page-6-5"></span>

TABLE I: Types of parameters used in continuation steps and their initial values

| System (fixed) parameters | Continuation parameters | Bifurcation parameters | Monitoring parameter |
|---------------------------|-------------------------|------------------------|----------------------|
| p = 1                     | Tinit = 0               |  = 1.25               | M = M0               |
| λmax = 3                  | xT = x0 -               | D = 0.05               |                      |
| t0 = −10                  | Tend = −9               |                        |                      |
| x0 = −1                   | m = m0                  |                        |                      |

introduce the factor  $T _ { \text { i n i t } }$  in equation (15) as an artificial parameter. Thus, (14)–(15) changes to

$$\dot { x } _ 1 = x _ 2 ( T _ { \text { e n d } } - t _ 0 )
\dot { x } _ 2 = g ( x _ 1 , t ) ( T _ { \text { e n d } } - t _ 0 ) T _ { \text { i n i t } } ,$$

<span id="page-6-4"></span>giving a trivial system ( $\dot { x } _ 1 = x _ 2 ( T _ { \text { e n d } } - t _ 0 )$ ,  $\dot { x } _ 2 = 0$  for  $T _ { \text { i n i t } } = 0$  , connecting it to system (14)–(15) via a continuation in  $T _ { \text { i n i t } }$  from  $0$  to 1. Furthermore, we initially choose  $x _ T = x _ 0$  and  $T _ { \text { e n d } } = t _ 0 + 1 = - 9$ , close to the initial time value t0. Finally, the parameters M and m are used to monitor the values of the integrals in equations (16) and (18), respectively, such that sign changes of m correspond to critical values of the functional M (and, hence, F). The initial values of M and m are set equal to the integrals in (16) and (18) along the initial path. Outlined in Table II is a brief summary of the continuation steps performed to create an optimal path in an optimal time. We proceed with a brief explanation

for each of the continuation steps with a more in depth discussion provided in Appendix C.

<span id="page-7-1"></span>

TABLE II: Summary of continuation steps to perform in order to achieve an optimal path for escape in an optimal time (in brackets are the values used)

| Step | Continuation | Initial value | End value | Other free |
|------|--------------|---------------|-----------|------------|
| #    | parameter    |               |           | parameters |
| 1    | Tinit        | (0)           | (1)       | m, M       |
| 2    | xT           | x0 (−1)       | 1 (4)     | m, M       |
| 3    | Tend         | ∼ t0 (−9)     | 1 (20)    | m, M       |

## B. Step 1: continuation of Tinit from 0 to 1

The first step ends in a solution of the full system of equations (14)-(15). This is the short orbit (blue) from  $x _ 1 = S _ - = - 1$  to  $x _ 1 = - 1$  in Figure 6. The parameters M and m are kept free during the continuation, monitoring the integrals in (16) and (18).

## C. Step 2: continuation in xT

The result of Step 1 is a path maximizing M when traveling from  $x _ 0 = - 1$  to  $x _ T = - 1$  in unit time ( $t _ 0 = - 1 0$ ,  $T _ { \mathrm { e n d } } = - 9 ) ,$  where  $\lambda ( t )$  is close to stationary  $( \lambda \approx 0 )$ . Step 2 changes the right boundary value  $x _ T$  to the desired location. Guided by our aim to find most likely paths for escape, we perform a continuation to  $x _ T = 4$  (we count a trajectory of (7) that reaches xT = 4 as having escaped). Figure 6 shows a sequence of solutions of (14)–(15) (colored) for the continuation stages of xT superimposed onto the phase portrait of the system (14)– (15) for  $\lambda = 0$ . The results of this step is a path maximizing  $M$  that connects  $x _ { 0 } = - 1$  and  $x _ { T } = 4$  in a very short time period  $( T _ { \mathrm { e n d } } - t _ { 0 } = 1 ,$  see Figure 14b in Appendix C 2). Clearly this is not the optimal time to make this transition and so the next step is to continue in  $T _ { \mathrm { e n d } }$  to get to more realistic timings of escape.

## D. Step 3: continuation in Tend

We increase  $T _ { \mathrm { e n d } }$  to a large value, monitoring  $M$  and  $m .$  Figure 5b shows the graph of  $M$  over  $T _ { \mathrm { e n d } } ,$  which has a pronounced maximum at  $T _ { \text { e n d } } \approx 1 . 5$ . Critical points of M are detected when m changes sign, and therefore gives the optimal path for an optimal time provided M is a maximum.

The optimal path constructed by the above steps will be systematically continued in the system parameters D (noise variance  $2 D )$  and  $\epsilon$  (ramping speed of  $\lambda ( t ) )$  in Section VII.

## U=

<span id="page-7-2"></span>FIG. 6: Illustration of trajectories (colored) at different stages of the  $x _ T$  continuation step superimposed on the phase portrait for the full rate-induced system, when stationary,  $\lambda = 0$ .  $x _ T = x _ 0 = - 1$  (blue),  $x _ T = 0$  (red),  $x _ T = 1$  (green),  $x _ T = 4$  (black).

<span id="page-7-0"></span>

## VI. OPTIMAL PATH FOR ESCAPE FOR NOISE AND

## RATE-INDUCED TIPPING

This section compares the optimal path for escape with the escape calculated directly from the solutions of (8). We are interested in the timing of escape, defined as the timing of crossing certain threshold curves. We do not want to have to rely on running full Monte Carlo simulations, but instead use the optimal path theory developed by Zhang 29 , Chaichian and Demichev 35 . We include the optimal path for escape (in green) into Figure 4 to compare the most likely timing of escape (the peak in the escape rate, measured at the threshold  $\tilde { x }$ ) with the time t the threshold  $\tilde { x }$  intersects with the optimal path as computed through continuation, see Figure 7. The corresponding phase portrait in Figure 7b shows that both the simulations and optimal path suggest that the escape does not happen until just short of  $\lambda = 3$ , the moment the potential well or steady states  $W _ 0 ^ s$  ,  $W _ 0 ^ u$  are coming to a rest.

Figure 7 illustrates that the optimal path matches the mode (peak) of the escape rate well. In general, if the escape rate over time is unimodal with a sharp peak then the time profile of the optimal path is a good description of this peak. More precisely, the mode of the escape rate occurs very close to a time  $t$  for which  $\tilde { x } = x _ 1 ( t )$  , where  $x _ 1$  is the first component of the optimal path, the solution of the extended BVP (14), (15), (17), (18).

## A. Dependence on choice of threshold curve x˜(t):

The choice of the threshold curve  $\tilde { x } ( t )$  in Figure 7 is at  $\tilde { x } ( t ) = x ^ { u } ( t ) + y$  with  $y = 1 . 5$  (recall that  $x ^ { u } ( t )$  is the trajectory of the deterministic part of (7). Figure 8 shows a color plot for the escape rate at the threshold depending

<span id="page-8-1"></span>

| Escape rate | Escape rate |
|-------------|-------------|
| x           | x           |
| 10          |             |

(a) Time profile.

(b) Phase plane.

FIG. 7: Time profile and phase plane with escape rate from simulations (top) and optimal path added in green for  $\epsilon = 1 . 2 5$  and  $D = 0 . 0 0 8$ . Dashed curves represent stable  $W _ 0 ^ { s }$  and unstable  $W _ 0 ^ { u }$  quasi-equilibria, the dark blue curve is the unstable manifold Wu (S−), the bright blue curve is the threshold curve  $\tilde { x } ( t ) = x ^ { u } ( t ) + y$  with y = 1.5.

<span id="page-8-2"></span>on the distance y. The distance of the optimal path from the unique trajectory  $x ^ { u } ( t )$  added in white. This highlights that, provided the threshold  $\tilde { x } ( t )$  is sufficiently far from  $x ^ u ( t )$  , the optimal path will cross the threshold at the same moment the escape rate through the threshold is at its peak.

FIG. 8: Color plot of the escape rate at the threshold  $\tilde { x } ( t )$  depending on the distance  $y$  from the unstable manifold  $W ^ { u } ( S _ { - } )$ . Distance of optimal path from  $x ^ { u } ( t )$  added in white,  $\epsilon = 1 . 2 5 , \, D = 0 . 0 0 8$ .

B. Dependence on starting time t0 and starting position x0:

We emphasize that the optimal path calculates the local optimum, i.e. assuming the system has not tipped before the ramping shift begins. We set  $t _ { 0 } = - 1 0 , \, x _ { 0 } = - 1$  to represent starting at the bottom of the potential well at time −∞. Changing the starting time, for example to  $t _ 0 = - 1 5$  or  $t _ 0 = - 5$  has no effect on when the optimal path escapes and only extends or shortens the time profile of the path presented in Figure 7(a). Likewise, changing the starting position, provided it is still inside the well, has no effect on when the optimal path escapes. For slightly different  $x _ { 0 }$  the optimal path will converge onto the path in Figure 7(a) before t = 0 and then follow

the same path for escape.

<span id="page-8-3"></span>Figure 9 shows how the  $x _ { 1 } ( t )$  component of the optimal path is connected to the evolution of the density of realizations.

ligh

(a) Time profile.

(b) Phase plane

FIG. 9: Time profile and phase plane for density plot of simulations and optimal path added in bright blue for  $\epsilon = 1 . 2 5$  and  $D = 0 . 0 0 8$ . Dashed white curves represent stable and unstable equilibria.

In the time profile plot, initially the spread of the distribution is very narrow centered around the steady state  $W _ { 0 } ^ { s }$  , due to the small noise level  $D$ . When the system shifts, this distribution widens reflected by a lower density over a larger x range. Once the shift stops, the density gradually becomes concentrated again, but some realizations have escaped, indicated by the elevated density at x = 4. Initially, the optimal path is right at the mean of the distribution. The time when the optimal path deviates from the mean equals the time the density in the simulation is at its widest and where the additional mode (at x = 4) appears. This once again suggests that the optimal path, derived from BVP (14), (15), (17), (18), describes the escape of realizations of the stochastic differential equation (7).

<span id="page-8-0"></span>

## VII. TIMING OF ESCAPE IN 2 PARAMETER PLANE

One of the advantages of reducing the study of escape time to optimal paths is that we can perform a systematic parameter study with moderate computational effort. First, we investigate the timing of escape in the two parameter plane of the ramping speed  $\epsilon$  and noise level  $D$ , Figure 10, panels 10a, 10c and 10e. Panel 10a indicates with a black marker the end time  $T _ { \text { e n d } }$  at which a particular optimal path reaches the end position  $x _ T = 4$ . Panel 10c shows a color contour plot, with the color denoting the time  $T _ { \text { e n d } }$  for a range of optimal paths dependent on the ramping speed  $\epsilon$  and noise level  $D$ . Recall that the optimal path is calculated by solving the system of equations (14)-(18) and following the continuation steps outlined in Section V for a particular  $\epsilon$  and large noise level  $D$ . Then for each  $\epsilon$  a final continuation is performed over D to create an 11 × 40 grid for the color plot.

The optimal path begins at  $t _ 0 = - 1 0$  and so the length of the time interval for the path is between 11.7 and 13.5

time units for this range of  $\epsilon$  and  $D$  values. This demonstrates that for a small  value and small noise levels escape occurs for positive Tend, that is, with a delay compared to the time of closest encounter of the deterministic manifolds  $W ^ { u } ( S _ { - } )$  and  $W ^ { s } ( U _ { + } )$  (which would be at  $t = 0 )$ . As  $\epsilon$  increases towards  $\epsilon _ c = 4 / 3$  and the noise level increases the time to escape decreases. This can be seen more clearly in panel 10e, which takes cross sections of panel 10c for different values of . The relationship is almost linear between the logarithm of the noise level and the time at which the final destination  $x _ T$  is reached. In summary, panels 10c and 10e indicate that the escape occurs with a delay especially for small noise. To investigate the precise value of the delay we will look at the timing of intersection between the optimal path and the stable manifold Ws (U+), indicated by the black marker in panel 10b.

The reason for considering the stable manifold  $W ^ s ( U _ + )$  as a threshold is that it plays a role similar to a saddle in stationary escape problems. Once a realization has crossed this threshold it is more likely to escape to +∞ (in finite time in our example). One may expect the optimal (that is, most likely) escape path to cross this manifold when the two manifolds  $W ^ { u } ( S _ { - } )$  and  $W ^ { s } ( U _ { + } )$  are closest together at t = 0. The question is then whether the escape across the stable manifold  $W ^ { s } ( U _ { + } )$  occurs at t close to 0. Panels 10d and 10f present the timing of crossing the stable manifold  $W ^ s ( U _ + )$  to establish if this is the case.

We observe that the range of crossing times is smaller than the range of end times to reach xT (= 4). This is expected since the traveling time from  $W ^ s ( U _ + )$  to  $x _ T$  decreases for increasing noise level D. For small noise levels the optimal path tracks the manifold  $W ^ { s } ( U _ { + } )$  for longer. In the limit of large noise level  $D$  in the  $( \epsilon , D )$ -parameter plane the most likely crossing time is  $t _ { \mathrm { c r o s s } } \approx t _ 0 ( n o t$  shown). In this limit we have a purely noise-induced transition as the potential is nearly stationary at t0. For decreasing D the intersection between the optimal path and stable manifold  $W ^ s ( U _ + )$  varies with different ramping speeds  $\epsilon$  such that we have combination of noise and rateinduced tipping, with timing depending on both parameters. As the ramping speed  $\epsilon$  and noise level  $D$  decreases the crossing time delay tcross increases. For the smaller noise levels in the computed range the intersection tcross of the optimal path with the stable manifold  $W ^ s ( U _ + )$  is of order 1, when the manifolds  $W ^ u ( S _ - )$  and  $W ^ s ( U _ + )$  are significantly further apart than at t = 0. This justifies the claim in the abstract that for noise- and rate-induced tipping the escape is delayed in the small noise limit. Figure 11 gives a crude estimate for the probability of escape depending on the ramping speed  $\epsilon$  and noise level D. Note though, these are not the true probabilities but rather the values of the functional  $M = \log F$  (see (10)) which the most likely path optimizes. The color in Figure 11a in the  $2$  parameter  $( \epsilon , D )$ -plane equals the value of the functional M along the optimal path found at the corresponding point in the  $( \epsilon , D )$ -plane. As expected, the

<span id="page-9-1"></span>

| x |    |     |   | x  |     |     |    |
|---|----|-----|---|----|-----|-----|----|
|   | 10 |     | 0 | 10 | −10 |     | 10 |
|   |    | (a) |   |    |     | (b) |    |

| o    |      |      |  |    |         |   |     |
|------|------|------|--|----|---------|---|-----|
| 10   |      |      |  |    |         |   |     |
|      | 1.05 | 1.15 |  | 25 |         | O |     |
|      |      | (c)  |  |    |         |   | d)  |
|      | 3.5  |      |  |    |         |   |     |
| Tend |      |      |  |    | cross t |   |     |
| D    |      |      |  |    |         |   |     |
|      |      | (e)  |  |    |         |   | (f) |

FIG. 10: Plots for end time  $T _ { \mathrm { e n d } }$  (a),(c),(e) and the crossing time  $t _ { \text { c r o s s } }$  with the stable manifold  $W ^ s ( U _ + )$  (b),(d),(f) of the optimal path (solution of (14)-(18)) for escape. (a),(b) Time profile of optimal path (green) and stable manifold  $W ^ { s } ( U _ { + } )$  (red) with the black marker highlighting  $T _ { \mathrm { e n d } }$  (a),  $t _ { \mathrm { c r o s s } }$  (b) for a particular optimal path  $( \epsilon = 1 . 2 5 , D = 0 . 0 0 8 )$ . (c),(d) Color contour plots for end time  $T _ { \mathrm { e n d } }$  (c) and the crossing time  $t _ { \mathrm { c r o s s } }$  (d) in the  $2$  parameter  $( \epsilon , D )$  - plane. (e),(f) Cross sections of (c),(d) respectively where each contour represents different value of , spaced evenly at 0.04 intervals, starting with  $\epsilon = 1 . 0 5$  (dark blue, top) increasing to  $\epsilon = 1 . 2 5$  (bright blue, bottom).

largest probability of escape is for large ramping speeds and large noise levels. The value of M is smallest for slow ramping speeds and low noise levels. Figure 11b displaying the cross section of Figure 11a for different values of  $\epsilon$  illustrates that  $M$  decreases logarithmically as D decreases on a logarithmic scale.

<span id="page-9-0"></span>

## VIII. GENERAL DELAY OF TIPPING

In Section VII, we have shown that the tipping is delayed especially for small noise levels. In the context of

<span id="page-10-1"></span>

| M                  |                    |      |
|--------------------|--------------------|------|
| 1.05               | 10−3 D             | 10−2 |
| (a) Color contour. | (b) Cross section. |      |

FIG. 11: (a) Color plot of the value of M. (b) Cross section of (a) each contour represents different value of  $\epsilon ,$  spaced evenly at  $0 . 0 4$  intervals, starting with  $\epsilon = 1 . 0 5$  (dark blue, bottom) increasing to  $\epsilon = 1 . 2 5$  (bright blue, top).

autonomous systems Bakhtin 36 gives an asymptotic formula for this delay. Bakhtin  $^ { 3 6 }$  considers rare escapes for small noise levels for a process  $\mathrm { d } x = x f ( x ) + \sqrt { 2 D } \mathrm { d } W _ { t }$  on the interval  $[ A , B ]$  containing 0, starting from  $x _ 0 < 0$ , where f is uniformly positive. Then the first time  $T = T _ { \text { e n d } } - t _ 0$  to exit at the point  $B$  (under the condition that  $x ( t )$  does indeed exit at  $B )$  in the limit  $\sqrt { 2 D } \to 0$  satisfies

$$T = c _ 1 \ln \left ( \frac { 1 } { \sqrt { 2 D } } \right )$$

where  $c _ { 1 }$  is a constant independent of  $D$ . This states that for an autonomous system, the time for rare escapes increases linearly as the noise level decreases exponentially. This is consistent with our findings for the non-autonomous system, that as the noise is decreased the time  $t _ { \mathrm { c r o s s } }$  at which the optimal path crosses the stable manifold  $W ^ s ( U _ + )$  increases slowly, Figure 10f. To conclude, we find a similar relationship for the delay in the rate-induced tipping as that of Bakhtin 36 for rare escapes of an autonomous system. The observed level of delay in Section VII is of order 1 such that the noise levels that we consider small in Section VII are still far larger than the small-noise limit, for which BVPs for optimal escape paths are available in arbitrary dimensions. (These paths tend to be connecting orbits such that the optimal time is always infinity)32 .

<span id="page-10-0"></span>

## IX. CONCLUSIONS

We have shown that two commonly used early-warning indicators of tipping (increase of autocorrelation and increase of variance) are present but delayed in a prototypical model of rate-induced tipping. By looking at the timing of escape using optimal paths we find that the tipping event itself is delayed for small noise levels. We conclude that the delay in the early-warning indicators is consistent with the delay in the actual tipping (at least for the example).

We extended the boundary-value problem for the most likely path for tipping (escape) based on Zhang 29 to include optimality of time for finite noise. This additional optimality criterion created a variational optimization problem that we solved computationally with continuation techniques (using the package AUTO). With the help of continuation we performed a systematic parameter study in the (, D)-plane (ramping speed vs. noise level). The time when the optimal path for escape crosses the stable manifold  $W ^ { s } ( U _ { + } )$  is a measure for the timing of tipping. We find that for large ramping speeds and noise levels there is no delay and even for lower ramping speeds there is only a small delay. However, for small noise levels D the tipping delay is of order 1.

We hypothesize that the observed delay in tipping is present independent of the particular form of  $\lambda ( t )$  as long as it is qualitatively similar to the ramp like shift (3). Similarly, this delay should be observable independent of the particular shape of the potential well U(·, t). This paper demonstrated that the optimal path for escape, a solution of a BVP, matches simulation results well. The technique used to find the optimal path of escape finds the local maximum and is general such that it can be used to determine the timing for any type of tipping.

However, the optimal path may miss the global optimum when there is more than one realistic opportunity for escape. For a small single window of escape as considered in this paper the escape rate will form a unimodal distribution with a narrow peak, for which the optimal path is close to the mode. However, if one considers different scenarios  $\lambda ( t )$  for ramping the system parameter (for example, one that is not monotonically increasing, see Ashwin, Perryman, and Wieczorek 4 ), the escape rate would have a multimodal distribution. We conjecture that we find one optimal path for each of the modes of the distribution. It is unclear if for non-monotone parameter shift  $\lambda ( t )$  the tipping or the early-warning indicators are delayed for the small noise levels. This would further support the conclusion that the autocorrelation and variance can be used as early-warning signals for rateinduced tipping events. Furthermore, this paper has focused on the one-dimensional case. Thus, an extension to the general multiple dimensional case is still required.

## Appendix A: Dependence on parameters

This appendix details how the choice of the parameters  $x _ { \mathrm { e n d } } ,$  the upper domain boundary, and the threshold parameter y affects the results presented in the paper.

## 1. Domain boundary parameter

We investigate the effect the upper boundary of the domain,  $x _ { \text { e n d } }$ , has on the early-warning indicators, the increase of autocorrelation and variance. We choose a

domain  $[ x _ { \text { s t a r t } } , x _ { \text { e n d } } ]$  with  $x _ { \text { s t a r t } } = - 6$  and  $x _ { \text { e n d } }$  as shown

in Figure 12. Choosing the domain fixed in time is natural as in realistic problems we do not know a-priori the location of the moving well. In Section III we chose  $x _ { \mathrm { e n d } } = 2 ,$  which corresponds to a wide domain for the problem (including realizations into the computation of the early-warning indicator, which are already escaping). Figure 12 explores the effect narrowing the domain has on the decay rate estimate  $\theta = ( 1 - a ) / \Delta t$  (where a is the lag-1 autocorrelation with time step  $\Delta t )$  and variance  $V$ . We consider the decay rate, instead of the linearly related autocorrelation as the decay rate is independent of the time step  $\Delta t$ .

0.83 0.43

<span id="page-11-3"></span>

## (a) Decay rate

## (b) Variance

## FIG. 12: Effect of the width of domain on the decay rate and variance by varying upper boundary xend

<span id="page-11-1"></span>0.5

In Figure 12a, we see that the timing of the onset of the decrease of the decay rate estimate  $\theta$  is independent of the upper boundary of the domain,  $x _ { \mathrm { e n d } }$ , and hence, so is timing of the onset of the increase of the lag-1 autocorrelation a. Likewise, in Figure 12b the timing of the onset of the variance is independent of  $x _ { \text { e n d } }$  and, importantly, shows no increase before t = 0. The precise values of the autocorrelation and the variance depend, of course, strongly on the width of the domain (and, hence, on  $x _ { \text { e n d } }$ ). Thus, we have shown that, while autocorrelation and variance change quantitatively with the domain width, the timing of their increase (which is the earlywarning indicator) does not change.

<span id="page-11-0"></span>

## 2. Threshold parameter

(a) D = 0.1

This section presents in more detail how the distance  $y$  of the threshold curve  $\tilde { x } ( t )$  (at which we consider a realization as escaped) from the deterministic trajectory  $x ^ { u } ( t )$  influences our results  $( \tilde { x } ( t ) = x ^ { u } ( t ) + y )$ . If we choose y too small, then escape will be detected everywhere. This is demonstrated by Figure 13. For example, when the steady state is stationary no escape should be detected, because, if realizations cross the threshold  $\tilde { x } ( t )$ , most will not escape to +∞ but will return to the unstable manifold  $W ^ u ( S _ - )$ . Clearly for a larger noise level  $D$  a greater y is required as there will be larger fluctuations about the unstable manifold Wu (S−) than for a small noise level.

Figure 13a demonstrates that for values of y less than a

(b) D = 0.008

FIG. 13: Evaluating distance y required between the deterministic trajectory  $x ^ u ( t )$  and threshold  $\tilde { x } ( t )$  in both the large and small noise limit cases,  $\epsilon = 1 . 2 5$ 

critical value  $y _ c \approx 1$ , a large fraction of realizations would count as escaped even for t close to ±10, where λ is close to stationary, in the large noise case. For smaller noise level Figure 13b illustrates that a smaller y will suffice. Both figures show that above a certain minimal value of y the window of escape remains nearly independent of y. The value y = 1.5, used in Section VI for our threshold curve  $\tilde { x } ( t )$  , is well above that minimal value of y.

<span id="page-11-2"></span>

## Appendix B: Variational optimization problem for specific example

The following is the variational optimization problem for the specific rate-induced example discussed in the paper, equation (7).

The potential  $U ( x , \lambda ( t ) )$  for equation (7) is:

$$U ( x , \lambda ( t ) ) = - \frac { x ^ 3 } { 3 } - \lambda x ^ 2 + ( 1 - \lambda ^ 2 ) x \quad \text { s u c h t h a t }
U ' = - x ^ 2 - 2 \lambda x + 1 - \lambda ^ 2
U ' ' = - 2 ( x + \lambda )$$

$$\dot { U } = - \dot { \lambda } x ( x + 2 \lambda ) = - \epsilon \lambda x ( \lambda _ { \max } - \lambda ) ( x + 2 \lambda )$$

where  $U ^ { \prime }$  and  $\dot { U }$  represent the derivatives of the potential w.r.t. space and time respectively and λ is given by equation (5). These equations feed into the  $V _ s$ , equation (11) giving:

 $V _ s = \frac { x ^ 4 + 4 \lambda ^ 2 x ^ 2 + ( 1 - \lambda ^ 2 ) ^ 2 + 4 \lambda x ^ 3 - 2 x ( x + 2 \lambda ) ( 1 - \lambda ^ 2 ) } { 4 }$  4D  $+ x + \lambda + \frac { e \lambda x ( \lambda _ { \max } - \lambda ) ( x + 2 \lambda ) } { 2 \Omega }$ 

and so the 2nd order boundary value problem, equation (13), split into 2 first order ODEs augmented with the ODE for  $\lambda$ , equation (5), which are to be solved on the [0, 1] time domain in AUTO looks like:

<span id="page-11-4"></span> $\dot { x } _ 1 = x _ 2 ( T _ { \text { e n d } } - t _ 0 )$  (B1)  $\dot { x } _ 2 = h _ 2 ( x _ 1 , \lambda ( t ) ) ( T _ { \text { e n d } } - t _ 0 ) \quad ( \text { B 2 } )$  λ˙= h3(λ(t))(Tend − t0) (B3)

## where (B1)-(B3) correspond with (14)-(15) and

$$h _ 2 ( x _ 1 , \lambda ( t ) ) = 2 D \frac { \partial V _ s ( x _ 1 , \lambda ( t ) ) } { \partial x _ 1 }
h _ 3 ( \lambda ( t ) ) = \epsilon \lambda ( \lambda _ { \max } - \lambda )$$

The function  $M = \log ( F )$  , equation (16) for the general case, is maximized and used to monitor any maxima or minima, is given by:

<span id="page-12-2"></span>
$$M = \int _ 0 ^ 1 \left [ \frac { U ( x _ 0 , \lambda ( t _ 0 ) ) - U ( x _ T , \lambda ( T _ { \text { c o t } } ) } { 2 D } \right ]$$

$$- \left ( \frac { x _ 2 } { 4 D } + V _ s ( x _ 1 , \lambda ( t ) ) \right ) ( T _ { \text { c m d } } - t _ 0 ) \Big ] d t \quad ( 3 4 )$$

The variational equations for  $z _ 1 , z _ 2$  (17) and  $z _ 3 = \frac { O A ( t ) } { O T }$  are given as:

 $\dot { z } _ 1 = x _ 2 + z _ 2 ( T _ { \text { e n d } } - t _ 0 )$   $\dot { z } _ 2 = h _ 2 ( x _ 1 , \lambda ( t ) )$  - - (B5) (B6)

<span id="page-12-3"></span>+  ∂h2(x1, λ(t)) ∂x1 z1 + ∂h2(x1, λ(t)) ∂λ z3  (Tend − t0) z˙3 =h3(λ(t)) + dh3(λ(t)) dλ (Tend − t0) (B7)

To locate the local maximum of M, which is the derivative of (B4) w.r.t.  $T _ { \mathrm { e n d } }$  we have a second integral condition corresponding to equation (18) in the paper (multiplied by −4D to remove fractions):

<span id="page-12-4"></span>
$$\int _ { 0 } ^ { 1 } \left [ \left ( z _ { 2 } + 2 h _ { 2 } ( x _ { 1 } , \lambda ( t ) ) z _ { 1 } + \frac { \partial V _ { s } ( x _ { 1 } , \lambda ( t ) ) } { \partial \lambda } z _ { 2 } \right ) ( T _ { c n d } - t _ { 0 } )
+ 2 \frac { \partial U ( x x _ 1 \lambda ( T _ { \text { e n d } } ) ) } { \partial T _ { \text { e x } } } + x _ 2 + 4 D V _ s ( x _ 1 , \lambda ( t ) ) \Big ] d t = 0 \quad ( B 8 )$$

and thus for the general example in the paper which had five equations to solve (14)-(15), (17) and (18) and for the specific rate-induced example there are seven equations to solve (B1)-(B3), (B5)-(B7) and (B8).

<span id="page-12-0"></span>

## Appendix C: Detailed explanation of continuation steps

We provide further explanation of the continuation steps presented in the paper for the specific rate-induced example (B1)-(B3).

## 1. Step 1: Tinit continuation

This continuation is similar to an integration in time continuation. However, there is a difference between this continuation and performing a continuation in  $T _ { \text { e n d } }$  to  $- 9$ 

having started with  $T _ { \text { e n d } } = - 1 0$  and  $T _ { \text { i n i t } } = 1$ . Starting with  $T _ { \mathrm { e n d } } = - 1 0$  would mean:

x˙ 1 = 0 x1(−10)= −1

$$\dot { x } _ 2 = 0 \quad x _ 1 ( - 9 ) = - 1$$

which has no unique solution. Incorporating the artificial continuation parameter  $T _ { \text { i n i t } }$  (initially at 0) and setting  $T _ { \text { e n d } } = - 9$  we have:

$$\dot { x } _ 1 = x _ 2 \quad x _ 1 ( - 1 0 ) = - 1$$

$$\dot { x } _ 2 = 0 \quad x _ 1 ( - 9 ) = - 1$$

which does have a locally unique solution. Thus, we can continue in  $T _ { \mathrm { i n i t } }$  until  $T _ { \mathrm { i n i t } } = 1$  to obtain a solution of the full system (B1)–(B3). Note that the parameters M and m have to be kept free during this continuation such that the integral conditions (B4), (B8) are always satisfied.

<span id="page-12-1"></span>

## 2. Step 2: xT continuation

The sketch of the phase portrait, Figure 6, is an accurate representation of the full system that does not change over the time considered, since this continuation is for  $t _ 0 = - 1 0$  and  $T _ { \text { e n d } } = - 9$  and hence  $\lambda \approx 0$ . The phase portrait contains two saddles, which are located close to the equilibrium points of S− and U− and one center close to the origin. The saddles are offset to the left of  $S _ -$  and  $U _ -$  by approximately  $D / 2$ . The center of the elliptic region is located at  $( x _ 1 , x _ 2 ) \approx ( D , 0 )$ .

The initial trajectory after step 1  $( x _ T = x _ 0 = - 1 )$  is a unique solution that is contained within the elliptic region near the saddle (see blue trajectory Figure 6). The boundary condition  $x _ 1 ( t _ 0 ) = x _ 0$  ensures that all trajectories start on the dashed line  $S _ - = - 1$ . During continuation in  $x _ T$  the trajectories need to travel further but still in the same time interval ( $t _ 0 = - 1 0 , \, T _ { \text { e n d } } = - 9$  as  $x _ T$  is increased. Therefore, the starting position increases in the  $x _ { 2 }$  direction where the vector field has a larger  $x _ { 1 }$  component. This enables the trajectories to travel faster in order to travel further in the same time period. See Figure 6 for intermediate phase portraits in this continuation, Figure 14a for the phase portrait and 14b for the time profile of the (final) trajectory with  $x _ T = 4$ .

This trajectory corresponds to the optimal path for a purely noise-induced tipping since λ is close to stationary. One would expect the optimal time for tipping to be a result of both noise and rate-induced tipping.

## 3. Step 3: Tend continuation

<span id="page-13-22"></span><span id="page-13-5"></span><span id="page-13-4"></span><span id="page-13-3"></span><span id="page-13-2"></span>2 1 x x −10 −9.5 −9 (a)  $x _ { T } = 4$  (b) Optimal path after  $x _ T$  continuation step.

<span id="page-13-8"></span><span id="page-13-7"></span><span id="page-13-6"></span>FIG. 14: (a) Trajectory in  $( x _ { 1 } , x _ { 2 } )$  - plane, (b) optimal path after  $x _ { T }$  continuation.  $t _ { 0 } = - 1 0 , \, \epsilon = 1 . 2 5 ,$   $D = 0 . 0 5 .$ 

<span id="page-13-9"></span>M may have several local minima and maxima for increasing  $T _ { \text { e n d } }$ we continue in  $T _ { \text { e n d } }$  too sufficiently large values where we observe the asymptotic monotone decrease of  $M$ . In our example, we continued  $T _ { \text { e n d } }$  from  $- 9$  to 20, monitoring the bifurcation diagram in the  $( T _ { \text { e n d } } , M )$  - plane (not shown but similar to Figure 5b).

<span id="page-13-10"></span>For choice of parameter values displayed in Figure 5b there is only one critical point of M, which corresponds to the maximum we are interested in. Figure 15a displays the optimal path after the  $T _ { \mathrm { e n d } }$  continuation step, for  $T _ { \text { e n d } } = 2 0$ . For  $T _ { \text { e n d } } = 2 0$  the optimal path reaches the saddle at t ≈ 1, but waits at the saddle until t ≈ 18 before escaping to xT , which is optimal only in the limit D → 0. Therefore, we detect when m = 0 which satisfies the integral condition (B8) to identify the maximum of M and hence achieve the optimal path in an optimal time, see Figure 15b.

<span id="page-13-23"></span>1 x 1 x

(a)  $T _ { \text { e n d } } = 2 0$ .

<span id="page-13-21"></span><span id="page-13-20"></span><span id="page-13-19"></span><span id="page-13-18"></span><span id="page-13-17"></span><span id="page-13-16"></span><span id="page-13-15"></span><span id="page-13-14"></span><span id="page-13-13"></span><span id="page-13-12"></span><span id="page-13-11"></span>(b)  $T _ { \mathrm { e n d } } \approx 1 . 4 3 .$ 

FIG. 15: Comparison between optimal paths for  $T _ { \mathrm { e n d } } = 2 0$  and after  $m$  continuation is completed.  $t _ 0 = - 1 0 , \, \epsilon = 1 . 2 5 , \, D = 0 . 0 5$ 

<span id="page-13-1"></span><span id="page-13-0"></span>1S. Wieczorek, P. Ashwin, C. M. Luke, and P. M. Cox, “Excitability in ramped systems: the compost-bomb instability,” in Proceedings of the Royal Society of London A: Mathematical, Physical and Engineering Sciences, Vol. 467 (The Royal Society, 2011) pp. 1243–1269. 2C. A. Boulton, L. C. Allison, and T. M. Lenton, “Early warning signals of Atlantic Meridional Overturning Circulation collapse in a fully coupled climate model,” Nature Communications 5 (2014).

3C. Xu, E. H. Van Nes, M. Holmgren, S. K´efi, and M. Scheffer, “Local facilitation may cause tipping points on a landscape level preceded by early-warning indicators,” The American Naturalist 186, E000–E000 (2015). 4P. Ashwin, C. Perryman, and S. Wieczorek, “Parameter shifts for nonautonomous systems in low dimension: Bifurcation-and rate-induced tipping,” arXiv preprint arXiv:1506.07734 (2015). 5T. M. Lenton, “Early warning of climate tipping points,” Nature Climate Change 1, 201–209 (2011). 6M. S. Williamson and T. M. Lenton, “Detection of bifurcations in noisy coupled systems from multiple time series,” Chaos: An Interdisciplinary Journal of Nonlinear Science 25, 036407 (2015). 7M. M. Holland, C. M. Bitz, and B. Tremblay, “Future abrupt reductions in the summer Arctic sea ice,” Geophysical Research Letters 33 (2006). 8H. Held and T. Kleinen, “Detection of climate system bifurcations by degenerate fingerprinting,” Geophysical Research Letters 31 (2004). 9Y. Malhi, L. E. Arag˜ao, D. Galbraith, C. Huntingford, R. Fisher,  
P. Zelazowski, S. Sitch, C. McSweeney, and P. Meir, “Exploring the likelihood and mechanism of a climate-change-induced dieback of the Amazon rainforest,” Proceedings of the National Academy of Sciences 106, 20610–20615 (2009). 10W. F. Laurance, B. Dell, S. M. Turton, M. J. Lawes, L. B. Hutley, H. McCallum, P. Dale, M. Bird, G. Hardy, G. Prideaux, et al., “The 10 Australian ecosystems most vulnerable to tipping points,” Biological Conservation 144, 1472–1480 (2011). 11G. F. Clark, J. S. Stark, E. L. Johnston, J. W. Runcie, P. M. Goldsworthy, B. Raymond, and M. J. Riddle, “Light-driven tipping points in polar ecosystems,” Global Change Biology 19, 3749–3761 (2013). 12O. Hoegh-Guldberg, P. Mumby, A. Hooten, R. Steneck, P. Greenfield, E. Gomez, C. Harvell, P. Sale, A. Edwards, K. Caldeira, et al., “Coral reefs under rapid climate change and ocean acidification,” Science 318, 1737–1742 (2007). 13W. Yan, R. Woodard, and D. Sornette, “Diagnosis and prediction of tipping points in financial markets: Crashes and rebounds,” Physics Procedia 3, 1641–1657 (2010). 14T. M. Lenton, H. Held, E. Kriegler, J. W. Hall, W. Lucht,  
S. Rahmstorf, and H. J. Schellnhuber, “Tipping elements in the Earth’s climate system,” Proceedings of the National Academy of Sciences 105, 1786–1793 (2008). 15P. Ashwin, S. Wieczorek, R. Vitolo, and P. Cox, “Tipping points in open systems: bifurcation, noise-induced and ratedependent examples in the climate system,” Philosophical Transactions of the Royal Society of London A: Mathematical, Physical and Engineering Sciences 370, 1166–1184 (2012), Correction coauthored with C. Perryman (N´ee Hobbs) 371, 20130098 (2013). 16M. Scheffer, J. Bascompte, W. A. Brock, V. Brovkin, S. R. Carpenter, V. Dakos, H. Held, E. H. Van Nes, M. Rietkerk, and  
G. Sugihara, “Early-warning signals for critical transitions,” Nature 461, 53–59 (2009). 17M. Scheffer, S. R. Carpenter, T. M. Lenton, J. Bascompte,  
W. Brock, V. Dakos, J. Van De Koppel, I. A. Van De Leemput, S. A. Levin, E. H. Van Nes, et al., “Anticipating critical transitions,” science 338, 344–348 (2012). 18C. Kuehn, Multiple Time Scale Dynamics (Springer, 2015). 19P. D. Ditlevsen and S. J. Johnsen, “Tipping points: early warning and wishful thinking,” Geophysical Research Letters 37 (2010). 20R. Wang, J. A. Dearing, P. G. Langdon, E. Zhang, X. Yang,  
V. Dakos, and M. Scheffer, “Flickering gives early warning signals of a critical transition to a eutrophic lake state,” Nature 492, 419–422 (2012). 21V. Dakos, M. Scheffer, E. H. van Nes, V. Brovkin, V. Petoukhov, and H. Held, “Slowing down as an early warning signal for abrupt climate change,” Proceedings of the National Academy of Sciences 105, 14308–14312 (2008). 22C. Luke and P. Cox, “Soil carbon and climate change: from the Jenkinson effect to the compost-bomb instability,” European Journal of Soil Science 62, 5–12 (2011).

23T. F. Stocker and A. Schmittner, “Influence of CO2 emission rates on the stability of the thermohaline circulation,” Nature 388, 862–865 (1997). 24M. Scheffer, E. H. Van Nes, M. Holmgren, and T. Hughes, “Pulse-driven loss of top-down control: the critical-rate hypothesis,” Ecosystems 11, 226–237 (2008). 25C. Perryman and S. Wieczorek, “Adapting to a changing environment: non-obvious thresholds in multi-scale systems,” Proceedings of the Royal Society A: Mathematical, Physical and Engineering Science 470, 20140226 (2014). 26C. Perryman and S. Wieczorek, “How fast is too fast? rateinduced bifurcations in multiple time-scale systems,” PhD thesis: In preparation (2015). 27O. Aalen, O. Borgan, and H. Gjessing, Survival and event history analysis: a process point of view (Springer Science & Business Media, 2008). 28N. Berglund and B. Gentz, “On the noise-induced passage through an unstable periodic orbit i: Two-level model,” Journal of statistical physics 114, 1577–1618 (2004). 29B. W. Zhang, Theory and Simulation of Rare Events in Stochastic Systems (ProQuest, 2008). 30W.-T. Lin and C.-L. Ho, “Similarity solutions of a class of perturbative Fokker-Planck equation,” Journal of Mathematical Physics 52, 073701 (2011). 31C.-L. Ho and Y.-M. Dai, “A perturbative approach to a class of Fokker–Planck equations,” Modern Physics Letters B 22, 475– 481 (2008). 32W. Ren, E. Vanden-Eijnden, et al., “Minimum action method for the study of rare events,” Communications on Pure and Applied Mathematics 57, 637–656 (2004). 33E. J. Doedel, “Lecture notes on numerical analysis of nonlinear equations,” in Numerical Continuation Methods for Dynamical Systems: Path following and boundary value problems, edited by  
B. Krauskopf, H. M. Osinga, and J. Gal´an-Vioque (Springer- Verlag, Dordrecht, 2007) pp. 1–49. 34B. Oldeman, E. Doedel, and R. Paffenroth, “Auto-07p: http://sourceforge.net/projects/auto-07p/,” (2013). 35M. Chaichian and A. Demichev, Path Integrals in Physics: Volume I Stochastic Processes and Quantum Mechanics (Institute of Physics, 2001). 36Y. Bakhtin, “Gumbel distribution in exit problems,” arXiv preprint arXiv:1307.7060 (2013).
