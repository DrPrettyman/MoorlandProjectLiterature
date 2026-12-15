---
key: kwasniok2009pre
title: "Deriving dynamical models from paleoclimatic records: Application to glacial millennial-scale climate variability"
doi: 10.1103/physreve.80.066104
original_file: "kwasniok2009.pdf"
extracted_with: "marker-pdf, version 2.2.1 (--mode fast), 10s"
extracted: 2026-12-14
---
## Deriving dynamical models from paleoclimatic records: Application to glacial millennial-scale climate variability

Frank Kwasniok\*

School of Engineering, Mathematics and Physical Sciences, University of Exeter, North Park Road, Exeter EX4 4QF, United Kingdom

Gerrit Lohmann

Alfred Wegener Institute for Polar and Marine Research, Bussestraße 24, 27570 Bremerhaven, Germany (Received 26 November 2008; revised manuscript received 28 July 2009; published 3 December 2009)

A method for systematically deriving simple nonlinear dynamical models from ice-core data is proposed. It offers a tool to integrate models and theories with paleoclimatic data. The method is based on the unscented Kalman filter, a nonlinear extension of the conventional Kalman filter. Here, we adopt the abstract conceptual model of stochastically driven motion in a potential that allows for two distinctly different states. The parameters of the model—the shape of the potential and the noise level—are estimated from a North Greenland ice-core record. For the glacial period from 70 to 20 ky before present, a potential is derived that is asymmetric and almost degenerate. There is a deep well corresponding to a cold stadial state and a very shallow well corresponding to a warm interstadial state.

DOI: 10.1103/PhysRevE.80.066104

## I. INTRODUCTION

PACS number(s): 89.90.+n, 05.45.Tp, 92.70.Aa

The subject of past and future abrupt climate changes has been extensively discussed in recent years (e.g., [1]). In particular, one seeks to understand the abrupt climate transitions between cold stadials and warm interstadials during the last glacial period, the so-called Dansgaard-Oeschger (DO) events [2]. Their origin is still controversial; it is not at all obvious which part of the earth’s climate system is responsible for abrupt changes. Some attribute them to a temporary collapse and resumption of the Atlantic meridional overturning cell [3]. Other hypotheses refer to internal oscillations of the atmosphere-ocean-cryosphere system [4–7] or external forcing mechanisms [8,9].

Besides the work with relatively complex numerical models, it was tried to reduce the system to low-order, box, and conceptual models. Often, a bistable nonlinear system has been assumed in which shifts between the two distinctly different states are triggered randomly by stochastic forcing [10,11]. Stochastic resonance [3,12–14] may or may not play a role in such a model.

Here, we follow a complementary approach in deriving a dynamical model purely from the data. The method is based on unscented Kalman filtering, a nonlinear extension of conventional Kalman filtering. This technique allows to consistently estimate parameters in deterministic and stochastic nonlinear models. Such methodology has been applied successfully in engineering and robotics [15,16] as well as the nonlinear dynamics community [17,18] but has not yet been adopted in paleoclimatology. In the present study, we apply this method to determine parameters within the model setting of nonlinear stochastically driven motion in a potential. This model is quite abstract and does not refer to a particular physical mechanism. We focus on the methodology that could also be used for parameter estimation in more physically motivated low-order models.

## II. ICE-CORE DATA

The present study is based on the record of  $\delta ^ { 1 8 } \mathrm { O }$  as a proxy for northern hemisphere temperatures from the North Greenland Ice Core Project (NGRIP) ice core covering the last 120 ky (1 ky =1000 y) [19]. When looking at the whole record extending from the present to the last interglacial period, the data are heavily nonstationary with switches between interglacial, glacial, and present-day climate. In order to focus on the DO oscillations, we restrict our analysis to the last glacial period. We actually use the record for the time period from 70 to 20 ky before present (Fig. 1). It appears reasonable to assume that the data are stationary for that time span. The mean for that period is -42.13 permille; it is removed from the data set prior to the analysis as the dynamical model is formulated as an anomaly model. The sampling interval of the data is  $\delta t = 0 . 0 5$  ky resulting in 1001 data points used for the analysis.

<span id="page-0-1"></span>The ice-core data are subject to some uncertainties. The instrumental measurement error is very small compared to the variance of the data [19]. However, the interpretation of the ^15O values as temperatures is not one to one; other climatological aspects such as precipitation may also be reflected in the isotope record. Moreover, there might be inac-

time [ky before present]

FIG. 1.  $\delta ^ { 1 8 } \mathrm { O }$  record from the NGRIP ice core during the last glacial period.

<span id="page-0-0"></span>

\*f.kwasniok@exeter.ac.uk

<span id="page-1-0"></span>

|     | 0.3 |      |      |                           |      |      |
|-----|-----|------|------|---------------------------|------|------|
|     |     | 0.56 | 0.58 | 0.6 0.62                  | 0.64 | 0.66 |
| (a) |     |      |      | mean absolute error [perm |      |      |

(b) 0.5 mean absolute error [permille] 0.59

FIG. 2. (a) Distribution of mean absolute prediction error as estimated from 10 000 surrogate time series. Dashed vertical line gives the mean value of the distribution; the two dotted vertical lines indicate one standard deviation. Solid vertical line gives the prediction error in the ice-core time series. See text for explanation. (b) As (a), but for the one-step increment time series.

curacies in the age model due to uneven layers as deeper ice is more compressed.

## III. NONLINEARITY IN THE ICE-CORE DATA

In order to assess the level of nonlinearity and make a case for nonlinear modeling of the ice-core data, we first perform a test for nonlinearity using the method of surrogate time series. We actually employ a refined procedure [20] which tests against the null hypothesis of a nonlinearly rescaled Gaussian linear stochastic process rather than just a Gaussian linear stochastic process. The generated surrogate time series have both the same power spectrum and the same probability distribution as the original data. This technique yields a stronger test for genuine nonlinear structure (and not just non-Gaussianity) than earlier methods which suffer from higher rates of spurious detection of nonlinearity. As test statistic for measuring nonlinearity, we use the mean absolute one-step prediction error of a locally constant (analog) predictor. The predictor is built in time-delay space of dimension 3, comprising the current observation and the previous two observations; it is based on 50 nearest neighbors with respect to the Euclidian norm. Figure 2(a) shows the distribution of mean absolute prediction error estimated from 10 000 surrogate time series together with the prediction error in the ice-core data. There is very strong evidence for nonlinearity in the ice-core record. The prediction error in the ice-core data is smaller than in any of the surrogates; the

null hypothesis can be rejected at any significance level resolved with 10 000 realizations. However, the reduction in prediction error compared to the surrogates is relatively moderate (about 8% on the mean of the surrogate distribution). Thus, nonlinear structure and determinism are weak. The ice-core record has a strongly stochastic character; we expect a high dynamical noise level when modeling it.

The surrogate data test for nonlinearity is most reliable for stationary time series; the effect of nonstationarities on the properties of the test is hard to quantify. In order to reduce the mild nonstationarity present in the ice-core data, we apply the same nonlinearity test detailed above also to the onestep increment time series rather than the ice-core record itself. The results are given in Fig. 2(b). Again, nonlinearity can be detected at any significance level resolved with 10 000 surrogate time series. The nonlinearity in the increment time series is weaker than in the original record as one expects as the noise level in the increment time series is higher than in the time series itself.

## IV. DYNAMICAL MODEL

It has been argued that abrupt paleoclimatic changes might be related to a shift between two distinctly different states in a stochastically driven nonlinear system (e.g., [3,14]). Similar arguments have been made with regard to possible climate changes in the future. In the present study, we adopt the simple conceptual model of stochastically driven motion in a one-dimensional potential landscape. The dynamics are governed by the stochastic differential equation  $\dot { z } = - \frac { d U } { d z } + \sigma \gamma . \quad ( 1 )$ 

<span id="page-1-1"></span>The variable z refers to a mean northern hemisphere temperature and is here identified with the isotope record. The deterministic drift is given by a potential that is assumed to be of the form

<span id="page-1-2"></span> $U ( z ) = a _ 4 z ^ 4 + a _ 3 z ^ 3 + a _ 2 z ^ 2 + a _ 1 z ,$  (2) with free parameters  $\{ a _ { i j = 1 } ^ 4$  that are to be determined. This ansatz for the potential may be regarded as the simplest model that possibly allows for two distinct stable states separated by a potential barrier. The parameters are readily interpretable:  $a _ 4$  determines the width of the potential,  $a _ 2$  influences the height of the potential barrier (if any), whereas a\_3 and  $a _ 1$  control the degree of asymmetry in the location and depth of the two potential wells.  $\eta$  denotes a Gaussian white noise with zero mean and unit variance and  $\sigma$  is the standard deviation of the stochastic forcing.

## V. MODEL ESTIMATION FROM DATA

## A. Unscented Kalman filter

The unscented Kalman filter (UKF) is a nonlinear extension of the conventional Kalman filter [15]. It offers a flexible and powerful tool for recursive estimation of unobserved states and parameters in nonlinear systems from incomplete, indirect, and noisy observations. Unlike the widely used ex-

tended Kalman filter, the UKF keeps the full system dynamics rather than linearizing it, leading to a superior treatment of nonlinearities. The UKF truncates the filter probability density to a Gaussian in each iteration by only propagating first and second moments but neglecting higher-order moments. The method is applicable to deterministic as well as stochastic models [17]. Here, the UKF is only briefly described in the form it is actually used in the present context. Readers interested in theoretical and technical issues of the method in more detail are referred to the literature [15–18].

The UKF deals with estimation in nonlinear state space models. A state space model consists of two parts: a dynamical (or state) equation and an observation (or measurement) equation. The dynamical equation is

## y\_(\_tih)+ n\_i,

<span id="page-2-0"></span>where  $\textbf { z }$  is a state vector of dimension  $n _ s , \textbf { f }$  is a nonlinear function,  $\mathbf { \lambda }$  is a vector of parameters of dimension  $n _ { p } ,$  and  $\boldsymbol { \eta }$  is a Gaussian white noise with zero mean and covariance matrix Q. The observation equation is

y\_{t=gyz{i+\_t, \$ where  $\mathbf { y }$  is a vector of observations of dimension  $n _ o , \textbf { g }$  is a (generally) nonlinear observation function, and \epsilon is a Gaussian white observational noise with zero mean and covariance matrix R. The UKF addresses the problem of simultaneously estimating the unobserved states  ${_t}_m}^{2}$  and the parameters \lambda given only time series of the noisy observations  $\{ \mathbf { y } _ { t } \} _ { t = 0 } ^ { N }$  For this purpose, an augmented state vector x of dimension n  $= n _ s + n _ p$  is formed by merging the state vector  $\textbf { z }$  and the parameters \lambda; its dynamical evolution is described by an augmented function fu given by Eq. (3) augmented by a constant dynamics for the parameters

The UKF then takes a particularly simple form.

Let  $\hat{X__1j_1}$  be the estimate of the augmented state vector and  $\mathbf { P } _ { t - 1 | t - 1 } ^ { \mathrm { N } }$  its covariance matrix at time  $t - 1$  having processed all data up to time t –1. The filter density is represented by a small number of test points, so-called sigma points, that are propagated through the nonlinear dynamical equation. The sigma points have to be chosen carefully in order to ensure that they capture the first and second moments of the transformed density to some order of accuracy [16]. We employ 2n sigma points {x1} n each in augmented state space of dimension n, given as \hat{x\_t1j1  $+ \mathbf { v } ^ j , \mathbf { x } _ { t - 1 | t - 1 } - \mathbf { v } ^ j \} _ { j = 1 } ^ n$ . The vectors  $\{ \mathbf { v } ^ j \} _ { j = 1 } ^ n$  are the columns of A where A can be any matrix satisfying AA = Pinki. Here, we calculate A using the Cholesky decomposition of Pitti1 . The sigma points are propagated through the dynamical (3) equation and the observation function is applied

$$\mathbf { x } _ { i + 1 } ^ l = \mathbf { f } ^ l ( \mathbf { x } _ { i - 1 } ^ l ) , \quad \mathbf { x } ^ l _ { i - 1 } ^ l ) , \quad ( 9 )$$

1.

(10)

(4) The means of the transformed sigma points are

-()-(5) (2)--(2).

(5)

The dynamical noise has augmented covariance matrix

For the model considered here, the state is only one dimensional  $( n _ s \! = \! 1 )$  , the parameters are  $\mathbf { \lambda } = ( a _ 1 , a _ 2 , a _ 3 , a _ 4 ) ^ T$  ( $n _ p = 4$ ) and the dynamical equation is given by a discretization of Eq. (1) using the Euler scheme with step size h,

$$z _ t = f ( z _ { t - 1 } , a _ 1 , a _ 2 , a _ 3 , a _ 4 )$$

=  $z _ { t - 1 } - h ( 4 a _ { 4 } z _ { t - 1 } ^ { 3 }$  +  $3 a _ { 3 } z _ { t - 1 } ^ { 2 }$  +  $2 a _ 2 z _ { t - 1 } + a _ 1 )$  + 7. (7) The variance of the dynamical noise \$\eta\_i in the discretized system is Q =h\sigma^{2 . The dimension of augmented state space is  $n { = } 5$ . We have a single observational time series  $( n _ o \! = \! 1 )$  that is simply related to the state by the identity observation function

$$y _ t = z _ t + \epsilon _ t .$$

The covariances are

(8)

with  $\mathbf { q } ^ { a } \! = \! ( Q _ { 1 1 } ^ { a } , 0 , 0 , 0 , 0 ) ^ { T }$ . The augmented covariance matrix of the dynamical noise Q^{d is zero except for the element \$Q\_{1}^{} related to the state variable z which is given by  $Q _ { 1 1 } ^ { a } = Q$  =hơ^2 . When reaching a new data point y\_{i, the estimates of the state and the parameters as well as their uncertainties are corrected using the new observation according to the ordinary Kalman update equations

$$\hat { \mathbf { x } } _ { t | t } = \hat { \mathbf { x } } _ { t | t - 1 } + \mathbf { K } _ t ( y _ t - \hat { \mathbf { y } } _ t | _ { t = 1 } ) ,
\mathbf { P } _ { l i } ^ { \mathrm { e x } } = \mathbf { P } _ { l j = 1 } ^ { \mathrm { e x } } - \mathbf { K } _ t P _ { l j = 1 } ^ { \mathbf { y } } \mathbf { K } _ t ^ T ,$$

-

(16)

<span id="page-2-2"></span><span id="page-2-1"></span>where K, is the Kalman gain matrix given as

KP P - (18)

Since the dynamical model is specified here as a continuoustime equation rather than a discrete system, the step size h usually has to be taken much smaller than the sampling interval of the data &t. Hence, one has to propagate sigma points many times before reaching the next data point and updating according to Eqs. (16)–(18).

Note that the algorithm is deterministic even for a stochastic model. It propagates only probability densities and does not refer to individual noise realizations; for a particular observational time series  $\{ y _ { t } \} _ { t = 0 } ^ { N }$  and given initial guesses for the state and the parameters \hat{\_0i0}\$ as well as their uncertainties Pine, the outcome is determined.

Along with the estimates for the state and the parameters, the algorithm provides information on their uncertainties. Assuming Gaussian estimation errors, a symmetric 95%- confidence interval for a particular element of the augmented state vector  $x _ { i }$  is given as  $[ \hat { x } _ { i } - 1 . 9 6 \sqrt { P _ { i i } } ^ { \mathrm { w x } } , \hat { x } _ { i } + 1 . 9 6 \sqrt { P } _ { i i } ^ { \mathrm { w } } ]$ .

For vanishing observational noise (R=0), the state estimate degenerates to \hat{\_{t}=y\_{t, but parameter estimation is then still useful. For technical reasons, even with no observational noise, R is not set exactly to zero but to a very small number, say,  $R { = } \, 1 0 ^ { - 1 2 }$ . This prevents the matrix  $\mathbf { P } _ { t t } ^ { \mathrm { s x } }$  from becoming negative definite due to rounding errors when the algorithm proceeds which would cause the Cholesky decomposition to break down.

## B. Estimation of the noise level

Besides the parameters atin^{1}, one wishes to estimate the noise level  $\sigma$  directly from the data since it is as essential in determining the dynamical behavior of the system as the shape of the potential. Unfortunately, the noise levels (both the dynamical and the observational) cannot be systematically estimated within the UKF; it has to be given beforehand based on prior knowledge about the system and the observation process. This is a fundamental weakness of all types of Kalman filters. We propose an ad hoc solution to the problem that proves adequate at least for the specific model setting considered here. Assuming the observational noise level to be known, the dynamical noise level is determined by fitting some global statistical quantity that characterizes the long-term dynamics of the system. Stochastically driven motion in a bistable potential is characterized by a stationary probability density that is peaked around the minima of the potential. The sharpness of the probability density depends crucially on the noise level. Therefore, it appears reasonable that for an adequate model, the stationary probability density p\_{m}(z), or in the case of observational noise the observed probability density  $p _ { m } ' ( y )$  , should match the empirical density of the data. For this purpose, we run the UKF for different noise levels and monitor the deviation between the observed cumulative distribution function of the model  $\Phi _ { m } ^ { o }$  and that of the data  $\Phi _ { d }$  defined as the Kolmogorov-Smirnov distance

$$D = \max | \Phi _ m ^ o ( y ) - \Phi _ d ( y ) |$$

as a function of the noise level and search for a minimum. For the model considered here, it is known that

10

## time

<span id="page-3-0"></span>FIG. 3. Sample trajectory of stochastically driven motion in a symmetric double-well potential with observational noise.

 $p _ m ( z ) \sim \exp [ - 2 U ( z ) / \sigma ^ 2 ] ,$  (20)

<span id="page-3-1"></span>with a proper normalization constant [21]. The normalization and the cumulative distribution can be obtained by numerical integration. In the case of observational noise, the probability density of the observed variable y is given by the convolution integral

which is solved and the normalization and cumulative distribution are found numerically. The distribution function of the data is given empirically as  $\Phi _ d ( y ) \! = \! N _ y / ( N + 1 )$  , where  $N _ y$  is the number of data points less or equal y and N +1 is the size of the whole data set.

In general, for dynamical systems that are not so much characterized by the shape of their stationary density, other criteria rather than the measure D may be more appropriate to determine the noise level. Possible alternatives are moment-matching conditions (e.g., tuning the mean or the variance of some important quantity in the system) as well as fitting a characteristic time scale of the system given by the autocorrelation function at some meaningful lag, the decorrelation time, or a regime transition time.

## VI. DEMONSTRATION OF THE METHOD ON SIMULATED DATA

In order to assess and demonstrate the ability of the UKF to reliably identify parameters and noise strengths in the model setting considered here, we first apply it to simulated data. We assume a symmetric double-well potential given by  $U ( z ) \! = \! z ^ { 4 } \! - \! 2 z ^ { 2 }$  , that is,  $( a _ { 1 } , a _ { 2 } , a _ { 3 } , a _ { 4 } ) \! = \! ( 0 , \! - \! 2 , 0 , 1 )$  ; the noise level is  $\sigma = 1 . 5$ . The system is simulated for  $1 0 0 0$  time units using the Euler scheme with a step size of 10-3. The sampling interval is  $\delta t = 0 . 0 5$ ; 20001 data points are recorded (N=20000). Figure 3 shows a sample trajectory of the system consisting of 1001 data points spanning a time period of 50 system time units. The time series is contaminated with (19) observational noise of standard deviation 0.1. The Kramers mean waiting time for a transition from one stable state to the other [21] is about 2.7 which when interpreted as ky is about the same as in the ice-core data [11]. The symmetry of the potential is not fixed when applying the UKF algorithm;

all four parameters  $\{ a _ { i } \} _ { i = 1 } ^ { + }$  are treated as unknown and are to be estimated. The UKF is initialized with (a1,a2,a\_3,a\_4) =(2,2,2,2) which is quite far away from the true solution. The initial-state estimate is given by the initial observation: z\_0i0j}=y\_0. The initial uncertainties are set to 1 for all four parameters; the initial-state uncertainty is 0.01 in accordance with the observational noise level. The step size in the UKF is  $h \! = \! \delta t / 1 0 0 \! = \! 0 . 0 0 0 5 ;$  we set  $R \! = \! 0 . 0 1$ .

The UKF is run for different noise levels and the actual noise level is determined as described above. By matching the distribution functions of the model and the data sample, the noise level is correctly identified as  $\sigma { = } 1 . 5$  [Fig. 4(a)]. Without observational noise, the minimum of D at 1.5 is even sharper (not shown). Figures 4(b) and 4(c) give the estimated parameter values together with 95%-confidence intervals as the algorithm proceeds through the time series. The final values after 1000 time units (20001 data points) are  $a _ { 4 } { = } 1 . 0 1 \pm 0 . 0 6 , ~ a _ { 3 } { = } 0 . 0 3 \pm 0 . 0 6 , ~ a _ { 2 } { = } - 2 . 0 1 \pm 0 . 1 5 , ~ \mathrm { ~ a n d ~ } ~ a _ { 1 }$  =-0.05 ±0.17. Virtually the same parameter values with slightly larger uncertainities are already obtained after 500 time units (10001 data points). The estimates are very accurate; for all parameters, the true values lie well within the confidence intervals. The reconstructed potential is extremely close to the true one [Fig. 4(d)]. We conclude that the UKF together with the heuristic estimation of the noise level is capable of accurately estimating parameters for Brownian motion in a potential landscape even if the time series is corrupted by observational noise.

## VII. RESULTS FOR THE ICE-CORE DATA AND DISCUSSION

The ice-core record was processed in the same way as the simulated data. The initial guess for the potential was taken to be  $U ( z ) = z ^ { 4 } - 2 z ^ { 2 }$  , that is,  $( a _ { 1 } , a _ { 2 } , a _ { 3 } , a _ { 4 } ) = ( 0 , - 2 , 0 , 1 )$  with unit uncertainties. The initial estimate of the state z was taken as the first data point. The measurement error of the ice-core data is indicated to be as small as 0.07% [19]. This suggests a value of about R=0.001 for the variance of the observational error. Actually, when setting  $R { = } 1 0 ^ { - 1 2 }$  , the results are virtually indistinguishable from those obtained with R=0.001. Observational noise is negligible for the present ice-core data compared to the dynamical noise that is of order unity. We therefore adopt the value  $R { = } 1 0 ^ { - 1 2 }$  and the dynamical variable z can be identified with the observed variable y. The step size in the UKF algorithm was set to h = t/100=0.0005 ky. The data set spanning a period of 50 ky with 1001 observations turned out to be too short to obtain well-converged estimates for the parameters with small confidence intervals. Therefore, the data were processed 10 times in order to improve the estimates. Each new sweep was started with the final estimates for the parameters and uncertainties from the preceding sweep; however, the off-diagonal elements of P^t4 were set to zero [17].

For the ice-core data, the parameter estimation turns out to be ill-conditioned with respect to the parameter a\_1. The estimate for  $a _ { 1 }$  is still drifting and has large uncertainty after processing the data 10 times. This is due to the almost degenerate shape of the potential and the high dynamical noise

<span id="page-4-0"></span>

|       | 0.08 |     |     |              |       |     |      |
|-------|------|-----|-----|--------------|-------|-----|------|
|       | 0.06 |     |     |              |       |     |      |
|       | 0.04 |     |     |              |       |     |      |
|       | 0.02 |     |     |              |       |     |      |
| (a)   |      |     |     |              | 1.5 2 |     |      |
|       |      |     | -   |              |       |     |      |
|       |      | 200 |     | 400 600 time |       | 800 | 1000 |
| immen |      |     |     |              |       |     |      |
|       |      | 200 | 400 | 600 time     |       | 800 | 1000 |

(d)

FIG. 4. Simulated data. (a) Estimation of noise level: Kolmogorov-Smirnov distance between the probability distributions of the model and the data as a function of the noise level. (b) Estimates for  $a _ 4$  (solid) and  $a _ 3$  (dotted) together with  $9 5 \%$ - confidence intervals as a function of time. (c) Estimates for a\_2 (solid) and  $a _ 1$  (dotted) together with  $9 5 \%$ -confidence intervals as a function of time. (d) True (solid) and reconstructed (dashed) potentials.

level (see below). It does not occur with the simulated data above as the potential there has a distinct shape with two deep wells and the noise level is smaller. The problem is

<span id="page-5-1"></span>0.09 0.08 0.07 0.06 (a) 3.5 (d) 100 200 300 time [ky] 400 0

3.5 (e) 100 200 time [ky] 500

(c)

FIG. 5. Ice-core data. (a) Estimation of noise level: Kolmogorov-Smirnov distance between the probability distributions of the model and the data as a function of the noise level. (b) Standard deviation of z in the model as a function of the noise level (solid). Dotted horizontal line indicates the standard deviation of the data. (c) Autocorrelation at lag &t in the model as a function of the noise level (solid). Dotted horizontal line indicated the autocorrelation at lag  $\delta t$  in the data. (d) Estimates for  $a _ { 4 }$  (solid) and  $a _ { 3 }$  (dotted) together with  $9 5 \%$ -confidence intervals as a function of time. (e) Estimates for  $a _ { 2 }$  together with  $9 5 \%$  confidence intervals (solid) and  $a _ { 1 }$  (dotted) as a function of time. (f) Potential derived from the data (solid) together with probability densities of the model (dashed) and the data (dotted).

removed by imposing a moment-matching condition as a constraint on the parameters. It appears reasonable to require that the model has the same mean state as the ice-core data, that is,  $\langle z \rangle = \int _ { - \infty } ^ { + \infty } z p _ m ( z ) d z = 0$  , leading to the condition

## z exp-2(2) 2 = 0.

<span id="page-5-0"></span>It is straightforward to verify that for fixed parameters \$a\_{4, a\_3, and  $a _ { 2 }$  and noise level  $\sigma ,$  the mean state  $\langle z \rangle$  tends to  $+ \infty$  as  $a _ { 1 }$  goes to  $- \infty$  , tends to  $- \infty$  as  $a _ { 1 }$  goes to  $+ \infty$  , and has a monotonic dependence on  $a _ { 1 }$  in between. Thus Eq. (22) uniquely determines  $a _ { 1 }$  for given  $a _ { 4 } , a _ { 3 } , a _ { 2 } ,$  and  $\sigma .$  The integral in Eq. (22) is evaluated numerically; the root is then found by running 15 iterations of the bisection algorithm starting with the (conservative) interval [–10, 10] for a\_1. The UKF is modified

in that only  $a _ 4$ ,  $a _ 3$ , and  $a _ 2$  are parameters to be determined. We then have  $n _ p = 3$  and  $n = 4$ . a1 is treated as a constant in the UKF and updated according to Eq. (22) at each data point after the Kalman update using the current estimates for a\_4, a\_{3, and a\_2. Equation (22) is still valid in the case of observational noise with mean zero as such a noise does not (22) alter the mean state of the system ((y) =(z)).

The UKF was run for different levels of dynamical noise and the model probability distribution function monitored and compared to that of the data. Here, the measure D turns out to be inconclusive [Fig. 5(a)]. There is a minimum at 3.2 but the values of D on the whole interval between 3.2 and 4.2 are quite similar given that the probability distribution of the data is estimated from only 1001 data points. Therefore the estimate for the noise level is backed up by looking at other quantities. Figure 5(b) displays the standard deviation

ag [ky]

<span id="page-6-0"></span>FIG. 6. Sample autocorrelation function of the ice-core data (solid) and autocorrelation functions of the nonlinear potential model (dashed), an AR(1) model (dot-dashed), and an AR(3) model (dotted).

of z in the model as a function of the noise level. It increases almost linearly over the interval between 2.2 and 5.1 and there is a sharp match with the data at  $\sigma { = } 3 . 8 .$  In Fig. 5(c), the autocorrelation function at lag 1, that is, at  $\delta t { = } 0 . 0 5 ~ \mathrm { ~ k y ~ }$  as a function of the noise level is given. The estimates are calculated from an integration of the model for 5000 ky (100 000 data points); some sampling fluctuations are still visible. The autocorrelation decreases more or less linearly with the noise level; the autocorrelation of the data is matched at  $\sigma { = } \, 3 . 7 .$  Taking both standard deviation and autocorrelation into account, we adopt  $\sigma \! = \! 3 . 7 5$  as the dynamical noise level of the potential model. In Figs. 5(d) and 5(e), the estimates of the parameters are displayed as a function of time together with 95%-confidence intervals. There are inhomogeneities after about 10 ky of each sweep corresponding to the visible inhomogeneity in the ice-core record at about 60 ky before present (Fig. 1). After ten sweeps, wellconverged estimates for all parameters with reasonably small confidence intervals are obtained. Taking averages over the last sweep of 50 ky, the values of the parameters are a\_4  $= 0 . 1 6 \pm 0 . 0 1 , ~ ~ a _ { 3 } { = } - 0 . 3 7 \pm 0 . 0 3 , ~ ~ a _ { 2 } { = } - 0 . 7 9 \pm 0 . 1 2 , ~ \mathrm { a n d } ~ ~ a _ { 1 }$  =2.34. The potential is highly asymmetric and almost degenerate (that is, close to a bifurcation); there is a deep well corresponding to a cold stadial state and a very shallow well corresponding to a warm interstadial state [Fig. 5(f)]. The finding that the system is right at the bifurcation to multiple equilibria might help understand the large and abrupt millennial-scale climate fluctuations during the last glacial, associated with the DO oscillations and Heinrich/DO tandems [22]. The stationary probability density of the model and the probability density of the ice-core data are plotted together with the potential [Fig. 4(f)]. The probability density of the data is calculated using a standard Gaussian kernel estimator. Both probability densities are normalized to 25 in order to increase the readability of the plot. The model captures the two maxima in the probability density corresponding to the stadial and interstadial states with approximately the correct population; there is a slight shift in the amplitudes of the states themselves on the z axis. The mean and standard deviation of  $z$  in the model are  $\mu { = } 0$  and  $s { = } 1 . 8 3$  compared to  $\mu { = } 0$  and  $s \! = \! 1 . 8 4$  in the ice-core data.

<span id="page-6-1"></span>

e [ky before present] (b) 10 20 time [ky]

In Fig. 6, the autocorrelation function of the potential model is contrasted with the sample autocorrelation function

FIG. 7. (a)  $\delta ^ { 1 8 } \mathrm { O }$  record from the NGRIP ice core during the last glacial period with the mean value removed. (b) Sample trajectory of the model derived from the ice-core data.

of the ice-core data. Moreover, the autocorrelation functions of an AR(1) model and an AR(3) model (the linear model with the same number of parameters as the nonlinear model) are given for comparison. The potential model captures the initial decay of the autocorrelation very well but then decays too fast at larger lags. However, the memory at larger lags in the autocorrelation function of the ice-core data turns out to be more an artifact due to the nonstationarity of the data rather than genuine long-term memory due to a deterministic dynamical mechanism. This is revealed by looking at autocorrelation functions over parts of the time series where the data are more stationary (not shown). The memory at larger lags is then greatly reduced and the autocorrelation function is much closer to that of the potential model. The model is stationary by construction and can only model the stationary part of the autocorrelations. The nonlinear potential model outperforms the AR(1) model, albeit not dramatically, and its autocorrelation function is virtually indistinguishable from that of the AR(3) model. The nonlinear potential model captures the linear properties of the data as well as the linear model of the same complexity. On top of this, it models some nonlinear features such as the strongly non-Gaussian probability density whereas the probability density of an AR model is always Gaussian.

In Fig. 7, a sample trajectory of the model derived from the ice-core data is displayed. The stochastic equation was integrated using the Euler scheme with step size 10-3 and sampled with  $\delta t = 0 . 0 5$ . The ice-core time series is shown again, here with its mean value removed, to facilitate comparison. The trajectory bears clear similarity with the icecore record; transitions from the cold stadial state to the warm interstadial state and back are reproduced on the correct time scale. However, the model is not able to capture the

<span id="page-7-0"></span>

FIG. 8. Potential derived by least-squares fit from the probability density of the ice-core data (solid) together with probability densities of the model (dashed) and the data (dotted).

pronounced temporal asymmetry of DO events. DO events are systematically characterized by an abrupt warming followed by a slow cooling which is not the case in the model.

The ansatz of Eq. (2) can be generalized to U(z)  $= \sum _ { i = 1 } ^ { L } a _ { i } z ^ { i } , \ \text { w i t h } \ L$  being an even integer. For the data set considered here, it was found that using a sixth-order polynomial instead of a fourth-order polynomial only provides a slightly better capture of the stationary density but does not visibly improve the dynamical behavior of the model. A higher-order potential is useful if the data display more than two distinctly different states.

## VIII. ALTERNATIVE METHOD

Given that observational error is negligible in the present ice-core data, the one-to-one correspondence of the stationary density to the potential [Eq. (20)] suggests deriving the potential directly from the probability density of the data (cf., [10,24]). Equation (20) yields

where  $p _ d$  is the probability density of the data. A leastsquares fit of the ansatz of Eq. (2) to  $- \log p _ { d }$  provides the shape of the potential that is independent of the noise level up to a constant factor. The stationary density of the corresponding model and all its moments are independent of the noise level. The time scale of the system remains undetermined, suggesting a fit to the autocorrelation of the data to obtain the noise level. Actually, a weighted least-squares procedure was used, weighting each data point with the probability density of the data at that point. This guarantees the closest fit in regions where the data are. A standard leastsquares algorithm overweights the outside regions of the potential at the expense of the inner region around zero that is indeed most interesting. The noise level is determined by fitting the autocorrelation at lag  $\delta t$  to that of the data. Again, the autocorrelation decreases monotonically with increasing noise level (not shown). A match is obtained for  $\sigma \! = \! 3 . 7 5 ,$  just the same value adopted before. The potential for that noise level is shown in Fig. 8 together with the probability density of the corresponding model and the data, allowing a direct

comparison to the UKF result [Fig. 5(f)]. The coefficients of the potential are  $a _ 4 = 0 . 1 5$ ,  $a _ 3 = - 0 . 4 4$ ,  $a _ 2 = - 0 . 6 5$ , and  $a _ 1$  =2.89. The two potentials are fairly similar. The Kolmogorov-Smirnov distance between the probability distributions of the model and the data is here D =0.034, somewhat smaller than for the UKF model. The mean and standard deviation of  $z$  in the model are  $\mu { = } 0$  and  $s { = } 1 . 8 7$  , a slight overestimation of the variance of the system. The autocorrelation function is very close to that for the UKF model (not shown), the UKF model being slightly closer to the autocorrelation of the data. It was found that using a sixth-order polynomial for the potential instead of a fourthorder one does not provide a significant improvement of the model performance in any of the quantities mentioned above.

In the present model setting, the simple least-squares fitting method already yields similar results to the more elaborated UKF method. The system is already very much characterized by its stationary density alone. It should be noted, however, that the least-squares fit to the probability density is very limited whereas the UKF approach is much more general. Already with observational noise, the least-squares fit is no longer possible (cf., [23]). Moreover, most dynamical systems do not have a straight correspondence between the equation of motion and the stationary density such as Eq. (20) at all. They are not uniquely identifiable from only the stationary density.

## IX. CONCLUSIONS AND OUTLOOK

We have presented and verified a methodology for deriving dynamical models from paleoclimatic time series. As an example, we have obtained a stochastically driven nonlinear potential model from NGRIP ice-core data. It is able to capture some basic statistical properties of the data. Admittedly, the model does not provide a physical mechanism and thus conclusions about the underlying dynamics are somewhat limited. Our analysis reveals that the system switches randomly between two different states and that the climate state may linger for a longer time around the locally extreme points of the potential. On the other hand, the abstract character of our model might be regarded as an advantage in that it is based purely on data. The question of the underlying dynamics is related to the stability of the stadial and interstadial states. The present method may be used to perform a bifurcation analysis of a paleoclimatic time series by tracing changes in the shape of the potential, the number of states, and their stability over time (cf., [24]).

The model derived here could be used as a null hypothesis for DO-like oscillations against which other models should be tested. This constitutes a stronger test than the common null hypotheses of white or red noise [25].

A possible extension of the present work lies in adding a deterministic periodic forcing to Eq. (1), that is, a periodic variation of the parameter a\_{1 in the potential in order to investigate the importance of stochastic resonance (cf., [11]). Another interesting point would be the inclusion of multiplicative (that is, state-dependent) noise and its influence on the performance of the model. There has indeed been evidence that the statistical properties of the data are different in the

stadial and the interstadial states [25,26]. Other extensions refer to colored or heavy-tailed noises.

<span id="page-8-9"></span><span id="page-8-8"></span><span id="page-8-7"></span><span id="page-8-6"></span><span id="page-8-5"></span><span id="page-8-4"></span><span id="page-8-3"></span><span id="page-8-2"></span><span id="page-8-1"></span><span id="page-8-0"></span>The methodology employed in the present paper is fairly general and applicable to a variety of different deterministic and stochastic low-order models. It has also been used to derive a nonlinear stochastically driven oscillator model from the ice-core data [23]. It could serve as a tool to compare the different conceptual models that have been proposed to explain the dynamics of DO events and to clarify to what extent they are quantitatively in accordance with paleoclimatic data records.

## ACKNOWLEDGMENTS

<span id="page-8-22"></span><span id="page-8-21"></span><span id="page-8-20"></span><span id="page-8-19"></span><span id="page-8-18"></span><span id="page-8-17"></span><span id="page-8-16"></span><span id="page-8-15"></span><span id="page-8-14"></span><span id="page-8-13"></span><span id="page-8-12"></span><span id="page-8-11"></span><span id="page-8-10"></span>The authors would like to thank H. U. Voss for clarifying discussions on the methodology of unscented Kalman filtering. Thanks go to the NGRIP community for making the data available to us. This work was partly funded by the Bundesministerium für Bildung und Forschung through DE- KLIM and MARCOPOLI and by the Deutsche Forschungsgemeinschaft through DFG Research Centre Ocean Margins at the University of Bremen.

[1] R. B. Alley et al., Science 299, 2005 (2003). [2] W. Dansgaard et al., Nature (London) 364, 218 (1993). [3] A. Ganopolski and S. Rahmstorf, Phys. Rev. Lett. 88, 038501 (2002). [4] M. Winton, in Ice in the Climate System, edited by W. R. Peltier (Springer, Berlin, 1993), pp. 417–432. [5] K. Sakai and W. R. Peltier, J. Clim. 10, 949 (1997). [6] M. Schulz, A. Paul, and A. Timmermann, Geophys. Res. Lett. 29, 2193 (2002). [7] A. Timmermann, H. Gildor, M. Schulz, and E. Tziperman, J. Clim. 16, 2569 (2003). [8] A. Ganopolski and S. Rahmstorf, Nature (London) 409, 153 (2001). [9]H. Braun, M. Christl, S. Rahmstorf, A. Ganopolski, A. Mangini, C. Kubatzki, K. Roth, and B. Kromer, Nature (London) 438, 208 (2005). [10] P. D. Ditlevsen, Geophys. Res. Lett. 26, 1441 (1999). [11] P. D. Ditlevsen, M. S. Kristensen, and K. K. Andersen, J. Clim. 18, 2594 (2005). [12] R. Benzi, G. Parisi, A. Sutera, and A. Vulpiani, Tellus 34, 10 (1982). [13] L. Gammaitoni, P. Hänggi, P. Jung, and F. Marchesoni, Rev. Mod. Phys. 70, 223 (1998). [14] R. B. Alley, S. Anandakrishnan, and P. Jung, Paleoceanography 16, 190 (2001). [15] S. Julier, J. Uhlmann, and H. F. Durrant-Whyte, IEEE Trans. Autom. Control 45, 477 (2000). [16] S. J. Julier and J. K. Uhlmann, Proc. IEEE 92, 401 (2004). [17] A. Sitz, U. Schwarz, J. Kurths, and H. U. Voss, Phys. Rev. E 66, 016210 (2002). [18] H. U. Voss, J. Timmer, and J. Kurths, Int. J. Bifurcation Chaos Appl. Sci. Eng. 14, 1905 (2004). [19] K. K. Andersen et al., Nature (London) 431, 147 (2004). [20] T. Schreiber and A. Schmitz, Phys. Rev. Lett. 77, 635 (1996). [21] C. W. Gardiner, Handbook of Stochastic Methods (Springer, New York, 2004). [22] G. Bond, W. Broecker, S. Johnson, J. McManus, L. Labeyrie,  
J. Jouzel, and G. Bonani, Nature (London) 365, 143 (1993). [23] F. Kwasniok and G. Lohmann (unpublished). [24] V. Livina, F. Kwasniok, and T. Lenton (unpublished). [25] M. Schulz, A. Paul, and A. Timmermann, Quat. Sci. Rev. 23, 2219 (2004). [26] P. D. Ditlevsen, S. Ditlevsen, and K. K. Andersen, Ann. Glaciol. 35, 457 (2002).
