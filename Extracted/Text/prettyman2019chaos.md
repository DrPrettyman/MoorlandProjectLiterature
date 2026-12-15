---
key: prettyman2019chaos
title: "Generalized early warning signals in multivariate and gridded data with an application to tropical cyclones"
doi: 10.1063/1.5093495
original_file: "prettyman19.pdf"
extracted_with: "marker-pdf, version 2.2.1 (--mode fast), 9s"
extracted: 2026-12-14
---
## Generalized early warning signals in multivariate and gridded data with an application to tropical cyclones

Cite as: Chaos 29, 073105 (2019); doi: 10.1063/1.5093495

Submitted: 21 February 2019 · Accepted: 20 June 2019 · Published Online: 11 July 2019

(g)

iew Online Export Citation • CrossMark

J. Prettyman,1,a) T. Kuna,1 and V. Livina2,b)

## AFFILIATIONS

1University of Reading, Whiteknights, Reading RG6 6AX, United Kingdom 2National Physical Laboratory, Hampton Road, Teddington TW11 0LW, United Kingdom a)Also at: National Physical Laboratory, Teddington TW11 0LW, United Kingdom b)Author to whom correspondence should be addressed: v.livina@npl.co.uk

## ABSTRACT

Tipping events in dynamical systems have been studied across many applications, often by measuring changes in variance or autocorrelation in a one-dimensional time series. In this paper, methods for detecting early warning signals of tipping events in multidimensional systems are reviewed and expanded. An analytical justi!cation of the use of dimension-reduction by empirical orthogonal functions, in the context of early warning signals, is provided and the one-dimensional techniques are also extended to spatially separated time series over a 2D !eld. The challenge of predicting an approaching tropical cyclone by a tipping-point analysis of the sea-level pressure series is used as the primary example, and an analytical model of a moving cyclone is also developed in order to test predictions. We show that the one-dimensional power spectrum indicator may be used following dimension-reduction or over a 2D !eld. We also show the validity of our moving cyclone model with respect to tipping-point indicators.

Published under license by AIP Publishing. https://doi.org/10.1063/1.5093495

Many dynamical systems experience sudden shifts in behavior, often referred to as tipping points or critical transitions. A volume of work is dedicated to detecting and predicting these critical transitions, often making use of generic early warning signal (EWS) indicators based on autocorrelation1,2 and increasing variance.3,4 Similar indicators based on other scaling properties of the time series, namely, detrended !uctuation analysis (DFA)5,6 and power spectrum scaling,7 have also been used. Other methods have estimated parameters to "t a model to the data, both for detecting critical transitions8–10 and for predicting future transitions dynamics.11,12

## I. INTRODUCTION

Early warning signal techniques generally are applied only to univariate data, often one-dimensional time series from a single data source or model output. In an e"ort to study multidimensional geophysical variables, we here consider cases where we have more than

one time series, either because there is more than one measured variable or because a variable is measured at several locations or both of these simultaneously. In the !rst case, it may su#ce to attempt an EWS detection on each time series individually, but one can envision a scenario where it is not possible to detect an EWS in X(t) nor Y(t) but, considered together in some way, an EWS is visible. It may, therefore, be worthwhile to investigate the possibility of a two (or more) dimensional analog to existing one-dimensional techniques. In the case of gridded data, it is common to use Empirical Orthogonal Functions (EOF), also known as Principal Component Analysis (PCA), to reduce the dimensionality,13,14 and this technique has also been more speci!cally applied to EWS methods.1,12,15

There has been a large amount of work involving the use of multiple data sources spread over a geographic area, such as complex network analysis in climate,16–18 which has been applied to the El Niño. In Refs. 19 and 20, the cross-covariance is calculated between points on a grid inside a region of interest (in this case, the El Niño basin) and points outside, in contrast with the EOF method which considers the covariance of all available points. Principal interaction

and oscillation patterns (PIPs and POPs) can be considered as extensions of the EOF method and provide additional techniques for the dimension reduction of complex systems.21

In Sec. II, we review previous one-dimensional EWS research, and, then, we review and analyze methods which may be used to calculate an EWS with an input of two variables, namely, the use of EOFs for dimension-reduction (in Sec. III) and the methods presented in Ref. 22 (in Sec. IV). In Sec. V, we use the example of the approaching tropical cyclone as a test case for these methods. In Sec. VI, we present a method to visualize early warning signals in a dynamical system over a 2D !eld and apply this method to time series of variables measured at geographically separated locations in the vicinity of an approaching tropical cyclone. In Sec. VII, we present a novel stochastic model of a moving cyclone in order to test the method.

## II. EARLY WARNING SIGNALS IN TROPICAL CYCLONE

## DATA

A number of techniques are available to detect an early warning signal (EWS) in a dynamical system given time series data as input.4,6,10 Many such techniques detect changes in an indicator (variance, autocorrelation, or scaling properties) over time by calculating the value of the indicator in a sliding window of N points, where N is typically in the order of 10%–50% of the length of the series.

In Ref. 7, three tipping-point indicators are compared: lag-1 autocorrelation (ACF1), the detrended \$uctuation analysis (DFA) exponent, and a novel indicator (PS) based on the scaling exponent of the power spectrum. The ACF1 indicator is obtained by calculating the lag-1 autocorrelation function (ACR) of a time series in a sliding window, the length of which may be determined by a sensitivity

analysis (see the supplementary material). The DFA and PS indicators are obtained similarly but rather than the lag-1 ACR, either the DFA exponent5 or power spectrum scaling exponent  $\beta$  is calculated. To obtain  $\beta$ , the slope of the power spectrum  $S ( f )$  of the data is estimated and plotted on logarithmic axes,23 we then have the scaling relationship

$$S ( f ) \sim f ^ { - \beta } ,$$

(1)

where f is the frequency and S is the spectral power. In this study, we have calculated the power spectrum scaling exponent using the standard periodogram, obtained from the absolute value of the fast Fourier transform.

These tipping-point indicators are used to investigate early warning signals in the sea-level pressure time series measured at a !xed point during the approach of a tropical cyclone. In this paper, we study the same 14 tropical cyclones, but extend the scope to a second variable, wind speed. The weather station data are obtained from the HadISD 2017 raw data set24–28 with no further !ltering, and no detrending, applied. The stations are chosen close to the coast, within a radius of 10 km of the cyclone’s landfall. We use both the sea-level pressure and wind speed data for the purpose of investigating early warning signals in a two-variable system. In Fig. 1, the time series of both variables are shown (centered on the time of minimum pressure for each cyclone) along with the ACF1 and PS indicators calculated in a window of 100 points (100 h). We note that the ACF1 indicator provides no early warning signal when applied to the sea-level pressure series, nor a convincing one when applied to the wind speed series. The PS indicator does increase prior to time zero in both cases, and the e"ect is more marked in the sea-level pressure case. Since the two variables give distinct indicator series, it is reasonable to study

FIG. 1. The sea-level pressure (SLP) and wind speed (WS) time series for all 14 cyclones are shown (top row) with all series centered so that the point of minimum pressure occurs at zero. The mean ACF1 indicator is shown for both variables (middle row). The mean PS indicator is shown for both variables (bottom row). We note that the ACF1 indicator for the SLP variable does not appear to rise before time zero, and all other indicators rise to some extent.

50 Time (hours) 100 -50 Time (hours)

both, since one may provide information that the other does not. In Secs. V–VII, we provide detailed analysis of this system.

## III. EMPIRICAL ORTHOGONAL FUNCTIONS

The method of Empirical Orthogonal Functions (EOF) is widely used in geosciences for the purpose of reducing dimensionality.29,30 This method has been used1 to reduce the dimensionality of a data set prior to identifying an early warning signal by calculating the ACF1 indicator in the now one-dimensional time series.

The EOF method projects a multidimensional system onto a new basis chosen such that the variance of the new !rst variable is maximized, and the variance of the second variable is maximal given the choice of the !rst basis vector, etc. Here, we consider only the projection onto the !rst basis vector, known as the !rst loading vector. This maximum-variance, one-dimensional time series typically captures the interesting features of the system, such as large changes in one of the variables. It is not clear, however, that this will capture dynamical features important to the calculation of early warning signals, such as changes over time in variance, autocorrelation, or spectral properties. While the EOF method projects a system onto the component with largest variance, what is useful in the study of EWSs is the size of the increment in variance, autocorrelation, etc., not the size of the variance itself. It is not obvious that the component exhibiting the largest variance increment will be similar to the component with the largest variance. It is certainly not obvious when considering other indicators such as autocorrelation.

To test the hypothesis that the !rst EOF score will capture properties important to the calculation of early warning signals, we study the general linear dynamical system [xn] described by

(2) where  $\eta _ { n }$  are column vectors with each element independent and from a standard normal distribution. We control the system with the condition that B is contracting, i.e., that all eigenvalues are less than one, in this case the system has zero mean in the long-term. If we instead say that B is such that, as n increases, the !rst eigenvalue  $\lambda _ 1$  increases, then we have a system with a bifurcation when  $\lambda _ 1 = 1$ . Clearly, if there is any early warning signal of this bifurcation, it will be most apparent in the one-dimensional basis consisting of the !rst eigenvector of B, since this is where the change in λ1, which governs the bifurcation, will be observed. The early warning signal will not be observed in any basis orthogonal to this one. We, therefore, expect that if EOF is a useful method to reduce dimensionality prior to detecting an early warning signal, it will project the series [xn] onto a !rst loading vector which does not di"er signi!cantly from the !rst eigenvector of B.

$$\mathbf { x } _ { n + 1 } = B \mathbf { x } _ { n } + S \eta _ { n } ,
C = \mathbb { E } \left [ ( \mathbf { x } _ n - \mathbb { E } ( \mathbf { x } _ n ) ) ( \mathbf { x } _ n - \mathbb { E } ( \mathbf { x } _ n ) ) ^ \top \right ] ,$$

We calculate the !rst loading vector according to the EOF method, for the general system given in (2), by !rst !nding the covariance matrix given by

(3) where we use the empirical mean to estimate the expected value in each case. We also consider the long-term limit of the system, that is, we consider  $\mathbf { x } _ { n }$  for  $N _ { 0 } \leq n \leq N$  rather than  $0 \leq n \leq N ,$  where  $N _ { 0 }$  is chosen to be sufficiently large that  $B ^ { N _ { 0 } }$  is negligible. In order to evaluate the matrix C, we must rewrite (2) as an explicit expression

for  $\mathbf { x } _ n$  in terms of  $\mathbf { x } _ 0$ 

xk = Bk x0 +   j=0 %∞ Bj Sηk−j −%∞ j=k Bj Sηk−j    $= B ^ 2 x _ 0 + \left [ \sum _ { i = 1 } ^ \infty B S \eta _ { i - j } - \sum _ { i = 1 } ^ { \infty } B ^ { i + k } S \eta _ { - j } \right ]$ 

We !nd that the mean of x is zero and (3) is reduced to  $= \sum _ { j = 0 } ^ { \infty } B S \eta _ { k , j } - B ^ 2 \left ( \sum _ { j = 0 } ^ { \infty } B S \eta _ { j , j } - x _ 0 \right ) .$  - (4)

C = 1 N − N0 N %N ! xnx# n " . (5)

Here, we use the fact that  $\mathbb { E } ( ( \eta _ { n - j } ) ( \eta _ { n - r } ) ^ \top )$  is the identity matrix where r = s and the zero matrix otherwise. We then !nd that E(C) = %∞ Bj SS#(B#) j . (6)

We now restrict our analysis to the two-dimensional case and we also only consider the case where B is diagonal, which is equivalent to requiring that B is diagonalizable. Since we are interested in the system approaching the bifurcation when the !rst eigenvalue of B is equal to one, we make the choice that  $b _ { 1 1 } \approx 1$  (from below), where  $b _ { i j }$  and  $s _ { i j }$  are the elements of  $B$  and S. It is then possible to calculate the eigenvectors of E(C), which we can write in the closed form s 2 12 + s 2 11 1 − b2 11 E(C) =  s12s22 + s11s21 1 − b11b22 s12s22 + s11s21  1 − b22 11b s 2 s 2 22 + 21 − b2 22 Here, we have a symmetric matrix (7)

|                        | . pq qr / , | (8) |
|------------------------|-------------|-----|
| whose eigenvectors are |             |     |

0 p − r ± 1 (p − r) 2 + 4q2 2 , 2q (9)

where the positive square root corresponds to the largest eigenvalue. We substitute the values in the matrix E(C) [Eq. (7)] and expand the square root and reciprocals in leading order terms of  $( 1 - b _ { 1 1 } )$  up to the first order, since we have said  $b _ { 1 1 } \approx 1$  and hence  $1 - b _ { 1 1 }$  is very small. The principal eigenvector thus becomes

3s 2 12 + s 2 11 s 2 22 + s 2 21 , s12s22 + s11s21 4 , 1 − b2 11 − 1 − b2 22 (10) which we would expect to be equivalent to (1, 0) #, given that 1/(1 − b2 11) is very large. If S is diagonal, then this is always the case; otherwise, it may be the case that this will be closer to the direction of  $( 0 , 1 ) ^ \top$  (corresponding to  $b _ { 2 2 }$ ), but this is only if  $s _ { 1 1 } , s _ { 1 2 }$  are very

small and  $s _ { 2 1 } , s _ { 2 2 }$  are very large, that is, if the leading eigenvector of the matrix SS# is close to orthogonal to the leading eigenvector of B. In this case, it is clear that the largest variance will be on the second component time series rather than the !rst-component time series, it is simply a case of a very large noise obscuring the signal (in this case, the “signal” is the impending tipping point as  $b _ { 1 1 }$  approaches 1).

As a consequence of this working, we !nd that the eigenvalues of E(C) become less distinct as the nondiagonal elements of S become smaller. That is, when there is less correlation in the noise terms, it becomes more di#cult to determine which is the principal eigenvalue and, therefore, which eigenvector to use as the !rst loading vector.

## IV. EARLY WARNING SIGNAL OF BIFURCATION IN 2D

## TIME SERIES

In Ref. 22, a method is introduced to anticipate bifurcations in dynamical systems with more than one variable. The method is intentioned as a higher-dimensional analog of the one-dimensional ACF1 indicator. Indeed, we note the similarities between the equation used to calculate the lag-1 autocorrelation coe#cient a, a = 5 t 5 (xt+1xt) − x (x2 ) − x2 , and the equation used in Ref. 22, (11)

A = 5 5 t (xt+1x# (xx# t ) − x2 ) − x2 .

To illustrate the application of the method, we consider the following example. The system described by (13) experiences a Hopf bifurcation at  $\mu = 0$  if  $\mu$  is made to vary with time to approach zero from below  $\dot { r } = \mu r - r ^ 3 ,$  -  $\dot { \theta } = 1 + r ^ 2 .$  (13)

The system has stable solution at  $r = 0$  for  $\mu < 0$ , which becomes unstable when  $\mu \geq 0$ . We may investigate the nature of the bifurcation by studying the eigenvalues of the Jacobian of the system equations. In Cartesian rather than polar coordinates, we have

$$J ( x , y ) = \left ( \frac { \mu - ( x + y ) ^ 2 - 2 x ^ 2 } { 1 + ( x - y ) ^ 2 + 2 x ^ 2 } \quad \frac { 1 - ( x + y ) ^ 2 - 2 y ^ 2 } { \mu - ( x - y ) ^ 2 - 2 y ^ 2 } \right ) . \quad ( 1 4 )$$

At the stable point  $r = 0$  [i.e.,  $( x , y ) = ( 0 , 0 )$ ], this has complexconjugate eigenvalues  $\lambda = \mu \pm i .$  The system, therefore, experiences a Hopf bifurcation as  $\mu$  approaches zero from below, characterized by the Jacobian eigenvalues moving from the negative-real to the positive-real half of the complex plane.

In Ref. 22, a method is described to approximate these Jacobian eigenvalues from the time series in x and y. The matrix A [Eq. (12)] is used to linearize the system as

$$\mathbf { x } _ { t } = A \mathbf { x } _ { t - 1 } + \mathbf { c } + \varepsilon _ { t } ,$$

is used to recover the Jacobian eigenvalues  $\lambda _ k$  from the eigenvalues  $a _ k = | a _ k | \exp ( i \varphi )$  of A, with the relations

| k 't 1 k, | (17) |
|-----------|------|
|-----------|------|

The eigenvalues  $\lambda _ k$  are then, themselves, tipping-point indicators.

By doing this in a sliding window of appropriate length, one may note the change in the real part of the eigenvalues and anticipate the bifurcation. Here, we consider another example of a Hopf bifurcation, allowing us to apply this method in a novel system, the Van der Pol oscillator

 $\ddot { x } - \mu ( x - x ^ 2 ) \dot { x } + x = \eta ,$  (18)

where the stochastic forcing term η is white noise with standard deviation 0.01. We may also write (18) as a coupled system of !rst order ODEs

x˙ = µ 3 x − 1 3 x3 4 + y,  $\dot { y } = - x + \eta .$ 

(19)

The zero-noise system has a stable equilibrium point (x˙ = y˙  $= 0$  at  $( x , y ) = ( 0 , 0 )$  for  $\mu < 0$  , which becomes the center of a stable limit cycle for  $\mu > 0$ . The Jacobian of this system is given in (12) (20). Evaluating the Jacobian matrix J at the stable point (0, 0), we find two complex-conjugate eigenvalues  $\lambda = \frac { 1 } { 2 } ( \mu \pm \sqrt { \mu ^ 2 - 4 } )$ . We, therefore, expect that the real part of both of the eigenvalues, equal to  $\mu / 2 ,$  will approach zero as  $\mu \rightarrow 0 ,$  i.e., as the system approaches the bifurcation.

$$J ( x , y ) = \left ( \frac { \mu ( 1 - x ^ 2 ) } { - 1 } \right ) \quad \frac { 1 } { 0 } .$$

We integrate the system in (19) using a time dependent  $\mu ( t ) = - 0 . 3 5 + 0 . 0 0 1 t ,$  from  $t = 0$  to  $t = 4 0 0 .$  Using the method in Ref. 22, we estimate the !rst eigenvalue of the Jacobian in a sliding window of 100 points. The mean (with error bars of one standard deviation) of 40 such experiments is shown in Fig. 2. We note that the real part of the eigenvalue increases as expected and provides an early warning signal of the impending Hopf bifurcation.

## V. COMPARISON OF METHODS APPLIED TO TROPICAL

## CYCLONE DATA

We now apply the methods reviewed in Secs. II–IV to observed geophysical data, namely, the sea-level pressure (SLP) and wind speed (WS) data from weather stations at the landfall locations of 14 tropical cyclones, as previously used in Ref. 7. The physical dynamical system of the atmospheric conditions during the approach of a tropical cyclone exhibits a tipping point, an abrupt qualitative change in the dynamical system, 4,35 as the cyclone passes by and the SLP dramatically decreases. This tipping has not been modeled as a bifurcation in (15) a dynamical system as has species extinction36 and is potentially not a bifurcational or noise-induced tipping point,6,37which are often commonly the targets of early warning signals research.2,4 However, the principles of tipping point analysis, such as critical slowing down, are

$$A = \mathbf { I } + J ( \mathbf { x } _ { \star } ) \Delta t \approx \exp ( J ( \mathbf { x } _ { \star } ) \Delta t )$$

(16) su#ciently general4,35 that techniques based on these principles have

 $A = \mathbf { I } + J ( \mathbf { x } _ { \star } ) \Delta t .$  The first order approximation

where  $\mathbf { c }$  is a constant vector and  $\varepsilon _ { t }$  is a white noise term, in which

0.004 0.002

## MA

-0.25 -0.2 -0.15 -0.1 -0.05 0

FIG. 2. The Van der Pol system described in (18). (a) The mean of 40 separate trials is shown with error bars of one standard deviation. (b) and (c) The mean of the first Jacobian eigenvalues is also shown plotted against µ, with error bars of one standard deviation. A Hopf bifurcation occurs at  $\mu = 0$ .

been applied to a wide variety of physical systems2,38 without prior knowledge of the tipping present in the system as bifurcational, noiseinduced, or merely transitional.9,37 The example of the approaching tropical cyclone is used here as a test of tipping-point techniques in a novel physical system, the choice of which is supported by the observation that the abrupt decrease in SLP (see Fig. 1) constitutes a tipping point in the general sense,35,39 and previous results7 showing moderate success with the use of the PS indicator applied to the one-dimensional SLP time series. By inspection, the tipping appears to be transitional9 rather than bifurcational because of the smooth approach of the cyclone, which causes a steady decrease in SLP over a (relatively short) period of a few hours.

For each tropical cyclone, we apply EOF to the two times series (SLP and WS) in order to reduce the dimension to one. The time series in both variables are !rst mean-centered, as per the EOF method and also normalized in order to nondimensionalize. A preliminary sensitivity analysis was performed in order to ascertain a general optimal weighting scheme for the variables in the EOF procedure, but, with these data, it was not possible to determine an optimal scheme. The two variables are, therefore, weighted equally after normalization. We are then able to apply the one-dimensional EWS techniques, the ACF1 and PS indicators7 (see Fig. 1), and then take the mean over all cyclones. The result is shown in Fig. 3: we notice that the rise in the ACF1 indicator (top panel, Fig. 3) is more

time before event (hours)

FIG. 3. EWS analysis of the first EOF score of tropical cyclone data using scaling indicators. The mean ACF1 indicator (top) and PS indicator (bottom) of the first EOF scores calculated from the wind speed and sea-level pressure.

noticeable than when using only the SLP (middle-left panel, Fig. 1), but is not so noticeable as when using only the wind speed (middleright panel, Fig. 1). The combination of the two variables using EOF has given an indicator series which appears to be somewhere between the two separate indicator series, although it is not equivalent to simply taking the mean of the two and does give more weight to the more visible indicator. The PS indicator series (bottom panel, Fig. 3) is more similar to the PS indicator series using only SLP (bottom-left panel, Fig. 1). We quantify the gradient of the indicator by evaluating the Mann-Kendall coe#cient of the mean indicator series in the 30-h window before time zero, using the equation

$$\sum \sum \operatorname { s i g n } ( X _ j - X _ j ) , \quad ( 2 1 )$$

where X is the time series of the indicator. The result is summarized in Table I.

The method of approximating Jacobian eigenvalues has previously been applied to dynamical systems where the governing equations and the type of bifurcation are known,22 and so we know in TABLE I. Comparison of the gradient of the indicator of the time series data in a 30-h window before the tropical cyclone event. We compare sea-level pressure and wind speed data alone (as presented in Fig. 1) to the first EOF score of the two series (Fig. 3). In the case of each indicator (ACF1 and PS), the indicator applied to the first EOF score has a gradient somewhere between the two considered alone.

|                    | Indicator |      |
|--------------------|-----------|------|
| Data               | ACF1      | PS   |
| Sea-level pressure | −0.2      | 0.79 |
| Wind speed         | 0.91      | 0.70 |
| EOF                | 0.45      | 0.72 |

FIG. 4. EWS analysis of tropical cyclone data using the method described in

Ref. 22. The real part of the first and second Jacobian eigenvalues (λ1 and λ2). We note that the real part of the first eigenvalue appears to increase, although not significantly, prior to the event.

advance what type of signal we should expect, such as with our Van der Pol example (Fig. 2). However, we have noted that the method was intentioned as a two-dimensional analogue to the lag-1 autocorrelation which is applicable in a wide variety of dynamical systems exhibiting tipping points2,9,37,38 due to the generality of the critical slowing down phenomenon.4,35 It is reasonable, therefore, to test this technique on our SLP/WS system in which the ACF1 indicator increases prior to the tropical cyclone event. Figure 4 shows the result of applying this method to the SLP and WS variables simultaneously. As with the EOF method, the time series in both variables are meancentered and normalized in the implementation of this method. The real parts of the !rst and second Jacobian eigenvalues are shown (top and bottom panels, respectively). We note that the real part of the !rst eigenvalue increases prior to the event, similar to the ACF1 and PS indicators in Fig. 3.

## VI. ANALYSIS OF MULTIPLE TIME SERIES

Here, we make an attempt to use the one-dimensional EWS indicators7 applied to multiple time series data distributed over a geographical area. By using more data, we expect to improve the performance of the EWS techniques. We also investigate the spatial variation in the indicator series, potentially with a view toward detecting a spatial pattern which may provide a warning of the arrival of the tropical cyclone. We investigate eight di"erent cyclones which have made landfall on the Caribbean or Florida coastlines of the United States, and these are given in Table II. Hurricane Andrew appears twice (labeled Andrew 1 and Andrew 2) because it made landfall twice: over Florida and then, two days later, over Louisiana. We, therefore, have a total of nine hurricanes. Again, we use the HadISD 2017 data set24–28 and take data from stations within 200 km of the landfall. Only hurricanes making landfall over the United States mainland were selected because there is usually a relatively

TABLE II. The dates and locations of each of the nine hurricanes considered. The entry point coordinates column gives the points at which each hurricane entered the region we are considering in each case (defined by a minimal rectangle containing all of the weather stations used). Hurricane Andrew appears twice (labeled Andrew 1 and Andrew 2) because it made landfall twice: over Florida and then, two days later, over Louisiana.

|         | Name     | Date              | Region    | Entry point     |
|---------|----------|-------------------|-----------|-----------------|
|         | Andrew 1 | 24 August 1992    | Florida   | [25.4N, −79.0E] |
|         | Andrew 2 | 26 August 1992    | Louisiana | [29.8N, −91.6E] |
|         | Katrina  | 29 August 2005    | Louisiana | [29.3N, −89.6E] |
|         | Wilma    | 24 October 2005   | Florida   | [25.3N, −82.7E] |
|         | Gustav   | 1 September 2008  | Louisiana | [29.3N, −90.8E] |
|         | Matthew  | 7 October 2016    | Florida   | [26.7N, −79.0E] |
|         | Harvey   | 25 August 2017    | Texas     | [25.2N, −94.6E] |
| t (time | Irma     | 10 September 2017 | Florida   | [24.5N, −81.5E] |
|         | Nate     | 8 October 2017    | Louisiana | [29.3N, −89.2E] |

high density of data points supplied by the dataset, in comparison to Mexico and other Caribbean nations.

For each of the nine hurricanes, we take the SLP variable data from all available stations in the region supplied by the HadISD 2017 dataset. We then calculate the PS indicator series for each pressure series and assess the slope of that indicator series, using the Mann- Kendall coe#cient, in a window of approximately 30 h before the hurricane enters the region. If the behavior here is similar to the behavior of the mean of the PS indicator applied to the individual sea-level pressure series (Fig. 1 bottom left), we would expect that an upward trend in the indicator (i.e., a high value of the Mann-Kendall coe#- cient) will be detectable for each location within 30-h traveling time of the hurricane. We expect that the slope of the PS indicator series would be high at points where the hurricane is very close and lower at points further from the point where the hurricane enters the region.

The slope of the PS indicator is assessed, in each case, using the Mann-Kendall coe#cient given by (21). The window size used in the calculation of the PS indicator series and the length of the window in which the Mann-Kedall coe#cient is evaluated are determined for each hurricane through a sensitivity analysis (see the supplementary material). Here, the increase in the indicator is usually seen in a 30–50 h window before the event, which is consistent with our expectations. We, therefore, measure the Mann-Kendall coe#cient of the indicator series (for the time series at each spatial location, separately) in a 30-50 h window before a time  $T _ { \mathrm { e n t r y } }$  which is the time at which the cyclone enters the region under study, that is, the time at which the minimum pressure is attained at the !rst spatial location on the cyclone’s path. We expect to see a high coe#cient value (i.e., a large increase in the indicator) at locations close to the entry point.

Also, according to the sensitivity analysis, we note that the PS indicator is most useful when using a window size which is an odd multiple of six, consistent with the result of the similar sensitivity analysis in Ref. 7. This is likely due to tidal oscillations in the data. We have chosen an indicator window size of either 90 or 102 points depending on the hurricane.

The value of the Mann-Kendall coe#cient of the PS indicator is plotted as a !lled contour plot over the geographic area. In Fig. 5,

we present a summary of the results: in each case, the contour map is rotated so that the forward path of the Hurricane is moving from the bottom to the top of the image. Hurricane tracks, obtained from the NOAA HURDAT2 dataset,31 are shown by the black line. We are generally able to see a movement of the hurricane from areas with a high value of the Mann-Kendall coe#cient, toward areas with lower value, as we expect. While this does not provide a useful EWS, it is clear that the PS indicator is more robust when applied to many time series in a region than when applied to individual series, as in Fig. 1.

## VII. A SIMPLE MODEL OF THE APPROACHING

## CYCLONE

Reference 32 presents a simple analytic model of the pressure (p) pro!le in hurricanes,

where  $r$  is the radial distance from the center of the hurricane,  $p _ c$  and  $p _ { n }$  are the central and ambient pressures, and  $A$  and  $B$  are parameters to be determined by !tting to observed data. Reference 32 !ts the model to three Australian hurricanes: Tracy (December 1974), Joan (December 1975), and Kerry (February 1979). The values of parameters A and B are obtained by !tting to sparse observations, particularly observations of maximum wind speed Vm given by  $V _ m = \left ( \frac { B ( p _ m - p _ m ) } { \rho e } \right ) ^ { 1 / 2 } , \quad ( 2 3 )$ 

$$p ( r ) = p _ c + ( p _ n - p _ c ) \exp \left ( \frac { - A } { r ^ B } \right ) ,$$

(22)

## and occurring at a radius $R _ { w } = A ^ { 1 / B } .$

Here, we present a similar model modi!ed so that the pressure is modeled at a !xed point in space as a function of time, rather than a pro!le modeled at a !xed time as a function of the distance from the hurricane center. We are, therefore, able to model the e"ect on sealevel pressure (at a weather station, for example) of an approaching hurricane. We use the values A = 40 and B = 1, which are obtained

1 1 1

FIG. 5. Contour plots of PS indicator gradient for nine Atlantic hurricanes on the Caribbean and Florida coastlines of the USA. Left to right: Andrew (Florida), Andrew (Louisiana), Katrina, Wilma, Gustav, Matthew, Harvey, Irma, Nate. In each case, the slope of the PS indicator is evaluated using the Mann-Kendall coefficient and the value of this coefficient is plotted over the geographic area. Each plot has been rotated so that the hurricane track is moving from the bottom to the top of the image (shown by the black line, direction indicated by thick black arrow). The locations of the weather stations are shown by crosses; the gray areas fall outside of the polygon enclosing the weather stations and are, therefore, not interpolated onto.

by !tting to Hurricane Katrina (2005) at peak intensity. We consider a !xed point at distance d(t) from the hurricane center at time t. In (22), we replace r by d(t)to introduce a time dependence. We assume that the hurricane moves in a straight line toward the !xed point with a speed of  $\nu ( t ) \, \text { k m h } ^ { - 1 }$  , in which case we have  $d ( t ) = \int _ 0 ^ t v ( s ) d s$ . For this model, a constant velocity will suffice:  $1 8 \, \mathrm { k m h } ^ { - 1 }$  is obtained by taking a mean of the tropical cyclones studied in Ref. 7; we, therefore, use a velocity chosen uniformly from the range [16, 20] so that not all implementations of the model are identical. The ambient pressure,  $p _ n$ , is given by

 $p _ n ( t ) = 1 0 1 6 + 5 \eta _ 1 + 1 . 6 \sin \left ( \frac { 2 \pi t } { 1 2 } + K \right ) ,$  where K is a random o"set chosen uniformly in the range [0, 12], the sine wave models the 12-h tidal oscillations. The central pressure is given by  $p _ { c } = 9 5 0 + 1 0 \eta _ { 2 } .$  Values  $\eta _ { 1 }$  and  $\eta _ { 2 }$  are sampled from a standard normal distribution. The reason for the inclusion of  $\eta _ 1 , \eta _ 2$  , and the random o"set K is that we may wish to run the model multiple times and take the mean of statistics over those simulations to obtain an ensemble estimate. For this purpose, we would not want all of the sine wave components to be aligned, nor for all the models to have exactly the same initial parameters.

There is also a need to model the increasing PS indicator value shown to exist in the pressure signal. We, therefore, add a noise signal to the output in which the power spectrum scaling exponent, α, increases over time. The maximum value of  $\alpha$  is greater for points closer to the cyclone track, and the time at which the maximum value is reached is the time at which the closest approach occurs, which we call  $T _ { \mathrm { m i n } }$ . We have used values such that  $\alpha$  for  $t < T _ { \mathrm { m i n } } - 5 0$  (more than 50 h before the minimum approach distance is reached). In the 50-h window before the minimum approach distance, the value of  $\alpha$  increases linearly from the background value of  $0 . 4$  to a higher value  $\alpha _ { 0 }$  which takes the value  $2$  in cases where the hurricane path passes directly over the grid-point in question (an approach distance of zero) and decreases linearly with increasing distance from the cyclone track, to a minimum value of 0.4 for grid-points more than 200 km distant.

The part of the noise signal with increasing  $\alpha$  value is made by concatenating 10 subseries, each of length 1000 and with a higher  $\alpha$  value than the last (covering the range  $[ 0 . 4 , \alpha _ { 0 } ] )$ , then sampling with an interval size chosen to give a series of the desired length. All of the noise signals in the model are generated by the colored noise generation method detailed in Ref. 33.

This arti!cial noise is then added to the model simply to reproduce the increase in the PS indicator without introducing a large increase in the ACF1 indicator. That is, we have parameterized the stochastic component of the model using the behaviors of the indicators applied to the data presented in Fig. 1.

We, therefore, have the model

 $p ( d ( t ) ) = p _ c + ( p _ n ( t ) - p _ c ) \exp \left ( \frac { - A } { d ( t ) ^ B } \right ) + \eta _ t ,$  -

where  $d ( t )$  is the distance to the center of the hurricane at time  $t , p _ { c }$  is the central pressure,  $p _ { n } ( t )$  is the ambient pressure at time  $t$  given by (24),  $A = 4 0$  and  $B = 1$  are fitted parameters, and  $\eta _ t$  is a noise term with changing power spectrum scaling exponent as described above.

102 1000

0.9 b. 0.6

-100 -80 -60 Time (hours)

FIG. 6. Model data [see (25)] and its EWS indicators. (Top) 100 runs of the model with (middle) the mean ACF1 indicator and (bottom) the mean PS indicator, shown with error bars of one standard deviation.

In order to successfully model a tipping point,4,35 the noise term is relatively small compared to the deterministic e"ect of the exponential term, which governs the abrupt transitional tipping9 from the highpressure state to the low-pressure state. For every point on a spatial grid, we are able to calculate the distance d(t) using simple geometry (we model the hurricane as moving in a straight line), generate the noise series η, and then calculate the pressure at that point using (25).

We model sea-level pressure at a single point in space which is approached by a hurricane passing by at a distance of 20 km; the model uses a time-step of 0.05 h and 100 implementations are evaluated. We then calculate the ACF1 and PS indicators in a 100-h sliding window in order to compare with the results in Fig. 1 and in Ref. 7. The result is shown in Fig. 6. We see that the ACF1 and PS indicators behave similar to the result from the real sea-level pressure data, and the pressure series itself also looks reasonable.

The model is then evaluated with a time-step of 0.05 h at 100 points in a ten-by-ten grid with 40 km spatial separation between points (giving a square of side 360 km). The hurricane is modeled (25) as traveling from “south” to “north” from 400 h before reaching the bottom of the grid up to the point where it reaches the top of grid. The PS indicator of the pressure signal for each grid-point is calculated in a 100-h sliding window (of 20 000 points). We then calculate the PS indicator slope, evaluated using the Mann-Kendall coe#cient in the exact same way as shown in Sec. VI(Fig. 5), in the 30-h window

## Chaos

before the hurricane reaches the bottom of the grid. Figure 7 shows the mean over ten such evaluations for ten separate runs of the model. We see that the pattern is consistent with our expectations and also with the general pattern of the analysis of real data in Fig. 5.

## VIII. SUMMARY

The one-dimensional EWS techniques we have used previously7 have been extended to a two-variable system by !rst using EOF to reduce the dimension.We have shown that in a general linear dynamical system, it is likely to be true that the EOF technique, which projects a system onto a vector which maximizes its variance, will also tend to project onto the vector relevant to the tipping point. Because of this, it is likely that typical EWS techniques would be useful in systems where EOF dimension-reduction has been used. We have demonstrated this with data from points close to tropical cyclones. The ACF1 indicator applied to the sea-level pressure time series does not show any EWS, whereas when applied to the wind speed data an increase can be seen in the mean. When applied to the EOF of both variables, we are also able to detect an increase. The result is also true of the PS indicator. However, EOFs are “not designed to reveal the structure of the time evolution of the [dynamical] system”21 and principal oscillation patterns (POPs)34 may, therefore, be better suited to EWS applications. This is an important future step in multidimensional EWS detection. We have also applied the method described in Ref. 22 to the same tropical cyclone data and found that there is detectable EWS.

We have also applied the one-dimensional PS indicator to multiple time series distributed spatially. The PS indicator does consistently rise in the 30-h window before a hurricane. In addition, a model of an approaching hurricane has been presented in order to aid the study of the EWS indicator, and it has been found to agree with the real data, con!rming our understanding of the statistics.

We suggest the methods studied in this paper for the tippingpoint analysis of multivariate time series data. Multivariate data may be analyzed using one-dimensional indicators, the most common of

FIG. 7. The mean over ten realizations of the model of the PS indicator slope calculated using the Mann-Kendall coefficient. The slope is evaluated for the PS indicator of the pressure signal at each of 100 grid-points with 20 km spacing, in a 30-h window before the modeled hurricane reaches the bottom of the image. The forward motion of the hurricane is shown by the black arrow.

which are the variance and the lag-1 autocorrelation, after reducing the dimension using EOF. It is also possible to use the eigenvalues of the Jacobian matrix of the system as an indicator, which can be estimated from the time series analogously to the one-dimensional indicator methods.22 In systems over a two-dimensional !eld (such as geophysical gridded data), one-dimensional EWS indicators may be evaluated at every point to produce a heat map of the indicator over the area. This may provide a useful EWS, provide an insight into the performance of di"erent indicators, or provide insights into the statistical or dynamical properties of the system (possibly for the purpose of modeling).

We have applied these methods to tropical cyclones and suggest that they can be applied to a variety of tipping-point phenomena (such as landslides) where high-resolution data are available.

## SUPPLEMENTARY MATERIAL

See the supplementary material for detail of the sensitivity analysis performed prior to the application if the PS indicator upon sea-level pressure data in Sec. VI.

## ACKNOWLEDGMENTS

This paper is the result of a Ph.D. project supported by the EPSRC Mathematics of Planet Earth Centre for doctoral training, the National Physical Laboratory, and the NERC National Centre for Earth Observation.

## REFERENCES

1H. Held and T. Kleinen, “Detection of climate system bifurcations by degenerate !ngerprinting,” Geophys. Res. Lett. 31, L23207, https://doi.org/10.1029/2004GL02 0972 (2004). 2V. Dakos, M. Sche"er, E. H. van Nes, V. Brovkin, V. Petoukhov, and H. Held, “Slowing down as an early warning signal for abrupt climate change,” Proc. Natl. Acad. Sci. 105, 14308–14312 (2008). 3S. Carpenter and W. Brock, “Rising variance: A leading indicator of ecological transition,” Ecol. Lett. 9, 311–318 (2006).

4M. Sche"er, J. Bascompte, W. A. Brock, V. Brovkin, S. R. Carpenter, V. Dakos,  
H. Held, E. H. Van Nes, M. Rietkerk, and G. Sugihara, “Early-warning signals for critical transitions,” Nature 461, 53–59 (2009). 5J. W. Kantelhardt, E. Koscielny-Bunde, H. H. Rego, S. Havlin, and A. Bunde, “Detecting long-range correlations with detrended \$uctuation analysis,” Phys. A Stat. Mech. Appl. 295, 441–454 (2001). 6V. N. Livina and T. M. Lenton, “A modi!ed method for detecting incipient bifurcations in a dynamical system,” Geophys. Res. Lett. 34, L03712, https://doi.org/10.1029/2006GL028672 (2007). 7J. Prettyman, T. Kuna, and V. Livina, “A novel scaling indicator of early warning signals helps anticipate tropical cyclones,” Europhys. Lett. 121, 10002 (2018). 8V. N. Livina, F. Kwasniok, and T. M. Lenton, “Potential analysis reveals changing number of climate states during the last 60 kyr,” Clim. Past 6, 77–82 (2010). 9V. Livina, F. Kwasniok, G. Lohmann, J. Kantelhardt, and T. Lenton, “Changing climate states and stability: From Pliocene to present,” Clim. Dyn. 37, 2437–2453 (2011). 10T. Lenton, V. Livina, V. Dakos, E. Van Nes, and M. Sche"er, “Early warning of climate tipping points from critical slowing down: Comparing methods to improve robustness,” Phil. Trans. R. Soc. A 370, 1185–1204 (2012). 11V. Livina, G. Lohmann, M. Mudelsee, and T. M. Lenton, “Forecasting the underlying potential governing the time series of a dynamical system,” Phys. A Stat. Mech. Appl. 392, 3891–3902 (2013). 12F. Kwasniok, “Detecting, anticipating, and predicting critical transitions in spatially extended systems,” Chaos: Interdiscip. J. Nonlinear Sci. 28, 033614 (2018). 13H. von Storch and F. Zwiers, Statistical Analysis in Climate Research (Cambridge University Press, Cambridge, 2002). 14I. T. Jolli"e, “Principal component analysis and factor analysis,” in Principal Component Analysis (Springer, 1986), pp. 115–128. 15S. Bathiany, M. Claussen, and K. F. Fraedrich, “Detecting hotspots of atmosphere-vegetation interaction via slowing down. Part 1: A stochastic approach,” Earth Syst. Dyn. 4, 63–78 (2013). 16A. A. Tsonis, K. L. Swanson, and P. J. Roebber, “What do networks have to do with climate?” Bull. Am. Meteorological Soc. 87, 585–596 (2006). 17K. Yamasaki, A. Gozolchiani, and S. Havlin, “Climate networks around the globe are signi!cantly a"ected by El Niño,” Phys. Rev. Lett. 100, 228501 (2008). 18A. Gozolchiani, S. Havlin, and K. Yamasaki, “Emergence of El Niño as an autonomous component in the climate network,” Phys. Rev. Lett. 107, 148501 (2011). 19J. Ludescher, A. Gozolchiani, M. I. Bogachev, A. Bunde, S. Havlin, and H. J. Schellnhuber, “Improved El Niño forecasting by cooperativity detection,” Proc. Natl. Acad. Sci. 110, 11742–11745 (2013). 20J. Ludescher, A. Gozolchiani, M. I. Bogachev, A. Bunde, S. Havlin, and H. J. Schellnhuber, “Very early warning of next El Niño,” Proc. Natl. Acad. Sci. 111, 2064–2066 (2014). 21K. Hasselmann, “Pips and pops: The reduction of complex dynamical systems using principal interaction and oscillation patterns,” J. Geophys. Res. Atmos. 93, 11015–11021, https://doi.org/10.1029/JD093iD09p11015 (1988). 22M. S. Williamson and T. M. Lenton, “Detection of bifurcations in noisy coupled systems from multiple time series,” Chaos: Interdiscip. J. Nonlinear Sci. 25, 036407 (2015). 23P. Bak, C. Tang, and K. Wiesenfeld, “Self-organized criticality,” Phys. Rev. A 38, 364 (1988). 24HadISD 2017 Dataset (MetO#ce, 2017). 25R. J. H. Dunn, K. M. Willett, P. W. Thorne, E. V. Woolley, I. Durre, A. Dai,  
D. E. Parker, and R. S. Vose, “HadISD: A quality-controlled global synoptic report database for selected variables at long-term stations from 1973 to 2011,” Clim. Past 8, 1649–1679 (2012). 26R. J. H. Dunn, K. M. Willett, C. P. Morice, and D. E. Parker, “Pairwise homogeneity assessment of HadISD,” Clim. Past 10, 1501–1522 (2014). 27R. J. H. Dunn, K. M. Willett, D. E. Parker, and L. Mitchell, “Expanding HadISD: Quality-controlled, sub-daily station data from 1931,” Geosci. Instrum. Meth. Data Syst. 5, 473–491 (2016). 28A. Smith, N. Lott, and R. Vose, “The integrated surface database: Recent developments and partnerships,” Bull. Am. Meteorological Soc. 92, 704–708 (2011). 29H. Bjornsson and S. Venegas, “A manual for EOF and SVD analyses of climatic data,” CCGCR Report 97 (1997), pp. 112–134. 30P. J. Shaw, Multivariate Statistics for the Environmental Sciences (Wiley, 2009). 31Hurdat2 Dataset (NOAA, 2017). 32G. J. Holland, “An analytic model of the wind and pressure pro!les in hurricanes,” Monthly Weather Rev. 108, 1212–1218 (1980). 33N. J. Kasdin, “Discrete simulation of colored noise and stochastic processes and 1/f/sup/ spl alpha//power law noise generation,” Proc. IEEE 83, 802–827 (1995). 34H. Von Storch, G. Bürger, R. Schnur, and J.-S. von Storch, “Principal oscillation patterns: A review,” J. Clim. 8, 377–400 (1995). 35C. Kuehn, “A mathematical framework for critical transitions: Bifurcations, fast–slow systems and stochastic dynamics,” Phys. D Nonlinear Phenomena 240, 1020–1035 (2011). 36J. M. Drake and B. D. Gri"en, “Early warning signals of extinction in deteriorating environments,” Nature 467, 456 (2010). 37P. Ashwin, S. Wieczorek, R. Vitolo, and P. Cox, “Tipping points in open systems: bifurcation, noise-induced and rate-dependent examples in the climate system,” Philos. Trans. R. Soc. London A Math. Phys. Eng. Sci. 370, 1166–1184 (2012). 38E. H. Van Nes and M. Sche"er, “Slow recovery from perturbations as a generic indicator of a nearby catastrophic shift,” Am. Nat. 169, 738–747 (2007). 39M. Sche"er, Critical Transitions in Nature and Society (Princeton University Press, 2009), Vol. 16.
