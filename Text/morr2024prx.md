---
key: morr2024prx
title: "Detection of Approaching Critical Transitions in Natural Systems Driven by Red Noise"
doi: 10.1103/physrevx.14.021037
original_file: "morr2024prx.pdf"
extracted_with: "marker-pdf, version 2.2.1 (--mode fast), 11s"
extracted: 2026-12-14
---
<span id="page-0-1"></span>

## Detection of Approaching Critical Transitions in Natural Systems Driven by Red Noise

## Andreas Morr and Niklas Boers

Earth System Modelling, School of Engineering and Design, Technical University Munich, Germany and Research Domain IV-Complexity Science, Potsdam Institute for Climate Impact Research, Germany (Received 10 October 2023; revised 4 March 2024; accepted 22 April 2024; published 4 June 2024) Detection of critical slowing down (CSD) is the dominant avenue for anticipating critical transitions from noisy time-series data. Most commonly, changes in variance and lag-1 autocorrelation [AC(1)] are used as CSD indicators. However, these indicators will only produce reliable results if the noise driving the system is white and stationary. In the more realistic case of time-correlated red noise, increasing (decreasing) the correlation of the noise will lead to spurious (masked) alarms for both variance and AC(1). Here, we propose two new methods that can discriminate true CSD from possible changes in the driving noise characteristics. We focus on estimating changes in the linear restoring rate based on Langevin-type dynamics driven by either white or red noise. We assess the capacity of our new estimators to anticipate critical transitions and show that they perform significantly better than other existing methods both for continuous-time and discrete-time models. In addition to conceptual models, we apply our methods to climate model simulations of the termination of the African Humid Period. The estimations rule out spurious signals stemming from nonstationary noise characteristics and reveal a destabilization of the African climate system as the dynamical mechanism underlying this archetype of abrupt climate change in the past.

DOI: 10.1103/PhysRevX.14.021037

Subject Areas: Complex Systems, Nonlinear Dynamics

## I. INTRODUCTION

The phenomenon of critical slowing down (CSD), which occurs in the advent of critical transitions induced by certain bifurcations, is an essential observational characteristic in the analysis of dynamical systems and for the anticipation of such transitions [1]. If caused by the approach of a codimension-1 bifurcation, the vanishing of a stable equilibrium point and the resulting transition will be preceded by a gradual decline of the linearized restoring rate of said equilibrium. This decline, in turn, leads to a weaker and slower response to perturbations, i.e., higher variance and autocorrelation in time. This result can indeed be shown analytically for fold-type bifurcations driven by small, additive white noise with standard deviation  $\sigma$  and the drift of the linearized dynamics denoted by λ: for the variance, hx2i¼ σ2=ð2λÞ, and for the autocorrelation,  $\text { A C } ( \tau ) = \exp ( - \lambda \tau )$ . Insofar as the assumption that high-dimensional complex systems such as Earth system components are prone to bifurcation-induced tipping is justified, CSD is expected to occur in the dynamics leading up to these events [2–4]. This idea has spurred

interest in the development of so-called CSD indicators or early warning signals (EWS), i.e., estimators of local system stability that allow one to anticipate bifurcationinduced transitions [3,5–8]. However, the applicability of such estimators will depend on whether the actual system’s dynamics are approximated well by the simple low-dimensional model used to derive them. This question pertains both to the approximation of the deterministic equilibrium dynamics [9–12] and the representation of omitted dimensions via a stochastic component in terms of noise [13–15]. In the most reductive model for fold-type bifurcations, a one-dimensional observable X of the system is assumed to remain close to equilibrium and thus experience approximately linear restoring forces,

$$d X _ L ^ { ( w ) } = - \lambda X _ L ^ { ( w ) } d t + d W _ t .$$

The linear restoring rate λ will then vanish gradually as the system approaches the critical forcing value of the fold bifurcation. Perturbations to the system are modeled as additive white noise dW, with W being a Wiener process. Its use assumes temporal independence of the perturbations inflicted on the system by the unresolved dynamics. However, many physical systems exhibit memory effects or persistence in their unresolved dynamics. In particular, the Mori-Zwanzig formalism implies that if an effective stochastic dynamic equation of a high-dimensional system is derived as the projection to a low-dimensional space of observed variables, the interactions between resolved

<span id="page-0-0"></span>

## andreas.morr@tum.de

Published by the American Physical Society under the terms of the Creative Commons Attribution 4.0 International license. Further distribution of this work must maintain attribution to the author(s) and the published article’s title, journal citation, and DOI.

and unresolved variables lead to non-Markovian dynamics [16,17]. To represent the memory, a model driven by red noise,

$$d X _ t = - \lambda X _ t d t + U _ t d t ,$$

with an Ornstein-Uhlenbeck process U, is more suitable [18,19]. While other continuous-time noise models with positive correlation in time exist [20,21], the specific frequency characteristics of red noise make it the most appropriate for application to many physical systems, including the Earth’s climate [22–24]. Numerous techniques exist for assessing system stability under the influence of white noise [6,25,26]. In contrast, the red noise case addressed here has so far only been approached from the standpoint of discrete-time models [13,27,28]. In the following, we see that the white noise case can be obtained as a parameter limit of the red noise case. We introduce two novel stability indicators designed to be simultaneously suitable for the red and white noise cases and compare their performance to the well-established variance and lag-one autocorrelation in the general case of nonstationary time-correlated driving noise. We also discuss the applicability of two existing discrete-time methods developed for such nonstationary noise, presented in Refs. [13,27], and assess their performance in the continuous-time setup. Lastly, we apply the novel methods to time-series data of the abrupt transition ending the African Humid Period, which was recently reproduced in simulations with a global climate model [29].

## II. METHODS

## A. Linearly restoring process under red noise forcing

We first linearize the dynamics of the observable x around a fixed point x-:

## xðtÞ¼ fðx; aÞ ≈ ∂xf(xðaÞ; a)(xðtÞ − x) -

The dynamics described via f are mutable through the external parameter a and are assumed to be autonomous. If the global dynamics fðx; aÞ are that of a generic fold bifurcation located at a certain value a¯, then the linearized restoring rate  $\lambda ( a ) > 0$  of the initial state will decrease and eventually vanish:  $\lambda ( \bar { a } ) = 0$ .

<span id="page-1-0"></span>The following formulas give a general model of a system driven by positively correlated noise, which is of particular interest when considering CSD in physical systems with the corresponding dynamics,

<span id="page-1-1"></span>where W is a Wiener process on the filtered probability space (Ω; F;ðFtÞt ∈ R;P). For comparison, we also consider the model forced by white noise:

$$d X _ l ^ { ( w ) } = - \lambda X _ l ^ { ( w ) } d t + \sigma \mathrm { d } W _ t , \qquad X _ 0 ^ { ( w ) } = 0 .$$

<span id="page-1-2"></span>The solutions to the stochastic differential equations (SDEs) (1) and (2) are

$$X _ t = \kappa \int _ 0 ^ t \exp \left ( - \lambda ( t - s ) \right ) U _ s d s ,$$

<span id="page-1-3"></span>
$$X _ i ^ { ( v ) } = \sigma \int _ 0 ^ I \exp \left ( - \lambda ( t - s ) \right ) d W _ s ,$$

respectively. Note that all parameters of the model are a priori assumed to be constant because we are interested in the stationary characteristics of the observable at any given distance from the bifurcation point. From these characteristics, we derive suitable estimators of the constant linear restoring rate λ.

Both Eqs. (3) and (4) are asymptotically stationary Gaussian processes. There exist initial distributions for  $X _ 0 ^ { ( w ) }$  and  $( X _ 0 , U _ 0 )$  , respectively, such that they are stationary for all  $t \geq 0$ . The stationary characteristics of  $X ^ { ( w ) }$  are well known since it is itself an Ornstein-Uhlenbeck process. They are given in Table I. For the red-noise-driven process X, we derive these characteristics via the corresponding Lyapunov equation (see Table II). We include explicit calculations in the Supplemental Material (SM) [30].

We further observe that the stochastics of the whitenoise-driven process  $X ^ { ( w ) }$  are the limits in the distribution of the stochastics of the red-noise-driven process X in the case that  $\kappa , \theta \rightarrow \infty$  and  $( \kappa / \theta ) \rightarrow \sigma$ . This specific convergence is an example of a more general model convergence, which has been discussed extensively in the literature [31]. It will later be of practical use when employing estimators for system stability that are sensitive to such a limit. We will henceforth only consider X as the general model and implicitly include the setting XðwÞ as a limit case.

<span id="page-1-4"></span>An important characteristic of the stationary distribution of X is that all quantities are symmetric with respect to a swapping of  $\lambda \leftrightarrow \theta$ . This characteristic will be particularly TABLE I. Stationary characteristics of the white-noise-driven process  $X ^ { ( w ) }$  defined by Eq. (2). The continuous-time (c.t.) and discrete-time (d.t.) power spectral densities (PSDs) are defined as the time-scaled c.t. and d.t. Fourier transforms taken in their squared amplitude, respectively (see SM [30] for further discussion).

$$d X _ t = - \lambda X _ t d t + \kappa U _ t d t , \quad X _ 0 = 0 , \quad ( 1 a )
\mathrm { d } U _ t = - \theta U _ t \mathrm { d } t + \mathrm { d } W _ t , \qquad U _ 0 = 0 , \quad ( 1 b )$$

| Variance          | σ2=ð2λÞ                     |
|-------------------|-----------------------------|
| ACðτÞ             | expð−λjτjÞ                  |
| c.t. PSD SðωÞ     | σ2=ðλ2 þ ω2Þ                |
| d.t. PSD Sð1Þ ðωÞ | 2 sinhðλÞ 2λ coshðλÞ−cosðωÞ |

<span id="page-2-0"></span>TABLE II. Stationary characteristics of the red-noise-driven process X defined by Eq. (1). All quantities associated with the process  $X$  are symmetric with respect to a swapping of  $\lambda \leftrightarrow \theta .$  The quantities calculated for the case  $\lambda = \theta$  coincide with the well-defined limit  $\theta \rightarrow \lambda$  of the case  $\lambda \neq \theta$ .

|                   | λ ≠ θ                                                                                                  | λ ¼ θ                                                            |
|-------------------|--------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|
| Variance          | κ2=(2λθðλ þ θÞ)                                                                                        | κ2=ð4λ3Þ                                                         |
| ACðτÞ             | \$( \lambda \exp ( - \theta   \tau   ) - \theta \exp ( - \lambda   \tau   ) ) / ( \lambda - \theta )\$ | ð1 þ λjτjÞ expð−λjτjÞ                                            |
| c.t. PSD SðωÞ     | κ2=(ðθ2 þ ω2Þðλ2 þ ω2Þ)                                                                                | κ2=ðλ2 þ ω2Þ2                                                    |
| d.t. PSD Sð1Þ ðωÞ | θ sinhðλÞ 2λθðλ2−θ2Þ κ - coshðθÞ−cosðωÞ − coshðλÞ−cosðωÞ                                              | κ2 coshðλÞ(λ cosðωÞþsinhðλÞ)−sinhðλÞ cosðωÞ−λ ( coshðλÞ−cosðωÞ)2 |

relevant when trying to infer information about one of the two in isolation. Analyzing the behavior of the quantities introduced in Table II under changes in the three parameters  $\lambda , \theta ,$  and  $\kappa$  , the risk of spurious CSD indications, and hence false alarms, becomes evident (see Table III). On the other hand, it is easy to imagine that simultaneous trends in the parameters could cause the respective observable quantity to remain constant, leading to missed alarms. We will later refer to this second case as a masking of CSD.

<span id="page-2-2"></span>We note that there exists an ARMA(2,1) representation of the process X:

Xkþ1 ¼ d ( expð−λÞþ expð−θÞ)Xk − exp ( − ðλ þ θÞ)Xk−1 þ σ0zk þ σ1zk−1; ð5Þ where the  $z _ { k }$  are independent identically distributed (i.i.d.) unit normal random variables and the constants  $\sigma _ { 0 }$  and  $\sigma _ { 1 }$  are unwieldy yet may be explicitly computed by solving the appropriate system of correlation equations. A CSD indicator relying on the ARMAðp; qÞ best model fit to data with no specific a priori fixed model structure has recently been proposed [28]. The above considerations on the rednoise-driven process X imply that this method should be sensitive to CSD in this model. At the same time, the symmetry in the parameters with respect to  $\lambda \leftrightarrow \theta$  implies a risk of spurious indications in the case of nonstationary noise, much like the conventional methods of variance and TABLE III. Behavior of the quantities in Table II when one of the three parameters is taken to the respective limit in the first column. The true CSD to anticipate a critical transition is present in the  $\lambda \rightarrow 0$  case. Considering the  $\theta \rightarrow 0$  case, the potential for a spurious indication of CSD is evident, while the AC(1) will reveal the  $\kappa \rightarrow \infty$  case as spurious. Spectral reddening refers to the value of the PSD at low frequencies, in this case,  $\omega = 0$ . The behavior is equivalent for the discrete-time and continuous-time PSD. All of the increases are strictly monotonic. The symbol “—” refers to the independence of the AC(1) from the parameter κ.

<span id="page-2-1"></span>

|       | Variance | AC(1) | Spectral reddening |
|-------|----------|-------|--------------------|
| λ → 0 | ↗∞       | ↗1    | ↗∞                 |
| θ → 0 | ↗∞       | ↗1    | ↗∞                 |
| κ → ∞ | ↗∞       |       | ↗∞                 |

AC(1). Therefore, we will not include this approach in our later comparisons of indicator performances.

## B. Estimators of system stability λ

Perhaps the most common indicators in use for the detection of CSD are increases in variance and AC(1) of the observable X [7,32,33]. As we have established above, both quantities will monotonically increase in the event of a decreasing linear restoring rate λ → 0 under either red or white noise forcing. We first present well-established estimators for these two quantities before introducing one known and two novel estimation techniques for inferring information about the linear restoring rate. We see that, for each of the estimators, the white noise limit  $\kappa , \theta \rightarrow \infty$  and  $( \kappa / \theta ) \to \sigma$  is well defined and consistent with the quantities obtained when applying the techniques to the white noise model. In our setup, the white noise case is hence a special case of the more general red noise model. Even without an a priori model decision on whether the noise is white or red, the introduced estimators are generally applicable. We discuss the application to time-series samples with a dimensionless time step  $\Delta t = 1$  , though the methods are, in principle, applicable to time series with any constant time step. Proofs for the applicability of the conventional estimation methods as well as a comparison of the quality of the estimators in terms of their sample spread for different parameter settings can be found in the SM [30], as can a numerical analysis of their distributional convergence in a central limit theorem fashion. While we do not prove a corresponding result, the numerical results suggest an underlying convergence property of our new estimators.

## 1. Variance

A consistent estimator for the variance is

Var dN ≔ 1 N k¼0 N−1 X X2 k;

converging in probability to the quantity determined in the previous section,

Var dN ⟶P N→∞ 2λθðλ þ θÞ κ2 :

## 2. Lag-1 autocorrelation

<span id="page-3-1"></span>A consistent estimator for the lag- $\tau$  autocorrelation for  $\tau < N$  is

ACdðτÞN ≔ N N − τ PN−τ−1 k P¼0 XkXkþτ k0 X2 N−1 k ; - ð6Þ

also converging in probability as

$$A C ( \tau ) _ N \frac { v } { N - \infty } \frac { \lambda \exp ( - \theta | \tau ) - \theta \exp ( - \lambda | \tau | ) } { A - \theta } .$$

## 3. Generalized least squares estimator

There exist three notable studies regarding the detection of CSD under the influence of nonstationary timecorrelated noise [13,27], with the third requiring explicit external knowledge of the noise characteristics [34]. Boettner and Boers [13] and Boers [27] build on the discrete-time model of an AR(1) process, in turn, driven by an AR(1) process

$$Y _ { k + 1 } = \varphi Y _ k + c V _ k ,
V _ { k + 1 } = \rho V _ k + z _ k ,$$

where the  $z _ { k } , \, k \in \mathbb { N }$  are i.i.d. unit normal random variables. Here, an increase towards 1 of the autoregressive parameter  $\varphi$  would be indicative of a destabilization of the underlying dynamics and hence a sign of CSD. Rearranging these discrete-time evolution equations, one arrives at the following ARMA(2,0) model for Y:

$$Y _ { k + 1 } = ( \varphi + \rho ) Y _ k - \varphi \rho Y _ { k - 1 } + c z _ { k - 1 } .$$

<span id="page-3-0"></span>ð7Þ Recalling the ARMA(2,1) representation of the continuoustime process X given in Eq. (5), it is clear that because  $\sigma _ { 1 } \neq 0$  , the marginal distributions of  $X _ { t }$  and  $Y _ { k }$  will differ in their moments and correlations. Nevertheless, it is conceivable that the methods developed for the discrete-time model might deliver satisfactory results even on data from the continuous-time case.

The unbiased estimator for  $\varphi$  introduced by Boettner et al. in Ref. [13] does not appear to be applicable. The reason is that, even when applied to time-series data generated through the intended model, Eq. (7), the algebraic expression of the estimator is not well defined on a set of positive probability, only performing well on time series much longer than the ones considered here. Applying the method to data of the continuous-time process X seems to exacerbate this issue, effectively making the interpretation of the estimator results impossible. Thus, we do not consider it for further analysis.

The method proposed and implemented by Boers in Ref. [27] builds on regressing observed increments

on the left-hand side against the system state on the right-hand side:

$$Y _ { k + 1 } - Y _ k = ( \varphi - 1 ) Y _ k + c V _ k .$$

Instead of an ordinary least squares model suitable for white noise, the AR(1) structure of V is taken into account. To this effect, the PYTHON module statsmodels and its class GLSAR are used. The resulting estimate  $\hat { \varphi }$  is taken as a stability estimator, and its increase is taken as a CSD indicator. Comparing the ARMA models (5) and (7), one could assume that the underlying value of  $\varphi$  should be approximately expð−λÞ. However, investigating the distribution of φˆ, its mean seems to significantly differ from this value (see Fig. 3.1 in the SM [30]). This finding is again due to the different ARMA structures.

## 4. Fitting to the observed autocorrelation structure

The symmetry of the stationary distribution of X with respect to exchanging  $\lambda$  and  $\theta$  implies that explicit information about the parameters cannot be inferred from one-dimensional time-series statistics of variance and AC(1). The first novel method we propose circumvents this problem by including multiple estimated moments in the assessment.

Estimating the autocorrelation structure (ACS) of the observed process X via the already-established estimator in Eq. (6), we find a tuple  $( \hat { \lambda } ^ { ( \mathrm { A C S } ) } , \hat { \theta } ^ { ( \mathrm { A C S } ) } )$  that constitutes the best model fit in the sense that the mean squared error between the observed  $\text { A C } ( \tau ) _ N$  and the theoretically computed  $\operatorname { A C } _ { \lambda , \theta } ( \tau )$  corresponding to the red noise model with these parameters (see Table II) is minimized. This case can be realized numerically by running a minimization function on the mean squared error:

ðˆ λ ðACSÞ N ; ˆ θ ðACSÞ N Þ¼ arg min ðλ;θÞ ∈ R2 Xτmax τ¼1 (ACdðτÞN − ACλ;θðτÞ ) 2 :

Since the set of arguments  $\{ ( \lambda , \theta ) \in \mathbb { R } ^ 2 | \lambda < \theta \}$  is an open set, the minimum of the above squared error does not exist a priori. In the numerical implementation, either a local minimum is found or the estimation attempt fails. To include the white noise limit, the edge case of  $\theta = \infty$  should be caught during the optimization and interpreted appropriately (see also SM [30] for a more detailed description of the numerical routine).

Though the idea of performing parameter estimation through the method of moment fitting is not new [35], so far it has not been applied to this specific problem. Note that we have made the model assumption that the correlation time  $1 / \theta$  of the noise component is always shorter than the correlation time 1=λ induced by the (locally) linear restoring dynamics. While the method is also applicable without

this assumption, we have to bear in mind that some outside knowledge about the relation of the two parameters is required in order to distinguish the trends observed in them. A relative timescale separation in the noise and the dynamics of interest is a common assumption in many applied fields such as climate science [22,36]. Furthermore, if the linear restoring rate λ indeed undergoes a decrease towards zero, at some point, it will fall below the value of θ.

Choosing a “good’’ maximum  $\tau _ { \mathrm { m a x } }$  of evaluated lags is not easy to achieve comprehensively. Estimations of the autocorrelation deteriorate with increasing τ, and the exponential decay of the theoretical model ACS implies that, for high lags, the change in neighboring lags is negligible. For all applications we are considering, a choice of  $\tau _ { \max } = 3$  delivers satisfactory results. A proof for the convergence of this estimator could be obtained by adapting the proof of Lemma 3.4 in Ref. [35], though we do not attempt it here.

## 5. Fitting to the observed power spectral density

Similarly, determining the model with the least mean squared error between the theoretically computed model PSD and the observed PSD suggests a choice of the squared absolute value of the discrete-time Fourier transform of the data:  $( \hat { \lambda } ^ { ( \mathrm { P S D } ) } , \hat { \theta } ^ { ( \mathrm { P S D } ) } , \hat { \kappa } ^ { ( \mathrm { P S D } ) } )$ . In this case, the observed PSD is

$$S ^ { ( 1 ) } ( \omega ) _ N = \left | \frac { 1 } { \sqrt { N } } \sum _ { k = 0 } ^ { N - 1 } \exp ( - i \omega k ) X _ k \right | ^ 2 .$$

In contrast to the previous ACS case, the discrete-time PSD is not equal to the continuous-time PSD, and it is imperative to choose the former, given in Table II.

The discrete-time PSD will be a periodic function classically probed on the frequencies  $F : = \{ ( 2 \pi l / N ) | l =$   $1 , . . . , N / 2 - 1 \}$  if  $\textit { N }$  is even and  $F : = \{ ( 2 \pi l / N ) | l =$   $1 , \ldots , ( N - 1 ) / 2 \}$  if  $N$  is odd. In order to weight the entire frequency range more evenly, taking the logarithm of the observed and expected PSD is advantageous. Averaging over neighboring frequencies to smooth out the fitting target may also improve the quality of the estimations. The estimator is then given by

- λ ˆ ðPSDÞ N ; ˆ θ ðPSDÞ N ;κˆ ðPSDÞ N 

¼ arg min X (log(Sð1dÞ ðωÞN)−log(Sð1Þ λ;θ;κðωÞ ))2 : ðλ;θ;κÞ∈R3 þ ω∈F

Much like in the formulation of the estimators relying on the ACS, the set of arguments is open, and possible infima of the squared error on the boundary should be interpreted correctly in implementations. This case is, again, particularly relevant for the detection of the white noise limit

This method bears similarities with the ratio of spectra (ROSA) method recently proposed in Ref. [34]. In their approach, Clarke et al. also performed a least square error fit between two PSDs, but they relied on dividing out the PSD of the driving noise, which needs to be known a priori. Therefore, this method is not suited to infer information about the stability of the system from the observable alone. In their practical implementation, they reverted to the continuous-time PSD as a theoretical fitting target. This choice can lead to considerable biases due to the mismatched behavior of the discrete-time PSD for frequencies close to the Nyquist frequency.

Using the PSD instead of the ACS as a model-fit target has two practical advantages in our context. First, since we are using the entire relevant frequency domain, we are not faced with having to fix another degree of freedom in the estimation. In the ACS method, this was the number of included lags  $\tau _ { \max }$ . Second, since only the omitted zero frequency entry of the PSD is sensitive to a shift of the time series by a constant, the method is considerably more stable with respect to prior centering and low-order detrending. This feature is particularly relevant in applications where the approximate Ornstein-Uhlenbeck residual first has to be separated from a slow deterministic trend.

## III. RESULTS

## A. Comparison of the indicators

To compare the performance of the proposed indicators, we first formulate a general application setting. This setting will describe the range of possible parameter evolutions we posit for some real-world case of detecting CSD. In the classical setting, we would assume the white noise limit  $\kappa / \theta \rightarrow \sigma$  and further assume that  $\sigma$  is fixed during the time of observation. In that case, none of the indicators is prone to spurious indication or masking of CSD. However, in the general red noise case, not only the parameter of interest, i.e.,  $\lambda$ , but also the noise parameters  $\theta$  and  $\kappa$  change in time. In this case, the two conventional indicators likely give false-positive (spurious) or false-negative (masking) results. To quantitatively compare these pitfalls, we perform a disjoint window analysis on data from a large range of randomly drawn parameter settings. We check the resulting series of estimations for a positive Kendall’s τ in ACð1Þ, Var, φˆ, −ˆ λðACSÞ , and −ˆ λðPSDÞ , respectively, each suggesting CSD. We then plot the receiver-operating characteristic (ROC) for each indicator to compare their ability to discern the cases with a truly decreasing linear restoring rate λ from those where no change takes place.

<span id="page-4-0"></span>The general model setting in which we probe our estimators is defined by

$$d X _ t = - \lambda ( t ) X _ t d t + \kappa ( t ) U _ t d t , \quad X _ 0 = 0 , \quad ( 8 a )
d U _ t = - \theta ( t ) U _ t d t + d W _ t , \quad U _ 0 = 0 . \quad ( 8 b )$$

 $\theta , \kappa \rightarrow \infty$  and  $( \kappa / \theta ) \to \sigma \in \mathbb { R } _ +$  (see, again, SM [30]).

Linearizing the equilibrium dynamics via λ is expected to be a good enough approximation to justify this setup, replacing an actual codimension-1 bifurcation. Since the parameters are now deterministic functions of time, our considerations about the formerly stationary process X do not hold exactly anymore. Nevertheless, with reasonably slow changes in the parameters, the indicators can capture the contemporary stability of the system given by λ to a satisfactory degree.

The following settings are considered in this analysis. The linear restoring rate λ either follows the decline that is typical for a fold bifurcation in normal form with a linear change in the bifurcation parameter, i.e.,

$$\lambda ( t ) : = \lambda _ 0 \sqrt { 1 - t / T } ,$$

or it remains constant, i.e.,

$$\lambda ( t ) \equiv \lambda _ 0 .$$

Here, T ¼ 14000 is the time span of the complete experimental setup, and  $\lambda _ 0 \sim \mathcal { U } ( 0 . 3 , 0 . 5 )$  is a randomly drawn scaling parameter. Note that  $\theta$  and  $\kappa$  evolve linearly starting from  $\theta _ 0 , \kappa _ 0 \sim \mathcal { U } ( 0 . 5 , 4 )$  and ending at  $\theta _ T , \kappa _ T \sim \mathcal { U } ( 0 . 5 , 4 )$ , respectively:

$$\theta ( t ) : = \left ( 1 - \frac { t } { T } \right ) \theta _ 0 + \frac { t } { T } \theta _ T , \quad \kappa ( t ) : = \left ( 1 - \frac { t } { T } \right ) \kappa _ 0 + \frac { t } { T } \kappa _ T .$$

The samples are generated by discrete-time integration of the continuous-time differential equation in Eq. (2) via the Euler method using time steps  $\delta t = 0 . 1$  after having integrated Eq. (8). In 20 disjoint windows of size N ¼ 700 each, we apply the four estimators in question and calculate the Kendall’s  $\tau$  value for each of these indicator series of size 20. Applying the methods on overlapping windows instead of a disjoint partition does not affect any of the presented results. We draw 5000 random instances of  $( \lambda _ { 0 } , \theta _ { 0 } , \theta _ { T } , \kappa _ { 0 } , \kappa _ { T } )$  , and for each, we generate one sample time series for a truly decreasing and one for a constant λðtÞ. Based on these findings, we may assess the true- and false-positive rates of the different indicators and, hence, benchmark our newly proposed indicators against existing ones. A visualization of one of these sample instances, along with the relevant parameter thresholds, is given in Fig. 1. The corresponding sample paths in this case clearly show a spurious increase in the observed variance and AC (1), rendering them unsuitable indicators of CSD despite their wide usage. The reason is that the trends in both noise parameters  $\theta$  and  $\kappa$  have the same effect as decreasing  $\lambda$  with respect to these quantities.

The ROC curve is determined by varying the threshold value demanded of the Kendall’s τ to qualify as a significant increase in the respective estimator. If this threshold is high, there will be a high number of false

<span id="page-5-0"></span>

| 4-         | True CSD            |   |           | No CSD              |   |      |
|------------|---------------------|---|-----------|---------------------|---|------|
| (a)        |                     |   | (b        |                     |   |      |
| (c)        |                     | - | (d)       |                     | m |      |
| Var AC (1) |                     |   |           |                     |   |      |
|            |                     |   | (e)       |                     |   | (f)  |
| 0.0        | 3.5 7.0 10.5 Time t |   | _0.0 x103 | 3.5 7.0 10.5 Time t |   | x103 |

FIG. 1. Example of a randomly generated parameter setting according to the procedure described in the main text. (a),(b) Evolutions of  $\lambda ( t ) , \, \theta ( t )$  , and  $\kappa ( t )$ . The  $\lambda ( t )$  corresponding to true critical slowing down is given in panel (a) while that of the null model is given in panel (b). The red dashed lines represent the boundary values of the uniform distributions from which the start and end values of the parameters were drawn. (c),(d) Respective generated sample paths, along with the partition into disjoint windows for the subsequent application of the estimators [results shown in panels (e) and (f)]. In this parameter setting, a spurious indication of CSD is possible, as can be observed in panel (f). The reason is that the trends of  $\theta ( t )$  and  $\kappa ( t )$  influence the quantities of variance and AC(1) of the observable X in a way that is indistinguishable from true CSD.

negatives in the decreasing λ case. As one gradually lowers the threshold (moving from the bottom left to the top right in Fig. 2), a good indicator will show a more rapid increase in true-positive than in false-positive results, which results in a characteristic arc toward the top-left corner of the plane for a good indicator. A one-dimensional performance metric of the estimator is the area under the ROC curve (AUC), which is a quantity commonly employed for the comparison of CSD indicators [37–40]. The ROC curves, along with the respective AUC values, can be seen in Fig. 2(a).

In the context of assessment through Kendall’s  $\tau$  trends, it bears mentioning that the kind of sensitivity-specificity analysis inherent to the ROC is missing the information on the explicit threshold value along the curve. In order to obtain a complete curve, the threshold value may have to be reduced to −1, thus interpreting negative values in Kendall’s τ as positive outcomes. In our plots of the ROC curves, we mark the point along the curve at which the last sensible threshold of zero is crossed. The higher the truepositive rate (TPR) associated with this point, the larger the amount of true-positive classifications that are indeed reasonable. As expected, the false-positive rate (FPR)

<span id="page-6-0"></span>

|                            |      |     |   | 00% d CSD: 60%          |    |              |     |
|----------------------------|------|-----|---|-------------------------|----|--------------|-----|
|                            | (a   |     |   |                         |    | (b)          |     |
| Var [0.57]                 |      |     |   |                         |    |              |     |
|                            | 0.93 |     |   |                         |    | AC(1) [0.75] |     |
|                            |      |     |   |                         |    | [0.85]       |     |
| (ACS) [0.94] X(PSD) [0.94] |      |     |   |                         |    |              |     |
| 25 50 75                   |      | 100 | 0 | 25                      | 50 | 75           | 100 |
| False positive rate [%]    |      |     |   | False positive rate [%] |    |              |     |

FIG. 2. ROC curves for each of the considered CSD indicators obtained through the procedures laid out in the main text. (a) Comparison performed on the entirety of the decline in λðtÞ typical for a fold bifurcation. The ROC curves of the indicators using the ACS and PSD concur at nearly perfect discrimination. The AUC is given in the legends. The symbols mark the locations within the curve generation at which the threshold value of the Kendall’s τ is zero. In panel (b), only 60% of the trend and 60% of available data were used. The two novel indicators introduced here, based on the ACS and PSD, respectively, perform best in both comparison settings. The quality of all indicators deteriorates as the amount of available data decreases and the underlying trend in λðtÞ becomes less pronounced, corresponding to the setting where one is still far away from a bifurcation-induced transition. The individual reasons for this finding are discussed in the main text.

associated with this point is approximately 50% for all of the indicators since the null model is, by construction, symmetric with respect to the parameter trends (Fig. 2). In an application, one would likely choose a higher classification threshold for the Kendall’s  $\tau$  value, which would curtail the false-positive rate and increase the significance of positive results in a statistical sense.

Comparing the AUC values of the five indicators in Fig. 2(a), the conventional marker variance and AC(1) perform worst under our broad model assumption of evolving noise characteristics. However, AC(1) still captures the CSD better than the variance. The estimator φˆ and the novel estimation methods via ACS and PSD give the most robust indication of whether CSD is actually taking place in this case.

The sharp dropoff in the linear restoring rate towards the end of the parameter time series is characteristic of foldtype bifurcations. Yet, allowing assessment of CSD up until the bifurcation point can give an unrealistically positive impression of the indicator’s skill because, in the immediate proximity to a bifurcation point, noise-induced tipping may become inevitable [41,42]. In applications, the indicator should be able to confidently assess whether CSD is taking place long before the sharp dropoff in λ dominates the dynamics. Thus, we are prompted to perform a similar comparison to that above but on data corresponding to the first 60% of the evolution in the linear restoring rate λ.

The noise parameters  $\theta$  and  $\kappa$  still evolve according to the same constraints as before but now in only the first 60% of the time frame. The amount of available disjoint windows for the respective estimations also reduces to this fraction accordingly.

We give the ROC curves for this more realistic setting in Fig. 2(b) and further illustrate the comparison between the two situations in Fig. 3. In the more realistic case of having only access to data still relatively far from the bifurcation point, the new CSD indicators introduced here  $( \lambda ^ { \mathrm { A C S } }$  and λPSD) dramatically outperform all other indicators in terms of the ROC curves and the AUC, including φ. It should also be noted that all indicators perform worse in this more realistic comparison setting compared to the case of full access to the data, up to the bifurcation point. For the two conventional indicators variance and AC(1), the reduced performance is due to the relative sizes of the parameter trends. Lacking the sharp decline in λ toward the bifurcation, the changes in the other two parameters can more easily overwhelm the effects of a changing λ. For the indicators proposed here, using the estimators  $\hat { \lambda } ^ { ( A C S ) }$  and λðPSDÞ , the reason for the increase in faulty results is not rooted in spurious or masking effects themselves. Instead, a higher uncertainty associated with the estimations leads to more noise in the indicator trends. This uncertainty stems from the fact that the methods respond more sensitively to the fast parameter changes in  $\theta$  and  $\kappa$ . A larger amount of longer windows of data would work against this statistical effect, yet in applications, the amount of data available is

<span id="page-6-1"></span>

Tru

|     |     |            |      |         |     |            |      | (f)  |
|-----|-----|------------|------|---------|-----|------------|------|------|
| 0.0 | 3.5 | 7.0 Time t | 10.5 | 0.0 103 | 3.5 | 7.0 Time t | 10.5 | x103 |

FIG. 3. Example for a randomly generated parameter setting according to the intensified comparison procedure described in the main text (panels are equivalent to those in Fig. 1), but note the inverted trends of  $\theta ( t )$  and  $\kappa ( t )$ . In this parameter setting, masking of CSD is possible. The reason is that the trends of  $\theta ( t )$  and  $\kappa ( t )$  counteract the effect of a decreasing λðtÞ in the theoretical stationary quantities of variance and AC(1) of the observable X.

AC(1

<span id="page-7-0"></span>

|     |   |       | .9 |
|-----|---|-------|----|
|     |   |       | .8 |
|     |   |       | .6 |
| 8 9 | 2 | 38 38 |    |

Fraction of CSD observed in estimations [%]

FIG. 4. AUC values obtained from ROC curves of each of the discussed CSD indicators in different observational settings. The parameter evolutions of  $\lambda ( t )$  ,  $\theta ( t )$  , and  $\kappa ( t )$  are generated as outlined in the main text. The length of the time series indicated on the y axis of each panel is divided into 20 disjoint windows. The percentage on the x axis determines how many of these windows are used to assess CSD in the synthetically generated data. Highlighted in pink and red are the values corresponding to the ROC curves presented in Figs. 2(a) and 2(b), respectively. The black cross sections of these heat maps are shown in Figs. 5(a) (dashed) and 5(b) (dotted), respectively.

often limited and of the order of magnitude discussed in this section. Thus, comparing the techniques boils down to a trade-off between exposure to spurious indication or masking and potential misestimation due to a lower signalto-noise ratio. Nevertheless, our results show that the two indicators proposed in this work should always be preferred over the conventional variance and AC(1).

<span id="page-7-1"></span>

|         | 000                                         | Observed CSD: 60%         |      |
|---------|---------------------------------------------|---------------------------|------|
| 0.9 0.8 |                                             | Var JAC                   |      |
| 0.5     |                                             |                           | x103 |
|         | 20 40 60 80 100                             | 5 10 15 20 25 30          |      |
|         | Fraction of CSD observed in estimations [%] | Length of the time series |      |

FIG. 5. One-dimensional cross sections of the heat maps in Fig. 4. In panel (a), the length of the evaluated time series is kept constant at T ¼ 14000 while the fraction of the time series before tipping that is used for CSD estimation with the different indicators is varied. In panel (b), this fraction is kept constant at 60% while the length of the evaluated time series is varied.

We further illustrate this trade-off by performing the above analysis for an ensemble of different configurations, varying the time-series length and the percentage of the time series used to detect CSD. Figure 4 shows the AUC values for each CSD indicator under these varying conditions, and Fig. 5 shows cross sections along fixed choices of the total timeseries length and the observed fraction. It is apparent that the quality of assessment for the conventional methods almost exclusively depends on the fraction of CSD under observation and not the amount of data points. The novel methods designed for the continuous-time red noise case can detect CSD at much earlier points in time, i.e., after very few observed windows. Even though the discrete-time red noise method via  $\hat { \varphi }$  performs better than the two conventional indicators, the novel methods still clearly outperform it.

## B. Analyzing the desertification of the Western Sahara

In the following, we show how the methods introduced above can be used to discriminate between different physical candidate mechanisms leading to real-world abrupt transitions, focusing on the example of the abrupt desertification of the Western Sahara some 6 thousand years ago. Hopcroft and Valdes [29] investigated the retreat of Western Sahara vegetation during the mid-Holocene epoch and, in particular, whether climate models support the view of an abrupt retreat possibly caused by bifurcation dynamics. In the Western Sahara region, the contemporary climate is that of an arid, hot desert. Paleoclimate evidence suggests that during the late Pleistocene and early to mid-Holocene epochs, until about 6 thousand years ago, there was abundant savanna-type vegetation present in the same region [43]. The driving external variable responsible for this change was the orbital forcing, which affects the Northern Hemisphere summer insolation [44]. Before 6 thousand years ago, the increased summer insolation in the Western Sahara facilitated the green Sahara via the following feedback mechanism: The vegetation in the region had a lower reflectivity than the desert and hence absorbed more solar energy, which can fuel convective systems and even cause a northward extension of the West African summer monsoon system [45]. Changes in cloud cover and evapotranspiration must also be considered [45,46].

There has been a debate about whether the available paleoclimate data allow for the characterization of the Western Sahara vegetation system as a tipping element [47–49], in the strict sense of exhibiting bifurcation dynamics that can lead to critical transitions between alternative states. Even though the aforementioned conceptual “Charney” model of the above-described feedback is plausible, there may be more complex and spatially constrained dynamics at play. A suitable consistency check of the hypothesis of positive feedback mechanisms driving the transition is to investigate the time series for indications of critical slowing down. Hopcroft and Valdes [29,50] performed a preliminary analysis of the variance in vegetation coverage in the advent of the transition and found a

clear increase. This finding may be interpreted as an indication of critical slowing down if the underlying model assumptions on the noise are valid. These include the rather strict assumption of the disturbances inflicted on the system being well represented by stationary white noise and excludes nonstationary temporal correlations. Such correlations can be found in atmospheric observables, which are relevant to the dynamics of vegetation systems. We will analyze the time-series data obtained from the model configuration of Hopcroft and Valdes [29] with respect to critical slowing down using our novel estimation methods for quantifying system stability. The underlying premise for the applicability of the red noise model is to assume that disturbances in precipitation drive the vegetation dynamics. More specifically, the following linearized conceptual model of the Western Sahara vegetation system warrants the application of our novel methods to simulated data from the complex general circulation model of Ref. [29] (see SM [30] for a more detailed motivation [30]):

<span id="page-8-1"></span><span id="page-8-0"></span> $d V _ t = - \lambda ( t ) ( V _ t - \overline { V } ( t ) ) d t + \kappa _ V ( t ) ( P _ t - \bar { P } ( t ) ) d t ,$   $d P _ t = - \theta ( t ) ( P _ t - \bar { P } ( t ) ) d t + \kappa _ P ( t ) d W _ t ,$  - ð9bÞ

where  $\bar { V } ( t )$  denotes the equilibrium of  $V ( t )$ . The overall negative feedback strength −λðtÞ acts on the yearly averaged spatially extended vegetation VðtÞ, measured as the fraction of ground covered by certain plant functional types. Furthermore, the rate of change of V away from equilibrium  $\bar { V } ( t )$  is assumed to be proportional to deviations of the precipitation P from its contemporary equilibrium PðtÞ. These deviations are, in turn, modeled as an Ornstein-Uhlenbeck process with correlation parameter θðtÞ. The equilibrium dynamics of the vegetation thus follow the linearized model driven by continuous-time red noise [cf. Eq. (1)] introduced and analyzed in the previous sections. The conceptual model introduced in Eqs. (9a) and (9b), though not further investigated numerically, serves as the argumentative basis for the application of our methods to the time-series data of Ref. [29]. A decrease of the feedback parameter λðtÞ can, in this context, be interpreted as a weakening of the stability of the vegetation system in the general circulation model. Such indications on the basis of CSD, were they to be found, would imply that positive feedback is gaining in strength while negative feedback weakens.

On yearly averaged time-series data of vegetation and precipitation obtained from the climate model in Ref. [29], we first determine  $\bar { V } ( t )$  and  $\bar { P } ( t )$  by applying a Gaussian filter. The analysis is performed up until the observed tipping point, which is defined to be the point of highest negative curvature in VðtÞ. The stability estimators based on the ACS and PSD are each employed on the time-series data of  $V _ t - \bar { V } ( t )$  and  $P _ t - \bar { P } ( t )$ . In the first case,  $\lambda ( t )$  and θðtÞ are inferred from the vegetation data, while in the

<span id="page-8-2"></span>1.0

| 0.01                                                                          |       | of    |                                  | V (t                                                                                             |       |     |
|-------------------------------------------------------------------------------|-------|-------|----------------------------------|--------------------------------------------------------------------------------------------------|-------|-----|
|                                                                               |       |       |                                  | AC(1) of 1                                                                                       | -0.85 | .90 |
| 0.50-                                                                         |       |       | o                                | \$\lambda ^ { ( \mathbf { A C S } ) } \text { o n } V _ t - \bar { V } ( t )\$ psp) on Vt - v(t) |       |     |
| 0.25                                                                          |       |       |                                  |                                                                                                  |       |     |
| \$\theta ^ { ( \mathrm { A C S } ) } \text { o n } V _ t - \bar { V } ( t )\$ |       |       |                                  |                                                                                                  |       |     |
|                                                                               |       |       | o                                | \$\theta ^ { ( \mathrm { A C S } ) } \text { o n } P _ t - \bar { P } ( t )\$ (SD) on Vt - V (t) |       |     |
|                                                                               |       |       | o                                | (SD) on P1 - P(t)                                                                                |       |     |
|                                                                               | 10000 | -8000 | -4000 -6000 Years before present | –2000                                                                                            | 0     |     |

FIG. 6. Analysis of simulations from a complex climate model for the African Humid Period obtained from Ref. [29] for the model cell located at  $2 5 ^ { \circ }$  latitude and  $3 . 7 5 ^ { \circ }$  longitude. Panels (a) and (b) show the time-series data and its contemporary mean obtained via a Gaussian filter. The tipping point is marked in gray. In panel (c), the conventional EWS of variance and AC(1) suggest CSD. The estimation of system stability λ via the ACS and PSD of V in panel (d) supports this indication consistently and rules out the counter-hypothesis, namely, effects of nonstationary red noise as the main cause. We emphasize that this discrimination could not be performed based on variance and AC(1). In panel (e), the two estimations of the correlation parameter  $\theta$  of the precipitation based on data from V and P, respectively, can be compared. While they differ at times by a factor of about 2, they match qualitatively in order of magnitude. Their individual trends are approximately flat, indicating no substantial change in the correlation characteristics over the observed time span.

second case,  $\theta ( t )$  is inferred from the precipitation data. A consistency check of the presuppositions made in our conceptual model defined by Eqs. (9a) and (9b) can be performed by comparing the two estimations of  $\theta ( t )$ . Figure 6 shows the results for the data of one specific simulation grid cell at 25 °N and 3.75 °W. Analogous analyses with similar results for other grid cells can be found in the SM [30]. A decrease in λðtÞ can clearly be observed in all of these applications. Thus, the increase in variance in the advent of the transition observed by Hopcroft and Valdes [29,50], using the methodology introduced here, can be attributed to an actual decrease in system stability. The results from  $\theta ( t )$  stemming from the

two time series match qualitatively, encouraging the proposed conceptual linear model as a good representation of the equilibrium dynamics.

## IV. DISCUSSION

The estimators for variance and AC(1) commonly employed as indicators for CSD easily lead to a false assessment when aspects of the driving noise cannot be assumed to be constant. In the case of the general red noise model, we have discussed this finding on the basis of theoretical considerations and demonstrated it on sample data.

The two, new CSD indicators we introduced here, designed to be sensitive to changes in the correlation characteristics of the red noise, perform substantially better across a broad range of parameter configurations as measured by the receiver-operating characteristic. However, their performance still depends on the length of the given time-series data, as seen in Figs. 4 and 5. In effectively every configuration of the size and number of observed windows given there, the two novel methods outperform other existing methods of detecting CSD, including methods designed for discrete-time red noise.

Many questions in the context of potentially bifurcation-induced tipping in applications may be more robustly assessed with these new methods. We presented the example of the desertification of the Green Sahara. Applying our methods to paleoclimate model data reveals that this archetype of abrupt climate change is indeed associated with a weakening of negative feedback, in the underlying physical system. This finding has crucial implications for the existence of similar instabilities in the current climate and the potential crossing of tipping points in the context of ongoing anthropogenic global warming.

<span id="page-9-8"></span><span id="page-9-7"></span>We stress that, in general, the rather specific red noise model need not be a good fit for observed time series without first performing an adequate analysis. In most cases, it will rely on a physical understanding of the underlying dynamics. In order to apply our methods to data concerning the desertification of the Western Sahara, we have posited such a conceptual model and performed an analysis of model consistency and system stability based on the ACS and PSD of the available model data. The results allow for the attribution of the previously observed increase in variance before the transition to a destabilization of the system measured by its linear restoring rate. In the absence of such confirmation, changes in the driving noise of the system could not be excluded as the main cause for observed critical slowing down.

<span id="page-9-6"></span><span id="page-9-5"></span>The GitHub repository RedNoiseEstimatorComparison [51] can be used to access the code generating all figures in this manuscript. Therein, numerical implementations of all discussed methods are included.

## ACKNOWLEDGMENTS

We thank P. Hopcroft and P. Valdes for helpful discussions and for providing the climate model simulations. This work is ClimTip contribution #5; the ClimTip project has received funding from the European Union’s Horizon Europe research and innovation programme under Grant Agreement No. 101137601. N. B. acknowledges further funding from the Volkswagen Stiftung and the European Union’s Horizon 2020 research and innovation programme under the Marie Sklodowska-Curie Grant Agreement No. 956170, funded by the European Union.

<span id="page-9-4"></span><span id="page-9-3"></span><span id="page-9-2"></span><span id="page-9-1"></span><span id="page-9-0"></span>Views and opinions expressed are those of the author(s) only and do not necessarily reflect those of the European Union or the European Climate, Infrastructure and Environment Executive Agency (CINEA). Neither the European Union nor the granting authority can be held responsible for views and opinions in this work.

[1] C. Kuehn, A mathematical framework for critical transitions: Bifurcations, fast–slow systems and stochastic dynamics, Physica D (Amsterdam) 240, 1020 (2011). [2] V. Dakos, M. Scheffer, E. H. van Nes, V. Brovkin, V. Petoukhov, and H. Held, Slowing down as an early warning signal for abrupt climate change, Proc. Natl. Acad. Sci. U.S.A. 105, 14308 (2008). [3] M. Scheffer, J. Bascompte, W. A. Brock, V. Brovkin, S. R. Carpenter, V. Dakos, H. Held, E. H. van Nes, M. Rietkerk, and G. Sugihara, Early-warning signals for critical transitions, Nature (London) 461, 53 (2009). [4] N. Boers, M. Ghil, and T. F. Stocker, Theoretical and paleoclimatic evidence for abrupt transitions in the Earth system, Environ. Res. Lett. 17, 093006 (2022). [5] T. M. Lenton, V. N. Livina, V. Dakos, E. H. van Nes, and M. Scheffer, Early warning of climate tipping points from critical slowing down: Comparing methods to improve robustness, Phil. Trans. R. Soc. A 370, 1185 (2012). [6] T. M. Bury, C. T. Bauch, and M. Anand, Detecting and distinguishing tipping points using spectral early warning signals, J. R. Soc. Interface 17, 20200482 (2020). [7] I. A. van de Leemput, M. Wichers, A. O. J. Cramer, D. Borsboom, F. Tuerlinckx, P. Kuppens, E. H. van Nes, W. Viechtbauer, E. J. Giltay, S. H. Aggen, C. Derom, N. Jacobs,  
K. S. Kendler, H. L. J. van der Maas, M. C. Neale, F. Peeters, E. Thiery, P. Zachar, and M. Scheffer, Critical slowing down as early warning for the onset and termination of depression, Proc. Natl. Acad. Sci. U.S.A. 111, 87 (2014). [8] N. Boers, Early-warning signals for Dansgaard-Oeschger events in a high-resolution ice core record, Nat. Commun. 9, 2556 (2018). [9] A. Hastings and D. B. Wysham, Regime shifts in ecological systems can occur with no warning, Ecol. Lett. 13, 464 (2010). [10] L. Dai, K. S. Korolev, and J. Gore, Relation between stability and resilience determines the performance of early

warning signals under different environmental drivers, Proc. Natl. Acad. Sci. U.S.A. 112, 10056 (2015). [11] C. Boettiger, N. Ross, and A. Hastings, Early warning signals: The charted and uncharted territories, Theor. Ecol. 6, 255 (2013). [12] P. Ritchie and J. Sieber, Early-warning indicators for rateinduced tipping, Chaos 26, 093116 (2016). [13] C. Boettner and N. Boers, Critical slowing down in dynamical systems driven by nonstationary correlated noise, Phys. Rev. Res. 4, 013230 (2022). [14] M. C. Boerlijst, T. Oudman, and A. M. de Roos, Catastrophic collapse can occur without early warning: Examples of silent catastrophes in structured ecological models, PLoS One 8, e62033 (2013). [15] C. Kuehn, K. Lux, and A. Neamţu, Warning signs for non- Markovian bifurcations: Colour blindness and scaling laws, Proc. R. Soc. A 478, 20210740 (2022). [16] R. Zwanzig, Memory effects in irreversible thermodynamics, Phys. Rev. 124, 983 (1961). [17] A. J. Chorin, O. H. Hald, and R. Kupferman, Optimal prediction and the Mori–Zwanzig representation of irreversible processes, Proc. Natl. Acad. Sci. U.S.A. 97, 2968 (2000). [18] P. Hänggi and P. Jung, Colored Noise in Dynamical Systems, in Advances in Chemical Physics (John Wiley & Sons, New York, 1994). [19] A. Morr, D. Kreher, and N. Boers, Red noise in continuoustime stochastic modelling, arXiv:2212.03566. [20] J. S. Mišura, Stochastic Calculus for Fractional Brownian Motion and Related Processes, Lecture Notes in Mathematics (Springer, New York, 2008). [21] M. Rypdal and K. Rypdal, Long-memory effects in linear response models of Earth’s temperature and implications for future global warming, J. Clim. 27, 5240 (2014). [22] K. Hasselmann, Stochastic climate models Part I. Theory, Tellus 28, 473 (1976). [23] P. Hänggi, P. Jung, C. Zerbe, and F. Moss, Can colored noise improve stochastic resonance?, J. Stat. Phys. 70, 25 (1993). [24] Z. Liao, K. Ma, M. S. Sarker, S. Tang, H. Yamahara, M. Seki, and H. Tabata, Quantum analog annealing of gaindissipative Ising machine driven by colored Gaussian noise, Adv. Theory Simul. 5, 2100497 (2022). [25] H. Held and T. Kleinen, Detection of climate system bifurcations by degenerate fingerprinting, Geophys. Res. Lett. 31 (2004). [26] P. Ditlevsen and S. Ditlevsen, Warning of a forthcoming collapse of the Atlantic meridional overturning circulation, Nat. Commun. 14, 4254 (2023). [27] N. Boers, Observation-based early-warning signals for a collapse of the Atlantic Meridional Overturning Circulation, Nat. Clim. Change 11, 680 (2021). [28] M. Rodal, S. Krumscheid, G. Madan, J. Henry LaCasce, and  
N. Vercauteren, Dynamical stability indicator based on autoregressive moving-average models: Critical transitions and the Atlantic meridional overturning circulation, Chaos 32, 113139 (2022). [29] P. O. Hopcroft and P. J. Valdes, Paleoclimate-conditioning reveals a North Africa land-atmosphere tipping point, Proc. Natl. Acad. Sci. U.S.A. 118, e2108783118 (2021). [30] See Supplemental Material at http://link.aps.org/ supplemental/10.1103/PhysRevX.14.021037 for mathematical derivations, numerical analysis, and further applications. [31] W. Horsthemke and R. Lefever, Noise-Induced Transitions (Springer, Berlin, 1984). [32] C. Meisel, A. Klaus, C. Kuehn, and D. Plenz, Critical slowing down governs the transition to neuron spiking, PLoS Comput. Biol. 11, e1004097 (2015). [33] N. Boers, N. Marwan, H. M. J. Barbosa, and J. Kurths, A deforestation-induced tipping point for the South American monsoon system, Sci. Rep. 7, 41489 (2017). [34] J. J. Clarke, C. Huntingford, P. D. L. Ritchie, and P. M. Cox, Seeking more robust early warning signals for climate tipping points: The ratio of spectra method (ROSA), Environ. Res. Lett. 18, 035006 (2023). [35] K. V. Spiliopoulos, Method of moments estimation of Ornstein-Uhlenbeck processes driven by general L´evy process, Ann. l’ISUP LIII, 3 (2009), https://hal.science/ hal-03634226. [36] C. L. E. Franzke, T. J. O’Kane, J. Berner, P. D. Williams, and V. Lucarini, Stochastic climate theory and modeling, WIREs Clim. Change 6, 63 (2015). [37] C. Boettiger and A. Hastings, Quantifying limits to detection of early warning for critical transitions, J. R. Soc. Interface 9, 2527 (2012). [38] X. Zhang, C. Kuehn, and S. Hallerberg, Predictability of critical transitions, Phys. Rev. E 92, 052905 (2015). [39] T. M. Bury, R. I. Sujith, I. Pavithran, M. Scheffer, T. M. Lenton, M. Anand, and C. T. Bauch, Deep learning for early warning signals of tipping points, Proc. Natl. Acad. Sci. U.S.A. 118, e2106140118 (2021). [40] T. Brett, M. Ajelli, Q.-H. Liu, M. G. Krauland, J. J. Grefenstette, W. G. van Panhuis, A. Vespignani, J. M. Drake, and P. Rohani, Detecting critical slowing down in high-dimensional epidemiological systems, PLoS Comput. Biol. 16, e1007679 (2020). [41] P. Ashwin, S. Wieczorek, R. Vitolo, and P. Cox, Tipping points in open systems: Bifurcation, noise-induced and ratedependent examples in the climate system, Phil. Trans. R. Soc. A 370, 1166 (2012). [42] Y. Meng, Y.-C. Lai, and C. Grebogi, Tipping point and noise-induced transients in ecological networks, J. R. Soc. Interface 17, 20200645 (2020). [43] A.-M. L´ezine, W. Zheng, P. Braconnot, and G. Krinner, Late Holocene plant and climate evolution at Lake Yoa, northern Chad: pollen data and climate simulations, Climate Past 7, 1351 (2011). [44] J. E. Kutzbach, Monsoon climate of the early Holocene: Climate experiment with the Earth’s orbital parameters for 9000 years ago, Science 214, 59 (1981). [45] J. Charney, W. J. Quirk, S. Chow, and J. Kornfield, A comparative study of the effects of albedo change on drought in semi–arid regions, J. Atmos. Sci. 34, 1366 (1977). [46] M. Claussen and V. Gayler, The greening of the Sahara during the mid-Holocene: Results of an interactive atmosphere-biome model, Global Ecol. Biogeography Lett. 6, 369 (1997). [47] S. Kröpelin, D. Verschuren, A.-M. L´ezine, H. Eggermont,  
C. Cocquyt, P. Francus, J.-P. Cazet, M. Fagot, B. Rumes,

J. M. Russell, F. Darius, D. J. Conley, M. Schuster, H. von Suchodoletz, and D. R. Engstrom, Climate-driven ecosystem succession in the Sahara: The past 6000 years, Science 320, 765 (2008). [48] M. Claussen, Late quaternary vegetation-climate feedbacks, Climate Past 5, 203 (2009). [49] M. Claussen, S. Bathiany, V. Brovkin, and T. Kleinen, Simulated climate–vegetation interaction in semi-arid regions affected by plant diversity, Nat. Geosci. 6, 954 (2013). [50] P. O. Hopcroft and P. J. Valdes, Green Sahara tipping points in transient climate model simulations of the Holocene, Environ. Res. Lett. 17, 085001 (2022). [51] A. Morr, Code and data accompanying Morr and Boers, PRX (2024), 10.5281/zenodo.11198606.
