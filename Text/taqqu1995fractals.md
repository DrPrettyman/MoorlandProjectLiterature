---
key: taqqu1995fractals
title: "ESTIMATORS FOR LONG-RANGE DEPENDENCE: AN EMPIRICAL STUDY"
doi: 10.1142/s0218348x95000692
file_version: "Author preprint; page numbers differ from the published version"
original_file: "taqqu2.pdf"
extracted_with: "marker-pdf, version 2.2.1 (--mode fast), 12s"
extracted: 2026-12-14
---
## Estimators for long-range dependence: an empirical study \*

Murad S. Taqqu Boston University

Vadim Teverovsky Boston University Walter Willinger Bellcore

## Abstract

Various methods for estimating the self-similarity parameter and/or the intensity of long-range dependence in a time series are available. Some are more reliable than others. To discover the ones that work best, we apply the different methods to simulated sequences of fractional Gaussian noise and fractional ARIMA(0,d,0). We also provide here a theoretical justification for the method of residuals of regression.

## 1 Introduction

Time series with long-range dependence appear in many contexts, for example, in the analysis of the traffic load in high speed networks (see Leland, Taqqu, Willinger and Wilson [6]). Many methods for estimating the self-similarity parameter H or the intensity of long-range dependence in a time series are available, some of which are described in detail in the recent monograph of Beran [1]. They are typically validated by appealing to self-similarity or to an asymptotic analysis where one supposes that the sample size of the time series converges to infinity. Leaving the question of robustness aside, we want to find out how well the methods function when applied to fractional Gaussian noise and fractional ARIMA. These are idealized time series for which the estimation methods should perform particularly well. We used a fairly large sample size N = 10,000, generated 50 different realizations for each of several values of H and compared the estimated values of H with the nominal ones, used in the simulation.

\*This research was partially supported by the NSF grants NCR-9404931 and DMS-9404093 at Boston University.

The paper is organized as follows. In Section 2 we define both fractional Gaussian noise and fractional ARIMA, and in Section 3, we describe briefly the estimation methods. The results of the simulations are presented in Section 4.

## 2 The Time Series

We describe here fractional Gaussian noise (FGN) and fractional ARIMA (FARIMA), the two types of time series that we use in the simulations. These are the simplest models that display long-range dependence. The best way to introduce fractional Gaussian noise is through its “parent” fractional Brownian motion  $\{ B _ H ( t ) , \ t \geq 0 \}$ . Fractional Brownian motion is a Gaussian process with mean 0, stationary increments, variance  $E B _ { H } ^ { 2 } ( t ) = t ^ { 2 H }$  and covariance

$$E B _ H ( s ) B _ H ( t ) = \frac { 1 } { 2 } \{ s ^ { 2 H } + t ^ { 2 H } - | s - t | ^ { 2 H } \}$$

It is statistically self-similar in the sense that  $\{ B _ H ( a t ) , \ t \geq 0 \}$  has the same finitedimensional distributions as  $\{ a ^ { H } B _ { H } ( t ) , \ t \geq 0 \}$  for all  $a > 0$ . The crucial index is  $H$ , a parameter which takes values between 0 and 1, called the self-similarity parameter.

Fractional Gaussian noise {X\_{i, i > 1} is the increment of fractional Brownian motion, namely

$$X _ i = B _ H ( i + 1 ) - B _ H ( i ) , \ i \geq 1 .$$

It is a mean zero, stationary Gaussian time series whose autocovariance function  $\gamma ( h ) = E X _ i X _ { i + h }$  is given by  $\gamma ( h ) = 2 ^ { - 1 } \{ ( h + 1 ) ^ { 2 H } - 2 h ^ { 2 H } + | h - 1 | ^ { 2 H } \}$ ,  $h \geq 0$ . An important point about  $\gamma$  is that it satisfies

$$\gamma ( h ) \sim H ( 2 H - 1 ) h ^ { 2 H - 2 } \quad \text { a s } h \rightarrow \infty \quad ( 2 . 2 )$$

when  $H \neq 1 / 2$  (  $\sim$  means “asymptotic to”). Since  $\gamma ( h ) = 0$  for  $h \geq 1$  when  $H = 1 / 2$  , the  $X _ { i }$  ’s are white noise in this case. The  $X _ { i }$  ’s, however, are positively correlated when  $\frac { 1 } { 2 } < H < 1$  , and we say that they display long-range dependence or long-memory. The index H, in this context, measures the intensity of long-range dependence. The spectral density (Fourier transform of  $\gamma )$  is

$$f ( \lambda ) = C H \left ( 2 \sin \frac { \lambda } { 2 } \right ) ^ 2 \sum _ { k = - \infty } ^ { \infty } \frac { 1 } { | \lambda + 2 \pi k | ^ 2 H + 1 } \sim C _ H | \lambda | ^ { 1 - 2 H } \text { a s } \lambda \rightarrow 0 , \quad ( 2 . 3 )$$

where  $C _ H$  is a constant.

Besides fractional Gaussian noise, we also consider fractional ARIMA(0,d,0). It is defined formally as

$$X _ i = \Delta ^ { - d } \epsilon _ i , \quad i \geq 1 ,$$

where the  $\epsilon _ { i }$  are independent, identically distributed normal random variables with mean 0 and variance 1, and where  $\Delta$  is the differencing operator  $\Delta \epsilon _ { i } = \epsilon _ { i } - \epsilon _ { i - 1 }$ . The way to interpret  $X _ { i } = \Delta ^ { - d } \epsilon _ { i }$  with a fractional value of  $d$  is as a moving average:

$$X _ i = \sum _ { j = 0 } ^ { \infty } c _ j e _ { j - j }$$

where  $c _ j = \Gamma ( j + d ) \{ \Gamma ( d ) \Gamma ( j + 1 ) \} ^ { - 1 } , j \geq 1$ . Observe that  $c _ j \sim \Gamma ( d ) ^ { - 1 } j ^ { d - 1 }$  as  $j \rightarrow \infty$ , and that the autocovariance function  $\gamma ( h ) = E X _ i X _ { i + h }$  of  $X _ i = \Delta ^ { - d } \epsilon _ i$  satisfies for  $0 < d < 1 / 2 ,$ 

$$\gamma ( h ) \sim C _ d h ^ { 2 d - 1 } \quad \text { a s } \quad h \rightarrow \infty \quad ( 2 . 4 )$$

where  $C _ d = \pi ^ { - 1 } \Gamma ( 1 - 2 d ) \sin \pi d$ . Thus, for large lags  $d$ , the autocovariance (2.4) has the same power decay as the autocovariance (2.2) of fractional Gaussian noise. Relating the exponents in (2.4) and (2.2) gives -  $d = H - \frac { 1 } { 2 } . \quad ( 2 . 5 )$ 

The advantage of fractional Gaussian noise over fractional ARIMA is that many of the asymptotic relations stated in the next section hold for finite sample sizes. This is because fractional Gaussian noise is the increment of the self-similar process fractional Brownian motion. The advantage of fractional ARIMA over fractional Gaussian noise is that it posesses a particularly simple spectral density

$$f ( \lambda ) = \frac { 1 } { 2 \pi } \left ( 2 \sin \frac { \lambda } { 2 } \right ) ^ { - 2 d } \sim \frac { 1 } { 2 \pi } | \lambda | ^ { - 2 d } \text { a s } \lambda \rightarrow 0 . \quad ( 2 . 6 )$$

and that it is a particular case of fractional ARIMA(p,d, q), a versatile parametric family of models. Fractional  $\operatorname { A R I M A } ( p , d , q )$  is defined through the equations

$$\Phi ( B ) X _ i = \Theta ( B ) \Delta ^ { - d } \epsilon _ i \quad ( 2 . 7 )$$

where  $\Phi ( B )$  and  $\Theta ( B )$  involve autoregressive and moving average coefficients respectively. Since we are not going to use (2.7) here, we refer the reader to Samorodnitsky and Taqqu [12] and to their monograph [13] for more details.

The fractional Gaussian noise series were simulated using the Durbin-Levinson algorithm, which was implemented in S-Plus using C routines. This algorithm, which is described for example in Brockwell and Davis [2], Chapter 8.2, provides an autoregressive representation of the Gaussian time series. The fractional ARIMA series were produced by the arima.fracdiff.sim command built into S-Plus Version 3.2 (S-Plus is a statistical package marketed by StatSci). The generation method is also based on the Durbin-Levinson algorithm and is described in Haslett and Raftery [4], p. 12-13.

To generate a Gaussian time series  $X _ i , \ i = 1 , \cdots n$  with mean zero and autocovariance function 7, using the Durbin-Levinson algorithm, generate a sequence  $\epsilon _ { i } , \ i \geq 1$  of independent and identically distributed  $N ( 0 , 1 )$  random variables. Then set  $X _ 1 = \gamma ( 0 ) ^ { 1 / 2 } \epsilon _ 1$  and suppose that  $X _ 1 , X _ 2 , \dots , X _ n$  have been obtained. Then

$$X _ { n + 1 } = \phi _ { n , 1 } X _ n + \cdots + \phi _ { n , n } X _ 1 + v _ n ^ { 1 / 2 } \epsilon _ { n + 1 } .$$

The variances  $v _ i$  ,  $i = 1 , \cdots n$  and the coefficients  $\{ \phi _ { n , i } , \ i = 1 , \cdots n \}$  are computed recursively. Set  $v _ 0 = \gamma ( 0 )$  and  $v _ n = v _ { n - 1 } ( 1 - \phi _ { n , n } ) ^ 2$ . For  $n \geq 1$ ,

$$\phi _ { n , n } = \left [ \gamma ( n ) - \sum _ { j = 1 } ^ { n - 1 } \phi _ { n - 1 , j } \gamma ( n - j ) \right ] v _ { n - 1 } ^ { - 1 } , \quad \phi _ { n , i } = \phi _ { n - 1 , i } - \phi _ { n , n } \phi _ { n - 1 , n - i } \text { f o r } i < n .$$

## 3 Methods for Estimating H and d 3.1 Aggregated Variance Method

Divide the original time series  $X = \{ X _ { i } , i \geq 1 \}$  into blocks of size  $m$  and average within each block, that is consider the aggregated series

 $X ^ { ( m ) } ( k ) = \frac { 1 } { m } \sum _ { i = 1 } ^ { k m } \sum _ { i = 1 } ^ { k m } X ( i )$   $k = 1 , 2 , \dots , \quad ( 3 . 1 )$  for successive values of m. The index k, labels the block. Then take the sample variance of  $X ^ { ( m ) } ( k )$  ,  $k = 1 , 2 , \cdots$  within each block. This sample variance is an estimator of  $\text { V a r } X ^ { ( m ) }$ . Since, for fractional Gaussian noise and fractional ARIMA,  $\text { V a r } X ^ { ( m ) } \sim \sigma _ 0 ^ 2 m ^ \beta$  as  $m \rightarrow \infty$  where  $\beta = 2 H - 2 < 0$  , we can obtain an estimate for \beta, or H, by proceeding as follows.

For a given  $m ,$  divide the data,  $X _ { 1 } , \dots , X _ { N } ,$  into  $N / m$  blocks of size  $m ,$  calculate

 $X ^ { ( m ) } ( k ) ,$  for  $k = 1 , 2 , \dots , N / m ,$  and its sample variance

Repeat this procedure for different values of m and plot the logarithm of the sample variance versus  $\log m$ . Choose values of  $m , \{ m _ i , \ i \geq 1 \}$ , that are equidistant on a log scale, so that  $m _ { i + 1 } / m _ i = C$  , where  $C$  is a constant which depends on the length of the series and the desired number of points.

Since Var X(n) is an estimate of VarX(m), the resulting points should form a straight line with slope  $\beta = 2 H - 2 , - 1 \leq \beta < 0$ . In practice, the slope is estimated by fitting a line to the points obtained from the plot. It is assumed here that both  $m$  and  $N$  are large, and that  $m \ll N$  , so that both the length of each block, and the number of blocks is large. If X has (short-range or) no dependence, the slope obtained should equal -1 (this is the slope of the reference line in Figure 1, below).

## 3.2 Differencing the Variance

Common types of non-stationarity include jumps in the mean and slowly decaying trends. To distinguish them from long-range dependence, one can difference the variance (see Teverovsky and Taqqu [14] for details), that is, study

## {}(m+){0}(m)

where the m\_i's are defined in the preceding subsection. Although differencing introduces additional fluctuations, it often provides a way of detecting the types of non-stationarity mentioned above. It is best used in conjunction with the basic aggregated variance method.

## 3.3 Absolute Values of the Aggregated Series

This method is very similar to the method of aggregated variance. The data is split in the same way, and the aggregated series (3.1) calculated. Instead of computing the sample variance, one finds the sum of the absolute values of the aggregated series, namely,

$$\frac { 1 } { N / m } \sum _ { k = 1 } ^ { N / m } \left | X ^ { ( m ) } ( k ) \right | .$$

Then the logarithm of this statistic is plotted versus the logarithm of m. If the original series has long-range dependence with parameter H, the result should be a line with slope H – 1.

## 3.4 Higuchi’s Method

This method was suggested by Higuchi [5]. It involves calculating the length of a path and, in principle, finding its fractal dimension D. The method is in fact very similar to the method of absolute values of the aggregated series discussed above. It involves taking the partial sums  $Y ( n ) = \sum _ { i = 1 } ^ n X _ i$  of the original time series  $\{ X _ i , \, i = 1 , \dots , N \}$ , (e.g., producing fractional Brownian motion from fractional Gaussian noise) and then finding the normalized length of the curve, namely

$$L ( m ) = \frac { N - 1 } { m ^ 3 } \sum _ { i = 1 } ^ { m - 1 } \left [ \frac { N - i } { m } \right ] ^ { - 1 / ( N - 1 ) / m ^ 3 } { k - i } \left [ Y ( i + k m ) - Y ( i + ( k - 1 ) m ) \right ] ,$$

where N is the length of the time series, m is essentially a block size and [ ] denotes the greatest integer function. Then  $E L ( m ) \sim C _ { H } m ^ { - D }$  , where  $D = 2 - H$ . Thus a log-log plot of  $L ( m )$  versus  $m$  should produce a straight line with a slope of  $D = 2 - H$ .

## 3.5 Residuals of Regression

This method which was used by Peng et al. [11] involves several steps. First, the series is broken up into blocks of size m. Then, within each of the blocks, the partial sums of the series are calculated. Call the partial sums within a block,  $Y ( i ) , i = 1 , 2 , . . . , m$ . Fit a least-squares line to the Y(i) and compute the sample variance of the residuals. This procedure is repeated for each of the blocks, and the resulting sample variances are averaged. (Since the blocks are all of the same size, this is equivalent to calculating the sample variance of the entire series.) We prove in the Appendix that for large m, the resulting number is proportional to  $m ^ { 2 H }$  for fractional Gaussian noise; a similar result holds for fractional ARIMA. Thus, if the result is plotted on a log-log plot versus m, we should get a straight line with a slope of 2H.

## 3.6 The R/S method

This is one of the better known methods. It is discussed in detail in Mandelbrot and Wallis [9], Mandelbrot [7] and Mandelbrot and Taqqu [8]. For a time series,

 $X = \{ X _ i , i \geq 1 \}$ , with partial sum  $Y ( n ) = \sum _ { i = 1 } ^ n X _ i$  , and sample variance  $S ^ 2 ( n ) : =$   $( 1 / n ) \sum _ { i = 1 } ^ n X _ i ^ 2 - ( 1 / n ) ^ 2 Y ( n ) ^ 2$  , the R/S statistic, or the rescaled adjusted range, is given by :

$$\frac { R } { S } ( n ) : = \frac { 1 } { S ( n ) } \left [ \lim _ { Q \leq i \leq n } \left ( Y ( t ) - \frac { t } { n } Y ( n ) \right ) - \max _ { 0 \leq \infty } \left ( Y ( t ) - \frac { t } { n } Y ( n ) \right ) \right ] .$$

For fractional Gaussian noise or fractional ARIMA,

$$E [ R / S ( n ) ] \sim C _ H n ^ H , \quad ( 3 . 5 )$$

as  $n \rightarrow \infty$  , where  $C _ H$  is another positive, finite constant not dependent on  $n$ .

To determine H using the R/S statistic, proceed as follows. For a time series of length N, subdivide the series into K blocks, each of size N/ K . Then, for each lag n, compute  $R ( k _ { i } , n ) / S ( k _ { i } , n )$  , starting at points  $k _ { i } = i N / K + 1 , \, i = 1 , 2 , \ldots ,$  such that  $k _ { i } + n \leq N$ . For values of n smaller than  $N / K$  , one gets  $K$  different estimates of  $R ( n ) / S ( n )$ . For values of  $n$  approaching  $N ,$  one gets fewer values, as few as 1 when  $n \geq N - N / K .$ 

Choosing logarithmically spaced values of  $n ,$  plot  $\log [ R ( k _ { i } , n ) / S ( k _ { i } , n ) ]$  versus  $\log n$  and get, for each n, several points on the plot. This plot is sometimes called the pox plot for the R/S statistic. The parameter H can be estimated by fitting a line to the points in the pox plot. Since any short-range dependence in the series typically results in a transient zone at the low end of the plot, set a cut-off point, and do not use the low end of the plot for the purposes of estimating H. Usually, the very high end of the plot is not used as well, because there are too few points on the plot at the high end to make reliable estimates. The values of n that lie between the lower and higher cut-off points are used to estimate H.

## 3.7 Periodogram Method

One first calculates

where  $\lambda$  is a frequency, N is the number of terms in the series, and  $X _ j$  is the data. Because  $I ( \lambda )$  is an estimator of the spectral density, a series with long-range dependence should have a periodogram which is proportional to |\lambda\||1-2d close to the origin. Therefore, a regression of the logarithm of the periodogram on the logarithm of the

frequency \lambda should give a coefficient of 1 – 2H. This provides an approximation to the parameter H. In practice, we use only the lowest  $1 0 \%$  of the roughly  $N / 2 = 5 0 0 0$  frequencies for the regression since the proportionality above only holds for \lambda close to the origin.

## 3.8 Modified Periodogram Method

This modification of the periodogram method compensates for the fact that on a log-log plot, most of the frequencies fall on the far right, thus exerting a very strong influence on the least-squared line fitted to the periodogram. The frequency axis is divided into logarithmically equally spaced boxes, and the periodogram values corresponding to the frequencies inside the box are averaged. Several of the values at very low frequencies are left untouched, since there are so few of them to begin with. In this study 0.1% of the points were left alone, and the rest divided into 60 boxes. Then a line was fit to the first 80% of the resulting points. Because the periodogram is very scattered we use a robustified least-squares ( the Itsreg in Splus), formally a “least-trimmed squares regression” which minimizes the sum of the q \approx n/2 smallest squared residuals.

## 3.9

## Whittle Estimator

The Whittle estimator is also based on the periodogram. It involves the function

$$Q ( \eta ) : = \int _ { - \pi } ^ T \frac { I ( \lambda ) } { f ( \lambda , m ) } d \lambda , \quad ( 3 . 7 )$$

where  $I ( \lambda )$  is the periodogram (see (3.6)) and  $f ( \lambda ; \eta )$  is the spectral density at frequency  $\lambda$ , and where  $\eta$  denotes the vector of unknown parameters. The Whittle estimator is the value of  $\eta$  which minimizes the function Q. When dealing with fractional Gaussian noise or fractional ARIMA,  $\eta$  is simply the parameter  $H$  or d. If the series is assumed to be  $\mathrm { F A R I M A } ( p , d , q )$  (see (2.7)), then  $\eta$  includes also the unknown coefficients in the autoregressive and moving average parts. This estimator takes more time to obtain, but one also obtains confidence intervals. For details see Fox and Taqqu [3] and Beran [1]. Unlike the other estimators discussed here, the Whittle estimator is obtained through a non-graphical method. It also assumes that the parametric form of the spectral density is known.

## 4 Description of the Results

We generated a realization of fractional Gaussian noise with H = 0.7 and 10,000 points. Figures 1 and 2 illustrate the log-log plot corresponding to each of the estimation methods (except naturally Whittle).

However, no conclusions can be drawn on the basis of a single realization. For each value of  $H = 0 . 6 , 0 . 7 , 0 . 8 , 0 . 9$  , we generated  $\mathrm { K = 5 0 }$  realizations, each 10,000 long, both for fractional Gaussian noise and fractional ARIMA(0, d,0). We also included H = 0.5 for fractional Gaussian noise, that is, a white noise sequence. The estimated values of d are expressed in terms of H by using (2.5).

For a given estimation method, we obtained K=50 estimated values of H, called  $\{ H _ { k } , \ k = 1 , \cdots , 5 0 \}$ . We computed their mean, standard deviation

$$\sigma ^ 2 = \frac { 1 } { K - 1 } \left ( \sum _ { k = 1 } ^ K H _ k ^ 2 - \frac { 1 } { K } \left ( \sum _ { k = 1 } ^ n H _ k \right ) ^ 2 \right ) \quad \text { a n d } \quad \text { M S E } = \frac { 1 } { K } \sum _ { k = 1 } ^ K ( H _ k - N o m i n a l H ) ^ 2 .$$

The square root of MSE, the mean squared error, provides some information on the bias. The nominal H is the value of H we used to generate the fractional Gaussian noise (FGN) or fractional ARIMA (FARIMA). We did this for all the estimation methods discussed above. The results are presented in Table 1.

The box plots are a graphical representation of the results of the Table. The vertical axis in Figures 3 and 4 indicates the deviation from the nominal value of H. For each method we have – (1) a box representing the middle 50% of the data. That box contains a) a shaded region representing an approximate 95% confidence interval about the median (see McGill, Tukey and Larsen [10]); b) the median represented by the unshaded line in the middle of the shaded region; (2) “Whiskers” encompassing approximately 95% of the data, and designated by dashed lines; (3) Outliers that fell beyond the whiskers.

## 5 Appendix

We provide here a theoretical justification to the “Residuals of Regression" method described in Subsection 3.5. For simplicity, we suppose that the time series is fractional Gaussian noise with unit variance (the proof for fractional ARIMA is essentially the same).

Aggregated Variance Method Aggregated Variance Method (with differencing)

0 2 bg10(m) Absolute Value Method 3 00 0.5 1.0 1.5 - 20 - 2.5 3.0 bg10(m) Higuchi's Method

0

bg10(m)

1 2 bg10(m) 3

Figure 1: Estimating a simulated FGN (H = 0.7).

Variance of Residuals Method R/S Method

log10(r/s) 0.0 0.5 1.0 1.5 2.0 2.5

log10(m) Periodogram Method 2 log10(d) 3 Modified Periodogram Method

log10(periodogram) -5 -4 -3 -2 -1 0 -3 -2 -1 log10(frequency)

log10(periodogram) -1.0 -0.5 0.0 0.5

log10(frequency)

Figure  Estimating a simulated FGN H - 

| Estimation met hod |                     |     |      | FGN  |      | Nominal H |       |                      |      |      |      |
|--------------------|---------------------|-----|------|------|------|-----------|-------|----------------------|------|------|------|
|                    |                     |     |      |      |      |           |       | S-Plus FARIMA(0,d,0) |      |      |      |
|                    |                     |     | 0.5  | 0.6  | 0.7  | 0.8       | 0.9 I | .6                   | 7    | .8   | .9   |
| Variance           | H                   |     | .495 | .588 | .687 | .772      | 844   | .591                 | .686 | .773 | .840 |
|                    | \$\hat { \sigma }\$ |     | .026 | .027 | .024 | .022      | .031  | .031                 | .036 | .028 | .032 |
|                    |                     | MSE | .026 | .029 | .027 | .036      | .063  | .031                 | .038 | .039 | .068 |
| DiffVar            | H                   |     | .483 | .601 | .694 | .779      | .878  | .593                 | .686 | .780 | .872 |
|                    | \$\hat { \sigma }\$ |     | .057 | .060 | .077 | .059      | .076  | .061                 | .071 | .071 | .070 |
|                    |                     | MSE | .059 | .059 | .076 | .062      | .079  | .061                 | .072 | .073 | .075 |
| Absolute           | H                   |     | .497 | .595 | .700 | .795      | .896  | .594                 | .698 | .797 | 888  |
|                    | \$\hat { \sigma }\$ |     | .028 | .028 | .024 | .028      | .049  | .033                 | .040 | .037 | .040 |
|                    |                     | MSE | .028 | .028 | .023 | .028      | .049  | .033                 | .039 | .037 | .041 |
| Higuchi            | H                   |     | .499 | .595 | .702 | .795      | 896   | .596                 | .698 | .797 | .887 |
|                    | \$\hat { \sigma }\$ |     | .027 | .027 | .024 | .028      | .049  | .032                 | .040 | .037 | .041 |
|                    |                     | MSE | .027 | .027 | .024 | .028      | .049  | .032                 | .040 | .037 | .042 |
| Var. of            | H                   |     | .491 | .589 | .686 | .782      | .884  | .583                 | .677 | .772 | 865  |
| Residuals          | \$\hat { \sigma }\$ |     | .012 | .015 | .014 | .018      | .016  | .016                 | .016 | .017 | .017 |
|                    |                     | MSE | .015 | .019 | .020 | .026      | .022  | .023                 | .028 | ,033 | .039 |
| R/S                | H                   |     | .535 | .609 | .687 | .766      | .821  | .614                 | .688 | .760 | .823 |
|                    | \$\hat { \sigma }\$ |     | .023 | .024 | .020 | .024      | .027  | .023                 | .022 | .022 | .026 |
|                    |                     | MSE | .042 | .025 | .024 | .042      | .083  | .027                 | .025 | .046 | .081 |
| Periodogram        | H                   |     | .501 | .601 | .709 | .812      | .911  | .609                 | .715 | .816 | .905 |
|                    | \$\hat { \sigma }\$ |     | .032 | .029 | .033 | .025      | .028  | .039                 | .033 | .031 | .028 |
|                    |                     | MSE | .032 | .029 | .034 | .028      | .030  | .039                 | .034 | .035 | .028 |
| Modified           | H                   |     | .482 | .595 | .690 | .796      | .896  | .598                 | .699 | .808 | .896 |
| Periodogram        | \$\hat { \sigma }\$ |     | .062 | .048 | .044 | .058      | .048  | .051                 | .053 | .049 | .052 |
|                    |                     | MSE | .064 | .048 | .044 | .057      | .048  | .051                 | .052 | .049 | .051 |
| Whittle            | H                   |     | .501 | .601 | .699 | .800      | .900  | .601                 | .700 | .800 | .897 |
|                    | ở                   |     | .006 | .006 | .005 | .007      | .007  | .008                 | .007 | .009 | .007 |
|                    |                     | MSE | .006 | .006 | .005 | .007      | .007  | .008                 | .007 | .009 | .008 |

Table 1: Estimation results for H using 50 independent realizations 10,000 long.

## Estimators applied to F G N

|   |                                      |                                                                                           | -- Variance 2 -- Diff. Var. 3 -- Absolute 4 -- Higuchi | 9 -- Whittle | 5 -- Var. of Resid. 6 -- R/S 7 -- Periodogram 8 -- Mod. Period. |
|---|--------------------------------------|-------------------------------------------------------------------------------------------|--------------------------------------------------------|--------------|-----------------------------------------------------------------|
|  |                                      | Figure  Boxplots of results based on -0.2 -0.1 0.0 0.1 0.2 deviation from nominal value |                                                        |              |                                                                 |
|   | independent realizations for each H |                                                                                           |                                                        |              |                                                                 |

|       |       | 123456789123456789123456789123456789123456789 |       |       |
|-------|-------|-----------------------------------------------|-------|-------|
| H=0.5 | H=0.6 | H=0.7                                         | H=0.8 | H=0.9 |

## Estimators applied to ARIMA(0,d,0)

|   |                                      |                                                                                           | 1 -- Variance 2 -- Diff. Var. 3 -- Absolute 4 -- Higuchi | -- Whittle | 5 -- Var. of Resid. 6 -- R/S 7 -- Periodogram 8 -- Mod. Period. |
|---|--------------------------------------|-------------------------------------------------------------------------------------------|----------------------------------------------------------|------------|-----------------------------------------------------------------|
|  | independent realizations for each H | Figure  Boxplots of results based on -0.2 -0.1 0.0 0.1 0.2 deviation from nominal value |                                                          |            |                                                                 |

123456789123456789123456789123456789 H=0.6 H=0.7 H=0.8 H=0.9

Recall that, to apply this method, one divides the time series into blocks of size m. Within each block one computes the partial sums  $\{ Y _ { t } , \ t = 1 , \cdots , m \}$  , fits a regression a + bt to these partial sums, and then computes the sample variance. The claim is that the expectation of the sample variance is asymptotically proportional to  $m ^ { 2 H }$ .

## Theorem.

$$E \frac { 1 } { m } \sum _ { i = 1 } ^ m ( Y _ i - a - b ) ^ 2 \sim C _ B m ^ 2 H \quad \text { a s } m \rightarrow \infty ,$$

where

$$C _ H = \left ( \frac { 2 } { 2 H + 1 } + \frac { 1 } { H + 2 } - \frac { 2 } { H + 1 } \right ) . \quad ( 5 . 1 )$$

Proof: Since the data is supposed to be fractional Gaussian noise, the partial sums Y\_{i's are fractional Brownian motion, and thus their covariance is given by (2.1). Moreover, the slope  $b$  and intercept a of a least-square line on  $Y _ { t }$  from 0 to  $m$  are given by:

$$a = \frac { 1 } { m } \sum _ { i = 1 } ^ m Y _ i - \frac { 1 } { m } \sum _ { i = 1 } ^ m b l \simeq \frac { 1 } { m } \sum _ { i = 1 } ^ m Y _ i - \frac { m b } { 2 } .$$

In the equation below, all of the sums are from t = 1 to t = m.

$$E \sum ( Y _ t - a - b t ) ^ 2
= E \left ( \sum Y _ t ^ 2 + \sum a ^ 2 + \sum ( b t ) ^ 2 - 2 \sum a Y _ t - 2 \sum b l Y _ t + 2 \sum a b t \right )
\simeq E \left ( \sum Y _ i ^ 2 \right ) + m E ( a ^ 2 ) + \frac { m ^ 3 } { 3 } E ( b ^ 2 ) - 2 E ( a \sum Y _ i ) - 2 E ( b \sum t Y _ i ) + m ^ 2 E ( a b )
= E \left ( \sum Y _ i ^ 2 \right ) + m E \left ( \frac { 1 } { m } \sum Y _ i - \frac { m b } { 2 } \right ) ^ 2 + \frac { m ^ 3 } { 3 } E ( b ^ 2 ) - 2 E ( b \sum _ i l Y _ i )
= E \left ( \sum Y _ i ^ 2 \right ) + \frac { 1 } { m } E \left ( \sum Y _ i \right ) ^ 2 - m E \left ( b \sum Y _ i \right ) + \frac { m ^ 3 } { 4 } E ( b ^ 2 ) + \frac { m ^ 3 } { 3 } E ( b ^ 2 )
- \frac { 2 } { m } E \left ( \sum Y _ { i } \right ) ^ 2 + m E \left ( b \sum Y _ { i } \right ) - 2 E ( b \sum t Y _ { i } ) + m E \left ( b \sum Y _ { i } \right ) - \frac { m ^ { 2 } } { 2 } E ( b ^ { 2 } )$$

-  $2 E \left ( \frac { 1 } { m } \left ( \sum Y _ { i } \right ) ^ { 2 } - \frac { m } { 2 } b \sum Y _ { i } \right ) +$  -  $m ^ 2 E$  ( x - 5)

| \$+ \frac { 1 2 } { m ^ 2 } E \left ( \sum t Y _ t \sum Y _ t \right )\$                                             | \$= E \left ( \sum Y _ i ^ 2 \right ) + \frac { m ^ 3 } { 1 2 } E ( b ^ 2 ) + m E \left ( b \sum Y _ i \right ) - \frac { 1 } { m } E \left ( \sum Y _ i \right ) ^ 2 - 2 E ( b \sum t Y _ i )\$ \$= E \left ( \sum Y _ i ^ 2 \right ) + \frac { m ^ 2 } { 1 2 } \left [ \left ( \frac { 1 2 } { m ^ 3 } \right ) ^ 2 E \left ( \sum t Y _ i - \frac { m } { 2 } \sum Y _ i \right ) ^ 2 \right ]\$ \$+ m \frac { 1 2 } { m ^ 3 } E \left ( \sum t Y _ t \sum Y _ t - \frac { m } { 2 } \left ( \sum Y _ t \right ) ^ 2 \right )\$ \$- \frac { 1 } { m } E \left ( \sum Y _ i \right ) ^ 2 - 2 \frac { 1 2 } { m ^ 2 } E \left ( \left ( \sum t Y _ i \right ) ^ 2 - \frac { m } { 2 } \sum t Y _ i \sum Y _ i \right )\$ \$= E \left ( \sum Y _ i ^ 2 \right ) + \frac { 1 2 } { m ^ 3 } E \left ( \sum t Y _ i \right ) ^ 2 - \frac { 1 2 } { m ^ 2 } E \left ( \sum t Y _ i \sum Y _ i \right ) + \frac { 3 } { m } E \left ( \sum Y _ i \right ) ^ 2\$ \$+ \frac { 1 2 } { m ^ 2 } E \left ( \sum t Y _ i \sum Y _ i \right ) - \frac { 6 } { m } E \left ( \sum Y _ i \right ) ^ 2 - \frac { 1 } { m } E \left ( \sum Y _ i \right ) ^ 2 - \frac { 2 4 } { m ^ 3 } E \left ( \sum t Y _ i \right ) ^ 2 \right ) ^ 2\$ \$= E \left ( \sum Y _ i ^ 2 \right ) - \frac { 4 } { m } E \left ( \sum Y _ i \right ) ^ 2 - \frac { 1 2 } { m ^ 3 } E \left ( \sum t Y _ i \right ) ^ 2 + \frac { 1 2 } { m ^ 2 } E \left ( \sum t Y _ i \sum Y _ i \right )\$ |       |
|----------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------|
| \$= A - \frac { 4 } { m } B - \frac { 1 2 } { m ^ 3 } D + \frac { 1 2 } { m ^ 2 } C .\$                              |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | (5.4) |
| In this equation we have represented several terms by A, B, C, and D respectively, and we will calculate them below. |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |       |

 $B \quad : = \quad E ( \sum _ { i = 1 } ^ m Y _ i ) ^ 2 = \sum _ { j = 1 } ^ m \sum _ { k = 1 } ^ m E ( Y _ j Y _ k ) = \sum _ { j = 1 } ^ m \frac { 1 } { 2 } \left ( j ^ { 2 H } + k ^ { 2 H } - | j - k | ^ { 2 H } \right )$   $= \frac { 1 } { 2 } \sum _ { j = 1 } ^ m \sum _ { k = 1 } ^ m ( j ^ 2 H + k ^ 2 H ) - \sum _ { j = 1 } ^ m \sum _ { j = 1 } ^ m \sum _ { k \in I } ^ { m } ( j - k ) ^ { 2 H }$  E  $\simeq \frac { m ^ 2 H ^ { 2 H + 2 } } { 2 H + 1 } - \sum _ { j = 1 } ^ m j ^ { 2 H + 1 } \int _ 0 ^ 1 ( 1 - x ) ^ { 2 H } d x$   $\simeq m ^ { 2 H + 2 } \left ( \frac { 1 } { 2 H + 1 } - \frac { 1 } { ( 2 H + 2 ) ( 2 H + 1 ) } \right ) = \frac { m ^ { 2 H + 2 } } { 2 H + 2 } .$   $C = : = E \left ( \sum _ { i = 1 } ^ m Y _ i \sum _ { i = 1 } ^ m U _ i \right ) = \sum _ { j = 1 } ^ m \sum _ { k = 1 } ^ m \frac { 1 } { 2 } \left ( j ^ { 2 H _ k + 1 } + k ^ { 2 H } j - j j - k _ i ^ { 2 H } \right )$   $= \frac { 1 } { 2 } \sum _ { j = 1 } ^ { m } \sum _ { k = 1 } ^ { m _ k } ( j ^ { 2 H + 1 } + j k ^ { 2 H } ) - \frac { 1 } { 2 } \sum _ { j = 1 } ^ { m _ k } \sum _ { k = 1 } ^ { m _ k } j ( j - k ) ^ { 2 H } - \frac { 1 } { 2 } \sum _ { j = 1 } ^ { m _ k } j ( j - k ) ^ { 2 H }$ 

$$\simeq \frac { 1 } { 2 } \left ( \frac { m ^ { 2 H ^ { 2 } + 2 } } { 2 H + 2 } + \frac { m ^ 2 H ^ { 2 + 3 } } { 2 ( 2 H + 1 ) } \right ) - \frac { 1 } { 2 } \sum _ { j = 1 } ^ { m } j ^ { 2 H + 2 } \left ( \int _ 0 ^ 1 ( 1 - x ) ^ { 2 H } d x - \int _ 0 ^ 1 x ( 1 - x ) ^ { 2 H } d x \right )
\simeq \frac { m ^ 2 + 1 } { 4 } \left ( \frac { 1 } { H + 1 } + \frac { 1 } { 2 H + 1 } \right ) - \frac { m ^ 2 } { 2 ( 2 H + 3 ) } \left ( \frac { 1 } { 2 H + 1 } - \frac { 1 } { ( 2 H + 2 ) ( 2 H + 1 ) } \right )
= \frac { m ^ { 2 H ^ 3 } } { 4 } \left ( \frac { 2 } { H + 1 } - \frac { 1 } { 2 H + 1 } \right ) .$$

## Next

 $D \ : = \ E \left ( \sum _ { i = 1 } ^ m t Y _ i \right ) ^ 2 = \sum _ { j = 1 } ^ m \sum _ { i = 1 } ^ m \frac { 1 } { 2 } \left ( j ^ { 2 H + 1 } k + j k ^ { 2 H + 1 } - j k ! j - k _ i ^ 2 H \right )$   $= \frac { 1 } { 2 } \sum _ { j = 1 } ^ { m _ 1 } \sum _ { k = 1 } ^ m ( j ^ { 2 H + 1 } k + j k ^ { 2 H + 1 } ) - \sum _ { j = 1 } ^ m \sum _ { k = 1 } ^ m j k ( j - k ) ^ { 2 H }$  E 1  $\simeq \frac { 1 } { 2 } \left ( \frac { m ^ 2 H ^ { 2 H } + 2 } { 2 H + 2 } \right ) - \sum _ { j = 1 } ^ { m } j ^ { 2 H + 3 } \int _ 0 ^ 1 x ( 1 - x ) ^ { 2 H } d x$  \approx )

Therefore, going back to (5.4):

$$E \sum _ { k = 1 } ^ m ( Y - a - b t ) ^ 2 = A - \frac { 4 } { m } B + \frac { 1 2 } { m ^ 2 } C - \frac { 1 2 } { m ^ 2 } D = C _ H m ^ { 2 H + 1 } ,$$

where  $C _ { H }$  is given in (5.1). Dividing the terms in this last expression by  $m$  yields the result.

## References

[1] J. Beran. Statistics for Long-Memory Processes. Chapman & Hall, New York, 1994. [2] P. J. Brockwell and R. A. Davis. Time Series: Theory and Methods. Springer-Verlag, New York, 2nd edition, 1991. [3] R. Fox and M. S. Taqqu. Large-sample properties of parameter estimates for strongly dependent stationary Gaussian time series. The Annals of Statistics, 14:517–532, 1986. [4] J. Haslett and A. E. Raftery. Space-time modelling with long-memory dependence: assessing Ireland’s wind power resource. Applied Statistics, 38:1–50, 1989. Includes discussion. [5] T. Higuchi. Approach to an irregular time series on the basis of the fractal theory. Physica D, 31:277–283, 1988.

[6] W. E. Leland, M. S. Taqqu, W. Willinger, and D. V. Wilson. On the self-similar nature of Ethernet traffic (Extended version). IEEE/ACM Transactions on Networking, 2:1-15, 1994. [7] B. B. Mandelbrot. Limit theorems on the self-normalized range for weakly and strongly dependent processes. Zeitschrift für Wahrscheinlichkeitstheorie und verwandte Gebiete, 31:271-285, 1975. [8] B. B. Mandelbrot and M. S. Taqqu. Robust R/S analysis of long-run serial correlation. In Proceedings of the 42nd Session of the International Statistical Institute, Manila, 1979. Bulletin of the International Statistical Institute. Vol.48, Book 2, pp. 69-104. [9] B .B. Mandelbrot and J. R. Wallis. Computer experiments with fractional Gaussian noises, Parts 1,2,3 Water Resources Research, 5:228–267, 1969. [10] R. McGill, J. W. Tukey, and W. A. Larsen. Variation of box plots. The American Statistician, 32:12–16, 1978. [11] C. K. Peng, S. V. Buldyrev, M. Simons, H. E. Stanley, and A. L. Goldberger. Mosaic organization of DNA nucleotides. Physical Review E, 49:1685-1689, 1994. [12] G. Samorodnitsky and M. S. Taqqu. Linear models with long-range dependence and finite or infinite variance. In D. Brillinger, P. Caines, J. Geweke, E. Parzen, M. Rosenblatt, and M. S. Taqqu, editors, New Directions in Time Series Analysis, Part II, pages 325–340, New York,  
1992. IMA Volumes in Mathematics and its Applications, Volume 46, Springer-Verlag. [13] G. Samorodnitsky and M. S. Taqqu. Stable Non-Gaussian Processes: Stochastic Models with Infinite Variance. Chapman and Hall, New York, London, 1994. [14] V. Teverovsky and M. S. Taqqu. Testing for long-range dependence in the presence of shifting means or a slowly declining trend using a variance-type estimator. Preprint.

Murad S. Taqqu and Vadim Teverovsky Boston University Department of Mathematics 111 Cummington Street Boston, MA 02215-2411, USA Email: murad@math.bu.edu, vt@math.bu.edu Walter Willinger Bellcore Morristown, NJ 07960-6438, USA Email: walter@bellcore.com
