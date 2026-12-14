---
key: kantelhardt2001physa
title: "Detecting long-range correlations with detrended fluctuation analysis"
doi: 10.1016/s0378-4371(01)00144-3
file_version: "Author preprint; page numbers differ from the published version"
original_file: "kantelhardt2001.pdf"
extracted_with: "marker-pdf, version 2.2.1 (--mode fast), 12s"
extracted: 2026-12-14
---
## Detecting Long-range Correlations with Detrended Fluctuation Analysis

<span id="page-0-0"></span>Jan W. Kantelhardt1 , Eva Koscielny-Bunde1 , Henio H. A. Rego1 [1], Shlomo Havlin2 , and Armin Bunde1 1 Institut f¨ur Theoretische Physik, Justus-Liebig-Universit¨at Giessen, Heinrich-Buff-Ring 16, D-35392 Giessen, Germany 2 Department of Physics and Gonda-Goldschmied-Center for Medical Diagnosis, Bar-Ilan University, Ramat-Gan 52900, Israel We examine the Detrended Fluctuation Analysis (DFA), which is a well-established method for the detection of long-range correlations in time series. We show that deviations from scaling that appear at small time scales become stronger in higher orders of DFA, and suggest a modified DFA method to remove them. The improvement is necessary especially for short records that are affected by non-stationarities. Furthermore, we describe how crossovers in the correlation behavior can be detected reliably and determined quantitatively and show how several types of trends in the data affect the different orders of DFA.

arXiv:cond-mat/0102214v1 [cond-mat.stat-mech] 12 Feb 2001

## I. INTRODUCTION

In recent years the Detrended Fluctuation Analysis (DFA) invented by Peng et al. [2] has been established as an important tool for the detection of long-range (auto-) correlations in time series with non-stationarities. It has successfully been applied to such diverse fields of interest as DNA [3–5], heart rate dynamics [6–15], neuron spiking [16,17], human gait [10,18], long-time weather records [19–21], cloud structure [22,23], economical time series [24–27], and even solid state physics [28,29]. While the spectral analysis (Fourier transform) and the recently developed wavelet transform modulus maxima (WTMM) method [30–32] analyze the time series directly, the DFA is based on random walk theory [33,34], similar to the Hurst rescaled-range analysis [35] (see also [36]) and similar to another method based on wavelet transform used e. g. in [19,20]. Since the time series are summed in the methods based on the random walk theory (including the DFA), the noise level due to imperfect measurements in most records is reduced. The fano factor [37] and the allan factor [38], see also [9], have been employed in a similar context, but these methods do not remove trends in the data.

For the reliable detection of long-range correlations, it is essential to distinguish trends from the long-range fluctuations intrinsic in the data. Trends are caused by external effects – e. g. the greenhouse warming and seasonal variations for temperature records – and they are usually supposed to have a smooth and monotonous or slowly oscillating behavior. Strong trends in the data can lead to a false detection of long-range correlations if only one (non-detrending) method is used or if the results are not carefully interpreted. It is the advantage of the DFA that it can systematically eliminate trends of different order (like the method based on wavelet transform that has been applied e. g. in [19,20]). This way we can gain insight into the scaling behavior of the natural variability as well as into the trends in the considered time series.

In this paper, we study systematically different orders of the DFA technique, that allow to eliminate different orders of trends. The paper is organized as follows: In Section 2 the method is described. In Section 3 we suggest a straightforward extension of the DFA that eliminates DFA specific deviations from scaling at small time scales. We describe how crossovers in the observed long-range correlation behavior can be detected and detail how the crossover time can be determined reliably. Finally, we show how several types of trends in the data affect the different orders of DFA. We summarize the results in the forth section of the paper.

## II. LONG-RANGE CORRELATIONS AND THE DETRENDED FLUCTUATION ANALYSIS (DFA)

We consider a record  $( x _ i )$  of  $i = 1 , \dots , N$  equidistant measurements. In most applications, the index  $i$  will correspond to the time of the measurements. We are interested in the correlation of the values  $x _ { i }$  and  $x _ { i + s }$  for different time lags, i. e. correlations over different time scales s. In order to get rid of a constant offset in the data, the mean hxi = N 1 PN i=1 xi is usually subtracted,  $\bar { x } _ i \equiv x _ i - \langle x \rangle$ . Quantitatively, correlations between  $x$ -values separated by  $s$  steps are defined by the (auto-) correlation function

$$C ( s ) = \langle \bar { x } _ i \bar { x } _ { i + s } \rangle = \frac { 1 } { N - s } \sum _ { i = 1 } ^ { N - s } \bar { x } _ i \bar { x } _ { i + s } .$$

(1)

If the  $x _ i$  are uncorrelated,  $C ( s )$  is zero for  $s > 0$ . Short-range correlations of the  $x _ i$  are described by  $C ( s )$  declining exponentially,  $C ( t ) \sim \exp ( - s / s _ { \times } )$  with a decay time  $s _ { \times } .$  For so-called long-range correlations  $C ( s )$  declines as a power-law

$$C ( s ) \propto s ^ { - \gamma }$$

- (2)

with an exponent  $0 < \gamma < 1 .$  A direct calculation of  $C ( s )$  is usually not appropriate due to noise superimposed on the collected data  $x _ i$  and due to underlying trends of unknown origin. For example, the average  $\langle x \rangle$  might be different for the first and the

<span id="page-1-0"></span>second half of the record, if the data are strongly long-range correlated. This makes the definition of C(s) problematic. Thus, we have to determine the correlation exponent  $\gamma$  indirectly.

Often experimental data are affected by non-stationarities. Such trends have to be well distinguished from the intrinsic fluctuations of the system in order to find the correct scaling behavior of the fluctuations. This task is not easy, since e. g. subtracting some kind of moving average with a certain bin width  $\sigma$  would artificially introduce the time scale  $\sigma$  into the data, thus destroying a possible scaling over a wider range of time scales. Hurst rescaled-range analysis [35] and other non-detrending methods [37,38] work well if the records are long and do not involve trends. But if trends are present in the data, they might give wrong results. Very often we do not know the reasons for underlying trends in collected data and – even worse – we do not know the scales of the underlying trends. Detrended fluctuation analysis (DFA) is a well-established method for determining the scaling behavior of noisy data in the presence of trends without knowing their origin and shape [2,3,7].

The DFA procedure consists of four steps. In the first step, we determine the profile

$$Y ( t ) = \sum _ { k = 1 } ^ k x _ k - \langle x \rangle$$

(3)

of the record (xi) of length N. The subtraction of the mean hxi is not compulsory, since it would be eliminated by the later detrending in the third step anyway.

| (i) [arb. units] Y(i) and |         |         |    |
|---------------------------|---------|---------|----|
| Ys                        |         |         |    |
|                           |         |         | 00 |
|                           | index i | index i |    |

FIG. 1. Illustration of the detrending procedure in the Detrended Fluctuation Analysis (DFA). For two segment lengths (time scales)  $s \, = \, 1 0 0$  (a) and  $2 0 0$  (b), the profiles  $Y ( i )$  (dashed lines; defined in Eq. (3)), least square quadratic fits to the profiles (solid lines), and the detrended profiles  $Y _ s ( i )$  (dotted lines) are shown versus the index  $i$ .

In the second step we cut the profile  $Y ( i )$  into  $N _ { s } \equiv [ N / s ]$  non-overlapping segments of equal length  $s$  (see Fig. 1). Since the record length N need not be a multiple of the considered time scale s, a short part at the end of the profile will remain in most cases. In order not to disregard this part of the record, the same procedure is repeated starting from the other end of the record. Thus,  $2 N _ { s }$  segments are obtained altogether.

In the third step we calculate the local trend for each segment ν by a least-square fit of the data. Then we define the detrended time series for segment duration s, denoted by Ys(i), as the difference between the original time series and the fits,

 $Y _ s ( i ) = Y ( i ) - p _ \nu ( i ) ,$  (4)

where  $p _ \nu ( i )$  is the fitting polynomial in the  $\nu$  th segment. Figure 1 illustrates this procedure for  $s = 1 0 0$  and 200. In the example quadratic polynomials are used in the fitting procedure, which is characteristic of quadratic DFA (DFA2). Linear, cubic, or higher order polynomials can also be used in the fitting procedure (DFA1, DFA3, and higher order DFA). Since the detrending of the time series is done by the subtraction of the fits from the profile, these methods differ in their capability of eliminating trends in the data. In nth order DFA, trends of order n in the profile and of order n − 1 in the original record are eliminated. Thus a comparison of the results for different orders of DFA allows to estimate the strength of the trends in the time series, as will be shown in Section III C.

$$F _ s ^ 2 ( \nu ) = \langle Y _ s ^ 2 ( i ) \rangle = \frac { 1 } { s } \sum _ { i = 1 } ^ n Y _ s ^ 2 [ ( \nu - 1 ) s + i ] \quad ( 5 )$$

<span id="page-2-0"></span>of the detrended time series  $Y _ s ( i )$  by averaging over all data points  $i$  in the  $\nu$  th segment. At last we average over all segments and take the square root to obtain the DFA fluctuation function

F(s) = " 2Ns 1 2Ns ν=1 X F s 2 (ν) #1/ (6)

For different detrending orders  $n$  we obtain different fluctuation functions  $F ( s ) ,$  which we then denote by  $F ^ { ( n ) } ( s )$ . By construction,  $F ^ { ( n ) } ( s )$  is only defined for  $s \geq n + 2$ . We are interested in the s-dependence of  $F ^ { ( n ) } ( s )$ . It is apparent, that the variance will increase with increasing duration s of the segments. If the data (xi) are long-range power-law correlated [see Eq. (2)], the fluctuation functions F (n) (s) increase by a power-law

 $F ^ { ( n ) } ( s ) \propto s ^ { \alpha }$  (7)

for large  $s$  values, where the fluctuation exponent  $\alpha$  is related to the correlations exponent  $\gamma .$  A direct derivation of Eq. (7) for large  $s$  is given by [39] in the appendix. For data without trends and zero offset,  $\bar { x } _ { i } = x _ { i }$  and  $Y _ { s } ( i ) = Y ( i )$  for  $i \leq s .$  Then the mean-square displacement in each segment n can be calculated [with Eqs. (3) and (1)]:

hY 2 (i)i = \*X k=1 i x 2 k + + \*j,k k6=j X ≤i xj xk + = ihx 2 i + j,k k6=j X ≤i C(|k − j|) = ihx 2 i + 2X i−1 k=1 (i − k)C(k). (8)

For large i the second term can be approximated [with Eq. (2)]:

 $\sum _ { k = 1 } ^ { L - 1 } C ( k ) \sim \sum _ { k = 1 } ^ k k ^ { - \gamma } \sim \int _ 1 ^ k k ^ { - \gamma } d k \sim l ^ { 1 - \gamma } \quad \text { a n d } \quad \sum _ { k = 1 } ^ { K - 1 } k C ( k ) \sim i ^ { 2 - \gamma } .$  If the data are long-range power-law correlated with 0 < γ < 1, this term will dominate for large i, giving -  $\langle Y ^ 2 ( i ) \rangle \sim i ^ { 2 - \gamma } .$  (10)

Thus, the mean-square displacement hY 2 (i)i of the profile increases faster than linearly in i, which corresponds to superdiffusion. A similar approximation for  $F ^ { ( n ) } ( s )$  using Eq. (10) finally leads to

for large time scales s (see the appendix of [39] for an exact derivation for DFA1). Thus, comparing Eqs. (7) and (11), we find

$$F ^ { ( n ) } ( s ) \sim s ^ { 1 - \gamma / 2 }
\alpha = 1 - \gamma / 2 \quad \text { f o r } \quad 0 < \gamma < 1 .$$

(11) (12)

If the data are uncorrelated or short-range correlated  $[ C ( s )$  decays exponentially or  $\gamma > 1$  in Eq. (2)], the first term in Eq. (8) will dominate for large  $i ,$  and we find  $\langle Y ^ { 2 } ( i ) \rangle \sim i$  (corresponding to regular diffusion) and hence  $F ^ { ( n ) } ( s ) \sim s ^ { 1 / 2 }$ . Thus, the fluctuation exponent  $\alpha = 1 / 2$  indicates the absence of long-range correlations.

Practically, we can plot  $F ^ { ( n ) } ( s )$  as a function of  $s$  on double logarithmic scales to measure  $\alpha$  by a linear fit. For uncorrelated or short-range correlated data, we expect  $\alpha = 0 . 5$ , while  $\alpha > 0 . 5$  indicates long-range correlations. In this case we can determine the correlation exponent  $\gamma$  by measuring the fluctuation exponent  $\alpha .$  Figure 2 shows two examples for the application of the DFA method to long-range correlated data [Fig. 2(a,b)]. An example for uncorrelated artificial data [Fig. 2(c)] is also shown, confirming  $\alpha = 1 / 2$ .

<span id="page-3-0"></span>

|                       | 101 (a) α = 0.9                                                           |                                      |                | (d) α = 0.9                                                      | 10                   |
|-----------------------|---------------------------------------------------------------------------|--------------------------------------|----------------|------------------------------------------------------------------|----------------------|
| 10-                   |                                                                           |                                      |                |                                                                  | 10-                  |
| 10- 1/2 s (s) / (n) F | (b) α = 0.65                                                              |                                      |                | (e) α = 0.65                                                     | 1/2 s (s) / (n) Fmod |
|                       |                                                                           | ) α = 0.5 DFA4 (f) α = 0.5 DFA5 DFA6 | DFA1 DFA2 DFA3 |                                                                  |                      |
|                       | E E E D E F E E D E C O R E F E E E C C C C O P E D E S S E S E S E S E P |                                      |                | - E E E E E E E E E E E E E E E E E D E C C C C O P E S E D E    | 10                   |
|                       | YNAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAANA                               |                                      | ਹববব           | AAA AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA အ စ စ လစစ စ 44+ |                      |
|                       | 102 s 103 104 10                                                          |                                      |                | 5 101 102 s 103 104 105                                          |                      |

FIG. 2. Detrended Fluctuation Analysis (DFA) of long-range correlated data with (a,d)  $\gamma = 0 . 2$  ( $\alpha = 0 . 9$ ), (b,e)  $\gamma = 0 . 7 ~ ( \alpha = 0 . 6 5 ) ,$  and uncorrelated data (c,f) with  $\alpha = 0 . 5$ . The scaled common DFA fluctuation functions  $F ^ { ( n ) } ( s ) / s ^ { 1 / 2 }$  are plotted versus the time scale  $s$  in (a,b,c), while the corresponding modified DFA fluctuation functions  $F _ { \mathrm { m o d } } ^ { ( r o ) } ( s )$  are shown in (d,e,f). The symbols correspond to the different detrending orders n, DFA1 (✷), DFA2 (◦), DFA3 (△), DFA4 (▽), DFA5 (✸), and DFA6 (+). The artificial long-range correlated data have been generated by the Fourier transform method, see e. g. [36,40]. The deviations from scaling occurring in F(s) for small time scales s in parts (a,b,c) are drastically reduced by dividing by the correction function obtained from shuffled data in the parts (d,e,f). The results have been obtained by averaging over 100 artificial series of length N = 200, 000 for each part.

## III. RESULTS

## A. The Correction Function and an Modified Version of the DFA

Figures 2(a,b,c) show that small deviations from the scaling law Eq. (7), i. e. deviations from a straight line in the log-log plot, occur for small scales s. These deviations are intrinsic to the usual DFA method, since the scaling behavior is only approached asymptotically. The deviations limit the capability of DFA to determine the correct correlation behavior in very short records and in the regime of small s. DFA6, e. g., is only defined for s ≥ 8, and significant deviations from the scaling law (7) occur even up to  $s \approx 3 0$ . They will lead to an over-estimation of the fluctuation exponent  $\alpha ,$  if the regime of small  $s$  is used in a fitting procedure. Previously, an attempt has been made to improve the scaling by modifying the prefactor in the definition of F(s) in Eq. (6) [3], but it is valid for DFA1 only and it still contains some approximations. Here, we suggest a different approach, which can also be applied for higher order DFAs.

For long artificial series of uncorrelated  $( \alpha = 1 / 2 )$  and long-range correlated data (with  $\alpha = 0 . 9$  we have determined the deviations of  $F ^ { ( n ) } ( s )$  from the expected scaling behavior Eq. (7). Figure 3 shows the results for the correction function

K(n) α (s) = h[F h[F(n)(s (n) (s)]2 ′)]2i i 1/2 1/2 s s ′α α (for s ′ ≫ 1),

(13)

where, again,  $n$  denotes the DFA detrending order, and  $\langle \ldots \rangle$  denotes the average over different configurations. Practically,  $s ^ { \prime }$  has to be large  $( s ' > 5 0 )$ , but it must remain significantly smaller than the record length  $N$ ;  $s ' \approx N / 2 0$  seems to be a reasonable number. If we divide the DFA fluctuation functions  $F ( s )$  by the corresponding correction function  $K _ { \alpha } ^ { ( n ) } ( s )$  , the deviations from scaling for small  $s$  are eliminated. The crucial point is that the correction function  $K _ { \alpha } ^ { ( n ) } ( s )$  depends only weakly on  $\alpha$  (see

<span id="page-4-0"></span>Fig. 3). Therefore, practically, the correction function for uncorrelated data,  $K _ { 1 } ^ { ( n ) } ( s )$ , can be used in all cases.  $K _ { 1 } ^ { ( n ) } ( s )$  can be obtained most easily by analyzing the corresponding shuffled data, where all long-range correlations have been destroyed by randomly shuffling the record of measurements.

|     | ) s | මම |
|-----|-----|----|
|     | (   |    |
| (n) |     |    |
| Kα  |     |    |

101 s 102 103

FIG. 3. The DFA correction functions  $K _ \alpha ^ { ( n ) } ( s )$  for uncorrelated data  $( \alpha = 1 / 2$ , small filled symbols) and for long-range correlated data  $( \alpha = 0 . 9$ , large open symbols) are shown versus  $s$ . The symbols correspond to the different detrending orders of DFA (see Fig. 2 for the definition) and the functions are shifted by multiples of 1.3. The dashed lines indicate the asymptotic behavior. K (n) α (s) → 1. In the numerical procedure,  $K _ { \alpha } ^ { ( n ) } ( s )$  has been obtained by averaging over  $1 0 0$  artificial series of length  $N =$  200, 000. The long-range correlated series have been generated by the method of Fourier transform, see e. g. [36,40].

Thus, in order to improve the scaling of the DFA fluctuations on short scales s, we suggest to divide  $F ^ { ( n ) } ( s )$  by  $K _ { 1 } ^ { ( n ) } ( s )$  to obtain the modified fluctuation function

F (n) mod(s) = F K (n) 1/2 (n) (s) (s) = F (n) (s) h[F h[F shuff (s shuff(s)]2i (n) (n) ′ )]2 i 1/2 s 1/2 s ′1/2 1/2 (for s ′ ≫ 1),

(14)

according to Eq. (13). Here,  $\langle [ F _ { \mathrm { s h u f f } } ^ { ( m ) } ( s ) ] ^ { 2 } \rangle ^ { 1 / 2 }$  denotes the usual DFA fluctuation function [defined in Eq. (6)] averaged over several configurations of shuffled data taken from the original record (xi) under consideration, and s ′ ≈ N/20, again.

In Fig. 2 the numerical results for  $F _ { \mathrm { m o d } } ^ { ( m ) } ( s )$  are compared to the common  $F ^ { ( n ) } ( s )$ . The improvement of the scaling behavior for small s can be seen clearly by comparing the right and left parts of the figure. Only very weak deviations from the expected power-law dependence remain for strong long-range correlations [for large α, see Fig. 2(d)]. The suggested modified method does only need additional computation time, but the programming effort is not significantly higher. Thus, it can easily be used in most applications. The improvement is very useful especially for short records or records that have to be split into shorter parts to eliminate problematic nonstationarities, since the small s regime can be included in the fitting range for the fluctuation exponent α.

Note that there is another advantage in dividing by the DFA fluctuation function for shuffled data: If the distribution of the x-values in the record is very broad, e. g. similar to a Levy distribution, and the second moment hx 2 i diverges, systematic deviations from the expected scaling behavior will occur already for uncorrelated data (see e. g. [41]). Since these deviation are not eliminated by shuffling the data, they will cancel out in F (n) mod(s). Thus, the modified DFA method indicates the correct correlation behavior also in presence of broadly distributed data, where the common DFA fails to distinguish long-range correlations from deviations caused by broad distributions.

## B. Determination of Crossovers

Frequently, the correlations of recorded data do not follow the same scaling law for all time scales s, but one or sometimes even more crossovers between different scaling regimes are observed. For example, the data might become uncorrelated on large time scales  $s > s _ { \times }$ . In such a case, it would be useful to extract the crossover time  $s _ { \times }$  from the data also by means of DFA. In order to do this, we have to investigate how crossovers in the correlation properties show up in the DFA fluctuation functions with different orders of detrending.

<span id="page-5-0"></span>Artificial time series with a well-defined crossover at  $s _ { \times }$  are most easily generated in a modified Fourier transform procedure: The power spectrum  $P ( f )$  of an uncorrelated random series is multiplied by  $( f / f _ { \times } ) ^ { - \beta }$  with  $\beta = 2 \alpha - 1$  for frequencies  $f > f _ { \times } = 1 / s _ { \times }$  only. The series obtained by inverse Fourier transform of this modified power spectrum exhibits power-law correlations on time scales  $s < s _ { \times }$  only, while the behavior becomes uncorrelated on larger time scales  $s > s _ { \times }$ . An inverse crossover with long-range correlations only for s > s× and uncorrelated behavior below s× is obtained in a similar way, if we multiply the power spectrum by  $( f / f _ { \times } ) ^ { - \beta }$  for low frequencies  $f < f _ { \times }$  only. Note that there is an alternative way to generate series with a crossover in the correlation behavior: We can divide the original long-range correlated series into segments of length  $s _ { \times }$  and shuffle the segments. This way, all correlations for  $s > s _ { \times }$  are destroyed, but the correlations within the segments, i. e. for s < s×, are preserved. With this method the crossover regime turns out to be much broader, so we use the Fourier transfrom method in this paper.

|                     | (a) α = 0.9  |                     |                    |                                 |           |
|---------------------|--------------|---------------------|--------------------|---------------------------------|-----------|
| 1/2 s (s) / 10- (n) |              | \$[ s _ x = 2 0 0\$ | \$\alpha = 0 . 5\$ |                                 | DFA DFA2  |
|                     |              |                     |                    |                                 | A DFA3    |
| Fmod 100            | (b) α = 0.65 |                     |                    | (d) \$\alpha = 0 . 5\$ α = 0.65 | DFA4 DFA5 |

$$1 0 ^ { - 2 }$$

$$\alpha = 0 . 5$$

101 102 s 103 104 105 101 102 s 103 104 105

FIG. 4. Modified DFA of artificial series with a crossover from long-range correlated behavior [(a):  $\gamma = 0 . 2 , \, \alpha = \, 0 . 9$  ; (b):  $\gamma = 0 . 7$ ,  $\alpha = 0 . 6 5 ]$  for  $s < s _ { \times } = 2 0 0$  to uncorrelated behavior for  $s > s _ { \times }$ . The scaled modified DFA fluctuation functions  $F _ { \mathrm { m o d } } ^ { ( n ) } ( s ) / s ^ { 1 / 2 }$  are plotted versus the time scale s for DFA1 to DFA5. In part (c) the results for data with an inverse crossover from uncorrelated behavior (for  $s < s _ { \times } = 2 0 0$  to long-range correlated behavior ( $\gamma = 0 . 2$  ,  $\alpha = 0 . 9$  for  $s > s _ { \times }$ ) are shown. For comparison, part (d) shows the usual DFA fluctuation functions F(s) for the artificial series already considered in part (b). The long-range correlated series with crossover have been generated by the modified Fourier transform method described in the text, and the results for 100 series of length N = 200, 000 have been averaged. The symbols correspond to the different orders of DFA (see Fig. 2 for the definition). The dotted fits in part (a) illustrate the procedure used to determine the observed position of the crossover s (3) × , while the dashed vertical lines indicate the real position of the crossover  $s _ { \times } = 2 0 0$ .

Figure 4 shows the results for the modified DFA fluctuation function F (n) mod(s), see Eqs. (6) and (14), for artificial data with a crossover in the correlation behavior. The crossover is clearly visible in the results, but it occurs at times s (n) × that depend on the detrending order n and that are different from the original s× used for the generation of the data. This systematic deviation is most significant in the DFAn with higher order detrending. It occurs independent of the values of the fluctuation exponents and independent of the direction of the crossover (from small to large exponents or vice versa).

The deviation of the crossovers is systematically investigated in Fig. 5, where the position of the original crossover s× used for the data generation is plotted versus the position of observed crossover s (n) × for DFA1 to DFA5. The plot can be used to determine the real crossover position  $s _ { \times }$  from the  $s _ { \times } ^ { ( n ) }$  estimated with the modified  $\mathrm { D F A } n$ . If several orders of DFA are used in this procedure, several estimates will be obtained which can be checked for consistency or used for an error approximation.

<span id="page-6-0"></span>103 crossover from s x  $\alpha = 0 . 8$  (small  $s$ ) to  $\_$  α = 0.5 (large s)

real crossover A3 102 103 (n) observed crossover s x

FIG. 5. Systematic investigation of the crossover detection with the modified DFA1 to DFA5. For artificial data with a crossover from long-range correlated behavior  $( \gamma = 0 . 4 , \, \alpha \, = \, 0 . 8 )$  for  $s \, < \, s _ { \times }$  to uncorrelated behavior for  $s > \, s _ { \times }$  the crossover times  $s _ { \times } ^ { ( n ) }$  have been determined from the intersection of linear fits done on both sides of the crossovers [as illustrated in Fig. 4(a)]. The original crossover time  $s _ { \times }$  is varied and plotted versus  $s _ { \times } ^ { ( n ) }$  for all five types of DFA. Note that the results also hold for inverse crossovers and for other values of  $\alpha$ , although the fitting procedure will be less accurate if  $\alpha$  is close to 0.5. They also hold for the usual DFA for  $s _ { \times } >$  200, since  $K _ { 1 } ^ { ( n ) } ( s ) \approx 1$  for large s. The dashed line corresponds to s (n) × = s×, and its position shows that the estimated crossovers are always larger than the real s×. The long-range correlated series with crossover have been generated by the modified Fourier transform method described in the text. For each point the results for 200 time series of length  $N = 1 0 0 , 0 0 0$  have been averaged, and the error bars have approximately the size of the symbols. The symbols correspond to the different orders of DFA (see Fig. 2 for the definition).

104 a

(s) (n) F c) cubic trend  $\alpha = 0 . 6 5$   $\alpha = 0 . 6 5$ 

(d) 4th order tr.

0.65

$$\alpha = 0 . 6 5$$

$$1 \, 0 ^ { - 6 }
1 0 ^ 1 \quad 1 0 ^ 2 \quad 1 0 ^ 3 \quad 1 0 ^ 4$$

$$1 0 ^ 1 \quad 1 0 ^ 2 \quad 1 0 ^ 3 \quad 1 0 ^ 4$$

<span id="page-7-0"></span>FIG. 6. Investigation of the trend elimination and detection capability of the conventional Fluctuation Analysis (FA, symbol −) and the (not modified) DFA1 to DFA5 for trends  $A x ^ { p }$  with integer powers  $p$ . For artificial long-range correlated data  $( \gamma = 0 . 7 , \, \alpha = 0 . 6 5 )$  with added (a) linear, (b) quadratic, (c) cubic, and (d) 4th order trends, the DFA fluctuation functions  $F ^ { ( n ) } ( s )$  are plotted versus the time scale  $s$  ( $A = 1 0 ^ 4$  ,  $p = 1 , 2 , 3 , 4 )$ . The trends are completely eliminated if  $n > p$ . This feature allows to determine the (integer) order  $p$  of the trends using DFA. For  $n \leq p$  the trends lead to an apparent crossover at high  $s$  values as discussed in the text. Only one series of length  $N = 1 0 0 , 0 0 0$  has been considered for each part of the figure. The symbols correspond to the different orders of DFA (see Fig. 2 for the definition).

## C. Monotonous Trends

Records from real measurements are often affected by trends, which have to be well distinguished from the intrinsic fluctuations of the system as discussed in Section 2. To investigate the effect of trends on the DFA fluctuation functions, we have generated artificial series  $( x _ { i } ^ { \prime } )$  with smooth monotonous trends by adding polynomials of different power  $p$  to the original record (xi) generated with the Fourier transform method:

 $x ' _ i = x _ i + A x ^ p \quad \text { w i t h } \quad x = i / N$ .

- (15)

Figure 6 shows the effect of trends of different (integer) order  $p$  on the FA and DFA fluctuation functions  $F ^ { ( n ) } ( s )$ . For the conventional Fluctuation Analysis (FA), the variance  $F _ s ^ 2 ( \nu )$  for segment  $\nu$  of scale length  $s$  is determined by the mean square deviation of the (non-detrended) profile Y (i), i. e. Eq. (5) is replaced by

$$F _ s ^ 2 ( \nu ) = [ Y ( \nu s ) - Y ( \nu s - s + 1 ) ] ^ 2 .$$

(16)

|                 |                       | rend 102 x |      |      | (b) trend 104 x 1.2 |                             |
|-----------------|-----------------------|------------|------|------|---------------------|-----------------------------|
|                 |                       |            | FA   | DFA1 |                     |                             |
| 10              |                       |            | DFA2 | DFA3 | α = 0.65            |                             |
|                 |                       |            | DFA4 | DFA5 |                     |                             |
| 1/2 (c) u s     |                       |            |      |      | (d)                 |                             |
|                 | (s) / trend 106 x 1.2 |            |      |      | trend 104 x 0.2     |                             |
| (n) Fmod        |                       |            |      |      | α = 0.65            | FA DFA1 DFA2 DFA3 DFA4 DFA5 |
| 102 (e)         |                       |            |      |      | (f)                 |                             |
| trend 106 x 3.0 |                       |            |      |      |                     |                             |

101 102 s 103 104 10 5 101 102 s 103 104 105

FIG. 7. Investigation of the trend elimination and detection capability of the modified DFA1 to DFA5 for trends  $A x ^ { p }$  with non-integer powers  $p$ . For artificial long-range correlated data ( $\gamma = 0 . 7$ ,  $\alpha = 0 . 6 5$ ) with added trends (as listed in the figure), the scaled modified DFA fluctuation functions F (n) mod(s)/s1/2 are plotted versus the time scale s. As expected, the trends are best eliminated by the higher order DFAs, but an apparent crossover is still observed for large time scales s. The position of the crossover and the slopes of the curves above the crossover can be used to determine the strength  $A$  and the exponent  $p$  of the trends (see text). The results for  $1 0 0$  series of length  $N = 2 0 0 , 0 0 0$  have been averaged. The symbols are the same as in Fig. 6.

<span id="page-8-0"></span>This procedure leads to similar results as the DFA, but trends are not eliminated. In Fig. 6 the strong trends completely conceal the long-range correlations of the time series. The slope  $\alpha _ { \mathrm { t r e n d } } = 1$  is observed, which is the maximum for the FA, characteristic of strong trends (or non-stationary time series). For the DFA, the trends in the data can lead to an artificial crossover in the scaling behavior of F (n) (s), i. e. the slope α is increased for large time scales s. The position of this artificial crossover depends on the strength A and the power p of the trend. Evidently, no artificial crossover is observed, if the detrending order n is larger than  $p$ . Thus, the order  $p$  of the trends in the data can be determined easily by applying the different  $\mathrm { D F A } n$ . If  $p$  is larger than  $n$ , an artificial crossover is observed, and the slope  $\alpha _ { \mathrm { t r e n d } }$  in the large  $s$  regime strongly depends on  $n$ . Thus, the artificial crossover can be clearly distinguished from real crossovers in the correlation behavior, which would result in identical slopes α and rather similar crossover positions for all detrending orders n (see Fig. 4).

Figure 7 shows the same type of results as Figs. 6, but for the modified DFA and for trends  $A x ^ { p }$  with non-integer power  $p .$  Here, strong trends are not completely eliminated by the DFA and can dominate the behavior of the fluctuation functions on very large time scales s even if n > p. If the trends are not too weak [as for the DFA5 in Fig. 7(a)] or too strong [as for the DFA1 in Fig. 7(c,e,f)] an artificial crossover occurs. The positions of the artificial crossover and the slopes  $\alpha _ { \mathrm { t r e n d } } ^ { ( n ) }$  in the large  $s$  regime can be used to determine the trend parameters A and p. Two main rules can be deduced from the results shown in Fig. 7, and we have confirmed these rules also for other parameters α, A and p: (i) If a trend-related crossover is observed and the detrending order  $n$  is sufficiently small  $( n < p + 0 . 5 )$ , the position of the artificial crossover depends only on  $A ,$  but not on  $p$  or  $\alpha$  [compare Figs. 7(c,e,f)]. This permits to determine the strength A of the trend for real data by comparison to the results for artificial data with known trend strength [see Figs. 7(a,b,c)]. (ii) If a trend-related crossover is observed, the slope α trend for large s (above (n) this crossover) is the minimum of  $n + 1$  and  $p + 1 . 5$  [see Fig. 7(c,d,e)]. This permits to determine the order  $p$  of the trend, if  $n$  is chosen sufficiently large. The combination of both rules allows to determine A and p if the trend is strong enough and several appropriate DFA orders n are employed. Note that the high order DFAs tend to become numerically unstable on small scales s for very strong trends and weak fluctuations [see DFA7 for s < 30 in Fig. 7(c,e,f)].

1/2 s (s) / Fmod(3) .65 0.04 = 0.08 .16

a) f x = 0.001 (b) 101 102 s 103 104 105 101 102 s 103 104 105

FIG. 8. Modified DFA of long-range correlated random data  $( \alpha = 0 . 6 5 ,$  unit variance) with additional oscillatory trends  $A \sin ( 2 \pi i f )$  of different frequencies  $f ,$  (a)  $f = 0 . 1$  and (b)  $f = 0 . 0 0 1$ , and intensities  $A$  ranging from  $A = 0 . 0 2$  to  $A = 2 . 5 6$ . The modified DFA fluctuation functions  $F _ { \mathrm { m o d } } ^ { ( 3 ) } ( s )$  are plotted versus the time scale  $s .$  For other orders of the DFA we get similar results. Only for strong oscillatory trends the expected scaling behavior  $F _ { \mathrm { m o d } } ^ { ( r o ) } ( s ) \sim s ^ { 0 . 6 5 }$  is disturbed. This shows that DFA is quite robust against oscillatory trends, especially against those with rather high frequencies. The results for  $1 0 0$  series of length  $N = 2 0 0 , 0 0 0$  have been averaged for each curve.

## D. Oscillatory Trends

Sometimes the trends superimposed on the records of real measurements are not monotonous. A quite common shape of trends is slow oscillatory behavior. It can be either rather periodic and regular, e. g. for the seasonal trend in temperature fluctuations, or rather irregular, e. g. for trends due to the southern oscillation (El Nino) effect. In both cases, the effects of the trends have to be distinguished from the intrinsic fluctuations of the system under consideration, and strong oscillatory trends can lead to a false determination of the correlation behavior. In particular, it is of great interest to know, how strong the oscillatory trends may become until they start to disturb the correlation analysis.

In order to investigate the effect of oscillatory trends on the results of the DFA, we have constructed artificial records of long-range correlated random numbers with superimposed oscillatory trends of different frequency and strength. The results for

<span id="page-9-0"></span>the modified DFA fluctuation function F (n) mod(s) are shown in Fig. 8. The figure shows that the DFA is more sensitive to slowly varying trends, while quickly oscillating trends disturb the scaling behavior of the results much less. Thus, for example, the seasonal trends in temperature records have to be removed prior to the analysis (e. g. by subtracting a daily mean temperature), while the modulating effect of the breathing does not significantly disturb the analysis of heartbeat records.

## Acknowledgments

This work has been supported by the Deutsche Forschungsgemeinschaft and the project ”KLIWA” of the Bayerische Landesamt f¨ur Wasserwirtschaft.

[1] Present address: Dipartimento de Fisica, Universidade Federal do Rio Grande de Norte, 59072-970 Natal, Brazil [2] C.-K. Peng, S.V. Buldyrev, S. Havlin, M. Simons, H.E. Stanley, A.L. Goldberger, Phys. Rev. E 49 (1994) 1685. [3] S.V. Buldyrev, A.L. Goldberger, S. Havlin, R.N. Mantegna, M.E. Matsa, C.-K. Peng, M. Simons, H.E. Stanley, Phys. Rev. E 51 (1995) 5084. [4] C.-K. Peng, S.V. Buldyrev, A.L. Goldberger, R.N. Mantegna, M. Simons, H.E. Stanley, Physica A 221 (1995) 180. [5] S.V. Buldyrev, N.V. Dokholyan, A.L. Goldberger, S. Havlin, C.-K. Peng, H.E. Stanley, G.M. Viswanathan, Physica A 249 (1998) 430. [6] C.-K. Peng, J. Mietus, J.M. Hausdorff, S. Havlin, H.E. Stanley, A.L. Goldberger, Phys. Rev. Lett. 70 (1993) 1343. [7] C.-K. Peng, S. Havlin, H.E. Stanley, A.L. Goldberger, Chaos 5 (1995) 82. [8] K.K.L. Ho, G.B. Moody, C.-K. Peng, J.E. Mietus, M.G. Larson, D. Levy, A.L. Goldberger, Circulation 96 (1997) 842. [9] G.M. Viswanatha, C.-K. Peng, H.E. Stanley, A.L. Goldberger, Phys. Rev. E 55 (1997) 845. [10] C.K. Peng, J.M. Hausdorff, S. Havlin, J.E. Mietus, H.E. Stanley, A.L. Goldberger, Physica A 249 (1998) 491. [11] Y. Ashkenazy, M. Lewkowicz, J. Levitan, S. Havlin, K. Saermark, H. Moelgaard, P.E.B. Thomsen, Fractals 7 (1999) 85. [12] H.E. Stanley, L.A.N. Amaral, A.L. Goldberger, S. Havlin, P.Ch. Ivanov, C.-K. Peng, Physica A 270, 309 (1999). [13] P.-A. Absil, R. Sepulchre, A. Bilge, P. Gerard, Physica A 272 (1999) 235. [14] P.C. Ivanov, A. Bunde, L.A.N. Amaral, S. Havlin, J. Fritsch-Yelle, R.M. Baevsky, H.E. Stanley, A.L. Goldberger, Europhys. Lett. 48 (1999) 594. [15] A. Bunde, S. Havlin, J.W. Kantelhardt, T. Penzel, J.-H. Peter, K. Voigt, Phys. Rev. Lett. 85 (2000) 3736. [16] S. Blesic, S. Milosevic, D. Stratimirovic, M. Ljubisavljevic, Physica A 268 (1999) 275. [17] S. Bahar, J.W. Kantelhardt, A. Neiman, H.H.A. Rego, D.F. Russell, L. Wilkens, A. Bunde, F. Moss (submitted, 2000). [18] J.M. Hausdorff, S.L. Mitchell, R. Firtion, C.-K. Peng, M.E. Cudkowicz, J.Y. Wei, A.L. Goldberger, J. Appl. Physiology 82 (1997) 262. [19] E. Koscielny-Bunde, H.E. Roman, A. Bunde, S. Havlin and H.-J. Schellnhuber, Phil. Mag. B 77 (1998) 1331. [20] E. Koscielny-Bunde, A. Bunde, S. Havlin, H.E. Roman, Y. Goldreich, and H.-J. Schellnhuber, Phys. Rev. Lett. 81 (1998) 729. [21] P. Talkner, R.O. Weber, Phys. Rev. E 62 (2000) 150. [22] K. Ivanova, M. Ausloos, Physica A 274 (1999) 349 [23] K. Ivanova, M. Ausloos, E.E. Clothiaux, T.P. Ackerman, Europhys. Lett. 52 (2000) 40. [24] Y.H. Liu, P. Cizeau, M. Meyer, C.-K. Peng, H.E. Stanley, Physica A 245 (1997) 437. [25] P. Cizeau, Y.H. Liu, M. Meyer, C.-K. Peng, H.E. Stanley, Physica A 245 (1997) 441. [26] M. Ausloos, N. Vandewalle, P. Boveroux, A. Minguet, K. Ivanova, Physica A 274 (1999) 229. [27] M. Ausloos, K. Ivanova, Physica A 286 (2000) 353. [28] J.W. Kantelhardt, R. Berkovits, S. Havlin, A. Bunde, Physica A 266 (1999) 461. [29] N. Vandewalle, M. Ausloos, M. Houssa, P.W. Mertens, M.M. Heyns, Appl. Phys. Lett. 74 (1999) 1579. [30] J.F. Muzy, E. Bacry, A. Arneodo, Phys. Rev. Lett. 67 (1991) 3515. [31] E. Bacry, J.F. Muzy, A. Arneodo, J. Stat. Phys. 70 (1993) 635. [32] J.F. Muzy, E. Bacry, A. Arneodo, Phys. Rev. E 47 (1993) 875. [33] M.F. Shlesinger, B.J. West, and J. Klafter, Phys. Rev. Lett. 58 (1987) 1100. [34] D. Ben-Avraham and S. Havlin, Diffusion and Reactions in Fractals and Disordered System (Cambridge University Press, 2000). [35] H.E. Hurst, R.P. Black, and Y.M. Simaika, Long-term storage. An experimental study (Constable, London, 1965). [36] J. Feder, Fractals (Plenum Press, New York, 1988). [37] U. Fano, Phys. Rev. 72 (1947) 26. [38] J.A. Barmes, D.W. Allan, Proc. IEEE 54 (1996) 176. [39] M.S. Taqqu, V. Teverovsky, and W. Willinger, Fractals 3 (1995) 785. [40] H.A. Makse, S. Havlin, M. Schwartz, and H.E. Stanley, Phys. Rev. E 53 (1996) 5445. [41] P. Levy, Calcul des probabilites (Gauthier-Villars, Paris, 1925), see also: R.N. Mantegna, H.E. Stanley, An Introduction to Econophysics (Cambridge University Press, 2000).
