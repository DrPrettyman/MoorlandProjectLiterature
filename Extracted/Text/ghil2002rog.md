---
key: ghil2002rog
title: "ADVANCED SPECTRAL METHODS FOR CLIMATIC TIME SERIES"
doi: 10.1029/2000rg000092
original_file: "ghil2002.pdf"
extracted_with: "marker-pdf, version 2.2.1 (--mode fast), 60s"
extracted: 2026-12-14
---
## TIME SERIES

M. Ghil,1,2 M. R. Allen,3 M. D. Dettinger,4 K. Ide,1 D. Kondrashov,1 M. E. Mann,5 A. W. Robertson,1,6 A. Saunders,1 Y. Tian,1,7 F. Varadi,1 and P. Yiou8

Received 28 August 2000; revised 3 July 2001; accepted 18 September 2001; published 13 September 2002.

[1] The analysis of univariate or multivariate time series provides crucial information to describe, understand, and predict climatic variability. The discovery and implementation of a number of novel methods for extracting useful information from time series has recently revitalized this classical field of study. Considerable progress has also been made in interpreting the information so obtained in terms of dynamical systems theory. In this review we describe the connections between time series analysis and nonlinear dynamics, discuss signal-to-noise enhancement, and present some of the novel methods for spectral analysis. The various steps, as well as the advantages and disadvantages of these methods, are illustrated by their application to an important

## CONTENTS

1. Introduction and Motivation ................... 1.1. Analysis in the time domain versus the spectral domain ........................... 1.2. Time series and nonlinear dynamics ....  
2. Enhancing the Signal-to-Noise (S/N) Ratio . . . 2.1. Motivation for singular spectrum analysis (SSA) ............................ 1 3 4 6 6

1 Department of Atmospheric Sciences and Institute of Geophysics and Planetary Physics, University of California, Los Angeles, Los Angeles, California, USA.

climatic time series, the Southern Oscillation Index. This index captures major features of interannual climate variability and is used extensively in its prediction. Regional and global sea surface temperature data sets are used to illustrate multivariate spectral methods. Open questions and further prospects conclude the review. INDEX TERMS: 1620 Climate dynamics (3309); 3220 Nonlinear dynamics; 4522 El Nin˜o; 9820 Techniques applicable in three or more fields; KEYWORDS: climate; dynamical systems; El Nin˜o; prediction; spectral analysis; time

2 Also at De´partement Terre-Atmosphe`re-Oce´an and Laboratoire de Me´te´orologie Dynamique, Ecole Normale Supe´rieure, Paris, France.

## series

Citation: M. Ghil, M. R. Allen, M. D. Dettinger, K. Ide, D. Kondrashov, M. E. Mann, A. W. Robertson, A. Saunders, Y. Tian, F. Varadi, and P. Yiou, Advanced spectral methods for climatic time series, Rev. Geophys., 40(1), 1003, doi:10.1029/2000RG000092, 2002.

3 Space Science and Technology Department, Rutherford Appleton Laboratory, Chilton, Didcot, England.

4 U.S. Geological Survey, San Diego, California, USA. 5 Department of Environmental Sciences, University of Virginia, Charlottesville, Virginia, USA. 6 Now at International Research Institute for Climate Prediction (IRI), Palisades, New York, USA. 7 Now at NASA Goddard Space Flight Center, Greenbelt, Maryland, USA. 8 Laboratoire des Sciences du Climat et de l’Environnement, UMR CEA-CNRS, Gif-sur-Yvette, France.

2.2. Decomposition and reconstruction ...... 7 2.3. Monte Carlo SSA ........................ 11 2.4. Multiscale SSA and wavelet analysis .... 13 3. Spectral Analysis Methods ..................... 16 3.1. Generalities and definitions ............. 16 3.2. Classical spectral estimates .............. 17 3.3. Maximum entropy method (MEM) ..... 18 3.4. Multitaper method (MTM) .............. 20 25 4. Multivariate Methods .......................... 4.1. Principal oscillation patterns (POPs) .... 26 4.2. Multichannel SSA (M-SSA) ............. 26 5. Summary and Perspectives ..................... 30 5.1. Summary ................................. 30 5.2. Implications for understanding .......... 32 5.3. Implications for prediction .............. 33 Appendix A: SSA, Spatial EOFs, and the Karhunen-Lo`ve e Theorems ........................... 34 A1. Spatial and temporal EOFs .............. 34 A2. Complementary windows for M-SSA .... 35

## 1. INTRODUCTION AND MOTIVATION

[2] A time series provides useful information about the physical, biological, or socioeconomic system that produced it. The purpose of time series analysis is to determine some of the system’s key properties by quan-

## TABLE 1. Glossary of the Principal Symbols®

| Symbol     | Definition                                                     | Method | Section  |
|------------|----------------------------------------------------------------|--------|----------|
| Ak (t)     | kth principal component (PC) of (X(t))                         | SSA    | 2.2      |
| \$A{}'()\$ | kth local PC of {X(t)} at time b                               | SSA    | 2.4      |
| A(t), An   | continuous- and discrete-time envelope function                | MTM    | 3.4      |
| A          | k th multichannel PC                                           | SSA    | 4.2      |
| a          | dilation factor of ((x) →  (x/a)                               | WLTs   | 2.4      |
| a1         | lag-one autoregression coefficient                             | SSA    | 2.3      |
| {aj}       | true regression coefficients with order M                      |        | 1        |
| (a)        | estimates of a_ j with order M’                                | MEM    | 3.3      |
| B. B (f0)  | true and estimated amplitude of oscillation (at frequency f_0) | MTM    | 3.4      |
| B, B,      | true and estimated dynamics matrix (with lag \tau)             | POP    | 4.1      |
| b          | translation of (x) → (x - b)                                   | WLTs   | 2.4      |
| bk (f)     | weighting function                                             | MTM    | 3.4      |
|            | covariance of surrogate data for {X(t)}                        | SSA    | 2.3      |
|            | reduced covariance matrix                                      | SSA    | Appendix |
| C(7)       | lag-covariance matrix of {X(t)} with lag \tau                  | POP    | 4.1      |
|            | covariance of {X(t)} in the univariate case                    | SSA    | 2.2      |
| Cx         | grand covariance matrix in the multivariate case               | SSA    | 4.2      |
| D          | trajectory matrix of {X(t)} in the univariate case             |        | 2.2      |
|            | trajectory matrix of {X_{t(t)) in the multivariate case        | SSA    | 4.2      |
| d          | dimension of underlying attractor                              |        | 2.1      |
| (t)        | white noise vector in continuous time                          | POP    | 4.1      |
| E          | eigenvector matrix of Ck} or T k                               | SSA    | 4.2      |
| Fi         | right-hand sides of ODEs                                       |        | 2.1      |
| F(f)       | F test ratio                                                   | MTM    | 3.4      |
|            | frequency                                                      | SSA    | 2.3      |
|            | discrete sequence of frequencies                               | BT     | 3.2      |
| N          | Nyquist frequency                                              |        | 2.3      |
|            | Rayleigh frequency                                             | MTM    | 3.4      |
| Jo         | fixed frequency of pure sinusoid                               | MTM    | 3.4      |
| G(7)       | Green’s function associated with B at lag \tau                 | POP    | 4.1      |
| (g)        | smoothing weights for S_x(_k)                                  | BT     | 3.2      |
| I          | interval for dilations a                                       | WLTs   | 2.4      |
|            | time index                                                     | SSA    | 2.4      |
| i          | imaginary unit                                                 | BT     | 3.4      |
| K          | number of tapers                                               | MTM    | 3.4      |
|            | a set of indices used in reconstruction                        | SSA    | 2.2      |
| L          | number of channels                                             | POP    | 4.1      |
| M          | order of autoregression                                        |        | 1        |
| M          | embedding dimension                                            |        | 2.1      |
| M t        | window width                                                   | SSA    | 2.2      |
| M,         | normalization factor for R__t (t)                              | SSA    | 2.2      |
| M          | order of MEM                                                   | MEM    | 3.3      |
| N          | length of {X(nAt)}                                             |        | 1        |
| N          | length of {X(n\Delta t)), N' = N - M + 1                       |        | 2.1      |
| N          | normalization factor for T_x                                   | SSA    | 4.2      |
| P(f)       | cumulative power spectrum                                      |        | 3.1      |
| p          | integer bandwidth parameter                                    | MTM    | 3.4      |
| Q          | lag-zero covariance matrix of d\xi(t)                          | POP    | 4.1      |
| Rit (t)    | reconstructed component (RC) of (X(t) } for a set              | SSA    | 2.2      |
| Rink'(t)   | Jth local RC of (X(t)} at time b                               | SSA    | 2.4      |
| R          | k th multichannel RC                                           | SSA    | 4.2      |
| r          | lag-one autocorrelation                                        | SSA    | 2.3      |
| S(f)       | power spectrum of AR(1) process                                | SSA    | 2.3      |
| S0         | average of S(f)                                                | SSA    | 2.3      |
| S. S.      | true and estimated periodogram                                 | BT     | 3.2      |
| Sx(f)      | correlogram                                                    | BT     | 3.2      |
|            | direct and indirect estimate of S_{3 (f)                       | BT     | 3.2      |
| Sx(0), Sx( | true and estimated (by {â j}) power spectrum                   | BT     | 3.2      |
| S (f)      | estimated k th eigenspectrum                                   | MTM    | 3.4      |
| S. S. (    | high-resolution and adaptively weighted multitaper spectrum    | MTM    | 3.4      |
| Ta         | grand block matrix for covariances                             | SSA    | 4.2      |
| t          | continuous time (t\in R) or discrete time (t\in Z^+} )         |        | 1        |
| Ar         | sampling rate                                                  |        | 1        |

TABLE 1. (continued)

| Symbol              | Definition                                                                | Method | Section |
|---------------------|---------------------------------------------------------------------------|--------|---------|
| nt                  | discretely sampled time                                                   |        | 1       |
| U k (f)             | discrete Fourier transform of w_{k (t)                                    | MTM    | 3.4     |
| W                   | sliding-window length of wavelet                                          | SSA    | 2.4     |
| W (a, b)            | wavelet transform of {X(t)} using b-translated and a-dilated (((t – b)/a) | SSA    | 2.4     |
| _ (k)               | lag window for }_{x(f) with smoothing parameter µ                         | BT     | 3.2     |
| W m (k)             | Bartlett window for \$_{3(f) with window length m                         | BT     | 3.2     |
| \$w_{k}'(t)\$ {X(t) | k th taper                                                                | MTM    | 3.4     |
|                     | observed time series                                                      |        | 1       |
|                     | X (t)                                                                     |        | 1       |
|                     | pth-order differentiation of X(t) with respect to time t, d0X/dt p        |        | 1       |
| X ()} (i)           | univariate time series in t\in R or t\in Z^{*                             |        | 1       |
|                     | M-dimensional augmented vector of X(t)                                    |        | 2.1     |
| \$X_{0\$            | mean of {X(t)}                                                            | SSA    | 2.3     |
| X (t)               | reconstructed X(t)                                                        | WLTs   | 2.4     |
| X (t), (n)          | continuous- and discrete-time reconstructed signal                        | MTM    | 3.4     |
| (X(t))              | multivariate time series in t\in R or t\in Z^{+                           | POP    | 4.1     |
| (X)                 | multichannel augmented vector of {X(t)}                                   | SSA    | 4.2     |
| Y (f)               | discrete Fourier transform of {X(t)w_2k (t)}                              | MTM    | 3.4     |
|                     | time-scale ratio                                                          | SSA    | 2.4     |
| η(t)                | additive noise                                                            | MTM    | 3.4     |
| 0                   | explained contribution to variance                                        | MTM    | 3.4     |
| A. Ax __            | kth eigenvalue and eigenvalue matrix of C_{x                              | SSA    | 2.2     |
|                     | projection of C_k onto Ex                                                 | SSA    | 2.3     |
|                     | weight of kth taper                                                       | MTM    | 3.4     |
| v (1)               | number of degrees of freedom of spectrum                                  | MTM    | 3.4     |
|                     | random forcing                                                            |        | 1       |
| Pk. Ex o            | kth eigenvector and eigenvector matrix of C_{                             | SSA    | 2.2     |
|                     | variance of random forcing                                                |        | 1       |
|                     | characteristic delay time                                                 | SSA    | 2.3     |
| x (k), x (k) (x)    | true and estimated lag k autocorrelation function of X(t)                 | BT     | 3.2     |
|                     | mother wavelet of variable x                                              | WLTs   | 2.4     |
|                     | unexplained contribution to variance                                      | MTM    | 3.4     |

"Method and section number correspond to where the symbol appears first or is used differently from previous sections.

tifying certain features of the time series. These properties can then help understand the system’s behavior and predict its future.

[s] To illustrate the ideas and methods reviewed here, we shall turn to one of the best known climatic time series. This time series is made up of monthly values of the Southern Oscillation Index (SOI). It will be introduced in section 2.2 and is shown in Figure 2 there. [4] At this point we merely note that physical processes usually operate in continuous time. Most measurements, though, are done and recorded in discrete time. Thus the SOI time series, as well as most climatic and other geophysical time series, are available in discrete time.

## 1.1. Analysis in the Time Domain Versus the

## Spectral Domain

[s] Two basic approaches to time series analysis are associated with the time domain or the spectral domain. We present them at first in the linear context in which the physical sciences have operated for most of the last two centuries. In this context the physical system can be described by a linear ordinary differential equation

(ODE), or a system of such equations, subject to additive random forcing.

[s] It goes well beyond the scope of this review paper to introduce the concepts of random variables, stochastic processes, and stochastic differential equations. We refer the interested reader to Feller [1968, 1971] for the former two concepts and to Arnold [1974] and Schuss [1980] for the latter. Many of the standard books on classical spectral methods that are cited in sections 3.1 and 3.2 also contain good elementary introductions to stochastic processes in discrete and, sometimes, continuous time.

[7] We concentrate here on time series in discrete time and consider therefore first the simple case of a scalar, linear ordinary difference equation with random forcing,

$$X ( t + 1 ) = \sum _ { j = 1 } ^ { \infty } a _ j X ( t - M + j ) + \sigma \xi ( t ) .$$

Its constant coefficients  $a _ j$  determine the solutions  $X ( t )$  at discrete times  $t = 0 , 1 , \dots , n , \dots$  In (1) the random forcing \xi(t) is assumed to be white in time, i.e., uncor-

related from t to t  1, and Gaussian at each t, with constant variance equal to unity. In the Yule [1927] and Walker [1931] method for the time domain approach, one computes the coefficients  $a _ j$  and the variance  $\sigma ^ 2$  from a realization of  $X$  having length  $N , \{ X ( t ) : 1 \leq t \leq$  N }.

[8] This method is discussed further in section 3.3 below, where (1) is treated as an autoregressive (AR) process of order M, which we denote by AR(M). The notation used in the present paper is summarized in Table 1. The table lists the main symbols in alphabetical order and indicates the section where each symbol is introduced first. This facilitates the comparison between the methods we review, since the literature of each method tends to use its own notation.

[9] The spectral domain approach is motivated by the observation that the most regular, and hence predictable, behavior of a time series is to be periodic. This approach then proceeds to determine the periodic components embedded in the time series by computing the associated periods, amplitudes, and phases, in this order.

[10] The classical implementation of the spectral domain approach is based on the Bochner-Khinchin-Wiener theorem [Box and Jenkins, 1970], which states that the lag autocorrelation function of a time series and its spectral density are Fourier transforms of each other. Hannan’s [1960] introduction to this approach and its implementation excels by its brevity and clarity; the so-called Blackman-Tukey implementation is presented in section 3.2 below. We shall use here both the more mathematical term of spectral density and the term of power spectrum, often encountered in the scientific and engineering literature, according to whether the context is more theoretical or more applied.

[11] The remainder of this review is organized as follows. Section 2 deals mainly with signal-to-noise (S/N) ratio enhancement and introduces singular spectrum analysis (SSA) as an important and flexible tool for this enhancement. Connections between SSA and empirical orthogonal functions (EOFs) are outlined in Appendix A. Statistical tests for the reliability of SSA results are also discussed in this section, along with connections to wavelet analysis.

[12] In section 3 we present, in succession, three methods of spectral analysis: Fourier transform based, maximum entropy, and multitaper. Both sections 2 and 3 use the SOI time series for the purposes of illustrating the methods “in action.” In section 4 the multivariate extensions of the maximum entropy method and of single-channel SSA are introduced, and a few additional applications are mentioned or illustrated. The review concludes with a section on open questions, from the point of view of both the methodology and its applications.

revolution” in time series analysis. Irregularity in observed time series had traditionally been attributed to the above mentioned random “pumping” of a linear system by infinitely many (independent) degrees of freedom (DOF). In the 1960s and 1970s the scientific community found out that much of this irregularity could be generated by the nonlinear interaction of a few DOF [Lorenz, 1963; Smale, 1967; Ruelle and Takens, 1971]. This realization of the possibility of deterministic aperiodicity or “chaos” [Gleick, 1987] created quite a stir.

[14] The purpose of this review is to describe briefly some of the implications of this change in outlook for time series analysis, with a special emphasis on climatic time series. Many general aspects of nonlinear time series analysis are reviewed by Drazin and King [1992], Ott et al. [1994], and Abarbanel [1996]. We concentrate here on those aspects that deal with regularities and have proven most useful in studying climatic variability.

[15] A connection between deterministically chaotic time series and the nonlinear dynamics generating them was attempted fairly early in the young history of “chaos theory.” The basic idea was to consider specifically a scalar, or univariate, time series with apparently irregular behavior, generated by a deterministic or stochastic system. This time series could be exploited, so the thinking went, in order to ascertain, first, whether the underlying system has a finite number of DOF. An upper bound on this number would imply that the system is deterministic, rather than stochastic, in nature. Next, we might be able to verify that the observed irregularity arises from the fractal nature of the deterministic system’s invariant set, which would yield a fractional, rather than integer, value of this set’s dimension. Finally, one could maybe reconstruct the invariant set or even the equations governing the dynamics from the data.

[16] This ambitious program [Packard et al., 1980; Roux et al., 1980; Ruelle, 1981] relied essentially on the method of delays, based in turn on the Whitney [1936] embedding lemma and the Man˜´e [1981] and Takens [1981] theorems. We first describe an easy connection between a univariate and a multivariate time series.

[17] Let us assume that the univariate time series is the solution of a scalar nonlinear ODE of order p,  $X ^ { ( p ) } = G ( X ^ { ( p - 1 ) } , \dots , X ) .$  This scalar higher-dimensional equation is equivalent to the following system of first-order ODEs:

 $\dot { X } _ i = F _ i ( X _ 1 , \dots , X _ j , \dots , X _ p ) , \quad 1 \leq i , j \leq p ; \quad ( 3 )$  here  $\dot { X } \equiv d X / d t \equiv X ^ { ( 1 ) }$  and  $X ^ { ( p ) } \equiv d ^ { p } X / d t ^ { p }$ . It suffices to write  $X \equiv X _ 1 , X _ 1 = X _ 2 , \dots , X _ { p - 1 } = X _ p , X _ p = G ( X _ 1 , \dots , X _ p ) ,$ 

so that  $F _ { 1 } = X _ { 2 } , F _ { 2 } = X _ { 3 } , \ldots , F _ { p } = G .$  In other words, the successive derivatives of X(t) can be thought of as the components of a vector  $X \equiv ( X _ 1 , \dots , X _ p )$ . The

is called the phase space of the first-order system (3). The graph of this evolution in p is called an orbit or a trajectory of equation (3).

[18] Let us now change the point of view and consider system (3) for arbitrary right-hand sides  $F _ i ( \mathbf { X } )$ , rather than for the specific  $F _ { i }$  given by (4). Such an ODE system represents a fairly general description of a differentiable dynamical system in continuous time [Arnold, 1973, 1983]. We are interested at first in the case in which only a single time series  $\hat { X } ( t )$  is known, where  $\hat { X } =$   $X _ { i }$  for some fixed component  $i = i _ { 0 }$  or  $\hat { X }$  is some sufficiently smooth function of all the components Xi . For the solutions of such a system to be irregular, i.e., other than (asymptotically) steady or periodic, three or more DOF are necessary. Can one then go from (3) to (2) just as easily as in the opposite direction? The answer, in general is no; hence a slightly more sophisticated procedure needs to be applied.

[19] This procedure is called the method of delays, and it tries, in some sense, to imitate the Yule-Walker inference of (1) from the time series  $\{ X ( t ) : t = 1 , \dots ,$  N }. First of all, one acknowledges that the data X(t) are typically given at discrete times  $t = n \Delta t$  only. Next, one admits that it is hard to actually get the right-hand sides  $F _ { i }$  instead, one attempts to reconstruct the invariant set on which the solutions of (3) that satisfy certain constraints lie.

[20] In the case of conservative, Hamiltonian systems [Lichtenberg and Lieberman, 1992], there are typically unique solutions through every point in phase space. The irregularity in the solutions’ behavior is associated with the intricate structure of cantori [Wiggins, 1988], complicated sets of folded tori characterized by a given energy of the solutions lying on them. These cantori have, in particular, finite and fractional dimension, being self-similar fractals [Mandelbrot, 1982].

[21] Mathematically speaking, however, Hamiltonian systems are structurally unstable [Smale, 1967] in the function space of all differentiable dynamical systems. Physically speaking, on the other hand, “open” systems, in which energy is gained externally and dissipated internally, abound in nature. Therefore climatic time series, as well as most other time series from nature or the laboratory, are more likely to be generated by forced dissipative systems [Lorenz, 1963; Ghil and Childress, 1987, chapter 5]. The invariant sets associated with irregularity here are “strange attractors” [Ruelle and Takens, 1971], toward which all solutions tend asymptotically; that is, long-term irregular behavior in such systems is associated with these attractors. These objects are also fractal, although rigorous proofs to this effect have been much harder to give than in the case of Hamiltonian cantori [Guckenheimer and Holmes, 1983; Lasota and Mackey, 1994].

[22] Man˜´e [1981], Ruelle [1981], and Takens [1981] had the idea, developed further by Sauer et al. [1991], that a single observed time series  $\hat { X } ( t )$  (where  $\hat { X } = X _ { i _ { 0 } }$ 

or, more generally,  $\hat { X } = \phi ( X _ 1 ( t ) , \dots , X _ p ( t ) )$  could be used to reconstruct the attractor of a forced dissipative system. The basis for this reconstruction idea is essentially the fact that the solution that generates X(t) covers the attractor densely; that is, as time increases, this solution will pass arbitrarily close to any point on the attractor. Time series observed in the natural environment, however, have finite length and sampling rate, as well as significant measurement noise.

[23] The embedding idea has been applied therefore most successfully to time series generated numerically or by laboratory experiments in which sufficiently long series could be obtained and noise was controlled better than in nature. Broomhead and King [1986a], for instance, successfully applied SSA to the reconstruction of the Lorenz [1963] attractor. As we shall see, for climate and other geophysical time series, it might be possible to attain a more modest goal: to describe merely a “skeleton” of the attractor that is formed by a few robust periodic orbits.

[24] In the climate context, Lorenz [1969] had already pointed out a major stumbling block for applying the attractor reconstruction idea to large-scale atmospheric motions. While using more classical statistical methods, he showed that the recurrence time of sufficiently good analogs for weather maps was of the order of hundreds of years, at the spatial resolution of the observational network then available for the Northern Hemisphere.

[25] The next best target for demonstrating from an observed time series the deterministic cause of its irregularity was to show that the presumed system’s attractor had a finite and fractional dimension. Various dimensions, metric and topological, can be defined [Kaplan and Yorke, 1979; Farmer et al., 1983]; among them, the one that became the most popular, since easiest to compute, was the correlation dimension [Grassberger and Procaccia, 1983]. In several applications, its computation proved rather reliable and hence useful. Climatic time series, however, tended again to be rather too short and noisy for comfort (see, for instance, Ruelle [1990] and Ghil et al. [1991] for a review of this controversial topic).

[26] A more robust connection between classical spectral analysis and nonlinear dynamics seems to be provided by the concept of “ghost limit cycles.” The road to chaos [Eckmann, 1981] proceeds from stable equilibria, or fixed points, through stable periodic solutions, or limit cycles, and on through quasiperiodic solutions lying on tori, to strange attractors. The fixed points and limit cycles are road posts on this highway from the simple to the complex. That is, even after having lost their stability to successively more complex and realistic solutions, these simple attractors still play a role in the observed spatial patterns and the time series generated by the system.

[27]A “ghost fixed point” is a fixed point that has become unstable in one or a few directions in phase space. Still, the system’s trajectories will linger near it for

Figure 1. Schematic diagram of a ghost limit cycle. Figure 1a is a perspective sketch of the limit cycle (bold curve) in a three-dimensional Euclidean space. Light solid curves indicate two distinct trajectories that approach the limit cycle in a direction in which it is stable and leave its neighborhood in an unstable direction. Figure 1b is a sketch of the projection of four representative trajectories (light curves) onto a Poincare´ section (i.e., a plane intersecting transversally the limit cycle) in a neighborhood of the limit cycle. The figure’s mutually perpendicular directions (bold lines) of stability (inward pointing arrows) and instability (outward pointing arrows) can form, in general, an arbitrary angle with each other. The shape of such a limit cycle need not be elliptic, as shown in the figure, except near the Hopf bifurcation point where it arises. Reprinted from Ghil and Yiou [1996] with permission of Springer-Verlag. extended time intervals [Legras and Ghil, 1985]. Likewise, a ghost limit cycle is a closed orbit that has become slightly unstable but is visited, again and again, by the system’s trajectories [Kimoto and Ghil, 1993].

[28] Consider the periodic solution shown in Figure 1a as embedded in Euclidean three-dimensional phase space. It is neutrally stable in the direction tangent to itself, while in the plane perpendicular to this tangent it is asymptotically stable in one direction and unstable in the other, as shown in the Poincare´ section of Figure 1b. In a multidimensional phase space it is plausible that the directions of stability are numerous or even infinite in number. The directions of instability, however, would still be few in number, for parameter values not too far from those at which the Hopf bifurcation that gave rise to the limit cycle in the first place occurs. Hence solutions of the full system would easily be attracted to this barely unstable limit cycle, follow it closely for one or a few turns, be ejected from its neighborhood, only to return later, again and again.

[29] The analogous picture for a ghost fixed point was illustrated in detail for an atmospheric model with 25 DOF by Legras and Ghil [1985; see also Ghil and Childress, 1987, Figures 6.12 and 6.18]. Thus the “ghosts” of fixed points and limit cycles leave their imprint on the system’s observed spatiotemporal behavior.

[30] The episodes during which the system trajectory circles near a ghost limit cycle result in nearly periodic segments of the time series and hence contribute to a spectral peak with that period. This concept was illustrated using 40 years of an atmospheric multivariate time series by Kimoto and Ghil [1993] for the so-called intraseasonal oscillations of the Northern Hemisphere [see also Ghil and Mo, 1991a]. We shall show in the subsequent sections of the present review, in particular

section 2.2, how this concept can be generalized to associate multiple spectral peaks with a robust skeleton of the attractor, as proposed by Vautard and Ghil [1989].

## 2. ENHANCING THE SIGNAL-TO-NOISE

## (S/N) RATIO

2.1. Motivation for Singular Spectrum Analysis (SSA)

[31] SSA is designed to extract information from short and noisy time series and thus provide insight into the unknown or only partially known dynamics of the underlying system that generated the series [Broomhead and King, 1986a; Fraedrich, 1986; Vautard and Ghil, 1989]. We outline here the method for univariate time series and generalize for multivariate ones in section 4.2.

[32] The analogies between SSA and spatial EOFs are summarized in Appendix A, along with the basis of both in the Karhunen-Loe`ve theory of random fields and of stationary random processes. Multichannel SSA (see section 4.2) is numerically analogous to the extended EOF (EEOF) algorithm of Weare and Nasstrom [1982]. The two different names arise from the origin of the former in the dynamical systems analysis of univariate time series, while the latter had its origins in the principal component analysis of meteorological fields. The two approaches lead to different methods for the choice of key parameters, such as the fixed or variable window width, and hence to differences in the way of interpreting results.

[33] The starting point of SSA is to embed a time series  $\{ X ( t ) : t = 1 , \dots , N \}$  in a vector space of dimension M, i.e., to represent it as a trajectory in the phase space of the hypothetical system that generated {X(t)}. In concrete terms this is equivalent to representing the behavior of the system by a succession of overlapping “views” of the series through a sliding M-point window.

[34] Let us assume, for the moment, that X(t) is an observable function X(t) of a noise-free system’s dependent variables  $X _ i ( t )$ , as defined in (4), and that the function  $\phi$  that maps the  $p$  variables  $\{ X _ { i } ( t ) : i = 1 , \ldots ,$   $p \}$  into the single variable  $X ( t )$  has certain properties that make it generic in the dynamical systems sense of Smale [1967]. Assume, moreover, that M  2d  1, where d is the dimension of the underlying attractor on which the system evolves, and that d is known and finite. If so, then the representation of the system in the “delay coordinates” described in (5) below will share key topological properties with a representation in any coordinate system. This is a consequence of Whitney’s [1936] embedding lemma and indicates the potential value of SSA in the qualitative analysis of the dynamics of nonlinear systems [Broomhead and King, 1986a, 1986b; Sauer et al., 1991]. The quantitative interpretation of SSA results in terms of attractor dimensions is fraught with difficulties, however, as pointed out by a number of authors [Broomhead et al., 1987; Vautard and Ghil, 1989; Palus˘ and Dvor˘a´k, 1992].

[ss] We therefore use SSA here mainly (1) for dataadaptive signal-to-noise (S/N) enhancement and associated data compression and (2) to find the attractor's skeleton, given by its least unstable limit cycles (see again Figure 1 above). The embedding procedure applied to do so constructs a sequence {X(t)} of Mdimensional vectors from the original time series X, by using lagged copies of the scalar data  $\{ X ( t ) : 1 \leq t \leq$  N},

 $\widetilde { \mathbf { X } } ( t ) = ( X ( t ) , X ( t + 1 ) , \ldots , X ( t + M - 1 ) ) ; \quad ( 5 )$  the vectors  $\bar { \mathbf { X } } ( t )$  are indexed by  $t = 1 , \dots , N '$ , where  $N '$   $= N - M + 1 .$ 

[s6] SSA allows one to unravel the information embedded in the delay-coordinate phase space by decomposing the sequence of augmented vectors thus obtained into elementary patterns of behavior. It does so by providing data-adaptive filters that help separate the time series into components that are statistically independent, at zero lag, in the augmented vector space of interest. These components can be classified essentially into trends, oscillatory patterns, and noise. As we shall see, it is an important feature of SSA that the trends need not be linear and that the oscillations can be amplitude and phase modulated.

[37] SSA has been applied extensively to the study of climate variability, as well as to other areas in the physical and life sciences. The climatic applications include the analysis of paleoclimatic time series [Vautard and Ghil, 1989; Yiou et al., 1994, 1995], interdecadal climate variability [Ghil and Vautard, 1991; Allen and Smith, 1994; Plaut et al., 1995; Robertson and Mechoso, 1998], as well as interannual [Rasmusson et al., 1990; Keppenne and Ghil, 1992] and intraseasonal [Ghil and Mo, 1991a, 1991b] oscillations. SSA algorithms and their properties have been investigated further by Penland et al. [1991], Allen [1992], Vautard et al. [1992], and Yiou et al. [2000]. The SSA Toolkit first documented by Dettinger et al. [1995a] was built, largely but not exclusively, around this technique.

## 2.2. Decomposition and Reconstruction

[s] In this section we illustrate the fundamental SSA formulae with the classical example of a climatic time series, the Southern Oscillation Index (SOI). SOI is a climatic index connected with the recurring El Niño conditions in the tropical Pacific. It is defined usually as the difference between the monthly means of the sea level pressures at Tahiti and at Darwin (Australia). We use this definition and the monthly data given in the archive http://tao.atmos.washington.edu/pacs/additional analyses/soi.html.

[39] The SOI data in this archive are based on the time series at each of the two stations being deseasonalized and normalized [Ropelewski and Jones, 1987]. The seasonal cycle is removed by subtracting the average of the values for each calendar month over a reference

| 1940         | 1950 | 1960 | 1970 | 1980 | 1990 | 2000 |
|--------------|------|------|------|------|------|------|
| Time (years) |      |      |      |      |      |      |

Figure 2. Variations of the Southern Oscillation Index (SOI) between January 1942 and June 1999. Time on the abscissa is in calendar years, and SOI on the ordinate is normalized by its standard deviation.

interval, in this case 1951–1980. The residues from this operation, called monthly anomalies in the climatological literature, are then normalized with respect to the standard deviation computed over the same interval.

[40] The archived SOI data for 1866-1997 are from the Climate Research Unit of the University of East Anglia, and those for 1998–1999 are from the Climate Prediction Center of the U.S. National Centers for Environmental Prediction (NCEP). They are obtained by taking the difference between the anomalies at Tahiti and those at Darwin and dividing by the standard deviation of this difference over the same 30-year reference interval. The time interval we consider here goes from January 1942 to June 1999, during which no observations are missing at either station; this yields N = 690 raw data points. Note that this raw SOI time series is centered and normalized over the reference interval 1951– 1980, but not over the entire interval of interest. We show in Figure 2 the SOI obtained from this raw data set. It actually has mean –0.0761 and standard deviation equal to 1.0677. All subsequent figures, however, use a version of the series that has been correctly centered over the interval January 1942 to June 1999.

[41] SSA is based on calculating the principal directions of extension of the sequence of augmented vectors  $\{ \bar { \mathbf { X } } ( t ) : t \ = \ 1 , \ \ldots , \ N ^ { \prime } \}$  in phase space. The  $M \times M$  covariance matrix  $\mathbf { C } _ X$  can be estimated directly from the data as a Toeplitz matrix with constant diagonals; that is, its entries  $c _ { i j }$  depend only on the lag  $| i - j |$  [cf. Vautard and Ghil, 1989]:

\$1 00.0

The eigenelements  $\{ ( \lambda _ k , \rho _ k ) : k = 1 , \dots , M \}$  of  $\mathbf { C } _ X$  are

then obtained by solving

C\_\_k=\_i\_k. (7) 10

The eigenvalue  $\lambda _ k$  equals the partial variance in the direction  $\rho _ k$ , and the sum of the  $\lambda _ k$ , i.e., the trace of  $\mathbf { C } _ X$ , gives the total variance of the original time series X(t).

[1z] An equivalent formulation of (7), which will prove useful further on, is given by forming the M × M matrix  $\mathbf { E } _ X$  that has the eigenvectors  $\rho _ { k }$  as its columns and the diagonal matrix  $\Lambda _ { X }$  whose elements are the eigenvalues  $\lambda _ k$ , in decreasing order:

## EC 1E = A.

100

## (8)

here  $\mathbf { E } _ X ^ { V }$  is the transpose of  $\mathbf { E } _ X$ . Each eigenvalue  $\lambda _ k$  gives the degree of extension, and hence the variance, of the time series in the direction of the orthogonal eigenvector Pk. [1s] A slightly different approach to computing the eigenelements of C\_{x was originally proposed by Broomhead and King [1986al. They constructed the  $N ^ { \prime } \times M$  trajectory matrix D that has the N’ augmented vectors X(t) as its rows and used singular-value decomposition (SVD) [see, for instance, Golub and Van Loan, 1996] of

$$\mathbf { C } _ X = \frac { 1 } { N ' } \mathbf { D } ^ ! \mathbf { D } ^ 4 \mathbf { D } ^ 4 \mathbf { D } ^ 4 \mathbf { D }$$

to obtain the square roots of \lambda2. The latter are called the singular values of D and have given SSA its name.

[44] Allen and Smith [1996] and Ghil and Taricco [1997] have discussed the similarities and differences between the approaches of Broomhead and King [1986a] and Vautard and Ghil [1989] in computing the eigenelements associated in SSA with a given time series X(t). Both the Toeplitz estimate (6) and the SVD estimate (9) lead to a symmetric covariance matrix C\_{. In addition, the eigenvectors  $_ { \rho _ { k } }$  of a Toeplitz matrix are necessarily odd and even, like the sines and cosines of classical Fourier analysis. The Toeplitz approach has the advantage of better noise reduction when applied to short time series, as compared with the SVD approach. This advantage comes at the price of a slightly larger bias when the time series is strongly nonstationary over the interval of observation 1 = t = N [Allen, 1992]. Such biasversus-variance trade-offs are common in estimation problems.

[1s] To obtain S/N separation, one plots the eigenvalue spectrum illustrated in Figure 3. In this plot an initial plateau that contains most of the signal is separated by a steep slope from the noise; the latter is characterized by much lower values that form a flat floor or a mild slope [Kumaresan and Tufts, 1980; Pike et al., 1984; Vautard and Ghil, 1989].

[46] As the  $M \times M$  matrix  $\mathbf { C } _ X$  is symmetric, standard algorithms [Press et al., 1988] will perform its spectral decomposition efficiently, as long as M is not too large. The choice of M is based on a trade-off between two considerations: quantity of information extracted versus the degree of statistical confidence in that information.

| 10     | 10 | 20 | 30 | 40 | 50 | 60 |
|--------|----|----|----|----|----|----|
| Rank K |    |    |    |    |    |    |

Figure 3. Singular spectrum of the SOI time series. The eigenvalues are plotted, as usual, in decreasing order. The embedding dimension for Figures 3-7 is M = 60, which represents a time window of 5 years. The error bars are based on the default option of the singular spectrum analysis (SSA) multitaper method (MTM) Toolkit (http://www.atmos.ucla.edu/tcd/ssa/). This option uses the ad hoc estimate of vari- (9) ance  $\sigma _ { k }$  of an eigenvalue  $\lambda _ { k }$  given by  $\sigma _ { k } = \ ( 2 / \hat { N } ) \lambda _ { k } .$  The key element of this estimate is the number N of independent degrees of freedom (DOF) in the time series. Vautard and Ghil [1989], who first proposed this estimate in SSA, used  $\hat { N } = N ,$  which is very optimistic, while Ghil and  $M o$  [1991a] used  $\hat { N } =$  N/M, which is too conservative. The Toolkit's current Version 4.0, following  $U n a l \, a n d \ G h i l$  [1995], uses  $\hat { N } = N / \kappa \tau ,$  where  $\tau$  is the time series’ estimated decorrelation time (see equations (15) and (16)) and  $\kappa$  is an empirical constant,  $\kappa = 1 . 5$ .

The former requires as wide a window as possible, i.e., a large M, while the latter requires as many repetitions of the features of interest as possible, i.e., as large a ratio N/M as possible. The choice of M = 60 in Figure 3 allows us to capture periodicities as long as 5 years, since  $\Delta t = 1$  month, and thus the dimensional window width is  $M \Delta t = 5$  years; on the other hand,  $N / M \equiv 1 1$  is fairly safe, and the diagonalization of C\_{ for this moderate value of M does not introduce large numerical errors either.

[47] In Figure 3, there is a clear grouping of the first five eigenvalues, followed by a very steep slope of three additional eigenvalues. The latter are well separated from the first five, as well as from the remaining 52 eigenvalues, which form the mildly sloping and flattening out "tail” of the SSA spectrum.

[4s] The S/N separation obtained by merely inspecting the slope break in a "scree diagram” of eigenvalues  $\lambda _ k$  or singular values  $\lambda _ k ^ { 1 / 2 }$  versus  $k$  works well when the intrinsic noise that perturbs the underlying deterministic system and the extrinsic noise that affects the observations are both white, i.e., uncorrelated from one time step to the next (see definition of \xi(t) in equation (1)). This rudimentary separation works less well when either

0.3

2

Lag (months)

| 10 10 | mmmmy M |      |                   |      |      |      |
|-------|---------|------|-------------------|------|------|------|
|       | 1950    | 1960 | 1970 Time (years) | 1980 | 1990 | 2000 |

Figure 4. First five empirical orthogonal functions (EOFs) of the SOI time series. The leading four EOFs are grouped into two pairs, (1, 2) and (3, 4), in Figures 4a and 4b.

noise is red, i.e., when it is given by an AR(1) process (see section 3.3) or is otherwise correlated between time steps [Vautard and Ghil, 1989]. The difficulties that arise with correlated noise led Allen [1992] and Allen and Smith [1994] to develop Monte Carlo SSA (see section 2.3).

[49] When the noise properties can be estimated reliably from the available data, the application of a socalled “prewhitening operator” can significantly enhance the signal separation capabilities of SSA [Allen and Smith, 1997]. The idea is to preprocess the time series itself or, equivalently but often more efficiently, the lag covariance matrix CX, such that the noise becomes uncorrelated in this new representation. SSA is then performed on the transformed data or covariance matrix and the results are transformed back to the original representation for inspection.

[50] By analogy with the meteorological literature, the eigenvectors  $\rho _ { k }$  of the lag covariance matrix  $\mathbf { C } _ X$  have been called empirical orthogonal functions (EOFs) [see Preisendorfer, 1988, and references therein] by Fraedrich [1986] and by Vautard and Ghil [1989]. The EOFs corresponding to the first five eigenvalues are shown in Figure 4. Note that the two EOFs in each one of the two leading pairs, i.e., EOFs 1 and 2 (Figure 4a) as well as EOFs 3 and 4 (Figure 4b), are in quadrature and that each pair of EOFs corresponds in Figure 3 to a pair of eigenvalues that are approximately equal and whose error bars overlap. Vautard and Ghil [1989] argued that subject to certain statistical significance tests discussed further below, such pairs correspond to the nonlinear counterpart of a sine-cosine pair in the standard Fourier analysis of linear problems.

[51] In the terminology of section 1 here, such a pair gives a handy representation of a ghost limit cycle. The advantage over sines and cosines is that the EOFs

Figure 5. First five principal components (PCs) of the SOI time series. Note phase quadrature in Figures 5a and 5b. The maximal cross correlation in Figure 5a is reached when PC-2 leads PC-1 by 10 months and equals 0.89. In Figure 5b the maximum cross correlation equals 0.71 and is obtained when PC-4 leads PC-3 by 9 months.

obtained from SSA are not necessarily harmonic functions and, being data adaptive, can capture highly anharmonic oscillation shapes. Indeed, relaxation oscillations [Van der Pol, 1940] and other types of nonlinear oscillations [Stoker, 1950], albeit purely periodic, are usually not sinusoidal; that is, they are anharmonic. Such nonlinear oscillations often require therefore the use of many harmonics or subharmonics of the fundamental period when carrying out classical Fourier analysis, while a single pair of SSA eigenmodes might suffice. Capturing the shape of an anharmonic oscillation, such as a seesaw or boxcar, albeit slightly rounded or smoothed, is easiest when the SSA window is exactly equal to the single period being analyzed.

[52] Projecting the time series onto each EOF yields the corresponding principal components (PCs) Ak:

$$A _ k ( t ) = \sum _ { i = 1 } ^ n X ( t + j - 1 ) \rho _ k ( j ) .$$

Figure 5 shows the variations of the five leading PCs. Again, the two PCs in each of the pairs (1, 2) and (3, 4) are in quadrature, two by two (see Figures 5a and 5b). They strongly suggest periodic variability at two different periods, of about 4 and 2 years, respectively. Substantial amplitude modulation at both periodicities is present, too.

[53] The fifth PC, shown in Figure 5c, contains both a long-term, highly nonlinear trend and an oscillatory component. We shall discuss the trend of the SOI series in connection with Figures 6b and 16a further below.

|      |      | Time (years) |      |      |      |      |
|------|------|--------------|------|------|------|------|
| 1940 | 1950 | 1960         | 1970 | 1980 | 1990 | 2000 |
| (a)  |      |              |      |      |      |      |

|                |      | SOI RC 1-4 |              | 1 - El Niño - La Niña |      |           |      |
|----------------|------|------------|--------------|-----------------------|------|-----------|------|
| 6 1940         | 1950 |            | 1960         | 1970                  | 1980 | 1990      | 2000 |
|                |      |            | Time (years) |                       |      |           |      |
| 1.0 (b) 0.5    |      |            |              |                       |      | filtered) |      |
| 0.0            |      |            |              |                       |      |           |      |
| -0.5 -1.0 1940 | 1950 |            | 1960         | 1970                  | 1980 | 1990      | 2000 |
| Time (years)   |      |            |              |                       |      |           |      |

Figure 6. Partial reconstructions of the SOI time series. Figure 6a is a reconstruction based on EOFs 1-4 (bold curve). The raw SOI series is shown as the light curve. El Niños (warm events) are shown as upward pointing arrows on the lower abscissa, while La Niñas (cold events) are shown as downward pointing arrows on the upper abscissa; the arrows are aligned with the January closest to the event maximum. Figure 6b shows the trend of reconstructed component (RC) number 5 (RC-5); see text for details.

is associated with a single EOF or several by combining the associated PCs:

here X is the set of EOFs on which the reconstruction is based. The values of the normalization factor  $M _ t$ , as well as of the lower and upper bound of summation  $L _ t$  and  $U _ t$ , differ between the central part of the time series and its end points [Ghil and Vautard, 1991; Vautard et al., 1992]:

$$( M _ t , L _ t , U _ t ) =$$

$$\left ( \frac { 1 } { t } , 1 , t \right ) , \quad 1 \leq t \leq M - 1 ,
\left ( \frac { 1 } { M } , 1 , M \right ) ,
M \leq t \leq N ' ,$$

$$\left ( \frac { 1 } { N - t + 1 } , t - N + M , M \right ) , \quad N ' + 1 \leq t \leq N .$$

[ss] The reconstructed components (RCs) have the property of capturing the phase of the time series in a well-defined least squares sense, so that  $X ( t )$  and  $R _ { \% } ( t )$  can be superimposed on the same timescale, 1 \leq t =N. This is an advantage of the RCs over the PCs, which have length N – M and do not contain direct phase information within the window width M.

[ss] No information is lost in the reconstruction process, since the sum of all individual RCs gives back the original time series. Partial reconstruction is illustrated in Figure 6 by summing the variability of PCs 1–4, associated with the two leading pairs of eigenelements; it is common to refer to such a reconstruction (equation (11)), with  $\Re = \{ 1 , 2 , 3 , 4 \}$  , as RCs 1-4. The portion of the SOI variability thus reconstructed contains 43% of the total variance. It captures the quasi-oscillatory behavior isolated by these two leading pairs, with its two distinct near-periodicities.

[s7] It is clear that the partial SOI reconstruction (bold curve in Figure 6a) is smooth and represents the essential part of the interannual variability in the monthly SOI data (thin curve). Each of the two pairs of RCs, 1–2 and 3–4, can be thought of as retracing a ghost limit cycle in the phase space of the tropical climate system. These two limit cycles can then be said to form the robust skeleton of the attractor. It is unlikely that a time series of a few hundred points, like the SOI or other typical climatic time series, will suffice to capture the attractor's fine structure [Vautard and Ghil, 1989].

[ss] This robust skeleton, however, provides sufficient information for most practical purposes. In particular, warm events (El Niños) and cold ones (La Niñas) over the eastern tropical Pacific are captured quite well, during the 57.5 years of record, as minima and maxima of the partially reconstructed SOI. We check this statement by comparing the bold curve in Figure 6a with the vertical arrows along the figure’s upper and lower abscissae.

[s9] These arrows correspond to strong (bold arrows) or moderate (light arrows) El Niño-Southern Oscillation (ENSO) events. The events are defined subjectively, calendar quarter by calendar quarter, from reanalyzed surface temperature data produced at NCEP and the U.K. Met. Office for the years 1950–1999 (see http:// www.cpc.noaa.gov/products/analysis\_monitoring/ensostuff/ ensoyears.html).

[s0] Large positive peaks in the partial SOI reconstruction, i.e., those that exceed one standard deviation, match the strong La Niñas quite well (downward pointing arrows on the upper abscissa). The only exceptions are the 1950 and 1971 cold events, which were of moderate strength, and the weak 1996 La Niña.

[s1] The same good match obtains between the large negative peaks in the figure’s bold curve, i.e., those that exceed one standard deviation, and the strong El Niños (upward pointing arrows on the lower abscissa). The only notable exception is the large peak in 1977–1978, (12) which was classified subjectively as a weak warm event.

The 1957–1958 and 1991–1992 events appear as moderate-size minima in the partial SOI reconstruction. They are included in the NCEP list as strong El Nin˜os for one (January–March 1958) or two (January–June 1992) seasons, but neither was strong during the second half of the calendar year. Thus the only discrepancies among the oscillatory part of the SOI, based on RCs 1– 4, and the subjective NCEP classification are in the intensities (moderate versus strong, or vice versa) of a few events.

[62] Earlier SSA results do support the present emphasis on the doubly periodic character of ENSO phenomena. They include the analyses of Rasmusson et al. [1990] for sea surface temperatures and near-surface zonal winds in the tropical Indo-Pacific belt, those of Keppenne and Ghil [1992] for a slightly different treatment of the SOI, as well as those of Jiang et al. [1995a] for sea surface temperatures and of Unal and Ghil [1995] for sea level heights in the tropical Pacific. In all these data sets and SSA analyses, a quasi-biennial and a lowerfrequency, quasi-quadrennial oscillatory pair were reliably identified among the leading SSA eigenelements.

[63] Shown in Figure 6b is also a filtered version of RC-5, which captures well the small but significant longterm trend of the SOI time series in Figure 2. To eliminate the oscillatory component apparent in PC-5 (Figure 5c), we applied SSA with the same 60-month window to the full RC-5. The two leading eigenmodes correspond to a pure trend, shown in Figure 6b, while the second eigenpair corresponds to a quasi-biennial oscillation (not shown). The SOI trend in Figure 6b agrees, up to a point, with the one captured by the multitaper reconstruction in section 3.4.2 (see Figure 16a there). Given the recent interest in the interdecadal variability of ENSO, we postpone further discussion of this result for the moment when its multitaper version is also in hand.

[64] Reliable S/N separation and identification of oscillatory pairs is not always as easy as in the case of interannual climate variability in the tropical Pacific. Global surface-air temperatures, for instance, present a considerably more difficult challenge for identifying interannual and interdecadal oscillations. Elsner and Tsonis’s [1991] excessive reliance on eigenvalue rank order as a criterion of significance in SSA has led to considerable confusion in this case [see Allen et al., 1992a, 1992b].

[65] Reliable identification of the true signal conveyed by a short, noisy time series and of the oscillatory components within this signal requires effective criteria for statistical significance, which are treated in the next section. Subject to these caveats, a clean signal, obtained by partial reconstruction over the correct set of indices , provides very useful information on the underlying system, which is often poorly or incompletely known.

[66] Such a signal can then be analyzed further, both visually and by using other spectral analysis tools that are described in section 3. The maximum entropy method (MEM), which we describe in section 3.3, works partic-

ularly well on signals so enhanced by SSA [Penland et al., 1991].

## 2.3. Monte Carlo SSA

[67] In the process of developing a methodology for applying SSA to climatic time series, a number of heuristic [Vautard and Ghil, 1989; Ghil and Mo, 1991a; Unal and Ghil, 1995] or Monte Carlo [Ghil and Vautard, 1991; Vautard et al., 1992] methods have been devised for S/N separation or the reliable identification of oscillatory pairs of eigenelements. They are all essentially attempts to discriminate between the significant signal as a whole, or individual pairs, and white noise, which has a flat spectrum. A more stringent “null hypothesis” [Allen, 1992] is that of red noise, since most climatic and other geophysical time series tend to have larger power at lower frequencies [Hasselmann, 1976; Mitchell, 1976; Ghil and Childress, 1987].

[68] For definiteness, we shall use here the term red noise exclusively in its narrow sense, of an AR(1) process given by (1) with  $M = 1$  and  $0 < a _ { 1 } < 1 ,$  as required by weak or wide-sense stationarity (see Appendix A for an exact definition). Other stochastic processes that have a continuous spectral density S(f) which decreases monotonically with frequency f will be called “warm colored.” [69] The power spectrum S( f ) of the AR(1) process is given by [e.g., Chatfield, 1984]

S f - S0 1  2r cos 2f/f 1  r  r 2 . (13) Here  $0 < S _ 0 < \infty$  is the average value of the power spectrum, related to the white-noise variance 2 in (1) by  $S _ 0 = \frac { \sigma ^ 2 } { 1 - r ^ 2 } , \quad ( 1 4 )$  while  $r$  is the lag-one autocorrelation,  $r = a _ { 1 } ,$  and the Nyquist frequency  $f _ { N } = 1 / ( 2 \Delta t )$  is the highest frequency that can be resolved for the sampling rate t. Note that in (1) and (5) we have used  $\Delta t = 1$  for simplicity and without loss of generality, since  $\Delta t$  can always be redefined as the time unit. It is useful at this point to recall, for clarity’s sake, that it is not necessary to do so. The characteristic decay timescale  of the AR(1) noise can be estimated by

$$\tau = - \frac { \Delta t } { 1 0 g r } . \quad ( 1 5 )$$

[70] In general, straightforward tests can be devised to compare a given time series with an idealized noise process: The continuous spectrum of such a process is known to have a particular shape, and if a particular feature of the data spectrum lies well above this theoretical noise spectrum, it is often considered to be statistically “significant.” A single realization of a noise process can, however, have a spectrum that differs greatly from the theoretical one, even when the number of data points is large. It is only the (suitably weighted)

average of such sample spectra over many realizations that will tend to the theoretical spectrum of the ideal noise process. Indeed, the Fourier transform of a single realization of a red-noise process can yield arbitrarily high peaks at arbitrarily low frequencies; such peaks could be attributed, quite erroneously, to periodic components.

[71] More stringent tests have to be used therefore to establish whether a time series can be distinguished from red noise or not. Allen [1992] devised such a test that compares the statistics of simulated red-noise time series with those of a given climatic time series. The principle of this test is implicit in some of Broomhead and King’s [1986a] ideas. The application of SSA in combination with this particular Monte Carlo test against red noise has become known as “Monte Carlo SSA” (MC-SSA) [see Allen and Smith, 1994, 1996].

[72] MC-SSA can be used, more generally, to establish whether a given time series can be distinguished from other well-defined processes. We only present here, for the sake of brevity and clarity, the original test against an AR(1) process. Allen [1992] proposes, in fact, to estimate the mean  $X _ 0$  of the process at the same time as the other parameters. We therefore rewrite (1) here for the particular case at hand as

 $X ( t ) = a _ 1 [ X ( t - 1 ) - X _ 0 ] + \sigma \xi ( t ) + X _ 0 ; \quad ( 1 6 )$  here, as in (1), (t) is a Gaussian-distributed white-noise process with zero mean and unit variance.

[73] When testing against the process (16), the first step in MC-SSA is to estimate the mean X0 and the coefficients  $a _ 1$  and  $\sigma$  from the time series  $X ( t )$  by using a maximum likelihood criterion. Allen and Smith [1996] provide low-bias estimators that are asymptotically unbiased in the limit of large N and close to unbiased for series whose length N is at least an order of magnitude longer than the decorrelation time  $\tau = - 1 / \log$  r. Cochrane and Orcutt [1949] have shown that when  is not very small relative to N, the use of a crude estimate for the mean X0, i.e., “centering” the time series first, can lead to severe biases in the subsequent estimation of a1. This is not the case for the SOI time series used here, as  $\tau \ll N$  for it. Hence we have used an SOI time series, based on the data in Figure 2, that has been centered.

[74] On the basis of estimated values  $\hat { X } _ 0$ ,  $\hat { a } _ 1$ , and  $\hat { \sigma }$  of these parameters, an ensemble of simulated red-noise data is generated and, for each realization, a covariance matrix  $\mathbf { C } _ R$  is computed. In the nonlinear dynamics literature, such simulated realizations of a noise process are often called surrogate data [Drazin and King, 1992; Ott et al., 1994].

[75] The covariance matrices of the surrogate data are then projected onto the eigenvector basis EX of the

original data by using (8) for their SVD,

$$\mathbf { \Lambda } _ R = \mathbf { E } _ X ^ t \mathbf { C } _ R \mathbf { E } _ X .$$

10 0.0 0.1 .3 Frequency (cycles/month) 0.5

Figure 7. Monte Carlo singular spectrum of the SOI time series. The diamonds indicate projections of the noise eigenvectors onto the data correlation matrix (see equation (17)); the lower and upper ticks on the error bars indicate the 5th and 95th noise percentiles. For each EOF, a characteristic frequency was estimated by maximizing its correlation with a sinusoid; therefore the frequency at which each diamond is plotted is just an average estimate. The frequencies in this figure and subsequent ones are given in cycles per month.

it is in (8). Instead,  $\Lambda _ { R }$  measures the resemblance of a given surrogate set with the original data set of interest. The degree of resemblance can be quantified by computing the statistics of the diagonal elements of  $\Lambda _ { R }$ . The statistical distribution of these elements, determined from the ensemble of Monte Carlo simulations, gives confidence intervals outside which a time series can be considered to be significantly different from a random realization of the process (16). For instance, if an eigenvalue  $\lambda _ { k }$  lies outside a  $9 0 \%$  noise percentile, then the red-noise null hypothesis for the associated EOF (and PC) can be rejected with this level of confidence. Otherwise, that particular SSA component of the time series cannot be considered as significantly different from red noise. Additional problems posed by the multiplicity of SSA eigenvalues and other finer points are also discussed by Allen [1992] and Allen and Smith [1996].

[77] As the next step in the analysis of our SOI time series, we apply an MC-SSA noise test to it. In order to enhance the readability of the diagrams for the SSA spectra in the presence of MC-SSA error bars, we associate a dominant frequency with each EOF detected by SSA, as suggested by Vautard et al. [1992], and plot in Figure 7 the eigenvalues (diamonds) versus frequency, following Allen and Smith [1996].

[78] Such a plot is often easier to interpret, with respect to the MC-SSA error bars, than plotting versus (17) the eigenvalue’s rank k as in Figure 3. Care needs to be exercised, however, since the dominant-frequency estimate may be ambiguous or uncertain, due to the possible anharmonicity of the EOFs, especially for low fre-

[76] Since (17) is not the SVD of the particular realization  $\mathbf { C } _ R$ , the matrix  $\Lambda _ R$  is not necessarily diagonal, as

quencies. This is patently the case for the fifth mode in Figures 3–5. This mode appears at zero frequency in Figure 7, while we know very well that it has a quasibiennial oscillatory component besides its capturing the SOI’s nonlinear trend.

[79] The error bars shown in Figure 7 for each EOF represent 90% of the range of variance found in the state-space direction defined by that EOF in an ensemble of 1000 red-noise realizations; that is, it denotes the interval between the 5th and 95th percentile. Hence eigenvalues lying outside this interval are relatively unlikely (at the 10% level) to be due merely to the rednoise process (equation (16)) against which they are being tested.

[so0] The high values in Figure 7 exhibit a significant quasi-biennial oscillation and an oscillatory component with a period of about 50 months. The low values near 1 cycle yr^{-1}\$ are due to the fact that the seasonal cycle has been removed prior to the analysis, and the consequent suppression of power near annual-cycle periods has not been taken into account in the noise parameter estimation. Allen and Smith [1996] recommend that as far as possible, seasonal cycles should not be removed prior to the analysis, but that their presence should be taken into account explicitly in the parameter estimation [see also Jiang et al., 1995a; Unal and Ghil, 1995]. This recommendation has to be weighted against two related considerations. First, the reliable identification of a given periodicity becomes harder as the number of periodicities to be estimated increases, and second, the seasonal cycle and its physical causes are fairly well known and understood.

[s1] The MC-SSA algorithm described above can be adapted to eliminate known periodic components and test the residual against noise. This adaptation can provide better insight into the dynamics captured by the data. Indeed, known periodicities, like orbital forcing on the Quaternary timescale or seasonal forcing on the intraseasonal-to-interannual one, often generate much of the variance at the lower frequencies manifest in a time series and alter the rest of the spectrum. Allen [1992] and Allen and Smith [1996] describe this refinement of MC-SSA which consists of restricting the projections given by (17) to the EOFs that do not account for known periodic behavior.

[sz] Monte Carlo simulation is a robust, flexible, and nonparametric approach to assessing the significance of individual eigenmodes in SSA. Since it can be computationally intensive, Allen and Smith [1996] suggest a much faster, albeit parametric alternative. In an appendix they also clarify the relationship between confidence intervals from MC-SSA and earlier heuristic approaches [e.g., Vautard and Ghil, 1989; Ghil and Mo, 1991a; Unal and Ghil, 1995].

[s3] MC-SSA provides, furthermore, the means of evaluating the significance of frequency separation between apparently distinct spectral peaks, without appealing to the application of additional spectral methods.

The associated "bandwidth” is 1/M and is discussed further in a multichannel context in section 4.2. Given the fact that the assignment of frequency to an eigenpair is not entirely unique (see discussion of the zero-frequency component in Figure 7), we still recommend the application of other spectral methods for the detailed study of spectral content, in addition to SSA and MC-SSA.

## 2.4. Multiscale SSA and Wavelet Analysis

[s4] Wavelet analysis has become a basic tool for the study of intermittent, complex, and self-similar signals, because it works as a mathematical microscope that can focus on a specific part of the signal to extract local structures and singularities [Strang, 1989; Meyer, 1992, 1993; Daubechies, 1992]. In climate dynamics [Meyers et al., 1993; Weng and Lau, 1994; Torrence and Compo, 1998], and geophysics [Kumar and Foufoula-Georgiou, 1997], wavelets have been used mostly to follow changes in frequency of one or more periodic signals. While SSA follows amplitude and phase modulation of a signal easily (see section 2.2, as well as Plaut and Vautard [1994] and Moron et al. [1998]), a narrow band of frequencies that vary in time, from one line in the band to another (see section 3.1), is captured typically by a single pair of SSA eigenmodes.

[ss] A wavelet transform requires the choice of an analyzing function or "mother wavelet" ( that has general admissibility properties [Meyer, 1992; Daubechies, 1992], as well as the more specific property of time and frequency localization; that is, \${ and its Fourier transform F¼ must decay rapidly outside a given interval. Functions ( based on a Gaussian, ự(x) = exp (-x^{2), first proposed in this context by Gabor [1946], possess the localization property even though they do not satisfy the admissibility condition that their integral over the real line R vanish [Delprat et al., 1992].

[ss] A \psi-wavelet transform W\_{0 in continuous time and frequency is simply a projection of a signal X(t), - \infty  $< t < \infty ,$  onto b-translated and a-dilated versions of  $\psi$ :  $W _ { \phi } ( a , b ) = \frac { 1 } { \sqrt { a } } \int _ { - \infty } ^ { \infty } X ( t ) d \psi \left ( \frac { t - b } { a } \right ) d t . \quad ( 1 8 )$ 

If most of ự is concentrated in the interval [-1, 1], say (up to a rescaling), then (18) is clearly an analysis of X in the interval  $[ b \ - \ a , \ b \ + \ a ]$ . Using the successive derivatives  $\psi ^ { ( n ) }$  of a given mother wavelet  $\psi$  in (18) is equivalent (up to a normalization factor) to a \psi analysis of the successive derivatives of the time series X; this is easy to see through an integration by parts.

[s7] The original signal, or a filtered version of it, can be reconstructed from the family of wavelet transforms. Hence for scale values a in an interval I, a reconstructed version  $X _ I$  of the signal  $X ( t )$  is

x0-A, F a.boe(ငြင်) ကြီး 00

TABLE 2. Analogy Between SSA and Wavelet Analysis

| Method                                       | SSA      | Wavelet Transform                                    |
|----------------------------------------------|----------|------------------------------------------------------|
| Analyzing function Basic facts Decomposition | EOF pk   | mother wavelet chosen a priori 5 X(t) ((t - b)la) dt |
| Scale Epoch                                  | W = αMAt | a b                                                  |
| Average and trend Derivative                 | Pi       | 1 (0)                                                |
|                                              | P2       | (1)                                                  |
| aSee text for notation.                      |          |                                                      |

A\_{n is a normalization factor which only depends on the mother wavelet . This formulation is essentially a bandpass filter of X through I; if I is the positive real line, I =  $\mathbb { R } ^ { + } ,$  then  $X _ { I } ( t ) \, = X ( t ) .$  Note that the Gaussian  $\psi ( x ) \, =$  exp (-x^{2/2) itself cannot be used in the reconstruction formula (19), because it does not satisfy f„ ((x) dx = 0, although its first derivative does. The forward transform of (18), however, is well defined, and the Gaussian can be used as an analyzing tool (Arneodo et al., 1993; Yiou et al., 2000].

[ss] A large number of wavelet bases have been introduced to satisfy the conflicting requirements of completeness, localization in both time and frequency, and orthogonality or, for nonorthogonal bases, limited redundancy. To provide an optimal multiscale decomposition of a given signal, an automatic time-varying adjustment of the mother wavelet's shape may be desirable. This could replace the current practice of searching through extensive "libraries" of mother wavelets (e.g., http://www.mathsoft.com/wavelets.html). To provide such a data-adaptive variation in basis with time, Yiou et al. [2000] have introduced multiscale SSA.

[s9] Systematic comparisons between SSA, the wavelet transform, and other spectral analysis methods have been carried out by Yiou et al. [1996] and in Table 1 of Ghil and Taricco [1997]. Further analogies between certain mathematical features of SSA and wavelet analysis were mentioned by Yiou [1994]. Table 2 here summarizes the most useful mathematical parallels between the two time series analysis methods.

[0] In SSA the largest scale at which the signal X is analyzed in (10) is approximately NΔt, the length of the time series, and the largest period is the window width MΔr. As a consequence, the EOFs p\_{k contain information from the whole time series, as in the Fourier transform. [91] In order to define a local SSA, the SSA methodology was extended by using a time-frequency analysis within a running time window whose size W\$ is proportional to the order M of the covariance matrix. Varying M, and thus W in proportion, a multiscale representation of the data is obtained. A local SSA is performed by sliding windows of length  $W \leq N \Delta t$ , centered on times  $b = W / 2 , \dots , N \Delta t - W / 2$  , along the time series. This method is useful when the local variability, assumed to

be the sum of a trend, statistically significant variability, and noise, changes in time.

[92] A priori, the two scales W and M can vary independently, as long as  $W$  is larger than  $M \Delta t$ ,  $W / ( M \Delta t ) \geq$  \alpha > 1, and \alpha is large enough [Vautard et al., 1992]. In the wavelet transform, however, the number of oscillations of the mother wavelet is fixed and independent of the scale (width) of the analyzing wavelet. In this spirit, Yiou et al. [2000] fixed the ratio  $W / M = \alpha \Delta t$  and relied therewith on the oscillation property of the EOFs to provide a fixed number of zeroes for the data-adaptive “wavelet”  $\rho _ { k }$  of each local SSA analysis. They used  $\alpha =$  3 in most of their calculations, as well as only the one or two leading EOFs,  $\rho _ { 1 }$  and/or  $\rho _ { 2 } ,$  on each  $W$  interval. This provides an analysis at a fixed scale W (see Table 2). Sampling a set of W values that follow a geometrical sequence, for instance, in powers of 2 or 3, provides a multiscale analysis very similar to the wavelet transform.

[s3] For a given position b and fixed W, we thus obtain local EOFs that are the direct analogs of analyzing wavelet functions. The number of EOF oscillations increases roughly with order, and the zeroes of p\_k„1 separate those of p\_k; this emulates an important property of successive analyzing wavelets. The first EOF thus corresponds approximately to an analyzing wavelet function with a single extremum and no zero inside the window, for instance, the Gaussian or the "Mexican hat”; such a basic wavelet is denoted by  $\psi = \psi ^ { ( 0 ) }$  in Table 2. The second EOF has a single zero and is reminiscent of the first derivative of the Gaussian, denoted by |^411 in Table 2, and so on. Vautard and Ghil [1989] demonstrated this oscillation property of the EOFs for red noise in continuous time, and Allen [1992] did so for the same type of noise process in discrete time. Appendix B of Yiou et al. [2000] provides a more general proof that is based on the concept of total positivity for lag-covariance matrices.

[94] For each  $b$  and each EOF  $\rho _ k$ , it is possible to obtain local PCs  $\mathbf { A } _ k$  and RCs  $\mathbf { R } _ k$  (see equations (10) and (11)). The kth PC at time b is

$$A _ k ^ b ( t ) = \sum X ( t + j - 1 ) \rho _ k ^ b ( j ) ,$$

## and the corresponding RC is

## Rk b t - 1 Mt  M 1 Ak b t  j k b j , (21)

with  $b \, - \, W / 2 \, \leq \, t \, \leq \, b \, + \, W / 2 .$  The crucial difference between this local version and global SSA is that the RCs are obtained here from local lag-covariance matrices. As  $b$  varies from  $W / 2$  to  $N \Delta t = W / 2$ , this implies that the RCs will be truncated near the edges of the time series.

[95] We thus see that the local SSA method provides simultaneous “wavelet transforms” of the data by a set of analyzing wavelet functions, corresponding to the M different EOFs of the lag-covariance matrix. When W  Mt is small, local SSA provides a small-scale analysis of the signal with a few distinct analyzing functions, i.e., a small subset of EOFs indexed by k. This is reasonable, as there are not many possible structures at scales that approach the sampling timescale. On the other hand, at large scales, local SSA can also provide the simultaneous analysis by many different analyzing mother wavelet functions,  $\{ \rho _ { k } \colon 1 \leq k \leq M \} ,$  and thus reflect the large complexity of the structures that is possible over the entire time series.

[96] The most important property of this local SSA analysis is that the analyzing functions are data adaptive. In other words, the shape of these analyzing functions is not imposed a priori, like in a wavelet analysis, but explicitly depends on the time series itself. For instance, an oscillatory behavior could be followed in a given time series by white or colored noise and then by deterministically intermittent behavior. These changes in behavior could indicate regime transitions that the system which generates the signal underwent while under observation. If so, an analyzing wavelet which is adapted to each section of the signal will definitely help follow such regime transitions in time.

[97] Yiou et al. [2000] performed multiscale SSA on the monthly SOI data for the years 1933–1996 (see section 2.2). The parameters were  3 and geometric scale increments of 2. They computed, moreover, an “instantaneous” frequency by least squares fitting a sine wave to each local EOF of interest, as done in Monte Carlo SSA for the global EOFs. The instantaneous frequency can also be obtained from a complex wavelet transform [Delprat et al., 1992; Farge, 1992], by using information on the phase of the transform.

[98] The analysis of Yiou and colleagues did not reveal any evidence of self-similarity or fractality in the SOI. Instead, they find a preferred scale of variability between 3 and 5 years (not shown), which corresponds to ENSO’s low-frequency mode (see section 2.2 and citations therein). The first two local EOFs are consistently paired and in phase quadrature, which shows that the nonlinear oscillation associated with this mode is robust and persists throughout the 60-odd years being examined.

0.35 0.30 0.25 0.20 0.15

Figure 8. Instantaneous SOI frequencies, based on the two leading EOFs of multiscale SSA. These frequencies were computed independently for local EOFs 1 (solid curve) and 2 (dashed curve). The results agree well with each other and demonstrate a sharp jump in frequency between 1961 and 1962. Reprinted from Yiou et al. [2000] with permission of Elsevier Science.

[99] The computation of the instantaneous frequency in multiscale SSA allows one to detect an abrupt frequency shift of ENSO’s low-frequency mode near 1960 (Figure 8). The characteristic periodicity goes from 57 months (between 1943 and 1961) to 39 months (between 1963 and 1980). A decrease in period in the early 1960s was observed already by Moron et al. [1998] in tropical Pacific sea surface temperatures, by using multichannel (global) SSA, and by Wang and Wang [1996] in a sea level pressure record at Darwin, using wavelet methods. Mann and Park [1996b, Figure 9] also observed a “pinch out” in the amplitude of the quasi-biennial oscillation in the 1960s.

[100] Moron et al. [1998] noticed, on the one hand, a change in the low-frequency mode’s periodicity in the early 1960s by using multichannel SSA (see section 4.2) with different window widths (72  M  168 months) on sea surface temperature fields for 1901–1994 (their Figure 2 and Table 4). On the other hand, these authors found that the trend of the sea surface temperatures in the tropical Pacific exhibited an increase from 1950 on (their Figure 4). They related this surface trend to a change in the parameters, such as the thermocline depth along the equator, of the coupled ocean-atmosphere oscillator responsible for ENSO [Ghil et al., 1991; Neelin et al., 1994, 1998].

[101] The frequency of a linear oscillator always changes smoothly as a function of the coefficients in the linear ODE that governs it. That is typically the case for nonlinear oscillators that depend on a single parameter as well [Stoker, 1950]. Two notable exceptions involve period doubling [Feigenbaum, 1978; Eckmann, 1981] and

the Devil’s staircase [Feigenbaum et al., 1982; Bak, 1986]. In both these routes to chaos, frequencies change abruptly as one parameter, in the former, or two, in the latter [Schuster, 1988], change gradually.

[102] Moron et al. [1998] hypothesized therefore that as one of the parameters of the ENSO oscillator crosses a threshold value in the early 1960s, the period of the seasonally forced climatic oscillator jumps from one step of the Devil’s staircase to another. This would confirm an important aspect of recent theoretical work on ENSO’s oscillatory regularity, as well as on the irregular occurrences of major warm and cold events [Chang et al., 1994; Jin et al., 1994, 1996; Tziperman et al., 1994].

[103] Yiou et al. [2000] compared the results in Figure 8 with those of Moron et al. [1998], using multichannel SSA (see section 4.2), and those of Wang and Wang [1996]. The latter authors used both the standard wavelet transform with a Morlet mother wavelet and Mallat and Zhang’s [1993] waveform transform to analyze the Darwin sea level pressures for 1872–1995. The frequency jump in Figure 8 is much sharper than when using either global SSA or wavelet-type methods (not shown here). It is also sharper than the changes in SOI variability described by Torrence and Compo [1998], who used both Morlet and Mexican-hat basis functions for their analysis. Multiscale SSA can thus provide sharper regime transitions in the evolution of a nonlinear system than either global SSA or a wavelet analysis that uses a fixed set of basis functions.

## 3. SPECTRAL ANALYSIS METHODS 3.1. Generalities and Definitions

[104] Both deterministic [Eckmann and Ruelle, 1985] and stochastic [Hannan, 1960] processes can, in principle, be characterized by a function of frequency f (instead of time t). This function S( f ) is called the power spectrum in the engineering literature or the spectral density in the mathematical one (see section 1.1 for our use of the terms). Thus a very irregular motion possesses a smooth and continuous spectrum, which indicates that all frequencies in a given band are excited by such a process. On the other hand, a purely periodic or quasiperiodic process is described by a single line or a (finite) number of lines in the frequency domain. Between these two extremes, nonlinear deterministic but “chaotic” processes can have spectral peaks superimposed on a continuous and wiggly background [Ghil and Childress, 1987, section 12.6; Ghil and Jiang, 1998].

[105] In theory, for a spectral density S( f ) to exist and be well defined, the dynamics generating the time series has to be ergodic and allow the definition of an invariant measure, with respect to which the first and second moments of the generating process are computed as an ensemble average. The reason for the spectral theory of linear random processes being more familiar is simply that the construction of such an invariant measure is

easier for such processes [Hannan, 1960; Priestley, 1981a]. In practice, the distinction between deterministically chaotic and truly random processes via spectral analysis can be as tricky as the attempted distinctions based on the dimension of the invariant set (see section 1.2 and citations therein). In both cases, the difficulty is due to the shortness and noisiness of climatic time series.

[106] Given the existence and invariance of an appropriate measure, the rigorous definition of the process’s lag-correlation function involves a Lebesgue integral over that measure. On the spectral side of the Wiener- Khinchin equality (see equations (24) and (25) in the next section), one then has to use a Stieltjes integral, rather than the more familiar Riemann integral, with respect to the usual measure on  to compute the cumulative power P( f ) of the process over all frequencies between  and the given frequency f [e.g., Hannan, 1960]. The spectrum is continuous at all points f where the left and right limits of this integral are equal, i.e.,  $P ( f - ) = P ( f + )$ . At such points,  $S ( f ) \, = \, d P / d f .$  Where this is not the case, an upward jump in P( f ) occurs, i.e.,  $P ( f + ) = P ( f - ) \, + \, p \, ( f ) , \, \mathrm { w h e r e } \, p ( f ) \, > \, 0 .$  Such a discontinuity in P( f ) corresponds, loosely speaking, to a Dirac function in the “spectral density.” The line spectrum is the sum of these functions that contributes to S( f ), along with the previously described continuous spectrum [e.g., Priestley, 1981a].

[107] In practice, spectral analysis methods attempt to estimate either the continuous part of the spectrum or the “lines” or both. The lines are often estimated from discrete and noisy data as more or less sharp “peaks.” The estimation and dynamical interpretation of the latter, when present, are often more robust and easier to understand than the nature of the processes that might generate the broadband background, whether deterministic or stochastic.

[108] The numerical computation of the power spectrum of a random process is an ill-posed inverse problem [Jenkins and Watts, 1968; Thomson, 1982]. For example, a straightforward calculation of the discrete Fourier transform of a random time series, which has a continuous spectral density, will provide a spectral estimate whose variance is equal to the estimate itself [Jenkins and Watts, 1968; Box and Jenkins, 1970]. In the remainder of this section we outline three techniques to reduce this variance that are commonly used for the spectral analysis of climatic time series and point out their respective properties, advantages, and failings.

[109] Each of the three techniques outlined in sections 3.2–3.4 below (Blackman-Tukey, maximum entropy, and multitaper) can provide confidence intervals for the estimates it produces. Still, these “error bars” are based on certain assumptions about the process generating the time series that is being analyzed. These assumptions are rarely, if ever, met in practice by the physical processes one wishes to examine. Therefore we highly recommend applying several independent techniques to a given time series before drawing any conclusion about its spectrum.

## 3.2. Classical Spectral Estimates

[110] A generic problem of time series analysis is the finiteness of the time interval on which the series is known. Estimating the spectrum of  $\{ X ( t ) : t = 1 , \dots ,$  N} by a discrete Fourier transform yields its periodogram, which is the Fourier transform squared. Doing so corresponds to convolving the true spectrum with the spectrum of a boxcar function; this induces power leakage, due to the lobes of the Fourier transform of the boxcar. The resulting systematic distortion of the spectrum adds to the problem of the variance of the spectral estimate.

## 3.2.1. The Periodogram and the Correlogram

## [11] The so-called periodogram estimate }\_{x(f) of S(f ) is given by

the use of i = V-1 in this section should not be confused with the time index i used in section 2. The estimate  $\hat { S } _ X ( f )$  is itself a random-valued function. Its mean leads to the correct  $S _ X$  as the length  $N \Delta t$  of the sample series tends to infinity, but the standard deviation in this limit  $N \rightarrow \infty$  is as large as the mean  $S _ X ( f )$  being estimated [Hannan, 1960]. An estimate for which the variance does not tend to zero as the sample size tends to infinity is called statistically inconsistent. Moreover, for any finite  $N$ , the sample periodogram  $S _ X$  is a biased estimate of S\_{X; that is, its mean over distinct realizations of the same process does not equal  $S _ { X }$  in general.

[112] Blackman and Tukey [1958] gave an alternative method to estimate the power spectrum of a given time series  $\{ X ( t ) : t = 1 , \dots , N \}$ . Their method helps reduce the estimate’s variance and bias and attenuate the leakage effects of the periodogram [Chatfield, 1984]. The method's starting point is the so-called Wiener-Khinchin or Bochner-Khinchin-Wiener theorem, which states that the spectral density  $S _ X$  is equal to the Fourier transform of the autocovariance function ^\_{x [Jenkins and Watts, 1968] (see also sections 1.1 and 3.1):

$$\phi _ X ( k ) = \emptyset \{ X ( t + k ) X ( t ) \} ,$$

where & is the expectation operator.

[113] Hence the power spectrum  $S _ X ( f )$  of  $X ( t )$  can be estimated by the Fourier transform S\_{3}(f ) of an estimate \_3 of the true \phi\_x, called the correlogram:

This estimate is also biased and inconsistent, as it stands. Many methods have been devised to reduce the bias, variance, and leakage in the direct estimate (equation

(22)) or the indirect estimate (equation (24)). A succinct summary is provided by Ghil and Taricco [1997], and details are given in a number of textbooks and reference books [Chatfield, 1984; Kay, 1988].

[114] A simple way to reduce the bias and variance is to average the estimate over nonoverlapping bins in the frequency domain, in order to smooth the periodogram:

where  $\{ f _ { k } : k = 1 , \ldots , N _ { f } \}$  is a discrete set of frequencies, with  $N _ { f } \leq N$ , and  $\{ g _ { j } \}$  is a set of  $2 M + 1$  smoothing weights, with M < N/2. With well-chosen weights, the estimate  $\bar { S } _ X$  becomes consistent, i.e., its variance converges to 0 as M and N tend to infinity [Chatfield, 1984; Percival and Walden, 1993]. In (25) the choice of M is dictated by a trade-off between frequency (22) resolution (the larger M the better) and the estimated variance, which is proportional to M/N (hence the smaller M the better) [Kay, 1988] (see also the discussion of window width for SSA in section 2.2). Therefore a rule of thumb is to take M no larger than N/5 or N/10, to avoid spurious results from high-variance estimates.

[11s] The counterpart of this approach in the indirect estimation procedure is to use a lag window  $\{ W _ { \mu } ( k ) : k = - ( N - 1 ) , \ldots , N - 1 \} ,$  with a smoothing parameter µ. An example of such a window is given in (28) below (see section 3.2.2). The power spectrum estimate then becomes

$$\tilde { S } _ X ( f ) = \sum _ { k = 0 } ^ { N - 1 } W _ R ( k ) \dot { \phi } _ X ( k ) e ^ { - 2 \pi i \beta } . \quad ( 2 6 )$$

With a careful choice of the shape of the window {W\_{n (k)} for fixed µ and of the parameter value µ, the estimate  $\bar { S } _ { X }$  enjoys the same statistical properties as  $\bar { S } _ { X }$  in (25), i.e., consistency and lower bias. It turns out that the two procedures are formally equivalent and that a lag window  $\{ W _ { \mu } ( k ) \}$  can be deduced from weights  $\{ g _ { j } \}$  in (25), and vice versa (Percival and Walden, 1993]. Computationally, it is more efficient to calculate (23) and (26) than (22) and (25). Hence the indirect or correlogram method, associated with the names of (23) Blackman and Tukey [1958], is most often the algorithm of choice.

[116] The windows traditionally have a compact support of length  $m < N$ , so that (26) becomes, with  $\mu =$  m,

$$\overline { S } _ X ( f ) = \sum _ { i = 0 } ^ { n - 1 } W _ m ( k ) \dot { \Phi } _ A ( k ) e ^ { - 2 \pi R } ;$$

m is called the truncation point or window width in this standard formula. Such lag windows are heuristically chosen as modified cosine functions, cubic functions, or tent functions [Chatfield, 1984]. Classical Blackman-

| 10° | 4824 | 12 | eriod (r | 12 | 6 | Period (month) |
|-----|------|----|----------|----|---|----------------|
|-----|------|----|----------|----|---|----------------|

Frequency (cycles/month)

Figure 9. Classical spectral estimates of the SOI time series, from a raw correlogram (light curve) and lag-window estimate (bold curve), with a Bartlett window of width m = 40.

Tukey estimation deals largely with the choice of window shape, often called “window carpentry," and of the window width m, often called "opening and closing" the window.

3.2.2.

## Bias and Variance Reduction

[117] We illustrate the variance reduction properties of the lag-window estimate in Figure 9 with a Bartlett window of varying width m. The Bartlett window is simply

with k = 1, . . . , m. The smoothed estimate (bold curve) clearly has a much smaller variance than the raw periodogram estimate (light curve). Confidence levels relative to a pure red noise, or AR(1) process, which has a spectral slope that behaves like [1 + (2\pi f )^2]-1 (see equation (13)), can be calculated for each window shape Jenkins and Watts, 1968], but the spectral resolution is generally poor if the number N of data points, and hence m, is low.

[118] It turns out that the Blackman-Tukey, or windowed correlogram, method is quite efficient for estimating the continuous part of the spectrum, but is less useful for the detection of components of the signal that are purely sinusoidal or nearly so. The reason for this is twofold: the low resolution of this method and the fact that its estimated error bars are still essentially proportional to the estimated mean S}\_{3}(f ) at each frequency f. We shall see in section 3.4 how to choose, according to the multitaper method (MTM), a set of optimal tapers that maximize the resolution. Moreover, MTM also allows the formulation of statistical significance tests that are independent, in principle, of the amplitude of the sinusoidal component that is being estimated.

Frequency (cycles/month) 0.4 0.5

Figure 10. Blackman-Tukey correlogram estimate of the SSA-filtered SOI’s spectral density. The embedding dimension for SSA is M = 60, and RCs 1-4 and 10–11 were chosen as most significant. A Bartlett window of width \$m = 30 was used for the spectral estimate of the prefiltered SOI. The error bars are based on a chi-square test and reach from the 2.5% to the 97.5% quantile.

[119] Vautard and Ghil [1989] showed the (data-adaptive) band-pass filtering effects of reconstructed components (RCs). In Figure 10 we illustrate the filtering properties of SSA on the SOI time series by removing the trend and "noise” components with SSA and computing the smoothed correlogram of the residual time series. This filter enhances the components with periodi- (28) cities around 3.5 years and 5.6 months. These approximate periodicities will be confirmed and refined using the maximum entropy method (MEM) and MTM in the next two sections. Even with this SSA prefiltering, though, the lag-windowed correlogram is not able to distinguish a quasi-biennial from a quasi-quadrennial peak, as the MEM and MTM are able to do.

## 3.3. Maximum Entropy Method (MEM)

[120] This method is based on approximating the time series under study by a linear AR process (equation (1)) of order M, AR(M). It thus performs best when estimating line frequencies for a time series that is actually generated by such a process. Details are given by Burg [1967] and Childers [1978].

$$\dot { \phi } _ X ( j ) = \frac { 1 } { N + 1 - j } \sum _ { i = 1 } ^ { N - l } X ( i ) X ( i + j ) . \quad ( 2 9 )$$

[121] Given a time series  $\{ X ( t ) : t = 1 , \ldots , N \}$  that is assumed to be generated by a wide-sense stationary process with zero mean and variance  $\sigma ^ { 2 } , M ^ { \prime } + 1$  estimated autocovariance coefficients  $\{ \hat { \phi } _ X ( j ) : j = 0 , \dots ,$   $M ^ { \prime } \}$  are computed from it:

40, 1 / REVIEWS OF GEOPHYSICS

| 48 24 | 12 | 6 | Period (month) | 102 | 4824 | 12 | 6 | Period (month) |
|-------|----|---|----------------|-----|------|----|---|----------------|
|-------|----|---|----------------|-----|------|----|---|----------------|

10

10 0.3 Frequency (cycles/month)

0.1 Frequency (cycles/month) 0.5

Figure 11. Spectral estimates of the SOI time series by the maximum entropy method (MEM). The autocorrelation orders are M’ = 10, 20, and 40 (light, bold, and dashed curves, respectively). The Akaike information content (AIC) criterion  $[ H a y k i n \ a n d \ K e s s l e r , \ 1 9 8 3 ]$  predicts an order of  $M ^ { \prime } \approx 1 0 ,$  which is obviously too low.

In the absence of prior knowledge about the process that generates the time series  $X ( t ) , \, M ^ { \prime }$  is arbitrary and has to be optimized. The purpose of evaluating (29) is to determine the spectral density  $S _ { X }$  that is associated with the most random, or least predictable, process that has the same autocovariance coefficients \phi. In terms of information theory [Shannon , 1949], this corresponds to the concept of maximal entropy, hence the name of the method.

[12z] In practice, one obtains estimates {â\_j = 0,  $\dots , M ' \}$  of the regression coefficients  $a _ j : j = 0 , \dots ,$   $M \}$  from the time series  $X ( t )$  by assuming that the latter is generated by an AR(M) process and that its order M equals  $M '$ . The autocorrelation coefficients  $\phi _ X ( j )$  are computed according to (29) and used to form the same Toeplitz matrix C\_{ as in SSA [Vautard and Ghil, 1989; Penland et al., 1991; Vautard et al., 1992]. This matrix is then inverted using standard numerical schemes [Press et al., 1988] to yield the estimated {âj}. The spectral density  $S _ X$  of the true AR process with coefficients  $\{ a _ j : j =$  0 . . . ,  $M \}$  is given by

## \_ ()

where  $a _ 0 = \sigma ^ 2$  is the variance of the residual noise  $\xi$  in (1). Therefore the knowledge of the coefficients {a\_{} : j = 0,  $\dots , M ' \}$ , determined from the time series  $X ( t )$ , also yields an estimate  $\hat { S } _ X$  of the power spectrum.

[1z3] An example of MEM estimates is given for the SOI time series in Figure 11, using a number of lags M’ = 10, 20, and 40. It is clear that the number of peaks

Figure 12. MEM analysis of the SOI time series after SSA prefiltering. The autoregression order used is  $M ^ { \prime } \, = \, 2 0 .$  The SSA window width is M = 60, and RCs 1-4 and 10-11 were chosen, as in Figure 10.

increases with M'. Two distinct interannual peaks appear only for M’ = 40. This separation between a quasi-biennial and a low-frequency peak is accompanied, unfortunately, by many spurious peaks at higher frequencies.

[124] In general, if the time series is not stationary or otherwise not well approximated by an AR process (e.g., if it is generated by nonlinear dynamics), it is necessary to exercise great care in applying MEM. In such cases, cross testing with the application of other techniques is especially important.

[12s] As the number of peaks in a MEM spectrum increases with M', regardless of the spectral content of the time series, an upper bound for M’\$ is generally taken as N/ 2. Heuristic criteria have been devised to refine the choice of a reasonable M' [Haykin and Kessler, 1983; Benoist, 1986], based on minimizing the residual of a least squares fit between the AR approximation and the original time series [Akaike, 1969, 1974; Haykin and Kessler, 1983]. Such "information-content" criteria, however, often tend to either underestimate [Benoist, 1986] or overestimate [Penland et al., 1991] the order of regression of a time series, depending on its intrinsic characteristics.

(30) [126] The effects of the S/N enhancement performed by SSA decomposition (see section 2) on MEM analysis are illustrated in Figure 12, where the noise components identified by SSA were filtered out prior to MEM analysis. In this example, the power spectrum is much smoother than in Figure 11. The regression order M’ = 20 suffices to separate a quasi-biennial peak at about 2.4 years from a quasi-quadrennial peak at roughly 4.8 years, while no spurious peaks appear at high frequencies. By contrast, Blackman-Tukey spectra of the same time series (see Figure 10 and Rasmusson et al. [1990])

fail to separate these two peaks with sufficient statistical confidence.

[127] The subannual peak at 5.6 months, which is associated with the EOFs 10–11, is also much sharper here than in Figure 10. It can be distinguished therefore reliably from the known semiannual peak of tropical variability; in fact, the latter had been removed from the time series along with the seasonal cycle. A coupledmode solution with spatial features that resemble an oceanic Kelvin wave and a period close to 6 months has been obtained in a hybrid ocean-atmosphere model with no seasonal cycle by Neelin [1990]. It provides a plausible physical mechanism for our 5.6-month peak.

## 3.4. Multitaper Method (MTM)

[128] This method provides useful tools for the spectral estimation [Thomson, 1982; Percival and Walden, 1993] and signal reconstruction [e.g., Park, 1992] of a time series whose spectrum may contain both broadband and line components. Like the classical periodogram and correlogram methods of section 3.2, MTM is nonparametric, since it does not use an a priori, parameterdependent model of the process that generated the time series under analysis, like MEM does. MTM reduces the variance of spectral estimates by using a small set of tapers [Thomson, 1982; Percival and Walden, 1993] rather than the unique data taper or spectral window used by the classical methods. The data are premultiplied by orthogonal tapers constructed to minimize the spectral leakage due to the finite length of the time series, and a set of independent estimates of the power spectrum is computed.

2.0

8

[129] The optimal tapers or “eigentapers” belong to a family of functions known as discrete prolate spheroidal sequences (DPSS). They are defined as the eigenvectors of a suitable Rayleigh-Ritz minimization problem and were extensively studied by Slepian [1978]. More precisely, the tapers are the discrete set of eigenfunctions that solve the variational problem of minimizing leakage outside of a frequency band with half bandwidth equal to  $p f _ { R } ,$  where  $f _ { R } = 1 / ( N \Delta t )$  is the Rayleigh frequency,  $\Delta t$  is the sampling interval, and p is a suitably chosen integer. Because the windowing functions or eigentapers are the specific solution to an appropriate variational problem, this method is less heuristic than traditional nonparametric techniques (see section 3.2 as well as Box and Jenkins [1970] and Jenkins and Watts [1968]). Averaging over the (small) ensemble of spectra obtained by this procedure yields a better and more stable estimate, i.e., one with lower variance, than do single-taper methods [Thomson, 1990a].

[130] Detailed algorithms for the calculation of the eigentapers are readily available [Thomson, 1982; Percival and Walden, 1993]. In practice, only the first 2p  1 tapers provide usefully small spectral leakage [Slepian, 1978; Thomson, 1982; Park et al., 1987]. Thus the number K of tapers used should be less than 2p  1 in any application of MTM.

| -1.0         |      |      |           |      |      |
|--------------|------|------|-----------|------|------|
| 2.0 940      | 1950 | 1960 | 1970 1980 | 1990 | 2000 |
| Time (years) |      |      |           |      |      |

Figure 13. The first K  3 eigentapers for the case p  2, computed for the length N  690 of the SOI time series in Figure 2. Note that the third eigentaper or discrete prolate spheroidal sequence (DPSS) is the least leakage resistant since its values near the boundaries  $t = 0$  and  $t = N \Delta t$  of the sampling interval are no longer negligible, like those of the first two DPSSs. The eigentapers shown have been normalized to unit power.

[isil The choice of the bandwidth  $2 p f _ R$  and number of tapers K thus represents the classical trade-off between spectral resolution and the stability or variance reduction properties of the spectral estimate [Thomson, 1982]. The case p  1 and K  1 is simply the singletapered discrete Fourier transform (DFT) of Blackman and Tukey [1958]. For instrumental climate records, with a typical length of a few hundred points, the choice p  2 and K  3 offers a good compromise between the required frequency resolution for resolving distinct climate signals (e.g., ENSO and decadal-scale variability) and the benefit of multiple spectral degrees of freedom, i.e., of reduced variance [e.g., Mann and Park, 1993]. Longer data sets permit the use of a greater number K of tapers while maintaining a desired frequency resolution. The optimal choice of p and K depends, in general, on the length and other properties of the time series under study.

[132] We show in Figure 13 the K  3 leakageresistant Slepian tapers for bandwidth parameter p  2. In this example, the effective half bandwidth is  $2 f _ { R }$  for the spectral estimate centered at any particular frequency f0. This half bandwidth is a measure of spectral resolution and equals, in the present case, twice that of an unsmoothed DFT. Thus a spectral estimate at the 5-year periodicity of f  0.2 cycle/yr for a time series with N  690 months (57.5 years) averages the raw periodogram over the frequency interval between f " 0.165 and f " 0.235 cycle/yr. The variance of the spectral estimate at  $f _ 0$  is decreased, on the other hand, threefold by averaging the three independent eigenspectra. This variance versus resolution trade-off is clearly

superior to conventional periodogram smoothing. The process of MTM spectral estimation is described in greater detail in section 3.4.1.

[133] Because of the improvements in its spectral estimation properties over the classical methods of section 3.2, the MTM method has been widely applied to problems in geophysical signal analysis, including analyses of instrumental data on the atmosphere and oceans [Kuo et al., 1990; Ghil and Vautard, 1991; Mann and Park, 1993, 1994, 1996a, 1996b; Lall and Mann, 1995; Mann et al., 1995b; Thomson, 1995], paleoclimate proxy data [Chappellaz et al., 1990; Thomson, 1990a, 1990b; Berger et al., 1991; Mann et al., 1995a; Mann and Lees, 1996; Mommersteeg et al., 1995; Park and Maasch, 1993; Yiou et al., 1991, 1994, 1995, 1997], geochemical tracer data [Koch and Mann, 1996], and seismological data [Park et al., 1987; Lees, 1995]. Time-frequency “evolutive” analyses based on moving-window adaptations of MTM have also been applied to paleoclimatic records and model simulations [Yiou et al., 1991; Birchfield and Ghil, 1993; Mann et al., 1995a; Mann and Park, 1996b].

## 3.4.1. Spectral Estimation

[134] MTM can provide estimates of both the line components and the continuous background of the spectrum. Once the tapers  $w _ k ( t )$  are computed for a chosen frequency bandwidth, the total power spectrum  $S _ { X }$  can be estimated by averaging the individual spectra given by each tapered version of the data set. We call Sk( f )   $| Y _ { k } ( f ) | ^ { 2 }$  the  $k \mathrm { t h }$  eigenspectrum estimate, where  $Y _ { k }$  is the discrete Fourier transform (DFT) of  $\{ X ( t ) w _ k ( t ) : t =$  1, --- , N }. The high-resolution multitaper spectrum is a weighted sum of the K eigenspectra,

##  kYk f  2

(31)

## Sr f - k1 K  k

for the choice of weights k and other details, see Percival and Walden [1993].

[135] This spectral estimate’s frequency resolution is #pfR, which means that line components will actually be detected as peaks or bumps of width 2pfR. The situation is thus similar, in principle, to that for the classical spectral estimate of section 3.2, except that the peaks can be identified with a higher resolution and greater confidence in MTM. For a white-noise process, or even one that has a locally flat spectrum near the line of interest, the high-resolution spectrum is chi-square distributed with 2K degrees of freedom [Thomson, 1982].

[136] The relative weights on the contributions from each of the K eigenspectra can be adjusted further to obtain a more leakage-resistant spectral estimate, termed the adaptively weighted multitaper spectrum,

 bk 2 f kYk f  2 (32) Sw f - k1

##  bk 2 f k

The weighting functions  $b _ k ( f )$  further guard against broadband leakage for a “warm-colored” process (see section 2.3) that is locally white, i.e., that has a fairly flat spectrum in the frequency range of interest. The adaptive spectrum estimate has an effective number of degrees of freedom  that generally departs only slightly from the nominal value 2K of the high-resolution multitaper spectrum [Thomson, 1982].

[137] The purpose of harmonic analysis is to determine the line components in the spectrum that correspond to a purely periodic or multiply periodic signal in terms of their frequency, amplitude, and phase. The Fourier transform of a clean periodic signal in continuous time and of infinite length yields a Dirac function at the frequency of the signal, namely, a line (or peak of zero width) with infinite magnitude. As described in section 3.1, it is the jump in the cumulative power at that frequency that is proportional to the periodic signal’s amplitude squared.

[138] A spectral estimate based on the methods discussed so far gives indirect information on such a signal’s amplitude at all frequencies. For a periodic signal sampled at discrete times over a finite time interval, the area under the peak centered at its true frequency is proportional to the signal’s amplitude squared, while the peak’s width is, roughly speaking, inversely proportional to the length N of the time series. The area under the peak is nearly constant as N changes, since the peak’s height is proportional to N.

[139] Harmonic analysis attempts to determine directly the (finite) amplitude of a (pure) line in the spectrum of a time series of finite length. We explain next how this is done within MTM. MacDonald [1989] described pure line estimation using the maximum likelihood approach for single-window periodogram estimators [Schuster, 1898; Whittle, 1952]. Foias et al. [1988] proved rigorous mathematical results on maximum likelihood estimation of sinusoids in noise of arbitrary color. The drawback of these single-window results is that they work well only when the S/N ratio is fairly high. Thus SSA prefiltering, which enhances the S/N ratio, may help “classical” pure line estimation, as suggested by the results presented in sections 3.2 and 3.3 for standard peak detection. The MTM approach described below, on the other hand, can also ascertain the presence of pure sinusoids in a fairly high noise background.

[140] Assume the time series X(t) is the sum of a sinusoid of frequency  $f _ 0$  and amplitude  $B$ , plus a “noise” (t) which is the sum of other sinusoids and white noise.

$$X ( t ) = B e ^ { 2 \pi f _ { 0 } t } + \eta ( t ) .$$

If  $\{ w _ { k } ( t ) : k = 0 , \ldots , K - 1 \}$  are the first  $K$  eigentapers and U\_k(f ) is the DFT of w\_{k, a least squares fit in the frequency domain yields an estimate  $\hat { B }$  of the amplitude B.

## 2010).

where the asterisk denotes complex conjugation.

[141] A statistical confidence interval for \hat{B} can be given by a Fisher-Snedecor test of F test [Kendall and Stuart, 1977]. This test is based roughly on the ratio of the variance captured by the filtered portion of the time series X(t), using K eigentapers, to the residual variance. By expanding the variance of the model, one finds that it is the sum of two terms,

$$\psi = \sum _ { i = 1 } ^ K | Y _ k ( f _ 0 ) - \hat { B } ( f _ 0 ) U _ k ( 0 ) | ^ 2 ,$$

that are the "explained" and "unexplained” contributions, respectively, to the variance.

[14z] The random variable F(f ) of the unknown frequency f is defined by

$$F ( f ) = ( K - 1 ) \frac { \Phi } { \psi } .$$

If the time series X(t) were a pure white-noise realization, F would obey a Fisher-Snedecor law with 2 and 2K – 2 degrees of freedom. One can interpret its numerical value for given data by assuming that B = 0, i.e., that X (t) is white, and trying to reject the whitenoise null hypothesis. In practice, the spectrum need only be "locally white" in the sense that the K eigenspectra which describe the local characteristics of the spectrum should be distributed as they would be for white noise [Thomson, 1982].

[143] This harmonic analysis application of MTM is able to detect low-amplitude harmonic oscillations in a relatively short time series with a high degree of statistical significance or to reject a large amplitude if it failed the F test, because the F value F (f ) does not depend, to first order, on the magnitude of B ( f ). This feature is an important advantage of MTM over the classical methods of section 3.2, in which the error bars scale with the amplitude of a peak [e.g., Jenkins and Watts, 1968].

[144] The key assumption in this harmonic analysis approach, however, is that the time series is produced by

(33) a process that consists of a finite superposition of separate, purely periodic, fixed-amplitude components and white or, at least, locally white noise. If not, a continuous spectrum, in the case of a colored noise or a chaotic system, will be broken down into spurious lines with arbitrary frequencies and possibly high F values. In essence, the above procedure assumes that the signal is represented by lines in the spectrum corresponding to phase-coherent harmonic oscillations, while the noise is (34) represented by the continuous component of the spectrum.

[14s] In geophysical applications, signals are most often associated with narrowband variability that is not strictly harmonic, i.e., sinusoidal, or even purely periodic. Truly harmonic signals are, in fact, rarely detected in climatic and most other geophysical time series [Ghil and Childress, 1987; Park, 1992]. This is often because the period, amplitude, and phase of a limit cycle like that illustrated in Figure 1 are typically each a function of slowly changing parameters. Such signals are well captured by the SSA’s pairs of eigenelements (see section 2.2). To analyze the precise spectral content of an SSA oscillatory pair, however, requires the application of (35) additional spectral estimation tools (see sections 3.2 and 3.3).

[146] The complex nature of geophysical signals and noise outlined in the preceding paragraph has motivated (36) Mann and Lees [1996] to modify the conventional MTM approach to line estimation. Their algorithm combines the harmonic signal detection procedure described above with a criterion for detecting significant narrowband, "quasi-oscillatory” signals which may exhibit phase and amplitude modulation as well as intermittently oscillatory behavior. It thus provides for the detection of both harmonic and narrowband signals while (37) making use of a robust estimate of the background noise.

[147] Mann and Lees [1996] retain the pure line test of the traditional MTM procedure, as given by (34)–(37). All peaks, however, whether purely harmonic or narrowband, are tested for significance relative to the null hypothesis of a red-noise background. The spectral density of this background noise is assumed to be given by (13)-(15), and the parameters  $S _ 0$  and  $r$ , the noise process's variance and its lag-one autocorrelation, are estimated empirically from the data.

[14s] Discrimination against a red-noise background is particularly important in climate studies, where the system under investigation always contains longer timescales than those of immediate interest. This leads to greater power at lower frequencies and greater likelihood of prominent peaks in the spectrum there, even in the absence of any signals [e.g., Hasselmann, 1976; Mitchell, 1976]. Thomson [1990a] and Thomson and Chave [1990] have developed therefore quadratic inverse spectrum estimates aimed more particularly at the shape and properties of continuous spectra and cross spectra.

[149] Mann and Lees [1996] provide a robust estimate of the spectral background (equation (13)) by minimizing, as a function of r, the misfit between an analytical AR(1) red-noise spectrum and the adaptively weighted multitaper spectrum convolved with a median smoother. The median smoothing operation insures that the globally estimated noise background is insensitive to “outliers.” These outliers may be due to peaks associated with significant signals or to spurious ones. The median smoother guards against inflated estimates of noise variance and noise autocorrelation; the latter arise in a conventional Box-Jenkins approach due to the contamination of noise parameters by contributions from the signal, for example, from a significant trend or oscillatory component of the series. A median smoothing width of  $\Delta f = \text { m i n } ( f _ N / 4 , 2 p f _ R )$  is a good compromise between describing the full variation of the background spectrum over the Nyquist interval, on the one hand, and insensitivity to narrow spectral features, on the other.

[150] Significance levels for harmonic or narrowband spectral features relative to the estimated noise background can be determined from the appropriate quantiles of the chi-square distribution, by assuming that the spectrum is distributed with  2K degrees of freedom [Mann and Lees, 1996]. A reshaped spectrum is determined in which the contributions from harmonic signals are removed [Thomson, 1982], based on their passing a significance threshold for the F test on the variance ratio, as described above. In this way, noise background, harmonic, and narrowband signals are isolated in two steps. The harmonic peak detection procedure provides information as to whether the signals are best approximated as harmonic or narrowband, i.e., as phase-coherent sinusoidal oscillations or as amplitude-and-phase– modulated, and possibly intermittent, oscillations. In either case, they must be found to be significant relative to a specified noise hypothesis, such as that of red noise (equation (13)) used above.

[151] To illustrate the revised MTM procedure of Mann and Lees [1996], we apply the approach to the SOI series discussed earlier. Consistent with the SSA-MEM results of section 3.3 (see Figure 12), the MTM analysis in Figure 14 recognizes two highly significant interannual peaks, one centered at f  0.18 cycle/yr (roughly a 5.5-year period) and another centered at f  0.41 cycle/yr (roughly a 2.5-year period).

[152] These two signals are significant well above the 99% level: For p  2 and N  690 monthly samples, there are about seven statistically independent bandwidths in the spectral estimate within the subannual band ( f  0.5 cycle/yr); hence not even one interannual or lower-frequency peak is expected to arise by pure chance at the 99% level. A low-frequency variation that cannot be distinguished from a trend for the given data set is also isolated as significant at the 99% level relative to the estimated red-noise background.

[153] We associate the two interannual peaks with the low-frequency and quasi-biennial ENSO signals, respec-

| 100 _48 2412 | 6 Period (month)    |
|--------------|---------------------|
| Trend        | f=0.015 cycle/month |
|              | —=0.034 cycle/month |

| 0 0.0                    | 0.1 | 0.2 | 0.3 | 0.4 | 0.5 |
|--------------------------|-----|-----|-----|-----|-----|
| Frequency (cycles/month) |     |     |     |     |     |

Figure 14. Adaptively weighted MTM spectrum of the SOI time series. The estimated red-noise background and associated 90%, 95%, and 99% significance levels are shown by the four smooth curves, in this order, from the lowest to the highest curve in the figure. Three signals with interannual and lower frequencies (the trend and ENSO’s low-frequency and quasi-biennial signals) are significant at the 99% level. Several higher-frequency peaks appear also to be significant; see text for a more detailed assessment of their significance. The bandwidth parameter is p  2, and K  3 tapers were used.

tively, although a slight discrepancy exists with respect to the SSA-MEM results in Figure 12. The difference between the 2.5-year period here and the 2.4 years in Figure 12 is negligible. That between 5.5 years here and 4.8 years there is probably due to the relative shortness of the record and the width of the peak, both here and in Figure 12. SSA-MEM emphasizes the middle of the peak, while MTM selects a harmonic feature that might lie close to one of the peak’s sides.

[154] It is interesting to note that the AR(1) model does not provide a good description of the noise background in a neighborhood of the spectrum surrounding f  1.0 cycle/yr (see also Figure 7 and its discussion in section 2.3). This discrepancy could be due, at least in part, to the prior removal of the seasonal cycle (see also Thomson [1995] and section 2.3). Away from f  1.0 cycle/yr the robustly estimated red-noise spectrum provides a good visual fit to the data set’s spectral background. Mann and Lees’s [1996] noise background estimation procedure thus appears to be fairly insensitive to the anomalous behavior of the spectrum near the annual cycle.

[155] Higher-frequency peaks between f  0.3 cycle/ month and f  0.5 cycle/month (periods of 2–3 months) may be associated with intraseasonal oscillations in the tropical atmosphere but raise some concerns through their large number and relatively poor match with results obtained using other atmospheric data sets. The estimate of the noise background in this intraseasonal band is probably lowered unduly by the attempt to fit a single

| 50   | 48 24 12 | Period (month) | (a) |
|------|----------|----------------|-----|
| § 40 |          |                |     |
| 30   |          |                |     |
| 20   |          |                |     |
| 10   |          |                |     |
| 10   | 48 24    | Period (month) |     |

0.2 0.3 0.4 0.5 Frequency (cycles/month)

Figure 15. Comparison between MTM spectra obtained by harmonic analysis test and adaptively weighted estimation against red-noise background. Shown are (a) harmonic signal (variance ratio) F test with median, 90%, 95%, and 99% significance levels indicated and (b) reshaped versus unreshaped adaptively weighted MTM spectrum based on p  2 and K  3, and a 90% F test significance criterion for reshaping. The dashed line in Figure 15b represents the discrepancy between reshaped spectrum (solid curve) and the unreshaped one; it thus provides a measure of the portion of the MTM spectrum associated with harmonic features. Significance levels for the reshaped spectrum are as in Figure 14.

red-noise spectrum to both this band and the interannual one. Gilman et al. [1963] already had recognized that multiple decorrelation timescales may characterize certain atmospheric and climate phenomena. Thus one might be better off in a case like this, when applying MTM, to use a more complex null hypothesis for significance testing. Such a hypothesis of a fairly general colored-noise background is available in the SSA-MTM Toolkit (http://www.atmos.ucla.edu/tcd/ssa), where it is described as “locally white.” This composite noise model, however, has less of a physical justification than the straightforward red noise of (13)–(16) and raises questions of parsimony in estimating its parameters.

[156] To better understand the distinction between the inferences from the conventional MTM procedure of Thomson [1982] and the revised procedure of Mann and Lees [1996], we compare the results of the two in Figure 15. The F test criterion for harmonic signals in Figure 15a yields seven peaks at the 99% confidence level and 27 peaks at the 95% confidence level. Many of these peaks are associated with very weak power in the spectrum. Note that the harmonic peak test has the higher Rayleigh frequency resolution #fR, and not the broader bandwidth  $\pm p f _ { R }$  of the adaptive multitaper spectral estimate (equation (32)). In a series of N  690 data points we would expect about seven and 35 peaks at the 99% and 95% confidence levels, respectively, from

chance alone. This does not differ significantly from the F test results for the time series in Figure 2. The harmonic analysis approach alone therefore does not distinguish any significant features from random noise in our SOI data.

[157] The results of this approach are nonetheless useful in the reshaping procedure used by Mann and Lees [1996]. Figure 15b also shows the reshaped (solid (b) curve) and adaptively weighted (dashed curve) multitaper spectrum along with the significance levels relative to the robustly estimated red-noise background. The dashed peaks satisfy the harmonic detection test at the 90% level and are also significant relative to red noise at the same level. There are eight such peaks, including both a lower-frequency and a quasi-biennial ENSO peak. The inference in this case is that the two distinct ENSO-band signals are both significant well above the 99% level against red noise; furthermore, each of these two narrowband signals is likely to contain a harmonic, phase-coherent oscillation with a 90% level of confidence. If a 99% threshold were required in the F test for the reshaping procedure, neither of these two peaks would pass the harmonic test. Nonetheless, they are still highly significant narrowband features of the spectrum. The true ENSO signal is almost certainly associated with amplitude, phase, and frequency modulation over time (see Jiang et al. [1995a] and Figures 6 and 8); such features are not appropriately modeled in the harmonic signal test alone.

## 3.4.2. Signal Reconstruction

[158] Once significant peaks have been isolated in the spectrum, relative to the specified null hypothesis, the associated signals can be reconstructed in the time domain using the information from the multitaper decomposition. These reconstructions of oscillatory signals are analogous to the SSA reconstructed components (RCs) described in section 2.2, except that information from a frequency domain decomposition, rather than a lag domain decomposition, is used to reconstruct the partial signal of interest. As in the lag domain case of SSA, the reconstruction becomes more delicate near the end points of the time interval over which the data are provided.

[159] The reconstructed signal that corresponds to a peak centered at frequency  $f _ { 0 }$  is written in continuous time as ˜ X t -  A t e2if0t !

or, for the discrete-time case at hand, (38)

$$\tilde { X } ( n \Delta t ) = \mathfrak { M } \{ A _ n e ^ { - 2 \pi i f _ 0 n \Delta t } \} .$$

We determine the envelope function A(t) from a time domain inversion of the spectral domain information contained in the K complex eigenspectra [Park, 1992; Park and Maasch, 1993; Mann and Park, 1994, 1996b], while  is the real part of the Fourier term in braces.

|   | 0.4 |
|---|-----|
| 2 | 0.2 |
|   | 0.0 |
|   | 0.2 |

## = AAAA

Time (years) 1980 2000 1940 1950 1960 1970 1980 Time (years) 1990 2000

Figure 16. Multitaper reconstruction of the significant interannual components corresponding to (a) the trend, (b) the low-frequency band, and (c) the quasi-biennial band of ENSO. A minimum-misfit boundary condition was employed in the reconstructions, as described in the text. The parameters p  2 and K  3 were used in Figures 14 and 15.

The envelope  $A \left ( t \right )$  has  $K$  complex degrees of freedom, and allows for phase and amplitude variations in the time reconstruction of the signal centered at frequency f0. It thus represents a considerable refinement of the classical, single-taper complex demodulation method [Bloomfield, 1976; Hasan, 1983].

[160] The discrete time sequence describing the complex envelope  $A _ { n }$  is determined from a discrete inverse problem that uses the complex amplitudes of each of the K eigenspectra and appropriate boundary conditions [Park, 1992; Park and Maasch, 1993]. The three lowestorder boundary constraints in this inversion involve minimizing the envelope  $A _ { n }$  itself or its slope near the end points, or maximizing its smoothness there. Supplementary information regarding the signal (see the discussion by Park [1992]) might favor any one of these three choices that involve the sequence  $A _ n$  and its first or second divided differences. The amplitude of the seasonal cycle in surface temperature, for example, is nearly constant in time, and a minimum-slope constraint is thus most appropriate [see Mann and Park, 1996b]. In the absence of such a priori information, one can obtain a nearly optimal reconstruction through seeking the weighted linear combination of these three constraints that minimizes the meansquare difference between the reconstructed signal and the raw data series [Mann and Park, 1996b].

[161] In Figure 16 we show the reconstruction, based on the latter recipe, of the SOI that corresponds to the three interannual signals that are significant at the 99% level in Figure 14: the trend, low-frequency, and quasibiennial components. The two oscillatory signals each exhibit roughly one (nondimensional, normalized) unit of peak-to-peak variation. The amplitude modulations of both oscillatory components, low-frequency (Figure

Figure 17. Sum of the three MTM reconstructed components (bold curve), along with the raw SOI series (light curve). 16b) and quasi-biennial (Figure 16c), are similar, with minimal amplitude in the early 1960s (compare with Figure 8 and its discussion in section 2.4).

[162] The long-term trend in the SOI (Figure 16a), while weak, still exhibits a peak-to-peak variation of about 0.5 units or one half of the amplitude of the two oscillatory signals. The oscillatory components of SOI are well known to be anticorrelated with sea surface temperatures in the eastern tropical Pacific. The trend in Figure 16a also seems to be anticorrelated with the temperature trend for the equatorial Pacific shown in Figure 4b of Moron et al. [1998], although the number of degrees of freedom in these two trends does not allow us to establish the statistical significance of this anticorrelation. The filtered RC-5 in Figure 6b shares the overall features of the reconstructed trend in Figure 16a, although it also displays some interdecadal variability not present in the latter.

[163] In Figure 17 we plot the partial reconstruction of SOI (bold curve) obtained by summing the trend and two oscillatory components shown separately in Figure 16. This reconstruction captures 28% of the total variance in the raw monthly data (light curve) versus the 43% captured by RCs 1–4 in Figure 6a. The overall match with strong and moderate El Nin˜os and La Nin˜as is also fairly good, although somewhat less compelling than in section 2.2. The MTM trend in Figure 16a, on the other hand, seems to provide a cleaner picture of the SOI’s nonoscillatory evolution over the latter half of the twentieth century than the SSA trend in Figure 6b. Both SSA and MTM reconstructions therefore have much to contribute to our description and understanding of climate variability.

## 4. MULTIVARIATE METHODS

[164] So far, we have discussed the spectral analysis of a single, scalar time series. In many geophysical applica-

tions, and to a lesser extent in astrophysics and space physics, one is presented with a sequence of maps or other samples of a vector-valued process. The L components at each discrete time may be values of a field at points of a regular or irregular grid, in one, two, or three space dimensions, or values of the field's projections onto certain (spatial) basis functions imposed by the geometry of the domain. It is useful to think of the values of such a component at successive times as a (scalar) time series, and it is common to refer to each of these time series as a channel. The methods discussed in this section are thus referred to sometimes as multichannel. It is also common in the statistical literature to refer to a scalar time series as univariate and to a vector time series as multivariate.

[16s] Most of the univariate methods of sections 2 and 3 (SSA, wavelets, MEM, and MTM) have been extended to multivariate time series. The computation of cross correlations and cross spectra by classical methods is presented by Hannan [1970] and Priestley [1981b], among others. Mann and Park [1999] provide an up-todate review of multivariate MTM methods and their applications. There exists extensive literature on applying wavelets to the evolution of turbulent flow fields [Farge, 1992] and related multivariate problems [Torrence and Compo, 1998]. For the sake of brevity, we shall restrict ourselves therefore to a succinct presentation of multivariate MEM and SSA.

## 4.1. Principal Oscillation Patterns (POPs)

[166] In principle, one can extend MEM to multivariate time series via the inverse modeling of vector-valued AR processes [Ooms, 1988]. In practice, if both the number L of channels and the order M of the AR model are high, the issues of computational and statistical stability of the LM coefficients involved become rapidly prohibitive. Thus it is only vector-valued AR(1) processes that have been widely applied to geophysical problems under the name of principal oscillation patterns (POPs) [Hasselmann, 1988; Von Storch et al., 1988] or empirical normal modes (ENMs) (Penland, 1989; Penland and Ghil, 1993].

[187] Penland [1996] provides an excellent review of vector-valued stochastic processes X(t) in continuous time and of their connection to discrete-time AR processes. Her review is well illustrated by the application of the basic concepts to the spectral analysis and AR prediction of sea surface temperatures in the tropical Pacific. The details of the methodology are well beyond the scope of this brief review, but the basic idea is to use the data in order to estimate two matrices, B and Q, in the model

$$d \mathbf { X } = \mathbf { B X } d t + d \xi ( t ) .$$

Here B is the (constant) dynamics matrix and Q is the lag-zero covariance of the vector white-noise process d\xi(t), considered here in continuous time.

[168] For the subtleties of time-continuous stochastic processes we refer to Penland [1996, and references therein]; Ẹ(t) is a continuous, nowhere differentiable Wiener process. For the present purposes, it suffices to recall that by the wide-sense stationarity assumption (see Appendix A), B has to be stable, i.e., its eigenmodes have to decay in time. The latter property is the counterpart, in the present vector-matrix context, of the requirement that  $a _ 1 < 0$  for the scalar AR(1) process of (1) and (16).

[169] The two matrices B and Q are related by a fluctuation-dissipation relation [Leith , 1975]:

BC(0) + C(0)B ' + Q = 0, (41)

where  $\mathbf { C } ( \tau ) = \, \mathbb { C } \{ \mathbf { X } ( t + \tau ) \mathbf { X } ^ t ( t ) \}$  is the lag-covariance matrix of the process  $\mathbf { X } ( t )$  being modeled and  $( \, ) ^ { \mathrm { t } }$  is the transpose of a vector or matrix. One proceeds to estimate the Green’s function G(\tau) = exp (BT) at a given lag  $\tau _ { 0 }$  from the sample of  $\mathbf { C } ( \tau )$  by  $\mathbf { G } ( \tau _ 0 ) = \mathbf { C } ( \tau _ 0 ) \mathbf { C } ^ { - 1 } ( 0 ) .$  - (42)

Diagonalizing  $\mathbf { G } \left ( \tau _ { 0 } \right )$  allows one to obtain  $\mathbf { B } = \mathbf { B } _ { \tau _ { 0 } } ,$  via its

eigenvalues and (left and right) eigenvectors.

[170] If (40) is the correct model for the process X(t), then the matrix  $\mathbf { B } _ \tau$  obtained for a certain  $\tau = \tau _ 0$  should be, in fact, independent of \tau [Penland and Ghil, 1993]. The ENM approach [Penland, 1989] differs from the original POP approach [Hasselmann, 1988] by (1) building on the theory of continuous-time stochastic processes and (2) considering the whole spectrum of B, rather than preselected (pairs of) eigenvalues only.

[171] There are various reasons for which G(7), and hence B„, might be substantially different from one value of \tau to another. These include problems and trade-offs in the choice of \tau, as well as nonlinearity, instability, or nonstationarity of the true process being sampled. The vector AR(1) method, whether in its POP or ENM form, works best when the spectrum is dominated by a single peak [see Von Storch et al., 1988; Penland, 1996, and references therein], which results in a well-separated pair of POPs or ENMs. The "tau test" of recomputing the eigendecomposition of G(\tau) and therewith of B, for various \tau values is particularly useful in determining the stability of the results, since error bars are, like for single-channel MEM and even more so, fairly difficult to come by.

[17z] Recently, Egger [1999] has extended the POP approach to higher-order vector AR processes. He calls such a vector AR(M) process a MOP model. MOPs can capture, in principle, a multiplicity of oscillating patterns that elude POPs. Still, they encounter difficulties when the underlying system that produces the signal is non- (40) linear, as is the case with POPs.

## 4.2. Multichannel SSA (M-SSA)

[173] Multichannel SSA, often abbreviated as M-SSA, is a natural extension of SSA to a time series of vectors

or maps, such as time-varying temperature or pressure distributions over the globe. The use of M-SSA for such multivariate time series was proposed theoretically, in the context of nonlinear dynamics, by Broomhead and King [1986b]. SSA can be applied, as explained in sections 1.2 and 2.1, in the context of systems of ODEs and the reconstruction of (the skeleton of) their attractor.

[174] M-SSA is a generalization of this approach to systems of partial differential equations and the study of the spatiotemporal structures that characterize the behavior of solutions on their attractor [Constantin et al., 1989; Temam, 1997]. It has been applied to intraseasonal variability of large-scale atmospheric fields by Kimoto et al. [1991], Keppenne and Ghil [1993], and Plaut and Vautard [1994], as well as to ENSO; for the latter, both observed data Jiang et al., 1995a; Unal and Ghil, 1995] and coupled general circulation model (GCM) simulations [Robertson et al., 1995a, 1995b] were used.

[17s] In the meteorological literature, extended EOF (EEOF) analysis is often assumed to be synonymous with M-SSA [Von Storch and Zwiers, 1999]. The two methods are both extensions of classical principal component analysis (PCA) [Preisendorfer, 1988] but they differ in emphasis: EEOF analysis [Barnett and Hasselmann, 1979; Weare and Nasstrom, 1982; Lau and Chan, 1985] typically utilizes a number L of spatial channels much greater than the number M of temporal lags, thus limiting the temporal and spectral information. In M- SSA, on the other hand, on the basis of the singlechannel experience reviewed in sections 2 and 3.3, one usually chooses L = M\$ (see also Appendix A). Often M-SSA is applied to a few leading PCA components of the spatial data, with M\$ chosen large enough to extract detailed temporal and spectral information from the multivariate time series.

[176] Let  $\{ X _ l ( t ) : l = 1 , \dots , L ; t = 1 , \dots , N \}$  be an L-channel time series with N data points given at equally spaced intervals  $n \Delta t$ . We assume that each channel  $l$  of the vector X(nAt) is centered and stationary in the weak sense.

[177] The generalization of SSA to a multivariate time series requires the construction of a “grand" block matrix T\_{k} for the covariances that has the form

 $\mathbf { T } _ { 1 , 1 } \quad \mathbf { T } _ { 1 , 2 }$   $\mathbf { T } _ { 2 , 1 } \quad \mathbf { T } _ { 2 , 2 }$  •  $\mathbf { T } _ { 1 , L }$ 

Tx =

T

T 11. .  $\mathbf { T } _ { L , L - 1 } \quad \mathbf { T } _ { L , L }$ 

Each block  $\mathbf { T } _ { l , l ^ { \prime } }$  is a matrix that contains estimates of the lag covariance between channels I and /’. Extending the approach of Vautard and Ghil [1989] (see section 2.2), Plaut and Vautard [1994] proposed to obtain a "least biased” estimator by using, for each lag m (m = 0, . . . , M - 1), the longest-possible segment of each channel.

Thus the entries  $( j , j ' )$  of each block  $\mathbf { T } _ { l , l ^ { \prime } }$  can be written

as

min (N,N+j j)

$$( T _ { L P } ) _ { j , f } = \frac { 1 } { N } \sum _ { i = 1 } ^ { N - 1 } \sum _ { i = 1 } ^ { N - 1 } X _ i ( t ) X _ { i j } ( t + j - j ' ) ,$$

where N is a factor that depends on the range of summation, to wit,

$$\bar { N } = \min ( N , N + j - j ' ) - \max ( 1 , 1 + j - j ' ) + 1$$

(compare equation (6)).

(45)

[17s] Note that unlike in the single-channel case, here T\_+ is Toeplitz but not symmetric. Its main diagonal contains the Vautard and Ghil [1989] estimate of the lag-zero covariance of channels  $l$  and  $l ^ { \prime } .$  The diagonals in the lower left triangle of  $\mathbf { T } _ { l , l ^ { \prime } }$  contain the lag-m covariance of channels I and l', with l’ leading l, while the diagonals in the upper right triangle contain the covariances with l leading l'. Equation (44) ensures that T\_{t. j =  $( \mathbf { T } _ { l , l ^ \prime } ) ^ { t }$  so that  $\mathbf { T } _ { \mathbf { X } }$  is symmetric, but it is not Toeplitz. Note that the original formula of Plaut and Vautard [1994, equation (2.5)] does not, in fact, yield a symmetric matrix. More generally, we only expect to obtain a grand matrix T\_{k that is both symmetric and of Toeplitz form provided the spatial field being analyzed is statistically homogeneous; that is, provided its statistics are invariant with respect to arbitrary translations and rotations.

[179] An alternative approach [Broomhead and King, 1986a, 1986b; Allen and Robertson, 1996] to computing the lagged cross covariances is to form the multichannel trajectory matrix \bar X by first augmenting each channel  $\{ X _ l ( t ) : t = 1 , \dots , N \} , 1 \leq l \leq L ,$  of X with  $M$  lagged copies of itself,

X\_t(1) X 12) . . X (M) X 12) - X 13) . . X M + 1) X - , (46) X (N-1) - ... Xi - 1)

Xi’) X + 1) . . \_ N)

$$1 \leq l \leq L ,$$

and then forming the full augmented trajectory matrix:

b = (i, \_t ..., \_t.

(47)

[1s0] These two steps generalize (5) and (9). The (43) grand lag-covariance matrix  $\widetilde { \mathbf { C } } _ { \mathbf { X } }$  that is analogous to  $\mathbf { C } _ { X }$  in (9) is given by

\_\_\_ 12.  $\mathbf { C } _ { 2 , 2 } \quad .$   $\mathbf { C } _ { 1 , L }$ 

{x}={X=\$

Cit (48)  $\mathbf { C } _ { L , 1 }$  C  $\mathbf { C } _ { L , L }$  where  $N '$  is given in Table 1. The blocks of  $\widetilde { \mathbf { C } } _ { \mathbf { X } }$  are given

by

with entries

where  $I = j + M ( l - 1 )$  and  $J = j ^ { \prime } + M ( l ^ { \prime } - 1 )$  [Allen and Robertson, 1996]. Here C\_tt. is neither Toeplitz nor symmetric, but again  $\mathbf { C } _ { l ^ { ' } , l } = ( \mathbf { C } _ { l , l ^ { \prime } } ) ^ { \dagger }$  and hence  $\mathbf { C } _ { \mathbf { X } }$  is symmetric.

[isil Each block  $\mathbf { C } _ { l ^ { \prime } , l }$  contains, like  $\mathbf { T } _ { l , l ^ { \prime } }$  in (43), an

Niño-3 SSTA and RCs

Niño-3 3.0 M=60 N = 60 M=N = 2.0

estimate of the lag covariances of the two channels / and I’. The difference between the Toeplitz method of Vautard and Ghil [1989] and the trajectory matrix method of Broomhead and King [1986a, 1986b] in estimating the lag-covariance matrix, when applied to M-SSA, consists of calculating (43) and (44) versus (48)-(50). The Toeplitz method extracts, according to the fixed lag  $m$  that is being considered at the moment, the two longest matching segments from the two channels l and l’; the matching is determined by the requirement that for each entry in the designated trailing channel, there exist an entry in the designated leading channel that is \$m time steps “ahead." It then uses the same estimated lag covariance for all entries along the appropriate diagonal in the block and thus yields a Toeplitz-form submatrix.

[18z] The trajectory matrix method gradually slides, regardless of m, the same N'-long windows over the two channels. To compute the first entry in the diagonal that contains the lag-m covariances, the two matching windows are situated so that one starts at the first time point of the trailing channel and at the (m + 1) st point of the leading channel. Both windows are then slid forward by one point in time to produce the second entry. This results in slightly different values, from entry to entry, until the last point of the leading channel is covered and the (M – m)th entry of the diagonal, which is the last one, is calculated. This latter method thus retains detailed information on the variation of the lag-covariance estimates from one pair of segments of the channels ! and l’ to another, while the Toeplitz method produces a single, and smoother, global estimate for each lag m.

[is3] Diagonalizing the  $L M \times L M$  matrix  $\tilde { \mathbf { C } } _ X$  or  $\mathbf { T } _ X$  yields  $L M$  eigenvectors  $\{ \mathbf { E } ^ k : 1 \leq k \leq L M \}$  that are not necessarily distinct. The extent to which the eigenpairs ( k , E) obtained by diagonalizing Ck equal those obtained from \bar{T\_{k} is a good indication of the robustness of the M-SSA results. Each eigenvector E^k is composed of L consecutive M-long segments, with its elements denoted by  $E _ { l } ^ { k } ( j )$ . The associated space-time PCs  $\mathbf { A } ^ { k }$  are single-channel time series that are computed by projecting X onto the EOFs:

$$A ^ k ( t ) = \sum _ { i = 1 } ^ M \sum _ { i = 1 } ^ k X _ i ( t + j - 1 ) E _ i ^ k ( j ) ,$$

2.0

Figure 18. SST anomalies averaged over the Niño-3 region. Light solid line indicates Global Sea Ice and Sea Surface Temperature (GISST) data; bold curves are RCs 2–3 for M = 60 (solid) and N’ = 60 (short dashed), as well as RCs 3-4 for M = N’ = 270 (long dashed).

where t varies from 1 to N'. This is the multichannel counterpart of (10).

[1s4] For a given set of indices , RCs are obtained by convolving the corresponding PCs with the EOFs. Thus the kth RC at time t for channel l is given by

$$R _ i ^ k ( t ) = \frac { 1 } { M _ i } \sum _ { i = 1 } ^ { W _ i } A ^ k ( t - j + 1 ) E _ i ^ k ( j ) . \quad ( 5 2 )$$

As in (11), the normalization factor  $M _ { t }$  equals  $M ,$  except near the ends of the time series, and the sum of all the RCs recovers the original time series [Plaut and Vautard, 1994], as it does in the single-channel case. The factor M,, as well as the lower and upper bounds of summation, L, and U\_,, are given by the same equation, equation (12), as in the single-channel case.

[1ss] As an example, we apply M-SSA to the nearglobal data set of monthly sea surface temperatures from the Global Sea Ice and Sea Surface Temperature (GISST) data set [Rayner et al., 1995] for 1950-1994, from 30°S to 60°N, on a 4°-latitude by 5°-longitude grid. The mean seasonal cycle was subtracted at the outset, and the data were prefiltered with standard PCA [Preisendorfer, 1988] to retain the 10 leading spatial PCs that describe 55.2% of the variance. This favors the association of larger decorrelation times with larger spatial scales, as expected for climatic [Fraedrich and Boettger, 1978] and other geophysical fields, and the channels are uncorrelated at zero lag. We use therewith L = 10 channels and N = 540 months; no other filtering or detrending was applied. The SST anomalies of this data set were averaged over the Niño-3 area in the eastern tropical Pacific (5°S-5°N, 90°-150°W), and the evolution of these averaged anomalies is shown in Figure 18 (light

| a) phase 1 |                     |                         |                       |                    |   | e) phase 5 |                          |                          |                        |                          |   |
|------------|---------------------|-------------------------|-----------------------|--------------------|---|------------|--------------------------|--------------------------|------------------------|--------------------------|---|
|            |                     | 60* 120 180° 240° 300 0 |                       |                    |   |            |                          |                          |                        | 60° 120° 180° 240 300' 0 |   |
|            | has se 2            |                         |                       |                    |   | f) phase 6 |                          |                          |                        |                          |   |
| 0 60°      |                     |                         | 120° 180° 240' 300* 0 |                    |   |            | o 60° 120° 180° 240° 300 |                          |                        |                          | 0 |
| phase 3    |                     |                         |                       |                    |   | phas       |                          |                          |                        |                          |   |
|            |                     |                         |                       | 120 180° 240 300 0 |   |            |                          | 0 60 120 180° 240° 300 0 |                        |                          |   |
| ph         |                     |                         |                       |                    |   |            |                          |                          |                        |                          |   |
|            | 60 120 180° 240 300 |                         |                       |                    | 0 |            |                          |                          | 60 120° 180° 240° 300' |                          | 0 |

Figure 19. Phase composites for the low-frequency El Niño–Southern Oscillation (ENSO) cycle, as given by RCs 2-3 with  $N ^ { \prime } = 6 0$ . The cycle is divided into eight segments of  $4 5 ^ { \circ }$  each, using the first spatial PC as an index. Contour interval is 0.1°C.

solid curve).

[188] For comparison with previous ENSO studies we choose M = 60 months, i.e., a 5-year M window. To demonstrate the usage of N’ windows versus M windows (see Appendix A, especially equation (A1) and Figure A1, for the definition of "complementary windows"), we also set M = 480, which yields an N’ window of 5 years, and M = 270, which yields the M and the N’ windows both equal to N/2.

[187] We use here the lag-covariance matrices  $\widetilde { \mathbf { C } } _ X$  that are based on the trajectory matrix approach of Broomhead and King [1986a, 1986b] for ease of comparison. In all three cases, ML > N', so that it is more efficient to diagonalize the reduced ( $N ^ \prime \times N ^ \prime$ ) covariance matrix with elements given by (A1), rather than the (ML × ML) matrix whose elements are given by (48).

[Iss] The leading oscillatory pair over the entire domain has a quasi-quadrennial period for all three values of M, as illustrated by the spatial average of the respective RCs over the Niño-3 region (Figure 18). The two reconstructions for  $M = 6 0$  (bold solid curve) and  $N ^ \prime =$ 

60 (short-dashed curve) isolate a very similar frequencymodulated mode, with a slightly longer period before 1965 (see Figure 8 and discussion there). The quasi-quadrennial pair (modes 2 and 3 in these two cases), however, only accounts for 20.0% variance with M = 60 against 30.8% for  $N ^ { \prime } = 6 0 .$  This difference arises because the reduced covariance matrix has rank 60 in the latter case, which maximizes data compression, compared with rank ML = 600 for  $M = { }$  60. The smaller one of  $M$  and  $N ^ { \prime }$  determines the approximate spectral resolution 1/N’ or 1/M. Choosing  $M = N ^ { \prime } \, = \, 2 7 0$  yields the maximum spectral resolution but captures less variance for the oscillatory pair of interest: only 12.1% variance for the quasi-quadriennial pair, formed in this case by modes 3 and 4.

[189] Figure 19 shows the spatiotemporal evolution of the quasi-quadrennial mode (RCs 2-3) for  $N ^ { \prime } = 6 0$ , using the phase-compositing procedure of Plaut and Vautard [1994]. The maps (not shown) are almost indistinguishable for  $M = 6 0$  (same pair) and  $M = N ^ { \prime } = 2 7 0$  (RCs 3–4). The succession of panels in Figure 19 illustrates the progression of the oscillation, keyed to the

phase index constructed by using the leading spatial PC of RCs 2–3[Moron et al., 1998].

[190] The maps are dominated by the classic El Nin˜o signature over the tropical Pacific, together with the well-known “horseshoe” pattern over the extratropical Pacific [see Chao et al., 2000, and references therein]. Amplitudes elsewhere are weak: In the northwestern Indian Ocean, though, there is some suggestion of a warming during El Nin˜o and cooling during La Nin˜a events that lags the eastern equatorial Pacific by 1/8 cycle (%6 months). Over the tropical Atlantic, there is also a small warming concurrent with the peak phase of El Nin˜o and cooling simultaneously with La Nin˜a.

[191] As in the single-channel case, a test of statistical significance is needed to avoid spurious oscillations that are spatially smooth looking and might arise from M- SSA of finitely sampled noise processes. The complementary  $N ^ { \prime }$  -window approach of (A1) (see Appendix A) allows the univariate SSA Monte Carlo test of Allen [1992; see also Allen and Smith, 1996] to be extended to M-SSA in a straightforward manner, provided ML  N-, so that the reduced covariance matrix is completely determined and has full rank. As shown in our example above, N- can always be chosen sufficiently small, so that the complementary window N- used in (A1) determines the spectral resolution.

[192] Details of this essentially univariate test are given by Allen and Robertson [1996]. The usefulness of the test depends in an essential way on the channels being uncorrelated at zero lag or very nearly so. In the example at hand, the decorrelation condition holds exactly, since we use the PCs of spatial EOF analysis. When using time series from grid points that are sufficiently far from each other for decorrelation to be near perfect, the test can still be useful.

[193] In this test the data series together with a large ensemble of red-noise surrogates are projected onto the eigenmodes of the reduced covariance matrix of either the data or the noise. The statistical significance of the projections is estimated as in the single-channel test described in section 2.3. The noise surrogates are constructed to consist of univariate AR(1) segments, one per channel, that match the data in autocovariance at lag 0 and lag 1, channel by channel. The reason an essentially univariate test can be applied is because the eigenmodes do not depend on cross-channel lag covariance, provided  $N ^ { \prime }$  is interpreted as the spectral window used in (A1). Since the test is biased if we project onto the data eigenmodes, we project onto the eigenmodes provided by the covariance matrix of the AR(1) noise.

[194] Figure 20 shows the result of the test applied for  $M = N ^ { \prime } = 2 7 0$  , the maximum effective resolution. In Figure 20 the projections are plotted against the dominant frequencies associated with each noise eigenvector. Since the latter are near sinusoidal in this case, the resulting spectrum is closely related to a traditional Fourier power spectrum. Both the quasi-quadrennial and the quasi-biennial modes pass the test at the 95%

| 103                   | 96 4 | 24 18 | 12 Period (mon) |
|-----------------------|------|-------|-----------------|
| • data 95%-surrogates |      |       |                 |

101

0.00 0.04 0.08 0.12 0.16

Frequency (cycles/month)

Figure 20. Monte Carlo significance test for interannual oscillations in the GISST data. The first 10 spatial PCs are projected onto AR(1) basis vectors with M  270. Error bars show the 95% confidence interval constructed from an AR(1) surrogate data ensemble of 1000. In comparing with Figure 7, note that the distribution of the points along the abscissa here is uniform, since the attribution of the dominant frequency for AR(1) basis vectors is simple [Vautard and Ghil, 1989; Allen, 1992].

level. They are well separated in frequency by about 1/(20 months), which far exceeds the spectral resolution of  $1 / M = 1 / N ^ { \prime } \, = \, 1 / ( 2 7 0 \, \mathrm { m o n t h s } ) \approx 1 / ( 2 2$  years). The two modes are thus significantly distinct from each other spectrally, in agreement with the univariate SOI results of Figures 12 and 14, using MEM and MTM, respectively.

## 5. SUMMARY AND PERSPECTIVES

## 5.1. Summary

[195] We have reviewed a number of recent developments in the spectral analysis of climatic and other geophysical time series. Basic ideas and their connections to dynamical systems theory were emphasized. The methods arising from these ideas and their numerical implementation were outlined and illustrated.

[196] The key features of the methods discussed in this review are summarized in Table 3 (see also Table 1 of Ghil and Taricco [1997]). We have tried to provide up-to-date information on the most refined and robust statistical significance tests available for each one of the three methods that were discussed in depth: SSA, MEM, and MTM. Still, this group of authors feels that none of these methods by itself can provide entirely reliable

TABLE 3. Comparison Table of Spectral Methods

|                           |            |                      | Continuous         |                                            |                                                         |                                                    |
|---------------------------|------------|----------------------|--------------------|--------------------------------------------|---------------------------------------------------------|----------------------------------------------------|
| Method                    | Parametric | Lines                | Spectrum           | Modulation                                 | Error Bars                                              | Remarks                                            |
| BT (section 3.2)          | no         | low resolution       | variance reduction | partiallya                                 | confidence intervalsb                                   | simple                                             |
| MEM/AR (section 3.3)      | yes        | high AR orderc       | low AR order       | yesd                                       | confidence intervals                                    | SSA prefiltering helps                             |
| POP and ENM (section 4.1) | yes        | in space and timee   | no                 | no                                         | robustness via  test                                   | inverse-model dynamics: linear and stable          |
| MTM (section 3.4)         | no         | harmonic analysis    | variance reduction | amplitude and phase; frequency via ESAf    | F testg ; confidence intervalsh                         | cost of DPSS computation                           |
| SSA (sections 2 and 4.2)  | no         | low resolution yesi  |                    | amplitude and phase; some frequency shifts | heuristic error bars; Monte Carlo confidence intervalsh | detects nonlinear oscillations                     |
| Wavelets (section 2.4)    | no         | variable resolutionj |                    | amplitude and phase and frequency          |                                                         | nonstationary signals, local in time and frequency |

a Only one degree of freedom in envelope, via complex demodulation. b Confidence intervals are obtained with respect to AR(0) and AR(1) null hypotheses. c High AR orders can produce very good resolution but spurious peaks too. d Underlying AR model can describe modulated oscillation. e POP is used to detect spatiotemporal patterns on an AR(1) background. f Evolutive spectral analysis. g F test for harmonic analysis has a high resolution but produces spurious peaks when the spectrum is continuous. h Confidence intervals are obtained from the null hypothesis of AR(0) or AR(1) noise. i Approximated by the near-constant slopes in the spectral “scree diagram.” j The choice of the wavelet basis is delicate and involves a trade-off between time resolution and scale resolution.

results, since every statistical test is based on certain probabilistic assumptions about the nature of the physical process that generates the time series of interest. Such mathematical assumptions are rarely, if ever, met in practice.

[197] To establish higher and higher confidence in a spectral result, such as the existence of an oscillatory mode, a number of steps can be taken. First, the mode’s manifestation is verified for a given data set by the best battery of tests available for a particular spectral method. Second, additional methods are brought to bear, along with their significance tests, on the given time series. This process was illustrated by the SOI time series in the present review. Vautard et al. [1992] and Yiou et al. [1996] provided similar illustrations for a number of synthetic time series, as well as for the Intergovernmental Panel on Climate Change (IPCC) time series of global surface-air temperatures [IPCC, 1990] and for the proxy record of deuterium isotopic ratio [Jouzel et al., 1993] that reflects local air temperatures at Vostok station in the Antarctica.

[198] The application of the different univariate methods described here and of their respective batteries of significance tests to a given time series is facilitated by the SSA-MTM Toolkit, which was originally developed by Dettinger et al. [1995a]. The Toolkit has evolved as freeware over the last 7 years to become more effective, reliable, and versatile. Its latest version is available at http://www.atmos.ucla.edu/tcd/ssa.

[199] The third step on the road to genuine confidence in a given oscillatory mode is to obtain additional time series that might exhibit the mode of interest, if indeed it is present. For ENSO, this includes, besides SOI, the Nin˜o-3 sea surface temperatures shown in Figure 18, as well as the additional data sets discussed in connection with Figure 6 in section 2.2 here (see also Rasmusson et al. [1990], Keppenne and Ghil [1992], Jiang et al. [1995a], and Unal and Ghil [1995] for instrumental data and Mann and Park [1999, and references therein] for proxy records). The existence of two oscillatory climate modes with interannual periodicities, one quasi-biennial, the other with a period of 4–6 years, while not present in every record and for every method, has been established with great confidence. These two modes are thus definitely part of the skeleton of the attractor for climate dynamics on interannual timescales.

[200] The fourth and most difficult step on the road of confidence building is that of providing a convincing physical explanation of an oscillation, once we have full statistical confirmation for its existence. This step consists of building and validating a hierarchy of models for the oscillation of interest [see Ghil, 1994; Ghil and Robertson, 2000]. The modeling step is distinct from and thus fairly independent of the statistical analysis steps discussed up to this point. It can be carried out before, after, or in parallel with the other three steps.

[201] Model validation requires specifically the theoretical prediction of an oscillatory feature not yet ob-

tained by time series analysis. The prediction might involve a spatial feature not yet diagnosed from existing observations or as-yet-unobserved spectral features: harmonics, subharmonics, or combination tones. The subsequent detection in new data sets of such a theoretically predicted spatial or spectral feature, while never definitive, tends to greatly bolster the case for the proposed model. It thus reinforces more than anything else the confidence in the existence and importance of the mode under discussion.

[202] We turn therewith to the implications that the discovery by spectral methods of oscillatory behavior can have for the deeper understanding of climatic variability and for its real-time prediction.

## 5.2. Implications for Understanding

[203] We have introduced in section 1 the concept of a ghost limit cycle (Figure 1) as the underpinning for the dynamic usefulness of a spectral peak. In a number of instances, from intraseasonal oscillations [Ghil et al., 1991] through paleoclimatic variability [Ghil, 1994], the robust identification of an oscillatory mode in observations or proxy records has gone hand in hand with the description of a Hopf bifurcation in a single model or a full hierarchy of models [Ghil and Robertson, 2000]. Such a bifurcation gives rise, via an oscillatory instability and its nonlinear saturation, to a stable limit cycle. This limit cycle is destabilized in turn, as the forcing on the system increases or the constraints on it (such as viscous or eddy dissipation) decrease; it thus becomes a “ghost limit cycle.” The process of successive bifurcations engenders additional ghost limit cycles and thus leads to multiply periodic, and eventually irregular, behavior [Guckenheimer and Holmes, 1983; Ghil and Childress, 1987; Schuster, 1988].

[204] In the present paper we used seasonal-to-interannual climate variability as the Ariadne’s thread to help guide the interested reader through the labyrinth of methodological exposition. As mentioned in sections 2.2, 3.3, and 4.2, the data-adaptive S/N enhancement obtained by applying SSA to univariate and multivariate climatic time series covering this variability led to the robust identification of separate 4/1- and 4/2-year peaks. An additional, 4/3-year peak [Robertson et al., 1995b; Ghil and Robertson, 2000] completes a set of three subharmonics of the seasonal cycle that characterize the Devil’s staircase mechanism of interaction between the ENSO’s intrinsic, self-sustained oscillation in the coupled ocean-atmosphere system and the seasonal forcing. This mechanism involves partial phase locking between the two oscillations and has been studied in detail in simple and intermediate ENSO models [Chang et al., 1994; Jin et al., 1994; Tziperman et al., 1994; Saunders and Ghil, 2001], in which the period of the intrinsic ENSO cycle varies between 2 and 3 years, depending on models and parameters.

[205] The separation of two or three peaks (quasiquadrennial, quasi-biennial, and sometimes but not al-

ways, 16–17 months) and the spatiotemporal variability associated with them have been ascertained in various data sets [Rasmusson et al., 1990; Jiang et al., 1995a], as well as in coupled general circulation models [Robertson et al., 1995a, 1995b; Ghil and Robertson, 2000]. The Devil’s staircase thus provides the most plausible explanation so far for the warm events peaking typically in boreal winter, as well as for the irregularity of the El Nin˜os’ spacing from one warm event to the next (see also discussion at the end of section 2.4 and further below).

[206] A similar dialog between spectral studies of interdecadal variability and dynamical studies of oscillatory model behavior is taking shape. Interdecadal modes of variability at 10–11, 14–15, and 25–27 years were initially identified, by combining the application of various spectral methods described in sections 2 and 3, to wit, SSA, MEM, and MTM, in both global [Ghil and Vautard, 1991; Vautard et al., 1992] and regional [Plaut et al., 1995] time series. Allen and Smith [1994, 1996] and Mann and Lees [1996] examined further the level of significance of those spectral features against a red-noise background. Allen and Smith [1994] described the spatial patterns associated with the variability at 10–11 and 25–27 years by using a method related to M-SSA.

[207] The spectral peak at 14–15 years was confirmed by SSA of coral reef proxy records from the tropical South Pacific by Quinn et al. [1993]. Mann and Park [1994] described this mode’s spatial pattern on a global scale by using MTM-related multichannel methods applied to instrumental temperature data [see also Mann and Park, 1999]. Variability in the South Atlantic basin with a near periodicity of 14–16 years has been described by Venegas et al. [1997] and Robertson and Mechoso [2000].

[208] On the other hand, a plethora of oscillatory mechanisms is emerging in two-dimensional [Quon and Ghil, 1995], as well as in fully three-dimensional [Weaver et al., 1993; Chen and Ghil, 1995; Rahmstorf, 1995], models of the ocean’s thermohaline circulation (see summary table, with further references, given by Ghil [1994]). Coupled ocean-atmosphere models are also producing decadal and interdecadal oscillations that seem to resemble the purely oceanic ones [Delworth et al., 1993; Chen and Ghil, 1996] or differ from them in substantial ways [Latif and Barnett, 1994; Robertson, 1996].

[209] As in the case of ENSO variability, a full hierarchy of models will probably be needed to clarify the connections between the (dimly) observed and the (imperfectly) modeled oscillations on the decadal and interdecadal timescales. A particularly interesting set of questions deals with the 14–15 year oscillation and its pattern and physical causes. The details of its spatiotemporal evolution in the North Atlantic have been described by Moron et al. [1998], and their implications for prediction have been outlined by Sutton and Allen [1997]. These details seem to point to the intrinsic variability of the North Atlantic’s wind-driven circulation as

a likely source [Jiang et al., 1995c; Speich et al., 1995; Dijkstra and Molemaker, 1999]. Chao et al. [2000], on the other hand, have described a 15–20 year oscillation encompassing the entire Pacific basin’s sea surface temperatures and roughly symmetric about the equator. Its approximate subharmonic, with a period of 31–35 years, appears in coral records of both 18O and 13C[Quinn et al., 1993; Boiseau et al., 1999], as well as in 2300 years of tree ring records from Tasmania [Cook et al., 1995].

[210] Are the three oscillations, in the North Atlantic, South Atlantic, and Pacific, phase-locked, as suggested by Mann and Park [1994]? If so, do they have a common origin that is purely oceanic, or is it due to coupled ocean-atmosphere processes? If not, what are their separate origins?

[211] An important aspect of nonlinear oscillations in a complex system with multiple timescales, like the climate system, is their modulation in amplitude, phase, and frequency (see Table 3). We showed that SSA can follow well, via reconstructed components (RCs), variations in signal amplitude and phase that are associated with a fairly broad spectral peak [Ghil and Mo, 1991a; Plaut and Vautard, 1994; Dettinger and Ghil, 1998]. MTM-based harmonic analysis can be adapted, by using a sliding window, to follow the slow shift in time of a sharp line’s frequency [Yiou et al., 1991; Birchfield and Ghil, 1993]. Wavelet analysis provides an even more natural way of following quasi-adiabatic, gradual changes in the natural frequency of a climatic oscillator [Meyers et al., 1993; Yiou et al., 1995]. Suitable significance criteria for wavelet analysis results [Flandrin, 1999] need to be adapted further to the problems of following slow changes in frequency, as well as in amplitude and phase, of climate oscillations.

[212] We showed that multiscale SSA, which can be viewed as a data-adaptive form of wavelet analysis, is a novel and useful tool for the reliable identification of sharp, relatively sudden changes in frequency [Yiou et al., 2000]. Its results, when applied to SOI, support further the Devil’s staircase theory of ENSO, by highlighting the sudden jump in the low-frequency oscillation’s periodicity in the early 1960s (see also the discussion of secular warming in the tropical Pacific and its effects on the evolution of ENSO variability over the twentieth century by Park and Mann [2000]).

## 5.3. Implications for Prediction

[213] In the previous section we discussed the need for validating physical models of a spectrally detected oscillatory mode by formulating and verifying theoretical predictions of the oscillation’s features, spatial or temporal, that have not yet been observed. There is, in climate dynamics and other geosciences, another type of prediction that can greatly help increase confidence in the description and explanation of the various time series generated by a given process, namely, the forecasting of the process’s future evolution in time. In fact, this is also one of the main purposes of time series

analysis [Wiener, 1949; Box and Jenkins, 1970; Priestley, 1981b; Ghil, 1997].

[214] The combination of SSA with MEM provides an immediate application of the spectral methods discussed herein to prediction. The key idea, illustrated in section 3.3, is that each significant RC obtained from an SSA analysis is a narrowband time series. It can therefore be predicted fairly robustly by computing a low-order AR(M) process that fits this RC over the time interval available, up to the present epoch. The separate RC predictions can then be combined to form a partial reconstruction of the entire time series’ future evolution [Keppenne and Ghil, 1992; Vautard et al., 1992].

[215] The decision about which RCs to use for this SSA-MEM prediction is based on a trade-off between the amount of variance one hopes to predict and the reliability of the prediction. The former consideration suggests using all significant components (see discussion in sections 2.2 and 2.3), the latter suggests restricting oneself to the oscillatory ones [Plaut et al., 1995; Ghil and Jiang, 1998]. The accuracy of the prediction depends, in either case, on the extent to which the available data from the past do determine the regular, i.e., periodic and multiply periodic, behavior of the time series. Instrumental temperature data over the last few centuries do not seem, for instance, to determine sufficiently well the behavior of global [Ghil and Vautard, 1991] or local [Plaut et al., 1995] temperatures to permit a reliable climate forecast on the decadal timescale by this SSA- MEM method [Ghil, 1997].

[216] On the seasonal-to-interannual timescale, it appears that the doubly periodic variability associated with the low-frequency and quasi-biennial ENSO modes is sufficiently large and regular to help prediction substantially. We saw in section 2.2 that these two modes capture 43% of the variance in the SOI time series and that their constructive interference accounts essentially for all strong and moderate El Nin˜os and La Nin˜as (see Figure 6). Table 4 shows that the SSA-MEM method performs as well as, or better than, two other statistical methods and three dynamical models, including a fully coupled GCM. This does not mean that dynamical ENSO models ought to be abandoned. It does mean, though, that they have to meet higher standards of forecast skill than beating the classical benchmark of “damped persistence,” i.e., persistence gradually regressing to climatology.

[217] More important, the relatively high accuracy of the SSA-MEM forecast supports the essential role played by the two oscillatory modes, low-frequency and quasi-biennial, in ENSO variability. It emphasizes therewith the necessity for dynamical models to simulate the correct period, amplitude, and phase of these two modes. Once a physical model does that, it can proceed to capture other aspects of ENSO dynamics, which are probably crucial in predicting the magnitude of extreme events, like the 1997–1998 El Nin˜o, or the extratropical aspects of seasonal-to-interannual climate variability.

TABLE 4. Comparison of 6-Month-Lead Skill of ENSO Forecast Models [After Ghil and Jiang, 1998]a

|                           | Dynamical                |                                                                  |                                         |                                             | Statistical                    |                          |
|---------------------------|--------------------------|------------------------------------------------------------------|-----------------------------------------|---------------------------------------------|--------------------------------|--------------------------|
|                           |                          |                                                                  |                                         | Barnston and                                |                                |                          |
|                           | Zebiak and Cane [1987]   | Barnett et al. [1993]                                            | Ji et al. [1994]                        | Ropelewski [1992]                           | Van den Dool [1994]            | Jiang et al. [1995b]     |
| Model                     | physical: simple coupled | hybrid: physical ocean model coupled to a statistical atmosphere | physical: coupled ocean- atmosphere GCM | statistical: canonical correlation analysis | empirical: constructed analogs | statistical: SSA and MEM |
| Predicted SST region, for | Niño-3                   | central Pacific                                                  | Niño-3.4                                | Niño-3.4                                    | Niño-3.4                       | Niño-3                   |
| 5°N-5 S                   | 90°-150°W                | 140°–180°W                                                       | 120°–170°W                              | 120°–170°W                                  | 120°-170°W                     | 90°–150°W                |
| Period of record          | 1970–1993                | 1966–1993                                                        | 1984–1993                               | 1956-1993                                   | 1956–1993                      | 1984–1993                |
| Skill (1982–1993)         |                          |                                                                  |                                         |                                             |                                |                          |
| Corr                      | 0.62                     | 0.65                                                             | 0.69                                    | 0.66                                        | 0.66                           | 0.74                     |
| RMSE“                     | 0.95                     | 0.97                                                             | 0.83                                    | 0.89                                        | 0.89                           | 0.50                     |
| SDa                       | 1.08                     | 1.10                                                             | 1.00                                    | 1.11                                        | 1.11                           | 1.00                     |

“The first three models are dynamical, while the last three are statistical. Columns 2–5 are based on information from Barnston et al. [1994];

see further description of models and validation methodology in their paper and by Ghil and Jiang [1998]. SSA-MEM forecasts (rightmost

column) have continued to be equally skillful in real-time forecasting since their early prediction of the 1997–1998 El Niño [Saunders et al., 1997].

bCorrelation.

‘Root-mean-square error.

4Standard deviation.

[z18] To conclude, spectral methods of time series analysis and prediction are intimately connected with the nonlinear dynamics of climate. Advances in the methodology have benefited from the deeper insights into the study of time series that dynamical systems theory provides. These advances are contributing in turn to a better understanding and prediction of climate phenomena and processes.

## APPENDIX A: SSA, SPATIAL EOF’S, AND THE KARHUNEN-LOEVE THEOREMS

## A1. Spatial and Temporal EOFs

[219] Table A1 outlines the formal analogy between SSA and the principal component analysis (PCA) of variability in spatial fields. The key idea in both cases is to identify the main patterns of this variability, in decreasing order of the associated variance. This idea is carried out by diagonalizing the appropriate covariance or correlation matrix, as shown in Table A1.

[220] The eigenvectors of this matrix are called empirical orthogonal functions (EOFs) in the meteorological literature. We refer to Preisendorfer [1988] for the long history of the meteorological and oceanographic applications and for references to the early work of I. Holmström, J. E. Kutzbach, E. N. Lorenz, and W. D. Sellers. In the fluid mechanics literature the whole analysis of turbulent fields by the principal component approach has become known as proper orthogonal decomposition (POD). An excellent discussion and many more references are given in chapter 3 of Holmes et al. [1996].

[221] The rigorous mathematical foundation for the spectral representation of random fields is analogous to that of orthonormal bases for the solutions of the classical equations of mathematical physics [Courant and Hilbert, 1953, 1962]. In the case of random fields that possess finite first- and second-order moments, the counterpart of the linear partial differential operator being diagonalized is the two-point covariance operator. The appropriate theorems have been proven in the 1940s by Kosambi [1943], Loève [1945], and Karhunen

TABLE A1. Analogy Between Karhunen-Loève Decomposition in Space (Traditional or Spatial EOFs) and Time

(Temporal EOFs)

| Spatial EOFs                 |                                                                                                                                                                                                                                                                                      | SSA                                |
|------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| (x, t) = 2k(t)pk (x) x-space | \$C _ { \Phi } ( x , y ) = \mathbb { C } \{ \phi ( x , \omega ) \phi ( y , \omega ) \} \equiv 1 / T \int _ 0 ^ T \phi ( x , t ) \phi ( y , t ) d t ^ a \quad C _ X ( s ) = \mathbb { C } \{ X ( ( - ) , \omega ) X ( s , \omega ) \} \equiv 1 / T \int _ 0 ^ T X ( t ) X ( t + s )\$ | X(t + s) = SA_{k()p{k}(s) 5-lag dt |
| C_0_k (x) = X k Pk (x) b     |                                                                                                                                                                                                                                                                                      | Cxp(s) = X k Pk (s) b              |

\*The expectation operator € represents averaging over a theoretical ensemble of realizations denoted by \omega. This is approximated by an

average over epochs t. See text for the rest of the notation.

bThe covariance operators  $C _ { \Phi }$  and  $C _ { X }$  are approximated in practice by the corresponding matrices  $\mathbf { C } _ { \Phi }$  and  $\mathbf { C } _ { X }$ .

[1946]. Mathematically rigorous results in the time domain, rather than the spatial domain, assume that the univariate stochastic process is weakly stationary or stationary in the wide sense [see Hannan, 1960; Ghil and Taricco, 1997; Mallat, 1998]. Wide-sense stationarity requires the process to have the same finite mean and finite variance at each time t and a lag-autocorrelation function that is finite for all lags and depends only on lag.

[222] The covariance matrices obtained when discretizing the spatially continuous random fields or timecontinuous processes of Karhunen-Loe`ve theory are often quite large. Because of their symmetry, the singular value decomposition (SVD) of these matrices is especially simple [Golub and Van Loan, 1996, section 2.5], and hence it is the method of choice for their diagonalization. SVD is, in fact, one of the most widely used algorithms in the whole of numerical linear algebra.

[223] It seems that Colebrook [1978] was the first one to observe in the oceanographic literature that the eigenvectors of the lag-correlation matrix are data-adaptive band-pass filters in the time domain. He used this observation to improve the spectral analysis of zooplankton records in the North Atlantic, grouped either by species or by area into “spatial” eigenvectors. Vautard and Ghil [1989] noticed the special role played by pairs of nearly equal eigenvalues that are associated with temporal EOFs in phase quadrature, as well as their connection to an efficient representation of anharmonic limit cycles.

[224] Barnett and Hasselmann [1979] proposed the use of spatial EOFs that incorporate a given number of lags for the prediction of atmospheric and oceanic fields in the tropical Pacific. Weare and Nasstrom [1982] coined the term extended EOF (EEOF) analysis for their use of PCA to study variability in a sliding time window of meteorological and oceanographic fields. Lau and Chan [1985] applied this analysis to outgoing longwave radiation data over the Indian and tropical Pacific oceans.

[225] All these EEOF applications used a small and fixed number of lags: two in the case of Lau and Chan [1985], three for Weare and Nasstrom [1982], and 10 or 12 for Barnett and Hasselmann’s [1979] work. This restriction was essential because of these authors’ retaining the full extent of the spatial information provided.

[226] Kimoto et al. [1991] and Plaut and Vautard [1994], on the other hand, were fully aware of the need to use variable windows in univariate SSA to ensure the statistical significance of the results, while capturing the main periods of interest. To permit the use of large and variable lag windows in multichannel SSA (M-SSA), they recommended prior compression of the spatial information. This compression can be carried out either by spatial averaging [Dettinger et al., 1995b; Jiang et al., 1995a] or by prefiltering that uses spatial EOF analysis [Plaut and Vautard, 1994; Moron et al., 1998].

[227] EEOF analysis and M-SSA are thus both extensions of the classical Karhunen-Loe`ve approach to the

Figure A1. Comparison between PCA, SSA, and EEOFs or M-SSA. The axes are spatial coordinate (or spatial PC label) x, time t, and lag s; discrete values of these variables are labeled by l, n, and j, respectively (courtesy of K.-C. Mo).

analysis of random fields and stationary processes. They both analyze, in one fell swoop, spatiotemporal variability of climatic fields, and both use, more often than not, the classical SVD algorithm of numerical linear algebra. EEOF analysis has its roots in and stays closer to spatial EOF analysis. M-SSA has its roots in univariate SSA and has been developing a battery of statistical significance tests for spatiotemporal variability inspired by those incorporated in the SSA-MTM Toolkit [Plaut and Vautard, 1994; Allen and Robertson, 1996].

## A2. Complementary Windows for M-SSA

[228] Both univariate SSA and conventional PCA analysis are special cases of EEOF or M-SSA analysis: In SSA the number L of channels equals 1, while in PCA the number M of lags is 1. Following Allen and Robertson [1996], both algorithms can be understood in practice in terms of a “window.” These windows are illustrated schematically in Figure A1.

[229] Standard PCA slides a flat and narrow window, of length 1 and width L, over the data set’s N fields, each of which contains L data points. PCA thus identifies the spatial patterns, i.e., the EOFs, which account for a high proportion of the variance in the N views of the data set thus obtained. Equivalently, PCA can be described as sliding a long and narrow, N  1 window across the L input channels and identifying high-variance temporal patterns, i.e., the PCs, in the corresponding L views. In Figure A1 the former view of things corresponds to sliding the 1  L window parallel to the x axis along the t axis. In the latter view one slides an N  1 window that starts out by lying along the t axis parallel to the x axis. In both cases, M  1.

[230] These two different window interpretations carry over into M-SSA. In the first case one proceeds from spatial PCA to EEOFs. To do so, we extend our 1  L window by M lags to form an M  L window that lies in the horizontal ( x, s) plane of Figure A1. By moving this window along the t axis, we search for spatiotemporal patterns, i.e., the EEOFs, that maximize the variance in the  $N ^ { \prime } = N - M + 1$  overlapping views of the time series thus obtained. The EEOFs are the eigenvectors of the LM  LM lag-covariance matrix given by (48)–(50).

[231] The second conceptual route leads from singlechannel SSA to M-SSA. To follow this route, we reduce the length of the  $N \times 1$  window to  $N ^ { \prime } \times$  1. This window still lies initially along the t axis and we search for temporal patterns, i.e., the N--long PCs, that maximize the variance in the M  L views of the time series [Allen and Robertson, 1996; Robertson, 1996]. This is equivalent to SSA of the univariate time series formed by stringing together all the channels of the original multichannel time series end to end, with the complementary window  $N ^ { \prime }$  playing the role of  $M$  in SSA. The (reduced) PCs are the eigenvectors of the  $N ^ { \prime } \times N ^ { \prime }$  reduced covariance matrix with the elements

Cjj- R - 1 LM  l1 L t1  M Xl t  j  1 Xl t  j-  1  . (A1)

[232] This matrix, unlike the LM  LM matrix of (48), is given by

## C R - 1 LM ˜ X˜ Xt . (A2)

In typical climate applications,  $N ^ { \prime } < L M ;$  hence  $\mathbf { C } ^ { ( R ) }$  is smaller than CX and the latter has a null space of dimension  $L M = N '$ . The eigenvectors of  $\tilde { \mathbf { C } } _ { \mathbf { X } }$  that lie outside this null space, i.e., that correspond to nonzero eigenvalues, are identical to those of C(R) .

[233] ACKNOWLEDGMENTS. It is gratifying to thank our past and present SSA, MEM, and MTM collaborators, P. Billant, N. Jiang, C. L. Keppenne, M. Kimoto, J. M. Lees, K.-C. Mo, J. Park, J. D. Neelin, J. M. Pap, M. C. Penland, G. Plaut, E. Simonnet, L. A. Smith, D. Sornette, C. M. Strong, C. Taricco, R. Vautard, R. K. Ulrich, Y. S. Unal and W. Weibel, for the pleasure of working together and exchanging ideas; we hope this review gives credit to the joint work and does not betray their occasionally different ideas. It is a pleasure to thank Tommy Dickey, past editor of Reviews of Geophysics, for inviting the paper and thus motivating us to bring it all together, and Jeffrey Park, Yohan Guyado, and Michael Perfit for their constructive comments on the original typescript. The dedication of F. Fleuriau in helping finalize the text is greatly appreciated, as is the help of J. Meyerson with the figures. M.G.’s spectral methods work was supported by an NSF Special Creativity Award. M.R.A. was supported by a NOAA Postdoctoral Fellowship in Climate and Global and Change (1994–1995), K.I. was supported by NASA grant NAG5-9294, D.K., F.V., and the further development and maintenance of the SSA-MTM Toolkit were supported by NSF grant ATM- 0082131, A.W.R. was supported by DOE grant DE-FG03- 98ER62615, and P.Y. was supported by the French Commissariat a`l’Energie Atomique. M.G. is also indebted to the French Acade´mie des Sciences for the Elf-Aquitaine/CNRS Chair (1996) that provided the necessary leisure for the writing of this review’s first draft and to his hosts over the years at the Ecole Normale Supe´rieure (ENS) in Paris, the De´partement Terre-Atmosphe`re-Oce´an of the ENS, and the Laboratoire de Me´te´orologie Dynamique du CNRS. Thomas Torgersen was the Editor responsible for this paper.

He thanks Jeffrey J. Park for the technical review and Michael Perfit and Yohan Guyudo for cross-disciplinary reviews.

REFERENCES Abarbanel, H. D. I., Analysis of Observed Chaotic Data, 272 pp., Springer-Verlag, New York, 1996. Akaike, H., Fitting autoregressive models for prediction, Ann. Inst. Stat. Math., 21, 243–247, 1969. Akaike, H., A new look at the statistical model identification, IEEE Trans. Autom. Control, 19, 716–723, 1974. Allen, M., Interactions between the atmosphere and oceans on time scales of weeks to years, Ph.D. thesis, 202 pp., Univ. of Oxford, Oxford, England, 1992. Allen, M. R., and A. W. Robertson, Distinguishing modulated oscillations from coloured noise in multivariate data sets, Clim. Dyn., 12, 775–784, 1996. Allen, M., and L. A. Smith, Investigating the origins and significance of low-frequency modes of climate variability, Geophys. Res. Lett., 21, 883–886, 1994. Allen, M. R., and L. A. Smith, Monte Carlo SSA: Detecting irregular oscillations in the presence of coloured noise,  
J. Clim., 9, 3373–3404, 1996. Allen, M. R., and L. A. Smith, Optimal filtering in singular spectrum analysis, Phys. Lett. A, 234, 419–428, 1997. Allen, M. R., P. Read, and L. Smith, Temperature timeseries?, Nature, 355, 686, 1992a. Allen, M. R., P. Read, and L. Smith, Temperature oscillations, Nature, 359, 679, 1992b. Arneodo, A., F. Argoul, J. F. Muzy, and M. Tabard, Beyond classical multifractal analysis using wavelets: Uncovering a multiplicative process hidden in the geometrical complexity of diffusion limited aggregates, Fractals, 1, 629–649, 1993. Arnold, L., Stochastic Differential Equations: Theory and Applications, 228 pp., John Wiley, New York, 1974. Arnold, V. I., Ordinary Differential Equations, 280 pp., MIT Press, Cambridge, Mass., 1973. Arnold, V. I., Geometrical Methods in the Theory of Ordinary Differential Equations, Springer-Verlag, New York, 1983. Bak, P., The Devil’s staircase, Phys. Today, 39, 38–45, 1986. Barnett, T. P., and K. Hasselmann, Techniques of linear prediction, with application to oceanic and atmospheric fields in the tropical Pacific, Rev. Geophys., 17, 949–968, 1979. Barnett, T. P., M. Latif, N. Graham, M. Flu¨gel, S. Pazan, and  
W. White, ENSO and ENSO-related predictability, part I, Prediction of equatorial Pacific sea surface temperature with a hybrid coupled ocean-atmosphere model, J. Clim., 6, 1545–1566, 1993. Barnston, A. G., and C. F. Ropelewski, Prediction of ENSO episodes using canonical correlation analysis, J. Clim., 5, 1316–1345, 1992. Barnston, A. G., et al., Long-lead seasonal forecasts—Where do we stand?, Bull. Am. Meteorol. Soc., 75, 2097–2114, 1994. Benoist, J. P., Analyse spectrale de signaux glaciologiques: Etude des glaces se´dimentaires de´pose´es a` Dome C, Morphologie du lit d’un glacier, Ph.D. thesis, Univ. of Grenoble, Grenoble, France, 1986. Berger, A. L., J. L. Melice, and L. Hinnov, A strategy for frequency spectra of Quaternary climate records, Clim. Dyn., 5, 227–240, 1991. Birchfield, G. E., and M. Ghil, Climate evolution in the Pliocene-Pleistocene as seen in deep sea 18O records and in simulations: Internal variability versus orbital forcing, J. Geophys. Res., 98, 10,385–10,399, 1993. Blackman, R. B., and J. W. Tukey, The Measurement of Power Spectra From the Point of View of Communication Engineering, Dover, Mineola, N. Y., 1958.

Bloomfield, P., Fourier Analysis of Time Series: An Introduction, John Wiley, New York, 1976. Boiseau, M., M. Ghil, and A. Juillet-Leclerc, Trends and interdecadal variability from south-central Pacific coral records, Geophys. Res. Lett., 26, 2881–2884, 1999. Box, G. E. P., and G. M. Jenkins, Time Series Analysis, Forecasting and Control, Holden-Day, Boca Raton, Fla., 1970. Broomhead, D. S., and G. P. King, Extracting qualitative dynamics from experimental data, Phys. D, 20, 217–236, 1986a. Broomhead, D. S., and G. P. King, On the qualitative analysis of experimental dynamical systems, in Nonlinear Phenomena and Chaos, edited by S. Sarkar, pp. 113–144, Adam Hilger, Bristol, England, 1986b. Broomhead, D. S., R. Jones, and G. P. King, Topological dimension and local coordinates from time series data, J. Phys. A, 20, 563–569, 1987. Burg, J. P., Maximum entropy spectral analysis, paper presented at the 37th Annual International Meeting of the Society of Exploration Geophysicists, Oklahoma City, Okla., 1967. (Published in Modern Spectrum Analysis, edited by D. G. Childers, pp. 42–48, IEEE Press, Piscataway, N. J., 1978.) Chang, P., B. Wang, T. Li, and L. Ji, Interactions between the seasonal cycle and the Southern Oscillation: Frequency entrainment and chaos in an intermediate coupled oceanatmosphere model, Geophys. Res. Lett., 21, 2817–2820, 1994. Chao, Y., M. Ghil, X. Li, and J. C. McWilliams, Pacific interdecadal variability in this century’s sea surface temperatures, Geophys. Res. Lett., 27, 2261–2264, 2000. Chappellaz, J., J. M. Barnola, D. Raynaud, Y. S. Korotkevitch, and C. Lorius, Ice-core record of atmospheric methane over the past 160,000 years, Nature, 345, 127–131, 1990. Chatfield, C., The Analysis of Time Series: An Introduction, 3rd ed., 286 pp., Chapman and Hall, New York, 1984. Chen, F., and M. Ghil, Interdecadal variablity of the thermohaline circulation and high-latitude surface fluxes, J. Phys. Oceanogr., 25, 2547–2568, 1995. Chen, F., and M. Ghil, Interdecadal variability in a hybrid coupled ocean-atmosphere model, J. Phys. Oceanogr., 26, 1561–1578, 1996. Childers, D. G. (Ed.), Modern Spectrum Analysis, 331 pp., IEEE Press, Piscataway, N. J., 1978. Cochrane, D., and G. H. Orcutt, Application of least squares regression to relationships containing autocorrelated error terms, J. Am. Stat. Assoc., 44, 32–61, 1949. Colebrook, J. M., Continuous plankton records: Zooplankton and environment, Northeast Atlantic and North Sea, Oceanol. Acta, 1,9–23, 1978. Constantin, P., C. Foias, B. Nicolaenko, and R. Temam, Integral Manifolds and Inertial Manifolds for Dissipative Partial Differential Equations, 122 pp., Springer-Verlag, New York, 1989. Cook, E. R., B. M. Buckley, and R. D. D’Arrigo, Interdecadal temperature oscillations in the Southern Hemisphere: Evidence from Tasmanian tree rings since 300 B. C., in National Natural Climate Variability on Decade-to-Century Time-Scales, edited by D. G. Martinson et al., pp. 523–532, Natl. Acad. Press, Washington, D. C., 1995. Courant, R., and D. Hilbert, Methods of Mathematical Physics, vol. I, 560 pp., Wiley-Interscience, New York, 1953. Courant, R., and D. Hilbert, Methods of Mathematical Physics, vol. II, 830 pp., Wiley-Interscience, New York, 1962. Daubechies, I., Ten Lectures on Wavelets, Soc. for Ind. and Appl. Math., Philadelphia, Pa., 1992. Delprat, N., B. Escude´, P. Guillemain, R. Kronland-Martinet,  
P. Tchamitchian, and B. Torre´sani, Asymptotic wavelet and Gabor analysis: Extraction of instantaneous frequencies, IEEE Trans. Inf. Theory, 38, 644–664, 1992. Delworth, T., S. Manabe, and R. Stouffer, Interdecadal variations of the thermohaline circulation in a coupled oceanatmosphere model, J. Clim., 6, 1993–2011, 1993. Dettinger, M. D., and M. Ghil, Seasonal and interannual variations of atmospheric CO2 and climate, Tellus, Ser. B, 50,1–24, 1998. Dettinger, M. D., M. Ghil, C. M. Strong, W. Weibel, and P. Yiou, Software expedites singular-spectrum analysis of noisy time series, Eos Trans. AGU, 76(2), 12, 14, 21, 1995a. (Version 4.0 available as freeware on the World Wide Web at http://www.atmos.ucla.edu/tcd.) Dettinger, M. D., M. Ghil, and C. Keppenne, Interannual and interdecadal variability in United States surface-air temperatures, 1910–1987, Clim. Change, 31, 35–66, 1995b. Dijkstra, H., and J. Molemaker, Imperfections of the North Atlantic wind-driven ocean circulation: Continental geometry and wind stress, J. Mar. Res., 57,1–28, 1999. Drazin, P. G., and G. P. King, Introduction, Phys. D, 58,7–11, 1992. Eckmann, J.-P., Roads to turbulence in dissipative dynamical systems, Rev. Mod. Phys., 53, 643–654, 1981. Eckmann, J.-P., and D. Ruelle, Ergodic theory of chaos and strange attractors, Rev. Mod. Phys., 57, 617–656, 1985. (Correction, Rev. Mod. Phys., 57, 1115, 1985.) Egger, J., POPs and MOPs, Clim. Dyn., 15, 561–568, 1999. Elsner, J. B., and A. A. Tsonis, Do bidecadal oscillations exist in the global temperature record?, Nature, 353, 551–553, 1991. Farge, M., Wavelet transforms and their applications to turbulence, Annu. Rev. Fluid Mech., 24, 395–457, 1992. Farmer, J. D., E. Ott, and J. A. Yorke, The dimension of chaotic attractors, Phys. D, 7, 153–180, 1983. Feigenbaum, M. J., Quantitative universality for a class of non-linear transformations, J. Stat. Phys., 19, 25–52, 1978. Feigenbaum, M. J., L. P. Kadanoff, and S. J. Shenker, Quasiperiodicity in dissipative systems: A renormalization group analysis, Phys. D, 5, 370–386, 1982. Feller, W., An Introduction to Probability Theory and Its Applications, 3rd ed., vol. I, 509 pp., John Wiley, New York, 1968. Feller, W., An Introduction to Probability Theory and Its Applications, 2nd ed., vol. II, 699 pp., John Wiley, New York, 1971. Flandrin, P., Time-Frequency/Time-Scale Analysis, 386 pp., Academic, San Diego, Calif., 1999. Foias, C., A. E. Frazho, and P. J. Sherman, A geometric approach to the maximum likelihood spectral estimator of sinusoids in noise, IEEE Trans. Inf. Theory, 34, 1066–1070, 1988. Fraedrich, K., Estimating the dimension of weather and climate attractors, J. Atmos. Sci., 43, 419–432, 1986. Fraedrich, K., and H. Boettger, A wavenumber-frequency analysis of the 500 mb geopotential at 50N, J. Atmos. Sci., 35, 745–750, 1978. Gabor, D., Theory of communication, J. Inst. Electr. Eng., 93, 429–457, 1946. Ghil, M., Cryothermodynamics: The chaotic dynamics of paleoclimate, Phys. D, 77, 130–159, 1994. Ghil, M., The SSA-MTM toolkit: Applications to analysis and prediction of time series, Proc. SPIE Int. Soc. Opt. Eng., 3165, 216–230, 1997. Ghil, M., and S. Childress, Topics in Geophysical Fluid Dynamics: Atmospheric Dynamics, Dynamo Theory and Climate Dynamics, 485 pp., Springer-Verlag, New York, 1987. Ghil, M., and N. Jiang, Recent forecast skill for the El Nin˜o– Southern Oscillation, Geophys. Res. Lett., 25, 171–174, 1998. Ghil, M., and K. C. Mo, Intraseasonal oscillations in the global

atmosphere, part I, Northern Hemisphere and tropics, J. Atmos. Sci., 48, 752–779, 1991a. Ghil, M., and K. C. Mo, Intraseasonal oscillations in the global atmosphere, part II, Southern Hemisphere, J. Atmos. Sci., 48, 780–790, 1991b. Ghil, M., and A. W. Robertson, Solving problems with GCMs: General circulation models and their role in the climate modeling hierarchy, in General Circulation Model Development: Past, Present and Future, edited by D. Randall, pp. 285–325, Academic, San Diego, Calif., 2000. Ghil, M., and C. Taricco, Advanced spectral analysis methods, in Past and Present Variability of the Solar-Terrestrial System: Measurement, Data Analysis and Theoretical Models, edited by G. C. Castagnoli and A. Provenzale, pp. 137–159, Soc. Ital. di Fis., Bologna, Italy, 1997. Ghil, M., and R. Vautard, Interdecadal oscillations and the warming trend in global temperature time series, Nature, 350, 324–327, 1991. Ghil, M., and P. Yiou, Spectral methods: What they can and cannot do for climatic time series, in Decadal Climate Variability: Dynamics and Predictability, edited by D. Anderson and J. Willebrand, pp. 445–481, Springer-Verlag, New York, 1996. Ghil, M., M. Kimoto, and J. D. Neelin, Nonlinear dynamics and predictability in the atmospheric sciences, U.S. Natl. Rep. Int. Union Geod. Geophys. 1987–1991, Rev. Geophys., 29, 46–55, 1991. Gilman, D. L., F. J. Fuglister, and J. J. Mitchell, On the power spectrum of “red noise,” J. Atmos. Sci., 20, 182–184, 1963. Gleick, J., Chaos: Making a New Science, 354 pp., Viking, New York, 1987. Golub, G. H., and C. F. Van Loan, Matrix Computations, 3rd ed., 642 pp., Johns Hopkins Univ. Press, Baltimore, Md., 1996. Grassberger, P., and I. Procaccia, Measuring the strangeness of strange attractors, Phys. D, 9, 189–208, 1983. Guckenheimer, J., and P. Holmes, Nonlinear Oscillations, Dynamical Systems and Bifurcations of Vector Fields, 459 pp., Springer-Verlag, New York, 1983. Hannan, E. J., Time Series Analysis, 152 pp., Methuen, New York, 1960. Hannan, E. J., Multiple Time Series, 536 pp., John Wiley, New York, 1970. Hasan, T., Complex demodulation: Some theory and applications, in Handbook of Statistics 3: Time Series in the Frequency Domain, edited by D. R. Brillinger and P. R. Krishnaiah, pp. 125–156, North Holland, New York, 1983. Hasselmann, K., Stochastic climate models, Tellus, 6, 473–485, 1976. Hasselmann, K., PIPs and POPs: The reduction of complex dynamical systems using principal interaction and principal oscillation patterns, J. Geophys. Res., 93, 11,015–11,021, 1988. Haykin, S., and S. Kessler, Prediction-error filtering and maximum-entropy spectral estimation, in Nonlinear Methods of Spectral Analysis, edited by S. Haykin, pp. 9–72, Springer- Verlag, New York, 1983. Holmes, P., J. L. Lumley, and G. Berkooz, Turbulence, Coherent Structures, Dynamical Systems and Symmetry, Cambridge Univ. Press, New York, 1996. Intergovernmental Panel on Climate Change, Climate Change: The IPCC Scientific Assessment, edited by J. T. Houghton,  
G. J. Jenkins, and J. J. Ephraums, 365 pp., Cambridge Univ. Press, New York, 1990. Jenkins, G. M., and D. G. Watts, Spectral Analysis and Its Applications, Holden-Day, Boca Raton, Fla., 1968. Ji, M., A. Kumar, and A. Leetmaa, An experimental coupled forecast system at the National Meteorological Center: Some early results, Tellus, Ser. A, 46, 398–418, 1994. Jiang, N., D. Neelin, and M. Ghil, Quasi-quadrennial and quasi-biennial variability in the equatorial Pacific, Clim. Dyn., 12, 101–112, 1995a. Jiang, N., M. Ghil, and D. Neelin, Forecasts of equatorial Pacific SST anomalies by using an autoregressive process and singular spectrum analysis, in Experimental Long-Lead Forecasts Bulletin, vol. 4, no. 1, pp. 24–27, Natl. Cent. for Environ. Predict., Camp Springs, Md., 1995b. Jiang, S., F.-F. Jin, and M. Ghil, Multiple equilibria, periodic, and aperiodic solutions in a wind-driven, double-gyre, shallow-water model, J. Phys. Oceanogr., 25, 764–786, 1995c. Jin, F.-F., J. D. Neelin, and M. Ghil, El Nin˜o on the Devil’s staircase: Annual subharmonic steps to chaos, Science, 264, 70–72, 1994. Jin, F.-F., J. D. Neelin, and M. Ghil, El Nin˜o/Southern Oscillation and the annual cycle: Subharmonic frequency-locking and aperiodicity, Phys. D, 98, 442–465, 1996. Jouzel, J., et al., Extending the Vostok ice-core record of paleoclimate to the penultimate glacial period, Nature, 364, 407–412, 1993. Kaplan, J. L., and J. A. Yorke, Chaotic behavior of multidimensional difference equations, in Lect. Not. in Math., vol. 730, Functional Differential Equations and Approximation of Fixed Points, edited by H. O. Peitgen and H. O. Walther, pp. 228–237, Springer-Verlag, New York, 1979. Karhunen, K., Zur Spektraltheorie stochastischer Prozesse, Ann. Acad. Sci. Fenn. Ser. A1, Math. Phys., 34, 1946. Kay, S. M., Modern Spectral Analysis: Theory and Applications, 543 pp., Prentice-Hall, Old Tappan, N. J., 1988. Kendall, M., and A. Stuart, The Advanced Theory of Statistics, vol. 2, 4th ed., Macmillan, Old Tappan, N. J., 1977. Keppenne, C. L., and M. Ghil, Adaptive filtering and prediction of the Southern Oscillation Index, J. Geophys. Res., 97, 20,449–20,454, 1992. Keppenne, C. L., and M. Ghil, Adaptive filtering and prediction of noisy multivariate signals: An application to subannual variability in atmospheric angular momentum, Int. J. Bifurc. Chaos, 3, 625–634, 1993. Kimoto, M., and M. Ghil, Multiple flow regimes in the Northern Hemisphere winter, part II, Sectorial regimes and preferred transitions, J. Atmos. Sci., 50, 2645–2673, 1993. Kimoto, M., M. Ghil, and K. C. Mo, Spatial structure of the extratropical 40-day oscillation, in Proceedings of the 8th Conference on Atmospheric and Oceanic Waves and Stability, pp. 115–116, Am. Meteorol. Soc., Boston, Mass., 1991. Koch, D. M., and M. E. Mann, Spatial and temporal variability of 7 Be surface concentration, Tellus, Ser. B, 48, 387–398, 1996. Kosambi, D. D., Statistics in function space, J. Indian Math. Soc., 7, 76–88, 1943. Kumar, P., and E. Foufoula-Georgiou, Wavelet analysis for geophysical applications, Rev. Geophys., 35, 385–412, 1997. Kumaresan, R., and D. W. Tufts, Data-adaptive principal component signal processing, in Proceedings of the Conference on Decision and Control, pp. 949–954, IEEE Press, Piscataway, N. J., 1980. Kuo, C., C. Lindberg, and D. J. Thomson, Coherence established between atmospheric carbon dioxide and global temperature, Nature, 343, 709–713, 1990. Lall, U., and M. Mann, The Great Salt Lake: A barometer of low-frequency climatic variability, Water Resour. Res., 31, 2503–2515, 1995. Lasota, A., and M. C. Mackey, Chaos, Fractals, and Noise: Stochastic Aspects of Dynamics, 2nd ed., Springer-Verlag, New York, 1994. Latif, M., and T. Barnett, Causes of decadal climate variability over the North Pacific and North America, Science, 266, 634–637, 1994. Lau, K. M., and P. H. Chan, Aspects of the 40–50 day oscil-

lation during the northern winter as inferred from outgoing longwave radiation, Mon. Weather Rev., 113, 1889–1909, 1985. Lees, J. M., Reshaping spectrum estimates by removing periodic noise: Application to seismic spectral ratios, Geophys. Res. Lett., 22, 513–516, 1995. Legras, B., and M. Ghil, Persistent anomalies, blocking and variations in atmospheric predictability, J. Atmos. Sci., 42, 433–471, 1985. Leith, C. E., Climate response and fluctuation dissipation, J. Atmos. Sci., 32, 2022–2026, 1975. Lichtenberg, A. J., and M. A. Lieberman, Regular and Chaotic Dynamics, 692 pp., 2nd ed., Springer-Verlag, New York, 1992. Loe`ve, M., Fonctions ale´atoires de second ordre, C. R. Acad. Sci. Paris, 220, 380, 1945. Lorenz, E. N., Deterministic nonperiodic flow, J. Atmos. Sci., 20, 130–141, 1963. Lorenz, E. N., Atmospheric predictability as revealed by naturally occurring analogues, J. Atmos. Sci., 26, 636–646, 1969. MacDonald, G. J., Spectral analysis of time series generated by nonlinear processes, Rev. Geophys., 27, 449–469, 1989. Mallat, S., A Wavelet Tour of Signal Processing, 577 pp., Academic, San Diego, Calif., 1998. Mallat, S., and Z. Zhang, Matching pursuit with time-frequency dictionaries, IEEE Trans. Signal Process., 41, 3397– 3415, 1993. Mandelbrot, B. B., The Fractal Geometry of Nature, 2nd ed., 460 pp., W. H. Freeman, New York, 1982. Man˜´e, R., On the dimension of the compact invariant sets of certain non-linear maps, in Lect Not. in Math., vol. 898, Dynamical Systems and Turbulence, edited by D. A. Rand and L.-S. Young, pp. 230–242, Springer-Verlag, New York, 1981. Mann, M. E., and J. M. Lees, Robust estimation of background noise and signal detection in climatic time series, Clim. Change, 33, 409–445, 1996. Mann, M. E., and J. Park, Spatial correlations of interdecadal variation in global surface temperatures, Geophys. Res. Lett., 20, 1055–1058, 1993. Mann, M. E., and J. Park, Global scale modes of surface temperature variability on interannual to century timescales, J. Geophys. Res., 99, 25,819–25,833, 1994. Mann, M. E., and J. Park, Greenhouse warming and changes in the seasonal cycle of temperature: Model versus observations, Geophys. Res. Lett., 23, 1111–1114, 1996a. Mann, M. E., and J. Park, Joint spatiotemporal modes of surface temperature and sea level pressure variablity in the Northern Hemisphere during the last century, J. Clim., 9, 2137–2162, 1996b. Mann, M. E., and J. Park, Oscillatory spatiotemporal signal detection in climate studies: A multiple-taper spectral domain approach, Adv. Geophys., 41,1–131, 1999. Mann, M. E., U. Lall, and B. Saltzman, Decadal- to centennialscale climate variability: Insights into the rise and fall of the Great Salt Lake, Geophys. Res. Lett., 22, 937–940, 1995a. Mann, M. E., J. Park, and R. S. Bradley, Global interdecadal and century-scale climate oscillations during the past five centuries, Nature, 378, 266–270, 1995b. Meyer, Y., Wavelets and Operators, 223 pp., Cambridge Univ. Press, New York, 1992. Meyer, Y., Wavelets: Algorithms and Applications, 133 pp., Soc. for Ind. and Appl. Math., Philadelphia, Pa., 1993. Meyers, S. D., B. G. Kelly, and J. J. O’Brien, An introduction to wavelet analysis in oceanography and meteorology, with application to the dispersion of Yanai waves, Mon. Weather Rev., 121, 2858–2866, 1993. Mitchell, J. M., An overview of climatic variability and its causal mechanisms, Quat. Res., 6, 481–493, 1976. Mommersteeg, H., M. F. Loutre, R. Young, T. A. Wijmstra, and H. Hooghiemstra, Orbital forced frequencies in the 975,000 year pollen record from Tenagi Philippon (Greece), Clim. Dyn., 11,4–24, 1995. Moron, V., R. Vautard, and M. Ghil, Trends, interdecadal and interannual oscillations in global sea-surface temperatures, Clim. Dyn., 14, 545–569, 1998. Neelin, J. D., A hybrid coupled general circulation model for El Nin˜o studies, J. Atmos. Sci., 47, 674–693, 1990. Neelin, J. D., M. Latif, and F.-F. Jin, Dynamics of coupled ocean-atmosphere models: The tropical problem, Annu. Rev. Fluid Mech., 26, 617–659, 1994. Neelin, J. D., D. S. Battisti, A. C. Hirst, F.-F. Jin, Y. Wakata,  
T. Yamagata, and S. E. Zebiak, ENSO theory, J. Geophys. Res., 103, 14,261–14,290, 1998. Ooms, M., Empirical Vector Autoregressive Modeling, Springer- Verlag, New York, 1988. Ott, E., T. Sauer, and J. A. Yorke (Eds.), Coping with Chaos: Analysis of Chaotic Data and the Exploitation of Chaotic Systems, 418 pp., John Wiley, New York, 1994. Packard, N. H., J. P. Crutchfield, J. D. Farmer, and R. S. Shaw, Geometry from a time series, Phys. Rev. Lett., 45, 712–716, 1980. Palus˘, M., and I. Dvor˘´ak, Singular value decomposition in attractor reconstruction: Pitfalls and precautions, Phys. D, 55, 221–234, 1992. Park, J., Envelope estimation for quasi-periodic geophysical signals in noise: A multitaper approach, in Statistics in the Environmental and Earth Sciences, edited by A. T. Walden and P. Guttorp, pp. 189–219, Edward Arnold, London, 1992. Park, J., and K. A. Maasch, Plio-Pleistocene time evolution of the 100-kyr cycle in marine paleoclimate records, J. Geophys. Res., 98, 447–461, 1993. Park, J., and M. E. Mann, Interannual temperature events and shifts in global temperature: A multiwavelet correlation approach, Earth Interact., 4, 2000. (Available at http:/ EarthInteractions.org) Park, J., C. R. Lindberg, and F. L. I. Vernon, Multitaper spectral analysis of high-frequency seismograms, J. Geophys. Res., 92, 12,675–12,684, 1987. Penland, C., Random forcing and forecasting using principal oscillation pattern analysis, Mon. Weather Rev., 117, 2165– 2185, 1989. Penland, C., A stochastic model of IndoPacific sea surface temperature anomalies, Phys. D, 98, 534–558, 1996. Penland, C., and M. Ghil, Forecasting Northern Hemisphere 700-mb geopotential height anomalies using empirical normal modes, Mon. Weather Rev., 121, 2355–2372, 1993. Penland, C., M. Ghil, and K. Weickmann, Adaptive filtering and maximum entropy spectra, with application to changes in atmospheric angular momentum, J. Geophys. Res., 96, 22,659–22,671, 1991. Percival, D. B., and A. T. Walden, Spectral Analysis for Physical Applications, 583 pp., Cambridge Univ. Press, New York, 1993. Pike, E. R., J. G. McWhirter, M. Bertero, and C. de Mol, Generalized information theory for inverse problems in signal processing, IEE Proc., 131, 660–667, 1984. Plaut, G., and R. Vautard, Spells of low-frequency oscillations and weather regimes in the Northern Hemisphere, J. Atmos. Sci., 51, 210–236, 1994. Plaut, G., M. Ghil, and R. Vautard, Interannual and interdecadal variability in 335 years of central England temperatures, Science, 268, 710–713, 1995. Preisendorfer, R. W., Principal Component Analysis in Meteo-

rology and Oceanography, 425 pp., Elsevier Sci., New York, 1988. Press, W. H., B. P. Flannery, S. A. Teukolski, and W. T. Vettering, Numerical Recipes: The Art of Scientific Computing, 818 pp., Cambridge Univ. Press, New York, 1988. Priestley, M. B., Spectral Analysis and Time Series, vol. 1, Univariate Series, 653 pp., Academic, San Diego, Calif., 1981a. Priestley, M. B., Spectral Analysis and Time Series, vol. 2, Multivariate Series, Prediction and Control, pp. 654–890, Academic, San Diego, Calif., 1981b. Quinn, T. M., F. W. Taylor, and T. J. Crowley, A 173 year stable isotope record from a tropical South Pacific coral, Quat. Sci. Rev., 12, 407–418, 1993. Quon, C., and M. Ghil, Multiple equilibria and stable oscillations in thermosolutal convection at small aspect ratio, J. Fluid Mech., 291, 33–56, 1995 Rahmstorf, S., Bifurcation of the Atlantic thermohaline circulation in response to changes in the hydrological cycle, Nature, 378, 145–149, 1995. Rasmusson, E. M., X. Wang, and C. F. Ropelewski, The biennial component of ENSO variability, J. Mar. Syst., 1, 71–96, 1990. Rayner, N. A., C. K. Folland, D. E. Parker, and E. B. Horton, A new global sea-ice and sea surface temperature (GISST) data set for 1903–1994 for forcing climate models, Hadley Cent. Intern. Not. 69, 13 pp., 1995 Robertson, A. W., Interdecadal variability over the North Pacific in a multi-century climate simulation, Clim. Dyn., 12, 227–241, 1996. Robertson, A. W., and C. R. Mechoso, Interannual and decadal cycles in river flows of southeastern South America,  
J. Clim., 11, 2570–2581, 1998. Robertson, A. W., and C. R. Mechoso, Interannual and interdecadal variability of the South Atlantic Convergence Zone, Mon. Weather Rev., 128, 2947–2957, 2000. Robertson, A. W., C.-C. Ma, C. R. Mechoso, and M. Ghil, Simulation of the tropical Pacific climate with a coupled ocean-atmosphere general circulation model, part I, The seasonal cycle, J. Clim., 8, 1178–1198, 1995a. Robertson, A. W., C.-C. Ma, M. Ghil, and C. R. Mechoso, Simulation of the tropical Pacific climate with a coupled ocean-atmosphere general circulation model, part II, Interannual variability, J. Clim., 8, 1199–1216, 1995b. Ropelewski, C. F., and P. D. Jones, An extension of the Tahiti-Darwin Southern Oscillation index, Mon. Weather Rev., 115, 2161–2165, 1987. Roux, J. C., A. Rossi, S. Bachelart, and C. Vidal, Representation of a strange attractor from an experimental study of chemical turbulence, Phys. Lett. A, 77, 391–393, 1980. Ruelle, D., Small random perturbations of dynamical systems and the definition of attractors, Commun. Math. Phys., 82, 137–151, 1981. Ruelle, D., Deterministic chaos: The science and the fiction, Proc. R. Soc. London, Ser. A, 427, 241–248, 1990. Ruelle, D., and F. Takens, On the nature of turbulence, Commun. Math. Phys., 20, 167–192, 1971. (Correction, Commun. Math. Phys., 23, 343–344, 1971.) Sauer, T., J. A. Yorke, and M. Casdagli, Embedology, J. Stat. Phys., 65, 579–616, 1991. Saunders, A., and M. Ghil, A Boolean delay equation model of ENSO variability, Phys. D, 160, 54–78, 2001. Saunders, A., M. Ghil, and J. D. Neelin, Forecasts of Nin˜o-3 SST anomalies and SOI based on singular spectrum analysis combined with the maximum entropy method (1997–2000), in Experimental Long-Lead Forecasts Bulletin, vol. 6, no. 3, pp. 43–44, Natl. Cent. for Environ. Predict., Camp Springs, Md., 1997. Schuss, Z., Theory and Applications of Stochastic Differential Equations, 321 pp., John Wiley, New York, 1980. Schuster, A., On the investigation of hidden periodicities with application to a supposed 26-day period of meteorological phenomena, J. Geophys. Res., 3, 13–41, 1898. Schuster, H. G., Deterministic Chaos: An Introduction, 2nd ed., 270 pp., Physik-Verlag, Weinheim, Germany, 1988. Shannon, C. E., Communication in the presence of noise, Proc. IRE, 37, 10–21, 1949. Slepian, S., Prolate spheroidal wave functions, Fourier analysis and uncertainty, V, The discrete case, Bell. Syst. Tech. J., 57, 1371–1430, 1978. Smale, S., Differentiable dynamical systems, Bull. Am. Math. Soc., 73, 199–206, 1967. Speich, S., H. Dijkstra, and M. Ghil, Successive bifurcations in a shallow-water model, applied to the wind-driven ocean circulation, Nonlinear Process. Geophys., 2, 241–268, 1995. Stoker, J. J., Nonlinear Vibrations in Mechanical and Electrical Systems, 273 pp., Wiley-Interscience, New York, 1950. Strang, G., Wavelets and dilation equations: A brief introduction, SIAM Rev., 31(4), 614–627, 1989. Sutton, R. T., and M. R. Allen, Decadal predictability of North Atlantic sea surface temperature and climate, Nature, 388, 563–567, 1997. Takens, F., Detecting strange attractors in turbulence, in Lect. Not. in Math., vol. 898, Dynamical Systems and Turbulence, edited by D. A. Rand and L.-S. Young, pp. 366–381, Springer-Verlag, New York, 1981. Temam, R., Infinite-Dimensional Dynamical Systems in Mechanics and Physics, 2nd ed., 648 pp., Springer-Verlag, New York, 1997. Thomson, D. J., Spectrum estimation and harmonic analysis, Proc. IEEE, 70, 1055–1096, 1982. Thomson, D. J., Quadratic-inverse spectrum estimates: Applications to palaeoclimatology, Philos. Trans. R. Soc. London, Ser. A, 332, 539–597, 1990a. Thomson, D. J., Time series analysis of Holocene climate data, Philos. Trans. R. Soc. London, Ser. A, 330, 601–616, 1990b. Thomson, D. J., The seasons, global temperature, and precession, Science, 268, 59–68, 1995. Thomson, D. J., and A. D. Chave, Jackknifed error estimates for spectra, coherences, and transfer functions, in Advances in Spectrum Analysis, edited by S. Haykin, chap. 2, pp. 58–113, Prentice-Hall, Old Tappan, N. J., 1990. Torrence, C., and G. P. Compo, A practical guide to wavelet analysis, Bull. Am. Meteorol. Soc., 79, 61–78, 1998. Tziperman, E., L. Stone, M. A. Cane, and H. Jarosh, El Nin˜o chaos: Overlapping of resonances between the seasonal cycle and the Pacific ocean-atmosphere oscillator, Science, 264, 72–74, 1994. Unal, Y. S., and M. Ghil, Interannual and interdecadal oscillation patterns in sea level, Clim. Dyn., 11, 255–278, 1995. Van den Dool, H. M., Searching for analogues: How long must we wait?, Tellus, Ser. A, 46, 314–324, 1994. Van der Pol, B., Biological rhythms considered as relaxation oscillations, Acta Med. Scand. Suppl., 108, 76–87, 1940. Vautard, R., and M. Ghil, Singular spectrum analysis in nonlinear dynamics, with applications to paleoclimatic time series, Phys. D, 35, 395–424, 1989. Vautard, R., P. Yiou, and M. Ghil, Singular spectrum analysis: A toolkit for short noisy chaotic signals, Phys. D, 58, 95–126, 1992. Venegas, S. A., L. A. Mysak, and D. N. Straub, Atmosphereocean coupled variability in the South Atlantic, J. Clim., 10, 2904–2920, 1997. Von Storch, H., and F. W. Zwiers, Statistical Analysis in Climate Research, 484 pp., Cambridge Univ. Press, New York, 1999. Von Storch, H., T. Bruns, I. Fischer-Bruns, and K. Hassel-

mann, Principal oscillation pattern analysis of the 30- to 60-day oscillation in general circulation model equatorial troposphere, J. Geophys. Res., 93, 11,022–11,036, 1988. Walker, G., On periodicity in series of related terms, Proc. R. Soc. London, Ser. A, 131, 518–532, 1931. Wang, B., and Y. Wang, Temporal structure of the Southern Oscillation as revealed by waveform and wavelet analysis,  
J. Clim., 9, 1586–1598, 1996. Weare, B. C., and J. N. Nasstrom, Examples of extended empirical orthogonal function analyses, Mon. Weather Rev., 110, 784–812, 1982. Weaver, A. J., J. Marotzke, P. F. Cummins, and E. S. Sarachik, Stability and variability of the thermohaline circulation, J. Phys. Oceanogr., 23, 39–60, 1993. Weng, H.-Y., and K.-M. Lau, Wavelets, period-doubling and time-frequency localization with application to satellite data analysis, J. Atmos. Sci., 51, 2523–2541, 1994. Whitney, B., Differentiable manifolds, Ann. Math., 37, 645– 680, 1936. Whittle, P., The simultaneous estimation of a time series harmonic component and covariance structure, Trab. Estadist, 3, 43–57, 1952. Wiener, N., Extrapolation, Interpolation and Smoothing of Stationary Time Series, With Engineering Applications, 163 pp., MIT Press, Cambridge, Mass., 1949. Wiggins, S., Global Bifurcations and Chaos (Analytical Methods), 494 pp., Springer-Verlag, New York, 1988. Yiou, P., Dynamique du pale´oclimat: Des donne´es et des mode`les, Ph.D. thesis, 183 pp., Univ. Pierre et Marie Curie, Paris, 1994. Yiou, P., C. Genthon, J. Jouzel, M. Ghil, H. Le Treut, J. M. Barnola, C. Lorius, and Y. N. Korotkevitch, High-frequency paleovariability in climate and in CO2 levels from Vostok ice-core records, J. Geophys. Res., 96, 20,365–20,378, 1991. Yiou, P., M. Ghil, J. Jouzel, D. Paillard, and R. Vautard, Nonlinear variability of the climatic system, from singular and power spectra of Late Quaternary records, Clim. Dyn., 9, 371–389, 1994. Yiou, P., J. Jouzel, S. Johnsen, and O. E. Ro¨gnvaldsson, Rapid oscillations in Vostok and GRIP ice cores, Geophys. Res. Lett., 22, 2179–2182, 1995. Yiou, P., M. F. Loutre, and E. Baert, Spectral analysis of climate data, Surv. Geophys., 17, 619–663, 1996. Yiou, P., K. Fuhrer, L. D. Meeker, J. Jouzel, S. Johnsen, and  
P. A. Mayewski, Paleoclimatic variability inferred from the spectral analysis of Greenland and Antarctic ice core data,  
J. Geophys. Res., 102, 26,441–26,454, 1997. Yiou, P., D. Sornette, and M. Ghil, Data-adaptive wavelets and multi-scale SSA, Phys. D, 142, 254–290, 2000. Yule, G. U., On a method of investigating periodicities in disturbed series, Philos. Trans. R. Soc. London, Ser. A, 226, 267–298, 1927. Zebiak, S. E., and M. A. Cane, A model El Nin˜o–Southern Oscillation, Mon. Weather Rev., 115, 2262–2278, 1987.  
M. R. Allen, Space Science and Technology Department, Rutherford Appleton Laboratory, Chilton, Didcot OX11 0QX, UK.  
M. D. Dettinger, U.S. Geological Survey, San Diego, CA 92123, USA.  
M. Ghil, K. Ide, D. Kondrashov, A. Saunders, and F. Varadi, Department of Atmospheric Sciences, University of California, Los Angeles, Los Angeles, CA 90095-1565, USA. (ghil@atmos.ucla.edu)  
M. E. Mann, Department of Environmental Sciences, University of Virginia, Charlottesville, VA 22903, USA.  
A. W. Robertson, International Research Institute for Climate Prediction (IRI), P.O. Box 1000, Palisades, NY 10964- 8000, USA.  
Y. Tian, NASA Goddard Space Flight Center, Code 974, Greenbelt, MD 20771, USA.  
P. Yiou, Laboratoire des Sciences du Climat et de l’Environnement, UMR CEA-CNRS, 91191 Gif-sur-Yvette, France.
