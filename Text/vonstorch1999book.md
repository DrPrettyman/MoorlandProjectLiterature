---
key: vonstorch1999book
title: "Empirical Orthogonal Functions"
doi: 10.1017/cbo9780511612336.014
file_version: "Chapter 13 of the book, with the book's reference list appended"
original_file: "Statistical_analysis_in_climate_with_references.pdf"
extracted_with: "marker-pdf, version 2.2.1 (--mode fast), 29s"
extracted: 2026-12-14
---
## 13 Empirical Orthogonal Functions

13.0.0 Overview. In this chapter we present a compute the standard deviation at each level and multivariate analysis technique that is to derive the dominant patterns of variability from a statistical field (a random vector, usually indexed by location in space). Principal Component Analysis, or Empirical Orthogonal Function (EOF) Analysis as it is called in the Earth Sciences, was described by Pearson [309] in 1902 and by Hotelling [186] in 1935. EOF analysis was introduced into meteorology by Lorenz [259] in 1956.

Concepts in linear algebra that are needed to read this chapter (linear bases, matrix properties, eigenanalysis and singular value decomposition) are offered in Appendix B. Empirical Orthogonal Functions are formally defined in Section 13.1. Techniques for estimating EOFs, eigenvalues, and EOF coefficients are explained in Section 13.2. We discuss the quality of estimates in Section 13.3. Several EOF analyses of climate-related problems are given as examples in Section 13.4. Rotated EOFs1 are dealt with in Section 13.5. Finally, a time series analysis technique called Singular Systems Analysis, which uses the same mathematics as EOF analysis, is introduced in Section 13.6.

An alternative introduction to EOFs is given by von Storch [387].

13.0.1 Introductory Example:2 Daily Profile of Geopotential Height at Berlin. To motivate the concept of Empirical Orthogonal Functions we consider a time series of daily geopotential height profiles as obtained by radiosonde at Berlin (Germany) (Fraedrich and Dummel [125]). A ¨ total of 1080 observations are available in each winter (NDJF) season: 120 days times 9 vertical levels between 950 hPa and 300 hPa. Thus, in a 20-year data set we have 21 600 observations at our disposal to describe the statistics of the geopotential height at Berlin in winter.

The mean state can be estimated by computing the mean value at each level. But how should we describe the variability? One way would be to

to plot it in the vertical. However such a profile does not tell us how the variations are correlated in the vertical. For example, are we likely to observe a positive anomaly (i.e., a positive deviation from the mean profile) at 300 hPa and at 950 hPa at the same time?

EOF analysis is a technique that is used to identify patterns of simultaneous variation. To demonstrate the concept we let xEt represent the m = 9 level geopotential height profile observed at time  $t .$  The mean profile is denoted by  $\overline { \mu }$  and to describe the variability we form the anomalies

$$\vec { \mathbf { x } } _ { t } ^ { \prime } = \vec { \mathbf { x } } _ { t } - \overline { { \mathbf { x } } } .$$

## These anomalies are then expanded into a finite

series

| xE0 t = k X bαi,t beE i | (13.1) |
|-------------------------|--------|
|-------------------------|--------|

with time coefficients  $\widehat { \alpha } _ { i , t }$  and fixed patterns  $\widehat { e } ^ { i }$  . Equality is usually only possible when k = m, but the variance of the time coefficients  $\widehat { \alpha } _ { i , t }$  usually decreases quickly with increasing index i, so that good approximations are usually possible for k much less than m. The patterns are chosen to be orthogonal so that optimal coefficients  $\widehat { \alpha } _ { i , t }$  are obtained by simply projecting the anomalies xE0 t onto the patternseE i . Moreover, the patterns can be specified such that the error

## t X ³ xE0 t −X i1 bαi,t beE i ´2

is minimal. The lag-0 sample cross-correlations of the optimal time coefficients are all zero,

$$\sum { \widehat { \alpha } } _ { i , t } \widehat { \alpha } _ { j , t } = 0$$

for i 6= j. The patternseE j are estimated Empirical Orthogonal Functions. 3 The coefficientsbαi are the EOF coefficients. 4

1A misnomer.

3Note that the “functions’  $\widehat { e } ^ k$  are really vectors and not functions.

2The mathematics in this subsection are explained in more

detail in Sections 13.1 and 13.2.

4Statisticians refer to the EOF coefficients as principal components.

| 22 . zi | -20 -10 | 20 | 30     | GPDAM |
|---------|---------|----|--------|-------|
| MBAR    |         |    | WINTER | KM    |

| 700 |
|-----|
| 85  |

Figure 13.1: The first two EOFs, labelled z1 and z2, of the daily geopotential height over Berlin in winter. From Fraedrich and Dummel [125]. ¨

The analysis of daily Berlin radiosonde data showed that only two patterns are required to describe most of the variability in the observed geopotential height profiles in winter (NDJF) as well as in summer (MJJA). In winter, the first EOF represents 91.2% of the variance (92.6% in summer), and the second EOF represents an additional 8.2% of the variance (7% in summer).5 The remaining seven EOFs, which together with the first two EOFs span the full nine-dimensional space, represent only 0.6% of the variance of the height profiles (0.4% in summer). Thus, only two coefficient time series are required to represent the essential information in the time series of geopotential height at the nine levels. Instead of dealing with 1080 numbers per season, only 2 × 120 = 240 are needed. This demonstrates one of the advantages of EOFs, namely the ability to often identify a small subspace that contains most of the dynamics of the observed system.6

Another advantage is that the patterns can sometimes be seen as modes of variability. In the present example the two patterns eE 1 and eE 2 may be identified with the equivalent barotropic mode and the first baroclinic mode of the tropospheric circulation: The first patterns in winter (Figure 13.1) as well as in summer have

the same sign throughout the troposphere, that is, they exhibit an equivalent barotropic structure. The second EOF, however, changes sign in the middle of the troposphere: it represents the first baroclinic mode.7

13.0.2 ‘Complex’ EOFs. EOFs may be derived from real- or complex-valued random vectors. The latter results in complex-valued EOFs. The ‘Complex EOF Analysis’ (CEOF) described in the climate literature (see [181]) is a special case of the EOF analysis of complex random vectors. The time order of the observations is important for these ‘CEOFs,’ or ‘Frequency Domain EOFs,’ since they are the EOFs of a complexified time series. In contrast, the time order of observations is irrelevant in ordinary complex EOF analysis. The original real-valued time series is made complex by adding its Hilbert transform (see Section 16.2) as the imaginary component. The Hilbert transform can be thought of as the time derivative of the original process so that the EOF analysis of the complexified process reveals properties of the variability of the state and its change at the same time. To avoid confusion with the ordinary complex EOF analysis we refer to these EOFs as Hilbert EOFs (see Section 16.3).

## 13.1 Definition of Empirical

## Orthogonal Functions

13.1.1 Overview. EOFs are introduced formally in this section as parameters of the distribution of an  $m$ -dimensional random vector  $\bar { \mathbf { X } } . ^ { 8 }$  For the sake of brevity we assume  $\vec { \mu } = 0$ . We first construct the first EOF, which is the most powerful single pattern in representing the variance of X. The idea is easily generalized to several patterns and in [13.1.3] the calculations are condensed into a theorem.

13.1.2 The First EOF. The first step is to find one “pattern’  $\vec { e } ^ { - 1 }$ , with  $\| \vec { e } ^ { - 1 } \| = 1$ , such that  $\epsilon _ 1 = \mathcal { E } \left ( \| \bar { \mathbf { X } } - \langle \vec { \mathbf { X } } , \bar { \mathbf { e } } ^ 1 \rangle \bar { \mathbf { e } } ^ 1 \| ^ 2 \right )$ 

## (13.2)

is minimized.9 Equation (13.2) describes the E projection of the random vector Xonto a onedimensional subspace spanned by the fixed vector

5When we say that an expansion Y ‘represents’ p% of the variance of X, we mean that the variance of Y −X is (100−p)% of the variance of X. The word ‘explains’ is often used instead of the word ‘represents’ in the literature. This is misleading since nothing is explained causally; only part of the variability of X has been described by Y .

6The assumption that the subspace with maximum variance coincides with the dynamically active subspace is arbitrary. In general, it will not be valid and counter examples can easily be constructed. However, in climate research, it is often reasonable to make this assumption. An example demonstrating the dynamical dominance of EOFs is given by Selten [343]

7A similar result for the vertical structure of the shelf ocean has been reported by Kundu, Allen, and Smith [234].

8Mainly based on [392].

9k·k denotes the vector norm, and h·, ·i denotes the inner product. Note that kXk=hX, Xi. See Appendix B

 $\vec { e } ^ { 1 }$ . Minimizing  $\epsilon _ { 1 }$  is equivalent to the maximizing  $^ { - }$  to its second largest eigenvalue  $\lambda _ { 2 }$ . 14 This second of the variance of Xthat is contained in this pattern is orthogonal to the first because the subspace: eigenvectors of a Hermitian matrix are orthogonal to one another.

## +hXE , eE 1i ∗ hXE , eE 1i ´

$$\epsilon _ 1 = \varepsilon \left ( \| \bar { \mathbf { X } } \| ^ 2 - 2 \langle \vec { \mathbf { X } } , \bar { \mathbf { e } } ^ 1 \rangle ^ * \bar { \mathbf { X } } ^ \dagger \bar { \mathbf { e } } ^ 1 \right ) ^ n \bar { \mathbf { X } } ^ \dagger \bar { \mathbf { e } } ^ 1
= \mathcal { E } ( \| \bar { \mathbf { X } } \| ^ 2 - \langle \bar { \mathbf { X } } , \bar { \mathbf { e } } ^ 1 \rangle ^ * \langle \bar { \mathbf { X } } , \vec { \mathbf { e } } ^ 1 \rangle )
= \text { V a r } ( \bar { \mathbf { X } } ) - \text { V a r } ( \langle \vec { \mathbf { X } } , \bar { \mathbf { e } } ^ { - 1 } \rangle ) ,$$

where the variance of the random vector Xis defined to be the sum of variances of the elements of XE . 10 Note that

$$\text { V a r } \left ( \langle \vec { \mathbf { X } } , \vec { \mathbf { e } } ^ { - 1 } \rangle \right ) = \tilde { \mathbf { e } } ^ { - 1 } \Sigma \vec { \mathbf { e } } ^ { - 1 } ,$$

where Σ is the covariance matrix of XE . Then minimization of equation (13.2), under the constraint  $\| \vec { e } ^ { - 1 } \| = 1$ , leads to

deE 1 d £ −Ee 1†ΣeE 1 + λ ¡ eE 1†eE 1 − 1 ¢¤  $= 2 \Sigma \vec { e } ^ { - 1 } + 2 \lambda \vec { e } ^ { - 1 } = 0$ 

with the constraint kEe 1k= 1.11 Thus, eE 1 is (iii) Var(XE ) = X λi .

$$\lambda$, of the covariance matrix $\boldsymbol { \Sigma }$. But $\boldsymbol { \Sigma }$ has $m$$

where λ is the Lagrange multiplier associated an eigenvector with a corresponding eigenvalue eigenvectors. Therefore, to minimize ²1, we select the eigenvector that maximizes

## Var¡ hX, ei ¢ =e Σe EE

Thus  $\epsilon _ 1$  is minimized when  $\vec { e } ^ { - 1 }$  is an eigenvector of  $\boldsymbol { \Sigma }$  associated with its largest eigenvalue  $\lambda . ^ { 1 2 }$  This

## ‘pattern’ is the first EOF.13

13.1.3 More EOFs. Having found the first EOF, we now repeat the exercise by finding the ‘pattern’  $\vec { e } ^ { 2 }$  that minimizes

13.1.4 Theorem. The following theorem results from the analysis presented so far.

Let Xbe an m-dimensional random vector with mean µE and covariance matrix Σ. Let λ1 ≥ λ2 ≥ ··· ≥ λm be the eigenvalues of Σ and let eE 1,..., eE m be the corresponding eigenvectors of unit length. Since Σ is Hermitian, the eigenvalues are non-negative and the eigenvectors are orthogonal.

(i) The k eigenvectors that correspond to λ1,...,λk minimize

$$\epsilon _ k = \mathcal { E } ( \| ( \bar { \mathbf { X } } - \bar { \mu } ) - \sum _ { i = 1 } ^ k ( \bar { \mathbf { X } } - \bar { \mu } , \bar { \mathbf { e } } ^ i ) \bar { \mathbf { e } } ^ i \| ^ 2 ) .$$

(13.3)

$$( \mathbf { i } ) \quad \epsilon _ k = \text { V a r } ( \tilde { \mathbf { X } } ) - \sum _ { k = 1 } ^ k \lambda _ i . \quad ( 1 3 . 4 )$$

13.4)

(13.5)

$$\epsilon _ 2 = \mathcal { E } \left ( \| ( \vec { \mathbf { X } } - \langle \vec { \mathbf { X } } , \bar { \mathbf { e } } ^ { 1 } \rangle \bar { \mathbf { e } } ^ { 1 } ) - \langle \vec { \mathbf { X } } , \bar { \mathbf { e } } ^ 2 \rangle \vec { \mathbf { e } } ^ 2 \rangle ^ 2 \right )$$

subject to the constraint that  $\| \vec { e } ^ 2 \| = 1$ . The result is that  $\vec { e } ^ 2$  is the eigenvector of  $\boldsymbol { \Sigma }$  that corresponds

10That is, if XE has covariance matrix Σ, then we define

Var³ XE ´ = tr(Σ).

11Graybill [148, Section 10.8], describes the differentiation

of quadratic forms

12Recall (see Appendix B) that all eigenvalues of the EE

Hermitian matrix  $\sum = \boldsymbol { \mathcal { E } } ( \bar { \mathbf { X } } \bar { \mathbf { X } } ^ \dagger )$  are real and non-negative.

13The pattern is unique up to sign if Σ has only one eigenvector that corresponds to eigenvalue λ. Otherwise, the pattern can be any vector with unit norm that is spanned by the eigenvectors corresponding to λ. In this case, the EOF is said to be degenerate. See Appendix B.

The total variance of  $\bar { \mathbf { X } }$  is broken up into  $m$  components. Each of these components is obtained by projecting  $\bar { \mathbf { X } }$  onto one of the EOFs  $\vec { e } ^ { i }$ . The variance contribution of the kth component to the total variance  $\sum _ { j } \lambda _ { j }$  is just  $\lambda _ { k }$ . In relative terms, the proportion of the total variance represented by EOF  $k$  is  $\lambda _ k / \sum _ j \lambda _ j$ . This proportion may be given as a percentage.

If the components are ordered by the size of the eigenvalues then the first component is the most important in representing variance, the second is the second most important and so forth.

Equation (13.3) gives the mean squared error ²k that is incurred when approximating the full m-dimensional random vector Xin a kdimensional subspace spanned by the first k EOFs. The construction of the EOFs ensures that the approximation is optimal; the use of any other k-dimensional subspace will lead to mean squared errors at least as large as ²k .

## 13.1.5 Properties of the EOF Coefficients. The EOF coefficients, or principal components,

$$\alpha _ i = \langle \bar { \mathbf { X } } , \vec { \mathbf { e } } ^ i \rangle = \bar { \mathbf { X } } ^ T \vec { \mathbf { e } } ^ { j * } = \vec { \mathbf { e } } ^ { i \dagger } \ddot { \mathbf { X } }$$

(13.6)

14Note that  $\lambda _ { 1 } = \lambda _ { 2 }$  if  $\vec { e } ^ { - 1 }$  is degenerate. In fact, if  $\lambda _ { 1 }$  has  $k$  linearly independent eigenvectors, then k of the m eigenvalues of  $\boldsymbol { \Sigma }$  will be equal to  $\lambda .$ 

are uncorrelated, and hence independent when  $\bar { \mathbf { X } } \quad \alpha _ 1 , \dots , \alpha _ m$ . Because the EOFs are orthonormal, is multivariate normal. In fact, for i 6= j,

$$\text { C o v } ( \alpha _ i , \alpha _ j ) = \mathcal { E } ( \langle ( \bar { \mathbf { X } } - \bar { \mu } ) , \vec { \mathbf { e } } ^ i \rangle \langle ( \bar { \mathbf { X } } - \bar { \mu } ) , \vec { \mathbf { e } } ^ j \rangle ^ * ) \quad \bar { \alpha } = \mathcal { P } ^ \dagger \bar { \mathbf { X } } ,$$

the expression (13.8) may be inverted to obtain

(13.10)

$$= \bar { e } ^ { i + 1 } \mathcal { E } ( ( \bar { \mathbf { X } } - \bar { \mu } ) ( \bar { \mathbf { X } } - \bar { \mu } ) ^ i ) \vec { e } ^ j$$

## =e Σe λE i†E j 0

Therefore, the variance of Xk , the kth component of X, can also be decomposed into contribution from the individual EOFs as

Var(Xk ) = Xm i=1 λi|ei k | 2.

where  $\mathcal { P } ^ \dagger$  is the conjugate transpose of P. Another consequence of the orthonormality of the EOFs is that

$$\Sigma = \text { C o v } ( \bar { \mathbf { X } } , \bar { \mathbf { X } } )$$

## (13.7) of the eigenvalues of Σ,

If the elements of Xrepresent locations in space, the spatial distribution of variance can be visualized by plotting Var(Xk ) as a function of location. Similarly, the variance contribution from the  $i$  th EOF can be visualized by plotting  $\lambda _ i | e _ k ^ i | ^ 2$  or  $\lambda _ i | e _ k ^ i | ^ 2 / \text { V a r } ( \mathbf { X } _ k )$  as a function of location.

13.1.6 Interpretation. The bulk of the variance of Xcan often be represented by the first few EOFs. If the original variable has m components the approximation of  $\bar { \mathbf { X } }$  by  $\vec { \alpha } = ( \alpha _ 1 , \dots , \alpha _ k )$ , with  $k \ll m ,$  leads to a significant reduction of the amount of data while retaining most of the variance. It was shown in the introductory example of Berlin geopotential height [13.0.2] that just two EOFs represent almost all of the information in the data set.

= PCov(α, E αE)P†

$$= \mathcal { P } \Lambda \mathcal { P } ^ \dagger$$

The physical interpretation of EOFs is limited by a fundamental constraint. While it is often possible to clearly associate the first EOF with a known physical process, this is much more difficult with the second (and higher-order) EOF because it is constrained to be orthogonal to the first EOF. However, real-world processes do not need to have orthogonal patterns or uncorrelated indices. In fact, the patterns that most efficiently represent variance do not necessarily have anything to do with the underlying dynamical structure.

where  $\Lambda$  is the diagonal  $m \times m$  matrix composed

13.1.7 Vector Notation. The random vector X may conveniently be written in vector notation by

$$\Lambda = \text { d i a g } ( \lambda _ 1 , \dots , \lambda _ m ) .$$

 $\bar { \mathbf { X } } = \mathcal { P } \vec { \alpha }$  (13.8)

It therefore follows that

$$\text { V a r } ( \vec { X } ) = \sum _ { k = 1 } ^ n \text { V a r } ( \mathbf { X } _ k )
= \text { t r } ( \mathcal { P } \Lambda \mathcal { P } ^ \dagger )
= \operatorname { t r } ( \Lambda ) = \sum _ { k = 1 } ^ m \lambda _ k .$$

= tr(Σ)

It also follows that the eigenvalues are the m roots of the mth degree characteristic polynomial  $p _ \Sigma ( \lambda ) = \mathrm { d e t } ( \Sigma - \lambda \mathcal { I } )$  , where  $\mathcal { I }$  is the  $m \times m$  identity matrix. In fact

$$p _ \Sigma ( \lambda ) = \text { d e t } ( \mathcal { P } \Lambda \mathcal { P } ^ \dagger - \lambda \mathcal { P } \mathcal { P } ^ \dagger )
= \text { d e t } ( \mathcal { P } ( \Lambda - \lambda \mathcal { I } ) \mathcal { P } ^ \dagger )$$

$$= \text { d e t } ( \Lambda - \lambda \mathcal { I } ) = \prod _ { i = 1 } ^ m ( \lambda _ i - \lambda ) . \quad ( 1 3 . 1 1 )$$

- that has EOFs in its columns, and  $\vec { \alpha }$  is the  $m$ - dimensional (column) vector of EOF coefficients bad news if the EOFs are estimated from a sample

13.1.8 Degeneracy. As noted above, EOFs are not uniquely determined. If λ◦ is a root of multiplicity 1 of  $p _ \Sigma ( \lambda )$  and  $\vec { e }$  is a corresponding (normalized) eigenvector, then eE is unique up to sign, and either  $\vec { e }$  or  $- \vec { e }$  is chosen as the EOF that corresponds to  $\lambda _ { \circ } .$  On the other hand, if  $\lambda _ { \circ }$  is a root of multiplicity k, the solution space of

## ΣeE = λ◦eE

is of dimension k. The solution space is uniquely determined in the sense that it is orthogonal to the space spanned by the m − k eigenvectors of  $\sum$  that correspond to eigenvalues  $\lambda _ { i } \neq \lambda _ { \circ }$ . But any orthonormal basis  $\vec { e } ^ { - 1 } , \dots , \vec { e } ^ { k }$  for the solution space can be used as EOFs. In this case the (139) EOFs are said to be degenerate. (An example is discussed in [13.1.9].)

where P is the m × m matrix  $\mathcal { P } = \left ( \bar { e } ^ 1 | \bar { e } ^ 2 | \cdots | \bar { e } ^ m \right )$ 

of iid realizations of X. Then degeneracy is mostly a nuisance, because the patterns, which may represent independent processes in the underlying dynamics, can not be disentangled.

However, degeneracy may be good news if the EOFs are estimates from a realization of a stochastic process Xt . Suppose, for example, that  $p _ { \Sigma } ( \lambda )$  has a root of multiplicity 2. By construction, the cross-correlation of the two corresponding EOF coefficient time series will be zero at lag-0. But this does not imply that the lagged crosscorrelations will be zero, and, in fact, they are often nonzero. This means that a pair of EOFs and their coefficient series could represent a signal that is propagating in space.

The representation of such a spatially propagating signal requires two patterns whose coefficients vary coherently and are 90◦ out-of-phase. The two patterns representing a propagating signal are not uniquely determined; indeed if any two patterns represent the signal, then any linear combination of the two do so as well. Therefore, degeneracy is a necessary condition for the description of such signals.

13.1.9 Examples. To demonstrate the mathematics of EOF analysis and the phenomenon of degeneracy we now consider the case of a random vector

 $\tilde { X } = \sum _ { k = 1 } ^ m \alpha _ k \tilde { p } ^ k \quad ( 1 3 . 1 2 )$  where coefficients αk are uncorrelated real univariate random variables and  $\vec { p } ^ { - 1 } , \dots , \vec { p } ^ { m }$  are fixed orthonormal vectors. For simplicity we assume that the αs have mean zero. Then the E covariance matrix of Xis

set of orthonormal vectors and associate them with a set of uncorrelated random variables.

The example may also be used to demonstrate the phenomenon of degeneracy. To do so, we assume that all αs have variance 1. Then, the EOFs are degenerate and may be replaced by any other set of orthonormal vectors. One such set of orthonormal vectors are the unit vectors  $\vec { u } ^ { \ k }$  with a 1 in the kth row and zeros elsewhere. Then, the representation (13.8), with  $\mathcal { P } = ( \vec { p } ^ { - 1 } | \cdots | \vec { p } ^ { m } )$ , is transformed as

$$\bar { \mathbf { X } } = \mathcal { P \bar { \alpha } } = \left ( \mathcal { P } \mathcal { P } ^ T \right ) ( \mathcal { P } \vec { \alpha } ) = \mathcal { U } \vec { \beta } , \quad ( 1 3 . 1 4 )$$

where the new EOFs are the columns of

$$\mathcal { U } = \mathcal { P P } ^ T = \mathcal { I } = ( \vec { u } ^ { - 1 } | \cdots | \vec { u } ^ m )$$

and the EOF coefficients are given by

$$\Sigma = \mathcal { E } \left ( \left ( \sum _ k \alpha _ k \vec { p } ^ k \right ) \left ( \sum _ l \alpha _ l \bar { p } ^ l \right ) ^ T \right )$$

= X Var¡ αj ¢ pE j pE j T .

$$\vec { \beta } = \mathcal { P } \vec { \alpha } .$$

These coefficients are uncorrelated as well because of  $\text { V a r } ( \alpha _ k ) = 1$  for all  $k$ :

$$\operatorname { C o v } ( \vec { \beta } , \vec { \beta } ) \, = \, \mathrm { C o v } ( \mathcal { P } \vec { \alpha } , \mathcal { P } \vec { \alpha } )
= \mathcal { P } \text { C o v } ( \alpha , \alpha ) \mathcal { P } ^ T$$

## = PIPT = I.

Obviously, the only meaningful information the EOF analysis offers in this case is that there is no preferred direction in the phase space. The only property that matters is the uniformity of the variance in all directions.

13.1.10 Coordinate Transformations. Let us consider two  $m$ -variate random vectors  $\bar { \mathbf X }$  and  $\bar { \mathbf Z }$  that are related to each other by

where  $\mathcal { L }$  is an invertible matrix so that  $\bar { \mathbf { X } } = \mathcal { L } ^ { - 1 } \bar { \mathbf { Z } } .$  (13.13) Both vectors represent the same information but

It is easily verified that Var(αk ) is an eigenvalue of covariance matrix of Zis this covariance matrix with eigenvector pE k :

$$\left ( \sum _ i \mathrm { V a r } ( \alpha _ j ) \tilde { p } ^ j \bar { p } ^ j \bar { p } ^ j \right ) \tilde { p } ^ k = \text { V a r } ( \alpha _ k ) \bar { p } ^ k .$$

Thus, the chosen orthonormal vectors are the EOFs of the random vector (13.12). The ordering is determined by the variance of the uncorrelated univariate random variables αk .

The example has two merits. First it may be used as a recipe for constructing random vectors with a given EOF structure. To do so one has to select a

 $\vec { \mathbf { Z } } = \mathcal { L } \vec { \mathbf { X } }$  - - (13.15)

the data are given in different coordinates. The

$$\Sigma _ { Z Z } = \mathcal { L } \Sigma _ { X X } \mathcal { L } ^ \dagger ,$$

(13.16)

for  $\mathcal { L } ^ \dagger$  the conjugate transpose of  $\mathcal { L }$ . Suppose the transformation is orthogonal (i.e., L−1 = L†), and also let λ be an eigenvalue of ΣXX and let eE X be the corresponding eigenvector. Then, since  $\Sigma _ { X X } \vec { e } ^ X = \lambda \vec { e } ^ X ,$ 

 $\Sigma _ { Z Z } \mathcal { L } ^ X = \mathcal { L } \Sigma _ { X X } \mathcal { L } ^ \dagger \mathcal { L } ^ \dagger \mathcal { L } ^ X \mathcal { E } ^ X$   $= \mathcal { L } \Sigma _ { X X } \vec { e } ^ { X }$  = λLeE X .

Thus λ is also an eigenvalue of ΣZZ and the EOFs of Zare related to those of Xthrough

$$\vec { e } ^ { Z } = \mathcal { L } \vec { e } ^ { X } .$$

(13.17)

Thus eigenvectors are transformed (13.17) just as a random vector is transformed (13.15).

Another consequence of using an orthogonal transformation is that the EOF coefficients are invariant. To see this, let PX be the matrix composed of the  $\bar { \mathbf { X } }$ -EOFs  $\vec { \mathbf { e } } ^ X$  and let  $\mathcal { P } _ Z$  the the corresponding matrix of Z-EOFs. We see from equation (13.17) that

$$\mathcal { P } _ Z = \mathcal { L P } _ X .$$

## - (13.18)

Using equation (13.10) and transformation (13.15), the vector of X-EOF coefficients

$$\bar { \alpha } _ X = \mathcal { P } _ X ^ \dagger \bar { X } = \mathcal { P } _ X ^ \dagger \mathcal { L } = ( \mathcal { L } \mathcal { P } ) ^ \dagger \bar { \mathbf { Z } } = \mathcal { P } _ Y ^ \dagger \ddot { \mathbf { Z } } = \mathcal { P } _ Y ^ \dagger \ddot { \mathbf { Z } }$$

$$= \vec { \alpha } _ Z$$

is seen to be equal to the vector of Z- EOF coefficients. Thus the EOF coefficients are invariant under orthogonal transformations. They are generally not invariant under non-orthogonal transformations. This becomes important when different variables such as precipitation and temperature are combined in a data vector. The EOFs of such a random vector depend on the units in which the variables are expressed.

A special case of transformation (13.15) occurs when Xhas already been transformed into EOF coordinates using (13.10),

$$\vec { \mathbf { Z } } = \vec { \mathbf { \alpha } } = \mathcal { P } ^ \dagger \ddot { \mathbf { X } } .$$

That is,  $\mathcal { L } = \mathcal { P } ^ { \dagger } .$  Using transformation (13.18), we see that the αE-EOFs are

$$\mathcal { P } _ \alpha = \mathcal { L P } = \mathcal { P } ^ \dagger \mathcal { P } = \mathcal { I } .$$

Thus, in the new coordinates the EOFs are unit vectors. This fact may be used to test EOF programs.

13.1.11 Further Aspects. Some other aspects of

EOFs are worth mentioning.

• Empirical Orthogonal Functions may be generalized to continuous functions, in which case they are known as Karhunen-Loeve ` functions. The standard inner product h·, ·i is replaced by an integral, and the eigenvalue problem is no longer a matrix problem but an operator problem. (See, e.g., North et al. [296].)

• The EOFs of some random vectors or random functions are given by sets of analytic orthogonal functions. For instance, if the covariance structure of a spatial process is independent of the location, then the EOFs on a continuous or regularly discretized sphere (circle) are the spherical harmonics (trigonometric functions). See North et al. [296].  
• The analysed vector Xmay be a combination of small vectors that are expressed on different scales, such as temperature and precipitation or geopotential height at 700 and 200 hPa. Then the technique is sometimes called Combined Principal Component Analysis (see, e.g., Bretherton, Smith, and Wallace [64]). Vector Xmight also consist of smaller vectors representing a single field observed at different times, in which case the technique is called Extended EOF Analysis (EEOF; see Weare and Nasstrom [417]) or Multichannel Singular Spectrum Analysis (MSSA; see Section 13.6).  
• Any  $m$  -dimensional vector  $\vec { \mathbf { y } }$  can be projected onto an EOF eE of Xby computing the inner product hyE, eE i. Vector yE can then by approximated by  $\vec { \mathbf { y } } \approx \sum _ { i = 1 } ^ k \langle \vec { \mathbf { y } } , \vec { \mathbf { e } } ^ i \rangle \vec { \mathbf { e } } ^ i$ .

• Where are the units? When we expand the random vector Xinto EOFs

with  $\alpha _ i = \langle \bar { \mathbf { X } } , \vec { \mathbf { e } } ^ i \rangle$  , where do we place the units of Xon the right side of approximation (13.19)? Formally the answer is that the coefficients carry the units while the patterns are dimensionless. However, in practice approximation (13.19) is often replaced by XE ≈ X i1 k αi eE i (13.19) XE ≈ X i1 k α+ i eE i + (13.20) with re-normalized coefficients α+ i = 1 √λi αi (13.21) and patterns

$$\bar { e } ^ { I + } = \sqrt { \lambda _ i } \dot { e } ^ { i } \quad ( 1 3 . 2 2 )$$

so that  $\text { V a r } ( \alpha _ i ^ + ) = 1$ . The re-normalized pattern then carries the units of X, and represents a ‘typical’ anomaly pattern if we regard  $\alpha _ { i } ^ { + } = \pm 1$  as a ’typical event’.

The decomposition of the local variance, as given by equation (13.7), takes a particularly simple form with this normalization, namely

• After [13.1.3] the EOFs form an orthonormal set of vectors that is most efficient in representing the variance of X(13.3). Thus another reasonable approach is to use a set of orthonormal vectors that represent as much of the sample variance of the finite sample as possible.

Var(Xk ) = Xm |ei+ k | 2. (13.23) following.

Note that the coefficient  $\alpha _ { i } ^ { + }$  can be expressed as α+ i = 1 λ hXE , eE i +i.

## 13.2 Estimation of Empirical

Orthogonal Functions 13.2.1 Outline. After having defined the eigenvalues and EOFs of random vector Xas parameters that characterize its covariance matrix, the question naturally arises as to how to estimate these parameters from sample {xE1,..., xEn} of realizations of X. It turns out that useful estimators may be defined by replacing the covariance matrix Σ with the sample covariance matrix Σand by replacing the expectation operator E(·) with averaging over the sample. An important little trick for reducing the amount of calculation when the sample size n is less than the dimension of X(as is often true) is presented in [13.2.5]. A computational alternative to solving the eigenproblem is to perform a singular value decomposition [13.2.8].

13.2.2 Strategies for Estimating EOFs. The eigenvalues and EOFs are parameters that characterize the covariance matrix of a random vector X. In practice, the distribution of X, and thus the covariance matrix  $\Sigma$  and its eigenvalues and eigenvectors, is unknown. They must therefore be estimated from a finite sample {xE1,..., xEn}.

There are two reasonable approaches for estimation.

The two approaches are equivalent and lead to the

13.2.3 Theorem. Let Σb = 1 n Pn j=1(xE j − bµ)(xE j − bµ)†, where † indicates the conjugate transpose and bµ = 1 n Pn j=1 xE j , derived from a sample {xE1,..., xEn} be the estimated covariance (13.24) matrix of n realizations of XE . Letbλ1 ≥ bλ2 ≥···≥ bb bλm be the eigenvalues of Σb and leteE 1,...,eE m be b corresponding eigenvectors of unit length. Since Σ is Hermitian, the eigenvalues are non-negative and the eigenvectors are orthogonal.

(i) The k eigenvectors that correspond to b b λ1,...,λk minimize

b²k = Xn =1 ¯ ¯ ¯ xE j −X i=1 k hxE j,beE i i beE i ¯ ¯ ¯ 2 . (13.25) (ii) b²k = Var c (XE ) −X bλj . (13.26)

• Since the eigenvalues and EOFs characterize the covariance matrix Σ of X, one reasonable approach is to estimate the covariance matrix and then estimate the eigenvalues  $\lambda _ i$  and eigenvectors  $\vec { e } ^ { i }$  with the eigenvalues  $\lambda _ { j }$  and the eigenvectors  $\vec { e } ^ { j }$  of the estimated covariance matrix Σ

$$\text { ( i i f ) } \quad \text { \widehat { V a r } } ( \vec { X } ) = \sum _ { i = 1 } ^ n \hat { \lambda } _ j , \quad ( 1 3 . 2 7 )$$

where Var c (XE ) = tr(Σb).

13.2.4 The Estimated Covariance Matrix Σb. The covariance between the jth and kth elements of Xis estimated by

$$\widehat { \sigma } _ { j k } = \frac { 1 } { n } \sum _ { i = 1 } ^ n ( \mathbf { x } _ { j i } - \overline { \mathbf { x } } _ j ) ( \mathbf { x } _ { i i } - \mathbf { x } _ { k } ) ,$$

where  $\mathbf { x } _ { j i }$  and  $\mathbf { x } _ { k i }$  are the  $j$  th and kth elements of xEi . This sum of products can be expressed as a quadratic form: 15

$$\widehat { \Sigma } = \frac { 1 } { n } \mathcal { X } ( \mathcal { I } - \frac { 1 } { n } \mathcal { J } ) ( \mathcal { I } - \frac { 1 } { n } \mathcal { J } ) \mathcal { X } ^ \dagger \quad ( 1 3 . 2 8 )$$

## where X is the data matrix16

|     | x11 | x12 |         | ... x1n  |         |
|-----|-----|-----|---------|-----------|---------|
| X = | x21 | x22 | ... x2n |           | (13.29) |

$$\mathbf { x } _ { m 1 }
\mathbf { x } _ { m 2 }
\mathbf { x } _ { m n }$$

15A quadratic form is a matrix product of the form AA† or

A†A.

16Sometimes also called the design matrix.

and X † is the conjugate transpose of X , I is the  $n \times n$  identity matrix, and  $\mathcal { J }$  is the  $n \times n$  matrix composed entirely of units. The n columns of the m × n data matrix X are the sample vectors  $\vec { \mathbf { x } } _ 1 , \dots , \vec { \mathbf { x } } _ n$  ; the rows mark the  $m$  coordinates in the original space. The matrix product  $\mathcal { X X } ^ \dagger$  is a square matrix even if X is not.

13.2.5 Theorem. The following theorem is often useful when computing eigenvalues and eigenvectors [391].

Let A be any m × n matrix. If λ is a nonzero eigenvalue of multiplicity s of A†A with s linearly independent eigenvectors eE 1,..., eE s, then λ is also an s-fold eigenvalue of AA† with s linearly independent eigenvectors AeE 1,..., AeE s.

A proof is given in Appendix M.

13.2.6 Recipe. The message of Theorem [13.2.5] is that the nonzero eigenvalues of AA† are identical to those of A†A and that the eigenvectors of the two matrices associated with nonzero eigenvalues are related through a simple linear relationship. Thus the following recipe may be used to estimate EOFs.

• If the sample size, n, is larger than the dimension of the problem, m, then the EOFs are calculated directly as the normalized eigenvectors of the  $m \times m$  matrix  $\frac { 1 } { n } \mathcal { X } ( \mathcal { I } \frac { 1 } { n } \mathcal { U } ) ( \mathcal { I } - \frac { 1 } { n } \mathcal { U } ) \mathcal { X } ^ \dagger .$   
• If the sample size, n, is smaller than the dimension of the problem, m, the EOFs may be obtained by first calculating the normalized eigenvectors  $\vec { g }$  of the  $n \times n$  matrix  $\frac { 1 } { n } ( \mathcal { I } - \frac { 1 } { n } \mathcal { J } ) \mathcal { X } ^ \dagger \mathcal { X } ( \overline { I } - \frac { 1 } { n } \mathcal { J } )$  and then computing the EOFs as eE = X (I − 1 kX (I − 1 nJ )gE J )gEk .

13.2.7 Properties of the Coefficients of the Estimated EOFs. There are several properties worth noting.

• As with the true EOFs, the estimated EOFs span the full m-dimensional vector space. Random vector Xcan therefore be expanded in terms of the estimated EOFs as X=

• When Xis multivariate normal, the distri-b b bution of  $\vec { \alpha }$ , where  $\vec { \alpha }$  is the  $m$ -dimensional vector of EOF coefficients bα j , conditional upon the samples used to estimate the EOFs is multivariate normal with mean  $\mathcal { E } ( \widehat { \alpha } | \vec { x } _ 1 , \dots , \vec { \mathbf { x } } _ m ) = \mathcal { P } ^ T \vec { \mu }$  and covariance matrix Cov(bα, E bαE|xE1,..., xEm) = P b b† ΣP b. Matrix  $\mathcal { P }$ , which has  $\widehat { e } ^ { j }$  in column  $j$ , is a complicated function of xE1,..., xEm.  
• λj is the variance of the EOF coefficients computed from the sample used to estimate b the EOFs. That is, if  $\widehat { \alpha } _ { j i } = \langle \bar { \mathbf { X } } _ i , \widehat { \mathbf { e } } ^ j \rangle$ , then  $\frac { 1 } { n } \sum _ { i = 1 } ^ { n } | \widehat { \alpha } _ { j i } - \overline { { \alpha } } _ { j } | ^ { 2 } = \widehat { \lambda } _ { j } .$ 

Note that  $\lambda _ j$  has at least two interpretations as a variance estimate. We could regard λj as an estimate of the variance of the true EOF coefficient  $\alpha _ j = \langle \bar { \mathbf { X } } , \vec { \mathbf { e } } ^ j \rangle$  (see [13.3.3]). Alternatively, we could view the estimated b EOFs eE j as fixed, not quite optimal, proxies for eE j . Then λj could be viewed as an estimator of the variance of  $\widehat { \alpha } _ i = \langle \vec { X } , \widehat { e } ^ j \rangle$  when eE j is fixed (see [13.3.2]). These two variances are not equal, although they become asymptotically equivalent as  $n \rightarrow \infty$ . Thus, at least one of the interpretations makes λj a biased estimator. In fact, they are both poor estimators when the sample is small. In the former case there is uncertainty because the EOFs must be estimated. In the latter case the EOFs are regarded as fixed, but there is a bias because independent data are not used to estimate Var(bαi). See also [13.3.2,3].  
• The sample covariance of a pair of EOF coefficients computed from the sample used to estimate the EOFs is zero. That is,

$$\frac { 1 } { n } \sum _ { i = 1 } ^ { n } ( \widehat { \alpha } _ { j i } - \overline { { \alpha } } _ { j } ) ( \widehat { \alpha } _ { k i } - \overline { { \alpha } } _ { k } ) ^ { * } = 0 \mathrm { ~ i f ~ } j \neq k .$$

As with λj , the covariance has two interpretations. It correctly estimates the covariance of the true EOF coefficients  $\alpha _ j = \langle \bar { \mathbf { X } } , \vec { \mathbf { e } } ^ j \rangle$  and  $\alpha _ k = \langle \bar { \mathbf { X } } , \vec { \mathbf { e } } ^ k \rangle$ . Alternatively, if we view the estimated EOFseE j as being fixed, then it incorrectly estimates  $\text { C o v } ( \widehat { \alpha } _ j , \widehat { \alpha } _ k )$ . The latter, the  $( j , k )$  element of  $\mathcal { P } ^ T \Sigma \widehat { \mathcal { P } }$ , gan be substantially different from zero if  $\widehat { e } ^ { j }$  and  $\widehat { e } ^ { k }$  are computed from a small sample.

13.2.8 Gappy Data. Data are often incomplete, that is, there are irregularly distributed gaps in the data vectors caused by missing observations. Estimated EOFs and EOF coefficients can be derived in this case, but the procedure is slightly

 $\sum _ { j = 1 } ^ { m } \widehat { \alpha } _ j \vec { e } ^ j$  , where  $\widehat { \alpha } _ j = \langle \bar { \mathbf { X } } , \widehat { \mathbf { e } } ^ j \rangle .$ 

different. Each element of Σ is estimated by XE . 17 Since nΣb = X 0 X 0†, we infer from equation forming sums of all available products

bσij = 1 |Ki ∩ K j| k∈Ki∩K j X (xki − bµi)(xkj − bµj) ∗

(13.31)

where  $K _ i = \{ k :$  component i of  $\vec { \mathbf { x } } _ k$  is not missing), and where  $\widehat { \mu } _ i = \frac { 1 } { | K _ i | } \sum _ { k \in K _ i } \mathbf { x } _ { k i }$ . The estimated EOFs are then the eigenvectors eE i of this covariance matrix estimate. The set  $K _ i \cap K _ j$  is the set of all indices such that  $\mathbf { x } _ { k i }$  and  $\mathbf { x } _ { k j }$  are not missing. The |·| notation is used to indicate the size of the enclosed set.

The EOF coefficient  $\widehat { \alpha } _ i$  of a gappy data vector xE can not be obtained as a simple dot product of b the gappy data vector xE and the estimated EOFeE i , as in equation (13.30), but a least squares estimate can be obtained by choosing  $\widehat { \alpha } _ i$  to minimize  $\| \vec { \mathbf { x } } - \widehat { \alpha } _ { i } \widehat { e } ^ { i } \| .$  The least square estimate is given by bαi = P P j∈K xje i∗ |be i | j 2 (13.32)

where  $\mathbf { x } _ j$  and  $\mathcal { e } _ j ^ i$  are the  $j$  th components of  $\mathbf { x }$  and  $\vec { e } ^ i$ , respectively, and where  $K = \{ j : \mathbf { x } _ j$  is not missing}. Note that equation (13.32) reduces to b  $\widehat { \alpha } _ { i } = \langle \vec { \mathbf { x } } , \vec { e } ^ { i } \rangle$  when there are no gaps in  $\mathbf { x }$ .

13.2.9 Computing Eigenvalues and Eigenvectors. One approach to computing eigenvalues and eigenvectors is to use a ‘canned’ eigenanalysis routine such as those that are contained in EISPACK [352], IMSL [193], or NAG [298]. Press et al. [322, p. 454] discuss the origins of these routines and give further references.

An alternative approach uses Singular Value Decomposition (Appendix B, and see also Press et al. [322, pp. 51–63] and Kelly [218, 219]). The SVD of the conjugate transpose of the m × n centred data matrix

 $\mathcal { X } ' = \mathcal { X } \left ( \mathcal { I } - \frac { 1 } { n } \mathcal { J } \right ) ,$  where  $\mathcal { X }$  is given by equation (13.29),  $\mathcal { I }$  is the  $n \times n$  identity matrix, and J is the n × n matrix of units, is X 0† = USV†, - (13.34)

(B.6) that the right singular vectors  $\vec { v } ^ { \ i }$  are equal to the estimated EOFseE i . The singular values si are related to the estimated eigenvalues by  $\lambda _ i = \frac { 1 } { n } s _ i ^ 2$ . The left singular vectors  $\vec { u } ^ { i }$  are given by (B.5) uE i = 1 s X 0†vE i .

(13.35)

The kth column of X 0 represents the vector of b deviations  $\vec { \mathbf { x } } _ k - \widehat { \vec { \mu } }$  so that

$$u _ k ^ i = \frac { 1 } { s _ i } ( \bar { \mathbf { x } } _ k - \widehat { \hat { \mu } } ) ^ i \bar { \mathbf { v } } ^ i \bar { \mathbf { v } } ^ i . \quad ( 1 3 . 3 6 )$$

Thus,  $u _ k ^ i$  is the ith normalized EOF coefficient (13.21) of the anomalies xEk − µE. Note that the sample variance of the ith normalized EOF coefficient is

$$\frac { 1 } { n } \sum _ { k = 1 } ^ n \left ( \frac { 1 } { s _ i } ( \tilde { x } _ k - \widehat { \hat { \mu } } ) ^ n \widetilde { \mathbf { e } } ^ j \right ) = \frac { 1 } { s _ i ^ k } \widehat { \mathbf { v } _ i } ( \widehat { \mathbf { a } _ i } )$$

= 1 s2 i bλi = 1. (13.37)

Note also that equations (13.35)–(13.37) are only valid for those EOFs that correspond to nonzero eigenvalues. The number of nonzero eigenvalues, which is determined by the rank18 of the centred data matrix, is no greater than  $\min ( m , n - 1 )$ .

Thus SVD extracts the same information from the sample as a conventional EOF analysis.

## 13.3 Inference

13.3.1 General. We consider the reliability of eigenvalues and EOF estimates in this section. This is a somewhat different question from that which users generally have in mind when they enquire about the ‘significance’ of an EOF. The null hypothesis that is usually implicit in the latter is that the EOF in question describes only an aspect of the covariance structure of the ‘noise’ in the observed system, and the alternative hypothesis is that the EOF also describes at least part of the dynamics of the observed system. Unfortunately, discrimination between ‘noise’ and ‘signal’ in

 $^ { 1 7 }$  We have implicitly assumed here that  $m \leq n$ . The problem is approached similarly when m > n, except we begin by obtaining the SVD of X0 . Note also that in some texts U and V are n × n and m × m orthogonal matrices respectively and S is n × m. The singular values are placed in the diagonal part of S and the rest of the matrix is zero. We use the decomposition given in (13.34) because it is commonly used in SVD subroutines (see, e.g., Press et al. [322]).

18The rank of a matrix is the dimension of the sub-space

this way is fraught with difficulty. We discuss this further in [13.3.4]. However, we first briefly consider the variance of EOF coefficients in [13.3.2] and the bias of eigenvalue estimates in [13.3.3]. We consider the sampling error of the EOFs themselves in [13.3.5,6].

13.3.2 The Variance of EOF Coefficients of a Given Set of Estimated EOFs. Assume we are given a set of eigenvalues  $\lambda _ i$  and EOFs  $\vec { e } ^ i$  that are derived from a finite sample {xE1 ... xEn}. Then any random vector Xcan be represented in the space spanned by these estimated EOFs by using the transformation bα = P†X. The b transformed random variables  $\widehat { \alpha } _ i = \langle \bar { \mathbf { X } } , \vec { \mathbf { e } } ^ i \rangle$  have their own moments, such as variances Var(bαi) and covariances  $\text { C o v } ( \widehat { \alpha } _ i , \widehat { \alpha } _ j )$ . In the following we view the estimated EOFseE i as being ‘fixed’ (or frozen) rather than random.

Intuitively one would hope that the variance of  $\widehat { \alpha } _ { i }$  is equal to that of the real EOF coefficient  $\alpha _ { i }$ . Unfortunately, this is not the case (see [13.2.6]). Consider, for example, the first EOF eE 1 and the b corresponding EOF coefficient  $\alpha _ 1 = \langle \vec { \mathbf { X } } , \widehat { \mathbf { e } } ^ 1 \rangle$ . The first EOF minimizes

$$\epsilon _ 1 = \mathcal { E } \left ( \| \vec { \mathbf { X } } - \langle \vec { \mathbf { X } } , \widehat { \mathbf { e } } , \widehat { \mathbf { e } } ^ 1 \rangle \tilde { \mathbf { e } } ^ 1 \| ^ 2 \right ) .$$

Replacing  $\vec { e } ^ { 1 }$  with any other vector, such as  $\widehat { e } ^ { 1 }$  ,

increases ²1. Thus

Var(XE ) − Var(α1)

13.3.3 The Bias in Estimating Eigenvalues. It is natural to ask questions about the reliability of eigenvalues and EOF estimates, such as the extent to which the estimated patterns resemble the true patterns and how close the estimated and true eigenvalues are. These questions do not have completely satisfactory answers, but there are a number of potentially useful facts. One of these facts is the following set of asymptotic formulae that apply to eigenvalue estimates computed from samples that can be represented by n independent and identically distributed normal random vectors (Lawley [245]):

$$= \mathcal { E } \left ( \| \bar { \mathbf { X } } - \langle \vec { \mathbf { X } } , \vec { \mathbf { e } } ^ 1 \rangle \bar { \mathbf { e } } ^ 1 \| ^ 2 \right )$$

$$< \mathcal { E } \left ( \| \vec { \mathbf { X } } - \langle \vec { \mathbf { X } } , \widehat { \mathbf { e } } ^ 1 \rangle \widehat { \mathbf { e } } ^ 1 \| ^ 2 \right )$$

## = Var(XE ) − Var(bα1),

that is,  $\text { V a r } ( \alpha _ 1 ) > \text { V a r } ( \widehat { \alpha } _ 1 )$ . Similar arguments lead

to

• Var(bαi) < Var(αi) for the first few EOFs (those corresponding to the largest eigenvalues).

$$E \tilde { G } _ i ) = \lambda _ i \left ( 1 + \frac { 1 } { n } \sum _ { i = 1 } ^ n \frac { \lambda _ i } { n _ i - \lambda _ j } \right ) + \mathcal { O } ( i - ^ { - 2 } )$$

Since the total variance Var (X) = P j=1 Var¡ m xE j ¢ is estimated with nearly zero bias by Var (X) = Pm j=1 λj , it follows that

(13.38)

•  $\text { V a r } ( \widehat { \alpha } _ i ) > \text { V a r } ( \alpha _ i )$  for the last few EOFs.

Examples show that these deviations may be considerable, in particular for small eigenvalues [392].

( ) - (13.39)  $+ \mathcal { O } ( n ^ { - 3 } ) .$ 

As usual, m is the dimension of the random vectors. The symbol  $\mathcal { O } ( n ^ { - s } )$  represents a term that converges to zero as  $n \to \infty$  at least as quickly as  $n ^ { - s }$  does.

By equations (13.38) and (13.39), the eigenvalue estimators are consistent:

lim →∞ E ¡ (bλi − λi)2 ¢ = 0.

(13.40)

However, something unwanted is hidden in equation (13.38), namely that the estimators of the largest and of the smallest eigenvalues are biased. For the largest eigenvalues, almost all of the denominators in equation (13.38) are positive so that the entire sum is positive, that is,  $\mathcal { E } ( \widehat { \lambda } _ i ) >$   $\lambda _ { i }$  for large eigenvalues. Similarly,  $\mathcal { E } ( \widehat { \lambda } _ { i } ) < \lambda _ { i }$  for the smallest eigenvalues.

Together with the results from [13.3.2] this finding shows that

• for the largest eigenvalues λi ,  $\mathcal { E } \widehat { ( \lambda _ i ) } > \lambda _ i = \text { V a r } ( \alpha _ i ) > \text { V a r } ( \widehat { \alpha } _ i ) , \quad ( 1 3 . 4 1 )$ 

• for the smallest eigenvalues λi ,

$$\mathcal { E } ( \widehat { \Lambda } _ i ) < \lambda _ i = \text { V a r } ( \alpha _ i ) < \text { V a r } ( \widehat { \alpha } _ i ) . \quad ( 1 3 . 4 2 )$$

Relations (13.41) and (13.42) illustrate that we must be cautious when using estimated eigenvalues. First, the estimates are biased: the

large eigenvalues are overestimated and the small ones are underestimated. More important, though, eigenvalue λ is a biased estimator of the variance b of bαi =hX,eE i b i, for any frozen set of 6=

is the inequality  $\mathcal { E } ( \widehat { \lambda } _ i ) \neq \text { V a r } ( \widetilde { \alpha } _ i )$ : The sample estimated EOFs  $\widehat { e } ^ i$ . Similarly,  $\text { C o v } ( \widehat { \alpha } _ i , \widehat { \alpha } _ j )$   $\overline { C o v } ( \widehat { \alpha } _ i , \widehat { \alpha } _ j ) = 0 .$ 

13.3.4 ‘Selection Rules.’ Many so-called selection rules have been proposed that supposedly separate the physically relevant EOFs from those that are not.19 One popular procedure of this type is ‘Rule N’ [321]. The basic supposition is that the full phase space can be partitioned into one subspace that contains only noise and another that contains dynamical variations (or ‘signals’). It is assumed that the signal-subspace is spanned by well-defined EOFs while those in the noise-subspace are degenerate. Thus, the idea is to attempt to identify the signal-subspace as the space spanned by the EOFs that are associated with large, well-separated eigenvalues.

The selection rules compare the eigenspectrum20 estimated from the sample with distributions of sample eigenspectra that are obtained under the assumption that all or the smallest me true eigenvalues are equal. The number  $\widetilde { m }$  is either specified a priori or determined recursively. All estimated eigenvalues that are larger than, say, the 95% percentile of the (marginal) distribution of the reference ‘noise’ spectra, are identified as being ‘significant’ at the 5% level.

One problem with this approach is that this selection rule is mistakenly understood to be a statistical test of the null hypothesis that EOFs  $\vec { e } ^ { - 1 } , \dots , \vec { e } ^ { \tilde { m } }$  , for  $\widetilde { m } < m$ , span noise against the alternative hypothesis that they span the signalsubspace. The connection between this alternative and the determination of a ‘signal-subspace’ is vague. Also, the approach sketched above does not consider the reliability of the estimated patterns since the selection rules are focused only on the eigenvalues.

The other problem with the ‘selection rule’ approach is that there need not be any connection between the shape of the eigenspectrum on the one hand and the presence or absence of ‘dynamical structure’ on the other. To illustrate, suppose that a

and noise components (recall [10.1.1]), has eigenvalues  $\lambda _ 1 , \dots , \lambda _ m$  and EOFs  $\vec { e } ^ { - 1 } , \dots , \vec { e } ^ m$ . Now construct a multivariate white noise Zt from iid N (0, I) random vectors. Then the multivariate white noise process  $\bar { \textbf { Y } } _ t = \mathcal { P } \Lambda ^ { 1 / 2 } \bar { \bf Z } _ t$  , which is completely devoid of ‘dynamics,’ has the same eigenvalues and eigenvectors as Xt . Thus we cannot always diagnose dynamical structure from the zero lag covariance structure of a process.21

Our recommendation is to avoid using selection rules. We outline a better approach, based on North’s Rule-of-Thumb, in the next subsection.

13.3.5 North’s Rule-of-Thumb. Using a scale argument, North et al. [296] obtained an approximation for the ‘typical’ error of the estimated EOFs

1beE i ≈ r 2 n j=1 Xm λj − λi c eE j (13.43) where c is a constant and n is the number of independent samples. There are three things to notice about this equation.

• The first-order error  $\Delta \widehat { e } ^ i$  is of the order of q n . Thus convergence to zero is slow. 1  
• The first-order error  $\Delta \widehat { e } ^ { i }$  is orthogonal to the true EOF  $\vec { e } ^ { i }$  .  
• The estimate of the ith EOF eE i is most strongly contaminated by the patterns of those other EOFs  $\vec { e } ^ { j }$  that correspond to the eigenvalues  $\lambda _ { j }$  closest to  $\lambda _ { i }$ . The smaller the difference between  $\lambda _ j$  and  $\lambda _ i$  , the more severe the contamination.

Lawley’s formulae (13.38, 13.39) yield a firstorder approximation of the ‘typical error’ inλi :

 $\Delta \lambda _ f \approx \sqrt { \frac { 2 } { n } } \lambda _ l . \quad ( 1 3 . 4 4 )$  Combining this with a simplified version of approximation (13.44), North et al. [296] finally obtain

1beE i ≈ c0 λj − λi 1λi eE j (13.45)

where  $c ^ { \prime }$  is a constant and  $\lambda _ { j }$  is the the closest eigenvalue to λi . North’s ‘Rule-of-Thumb’ follows from approximation (13.45): ‘If the sampling error 21We would need to also analyse at least part of the lagged covariance structure of Xt to reveal the ‘dynamics’ in this example.

process  $\bar { \mathbf { X } } _ t = \bar { D } _ t + \bar { \mathbf { N } } _ t$  , containing both dynamical

19See, for example, Preisendorfer, Zwiers, and Barnett [321].

20An eigenspectrum is the distribution of variance (i.e., eigenvalues), with EOF index. The eigenspectrum is an analogue of the power spectrum (see Section 11.2) since both describe the distribution of variance across the coefficients of orthonormal basis functions.

True Estimated (n=300) Estimated (n=1000 14.02

Figure 13.2: North et al.’s [296] illustration of North’s Rule-of-Thumb [13.3.5]. From [296].

Left: The first four true eigenvalues and EOFs.

Middle: Corresponding estimates obtained from a random sample of size n = 300.

Right: As middle column, except n = 1000.

of a particular eigenvalue 1λ is comparable to a reasonable guess is demonstrated in the middle or larger than the spacing between λ and a and right hand columns of Figure 13.2, which neighbouring eigenvalue, then the sampling error displays EOFs estimated from random samples of  $\Delta \vec { e }$  of the  $E O F$  will be comparable to the size of  $\mathrm { ~ s i z e ~ } n = 3 0 0$  and  $n = 1 0 0 0 ,$  respectively. the neighbouring EOF’.

13.3.6 North et al.’s Example. North et al. [296] constructed a synthetic example in which the first four eigenvalues are 14.0, 12.6, 10.7 and 10.4 to illustrate North’s Rule-of-Thumb [13.3.4]. The first four (true) EOFs are shown in the left hand column of Figure 13.2. According to approximation (13.44) the typical error for the first four estimated eigenvalues is  $\Delta \lambda _ i \approx \pm 1$  for one would expect the first two EOFs to be mixed22 when n = 300 and the third and fourth EOF to be mixed for both n = 300 and n = 1000. That this is

## 13.4 Examples

 $n = 3 0 0$  and  $\Delta \lambda _ { i } \approx \pm 0 . 6$  for  $n = 1 0 0 0$ . Since  $\lambda _ 1 - \lambda _ 2 = 1 . 4 , \lambda _ 2 - \lambda _ 3 = 2 \text { a n d } \lambda _ 3 - \lambda _ 4 = 0 . 3 ,$ 

13.4.1 Overview. We will present two examples of conventional EOF analysis in this section. This first case, on the globally distributed SST, is most straight forward. The second example involves a data vector that is constructed by combining the same variable at several levels in the vertical.

13.4.2 Monthly Mean Global Sea-surface Temperature. The first two EOFs of monthly mean sea-surface temperature (SST) of the global ocean between 40◦S and 60◦N are shown in Figure 13.3. They represent 27.1% and 7.9% of the total variance, respectively.

22That is, we expect the first two EOFs to be a combination of the EOFs that correspond to nearby eigenvalues.

Figure 13.3: EOFs 1 (top) and 2 (bottom) of monthly mean sea-surface temperature (SST). Units: 10−2. Courtesy Xu.

The first EOF, which is concentrated on the Pacific Ocean, represents ENSO. Its time coefficient, shown as curve ‘D’ in Figure 13.4, is highly correlated with the two Southern Oscillation indices (Darwin minus Papeete SLP, curve ‘E’, and SST area average, curve ‘F’) introduced previously. The large ‘centre of action’ in the North Pacific represents the oceanic response to anomalous extratropical winds which, in turn, were excited by the anomalous tropical state.

The second EOF of the SST field also involves the tropical Pacific Ocean. The most prominent feature is the narrow tongue of water in the eastern and central equatorial Pacific with temperatures that vary coherently. While the coefficient time series (Figure 13.4, curve ‘A’) reflects ENSO events (e.g., 1982/83) in part, the connection with the SOI is not as clear as with the first EOF. The coefficient appears to have a downward trend from about 1976 onwards, which would correspond to cooling in the eastern and central tropical Pacific or warming elsewhere. It remains to determine whether the trend is real, part of the global ocean’s natural low-frequency variability, or just an artifact of the way in which these data have been collected and analysed.

13.4.3 Monthly Mean of Zonal Wind at Various Levels. The next example is on the monthly mean zonal wind in the troposphere (Xu, personal communication). A joint analysis of the wind field at the 850, 700, 500, 300 and 200 hPa levels was performed. The size of the problem was kept

manageable by performing the analysis in two steps. Separate EOF analyses were first performed at each level. In each analysis, the coefficients representing 90% of the variance were retained. A combined vector, composed of EOF coefficients selected for the five levels, is used as input for the eventual EOF analysis of the three-dimensional zonal wind field.

The first two EOFs are shown in Figure 13.5, and their coefficient time series are shown as traces ‘B’ and ‘C’ in Figure 13.4. The first EOF, representing 11% of the total monthly variance, is mostly barotropic, not only in the extratropics but also in the tropics. Its coefficient time series exhibits a trend parallel to that found in the coefficient of the second SST EOF. The mean westerly winds in the Southern Hemisphere were analysed as being weaker in the 1970s than in the mid 1980s (negative sign indicates easterly wind anomalies). At the same time the mean low-level easterlies along the equatorial Pacific were weaker in the early 1970s and stronger in the mid 1980s (positive anomalies represent anomalous westerly winds). The results of the EOF analysis of the SST in [13.4.2] are consistent with this representation: The second SST EOF described an equatorial Pacific that was warmer in the early 1970s and cooler in the 1980s, a phenomenon that should be accompanied by strengthening easterly trades during this period.

Because independent analysis techniques are used to derive the SST and zonal wind fields, we can conclude that the trend found in both EOF analyses is not due to data problems. However, it is still not possible to determine whether the trend originates from a natural low-frequency variation or from some other cause.

## 13.5 Rotation of EOFs

13.5.1 Introduction. This section describes a class of basis vector ‘rotation’ procedures that is widely used in climate research. The procedures are usually applied to EOFs in the hope that the resulting ‘rotated EOFs’ can be more easily interpreted than the EOFs themselves. The term ‘rotated EOFs’ is a mild misnomer that may lead to confusion; ‘rotation’ transforms the Empirical Orthogonal Function into a non-orthogonal linear basis. Also, ‘rotation’ can be performed on any linear basis, not just EOFs.

We will first explain the general idea and will then describe ‘varimax’-rotation in some detail. We use three examples to describe the merits

| SST EOF 2 8- | A B |      | 4   |      |      |    | u EOF 1           |
|--------------|-----|------|-----|------|------|----|-------------------|
| u EOF 2      | C   |      | 4 M |      |      |    |                   |
| D-T SOI      | D A |      |     |      |      |    | SST EOF 1 SST SOI |
| 1965         | 70  | 1975 |     | 1980 | 1985 | 19 |                   |

Figure 13.4: EOF coefficients of monthly mean sea-surface temperature [13.4.2] (curves D and A), monthly mean zonal wind [13.4.3] (curves B and C) and two Southern Oscillation indices [1.2.2] (curves E and F). All data are normalized. A: 2nd SST EOF coefficient. B: 1st zonal wind EOF coefficient. C: 2nd zonal wind EOF coefficient. D: 1st SST EOF coefficient. E: Darwin minus Papeete SLP index of the Southern Oscillation. F: SST index of the Southern Oscillation.

Courtesy Xu.

of this procedure. The first of these examples is on the successful and reproducible identification of teleconnection patterns (cf. Section 17.4). The second example deals with a case in which the effect of the rotation is negligible. The third case illustrates pathological behaviour by showing that rotation sometimes splits features into different patterns even though they are part of the same physical pattern.

13.5.2 The Concept of ‘Rotation.’ Having used EOF analysis, or some other technique, to identify a low-dimensional subspace that contains a substantial fraction of the total variance, it is sometimes of interest to look for a linear basis of this subspace with specified properties, such as the following.

• Basis vectors that contain simple geometrical patterns. Simplicity could mean that the patterns are confined regionally, or that the patterns are composed of two regions, one

with large positive values and another with large negative values.  
• Basis vectors that have time coefficients with specific types of behaviour, such as having nonzero values only during some compact time episodes.

Richman [331] lists five vague criteria for simple structure and there are many proposals of ‘simplicity’ functionals. The minimization of these functionals is generally non-trivial since the functionals are nonlinear. Numerical algorithms used to obtain approximate solutions can only be applied to bases of moderate size.

The results of a rotation exercise depend on the number and length of the ‘input vectors’, and on the measure of simplicity. Successful application of the rotation technique requires some experience and the novice may find Richman’s [331] review paper on rotation useful. Interesting examples are

Figure 13.5: First two EOFs of the tropospheric zonal wind between 45◦S and 45◦N, at 850, 700, 500, 300 and 200 hPa (from bottom to top). First EOF on the left, second on the right.

Courtesy Xu.

offered by Barnston and Livezey [27] and Chelliah

and Arkin [80], among many others.

The opinion in the community is divided on the subject of rotation. Part of the community advocates the use of rotation fervently, arguing that it is a means with which to diagnose physically meaningful, statistically stable patterns from data. Several arguments are raised in favour of the rotated EOFs.

• The technique produces compact patterns that can be used for ‘regionalization,’ that is, to divide an area in a limited number of homogeneous sub-areas.  
• Rotated EOFs are less sensitive to the distribution of observing locations than conventional EOFs.  
• Rotated EOFs are often statistically more stable then conventional EOFs (see, e.g., Cheng, Nitsche, and Wallace [82]). That is, the sampling variance of rotated EOFs is often less than that of the input vectors.

motivate the simplicity functionals, and thus the heuristic basis for the interpretation of the result. Jolliffe [198] lists four drawbacks of the routine use of rotation, namely i) the arbitrary choice of the rotation criterion, ii) the sensitivity of the result to the normalization of the EOFs (see [13.5.3]), iii) the need to redo the entire calculation if the number of EOFs is changed (see [13.5.4]), and iv) the loss of information about the dominant sources of variation in the data.

13.5.3 The Mathematics of ‘Rotation.’ ‘Rotation’ consists of the transformation of a set of

 $\mathcal { Q } = \mathcal { P R }$  or, for each vector qE i : (13.46)

qE i = X K rij pE j . (13.47)

sinput vectors’  $\mathcal { P } = ( \vec { p } ^ { - 1 } | \cdots | \vec { p } ^ { K } )$  into another set of vectors  $\mathcal { Q } = ( \vec { q } ^ { - 1 } | \cdots | \vec { q } ^ { \mathcal { K } } )$  by means of an invertible  $K \times K$  matrix  $\mathcal { R } = ( r _ { i j } )$ :

constraint that a functional V(Q) is minimized. An example of such a functional is described in the next subsection.

Under some conditions, operation (13.46) can be viewed as a rotation of the ‘input vectors.’ Since these are often the first K EOFs, the resulting vectors  $\vec { q } ^ { \ i }$  are called ’rotated EOFs.’

When matrix R is orthonormal, the operation is said to be an ‘orthonormal rotation’; otherwise it is said to be ‘oblique.’

Now let Xbe a random vector that takes values in the space spanned by the input vectors. That is

$$\bar { \mathbf { X } } = \mathcal { P } \vec { \mathbf { \alpha } }$$

(13.48)

where αE is a k-dimensional vector of random expansion coefficients. Then, because of operation (13.46) XE = (PR)(R−1α) E = QβE (13.49)

where  $\vec { \beta } = \mathcal { R } ^ { - 1 } \vec { \alpha }$  is the k-dimensional vector of random expansion coefficients for the rotated patterns.

re-normalized as in equations (13.21) and (13.22) so that  $\vec { p } ^ { j } = \vec { e } ^ { j + }$  and  $\mathrm { V a r } \left ( \alpha _ { f } ^ { + } \right ) = 1$  , then the

Let us assume for the following that the matrix

$$\mathcal { R }$ is orthonormal so that $\vec { \beta } = \mathcal { R } ^ { \mathrm { T } } \vec { \alpha } . ^ { 2 3 }$$

rotated patterns are no longer orthogonal but the coefficients remain pairwise uncorrelated.

Thus two important conclusions may be drawn.

• The result of the rotation exercise depends on the lengths of the input vectors. Differently scaled but directionally identical sets of input vectors lead to sets of rotated patterns that are directionally different from one another. Jolliffe [199] demonstrates that the differences can be large.

• After rotating EOF patterns, the new patterns and coefficients are not orthogonal and uncorrelated at the same time. When the coefficients are uncorrelated, the patterns are not orthogonal, and vice versa. Thus, the percentage of variance represented by the individual patterns is no longer additive.

The rotated vectors are a function of the input vectors rather than the space spanned by the input vectors.

• When the input vectors are orthogonal, the 13.5.4 The ‘Varimax’ Method. ‘Varimax’ is a scalar products between all possible pairs of widely used orthonormal rotation that minimizes the ‘simplicity’ functional

rotated vectors are given by the matrix

$$Q ^ T Q = R ^ T p ^ T P R = R ^ T D R . \quad ( 1 3 . 5 0 ) \quad r ( q ^ - 1 , \dots , \bar { q } ^ - K ) = \sum _ { l = 1 } ^ K f _ V ( \bar { q } ' ) \quad ( 1 3 . 5 2 )$$

where D = (pE 1T pE 1,..., pE K T pE K ). Thus the rotated vectors are orthogonal only if D = I, or, in other words, if the input vectors are normalized to unit length.

where  $\vec { q } ^ { i }$  is given by equation (13.47) and  $f _ { V }$  is defined by

• Similarly, if the expansion coefficients of the input vectors are pairwise uncorrelated, so that  $\boldsymbol { \Sigma } _ { \alpha \alpha } = \mathrm { d i a g } ( \sigma _ { 1 } ^ 2 , \ldots , \sigma _ { K } ^ 2 )$  , then the coefficients of the rotated patterns are also pairwise uncorrelated only if coefficients  $\alpha _ { j }$  have unit variance. Then

$$\Sigma _ { \beta \beta } = \text { C o v } ( \mathcal { R } ^ T \ddot { \alpha } , \mathcal { R } ^ T \vec { \alpha } )$$

= RTΣααR.

$$f _ r ( \vec { q } ) = \frac { 1 } { m } \sum _ { i = 1 } ^ m \left ( \frac { q _ i } { g _ i } \right ) ^ 2 - \frac { 1 } { m ^ 2 } \left ( \sum _ { i = 1 } ^ m \left ( \sum _ { i = 1 } ^ m \left ( \frac { q _ i } { s _ i } \right ) ^ 2 \right ) .$$

(13.51)

(13.53)

Equations (13.50) and (13.51) imply that rotated patterns derived from normalized EOFs, as defined in [13.1.2,3] so that  $\vec { p } ^ j = = \vec { e } ^ j$ , are also orthonormal, but their time coefficients are not uncorrelated. If, on the other hand, the EOFs are 23All matrices and vectors in this section are assumed to be real valued. Thus orthonormal matrices satisfy RRT

The constants  $s _ i$  are chosen by the user. The raw varimax rotation is obtained when  $s _ i = 1$ , i = 1,..., K, and the normal varimax rotation is obtained by setting  $s _ i = \sum _ { j = 1 } ^ K ( p _ i ^ j ) ^ 2$ . Another option is to define si as the standard deviation of the ith component of

$$\tilde { \mathbf { X } } ^ { ( K ) } = \sum _ { j = 1 } ^ K \alpha _ j \bar { \mathbf { p } } ^ j ,$$

which is the projection of the original full random vector Xonto the subspace spanned by the K

$$\mathcal { R } ^ { 1 } \mathcal { R } = \mathcal { I } .$$

vectors  $\{ \vec { p } ^ { \mathrm { ~ 1 ~ . ~ . ~ . ~ } } \vec { p } ^ { \mathrm { ~ K ~ } } \}$ .

Note that  $f _ V ( \vec { q } )$  (13.53) can be viewed as the spatial variance of the normalized squares  $( q _ i / s _ i ) ^ 2$ . That is,  $f _ V ( \vec { q }$  ) measures the “weighted

Figure 13.6: January (left) and July (right) versions of the North Atlantic Oscillation pattern derived by Barnston and Livezey [27] by applying varimax rotation to the first 10 normalized EOFs of January and July mean 700 hPa height, respectively. Courtesy R. Livezey.

square amplitude’ variance of qE . Therefore, the North Atlantic Oscillation (NAO, Figure 13.6) minimizing function (13.52) is equivalent to finding a matrix R such that the sum of the total weighted square amplitude variance of the K patterns  $( \vec { q } ^ { - 1 } | \cdots | \vec { q } ^ { k } ) = \mathcal { P R }$  is minimized. See Richman [331] for further details.

13.5.5 Example: Low-frequency Atmospheric Circulation Patterns. Barnston and Livezey [27] argued extensively that rotated EOF analysis is a more effective tool for the analysis of atmospheric circulation patterns than the ‘teleconnection’ analysis (Wallace and Gutzler [409]; see also Section 17.4). They used a varimax rotation of re-normalized EOFs (13.21, 13.22) to isolate the dominant circulation patterns in the Northern Hemisphere (NH) on the monthly time scale. The EOFs used in the study were computed separately for each month of the year from correlation matrices derived from a 35-year data set of monthly mean 700 hPa heights analysed on a 358-point grid. The data set itself was carefully screened to remove known analysis biases. Rotation was performed on the first 10 EOFs in each month. They represent about 80% of the total variance in winter and 70% in summer.

The result of the exercise is an extensive collection of NH circulation patterns. Barnston and Livezey identified 13 patterns: nine cold season patterns, two warm season patterns, and

is evident in every month of the year. Barnston and Livezey estimate that it represents between 15.4% (March) and 7.4% (October) of the total variance. The NAO is the dominant circulation pattern in the solstitial seasons (DJFM and MJJAS). The NAO is characterized by a ‘high’ (this adjective is arbitrary since the sign of the pattern is arbitrary) that is centred, roughly, over Greenland and a low pressure band to the south. Figure 13.6 displays ‘typical’ configurations in winter and summer. The Greenland centre is located at about 70◦ N and 40–60◦ W in winter, and has a zero line at about 50◦ N. This centre retreats northward in summer and a second zero line appears at about 30–35◦ N.

Another pattern extracted by Barnston and Livezey that has been studied by many others is the Pacific/North American (PNA) pattern (Figure 13.7). The PNA is characterized by two centres of the same sign over the Aleutian Islands and the southeastern United States that flank a centre of opposite sign located over western North America. The PNA is evident in winter (December to April) and again in September and October. It is strongest in February when Barnston and Livezey estimate that it represents 13.2% of the total variance.

Even though the rotated EOFs appear to be less prone to ‘mixing’ than ordinary EOFs, a great deal of sampling variability still clouds the

e 1 .28

Figure 13.7: As Figure 13.6, except the February Pacific/North American pattern is displayed. Courtesy R. Livezey.

amount of skill and subjective judgement are needed to classify and name the patterns. This is amply illustrated by Barnston and Livezey [27], who discuss the types of latitude they permitted themselves in developing their classification. Their illustration of six renditions of the NAO obtained for different times of the year (we show two of these in Figure 13.6; see Barnston and Livezey [27, Figure 2]) demonstrates the kind of variability that the analyst must be able to penetrate when classifying estimated patterns.

## 13.5.6 Example: Atlantic Sea-Level Air Pressure. In this subsection we consider the EOFs and varimax-rotated EOFs of North Atlantic monthly mean SLP in DJF.24

The first three EOFs of SLP (Figure 13.8, left hand column) represent 41%, 26% and 9% of the total variance, respectively. The first EOF has almost uniform sign and exhibits one large feature. The second and third EOFs have dipole structures that reflect the constraint that the higher-order EOFs must be orthogonal to the first EOF.

middle and right hand columns) results in little change.

The EOFs of North Atlantic SLP have simple structure, even without rotation. It is therefore not surprising that the application of the varimax rotation technique to these EOFs (Figure 13.8,

• Figure 13.8 (middle column) displays the result of the rotation using K = 5 normalized EOFs as input vectors. The rotated EOFs represent 38%, 24% and 10% of the total variance. Similar results are obtained when K = 5 non-normalized EOFs are used (not shown).  
• The result of the rotation using the first K = 10 non-normalized EOFs is shown in the right hand column of Figure 13.8. The patterns represent 26%, 15%, and 13% of the total variance, respectively. These patterns deviate somewhat from those in the left hand and middle columns of the diagram. They are noisier than the other sets of patterns, including the rotated patterns derived from K = 10 normalized EOFs (not shown). Intuitively this is what we expect since the non-normalized patterns enter the minimization functional with equal weights. Thus the poorly estimated EOFs are as influential as the well-estimated EOFs in the determination of matrix R. In contrast, normalization gives the well-estimated EOFs relatively more influence on the form of R.

The first rotated pattern represents less variance than the first EOF, simply because the first EOF was constructed to maximize the variance. Higher-order rotated EOFs typically represent more variance than the respective EOFs (see, e.g., Table 1 of Barnston and Livezey [27]).

In this example, little is gained by processing the original EOF patterns with the varimax machinery. The rotated EOFs become noisy when too many non-normalized EOFs were used as input.

13.5.7 Example: North Atlantic Sea-surface Temperature. The first three EOFs of the monthly mean SST in DJF represent 26%, 17% and 10% of the total variance, respectively (Figure 13.9, left hand column). These EOFs do not have simple structure. The first contains three well-separated centres of location located in the West Atlantic off the North American coast, south of Greenland, and in the upwelling region off the west coast of Africa.

Varimax rotation leads to a substantially different distribution of variance between patterns (Figure 13.9, middle and right hand columns).

24The analysis presented here and in [13.5.7] were provided by V. Kharin (personal communication). Note that all eigenvalues, EOFs, and rotated EOFs presented here are estimates.

Figure 13.8: First three rotated and unrotated EOFs of North Atlantic SLP in winter. From top to bottom j = 1, j = 2, j = 3. Courtesy V. Kharin.

Left column: Normalized EOFs eE j +.

Middle column: Rotated EOFs derived from K = 5 normalized EOFs.

Right column: Rotated EOFs derived from K = 10 non-normalized EOFs.

• When the input is K = 5 normalized EOFs (Figure 13.9, middle column) the three centres of action in the first EOF are separated and distributed to the first three rotated patterns (which represent 21%, 16% and 15% of the variance, respectively).  
• When the input is K = 5 non-normalized EOFs (i.e., all EOFs have unit length; Figure 13.9, right hand column) the three rotated EOFs represent about the same percentage of variance, namely 15%, 15% and 13%, respectively.25 Note that the sequence of patterns is changed from that

obtained with the normalized EOFs (which have unequal lengths). When more input vectors are used, the rotated patterns become noisier and represent less variance (not shown).

We will revisit the analysis of North Atlantic SST and SLP in [14.3.1]. There we will see that the first two conventional EOFs of the North Atlantic SST reflect two forcing mechanisms, two characteristic variations in the large-scale atmospheric state that are encoded in the first two SLP EOFs shown in Figure 13.8. Thus, in this case, the rotation makes interpretation more difficult by masking the underlying physics (see [14.3.2]).

25Note that the concept of degeneracy is irrelevant for rotated EOFs, since degeneracy is immaterial for the minimization of the functional V.

Figure 13.9: First three unrotated (left hand column) and rotated (middle and right hand columns)  $E O F s$  of North Atlantic monthly mean SST in DJF. From top to bottom:  $j = 1 , \, j = 2 , \, j = 3 .$  Courtesy V. Kharin.

Left column: Normalized EOFs eE j +.

Middle column: Rotated EOFs derived from K = 5 normalized EOFs.

Right column: Rotated EOFs derived from K = 5 non-normalized EOFs.

## 13.5.8 Rotation: a Postscript. EOF rotation 13.6 Singular Systems Analysis and

is often useful, but it is not meant to be a default operation after every EOF analysis. Instead its use should be guided by the problem under consideration.

Jolliffe [198] points out that rotation should be used routinely for subsets of EOFs that have equal, or near-equal, eigenvalues. The corresponding EOFs are not well defined because of their degeneracy (cf. [13.1.8]), and thus the patterns contained by the degenerate EOFs may be arbitrarily rotated within the space that they span. The sensitivity of the rotation to the normalization of the EOFs becomes less relevant since all eigenvalues are similar.

## Multichannel SSA

13.6.1 General. The Singular Systems Analysis (SSA; see Vautard, Yiou, and Ghil [381] or Vautard [380]) and the Multichannel Singular Spectrum Analysis (MSSA, see Plaut and Vautard [317]) are time series analysis techniques used to identify recurrent patterns in univariate time series (SSA) and multivariate time series (MSSA). Mathematically, SSA and MSSA are variants of conventional EOF analysis, but the application of the mathematics is markedly different. Vautard [380] reviews recent applications of SSA and MSSA. Allen and colleagues [8, 9,

10] have investigated various aspects of these methods.

13.6.2 Singular Systems Analysis. Univariate time series Xt are considered in SSA. An mdimensional vector time series Yt is derived from Xt by setting:

$$\vec { \mathbf { Y } } _ t = ( \mathbf { X } _ t , \mathbf { X } _ { t + 1 } , \dots , \mathbf { X } _ { t + m - 1 } ) ^ T .$$

(13.54) A Singular Systems Analysis is an EOF analysis of Yt .

The vector space occupied by  $\bar { \mathbf { Y } } _ t$  is called the delay-coordinate space.

The (zero lag) covariance matrix of Y, ΣYY = Cov¡ YEt, YEt ¢ , is a Toplitz matrix ¨ . 26 Element (j, k) of  $\Sigma _ { Y Y }$ , say  $\sigma _ { j k }$ , is the covariance between the jth element of  $\bar { \mathbf { Y } } _ t ( \mathbf { X } _ { t + j - 1 } )$  and its  $k$ th element  $\mathbf { X } _ { t + k - 1 }$ . Thus

$$\sigma _ { j k } = \gamma _ { x x } ( | j - k | ) ,$$

where γxx (·) is the auto-correlation function of Xt . All off-diagonal elements of ΣYY are identified by  $| i - j | = \tau$  and have the same value  $\gamma _ { x x } ( \tau )$ . Thus, matrix  $\boldsymbol { \Sigma } _ { Y Y }$  is band-structured and contains all auto-covariances of  $\mathbf { X } _ t$  up to lag  $m - 1$ . The covariance and correlation matrices of Yt differ by only a constant factor (1/σ2 X ). They therefore have the same eigenvectors. The eigenvalues of the two matrices differ by the same constant factor.

The eigenvectors  $\vec { e } ^ i$  of  $\Sigma _ { Y Y }$ , sometimes called time EOFs, are interpreted as a sequence in time. Each eigenvector  $\vec { e } ^ i$  is a normalized sequence of m time-ordered numbers,

eE i = ³ ei 0,..., ei m−1 ´T , (13.55) that may be understood as a ‘typical’ sequence of events. The orthogonality of the eigenvectors in the delay-coordinate space, eE j T eE k = δ jk , is equivalent to the temporal orthogonality of any two typical sequences  $( e _ 0 ^ j , \dots , e _ { m - 1 } ^ j )$  and  $( e _ { 0 } ^ { k } , \dots , e _ { m - 1 } ^ { k } ) :$ 

m i=0 X−1 e j i ek i = δ jk . (13.56)

The EOF coefficients αk (t) =hyEt, eE k i= m i=0 X−1 Xt+i ek i (13.57)

are empirically determined averages (recall Section 10.5) of length  $m .$  That is,  $\alpha _ { k } ( t )$  is a filtered 27 version of the original time series Xt , with filter weights that are given by the kth eigenvector. When Xt is dominated by high-frequency variations, the dominant eigenvectors will be high-pass filters, and when most of the variance of Xt is concentrated at low frequencies the dominant eigenvectors will act as low-pass filters. The eigenvectors will generally not form symmetric filters. Thus we need to be aware that operation (13.57) causes a frequency-dependent phase shift.

the total variance of  $\bar { \mathbf { Y } } _ t$  to the  $m$  eigenvalues  $\lambda _ i$ . As with ordinary EOF analysis, SSA distributes The total variance of  $\bar { \mathbf { Y } } _ t$  is equal to  $m$  times the variance of Xt . Thus

$$\sum \lambda _ i = m \mathrm { V a r } ( \mathbf { X } _ t ) . \quad ( 1 3 . 5 8 )$$

The vector-matrix version of (13.57) is

$$\vec { \alpha } ( t ) = \mathcal { P } \bar { \mathbf { Y } } _ t$$

where  $\vec { \alpha } ( t )$  and  $\mathcal { P }$  are defined in the usual way. Thus the auto-correlation function of the multivariate coefficient process  $\vec { \alpha } ( t )$  is related to the auto-correlation function of Xt by

$$\boldsymbol { \Sigma } _ { \alpha \alpha } ( t ) = \mathcal { P } \boldsymbol { \Sigma } _ { Y Y } ( \tau ) \mathcal { P } ^ { \mathrm { T } }$$

where  $\Sigma _ { Y Y } ( \tau )$  is the matrix whose  $( i , j )$  th entry is given by

$$[ \Sigma _ { Y Y } ( \tau ) ] _ { i , j } = \gamma _ { x x } ( \tau + j - i ) . \quad ( 1 3 . 5 9 )$$

Note that

$$\boldsymbol { \Sigma } _ { \alpha \alpha } ( 0 ) = \Lambda = \mathrm { d i a g } ( \lambda _ { 1 } , \ldots , \lambda _ { m } ) .$$

13.6.3 Reconstruction in the Time Domain.

Also, as with ordinary EOFs,

YE t = Xm αi(t)eE i .

i=1

(13.60)

Thus, using equation (13.60) to expand Yt, Yt−1,..., Yt−m+1, we find that Xt has m equivalent time expansions in the m ‘SSA-signals’:

Xt = Xm i1 αi(t)e i 1

$$= \sum _ { i = 1 } ^ m \alpha _ i ( i - i ) e _ 2 ^ i$$

(13.61)

= Xm αi(t − m + 1)e i m.

26The elements on each diagonal of a Toplitz matrix are ¨ equal. That is, if A is an m × m matrix and if there are constants  $c _ { ( - ( n - 1 ) ) } , \dots , c _ { ( n - 1 ) }$  such that  $\mathcal { A } _ { i , j } = c _ { j - i }$  , then A is Toplitz. Graybill [148] describes some of their properties ¨ (see Section 8.15).

27See Section 17.5.

Each of these expansions distributes the variance of the SSA-signals differently. In fact, using the orthogonality of the EOF coefficients, it is easily shown that

Var(Xt) = Xm i=1 λi ³ e i k ´2 (13.62)

for all k. 28 If we consider the normalized representation (13.22) we find that the SSA patterns add to the same numbers:

0.00.5 1.0

$$\sum ( e _ k ^ { i + 1 } ) ^ 2 = \text { c o n s t a n t } , \quad ( 1 3 . 6 3 )$$

for all lags k.

13.6.4 Paired Eigenvectors and Oscillatory Components. We now consider, briefly, time series that contain an oscillatory component. For simplicity, we suppose that Xt is pure cosine so that

$$\vec { \mathbf { Y } } _ t = ( \mathbf { X } _ t , \dots , \mathbf { X } _ { t + m - 1 } ) ^ T$$

$$= \left ( \cos \left ( 2 \pi \frac { t } { m } \right ) , \dots , \cos \left ( 2 \pi \frac { t + m - 1 } { m } \right ) \right ) ^ T .$$

By equation (13.60), the time EOFs must be able to represent this structure. Suppose one of the time EOFs contains the cosine pattern, that is,

$$\bar { e } ^ i = \left ( 1 , \cos \left ( \frac { 2 \pi } { m } \right ) , \dots , \cos \left ( \frac { 2 \pi ( m - 1 ) } { m } \right ) \right ) ^ 1 .$$

Then  $\bar { \mathbf { Y } } _ 0 = \vec { \mathbf { e } } ^ i$ . However, one time step later, we have

| -0.5 | 3 |   |   |
|------|---|---|---|
|      | 1 | 2 | 3 |

$$\bar { \mathbf { Y } } _ 1 = \left ( \cos \left ( \frac { 2 \pi } { m } \right ) , \dots , \cos \left ( \frac { 2 \pi ( m - 1 ) } { m } \right ) , 1 \right ) ^ T
= \cos \left ( \frac { 2 \pi } { m } \right ) \left ( 1 , \cos \left ( \frac { 2 \pi } { m } \right ) , \dots , \cos \left ( \frac { 2 \pi ( m - 1 ) } { m } \right ) \right ) ^ T
- \sin \left ( \frac { 2 \pi } { m } \right ) \left ( 0 , \sin \left ( \frac { 2 \pi } { m } \right ) , \dots , \sin \left ( \frac { 2 \pi ( m - 1 ) } { m } \right ) \right ) ^ T
= \cos \left ( \frac { 2 \pi } { m } \right ) \vec { e } ^ { i i } - \sin \left ( \frac { 2 \pi } { m } \right ) \vec { e } ^ { j } ,$$

where  $\vec { e } ^ { j } = \left ( 0 , \sin \left ( \frac { 2 \pi } { m } \right ) , \dots , \sin \left ( \frac { 2 \pi ( m - 1 ) } { m } \right ) \right ) ^ { \top }$  is

another eigenvector of Yt . At time t,

$$\ddot { \mathbf { Y } } _ t = \cos \left ( \frac { 2 \pi t } { m } \right ) \vec { \mathbf { e } } ^ i - \sin \left ( \frac { 2 \pi t } { m } \right ) \vec { \mathbf { e } } ^ { j }
= \alpha _ i ( t ) \vec { e } ^ { i } + \alpha _ j ( t ) \vec { e } ^ { j }$$

where  $\alpha _ i ( t ) = \cos \left ( \frac { 2 \pi t } { m } \right )$  and  $\alpha _ j ( t )$  - sin ¡ 2πt m ¢ . Note that both coefficients have the same “variance’ (i.e.,  $\lambda _ i = \lambda _ j$  ), and that the coefficients are  $9 0 ^ \circ$  out-of-phase.

While the example is artificial, the properties of the eigenvectors and coefficients above characterize what happens when Xt contains an oscillatory 28Note that (13.62) is just a special case of (13.7).

Figure 13.10: The first four time EOFs of an AR(1) process with a = 0.8 obtained using window length m = 6. The patterns are normalized with the square root of the eigenvalue.

signal. That is, we expect to find a pair of degenerate EOFs with coefficients that vary coherently and are  $9 0 ^ { \circ }$  out-of-phase with each other.  $^ { 2 9 }$  The pair of (13.64) patterns and their coefficients may be written as one complex pattern and one complex coefficient.

13.6.5 SSA of White Noise. A white noise process {Xt} (see [10.2.3]) consists of a sequence of independent, identically distributed random variables. It has auto-covariance function  $\gamma _ { x x } ( \tau )$  such that  $\gamma _ { x x } ( 0 ) = \text { V a r } ( \mathbf { X } _ t )$  and  $\gamma _ { x x } ( \tau ) = 0$  for nonzero τ . Thus

$$\boldsymbol { \Sigma } _ { Y Y } = \mathsf { V a r } ( \mathbf { X } _ t ) \mathcal { I } ,$$

where Yt is the delay-coordinate space version of  $\mathbf { X } _ { t }$  (13.58) and  $\mathcal { I }$  is the  $m \times m$  identity matrix. Hence  $\bar { \mathbf { Y } } _ t$  has  $m$  eigenvalues  $\lambda _ i = \text { V a r } ( \mathbf { X } _ t )$  and m degenerate eigenvectors. One possible set of eigenvectors are the unit vectors, eE i (0,..., 1,..., 0) with the 1 in the ith column. 13.6.6 SSA of Red Noise. Red noise processes30 have exponentially decaying auto-covariance functions  $\gamma _ { x x } ( \tau ) = \sigma _ X ^ 2 a ^ { | \tau | }$ , where  $\sigma _ X ^ 2 = \text { V a r } ( \mathbf { X } _ t )$ .

| Thus       |     |      |
|------------|-----|------|
|            | 1   | a    |
| ΣYY = σ2 X | a   | 1    |
|            | m−1 | am−2 |

29Compare with the discussion of complex POP coefficients in Chapter 15.

30AR(1), or ‘red noise,’ processes were introduced in [10.3.2]. They can be represented by a stochastic difference equation  $\mathbf { X } _ { t } = a \mathbf { X } _ { t - 1 } + \mathbf { Z } _ { t } ,$  where  $\mathbf { Z } _ { t }$  is white noise. The auto-covariance function was derived in [11.1.6]. We represent the lag-1 correlation coefficient by  $^ { \circ } a ^ { * }$  instead of  $^ { \circ } \alpha ^ { * }$  to avoid confusion with our notation for the EOF coefficients.

0.00.20.40.60.81.0

| 0.00.5 1.0 -0.5 |   |   |   |   |    |    |
|-----------------|---|---|---|---|----|----|
|                 | 2 | 4 | 6 | 8 | 10 | 12 |

Figure 13.11: Eigenspectra obtained with window length m = 6 for AR(1) processes with a = 0.99, 0.90, 0.80, 0.60, 0.40, 0.20, and 0.05. The process with αE = (0.3, 0.3) obtained using spectra are normalized by the variance of the process.

When  $m = 2 , \ \Sigma _ { Y Y }$  has eigenvalues (1 - a) and (1 + a) and corresponding time EOFs  $( 1 / \sqrt { 2 } , - 1 / \sqrt { 2 } ) ^ { \mathrm { T } }$  and  $( 1 / \sqrt { 2 } , 1 / \sqrt { 2 } ) ^ { \mathrm { T } } .$  The order of the eigenvalues and EOFs depends upon the sign of a. Given a specific window length m, the same EOFs are obtained for all AR(1) processes Xt .

The first four AR(1) time EOFs for window length m = 6 are shown in Figure 13.10. The patterns are multiplied by the square root of the eigenvalue, as in equation (13.22). The kth pattern crosses the zero line k − 1 times. Thus, the time EOFs are ordered by time scale, with most variance contributed by the variability with longest time scales.

One characteristic of the time EOFs is that no two patterns have the same number of zeros. Thus oscillatory behaviour, such as that described in [13.6.4], is not possible. This is consistent with the discussion in [11.1.2], when we also found no indication of oscillatory behaviour in AR(1) processes.

Figure 13.11 shows the eigenspectra of several AR(1) processes for the same window length m. The larger the ‘memory’ a, the steeper the spectrum. In the extreme case with a = 0.99, almost all variance is contributed by the ‘almost constant’ first time EOF. At the other end of the memory scale (a = 0.05) all time EOFs contribute about the same amount of variance.

13.6.7 SSA of an AR(2) process. An AR(2) process has the form

Figure 13.12: First six time EOFs of an AR(2) window length m = 12. The patterns are normalized with the square root of the eigenvalue. The eigenvalues are given at the bottom.

[10.3.3]. The auto-covariance function is either the sum of the auto-covariance functions of two red noise processes (11.4), or it is a damped oscillatory function (11.9) (for details, see [11.1.9]).

The process with coefficients  $a _ 1 = a _ 2 =$  0.3 was found to belong to the former ‘nonoscillatory’ group. The first six time EOFs obtained using window length m = 12 are shown in Figure 13.12. Similar to the AR(1) process, all eigenvectors have different patterns, with the kth eigenvector having (k − 1) zeros. All eigenvalues are well separated. Consistent with the discussion in [11.1.7] and [11.2.6], an oscillatory mode is not identified. Note the similarity between the patterns in Figure 13.12 and the AR(1) patterns shown in Figure 13.10. (The patterns in Figure 13.12 are not sensitive to the choice of m.)

The other AR(2) process considered previously has  $\alpha _ 1 = 0 . 9 , \alpha _ 2 = - 0 . 8$ . This process has oscillatory behaviour with a ‘period’ of 6 time steps (see [10.3.3], [11.1.7] and [11.2.6]). The time EOFs of this process, obtained using window length m = 12, are shown in Figure 13.13. The first two time EOFs are sinusoidal, with a period of 6 time steps, and phase-shifted by 1 to 2 time steps (a quarter of a period, 1.5 time steps, can not be represented in time steps of 1). The two time EOFs share similar eigenvalues (4.2 and 4.1) and obviously represent an oscillatory mode as described in [13.6.4]. The higher index time EOFs are reminiscent of the time EOFs obtained for AR(1) processes.

$$\mathbf { X } _ { t } = a _ { 1 } \mathbf { X } _ { t - 1 } + a _ { 2 } \mathbf { X } _ { t - 2 } + \mathbf { Z } _ { t }$$

| -10 1 2 3 |   |     |   | 5.6 |    |    |
|-----------|---|-----|---|-----|----|----|
|           | 2 | 4 - | 6 | 8   | 10 | 12 |

Figure 13.13: First six time EOFs of an AR(2) process with aE = (0.9, −0.8) obtained using window length m = 12. The patterns are normalized with the square root of the eigenvalue. The eigenvalues are given at the bottom.

13.6.8 Multichannel Singular Spectrum Analysis. MSSA (see Vautard [380]) differs from SSA only in the dimension of the basic time series, which is now  $m ^ \prime$ -dimensional rather than one-dimensional. The derived random vector Yt is therefore mm0 -dimensional. Thus MSSA is Extended EOF analysis [13.1.8] in which m consecutively observed fields are concatenated together. The number of fields m is usually small compared with the field dimension  $m ^ { \prime }$  in EEOF analysis. The opposite, m > m0 , is often true in MSSA.

13.6.9 Estimation. We conclude with a brief comment on the estimation of eigenvalues and time EOFs in SSA. The same applies, by extension, to the eigenvalues and space-time EOFs in MSSA.

SSA is applied to a finite sample of observations  $\{ \mathbf { x } _ 1 , \dots , \mathbf { x } _ n \}$  with  $n \gg m$  by first forming  $\bar { \mathbf { Y } }$ - vectors,

yE1 = (x1,..., xm) T yE2 = (x2,..., xm+1) T

$$\ddot { \mathbf { y } } _ { n - m + 1 } = ( \mathbf { x } _ { n - m + 1 } , \dots , \mathbf { x } _ n ) ^ { \mathbf { T } } .$$

Conventional EOF analysis is applied to the E resulting sample of n − m + 1 Y-vectors. The estimated eigenvalues and EOFs can be computed from either the estimated covariance matrix of Y (see [13.2.4]) or by means of SVD (see [13.2.8]).

Note that neither North’s Rule-of-Thumb [13.3.5] nor Lawley’s formulae (13.38, 13.39) can be used to assess the reliability of the estimate directly because consecutive realizations of Yt are auto-correlated (see (13.33)). The effects of temporal dependence must be accounted for (see Section 17.1) when using these tools.

Allen and co-workers [8, 9, 10] discuss the problem of discriminating between noisy components and truly oscillatory modes in detail.

## 14 Canonical Correlation Analysis

14.0.0 Overview. Just as EOF analysis (Chap- seasonal means and daily standard deviations of ter 13) is used to study the variability of a random vector X, Canonical Correlation Analysis (CCA) is used to study the correlation structure of a pair of random vectors Xand Y.

CCA and EOF analyses share similar objectives and similar mathematics. One interpretation of the first EOF  $\vec { e } ^ { 1 }$  of  $\bar { \mathbf { X } }$  is that  $\bar { \mathbf { X } } ^ T \vec { e } ^ { 1 }$  is the linear

combination of elements of Xwith the greatest variance (subject to kEe 1k= 1). The second EOF  $\vec { e } ^ { 2 }$  provides the linear combination  $\bar { \textbf { X } } ^ { 2 }$  with greatest variance that is uncorrelated with XE T eE 1, and so on. The objective of CCA is to find a k f E 1 Y k= 1) so that the correlation between linear pair of patterns  $\vec { f } _ X ^ { 1 }$  and  $\vec { f } _ Y ^ { - 1 }$  (subject to  $\| \vec { f } _ X ^ { 1 } \| =$  combinations  $\bar { \mathbf { X } } ^ { T } \vec { f } _ { X } ^ { - 1 }$  and  $\bar { \mathbf { Y } } ^ { T } \vec { \mathbf { f } } ^ { - 1 }$  is maximized.1 A second pair of patterns  $\vec { f _ { X } } ^ { 2 }$  and  $\vec { f _ { Y } } ^ { 2 }$  is found so that  $\bar { \mathbf { X } } ^ T \vec { f } _ { X } ^ 2$  and  $\bar { \mathbf { Y } } ^ { 1 } \vec { \mathbf { I } } ^ 2$  are the most strongly not correlated with  $\bar { \mathbf { X } } ^ { T } \vec { f } _ { X } ^ { - 1 }$  and  $\bar { \mathbf { Y } } ^ { T } \vec { f } _ { Y } ^ { - 1 }$  , and so on. correlated linear combinations of XE and YE that are

Canonical Correlation Analysis was first described by Hotelling [187].

The ‘Canonical Correlation Patterns’ of a paired random vector (X, Y) are defined in Section 14.1 and their estimation is described in Section 14.2 Examples of some applications are given in Section 14.3. A closely related technique, called Redundancy Analysis, is described in Section 14.4. 14.0.1 Introductory Example: Large-scale Temperature and SLP over Europe and Local Weather Elements in Bern. Gyalistras et al. [152] analysed the simultaneous variations of the local climate in Bern (Switzerland) and the troposphere over the North Atlantic in DJF. The state of the local climate in a given season was represented by a 17-dimensional random vector X consisting of the number of days in the season with at least 1 mm of precipitation, and the

the daily mean, minimum, maximum, and range c of temperature, precipitation, wind speed, relative humidity, and relative sunshine duration. The large-scale state of the atmosphere was represented by a vector Yconsisting of the near-surface temperature and sea-level pressure (SLP) fields over Europe and the Northeast Atlantic Ocean.

CCA was used to analyse the joint variability of Xand Y. As noted above, this technique finds pairs of patterns such that the correlation between two corresponding pattern coefficients is maximized.

The pair of patterns with the largest correlation is shown in Figure 14.1. The two patterns, one of which consists of two sub-patterns for the pressure and temperature (Figure 14.1, top and middle), have a meaningful physical interpretation. Below normal temperatures in Bern are associated with high pressure over the British Isles and below normal temperatures in the rest of Europe since the correlation between the local climate pattern (bottom panel, Figure 14.1) and the tropospheric pattern (top two panels, Figure 14.1) is negative. Weakened westerly flow is associated with reduced precipitation; the seasonal mean, standard deviation, and number of ‘wet’ days all tend to be below normal. The large-scale patterns have little effect on wind speed and relative humidity.

The link between the two patterns in Figure 14.1 is strong. The correlation between the coefficient time series (not shown) is −0.89, and the CCA pattern represents a large proportion of the variance of the local climate (Figure 14.2). More than 50% of interannual variance of the seasonal means of daily mean, minimum and maximum temperature are represented by the first CCA pair. They also represent almost 80% of the interannual variance of DJF precipitation and about 75% of the interannual variance of the number of ‘wet’ days.

## 14.1 Definition of Canonical

## Correlation Patterns

1One could also choose  $\vec { f } _ X ^ { - 1 }$  and  $\vec { f } _ Y ^ { - 1 }$  to maximize the covariance between  $\bar { \mathbf { X } } ^ { \mathrm { T } } f _ { X } ^ { - 1 }$  and  $\bar { \mathbf { Y } } ^ { 1 } f _ { Y } ^ { - 1 }$  . Climatologists sometimes call this SVD analysis since the patterns are found by obtaining a singular value decomposition of the cross-covariance matrix. See [14.1.7], Bretherton, Smith, and Wallace [64] and Cherry [83].

Temperature (mean)

- Temp. (daily max.) - UIIIIIIII Temp. (daily min.) VIIIII Temp. (daily range) Precipitation Windspeed - Relative Humidity Sunshine

Number of days with

precip) lmm -0.6-0.4-0.2 0 0.2 0.4 0.6 0.8 Means 田田 Total Z std. Dev.

Figure 14.1: First pair of canonical correlation patterns of Y= (DJF mean SLP, DJF mean temperature) and a vector Xof DJF statistics of local weather elements at Bern (Switzerland).

Top: The SLP part of the first canonical correlation pattern for Y.

Middle: The near-surface temperature part of the first canonical correlation pattern for Y. Bottom: The canonical correlation pattern for the local variable X.

Note that the correlation between the corresponding pattern coefficients is negative. From Gyalistras et al. [152].

## Temperature (mean)

## Temp. (daily max.)

Temp. (daily min.)

Temp. (daily range)

Precipitation IIIIIIIIIII Windspeed F Relative Humidity Sunshine

## Number of days with

| precip) lmm |   |       |    |   |             |    |     |
|-------------|---|-------|----|---|-------------|----|-----|
|             | 0 | 20    | 40 |   | 60          | 80 | 100 |
|             |   |       |    | % |             |    |     |
|             |   | Means |    |   | A std. Dev. |    |     |
| EE Total    |   |       |    |   |             |    |     |

Figure 14.2: Percentage of year-to-year variance of the local climate variables for Bern represented by the first CCA pair.

 $m _ Y$ -dimensional random vector  $\bar { \mathbf { Y } }$ . We require an  $m _ X$ -dimensional vector  $\hat { f } _ X$  and an  $m _ Y$  -dimensional vector  $\vec { J } _ Y$  such that the inner products  $\beta ^ X =$   $\langle \bar { \mathbf { X } } , \vec { f } _ X \rangle$  and  $\beta ^ Y = \langle \bar { \mathbf { Y } } , \vec { f } _ Y ^ z \rangle$  have maximum correlation. That is, we want to maximize

ρ = Cov¡ q Var¡ β X ¢ β ,β¢ Var¡ βY ¢

1

(14.1)

f ET X Cov¡ XE , YE ¢ f E Y ¢ . q Var¡ hXE , f E X i ¢ Var¡ hYE , f E Y i

Note that if a pair of vectors  $\vec { f } _ X$  and  $\vec { f } _ Y$  maximizes (14.1), then all vectors  $\alpha _ X \vec { f } _ X$  and  $\alpha _ Y \vec { f } _ Y$  do the same for any nonzero  $\alpha _ X$  and  $\alpha _ Y$ . Thus the patterns  $\vec { f } _ X$  and  $\vec { J } _ Y$  are subject to arbitrary normalization. In particular, we can choose patterns such that

Var¡ hX, f E E X i ¢ = f ET X ΣXX f E X = 1

(14.2)

where  $\boldsymbol { \Sigma } _ { X X }$  and  $\boldsymbol { \Sigma } _ { Y Y }$  are the covariance matrices of Xand Y. Then equation (14.1) can be rewritten as  $\rho = \bar { f } _ X ^ T \Sigma _ X Y \vec { f } _ Y , \quad ( 1 4 . 4 )$  where ΣXY is the cross-covariance matrix

$$\boldsymbol { \Sigma } _ { X Y } = \boldsymbol { \mathcal { E } } \left ( ( \vec { \mathbf { X } } - \vec { \mu } _ X ) ( \vec { \mathbf { Y } } - \vec { \mu } _ Y ) ^ { \mathbf { T } } \right ) .$$

Vectors  $\vec { f } _ X$  and  $\vec { f } _ Y$  are found by maximizing

² = f X ΣXY f T ET Y + ζ( f Σ X ΣXX f E T X − 1) where  $\zeta$  and  $\eta$  are Lagrange multipliers that are used to account for constraints (14.2) and (14.3). Setting the partial derivatives of ² to zero, we obtain

∂ f ∂² E = ΣXY f E Y + 2ζΣXX f E X = 0

so that

$$\Sigma _ { X X } ^ { - 1 } \Sigma _ { X Y } \vec { f } _ Y = - 2 \xi \vec { f } _ X ,$$

and

∂² E = ΣT XY f E X + 2ηΣYY f E Y = 0,

$$\mathbf { \Sigma } _ { Y Y } ^ { - 1 } \mathbf { \Sigma } _ { X Y } ^ T \vec { f } _ X = - 2 \eta \vec { J } _ Y ^ * .$$

which is equivalent to - -

Then (14.9) is substituted into (14.7) and vice versa to obtain a pair of eigen-equations for  $\bar { f } _ X$  and f Y :

Σ−1 XXΣXY Σ−1 YY ΣT XY f E X = 4ζη f E X

Thus the correlation is the square root of the eigenvalue that corresponds to eigenvectors  $\vec { f } _ { X }$  and f Y . 3

14.1.2 More Pairs. The derivation detailed above can now be repeated to obtain m = E E  $\min ( m _ X , m _ Y )$  pairs of patterns  $( \vec { f } _ X ^ i , \vec { f } _ Y ^ i )$  and  $m$  corresponding pairs of canonical variates4

(14.6) β X i =hX, f Y E Ei X i i

(14.12)

14 (.13)

with correlation

$$\frac { ( 1 4 . 7 ) } { ( 1 4 . 7 ) } \quad \rho _ i = \text { C o v } ( \beta _ i ^ { X } , \beta _ i ^ { Y } ) = \sqrt { \lambda _ i } .$$

The patterns and canonical variates are indexed (14.8) in order of decreasing eigenvalue λi . Pairs of canonical variates are uncorrelated. That is, for i 6= j,

$$( 1 4 . 9 ) \quad \text { C o v } \left ( \beta _ i ^ X , \beta _ j ^ X \right ) = \text { C o v } \left ( \beta _ i ^ Y , \beta _ j ^ Y \right )
= \operatorname { C o v } \left ( \beta _ i ^ X , \beta _ j ^ Y \right ) = 0 .$$

(14.10) 14.1.3 The Canonical Correlation Patterns.

An argument similar to that used to establish Theorem [13.2.4] proves that the two matrices share the same non-negative eigenvalues.2 The eigenvectors of the two matrices are related to each other through a simple equation: if  $\bar { f } _ X$  is a solution of equation (14.10), then  $\boldsymbol { \Sigma } _ { Y Y } ^ { - 1 } \Sigma _ { X Y } ^ { 1 } \vec { J } _ X$  is a solution of equation (14.11), provided that their joint eigenvalue is nonzero. Finally, equation (14.4) is maximized by letting  $\bar { f } _ X$  and  $\vec { f } _ Y$  be the solutions of equations (14.10) and (14.11) that correspond to the largest eigenvalue  $\lambda = 4 \zeta \eta$ .

Now that we have found the canonical random variables  $\beta ^ X = \langle \bar { \mathbf { X } } , \vec { f } _ X \rangle$  and  $\beta ^ Y = \langle \bar { \mathbf { Y } } , \vec { f } _ Y \rangle$  that are most strongly correlated, the natural next step is to find the value of ρ. Using equations (14.4), (14.6), (14.8), and (14.2), (14.3) in sequence, we find:

$$\rho ^ { 2 } = \vec { f } _ { X } ^ { \mathrm { T } } \Sigma _ { X Y } \vec { f } _ { Y } \vec { f } _ { Y } ^ { \mathrm { T } } \Sigma _ { X Y } ^ { \mathrm { T } }$$

= 4ηζ f ET X ΣXX f E X f ET Y ΣYY f E Y

= λ.

2Note that if f E X is a solution of equation (14.10), then Σ1/2 XX f E X is an eigenvector

of

Σ−1 YY ΣT XY Σ−1 XXΣXY f E Y = 4ζη f E Y . (14.11) For simplicity, we assume in this subsection that E E Xand Yare of the same dimension m. Then the canonical variates  $\vec { \beta } ^ X = ( \beta _ 1 ^ X , \dots , \beta _ m ^ X ) ^ T$  and  $\vec { \beta } ^ { \mathrm { ~ Y ~ } } = ( \beta _ { 1 } ^ { Y } , \dots , \beta _ { m } ^ { Y } ) ^ { \mathrm { ~ T ~ } }$  can be viewed as the result of coordinate transforms that have been applied to E E E E  $\bar { \mathbf { X } }$  and  $\vec { \mathbf { Y } }$ .5 The transformations relate  $\vec { \beta } ^ X$  and  $\vec { \beta } ^ Y$  to  $\bar { \mathbf { X } }$  and  $\vec { \mathbf { Y } }$  through unknown matrices  $\mathcal { F } _ X$  and FY :

$$\ddot { \mathbf { X } } = \mathcal { F } _ X \vec { \beta } ^ X
\vec { \textbf { Y } } = \mathcal { F } _ { Y } \vec { \beta } ^ { Y } .$$

-

(14.14)

To find  $\mathcal { F } _ X$ , note that

$$\bar { \beta } ^ X = ( ( \bar { \mathbf { X } } , \bar { f } _ X ^ 1 ) , \dots , \langle \bar { \mathbf { X } } , \bar { \mathbf { f } } ^ m ) ) ^ T$$

= f T XXE

3 Note that the sign of the correlation is arbitrary since  $\vec { f } _ X$  and  $\vec { f _ { Y } }$  are determined uniquely only up to their signs. 4We assume that  $( \Sigma _ { X , X } ^ { - 1 / 2 } ) ^ T \Sigma _ { X Y } \Sigma _ { Y Y } ^ { - 1 } \Sigma _ { X Y } ^ { \Gamma } \Sigma _ { X Y } ^ { - 1 } \Sigma _ { X Y } ^ { - 1 / 2 }$  (or, equivalently,  $( \Sigma _ { Y Y } ^ { - 1 / 2 } ) ^ { \mathrm { T } } \Sigma _ { X Y } ^ { T } \Sigma _ { X Y } ^ { - 1 } \Sigma _ { X Y } \Sigma _ { Y Y } \Sigma _ { Y Y } ^ { - 1 / 2 } )$  has  $m =$  min(mX , mY ) distinct, nonzero eigenvalues. Eigenvalues of multiplicity greater than one lead to degeneracy just as in EOF analysis. Uncorrelated canonical variates can still be constructed, but their interpretation is clouded by their nonunique determination. Tools comparable to North’s Rule-of- Thumb [13.3.5] are not yet developed for CCA. Note that a pair of degenerate eigenvalues may be an indication of a propagating pattern. See Chapter 15.

 $( \Sigma _ { X X } ^ { - 1 / 2 } ) ^ T \Sigma _ { X Y } \Sigma _ { Y Y } ^ { - 1 } \Sigma _ { X Y } ^ T \Sigma _ { X Y } ^ { T } \Sigma _ { X Y } ^ { - 1 / 2 } .$  Similarly,  $\Sigma _ { Y Y } ^ { 1 / 2 } f _ Y$  an eigenvector of  $( \Sigma _ { V Y } ^ { - 1 / 2 } ) ^ T \Sigma _ { X Y } ^ { \Gamma } \Sigma _ { X Y } ^ { - 1 } \Sigma _ { X Y } \Sigma _ { Y Y } \Sigma _ { Y Y } ^ { - 1 / 2 }$ . Since these are non-negative definite matrices, their eigenvalues are real and non-negative.

where  $\mathbf { f } _ X$  is the  $m \times m$  matrix with eigenvector  $\vec { f } _ X ^ { ( i ) }$  last set of vectors, the  $\bar { \mathbf { Y } }$ -canonical correlation in its ith column. Thus

$$\text { C o v } ( \ddot { \mathbf { X } } , \vec { \beta } ^ X ) = \text { C o v } ( \bar { \mathbf { X } } , \mathbf { f } ^ T \vec { \mathbf { X } } )$$

$$= \text { C o v } ( \vec { \mathbf { X } } , \vec { \mathbf { X } } ) \mathbf { f } _ X = \Sigma _ { X X } \mathbf { f } _ X .$$

However, substituting equation (14.14) for XE , we also have

$$\text { C o v } ( \bar { \mathbf { X } } , \vec { \beta } ^ X ) = \text { C o v } ( \mathcal { F } _ X \vec { \beta } ^ X , \vec { \beta } ^ X )$$

= F X Cov(βE X , βE X ) = F X

| since Cov(βE X , βE X ) = I. Thus |         |
|-----------------------------------|---------|
| F X = ΣXX fX                      | (14.15) |
| and similarly                     |         |
| FY = ΣYY fY                       | (14.16) |

The columns of  $\mathcal { F } _ X$  and  $\mathcal { F } _ Y$ ,  $\bar { F } _ X ^ i$  and  $\bar { F } _ Y ^ i$ , are called the canonical correlation patterns. 6 The canonical variates  $\beta _ i ^ X$  and  $\beta _ i ^ Y$  are also often called canonical correlation coordinates. Since the canonical correlation coordinates are normalized to unit variance, the canonical correlation patterns are expressed in the units of the field they represent, and they indicate the ‘typical’ strength of the mode of covariation described by the patterns.

While the matrix-vector representations of X and Yin (14.14) are convenient for the derivation of F X and FY , they are not very evocative. Therefore, note that (14.14) can also be written as XE = P i β X i FEi X

YE = P i βY i FEi Y . (14.17)

This allows us to see more clearly that (14.14) describes an expansion of Xand Ywith respect to their corresponding canonical correlation patterns. It also suggests that it may be possible to approximate Xand Yby truncating the summation in (14.17).

14.1.4 Computational Aspects. Once we know one set of vectors, say f X , all other vectors are i easily obtained through simple matrix operations. Let us assume that we have the vectors f X . i Then (14.15) yields Fi X . In [14.1.1] we noted normalization. Application of (14.16) gives the

patterns  $\bar { F } _ { Y } ^ { i }$ . It is therefore necessary to solve only the smaller of the two eigenproblems (14.10) and (14.11).

14.1.5 Coordinate Transformations. What happens to the canonical correlation patterns and correlations when coordinates are transformed by an invertible matrix  $\mathcal { L }$  through  $\mathcal { L X } = \textbf { Z }$  For simplicity we assume random vector Yis unchanged.

To get the same maximum correlation (14.1), we have to transform the patterns  $\vec { f } _ { X } ^ { i }$  with  $\mathcal { L } ^ { - 1 }$  ,  $\vec { f } _ Z ^ i = ( \mathcal { L } ^ { - 1 } ) ^ T \bar { f } _ X ^ i . \quad ( 1 4 . 1 8 )$  Thus the canonical correlation coordinates  $\beta _ { i } ^ { X } =$  h f Z ,Zi=h f i X , Xi are unaffected by the trans- i formation. Note that relation (14.18) can also be E E obtained by verifying that  $\vec { f } _ { Z } ^ { i }$  and  $\vec { f } _ { X } ^ { i }$  are eigenvecvalues.

tors of the CCA matrices  $\boldsymbol { \Sigma } _ { Z Z ^ { - 1 } } \boldsymbol { \Sigma } _ { Z Y } \boldsymbol { \Sigma } _ { Y Y ^ { - 1 } } \boldsymbol { \Sigma } _ { Z Y } ^ { \Gamma }$  and  $\boldsymbol { \Sigma } _ { X X ^ { - 1 } } \boldsymbol { \Sigma } _ { X Y } \boldsymbol { \Sigma } _ { Y Y - 1 } \boldsymbol { \Sigma } _ { X Y } ^ { \Gamma }$  with the same eigen-

The canonical correlation patterns Fi X are determined by the covariance matrix of Xand the f X -pattern (14.15). Therefore, i

FEi Z = ΣZZ f Ei Z

 $= \mathcal { L } \Sigma _ { X X } \mathcal { L } ^ T ( \mathcal { L } ^ { - 1 } ) ^ T \vec { f } _ X ^ i$  = LΣXX f Ei X = LFEi X . (14.19)

Thus the canonical correlation patterns are transformed in the same way as the random vector X. We may conclude that the CCA is invariant under coordinate transformations.

14.1.6 CCA after a Transformation to EOF Coordinates. The CCA algebra becomes considerably simpler if the data are transformed into EOF space before the analysis (Barnett and Preisendorfer [21]). Suppose that only the first kX and  $k _ Y$  EOFs are retained, so that

$$\ddot { \mathbf { X } } \approx \sum _ i ^ { k x } \alpha _ i ^ { X + } \bar { \mathbf { e } } _ i ^ { k + } \bar { \mathbf { e } } _ X ^ { k + }$$

YE ≈ PkY αY+ eE i+ (14.20)

where we have used the renormalized versions (13.20, 13.21) of the EOFs and their coefficients CCA is then applied to the random vectors X0 =

that  $\Sigma _ { Y Y } ^ { - 1 } \Sigma _ { X Y } ^ { \Gamma } f _ X ^ i$  is equal to  $\vec { f } _ Y ^ i$  after suitable

 $\alpha _ i ^ { + } = ( \lambda _ i ) ^ { - 1 / 2 } \alpha _ i$  and  $\vec { e } ^ { i + } = ( \lambda _ i ) ^ { 1 / 2 } \vec { e } ^ { i }$ . The  $( \alpha _ 1 ^ { X + } , \dots , \alpha _ { k x } ^ { X + } ) ^ { T }$  and  $\bar { \mathbf { Y } } ' = ( \alpha _ 1 ^ { Y + } , \dots , \alpha _ { k y } ^ { Y + } ) ^ { T }$ .

6 Note that neither the eigenvectors  $\vec { f } _ X ^ i$  and  $\vec { f } _ Y ^ i$  nor the canonical correlation patterns  $\bar { F } _ X ^ i$  and  $\bar { F } _ Y ^ i$  are generally orthogonal. However, the columns of  $\Sigma _ { X X } ^ { 1 / 2 } \mathbf { f } _ X = \sum _ { X X } ^ { - 1 / 2 } \mathcal { F } _ X$  and  $\Sigma _ { Y Y } ^ { 1 / 2 } \mathbf { f } _ Y = \Sigma _ { Y Y } ^ { - 1 / 2 } \mathcal { F } _ Y$  are orthonormal.

Discarding the high-index EOFs can reduce the amount of noise in the problem by eliminating poorly organized, small-scale features of the fields involved.

Another advantage is that the algebra of the problem is simplified since  $\boldsymbol { \Sigma } _ { X ^ { \prime } X ^ { \prime } }$  and  $\boldsymbol { \Sigma } _ { Y ^ { \prime } Y ^ { \prime } }$  are both identity matrices. Thus, according to equations (14.10, 14.11),  $\vec { f } _ { X } ^ { i }$  and  $\vec { f } _ { Y } ^ { i }$  are eigenvectors of  $\boldsymbol { \Sigma } _ { X ^ { \prime } Y ^ { \prime } } \boldsymbol { \Sigma } _ { X ^ { \prime } Y ^ { \prime } }$  and  $\boldsymbol { \Sigma } _ { X ^ { \prime } Y ^ { \prime } } \boldsymbol { \Sigma } _ { X ^ { \prime } Y ^ { \prime } }$  respectively. Since

these are non-negative definite symmetric matrices, the eigenvectors are orthogonal. Moreover, the canonical correlation patterns  $\bar { F } _ { X ' } ^ i = \vec { f } _ { X ' }$  and Fi Y 0 = f Y 0 . i

A minor disadvantage is that the patterns are given in the coordinates of the re-normalized EOF space (14.20). To express the pattern in the original coordinate space it is necessary to reverse transformation (14.20) with (14.18) and (14.19):

$$\vec { f } _ X ^ l = \sum _ { j = 1 } ^ { k x } ( \lambda _ j ^ { X } ) ^ { 1 / 2 } ( \widehat { f } _ X ^ { i l } ) _ j \vec { e } _ X ^ { j }$$

$$\tilde { f } _ Y ^ l = \sum _ { j = 1 } ^ { k _ j } ( \lambda _ j ^ { y } ) ^ { 1 / 2 } ( \tilde { f } _ Y ^ { i } ) _ j \bar { e } _ Y ^ { j }$$

FEi X = PkX j=1(λX j )−1/2( f Ei X0)j eE j X

$$\vec { F } _ { V } ^ i = \sum _ { j = 1 } ^ { k _ j } ( \lambda _ j ^ { Y } ) ^ { - 1 / 2 } ( \bar { f } _ { Y } ^ { i j } ) _ { j } \tilde { e } _ { Y } ^ { j }$$

 $( 1 4 . 2 1 ) \quad \alpha _ 1 ^ X \vec { p } _ X ^ 1$  and  $\bar { \mathbf { Y } } - \alpha _ 1 ^ T \vec { p } _ Y ^ 1$ , and so on.

where  $( \cdot ) _ j$  denotes the  $j$  th element of the vector contained within the brackets. The canonical correlation patterns are no longer orthogonal after this backtransformation, and vectors  $\vec { f } ^ i$  and  $\bar { F } ^ i$  are no longer identical.7

14.1.7 Maximizing Covariance—the ‘SVD Approach.’ Another way to identify pairs of coupled patterns  $\vec { p } _ { X } ^ { i }$  and  $\vec { p } _ { V } ^ { i }$  in random fields  $\bar { \mathbf { X } }$  and Yis to search for orthonormal sets of vectors such that the covariance between the expansion

coefficients  $\alpha _ i ^ X = \langle \bar { \mathbf { X } } , \bar { \mathbf { p } } _ X ^ i \rangle$  and  $\alpha _ i ^ Y = \langle \bar { \mathbf { Y } } , \vec { \mathbf { p } } _ { \bar { \mathbf { p } } } ^ i \rangle$ ,  $\operatorname { C o v } ( \alpha _ i ^ X , \alpha _ i ^ Y ) = ( \vec { p } _ X ^ i ) ^ T \Sigma _ { X Y } \vec { p } _ Y ^ i , \quad ( 1 4 . 2 2 )$ 

is maximized. Note that we expl icitly require E E orthonormal vectors so that Xand Ycan be expanded as  $\bar { \mathbf { X } } = \sum \alpha _ i ^ X \vec { p } _ { i V } ^ i$  and  $\bar { \mathbf { Y } } = \sum \alpha _ i ^ Y \vec { p } _ { i } ^ i$ . The solution of (14.22) is obtained as in [14.1.1] by using Lagrange multipliers to enforce the constraints  $( \vec { p } _ { X } ^ i ) ^ T \bar { p } _ X ^ i = 1$  and  $( \vec { p } _ Y ^ i ) ^ T \vec { p } _ Y ^ i = 1$ . The result is a system of equations,

$$\mathbf { \Sigma } _ { X Y } \vec { p } _ { Y } ^ i = s _ { X } \vec { p } _ { X } ^ i$$

(14.23)

ΣT XY pE i X = sY pE i Y ,

that can be solved by a singular value decomposition (Appendix B). The same solution is obtained 7Note the similarity between this discussion and that in

by substituting the two equations into each other to obtain

$$\mathbf { \Sigma } _ { X Y } \mathbf { \Sigma } _ { X Y } ^ T \ddot { \mathbf { p } } _ X ^ l = \lambda _ i \ddot { \mathbf { p } } ^ l _ X ^ l$$

ΣT XY ΣXY pE i Y = λi pE i Y ,

where λi = sX sY . These equations share the same eigenvalues  $\lambda _ i > 0$ , and their normalized eigenvectors are related by

pE i Y = kΣT XY p pE i X k

pE i X = Σ kΣT XY p pE i Y k .

It is easily shown that  $\operatorname { C o v } ( \alpha _ i ^ X , \alpha _ i ^ { Y } ) = \lambda _ i ^ { 1 / 2 }$ . Thus the pair of patterns associated with the largest eigenvalue maximizes the covariance. The pair of patterns associated with the second largest eigenvalue and orthogonal to the first pair maximize the covariability that remains in X−

This method is often called ‘SVD’ analysis. This wording is misleading because it mixes the definition of a statistical parameter with the algorithm used to calculate the parameter. These patterns can be calculated by SVD but there are other ways, such as conventional eigen-analysis, to get the same information. Patterns  $\vec { p } _ { X } ^ { i }$  and pE i Y are often called left and right singular vectors. The nomenclature is again misleading because the relevant property of these vectors is that they maximize covariance. We therefore call this method Maximum Covariance Analysis (MCA) and call the vectors Maximum Covariance Patterns.

Two properties of MCA are worth mentioning.

• MCA is invariant under coordinate transformation only if the transformation is orthogonal. The eigenvalues, and thus the degree of covariability, change when the transformation is non-orthonormal.  
• MCA coefficients  $\alpha _ i ^ X$  and  $\alpha _ j ^ X , i \neq j$ , are generally correlated. They are uncorrelated when  $\boldsymbol { \Sigma } _ { X X } = \sigma _ X ^ 2 \mathcal { I }$ . This also applies to Y-coefficients.

See Wallace, Smith, and Bretherton [411] for examples.

$$\vec { \mathbf { X } } _ { t } = \vec { \mathbf { Z } } _ { t } \; \; \mathrm { a n d } \; \; \bar { \mathbf { Y } } _ { t } = \vec { \mathbf { Z } } _ { t + \tau }$$

for some positive lag τ . Application of the CCA algorithm, with prior EOF truncation if the dimension of  $\mathbf { Z } _ t$  is large, identifies patterns  $\bar { F } _ 0 ^ i =$   $\vec { F } _ { X } ^ i$  and  $\vec { F } _ { \tau } ^ { i } = \vec { F } _ { Y } ^ { i }$  that tend to appear together, that is, patterns with a fixed time lag in the same variable. Thus the presence of  $\bar { F } _ 0 ^ i$  at a given time indicates that it is likely that pattern  $\bar { F } _ { t } ^ { i }$  will emerge τ time units later. Because of the properties of CCA, patterns  $\bar { F } _ 0 ^ { i }$  and  $\bar { F } _ r ^ { i }$  depict the present and future parts of Zt that are most strongly related. In other words, they are the best linearly auto-predictable components in  $\bar { \mathbf { Z } } _ t$ .  $^ { 8 }$  An example is given in [14.3.7].

## 14.2 Estimating Canonical

## Correlation Patterns

14.2.1 Estimation. Estimates of canonical correlation patterns and coefficients are obtained in the obvious way by replacing ΣXX , ΣYY , and ΣXY with corresponding estimates. We recommend that the problem be kept small by approximating the data with truncated EOF expansions (see [14.1.5] and also Bretherton et al. [64]). This has the added benefit of eliminating small-scale spatial noise.

14.2.2 Making Inferences. As noted previously, very little is known about the sampling variability of the eigenvectors or canonical correlation patterns. However, there are some useful asymptotic results for making inferences about the canonical correlations themselves.

Bartlett [32] proposed a test of the null hypothesis H0:  $\rho _ { l + 1 } = \cdots$   $= \rho _ m = 0$  that the last m − l canonical correlations are zero when it is known that the first l are nonzero. Here  $m = \min ( m _ X , m _ Y )$ . Bartlett’s test can be used when the canonical correlations have been estimated from a sample {(xE1, yE1), . . . , (xEn, yEn)} of independent realizations of random vectors X and Ythat are jointly multivariate normal. The test statistic (Bartlett [32])

performed at the  $( 1 - \tilde { p } ) \times 1 0 0 \%$  significance level by comparing χ2 (14.25) against the p˜- quantile of the approximating  $\chi ^ 2$  distribution (see Appendix E).

Glynn and Muirhead [142] give a bias correction for ρbi and also give an expression for the asymptotic variance of the corrected estimator that is useful for constructing confidence intervals. Using the Fisher z-transform (recall [8.2.3]), Glynn and Muirhead show that if

 $\theta _ l - \frac { 1 } { 2 } \ln \left ( \frac { 1 + \rho _ l } { 1 - \rho _ l } \right ) \text { a n d } z _ l = \frac { 1 } { 2 } \ln \left ( \frac { 1 + \beta _ l } { 1 - \beta _ l } \right ) ,$  then the bias of  $\widehat { \theta } _ i = z _ i - \frac { 1 } { 2 n \rho _ i } \left ( m _ X + m _ Y - 2 + \hat { \rho } _ i ^ 2 \right )$  + 2(1 − ρb2 i ) j=1; Xm ρb2 i − ρb2 ρb2 j j ´

is approximately  $\mathcal { O } ( n ^ { - 2 } )$  and  $\text { V a r } ( \widehat { \theta } _ i ) = \frac { 1 } { n } + \mathcal { O } ( n ^ { - 2 } ) .$ 

$$\chi ^ 2 = - ( n - 1 - l - \frac { 1 } { 2 } ( m _ X + m _ Y + 1 ) )$$

Thus the bounds for an approximate  $\tilde { p } \times 1 0 0 \%$  confidence interval for  $\rho _ i$  are given by

 $\operatorname { t a n h } ( \widehat { \theta } _ i \pm z _ { ( 1 + \bar { p } ) / 2 } / \sqrt { n } ) , \quad ( 1 4 . 2 6 )$  where  $z _ { ( 1 + \tilde { p } ) / 2 }$  is the  $( 1 + \tilde { p } ) / 2$ -quantile of the standard normal distribution (Appendix D). Muirhead and Waternaux [282] show that asymptotic statistics like equations (14.25, 14.26) are not particularly robust against departures from the multivariate normal assumption. Use of the bootstrap (see Section 5.5) is probably the best practical alternative when this is a concern.

One question rarely mentioned in the context of CCA is the size of sample needed to make good estimates and inferences. Thorndike [365, pp. 183–184] suggests that  $n > - 1 0 ( m _ { X } +$  mY ) + 50 is a reasonable rule of thumb, and argues that  $n > \quad ( m _ X + m _ Y ) ^ 2 + 5 0$  may be needed for some purposes. Our experience, however, is that much smaller samples can provide meaningful information about the first few patterns and correlations. However, be aware that the asymptotic results discussed above are not likely to hold under these circumstances. The Monte Carlo experiments discussed in the next subsection give some further insight into what can be accomplished with small samples.

$$+ \sum _ { i = 1 } ^ l \hat { \rho } _ i ^ { - 2 } \ln \left ( \prod _ { i = 1 } ^ m ( 1 - \widehat { \rho } _ i ^ 2 ) \right ) . \quad ( 1 4 . 2 5 )$$

where  $\widehat { \rho } _ i = \sqrt { \lambda } _ i$ , is approximately distributed as  $\boldsymbol { \chi } ^ 2 ( ( m _ X - l ) ( m _ Y - l ) )$  under H0. The test is

8It seems that the idea was first suggested by Hasselmann in an unpublished paper in 1983 but it was not pursued until 1996 [103]

| mode |          |      | k = 20 |      |      |     | n = 250 |      |      |
|------|----------|------|--------|------|------|-----|---------|------|------|
| i    | ρ xy n = | 50   | 100    | 500  | 1000 | k = | 10      | 30   | 50   |
| 1    | 0.69     | 0.96 | 0.83   | 0.70 | 0.69 |     | 0.68    | 0.71 | 0.74 |
| 2    | 0.60     | 0.92 | 0.76   | 0.59 | 0.58 |     | 0.58    | 0.61 | 0.65 |
| 3    | 0.37     | 0.79 | 0.51   | 0.33 | 0.31 |     | 0.30    | 0.36 | 0.43 |
| 4    | 0.11     | 0.54 | 0.28   | 0.10 | 0.09 |     | 0.06    | 0.16 | 0.27 |
| 5    | 0.07     | 0.46 | 0.23   | 0.08 | 0.06 |     | 0.03    | 0.13 | 0.25 |

Table 14.1: The means of 100 canonical correlation estimates computed from simulated samples of n pairs of 251-dimensional random fields (see text). For brevity, only five of the 10 canonical correlations are listed. The true correlations ρi xy are given in the second column; the results obtained for variable time series lengths n, with an EOF truncation of k = 20, are given in columns three to six. The effect of including different numbers of EOFs k, using a fixed time series length of n = 250, is listed in columns seven to nine. From Borgert [55].

14.2.3 Monte Carlo Experiments. Borgert Covariance Analysis were more robust than the

[55] conducted a Monte Carlo study of the performance of CCA on EOF truncated [14.1.6] data. He simulated a pair of 251-point random fields Xand Ythat consisted of a random linear combination of 10 pairs of patterns. Each pair of patterns was multiplied by a pair of random coefficients that were independent of all other pairs of coefficients. Thus the random coefficients are the true canonical variables. Each pair of random coefficients was generated from a different bivariate auto-regressive process. In this way the cross-correlations between the pairs of canonical variates, the true canonical correlations, were known. Thus Borgert was able to simulate a pair of random fields with known canonical correlations and patterns.

Borgert used this tool to generate 100 independent samples for a number of combinations of sample size n and EOF truncation point k =  $k _ X = k _ Y$ . A canonical correlation analysis was performed on each sample, and statistics assessing the average quality of the CCA were gathered for each combination of n and k. He found that the CCA was really able to identify the correct pairs of patterns: the estimated patterns were close to the prescribed patterns. However, as exemplified in Table 14.1, there were considerable biases in the estimated correlations if too many EOFs were retained or if the time series were too short.

Bretherton et al. [64] reviewed a number of techniques for diagnosing coupled patterns and intercomparing them in a series of small Monte Carlo experiments. They found that CCA with a priori EOF truncation and Maximum

other techniques considered.

14.2.4 Irregularly Distributed Gaps in the Data. One way to cope with missing data is to fill the gaps by spatial or temporal interpolation. However, this is unsatisfactory if more than just a small amount of data is missing because we end up trying to diagnose connections between real data on the one hand and imputed data with much lower information content on the other. A better procedure is to use only the data that are actually available. This can be achieved by the procedure already outlined in [13.2.7]. The various matrices, such as  $\Sigma _ { X X }$ , are estimated by forming sums over only the available pairs of observations (13.31):

$$\widehat { \sigma } _ { i j } = \frac { 1 } { | K _ i \cap K _ j | } \sum _ { k \in K ( i ) k } ( \mathbf { x } _ { k l } - \widehat { \mu } _ i ) ( \mathbf { x } _ { k l } - \widehat { \mu } _ i ) ( \mathbf { x } _ { k j } - \widehat { \mu } _ { j } ) ^ n$$

where  $K _ { i } = \{ k :$  component  $i$  of  $\vec { \bf x } _ { k }$  is not missing), the notation |·| indicates the number of elements in a set, and  $\widehat { \mu } _ i = \frac { 1 } { | K _ i | } \sum _ { k \in K _ i } \mathbf { x } _ { k i }$  As with EOFs, the calculation of the time coefficients can no longer be done by means of the dot products (14.12) and (14.13). Instead coefficients are determined by least squares, as in equation (13.32).

## 14.3 Examples

14.3.0 Overview. We will present three examples in this section. The joint variability of a pair of large-scale fields is examined for evidence of a cause-and-effect relationship between the occurrence of large-scale sea-level air pressure and sea-surface temperatures anomalies in the North

Atlantic [14.3.1,2]. In the second example, one of the vector times series is again North Atlantic sealevel pressure but the second ‘partner’ in the CCA is a regional scale variable, namely, precipitation on the Iberian Peninsula [14.3.3,4]. This example is used to demonstrate statistical downscaling of GCM output. The last example [14.3.5] illustrates the Principal Prediction Patterns introduced in [14.1.7].

The literature also contains many other examples of applications of CCA. Bretherton et al. [64] cite several studies, including classic papers by Barnett and Preisendorfer [21], Nicholls [293] and Barnston and colleagues [26, 28, 30, 346].

14.3.1 North Atlantic SLP and SST: Data and Results. CCA is used to analyse the relationship between X= monthly mean sea-level pressure (SLP) and Y= sea-surface temperature (SST) over the North Atlantic in northern winter (DJF) (see Zorita et al. [438] for details). The data are time series of monthly means of SLP and SST on a grid over the North Atlantic north of about 20◦ N, for DJF of 1950 to 1986. Anomalies were obtained at each grid point by subtracting the long-term monthly mean from the original values.

The coefficients of the first five EOFs of both fields were retained for the subsequent CCA. They represent 87% and 62% of the total variance or SLP and SST respectively. To check the sensitivity of the results to EOF truncation, the same calculations were performed using five SLP EOFs and either 10 or 15 SST EOFs (77% and 84%, respectively) and essentially the same results were obtained.

The CCA yields two pairs of patterns that describe the coherent variations of the SST and SLP fields. The two patterns are dominant in describing SLP and SST variance.

The first pair of patterns,  $\bar { F } _ { S L P } ^ 1$  and  $\bar { F } _ { S S T } ^ 1$  which corresponds to a canonical correlation of 0.56, represents 21% of the variance of monthly mean SLP and 19% of the variance of monthly mean SST (Figure 1.13).9 The two patterns are consistent with the hypothesis first suggested by Bjerknes that atmospheric anomalies cause SST anomalies. The main features of the SLP pattern are a decrease of the westerly wind at about 50◦ N, and an anomalous cyclonic circulation centred at 40◦ W and 30◦ N.10 North of the cyclone, the

Figure 14.3: The second pair of canonical patterns for monthly mean SLP and SST over the North Atlantic in DJF. The dark shading on each pattern identifies the main positive feature of the opposing pattern.

Top: SLP, contour interval: 1 hPa,

Bottom: SST, contour interval: 0.1 K.

From Zorita et al. [438].

ocean surface is warmer than normal when the westerly wind is reduced. West of the cyclone, just downstream from the cold American continent, the ocean is substantially cooled. The SST anomalies off the African coast are a local response to anomalous winds; coastal upwelling is reduced when there are weaker than normal northerly winds. In contrast, when the circulation produces enhanced westerlies and anomalous anticyclonic flow in the southern part of the area, opposite SST anomalies are expected. The canonical correlation coefficient time series also support the Bjerknes hypothesis: the one month lag correlation is 0.65 when SLP leads SST but it is only 0.09 if SLP lags.

The coefficients of the second pair of patterns,  $\bar { F } _ { S L P } ^ 2$  and  $F _ { S S T } ^ 2$  have correlation  $0 . 4 7$  (Figure 14.3). The SLP pattern represents 31% of the total variance and is similar to the first SLP EOF (Figure 13.8), which is related to the North Atlantic Oscillation (see also [13.5.5] and

9We have dropped the ‘b· ’ notation for now, but be aware that the patterns are parameter estimates. The same applies to canonical coordinate time series when they are discussed.

10We use the geostrophic wind relationship for the derivation of approximate wind anomalies from pressure anomalies.

Figure 14.4: First pair of canonical correlation patterns of the North Atlantic winter mean sealevel pressure Yand a vector Xof seasonal means of precipitation at a number of Iberian locations [403].

Figure 13.6). The structure of this pair of patterns is also consistent with the Bjerknes hypothesis. The one month lag correlation is 0.48 when SLP leads and 0.03 when SLP lags.

14.3.2 North Atlantic SLP and SST: Discussion. We described conventional and rotated EOF analysis of the same data in [13.5.6,7]. The CCA of SLP and SST suggests why rotation had a marked effect on the SST EOFs but not on the SLP EOFs. The coherent variations in the atmosphere (SLP) are caused by large-scale internal atmospheric processes so that the EOFs have a simple largescale structure. In case of the ocean (SST), however, the coherent variations (EOFs) are the oceanic response to the large-scale atmospheric variations. This response really does not have simple structure (recall our description in [14.3.3] of the ocean’s response to NAO variations).

14.3.3 North Atlantic SLP and Iberian

from a number of rain gauges on the Iberian Peninsula is related to the air-pressure field over the North Atlantic (see [403] for details). CCA was used to obtain a pair of canonical correlation pattern estimates  $\bar { F } _ { S L P } ^ { 1 }$  and  $\bar { F } _ { p r e } ^ { 1 }$  (Figure 14.4), and corresponding time series  $\beta _ 1 ^ { S L P } ( t )$  and  $\beta _ 1 ^ { p r e } ( t )$  of canonical variate estimates. These strongly correlated modes of variation (the estimated canonical correlation is 0.75) represent about 65% and 40% of the total variability of seasonal mean SLP and Iberian Peninsula precipitation respectively. The two patterns represent a simple physical mechanism: when F1 SLP has a strong positive coefficient, enhanced cyclonic circulation advects more maritime air onto the Iberian Peninsula so that precipitation in the mountainous E northwest region  $( \vec { F } _ { p r e } ^ { 1 } )$  is increased.

Since the canonical correlation is large, the results of the CCA can be used to forecast or specify winter mean precipitation on the Iberian peninsula from North Atlantic SLP. The first step is to connect  $\beta _ 1 ^ { p r e } ( t )$  and  $\beta _ 1 ^ { S L P } ( t )$  with a simple linear model  $\beta _ 1 ^ { p r e } ( t ) = a \beta _ 1 ^ { S L P } ( t ) + \epsilon$ . Since  $\beta _ 1 ^ { p r e } ( t )$  and  $\beta _ 1 ^ { S L P } ( t )$  are normalized to unit variance, the least squares estimate of coefficient a is the canonical correlation  $\rho _ 1$ . Given a realization of  $\beta _ { 1 } ^ { S L P } ( t )$  , the canonical variate for precipitation can be forecast as  $\widehat { \beta } _ { 1 } ^ { p r e } ( t ) = \rho _ 1 \beta _ 1 ^ { S L P } ( t )$  , and thus the precipitation field is forecast as

$$\widehat { \mathbf { R } } = \widehat { \beta } _ 1 ^ { p r e } ( t ) \vec { F } _ { p r e } ^ { 1 1 } = \rho _ 1 \beta _ 1 ^ { S L P } ( t ) \vec { F } _ { p r e } . \quad ( 1 4 . 2 7 )$$

Similarly, if several useful canonical correlation patterns had been found, Iberian winter mean precipitation could be forecast or specified as

bRE = X k ρiβSLP i (t)FEi pre.

The analysis described above was performed with the 1950–80 segment of a data set that extends back to 1901. Since the 1901–49 segment is independent of that used to ‘train’ the model (14.27), it can be used to validate the model. Figure 14.5 shows both the specified and observed winter mean rainfall averaged over all Iberian stations for this period. The overall upward trend and the low-frequency variations in observed precipitation are well reproduced by the indirect method indicating the usefulness of the technique

Rainfall: Analysis and Historic Reconstruction. (14.27) as well as the reality of both the trend and In this example, winter (DJF) mean precipitation the variations in the Iberian winter precipitation.

Figure 14.5: Five-year running mean of winter mean rainfall averaged across Iberian rain gauges. The solid curve is obtained from station data, and the dotted curve is imputed from North Atlantic SLP variations [403].

14.3.4 North Atlantic SLP and Iberian Rainfall: Downscaling of GCM output. The regression approach described above has an interesting application in climate change studies. GCMs are widely used to assess the impact that increasing concentrations of greenhouse gases might have on the climate system. But, because of their resolution, GCMs do not represent the details of regional climate change well. The minimum scale that a GCM is able to resolve is the distance between two neighbouring grid points whereas the skilful scale is generally accepted to be four or more grid lengths. The minimum scale in most climate models in the mid 1990s is of the order of 250–500 km so that the skilful scale is at least 1000–2000 km.

Thus the scales at which GCMs produce useful information does not match the scale at which many users, such as hydrologists, require information. Statistical downscaling [403] is a possible solution to this dilemma. The idea is to build a statistical model from historical observations that relates large-scale information that can be well simulated by GCMs to the desired regional scale information that can not be simulated. These models are then applied to the large-scale model output.

The following steps must be taken.

1 Identify a regional climate variable Rof interest.

## 2 Find a climate variable Lthat

Figure 14.6: Downscaled and grid point response of Iberian precipitation in a ‘2×CO2 experiment’ [403].

statistical relationship between Rand Lof the form  $\vec { \mathbf { R } } = \mathcal { G } ( \vec { \mathbf { L } } , \vec { \mathbf { \alpha } } ) + \epsilon$  - - - (14.28) in which  $\mathcal { G } ( \bar { \mathbf { L } } , \vec { \alpha } )$  represents a substantial fraction of the total variance of R. Vector αE contains parameters that can be used to adjust the fit of (14.28).  
• is reliably simulated in a climate model. 3 Use historical realizations (Ert,lt) of (R,L) to estimate αE 4 Validate the fitted model on independent historical data or by cross-validation (see [18.5.2]). 5 Apply the validated model to GCM simulated realizations of L.

This is exactly the process that was followed in the previous subsection. A model (14.27) was constructed that related Iberian rainfall Rto North Atlantic SLP Lthrough a simple linear functional. The adjustable parameters  $\vec { \alpha }$  consisted

Figure 14.7: Principal Prediction Patterns F1 0 (top) and  $\bar { F } _ { \Delta } ^ 1$  with  $\Delta = 3$  days (bottom) for the North Atlantic / European Sector daily winter SLP. From Dorn and von Storch [103].

F1 SLP and the canonical correlation ρ1. These parameters were estimated from 1950 to 1980 data. Observations before 1950 have been used to validate the model.

Downscaling model (14.27) was applied to the output of a ‘2×CO2’ experiment performed with a GCM. Figure 14.6 compares the ‘downscaled response to doubled CO2 with the model’s grid point response. The latter suggests that there will be a marked decrease in precipitation over most of the Peninsula whereas the downscaled response is weakly positive. The downscaled response is physically more reasonable than the direct response of the model.

14.3.5 Principal Prediction Pattern of North Atlantic / European SLP. Dorn and von Storch [103] used the Principal Prediction Pattern (PPP) analysis technique to study the synoptic predictability of sea-level pressure (SLP) over the eastern North Atlantic and Western Europe. This particular field was used because a rich data set, consisting of daily analysis since approximately 1900, was available for determining the skill of the PPP model.

The PPP analysis was performed with daily winter SLP maps for 1958–88. The dimensionality of the problem was reduced by projecting the maps

onto the first eight EOFs of daily winter SLP. Analyses were performed for lags  $\tau = 1 , \ldots , 5$  days, but we discuss only the  $\tau = 3$  days results below.

The first pair of PPPs is shown in Figure 14.7. The patterns are normalized such that the variance of the coefficient of  $\bar { F } _ 0 ^ 1$  is 1, and that of the coefficient of  $F _ 3 ^ 1$  is  $1 / \sqrt { \rho _ 1 }$ . With this normalization, the coefficient for the regression of the  $\vec { F } _ 0 ^ 1$ -coefficient on the  $\bar { F } _ 3 ^ 1$  -coefficient is the identity. Also, the patterns are scaled so that if the initial state is a multiple of  $\bar { F } _ 0 ^ 1$ , then the best predictor is the same multiple of  $\bar { F } _ 3 ^ 1$ . Patterns  $\vec { F } _ { 0 } ^ { 1 }$  and  $\textit { F } _ { 3 } ^ { 1 }$  are rather similar indicating that the analysis has selected the regional SLP mode that is most persistent on synoptic time scales. The reduction of the magnitude by about 1/3 indicates that this persistence goes with some damping. Thus, the forecast incorporated in this pair of patterns implies constancy in the pattern, but a reduction of the intensity, i.e., ‘damped persistence’.

This statement also holds for the other patterns and is further supported by comparing the forecast skill, as given by the anomaly correlation coefficient11 between the true SLP field and the field predicted by either PPP or persistence (Figure 14.8). The skill of the two forecast schemes is practically identical and exhibits the characteristic decay with increasing lag. Thus, the PPP forecast is no more skilful than the simpler ‘competitor’ persistence.

However, the PPP forecast scheme should not be dismissed out of hand. By conditioning on the proportion of spatial variance represented by F1 0 , the PPP forecast was found to be more skilful when the proportion is large (Figure 14.8, bottom). Thus the PPP scheme also gives a forecast of forecast skill.

The utility of the PPP technique needs further exploration and the user is advised to examine all results obtained with this technique critically. In particular, surprisingly good results may be generated by using short time series or by failing to adequately reduce the degrees of freedom of the problem.

## 14.4 Redundancy Analysis

14.4.1 Introduction. So far, we have identified pairs of patterns by maximizing the correlation

11This measure of skill is explained in detail in [18.2.9]. Roughly speaking, it is the mean spatial correlation between the forecast and the verifying field.

0.

elation Skillscon ion Skills I

Figure 14.8: Anomaly correlation coefficient of the PPP forecast (diamonds) and of persistence (triangles).The vertical bars indicate ±σ bands, as estimated from all forecast prepared for the winter days from 1900 until 1990. For better readability, the numbers for the two forecast schemes, persistence and PPP, are shifted horizontally.

Top: For lags  $\tau = 1 , \dots , 5$  days.

Bottom: For lag τ = 3 days. The anomaly correlation coefficients were classified according to the proportion of variance of the initial SLP field described by the PPP (bottom). Class 1 contains cases with proportions in the range [0.0, 0.4], class 2 contains cases with proportions in (0.4, 0.5], and so on up to class 7, which contains cases with proportions in (0.9, 1].

between the corresponding pattern coefficients. We then demonstrated how regression techniques can be used to specify or forecast the value of the pattern coefficients of one of the fields from those of the other field. This regression problem is generically non-symmetric because the objective is to maximize the variance of the predictand that can be represented. Properties of the predictor patterns, such as the amount of variance they represent, are irrelevant to the regression problem. Hence, there is a mismatch between CCA, which treats variables equally, and regression analysis, which focuses primarily on the predictand.

are strongly linked through a regression model. Patterns are selected by maximizing predictand variance. This technique was developed in the late 1970s but apparently has not been introduced in climate research literature.

Here we present the redundancy analysis as suggested by Tyler [376]. Note that very little experience has been collected with this technique in the field of climate research. Therefore, the technique should be applied with great care, and results should be appraised critically.

14.4.2 Redundancy Index. Let us consider a pair of random vectors (X, Y) with dimensions mX and  $m _ { Y }$ . Let us assume further that there is a linear operator represented by a  $m \, X \times k$  matrix  $\mathcal { Q } _ { k } .$  How much variance in Ycan be accounted for by a regression of  $\mathcal { Q } _ { k } ^ { T } \bar { \mathbf { X } }$  on  $\bar { \mathbf { Y } } ^ { 1 2 }$  We assume, without loss of generality, that the expected value of both Xand Yis zero.

by

The regression model that relates QT k Xis given

 $\vec { \mathbf { Y } } = \mathcal { R } ( Q _ k ^ T \bar { \mathbf { X } } ) + \vec { \epsilon } , \quad ( 1 4 . 2 9 )$  where  $\mathcal { R }$  is an  $m _ { Y } \times k$  matrix of regression coefficients. The variance represented by (QT k X) is maximized when

 $\mathcal { R } = \Sigma _ { Y , Q X } \left ( \Sigma _ { Q X , Q X } \right ) ^ { - 1 } , \quad ( 1 4 . 3 0 )$  where

$$\Sigma _ { Y , Q X } = \text { C o v } ( \bar { \mathbf { Y } } , \mathcal { Q } _ k ^ T \bar { \mathbf { X } } ) = \Sigma _ { Y X } \mathcal { Q } _ k$$

ΣQXQX = QT k ΣXXQk .

(14.32)

Tyler [376] called the proportion of variance represented by the regression (14.29) the redundancy index and labelled it

 $R ^ 2 ( \vec { \mathbf { Y } } : \mathcal { Q } _ k ^ T \bar { \mathbf { X } } ) =$  (14.33) tr¡ Cov(YE , YE ) − Cov(YE − bYE , YE − bYE ) ¢ tr¡ Cov(YE , YE ) ¢

where  $\widehat { \mathbf { Y } } = \mathcal { R } ( \mathcal { Q } _ k ^ T \vec { \mathbf { X } } )$  is the estimated value of

Y. The motivation of this wording is that it is a measure of how redundant the information in Yis if one already has the information provided by X.

12 The number of columns (patterns) in  $\mathcal { Q } _ k$  is smaller than the dimension of Xin most practical situations, so that k < mX E E or even  $k \ll m _ { X } .$  Thus, the operation  $\bar { \mathbf { X } } \to \mathcal { Q } _ { k } ^ { 1 } \bar { \mathbf { X } }$  represents a reduction of the phase space of XE , as in all the other cases we have discussed in this and the previous chapter.

## The numerator is the trace (sum of main provided that ‘column spaces’13 of Qk , Qk+1, and diagonal elements) of the matrix

$$\Sigma _ { Y Y } - ( \Sigma _ { Y Y } + \Sigma _ { \hat { Y } Y } - 2 \Sigma _ { Y Y } )
= - \mathcal { R } \Sigma _ { Q X , Q X } \mathcal { R } ^ T + 2 \Sigma _ { Y , Q X } \mathcal { R } ^ T .$$

Using (14.31)–(14.33), and simplifying, we find

that R2(YE : QT k XE ) = (14.34) tr¡ ΣYXQk ¡ QT k ΣXXQk ¢−1 QT k ΣXY ¢ tr¡ ΣYY ¢

14.4.3 Invariance of the Redundancy Index to Linear Transformations. The redundancy index has a number of interesting properties. One of these is its invariance to orthonormal transformations of Y: if A is orthonormal, then

$$R ^ 2 ( \mathcal { A } \bar { \mathbf { Y } } : \mathcal { Q } _ k ^ T \bar { \mathbf { X } } ) = R ^ 2 ( \vec { \mathbf { Y } } : \mathcal { Q } _ k ^ T \bar { \mathbf { X } } ) .$$

The significance of this property comes from the fact that we may identify any orthonormal transformation with a linear transformation that conserves variance. Relationship (14.35) does not hold for general non-singular matrices, in particular not for transformations that change the variance since the proportion of captured variance changes when the variance of Yis changed.

On the other hand, any square non-singular matrix QmX used to transform the specifying variable Xhas also no effect on the redundancy index. In that case,  $( \mathcal { Q } _ { m _ X } ) ^ { - 1 }$  exists and numerator of (14.34), so that

(14.36)

 $\mathcal { Q } _ { m _ { X } }$  are nested and  $\mathcal { Q } _ { m _ { X } }$  is invertible. If, for all k, Qk+1 is constructed by adding a column to Qk , then inequality (14.37) simply reflects the fact that the regression on  $\bar { \mathbf Y }$  has  $k$  predictors in the case of  $\bar { \mathbf { X } } _ { k } ,$  and the same  $k$  predictors plus one more in the case of  $\bar { \mathbf { X } } _ { k + 1 }$ .

For a given transformation Qk , again only the subspace spanned by the columns of Qk matters. That is, for any invertible k × k matrix L, we find

$$R ^ 2 ( \bar { \mathbf { Y } } : \mathcal { L } ^ T ( \mathcal { Q } _ k ^ T \bar { \mathbf { X } } ) ) = R ^ 2 ( \bar { \mathbf { Y } } : \mathcal { Q } _ k ^ T \bar { \mathbf { X } } ) . \quad ( 1 4 . 3 8 )$$

Thus, the redundancy index for two variables is a function of the subspace the variable Xis projected upon, and the way in which Yis scaled.

Since R2 does not depend on the specific coordinates of the variable Xand X0 k , we may assume that the columns of Qk are chosen to be orthogonal with respect to X; that is,

$$( 1 4 . 3 5 ) \quad \bar { q } ^ { k T } \Sigma x x \bar { q } ^ j = 0 \quad ( 1 4 . 3 9 )$$

 $( \mathcal { Q } _ { m _ { X } } ^ { 1 } \Sigma _ { X X } \mathcal { Q } _ { m _ { X } } ) ^ { - 1 } = \mathcal { Q } _ { m _ { X } } ^ { - 1 } \Sigma _ { X X } ^ { - 1 } ( \mathcal { Q } _ { m _ { X } } ^ { T } ) ^ { - 1 }$  in the  $R ^ 2 ( \bar { \mathbf { Y } } : \mathcal { Q } _ { m x } ^ T \bar { \mathbf { X } } ) = R ^ 2 ( \vec { \mathbf { Y } } : \vec { \mathbf { X } } ) .$ 

The implication of (14.36) is that the coordinate system in which the random vector Xis given does not matter, so long as it describes the same linear space. This is a favourable property since the information contained in Xabout Yshould not depend on the specifics of the presentation of X, such as the metric used to measure the components of X, or the order of its components.

However, if the linear transformation Qk maps the  $m _ X$ -dimensional variable  $\bar { \mathbf { X } }$  onto a  $k$ - dimensional variable XE 0 k = QT k XE , the new variable contains less information about Y, so that

## for any k 6= j. Then

$$R ^ 2 ( \vec { \mathbf { Y } } : Q _ k ^ 1 \bar { \mathbf { X } } ) = \sum _ { i = 1 } ^ k R ^ 2 ( \vec { \mathbf { Y } } : \bar { \mathbf { q } } / \bar { \mathbf { X } } ) , \quad ( 1 4 . 4 0 )$$

which may be seen as a special version of (14.37). Note that (14.39) is fulfilled if the vectors  $\vec { q } ^ { j }$  are the EOFs of X.

14.4.4 Redundancy Analysis. The theory behind redundancy analysis, as put forward by Tyler [376], confirms the existence of a nonsingular transformation  $\mathcal { B } = ( \bar { b } ^ 1 | \bar { b } ^ 2 | \cdots | \bar { b } ^ m \bar { x } )$  so that the index of redundancy (i.e., the amount of Y-variance explained through the regression of BT k Xon Y) is maximized for any k  $1 , \dots , \min ( m _ X , m _ Y )$ . Matrix  $\mathcal { B } _ k$  contains the first k columns of B.

Thus redundancy analysis determines the kdimensional subspace that allows for the most efficient regression on Y. Since we are free to choose the coordinates of this subspace, we may use a linear basis with k orthogonal patterns that satisfies (14.39), so that the redundancy index may be expressed specifically as (14.40).

The following theorem identifies a second set of patterns,  $\mathcal { A } = ( \vec { a } ^ 1 | \vec { a } ^ 2 | \cdots | \vec { a } ^ k )$ , that represent an orthogonal partitioning of the variance of Ythat is accounted for by the regression of Xon Y. More specifically, the regression maps the subspace

$$R ^ { 2 } ( \vec { \mathbf { Y } } : \vec { \mathbf { X } } ' _ { k } ) \leq R ^ { 2 } ( \vec { \mathbf { Y } } : \bar { \mathbf { X } } ' _ { k + 1 } )
\leq R ^ 2 ( \vec { \mathbf { X } } : \vec { \mathbf { X } } ' _ { m _ { X } } ) = R ^ 2 ( \vec { \mathbf { X } } : \vec { \mathbf { X } } )$$

13The column space of a matrix Q is the vector space

represented by  $\bar { \mathbf { X } } _ k$  onto the space spanned by the first k columns of A.

The following subsections describe the mathematics required for the determination of matrices A and B. The theorems are taken from Tyler’s paper [376].

14.4.5 The Redundancy Analysis Transforma- for any  $\textit { m } _ { X }$ -dimensional vector  $\vec { q }$  . Moreover, tions. For any random vectors Yof dimension mY and Xof dimension mX , there exists an orthonormal transformation A and a non-singular transformation B such that

among all possible single patterns  $\vec { q }$  , the eigenvector  $\bar { b } ^ { 1 }$  belonging to the largest eigenvalue of the matrix  $\Sigma _ { X , X } ^ { - 1 } \bar { \Sigma } _ { X Y } \Sigma _ { Y X }$  provides the maximum information, in a linear sense, about the variance of Y:

$$R ^ 2 ( \vec { \mathbf { Y } } : \vec { \mathbf { q } } ^ T \vec { \mathbf { X } } ) \leq R ^ 2 ( \vec { \mathbf { Y } } : \vec { \mathbf { b } } ^ { 1 ^ T } \vec { \mathbf { X } } ) \quad ( 1 4 . 4 6 )$$

by equations (14.41) and (14.40), the index of redundancy takes a particularly simple form,

$$\text { C o v } ( \mathcal { B } ^ T \tilde { \mathbf { X } } , \mathcal { B } ^ T \ddot { \mathbf { X } } ) = \mathcal { I }
\text { C o v } ( \mathcal { A } ^ T \ddot { \mathbf { Y } } , \mathcal { B } ^ T \ddot { \mathbf { X } } ) = \mathcal { D }$$

- (14.41)

where D is an mY ×mX matrix with elements dij = 0 for i 6= j and diagonal elements djj = pλj for  $j \leq \min ( m _ X , m _ Y ) .$ 

The proof, which is detailed in Appendix M, revolves around two eigen-equations:

$$\Sigma _ { Y X } \Sigma _ { X X } ^ { - 1 } \Sigma _ { X Y } \ddot { a } ^ { j } = \lambda _ { j } \vec { a } ^ { j }$$

(14.43) for any set of vectors  $\vec { q } ^ { - 1 } , \dots , \vec { q } ^ { k }$ .

$$\Sigma ^ { - 1 } _ { X X } \Sigma _ { X Y } \Sigma _ { Y X } \ddot { b } ^ j = \lambda _ j \ddot { b } ^ j .$$

Both equations have the same positive eigenvalues  $\lambda _ j$ , and the eigenvectors  $\vec { a } ^ j$  and  $\bar { b } ^ j$  belonging to the same nonzero eigenvalue λj are related through

$$\tilde { b } ^ j = \frac { 1 } { \sqrt { \lambda _ j } } \Sigma _ { X _ j } ^ { - 1 } \Sigma _ { X Y } \bar { a } ^ j . \quad ( 1 4 . 4 5 )$$

The matrices A and B, which are composed of eigenvectors  $\vec { a } ^ j$  and  $b ^ j$  , respectively, are the only matrices that satisfy the requirements of the theorem.

From the computational point of view, it is advisable to solve the eigenproblem with the Hermitian matrix (14.43), then use the identity (14.45). Since (14.43) is a Hermitian problem, all eigenvectors aE j are real valued, and since (14.45) involves only real matrices, the “patterns’  $\bar { b } ^ j$  are also real valued.

14.4.6 Theorem: Optimality of the Redundancy Transformation. The significance of the redundancy transformation originates from the following theorem given by Tyler [376]:

The redundancy index  $R ^ 2 ( \bar { \mathbf { Y } } : \mathcal { Q } _ k ^ T \bar { \mathbf { X } } )$  is maximized by setting  $\mathcal { Q } _ k = \mathcal { B } _ k$ , where Bk is the  $m _ x \times k$  matrix that contains the k eigenvectors satisfying (14.42) that correspond to the k largest eigenvalues.

R2(YE : BT k ) = X j=1 k R2(YE : bE jT XE ). (14.47) (14.42) Also, note that inequality (14.46) may be generalized to

j=1 k X R2(YE : qE j T XE ) ≤ X j=1 k R2(YE : bE jT XE ) (14.48)

14.4.7 The Role of Matrix A. Since B = (b1|···|bmX ) is non-singular, random vector X can be expanded in the usual manner as

XE = XmX j=1 (XE TbE j )pE j , (14 .49) where the adjoint patterns  $\mathcal { P } = ( \vec { p } ^ { - 1 } | \cdots | \vec { p } ^ { m x } )$  are given by PT = B−1. When re-expressed in matrix-vector form, equation (14.49) simply reads as

$$\bar { \mathbf { X } } = \mathcal { P } \mathcal { B } ^ T \ddot { \mathbf { X } } .$$

Similarly, since A is orthonormal, the part of Y b that can be represented by XE , that is, YE , can be expanded as

bYE = AATbYE = X ( bYE TaE j )aE j . (14.50)

When we regress YE on XE , we find that YE =  $\Sigma _ { Y X } \Sigma _ { X X } ^ { - 1 } \bar { \mathbf { X } }$ . Thus the expansion coefficients in (14.50), the elements of ATYE , are given by

ATbYE = ATΣYXΣ−1 XXXE .

Now, from equations (14.41) and (14.42) we have that  $\Sigma _ { X X } ^ { - 1 } = B B ^ T$  and  $\mathcal { A } ^ T \Sigma _ { Y X } \mathcal { B } = \mathcal { D }$ . Thus

$$\mathcal { A } ^ T \widehat { \mathbf { Y } } = \mathcal { A } ^ T \mathbf { \Sigma } _ { Y X } \mathcal { B } ^ T \mathbf { X } = \mathcal { D } ^ T \mathbf { X } .$$

Hence the expansion coefficients in (14.50) are 14.4.8 Comparison with CCA. Let us now given by

bYE T aE j = p λj XE TbE j . - - (14.51)

Considering both (14.49) and (14.50), we see that the regression maps variations in the amplitude of  $\bar { \mathbf { X } }$  patterns  $\vec { p } ^ { j }$  onto variations in the amplitude of  $\bar { \mathbf { Y } }$  patterns  $\bar { \mathbf { a } } ^ j$ . On average,  $\bar { \mathbf { Y } } _ j =$   $\sqrt { \lambda _ { j } } \vec { a } ^ { j }$  when  $\bar { \mathbf { X } } _ { j } = \vec { p } ^ { j }$  (cf. (14.49) and (14.51)).

It is easily shown that the patterns themselves are related by14

That is, the X-patterns are transformed into scaled versions of the Ypatterns by the regression operator.

Thus, redundancy analysis offers a number of useful insights. First, it helps us to identify an efficient way of specifying a maximum of variance in one random vector from the information provided by another vector. It also guides us in finding those components of the specifying variable that contain the most information about the variable to be specified. Finally, it offers pairs of patterns that are mapped onto each other. If we observe the pattern  $\vec { p } ^ { j }$  in the specifying field, then the likelihood of observing pattern  $\vec { a } ^ j$  in the field to be specified is increased.

If we consider the full X-space, we find that ΣYˆYˆ = ΣYXΣ−1 XXΣXY . (14.52) When comparing this expression with the eigenproblem (14.43), it becomes obvious that the aEvectors are the EOFs of  $\bar { \mathbf { Y } }$ . Thus thg  $\vec { a } ^ 1$  coefficient accounts for the largest amount of Yvariance (i.e.,  $\lambda _ 1$ ),  $\vec { a } ^ 2$  accounts for the second largest amount of variance λ2, and so on. The total variance of the b regressed vector  $\bar { \mathbf { Y } }$  is  $\sum _ j \lambda _ j$ . Since  $\mathbf { \Sigma } _ { Y \hat { Y } } = \mathbf { \Sigma } _ { \hat { Y } \hat { Y } }$ , we have

consider the special case in which  $\boldsymbol { \Sigma } _ { X X }$  and  $\boldsymbol { \Sigma } _ { Y Y }$  are both identity matrices. Then B and P are also identity matrices, and the regressed patterns aE, the EOFs  $\bar { \mathbf { Y } }$  , are the eigenvectors of  $\boldsymbol { \Sigma } _ { Y X } \boldsymbol { \Sigma } _ { X Y }$ .

That is, Xprovides the most information about the component of  $\bar { \mathbf { Y } }$  that lies in the  $\vec { a } ^ 1$  direction, where  $\vec { a } ^ { 1 }$  is the first eigenvector of  $\boldsymbol { \Sigma } _ { Y X } \boldsymbol { \Sigma } _ { X Y }$ . The best predictor of this component is  $\bar { \mathbf { X } } ^ T \Sigma _ { X Y } \vec { a } ^ 1$ .

When we perform CCA on the same system we must solve the paired eigenvalue problem

$$\mathcal { A D } = \boldsymbol { \Sigma } _ { Y X } \boldsymbol { \Sigma } _ { X X } ^ { - 1 } \mathcal { P } .
\mathbf { \Sigma } _ { X Y } \mathbf { \Sigma } _ { Y X } \vec { J } _ X = \lambda \vec { J } _ X
\Sigma _ { Y X } \Sigma _ { X Y } \vec { f } _ Y = \lambda \vec { f } _ Y .$$

$$R ^ 2 ( \vec { \mathbf { Y } } : \widehat { \mathbf { Y } } ) = R ^ 2 ( \vec { \mathbf { Y } } : \bar { \mathbf { X } } )$$

The first pair of eigenvectors of this system is given by  $\vec { f } _ X = \Sigma _ { X Y } \vec { a }$  1, and  $\vec { f } _ Y = \vec { a } ^ 1$ , indicating that  $\bar { \mathbf { X } } ^ T \Sigma _ { X Y } \vec { a } ^ 1$  is the  $\bar { \mathbf { X } }$ -component most strongly correlated with YE TaE 1.

Thus redundancy analysis and CCA are equivalent in this special case: both identify the same X and Ydirections.

In general, however, the methods are not equivalent. Redundancy analysis finds the best predicted (or specified) components of Yby finding the eigenvectors aE of

$$\boldsymbol { \Sigma } _ { Y X } \boldsymbol { \Sigma } _ { X X } ^ { - 1 } \boldsymbol { \Sigma } _ { X Y }$$

and then finding the patterns  $\vec { p }$  of  $\bar { \mathbf { X } }$ -variations that carry this information. CCA, on the other hand, finds the most strongly correlated components of  $\vec { \mathbf { Y } }$  by finding the eigenvectors  $\Sigma _ { Y Y } ^ { - 1 / 2 } \vec { J } _ Y$  of

$$( \Sigma _ { Y Y } ^ { - 1 / 2 } ) ^ T \Sigma _ { Y X } \Sigma _ { X X } ^ { - 1 } \Sigma _ { X Y } \Sigma _ { Y Y } ^ { - 1 } .$$

That is, CCA does redundancy analysis on YE 0 =  $( \Sigma _ { Y Y } ^ { - 1 / 2 } ) ^ { \Gamma } \bar { \mathbf { Y } }$ , the random vector that is obtained by projecting YE onto its EOFs and scaling each component by its standard deviation. We can therefore anticipate that the two techniques will produce similar results if Yis projected onto a small number of EOFs with similar eigenvalues.

= tr(ΣYˆYˆ) tr(ΣYY ) = tr(ΣYY ) P j λj . (14.53) 14.4.9 Example: Interdecadal Variability of

When we truncate (14.49) to the k components of Xthat carry the most information about Y, we find that

R2(YE : bYE ) = R2(YE : BT k XE ) = tr(ΣYY ) Pk j=1 λj .

Intramonthly Percentiles of Significant ‘Brent’ Wave Height. We now describe an application in which we use redundancy analysis to specify monthly wave height statistics at the Brent oil field, located northeast of Scotland in the North Atlantic at (61◦ N, 1.5◦ E). Wave height (sea state) data are available from visual assessments made on ships of opportunity, at light houses, from ocean weather stations. Also, wave height maps

14The proof is straightforward:

RP = ΣYX Σ−1 XX (BT)−1 = ΣYX Σ−1 XX ΣXXB = wave rider buoys, and shipborne instruments at

$$\Sigma _ { Y X } \mathcal { B } = \mathcal { A } \mathcal { D } .$$

|      | Wave height percentile |      |      |
|------|------------------------|------|------|
|      | 50%                    | 80%  | 90%  |
| 1 aE | −81                    | −107 | −114 |
|      | 32                     | 2    | −25  |

Figure 14.9: First two monthly mean airpressure anomaly distributions pE k identified in a redundancy analysis as being most strongly linked to simultaneous variations of the intramonthly percentiles of significant wave height in the Brent oil field (61◦ N, 1.5◦ E; northeast of Scotland).

have been constructed from wind analyses for the purpose of ship routing (Bouws et al. [57]). These data are sparse and suffer from various inhomogeneities. Also, the records are generally too short to allow an assessment of changes during the past century.

Thus, observational data alone do not contain sufficient information about the interdecadal variability of wave statistics. One solution is a combined statistical/dynamical reconstruction of the past that uses a dynamical wave model. The model is forced with recent wind data that are believed to be fairly reliable and not strongly affected by improving analysis techniques.15 The wave heights derived from the hindcast simulation are treated as observations and are used to build a statistical model linking the wave heights to surface air pressure. Finally, the resulting

Table 14.2: The vectors aE k of anomalous intramonthly percentiles of significant wave height are given as rows in the following table. Units: cm.

statistical model is fed with the observed air pressure from the beginning of the century onward, thereby producing a plausible estimate of wave height statistics for the entire century. The statistical model is presented below.

In this case we bring together ‘apples’ and ‘oranges’, that is, two vector quantities that are not directly linked. One vector time series, Xt , represents the winter (DJF) monthly mean surface air-pressure distributions in the North Atlantic. The other vector time series, Yt , is a threedimensional random vector consisting of the 50th, 80th, and 90th percentiles of the intramonthly distributions of significant wave height16 in the Brent oil field at (61◦ N, 1.5◦ E). Both vector time series are assumed to be centred, so that the air-pressure values and percentiles are deviations from their respective long-term means.

The monthly mean of North Atlantic SLP is indirectly linked to the intramonthly percentiles, since storms affect both the monthly mean airpressure distribution and the distribution of wave heights within a month at a specific location. Of course, the storm activity may also be seen as being conditioned by the monthly mean state.

The daily wave height data are taken from a 40- year ‘hindcast’ simulation (Gunther et al. [153]). ¨ The following analysis assumes that the hindcasts and windfield analyses both represent the real world well enough for statistical relationships between the wave and wind fields on the monthly time scale to be reliably diagnosed.

A redundancy analysis of the two vector time series is performed to detect the dominant coupled anomaly patterns in the mean air pressure and in the intramonthly wave height percentiles. The b b SLP patterns  $\widehat { p } ^ 1$  and  $\widehat { p } ^ 2$  are shown in Figure 14.9 and the corresponding intramonthly percentiles b b  $\widehat { a } ^ 1$  and  $\widehat { a } ^ 2$  are listed in Table 14.2. The time coefficients are normalized to unit variance so that

15Note that the homogeneity of weather maps and their surface winds is difficult to assess. Analysis system improvements can introduce artificial signals, such as increasing frequencies of extreme events, into the hindcast. Improved analyses procedures, be it more or better observations or more intelligently designed dynamical and statistical analysis tools, lead to the emergence of more details in weather maps and, therefore, larger extremes.

16Significant wave height is a physical parameter that describes the wave field on the sea surface. The word ‘significant’ does not imply a significance test in this context. See [3.2.4].

mode hindcas

Figure 14.10: Reconstructed (dashed line) and hindcasted (continuous line; 1955–94) anomalies of the 90th percentile of significant wave height at in the Brent oil field. Units: m.

the three components of  $\widehat { a } ^ k$  may be interpreted as typical anomalies that occur when the pressure b field anomalies are given by √ 1 λ pE k .

The pattern  $\vec { a } ^ 1$  accounts for  $9 4 \%$  of the variance of  $\bar { \mathbf { Y } }$ , and  $\vec { a } ^ 2$  for 5%. The correlation between the coefficient time series of the first pair of vectors is 0.84 while that between the second pair is only 0.08. Thus, the first pair establishes a regression representing  $R ^ 2 ( \vec { \mathbf { Y } } : B _ 1 ^ T \bar { \mathbf { X } } ) = 9 4 \% \times 0 . 8 4 ^ 2 =$  66% of the variance of Y, whereas the second pair represents only  $5 \% \times 0 . 0 8 ^ { 2 } < 0 . 1 \%$  of variance. Thus the redundancy index for k = 1 (0.66) can not be usefully increased by adding a second vecor.

The first air-pressure pattern is closely related to the North Atlantic Oscillation (see [13.5.5] and Figure 13.6). A weakening of the NAO is associated with a decrease in all three intramonthly percentiles of significant wave height. In effect, this pattern describes a shift of the intramonthly distribution towards smaller waves.

The second pattern describes a mean southeasterly flow across the northern North Sea. The 50th percentile of the significant wave heights is increased by 32 cm, while the 90th percentile is reduced by 25 cm. Thus there is a tendency for the wave height distribution to be widened when pressure anomaly pattern  $\vec { p } ^ { 2 }$  prevails. The reversed pattern goes with a narrowed intramonthly distribution of wave heights. This pair of patterns accounts for only 5% of the predictable wave height variance.

The regression model incorporated in the redundancy analysis was used to estimate the time series of the percentiles of significant wave height in the Brent oil field from the observed monthly mean air pressure anomaly fields between 1899 and 1994. The last 40 years may be compared with the hindcast data, whereas the first 50 years represent our best guess and can not be verified at this time. The 90th percentiles of the reconstructed wave height time series for 1899–94 and the corresponding hindcasted time series for 1955–94 are shown in Figure 14.10. The link appears to be strong, as is demonstrated by the correlations and the proportion of described variance, during the overlapping period:

|                    | Wave height percentile |      |      |
|--------------------|------------------------|------|------|
|                    | 50%                    | 80%  | 90%  |
| Correlation        | 0.83                   | 0.82 | 0.77 |
| Described variance | 0.70                   | 0.66 | 0.60 |

The amount of percentile variance represented by the SLP patterns is consistent with the redundancy index (14.53), which has value 0.66. As with all regression models, the variance of the estimator is smaller than the variance of the original variable. This makes sense, since the details of the wave action in a month are not completely determined by the monthly mean air-pressure field. It is also affected by variations in surface wind that occur on shorter time scales.

## References

[1] U. Achatz and G. Schmitz. On the closure problem in the reduction of complex atmospheric models by PIPs and EOFs: A comparison for the case of a two-layer model with zonally symmetric forcing. J. Atmos. Sci., 54:2452–2474, 1997. [2] U. Achatz, G. Schmitz, and K.-M. Greisiger. Principal interaction patterns in baroclinic wave life cycles. J. Atmos. Sci., 52:3201–3213, 1995. [3] A. Adebar. Die Welt nordlich und s ¨ udlich der Elbe ¨ Ekelacker-Verlag, Baikal-Hull, 1992. ¨ [4] H. Akaike. Fitting autoregressive models for prediction. Ann. Inst. Statist. Math., 21:243–247, 1969. [5] H. Akaike. Power spectrum estimation through auto-regressive model fitting. Ann. Inst. Statist. Math., 21:407–419, 1969. [6] H. Akaike. Information Theory and an Extension of the Maximum Likelihood Principle. In B.N. Petrov and  
F. Csaki, editors, ` Second International Symposium on Information Theory, pages 267–281. Akademia Kiado, ´ Budapest, 1973. [7] H. Akaike. A new look at the statistical model identification. IEEE Trans. Auto. Control, 19:716–723, 1974. [8] M.R. Allen and A.W. Robertson. Distinguishing modulated oscillations from coloured noise in multivariate datasets. Climate Dynamics, 12:775–784, 1996 [9] M.R. Allen and L.A. Smith. Investigating the origins and significance of low-frequency modes of climate variability. Geophys. Res. Letters, 21:883–886, 1994. [10] M.R. Allen and L.A. Smith. Monte Carlo SSA: Detecting irregular oscillations in the presence of coloured noise. J. Climate, 9:3373–3404, 1996. [11] J.L. Anderson and W.F. Stern. Evaluating the potential predictive utility of ensemble forecasts. J. Climate, 9:260–269, 1996. [12] T.W. Anderson. An Introduction to Multivariate Statistical Analysis. Wiley & Sons, second edition,  
1984. 675pp. [13] V.L. Anderson and R.A. McLean. Design of Experiments: A Realistic Approach. Marcel Dekker, New York, 1974. [14] C.F. Ansley and R. Kohn. Estimation, filtering and smoothing in state space models with incompletely specified initial conditions. Ann. Statist., 13:1286–1316, 1985. [15] G. Arfken. Mathematical Methods for Physicists. Academic Press, 1985. 985pp. [16] S.A. Arrhenius. On the influence of carbonic acid in the air upon the temperature of the ground. Philosophical Magazine and Journal of Science, 41:237–276, 1896. [17] H.W. Barker. A parameterization for computing grid-averaged solar fluxes for marine boundary layer clouds. Part I: Methodology and homogeneous biases.  
J. Atmos. Sci., 53:2289–2303, 1996. [18] H.W. Barker, B.A. Wielicki, and L. Parker. A parameterization for computing grid-averaged solar fluxes for inhomogeneous marine boundary layer clouds. Part II: Validation using satellite data. J. Atmos. Sci., 53:2304–2316, 1996. [19] T.P. Barnett. Interaction of the Monsoon and Pacific trade wind system interannual time scale. Part I. Mon. Wea. Rev., 111:756–773, 1983. [20] T.P. Barnett, M. Latif, N. Graham, M. Flugel, S. Pazan, ¨ and W. White. ENSO and ENSO-related predictability. Part I: Prediction of Equatorial Pacific sea surface temperature with a hybrid coupled ocean-atmosphere model. J. Climate, 8:1545–1566, 1993. [21] T.P. Barnett and R. Preisendorfer. Origins and levels of monthly and seasonal forecast skill for United States surface air temperature determined by canonical correlation analysis. Mon. Wea. Rev., 115:1825–1850, 1987. [22] T.P. Barnett, R.W. Preisendorfer, L.M. Goldstein, and  
K. Hasselmann. Significance tests for regression model hierarchies. J. Phys. Oceano., 11:1150–1154, 1981. [23] T.P. Barnett and M.E. Schlesinger. Detecting changes in global climate induced by greenhouse gas. J. Geophys. Res, 92:14,772–14,780, 1987. [24] T.P. Barnett, M.E. Schlesinger, and X. Jiang. On greenhouse gas signal detection strategies. In M.E. Schlesinger, editor, Greenhouse-Gas-Induced Climate Change: A Critical Appraisal of Simulations and Observations, pages 537–558. Elsevier Science Publishers B.V., 1991. [25] A.G. Barnston. Correspondence among the correlation, RMSE, and Heidke forecast verification measures; Refinement of the Heidke score. Weather and Forecasting, 7:699–709, 1992. [26] A.G. Barnston. Linear statistical short-term climate predictive skill in the Northern Hemisphere. J. Climate, 7:1513–1564, 1994. [27] A.G. Barnston and R.E. Livezey. Classification, seasonality and persistence of low-frequency atmospheric circulation patterns. Mon. Wea. Rev., 115:1825–1850, 1987. [28] A.G. Barnston and C.F. Ropelewski. Prediction of ENSO episodes using canonical correlation analysis. J. Climate, 5:1316–1345, 1992.

[29] A.G. Barnston and H.M. van den Dool. A degeneracy in cross-validated skill in regression-based forcasts. J. Climate, 6:963–977, 1993. [30] H.G. Barnston and T.M. Smith. Specification and prediction of global surface temperature and precipitation from global SST using CCA. J. Climate, 9:2660–2697, 1996 [31] M.S. Bartlett. On the theoretical specification of sampling properties of auto-correlated time series. J. R. Stat. Soc., B8:27–41, 1946. [32] M.S. Bartlett. The general canonical correlation distribution. Ann. Math. Stat., 18:1–17, 1947. [33] M.S. Bartlett. Smoothing periodograms from time series with continuous spectra. Nature, 161:686–687, 1948. [34] M.S. Bartlett. An Introduction to Stochastic Processes with special reference to methods and applications. Cambridge University Press, 1955. [35] D.M. Bates and D.G. Watts. Nonlinear regression analysis and its applications. Wiley, New York, 1988. [36] R.A. Becker, J.M. Chambers, and A.R. Wilks. The New S Language. Wadsworth & Brooks/Cole, 1988. 702pp. [37] T.L. Bell. Optimal weighting of data to detect climate change: Applications to the carbon dioxide problem. J. Geophys. Res., 87:11 161–11 170, 1982. [38] T.L. Bell. Optimal weighting of data to detect climate change: Application to the carbon dioxide problem. J. Geophys. Res., 87:11 161–11 170, 1982. [39] T.L. Bell. Theory of optimal weighting of data to detect climate change. J. Atmos. Sci., 43:1694–1710, 1986. [40] T.L. Bell and R. Suhasini. Principal modes of variation of rain-rate probability distributions. J. Appl. Meteor., 33:1067–1078, 1994. [41] D.A. Belsley, E. Kuh, and R.E. Welsch. Regression Diagnostics. Wiley & Sons, New York, Chichester, Brisbane, Toronto, Singapore, 1980. [42] L. Bengtsson, M. Botzet, and M. Esch. Hurricane-type vortices in a General Circulation Model. Part I. Tellus, 47A:175–196, 1995. [43] L. Bengtsson, M. Botzet, and M. Esch. Will greenhouse gas-induced warming over the next 50 years lead to higher frequency and greater intensity of hurricanes? Tellus, 48A:57–73, 1996. [44] L. Bengtsson, M. Kanamitsu, P. Kallberg, and  
S. Uppsala. First GARP Global Experiment 4-dimensional assimilation at ECMWF. Bull. Am. Meteor. Soc., 63:29–43, 1982. [45] J. Beran. Statistical Methods for Long Memory Processes. Chapman & Hall, Boca Raton, Florida, 1994, 326pp. [46] H.P. Berlage. Schommelingen van de algemene luchtcirculatie met perioden van meer dan een jaar, hun aard en betekenis voor de weersverwachting op langtermijn (Fluctuations of the general atmospheric circulation of more than one year, their nature and prognostic value). Medelingen en Verhandelingen 69, Koninklijk Nederlands Meteorologisch Instituut, 1957. 152pp. [47] M.L. Blackmon. A climatological spectral study of the 500 mb geopotential height of the Northern Hemisphere. J. Atmos. Sci., 33:1607–1623, 1976. [48] M.L. Blackmon, J.E. Geisler, and E.J. Pitcher. A general circulation model study of January climate patterns associated with interannual variations of Equatorial Pacific sea surface temperature. J. Atmos. Sci., 40:1410–1425, 1983. [49] P. Bloomfield. Fourier Analysis of Time Series: An Introduction. Wiley, 1976. 258pp. [50] B. Blumenthal. Predictability of a coupled ocean-atmosphere model. J. Climate, 4:766–784, 1991. [51] G.J. Boer. Modelling the Atmospheric Response to the 1982/83 El Nino. In J.C.J Nihoul, editor, ˜ Coupled Ocean-Atmosphere Models, pages 7–17. Elsevier Science Publishers B.V., Amsterdam, 1985. [52] G.J. Boer, N.A. McFarlane, and M. Lazare. Greenhouse gas-induced climate change simulated with the CCC Second-Generation General Circulation Model. J. Climate, 5:1045–1077, 1992. [53] G.J. Boer, N.A. McFarlane, R. Laprise, J.D. Henderson, and J.-P. Blanchet. The Canadian Climate Centre spectral atmospheric general circulation model. Atmosphere-Ocean, 22:397–429, 1984. [54] M. Bohle-Carbonell. Pitfalls in sampling, comments on reliability and suggestions for simulation. Cont. Shelf Res., 12:3–24, 1992. [55] H. Borgert. Praktische Erprobung der Kanonischen Korrelationsanalyse mit Monte-Carlo-Experimenten und Messdaten. Diplomarbeit am Fachbereich Geowissenschaften der Universitat Hamburg, 1990. ¨ [56] H. Bottger and K. Fraedrich. Disturbances in the ¨ wavenumber-frequency domain observed along 50◦N. Beitr. Phys. Atmos., 53:90–105, 1980. [57] E. Bouws, D. Jannink, and G.J. Komen. On increasing wave height in the North Atlantic ocean. Bull. Am. Meteor. Soc., 77:2275–2277, 1996. [58] K.P. Bowman, J. Sacks, and Y.-F. Chang. Design and analysis of numerical experiments. J. Atmos. Sci., 50:1267–1278, 1993. [59] G.E. Box, W.G. Hunter, and S. Hunter. Statistics for Experimenters. Wiley, 1978. [60] G.E.P. Box and G.M. Jenkins. Time series analysis, forecasting and control. Holden-Day, San. Fran., revised edition, 1976. 575pp. [61] G.W. Branstator. The variability in skill of 72-hour global-scale NMC forecasts. Mon. Wea. Rev., 114:2628–2639, 1986. [62] L. Breiman. Statistics: With a View Towards Applications. Houghton Mifflin, Boston, 1973. 399pp. [63] L. Breiman, J.H. Friedman, R.A. Olshen, and C.J. Stone. Classification and Regression Trees. Wadsworth & Brooks/ Cole Advanced Books and Software, Monterey, California, 1984 [64] C.S. Bretherton, C. Smith, and J.M. Wallace. Intercomparison of methods for finding coupled patterns in climate data. J. Climate, 5:541–560, 1992.

[65] K.R. Briffa. Interpreting high-resolution proxy climate data — The example of dendroclimatology. In H. von Storch and A. Navarra, editors, Analysis of Climate Variability: Applications of Statistical Techniques, pages 77–94. Springer Verlag, 1995. [66] D.R. Brillinger. Time Series Data Analysis and Theory: Expanded Edition. Holden Day, 1981. 540pp. [67] K.H. Brink and R.D. Muench. Circulation in the Point Conception–Santa Barbara Channel region. J. Geophys. Res., 91C:877–895, 1986. [68] P.J. Brockwell and R.A. Davis. Time Series: Theory and Methods. Springer-Verlag, second edition, 1991. 577pp. [69] J. Bruce. Atlas of rainfall intensity-duration frequency data for Canada. Technical report, AES Climatological Studies No. 8, Downsview (Ontario), 1968. [70] E. Bruckn er. ¨ Klimaschankungen seit 1700 nebst Bemerkungen uber die Klimaschwankungen der ¨ Diluvialzeit. Geographische Abhandlungen herausgegeben von Prof. Dr. Albrecht Penck in Wien; Wien and Olmutz, E.D. H ¨ olzel, 1890. ¨ [71] N. Brunet, R. Verret, and N. Yacowar. An objective comparison of model output statistics and perfect prog systems in producing numerical weather element forecasts. Weather and Forecasting, 3:273–283, 1988. [72] K. Bryan. A numerical method for the study of the circulation of the world ocean. J. Comput. Phys., 4:347–376, 1969. [73] J.P. Burg. Maximum entropy spectral analysis. In 37th annual international meeting. Soc. of Explor. Geophysics, Oklahoma City, OK, 1967. Oct. 31. [74] J.P. Burg. A new analysis technique for time series data. In Advanced Study Institute on Signal Processing. NATO, Enschede, Netherlands, 1968. [75] G. Burger. Complex Principa l Oscillation Patterns. ¨ J. Climate, 6:1972–1986, 1993. [76] W.R. Burrows. Objective guidance for 0–24 hour and 24–48 hour mesoscale forecasts on lake-effect snow using CART. Weather and Forecasting, 6:357–378, 1991. [77] G. Casella. An introduction to empirical Bayesian data analysis. Amer. Stat., 39:83–87, 1985. [78] J.M. Chambers and T.J. Hastie. Statistical Models in S. Wadsworth & Brooks/Cole, 1992. 608pp. [79] W.L. Chapman, W.J. Welch, W.J. Bowman, K.P. Sacks, and J.E. Walsh. Arctic sea ice variability: Model sensitivities and a multidecadal simulation. J. Geophys. Res., 99C:919–935, 1994. [80] M. Chelliah and P. Arkin. Large-scale interannual variability of monthly outgoing longwave radiation anomalies over global tropics. J. Climate, 5:371–389, 1992. [81] X. Chen. Sea level changes since early 1920s from the long records of two tidal gauges in Shanghai, China. In  
Y. Qin and S. Zhao, editors, Quarternary Coastline Changes in China, pages 127–141. China Ocean Press Beijing, 1991. [82] X. Cheng, G. Nitsche, and J.M. Wallace. Robustness of low-frequency circulation patterns derived from EOF and rotated EOF analysis. J. Climate, 8:1709–1713, 1995. [83] S. Cherry. Singular value analysis and canonical correlation analysis. J. Climate, 9:2003–2009, 1996. [84] R.M. Chervin and S.H. Schneider. On determining the statistical significance of climate experiments with general circulation models. J. Atmos. Sci., 33:405–412, 1976. [85] P.-S. Chu and R.W. Katz. Modeling and forecasting the Southern Oscillation: A time domain approach. Mon. Wea. Rev., 113:1876–1888, 1985. [86] P.-S. Chu and R.W. Katz. Measures of predictability with applications to the Southern Oscillation. Mon. Wea. Rev., 115:1542–1549, 1987. [87] W.G. Cochran and G.M. Cox. Experimental Designs. Wiley & Sons, New York, second edition, 1957. [88] W.J. Conover. Practical Nonparametric Statistics. Wiley & Sons, New York, Chichester, Brisbane, Toronto, Singapore, second edition, 1980. [89] N.J. Cook. Towards better estimation of extreme winds. Journal of Wind Eng. and Industrial Aerodynamics, 9:295–323, 1981. [90] R.D. Cook and S. Weisburg. Residuals and Influence in Regression. Chapman and Hall, London, 1982. [91] J.B. Copas. Regression, prediction and shrinkage (with discussion). J. Royal Stat. Soc. Bull., 45:311–354, 1983. [92] D.R. Cox and D.V. Hinkley. Theoretical Statistics. Chapman and Hall, 1974. 511pp. [93] M. Cox. A primitive equation, three dimensional model of the ocean. Technical report, GFDL Ocean Tech. Report No. 1, Princeton (NJ), 1984 [94] C.L. Crozier, P.I. Joe, J.W. Scott, H.N. Herscovitch, and T.R. Nichols. The King City operational doppler radar: Development, all-season application and forecasting. Atmosphere-Ocean, 29:479–516, 1991. [95] U. Cubasch. The mean response of the ECMWF global model to the El Nino anomaly in extended range ˜ prediction experiments. Atmosphere-Ocean, 23:43–66, 1985. [96] U. Cubasch, K. Hasselmann, H. Hock¨  
E. Maier-Reimer, U. Mikolajewicz, B.D. Santer, and  
R. Sausen. Time dependent greenhouse warming computations with a coupled ocean-atmosphere model. Climate Dynamics, 8:55–69, 1992. [97] M. Cui, H. von Storch, and E. Zorita. Coastal sea level and the large-scale climate state: A downscaling exercise for the Japanese Islands. Tellus, 47A:132–144, 1995. [98] R. Daley. Atmospheric Data Analysis. Cambridge University Press, 1991. Cambridge Atmospheric and Space Science Series 2. [99] P.J. Daniell. Discussion following “On the theoretical justification and sampling properties of autocorrelated time series” by M.S. Bartlett. J. Royal Stat. Soc. Suppl., 8:27–41, 1946.

[100] F.N. David. Tables of Ordinates and Probability Integral of the Distribution of the Correlation Coefficient in Small Samples. The Biometrika Office, London, 1938. [101] R.E. Davis. Predictability of sea-surface temperature and sea-level pressure anomalies over the North Pacific Ocean. J. Phys. Oceano., 6:249–266, 1976. [120] R.A. Fisher. Theory of statistical estimation. Proc. Camb. Phil. Soc., 22:700–725, 1925. [121] C.K. Folland, T.R. Karl, and K.YA. Vinnikov. Observed climate variations and change. In J.T. Houghton, G.J. Jenkins, and J.J. Ephraums, editors, Climate Change: The IPCC Scientific Assessment, pages 195–238. Cambridge University Press, 1990. [102] R.J. Deland. Travelling planetary waves. Tellus, 16:271–273, 1964. [103] M. Dorn and H. von Storch. Identification of regional persistent patterns through Principal Prediction Patterns. Beitr. Phys. Atmos., 72:105–111, 1999 [104] N.D. Draper and H. Smith. Applied Regression Analysis. Wiley & Sons, New York, Chichester, Brisbane, Toronto, Singapore, second edition, 1981. 709pp. [105] C. Duchene and C. Frankignoul. Sensitivity and ˆ realism of wind-driven tropical ocean models. J. Marine Systems, 1:97–117, 1990. [106] T.J. Dunkerton. A two-dimensional model of the quasi-biennial oscillation. J. Atmos. Sci., 42:1151–1160, 1975. [107] J. Durbin and J.S. Watson. Testing for serial correlation in least-squares regression. I. Biometrika, 37:409–428, 1950. [108] J. Durbin and J.S. Watson. Testing for serial correlation in least-squares regression. II. Biometrika, 38:159–178, 1951. [109] J. Durbin and J.S. Watson. Testing for serial correlation in least-squares regression. III. Biometrika, 58:1–19, 1971. [110] W. Ebisuzaki. A Method to Estimate the Statistical Significance of a Correlation when the Data is Serially Correlated. J. Climate, 10:2147–2153, 1997. [111] B. Efron. The Jackknife, the Bootstrap and other resampling plans. J.W. Arrowsmith, Ltd., Bristol, England, 1982. 92pp. [112] Sir W.P. Elderton and N.L. Johnson. Systems of Frequency Curves. Cambridge University Press, 1969. 216pp. [113] K.O. Emery and D.G. Aubrey. Sea Levels, Land Levels, and Tide Gauges. Springer Verlag, 1991. [114] E.S. Epstein. Statistical Inference and Prediction in Climatology: Bayesian Approach, volume 42. American Meteorological Society, Boston, 1985. Meteorological Monographs 20. [115] B. Everitt. Cluster Analysis. Halsted, New York, second edition, 1980. [116] J.P. Finley. Tornado predictions. Am. Meteor. J., 1:85–88, 1884. [117] G. Fischer and H. von Storch. Klima = langjahriges ¨ Mittel? Meteor. Rdsch., 35:152–158, 1982. [118] D.A. Fisher. Stratigraphic noise in time series derived from ice cores. Ann. Glaciology, 7:76–83, 1985 [119] R.A. Fisher. On the mathematical foundations of theoretical statistics. Phil. Trans. R. Soc. Lond., A222:309–368, 1922. [122] C.K. Folland and D.E. Parker. Observed variations of observed sea surface temperature. In M.E. Schlesinger, editor, Climate-Ocean Interactions, pages 23–52. Kluwer Academic Press, North Atlantic Treaty Organization, Commission of the European Communities, 1990. [123] C.K. Folland and D.P. Rowell. Workshop on simulations of the Climate of the Twentieth Century using GISST, 28–30 November 1994. Climate research technical report 56, Hadley Centre, Bracknell (UK),  
1995. 111pp. [124] K. Fraedrich and H. Bottger. A wavenumber-frequency ¨ analysis of the 500 mb geopotential at 50oN. J. Atmos. Sci., 35:745–750, 1978. [125] K. Fraedrich and Dummel. On single station ¨ forecasting: The geopotential height, its vertical and time structure and 500 mb ARMA prediction. Beitr. Phys. Atmos., 56:221–239, 1983. [126] K. Fraedrich and E. Kietzig. Statistical analysis and wavenumber-frequency spectra of the 500 mb geopotential along 50◦S. J. Atmos. Sci., 40:1037–1045, 1983. [127] K. Fraedrich, M. Lutz, and A. Spekat. Statistical analysis of 500 mb geopotential along 50◦N: Zonal teleconnections in winter and summer. Beitr. Phys. Atmos., 58:345–360, 1985 [128] C. Frankignoul. Sea surface temperature anomalies. Rev. Geophys., 23:357–390, 1985. [129] C. Frankignoul. Stochastic climate models: Where do we stand? In M. Latif, editor, Strategies for Future Climate Research, pages 137–160. Max-Planck-Institut fur Meteorologie, Bundesstrasse 55, 20146 Hamburg, ¨ Germany, 1991. [130] C. Frankignoul. Climate spectra and stochastic climate models. In H. von Storch and A. Navarra, editors, Analysis of Climate Variability: Applications of Statistical Techniques, pages 29–52. Springer Verlag, 1995. [131] C. Frankignoul. Statistical analysis of GCM output. In  
H. von Storch and A. Navarra, editors, Analysis of Climate Variability: Applications of Statistical Techniques, pages 139–157. Springer Verlag, 1995. [132] C. Frankignoul, C. Duchene, and M. A. Cane. A ˆ statistical approach to testing equatorial ocean models with observed data. J. Phys. Oceano., 19:1191–1207, 1989. [133] C. Frankignoul and K. Hasselmann. Stochastic climate models. Part II: Application to sea-surface temperature anomalies and thermocline variability. Tellus, 29:289–305, 1977. [134] C. Frankignoul and A. Molin. Analysis of the GISS GCM response to a subtropical sea surface temperature anomaly using a linear model. J. Atmos. Sci., 45:3833–3845, 1988.

[135] C. Frankignoul and A. Molin. Response of the GISS general circulation model to a midlatitude sea surface temperature anomaly in the North Pacific. J. Atmos. Sci., 45:95–108, 1988. [136] F. Gallagher, H. von Storch, R. Schnur, and  
G. Hannoschock. The POP Manual. Technical ¨ Report 1, Deutsches Klima Rechen Zentrum, Bundesstrasse 55 20146 Hamburg 13, Germany, 1991. 66pp. [137] W.L. Gates. AMIP: The Atmospheric Model Intercomparison Project. Technical Report 7, Program for Climate Model Diagnosis and Intercomparison, Lawrence Livermore National Laboratory, L-264, PO Box 808, Livermore, CA, 94550, USA, 1992. [138] W.L. Gates, A. Henderson-Sellers, G.J. Boer, et al. Climate models—evaluation. In J.T. Houghton et al., editors, Climate Change 1995, pages 229–284. Cambridge University Press, 1996. [139] A. Gelman, J. Carlin, H. Stern, and Rubin. Bayesian Data Analysis. Chapman & Hall, 1994. 526pp. [140] H.R. Glahn and D.A. Lowry. The use of model output statistics (MOS) in objective weather forecasting. J. Appl. Meteor., 11:1203–1211, 1972. [141] R. Glowienka-Hense and A. Hense. The effect of an arctic polynya on the Northern Hemisphere mean circulation and eddy regime: A numerical experiment. Climate Dynamics, 7:155–163, 1992. [142] W.J. Glynn and R.J. Muirhead. Inference in canonical correlation analysis. J. Multivar. Anal., 8:468–478, 1978. [143] H.H. Golub and C.F. van Loan. Matrix Computations. Hopkins University Press, 1989. [144] N.R. Goodman. On the joint estimation of spectra, co-spectrum and quadrature spectrum of a two-dimensional stationary Gaussian process. Technical report, Engineering Stat. Lab., New York University, New York, 1957. Sci. Paper No. 10. [145] W.A. Gough and W.J. Welch. Parameter Space Exploration for an Ocean General Circulation Model Using Isopycnal Mixing Parameterization. J. Marine Research, 52:773–796, 1994. [146] N.E. Graham, T.P. Barnett, R. Wilde, M. Ponater, and  
S. Schubert. On the roles of tropical and mid-latitude SSTs in forcing interannual to interdecadal variability in the winter Northern Hemisphere circulation. J. Climate, 7:148–169, 1994. [147] F.A. Graybill. Theory and Application of the Linear Model. Duxbury Press, Belmont, California, 1976. 704pp. [148] F.A. Graybill. Matrices with Applications in Statistics. Wadsworth, second edition, 1983. 461pp. [149] E.J. Gumbel. Statistics of Extremes. Columbia University Press, 1958. [150] D.B. Guralnik (Ed.). Webster’s New World Dictionary. Warner Books, New York, second college edition, 1982. [152] D. Gyalistras, H. von Storch, A. Fischlin, and  
M. Beniston. How to link GCM simulated climates to ecosystem models? Case studies in statistical downscaling of global climate changes in the Alps. Climate Research, 4:167–189, 1994. [153] H. Gunther, W. Rosenthal, M. Stawarz, J.C. Carretero, ¨  
M. Gomez, I. Lozano, G. Serano and M. Reistad. The wave climate of the Northeast Atlantic over the period 1955–1994: the wasa wave hindcast. Global Atmosphere Ocean Systems, 6:121–163, 1999. [154] F.R. Hampel, E.M. Ronchetti, E.M. Rousseeuw, and W.A. Stahel. Robust Statistics. The Approach Based on Influence Functions. Wiley, 1986. [155] J. Hann. Handbuch der Klimatologie. J. Engelhorn, Stuttgart, 1883. [156] J. Hann and K. Knoch. Handbuch der Klimatologie. Band I: Allgemeine Klimalehre. J. Engelhorn, Stuttgart, fourth edition, 1932. [157] E.J. Hannan. Multiple Time Series. Wiley, 1970. [158] E.J. Hannan. The estimation of the order of an ARMA process. Ann. Statist., 8:1071–1081, 1980. [159] E.J. Hannan and P.J. Thompson. The estimation of coherence and group-delay. Biometrika, 56:469–481, 1971. [160] E.J. Hannan and P.J. Thompson. Estimating group-delay. Biometrika, 60:241–253, 1973. [161] G. Hannoschock and C. Frankignoul. Multivariate ¨ statistical analysis of sea surface temperature anomaly experiments with the GISS general circulation model.  
J. Atmos. Sci., 42:1430–1450, 1985. [162] A.R. Hansen and A. Sutera. On the probability density function of planetary-scale atmospheric wave amplitude. J. Atmos. Sci., 43:3250–3265, 1986. [163] J.A. Hartigan. Clustering Algorithms. Wiley, New York, 1975. [164] L. Hasse. Wind is not wind! In J.R. Scoggings, editor, Atmospheric Forcing of Ocean Circulation, pages 255–260. Inst. for Naval Oceanography, 1989. [165] K.F. Hasselmann. Stochastic climate Models. Part I. Theory. Tellus, 28:473–484, 1976. [166] K.F. Hasselmann. On the signal-to-noise problem in atmospheric response studies. In D.B. Shaw, editor, Meteorology of the Tropical Ocean, pages 251–259. Roy. Met. Soc., London, 1979. [167] K.F. Hasselmann. PIPs and POPs: The reduction of complex dynamical systems using Principal Interaction and Oscillation Patterns. J. Geophys. Res., 93:11,015–11,021, 1988. [168] K.F. Hasselmann. Optimal fingerprints for the detection of time dependent climate change. J. Climate, 6:1957–1971, 1993. [169] Y. Hayashi. A generalized method of resolving disturbances into progressive and retrogressive waves by space Fourier and time cross-spectral analysis. J. Meteor. Soc. Japan, 49:125–128, 1971. [151] N.B. Guttmann. The use of L-moments in the determination of regional precipitation climates. J. Climate, 6:2309–2325, 1993. [170] Y. Hayashi. Space-time spectral analysis and its applications to atmospheric waves. J. Meteor. Soc. Japan, 60:156–171, 1982.

[171] Y. Hayashi and D.G. Golder. Tropical 40–50 and 25–30 [188] J.-P. Huang, H.-R. Cho, and G.R. North. Applications day oscillations appearing in realistic and idealized of the cyclic spectral analysis to the surface temperature GFDL climate models and ECMWF dataset. J. Atmos. fluctuations in a stochastic climate model and a GCM Sci., 50:464–494, 1993. simulation. Atmosphere-Ocean, 34:627–646, 1996. [172] G.C. Hegerl, H. von Storch, K. Hasselmann, B.D. Santer, U. Cubasch, and P.D. Jones. Detecting anthropogenic climate change with an optimal fingerprint method. J. Climate, 9:2281–2306, 1996. [173] P. Heidke. Berechnung des Erfolges und der Gute der ¨ Windstarkevorhersagen im Sturmwarnungsdienst. ¨ Geografiska Annaler, 8:301–349, 1926. [174] A. Hense. Multivariate statistical investigations of the Northern Hemisphere circulation during the El Nino˜ event 1982/83. Tellus, 38A:189–204, 1986. [175] A. Hense, R. Glowienka-Hense, H. von Storch, and  
U. Stahler. Northern Hemisphere atmospheric response ¨ to changes of Atlantic Ocean SST on decadal time scales: a GCM experiment. Climate Dynamics, 4:157–174, 1990. [189] J.-P. Huang and G.R. North. Cyclic spectral analysis of fluctuations in a GCM simulation. J. Atmos. Sci., 53:370–379, 1996. [190] P.J. Huber. Robust Statistics. Wiley, 1981. [191] C.M. Hurvich and C.L. Tsai. Regression and time series model selection in small samples. Biometrika, 76:297–307, 1989. [192] R.L. Iman and W.J. Conover. A distribution-free approach to inducing rank correlation among input variables. Commun. Stat. Part B: Simulation and Computation, 11:311–334, 1982. [193] IMSL Inc., 2500 Permian Towers, 2500 CityWest Blvd, Houston, Texas, 77042–3020. IMSL User’s manual: Fortran subroutines for statistical analysis, 1991. [176] D.M. Hershfield and W.T. Wilson. Generalizing of rainfall intensity-frequency data. General Assembly, IASH, 1:499–506, 1957. Toronto (Ontario). [177] H.H. Hildebrandson. Quelches recherches sur les centres d’action de l’atmosphere. ` Svenska Vet. Akad. Handligar, 1897. [178] W. Hoeffding. A class of statistics with asymptotically normal distribution. Ann. Math. Statist., 19:293–325, 1948. [194] D. Inaudil, X. Collona de Lega, A. Di Tullio, C. Forno,  
P. Jacquot, M. Lehmann, M. Monti, and S. Vurpillot. Experimental evidence for the Butterfly Effect. Ann. Improb. Res., 1:2–3, 1995. [195] G.M. Jenkins and D.G.Watts. Spectral Analysis and its Application. Holden-Day, 1968. 525pp. [196] E.S. Johnson and M.J. McPhaden. On the structure of intraseasonal Kelvin waves in the Equatorial Pacific Ocean. J. Phys. Oceano., 23:608–625, 1993. [179] K.A. Hollingsworth, M.S. Tracton, A.C. Lorenc,  
S. Uppala, and P. Kallberg. The response of numerical weather prediction systems to FGGE level IIb data. Part II: Forecast verifications and implications for predictability. Quart. J. R. Met. Soc., 111:67–101, 1985. [197] R.A. Johnson and D.W. Wichern. Applied Multivariate Statistical Analysis. Prentice-Hall International, Inc., London, 1982. [198] I.T. Jolliffe. Rotation of ill-defined principal components. Appl. Stat., 38:139–147, 1989. [180] M. Holzer. Asymmetric geopotential height fluctuations from symmetric winds. J. Atmos. Sci., 53:1361–1379, 1996. [199] I.T. Jolliffe. Rotation of principal components: Choice of normalisation constraint. J. Appl. Stat., 22:29–35, 1995. [181] J.D. Horel. Complex Principal Component analysis: Theory and examples. J. Clim. Appl. Meteor., 23:1660–1673, 1984. [200] M.C. Jones, J.S. Marron, and S.J. Sheather. A brief survey of bandwidth selection for density estimation. J. Amer. Stat. Assoc., 91:401–407, 1996 [182] J.D. Horel and J.M. Wallace. Planetary scale phenomena associated with the Southern Oscillation. Mon. Wea. Rev., 109:813–829, 1981. [183] J.R.M. Hosking. L-moments: Analysis and estimation of distributions using linear combinations of order statistics. J. Roy. Stat. Soc., B52:105–124, 1990. [184] J.R.M. Hosking, J.R. Wallis, and E.F. Wood. Estimation of the generalized extreme value distribution by the method of probability weighted moments. Technometrics, 27:251–261, 1985. [185] B.J. Hoskins and D.J. Karoly. The steady linear response of a spherical atmosphere to thermal and orographic forcing. J. Atmos. Sci., 38:1179–1196, 1981. [186] H. Hotelling. The most predictable criterion. J. Ed. Psych., 26:139–142, 1935. [187] H. Hotelling. Relations between two sets of variants. Biometrika, 28:321–377, 1936. [201] P. Jones. The instrumental data record: Its accuracy and use in attempts to identify the “CO2”-signal. In H. von Storch and A. Navarra, editors, Analysis of Climate Variability: Applications of Statistical Techniques, pages 53–75. Springer Verlag, 1995. [202] P.D. Jones, S.C.B. Raper, R.S. Bradley, H.F. Diaz, P.M. Kelley, and T.M.L. Wigley. Northern hemisphere surface air temperature variations 1851–1984. J. Clim. Appl. Meteor., 25:161–179, 1986. [203] P.D. Jones, S.C.B. Raper, R.S. Bradley, H.F. Diaz, P.M. Kelley, and T.M.L. Wigley. Northern hemisphere surface air temperature variations 1851–1984. J. Clim. Appl. Meteor., 25:1213–1230, 1986. [204] R.H. Jones. Fitting Autoregressions. J. Amer. Stat. Assoc., 70:590–592, 1975. [205] R.H. Jones. Maximum likelihood fitting of ARMA models to time series with missing observations. Technometrics, 22:389–395, 1980.

[206] A.G. Journel. Fundamentals of geostatistics in five lessons. Short Course in Geology 8, American Geophysical Union, Washington, 1989. [222] G.N. Kiladis and H.F. Diaz. Global climatic anomalies associated with extremes in the Southern Oscillation. J. Climate, 2:1069–1090, 1989. [207] A.G. Journel and Ch.J. Huijbregts. Mining Geostatistics. Academic Press, London, 1978. 610pp. [208] J.G. Kalbfleisch. Probability and Statistical Inference,  
I. Springer Verlag, 1980. 342pp. [209] E. Kalnay, M. Kanamitsu, and W.E. Baker. Global numerical weather prediction at the National Meteorological Center. Bull. Am. Meteor. Soc., 71:1410–1428, 1990. [210] E. Kalnay, M. Kanamitsu, R. Kistler, W. Collins,  
D. Deaven, L. Gandin, M. Iredell, S. Saha, G. White,  
J. Woollen, Y. Zhu, M. Chelliah, W. Ebisuzaki,  
W. Higgins, J. Janowiak, K. C. Mo, C. Ropelewski,  
J. Wang, A. Leetmaa, R. Reynolds, R. Jenne, and  
D. Joseph. The NCEP/NCAR 40-year re-analysis project. Bull. Amer. Meteor. Soc., 77:437–471, 1996 [211] S.K. Kao. Governing equations and spectra for atmospheric motion and transports in frequency-wavenumber space. J. Atmos. Sci., 25:32–38, 1968 [212] S.K. Kao. Wavenumber-frequency spectra of temperature in the free atmosphere. J. Atmos. Sci., 27:1000–1007, 1970. [213] T.R. Karl, R.G. Quayle, and P.Y. Groisman. Detecting climate variations and change: New challenges for observing and data management systems. J. Climate, 8:1481–1494, 1993. [214] D.J. Karoly, J.A. Cohen, G.A. Meehl, J.F.B. Mitchell, A.H. Oort, R.J. Stouffer, and R.T. Wetherald. An example of fingerprint detection of greenhouse climate change. Climate Dynamics, 10:97–105, 1994. [215] A. Kattenberg, F. Giorgi, H. Grassl, et al. Climate models—projections of future climates. In J.T. Houghton et al., editors, Climate Change 1995, pages 285–358. Cambridge University Press, 1996. [216] R.W. Katz. On some criteria for estimating the order of a Markov chain. Technometrics, 23:243–249, 1981. [217] R.W. Katz. Statistical evaluation of climate experiments with general circulation models: A parametric time series approach. J. Atmos. Sci., 39:1446–1455, 1982. [218] K.A. Kelly. The influence of winds and topography on the sea surface temperature over the Northern California slope. J. Geophys. Res., 90C6:11,783–11,798, 1985. [219] K.A. Kelly. Comment on “Empirical Orthogonal Function analysis of Advanced Very High Resolution Radiometer surface temperature patterns in Sante Barbara Channel” by G.S. Lagerloef and R.L Bernstein. J. Geophys. Res., 93C12:15,753–15,754, 1988. [220] Sir M. Kendall. Time-Series. Charles Griffin and Co., Ltd., second edition, 1976. 197pp. [221] V. Kharin. The relationship between sea-surface temperature and atmospheric circulation in General Circulation Model experiments. Climate Dynamics, 11:395–375, 1995. [223] G.N. Kiladis, H. von Storch, and H. van Loon. Origin of the South Pacific Convergence Zone. J. Climate, 2:1185–1195, 1989. [224] W.H. Klein. Objective specification of monthly mean surface temperature from mean 700 mb heights in winter. Mon. Wea. Rev., 111:674–691, 1983. [225] W.H. Klein and H.J. Bloom. An operational system for specifying monthly precipitation amounts over the United States from the field of concurrent mean 700 mb heights. Weather and Forecasting, 4:51–60, 1989. [226] W.H. Klein and H.R. Glahn. Forecasting local weather by means of model output statistics. Bull. Am. Meteor. Soc., 55:1217–1227, 1974. [227] W.H. Klein, B.M. Lewis, and I. Enger. Objective prediction of five-day mean temperature during winter.  
J. Meteor., 16:672–682, 1959. [228] R. Kohn and C.F.Ansley. Estimation, prediction and interpolation for ARIMA models with missing data. J. Amer. Stat. Assoc., 81:751–761, 1986. [229] L.H. Koopmans. The Spectral Analysis of Time Series. Academic Press, 1974. 366pp. [230] K.G. Korevaar. North Sea Climate Based on Observations from Ships and Lightvessels. Kluwer Academic Publishers, 1990. [231] G. Koslowski and P. Loewe. The Western Baltic sea ice season in terms of a mass related severity index: 1879–1992. Part I: Temporal variability and association with the North Atlantic Oscillation. Tellus, 46A:66–74, 1994. [232] A. Kumar, M. Hoerling, M. Ji, A. Leetmaa, and  
P. Sardeshmukh. Assessing a GCM’s suitability for making seasonal predictions. J. Climate, 9:115–129, 1996. [233] P.K. Kundu. Ekman veering observed near the ocean bottom. J. Phys. Oceano., 6:238–242, 1976. [234] P.K. Kundu, J.S. Allen, and R.L. Smith. Modal decomposition of the velocity field near the Oregon Coast. J. Phys. Oceano., 5:683–704, 1975. [235] H.R. Kunsch. The jackknife and the bootstrap for ¨ general stationary observations. Ann. Statist., 17:1217–1241, 1989. [236] F. Kwasniok. The reduction of complex dynamical systems using principal interaction patterns. Physica,D 92:28–60, 1996. [237] F. Kwasniok. Optimal Galerkin approximations of partial differential equations using Principal Interaction Patterns. Phys. Rev. E, 55:5365–5375, 1997. [238] K. Labitzke and H. van Loon. Associations between the 11-year solar cycle, the QBO and the atmosphere. Part I: The troposphere and stratosphere in the Northern Hemisphere in winter. J. Atmos. Terr. Phys., 50:197–206, 1988. [239] R.T. Lacoss. Data adaptive spectral analysis methods. Geophysics, 36:661–675, 1971.

[240] S.J. Lambert. A comparison of operational global analyses from the European Centre for Medium Range Weather Forecasts (ECMWF) and the National Meteorological Center (NMC). Tellus, 40A:272–284, 1988. [241] S.J. Lambert. A comparison of divergent winds from the National Meteorological Center and the European Centre for Medium Range Weather Forecasts Global Analyses for 1980–1986. Mon. Wea. Rev., 117:995–1005, 1989. [242] M. Latif and M. Flugel. An investigation of short range ¨ climate predictability in the tropical Pacific. J. Geophys. Res., 96:2661–2673, 1990. [243] M. Latif, A. Sterl, E. Maier-Reimer, and M.M. Junge. Climate variability in a coupled GCM. Part I: The tropical Pacific. J. Climate, 6:5–21, 1993. [244] N.-C. Lau and M.J. Nath. A modeling study of the relative roles of the tropical and extratropical SST anomalies in the variability of the global atmosphere-ocean system. J. Climate, 7:1184–1207, 1994. [245] N.D. Lawley. Tests of significance for the latent roots of covariance and correlation matrices. Biometrika, 43:128–136, 1956. [246] M.R. Leadbetter, G. Lindgren, and H. Rootzen. Extremes and related properties of random sequences and processes. Springer Verlag, 1983. 336pp. [247] D.R. Legates and C.J. Willmott. Mean seasonal and spatial variability in gauge-corrected, global precipitation. Int. J. Clim., 10:111–127, 1990. [248] C. Leger, D.N. Politis, and J.P. Romano. Bootstrap technology and applications. Technometrics, 34:378–398, 1992. [249] E.L. Lehmann and H.J.M. D’Abrera. Nonparametrics: Statistical Methods Based on Ranks. Holden-Day, Inc.,  
1975. 457pp. [250] J. Lehmhaus, E. Roeckner, I. Bernhardt, and  
J. Pankrath. Monte Carlo-model for the simulation of long-range transports of air pollutants. In De Wispelaere, editor, Air Pollution Modeling and its Application III. Plenum Publishing Company, 1984. [251] P. Lemke, E.W. Trinkl, and K. Hasselmann. Stochastic dynamic analysis of polar sea ice variability. J. Phys. Oceano., 10:2100–2120, 1980. [252] D.P. Lettenmaier. Stochastic modeling of precipitation with applications to climate model downscaling. In  
H. von Storch and A. Navarra, editors, Analysis of Climate Variability: Applications of Statistical Techniques, pages 197–212. Springer Verlag, 1995. [253] H.W. Lilliefors. On the Kolmogoroff-Smirnov test for normality with mean and variance unknown. J. Amer. Stat. Ass., 62:399–402, 1967. [254] R.Y. Liu and K. Singh. Moving blocks bootstrap captures weak dependence. In Exploring the Limits of the Bootstrap, pages 225–248. Wiley, 1992. [255] R.E. Livezey. Caveat Emptor!—The evaluation of skill in climate predictions. In U. Radok, editor, Towards Understanding Climate Change, pages 149–176. Westview Press, Boulder, London, 1985. [256] R.E. Livezey. The evaluation of forecasts. In H. von Storch and A. Navarra, editors, Analysis of Climate Variability: Applications of Statistical Techniques, pages 177–196. Springer Verlag, 1995. [257] R.E. Livezey and W.Y. Chen. Statistical field significance and its determination by Monte Carlo techniques. Mon. Wea. Rev., 111:46–59, 1983. [258] A. Lorenc. Analysis methods for numerical weather prediction. Quart. J. R. Met. Soc., 112:1177–1194, 1986. [259] E.N. Lorenz. Empirical orthogonal functions and statistical weather prediction. Technical report, Statistical Forecast Project Report 1, Dept. of Meteor., MIT, 1956. 49pp. [260] E.N. Lorenz. Deterministic nonperiodic flow. J. Atmos. Sci., 20:130–141, 1963. [261] U. Luksch. Simulation of North Atlantic low frequency SST variability. J. Climate, 9:2083–2092, 1996. [262] U. Luksch, H. von Storch, and Y. Hayashi. Monte Carlo experiments with frequency wavenumber spectra. Max-Planck-Institut fur Meteorologie, Bundesstrasse ¨ 55, 20146 Hamburg, Germany, 1987. MPI Report 10. [263] R.A. Madden. Estimates of the natural variability of time averaged sea level pressure. Mon. Wea. Rev., 104:942–952, 1976. [264] R.A. Madden and P.R. Julian. Description of global-scale circulation cells in the tropics with 40–50 day period. J. Atmos. Sci., 24:1109–1123, 1972. [265] S. Manabe and K. Bryan. Climate calculations with a combined ocean-atmosphere model. J. Atmos. Sci., 26:786–789, 1969. [266] S. Manabe and R.J. Stouffer. Low frequency variability of surface air temperature in a 1000 year integration of a coupled ocean-atmosphere model. J. Climate, 9:376–393, 1996. [267] K.V. Mardia, J.T. Kent, and J.M. Bibby. Multivariate Analysis. Academic Press, London, 1979. [268] M.P. McCormick, L.W. Thomason, and C.R. Trepte. Atmospheric effects of the Mt. Pinatubo eruption. Nature, 373:399–404, February 1995. [269] N.A. McFarlane. The effect of orographically excited gravity wave drag on the general circulation of the lower stratosphere and troposphere. J. Atmos. Sci., 44:1775–1800, 1987. [270] N.A. McFarlane, G.J. Boer, J.-P. Blanchet, and  
M. Lazare. The Canadian Climate Centre second generation general circulation model and its equilibrium climate. J. Climate, 5:1013–1044, 1992. [271] M.D. McKay, W.J. Conover, and R.J. Beckman. A comparison of three methods for selecting values of input variables in the analysis of output from a computer code. Technometrics, 21:239–245, 1979. [272] W. Mendenhall, R.L. Scheaffer, and D.L. Wackerly. Mathematical Statistics with Applications. Duxbury Press, 1981. 686pp. [273] J. Michaelson. Cross-validation in statistical climate forecast models. J. Clim. Appl. Meteor., 26:1589–1600, 1987.

[274] P.W. Mielke, K.J. Berry, and G.W. Brier. Application of multi-response permutation procedures for examining seasonal changes in monthly mean sea-level pressure patterns. Mon. Wea. Rev., 109:120–126, 1981. [290] A. Navarra. Teleconnection patterns. In H. von Storch and A. Navarra, editors, Analysis of Climate Variability: Applications of Statistical Techniques, pages 215–225. Springer Verlag, 1995. [275] U. Mikolajewicz. Interne Variabilitat in einem ¨ stochastisch angetriebenen ozeanischen Zirkulationsmodell. Max-Planck-Institut fur¨ Meteorologie Examensarbeiten 10, 1991. [276] U. Mikolajewicz and E. Maier-Reimer. Internal secular variability in an OGCM. Climate Dynamics, 4:145–156, 1990. [277] U. Mikolajewicz, E. Maier-Reimer, and T. Barnett. Acoustic detection of greenhouse-induced climate changes in the presence of slow fluctuations of the thermohaline circulation. J. Phys. Oceano., 23:1099–1109, 1993. [278] A.J. Miller. Selection of subsets of regression variables (with discussion). J. R. Stat. Soc. Ann., 147:389–425, 1984. [279] J.F.B. Mitchell, T.J. Johns, J.M. Gregory, and S.F.B. Tett. Transient climate response to increasing sulphate aerosols and greenhouse gases. Nature, 376:501–504, 1995. [280] A.F. Mood and F.A. Graybill. Introduction to the Theory of Statistics. McGraw-Hill, second edition,  
1963. 443pp. [281] D.F. Morrison. Multivariate Statistical Methods. McGraw-Hill, 1976. 415pp. [282] R.J. Muirhead and C.M. Waternaux. Asymptotic distributions in canonical correlation analysis and other multivariate procedures for non-normal populations. Biometrika, 67:31–43, 1980. [283] A. Murphy, B.G. Brown, and Y.-S. Chen. Diagnostic verification and temperature forecasts. Weather and Forecasting, 4:485–501, 1989. [284] A. Murphy and H. Daan. Forecast evaluation. In  
A. Murphy and R.W. Katz, editors, Probability, Statistics, and Decision Making in the Atmospheric Sciences, pages 379–437. Westview Press, Boulder, London, 1985. [285] A. Murphy and E. S. Epstein. Skill scores and correlation coefficients in model verification. Mon. Wea. Rev., 117:572–581, 1989. [286] A. Murphy and R.L. Winkler. A general framework for forecast verification. Mon. Wea. Rev., 115:1329–1338, 1987. [287] H. Nakamura and J.M. Wallace. Skewness of low-frequency fluctuations in the tropospheric circulation during the Northern Hemisphere winter. J. Atmos. Sci., 48:1441–1448, 1991. [288] A. Navarra. Steady linear response to thermal forcing of an anomaly model with an asymmetric climatology.  
J. Atmos. Sci., 47:148–169, 1990. [289] A. Navarra. The development of Climate Research. In  
H. von Storch and A. Navarra, editors, Analysis of Climate Variability: Applications of Statistical Techniques, pages 3–9. Springer Verlag, 1995. [291] J.M. Nese. Systematic biases in manual observations of maximum and minimum temperature. J. Climate, 7:834–842, 1994. [292] N. Nicholls. A method for predicting Murray Valley Encephalitis in Southeast Australia using the Southern Oscillation. Aust. J. Exp. Biol. Med. Sci., 64:587–594, 1986. [293] N. Nicholls. The use of canonical correlation analysis to study teleconnections. Mon. Wea. Rev., 115:393–399, 1987. [294] N. Nicholls, G.V. Gruza, J. Jouzel, et al. Observed climate variability and change. In J.T. Houghton et al., editors, Climate Change 1995, pages 133–192. Cambridge University Press, 1996. [295] G. Nitsche, J.M. Wallace, and C. Kooperberg. Is there evidence of multiple equilibria in the planetary-wave amplitude? J. Atmos. Sci., 51:314–322, 1994. [296] G.R. North, T.L. Bell, R.F. Cahalan, and F.J. Moeng. Sampling errors in the estimation of empirical orthogonal functions. Mon. Wea. Rev., 110:699–706, 1982. [297] G.R. North, K.Y. Kim, and S.S.P. Shen. Detection of forced climate signals. Part I: Filter theory. J. Climate, 8:401–408, 1995. [298] Numerical Algorithms Group, 256 Banbury Road, Oxford OX2 7DE, UK. NAG Fortran Library. [299] M. Okamoto. An asymptotic expansion for the distribution of the linear discriminant function. Ann. Math. Stat., 34:1286–1301, 1963. [300] M. Okamoto. Correction to “An asymptotic expansion for the distribution of the linear discriminant function”. Ann. Math. Stat., 39:1358–1359, 1968. [301] N. Oreskes, K. Shrader-Frechette, and K. Beltz. Verification, validation, and confirmation of numerical models in earth sciences. Science, 263:641–646, 1994. [302] D.E. Parker, C.K. Folland, A. Bevan, M.N. Ward,  
M. Jackson, and K. Maskell. Marine surface data for analysis of climate fluctuations on interannual to century timescales. In D.G. Martinson, K. Bryan,  
M. Ghil, M.M. Hall, T.R. Karl, E.S. Sarachick,  
S. Sorooshian, and L.D. Talley, editors, Natural Climate Variability on Decade-to-Century Time Scales, pages 241–250 and figs. 222–228. National Academy Press, Washington (DC), 1995. National Research Council. [303] D.E. Parker, P.D. Jones, C.K. Folland, and A. Bevan. Interdecadal changes of surface temperature since the late nineteenth century. J. Geophys. Res., 99:14,373–14,399, 1994. [304] C.L. Parkinson, J.C. Comiso, H.J. Zwally, D.J. Cavalieri, P. Gloersen, and W.J. Campbell. Arctic Sea Ice, 1973–1976: Satellite passive-microwave observations. NASA Scientific and Technical Information Branch, 1987. [305] E. Parzen. Mathematical considerations in the estimation of spectra. Technometrics, 3:167–190, 1961.

[306] E. Parzen. Multiple time series modelling. In P.R. Krishnaiah, editor, Multivariate Analysis, volume 1, pages 389–409. Academic Press, 1969. [325] V.S. Pugachev. Probability Theory and Mathematical Statistics for Engineers. Pergamon Press, first edition,  
1984. 450pp. [307] E.S. Pearson and H.O. Hartley, editors. Biometrika Tables for Statisticians, volume 2. Biometrika Trust (University College), London, 1976. [308] E.S. Pearson and H.O. Hartley, editors. Biometrika Tables for Statisticians, volume 1. Biometrika Trust (University College), London, 1976. [309] K. Pearson. On lines and planes of closest fit to systems of points in space. Phil. Mag., 2:559–572, 1902. [310] J. Pedlosky. Geophysical Fluid Dynamics. Springer Verlag, 1987. 710pp. [311] J.P. Peixoto and A. H. Oort. Physics of Climate. American Institute of Physics, New York, 1992. 520pp. [312] S. Peng and J. Fyfe. The coupled patterns between Sea Level Pressure and Sea Surface Temperature in the Midlatitude North Atlantic. J. Climate, 9:1824–1839, 1996. [313] E.W. Peterson and L. Hasse. Did the Beaufort scale or the wind climate change? J. Phys. Oceano., 17:1071–1074, 1987. [326] M.H. Quenouille. Approximate tests of correlation in time series. J. R. Stat. Soc., B11:18–84, 1949. [327] U. Radok. Chance behaviour of skill score. Mon. Wea. Rev., 116:489–494, 1988 [328] A.E. Raftery. Bayesian model selection in social research (with discussion by A. Gelman, D.B. Rubin, and R.M. Hauser, and a rejoinder). In P.V. Marsden, editor, Social Methodology 1995, pages 111–196. Blackwells, 1996. [329] E.M. Rasmusson, P.A. Arkin, W.-Y. Chen, and J.B. Jalickee. Biennial variations in surface temperature over the United States as revealed by Singular Decomposition. Mon. Wea. Rev., 109:587–598, 1981. [330] E.M. Rasmusson and T. Carpenter. Variations in tropical SST and surface wind fields associated with the Southern Oscillation / El Nino. ˜ Mon. Wea. Rev., 110:354–384, 1982. [331] M.B. Richman. Rotation of principal components. Int.  
J. Climatology, 6:293–335, 1986. [314] E.J.G. Pitman. Significance tests which may be applied to samples from any populations. J.R. Statist. Soc., Suppl. 4:119–130, 1937. [315] E.J.G. Pitman. Significance tests which may be applied to samples from any populations: II. The correlation coefficient test. J.R. Statist. Soc., Suppl. 4:225–232, 1937. [332] G.H. Ross. Model output statistics using an updatable scheme. In 11th Conference on Probability and Statistics in Atmospheric Sciences: Oct. 1–5 (Monterey, California), pages 93–97. American Meteorological Society, Boston, Mass., 1989. [333] W.H. Ross. A peaks-over-threshold analysis of extreme wind speeds. Can. J. Statist., 15:328–337, 1987. [316] E.J.G. Pitman. Significance tests which may be applied to samples from any populations: III. The analysis of variance test. Biometrika, 29:322–335, 1937. [317] G. Plaut and R. Vautard. Spells of low-frequency oscillations and weather regimes over the Northern Hemisphere. J. Atmos. Sci., 51:210–236, 1994. [318] I. Polyak. Computational Statistics in Climatology. Oxford University Press, 1996. 358pp. [319] R.W. Pratt. The interpretation of space-time spectral quantities. J. Atmos. Sci., 32:1283–1300, 1976. [320] R.W. Preisendorfer and T.P. Barnett. Numerical model reality intercomparison tests using small sample statistics. J. Atmos. Sci., 40:1884–1896, 1983. [321] R.W. Preisendorfer, F.W. Zwiers, and T.P. Barnett. Foundations of principal component selection rules. In Scripps Institution of Oceanography Reference Series 81–4. Scripps Institution of Oceanography, La Jolla, California, 1982. 192pp. [322] W.H. Press, S.A. Teukolsky, W.T. Vetterling, and B.P. Flannery. Numerical Recipes. Cambridge University Press, second edition, 1992. 964pp. [323] M.B. Priestley. Spectral Analysis and Times Series. Vol. 1: Univariate Series. Vol. 2: Multivariate Series, Prediction and Control. Academic Press, London, 1981. [324] J.A. Pudykiewicz and A.P. Dastoor. On numerical simulation of the global distribution of sulfate aerosol produced by a large volcanic eruption. J. Climate, 8:464–473, 1995. [334] D.A. Rothrock. Ice thickness distribution — measurement and theory. In N. Untersteiner, editor, The Geophysics of Sea Ice, pages 551–575. Plenum Press, New York and London, 1986. [335] G. Roussas. A First Course in Mathematical Statistics. Addison-Wesley, 1973. 506pp [336] D.P. Rowell. Assessing Potential Seasonal Predictabilitu with an Ensemble of Multidecadal GCM Simulations. J. Climate, 11:109–120, 1998. [337] D.P. Rowell and F.W. Zwiers. Sources of atmospheric decadal variability over the globe, tropical Pacific, and southern North America. submitted, 1999. [338] J. Sansom and P.J. Thomson. Rainfall classification using breakpoint pluviograph data. J. Climate, 5:765–771, 1992. [339] B.D. Santer, J.E. Penner, T.M.L. Wigley, U. Cubasch, and P.D. Jones. Towards the detection and attribution of an anthropogenic effect on climate. Climate Dynamics, 12:77–100, 1995. [340] B.D. Santer, T.M.L. Wigley, T.P. Barnett, and  
E. Anyamba. Detection of climate change and attribution of causes. In J.T. Houghton et al., editors, Climate Change 1995, pages 407–444. Cambridge University Press, 1996. [341] R. Schnur, G. Schmitz, N. Grieger, and H. von Storch. Normal modes of the atmosphere as estimated by principal oscillation patterns and derived from quasi-geostrophic theory. J. Atmos. Sci., 50:2386–2400, 1993.

[342] G. A. F. Seber. Multivariate Observations. Wiley, New York, 1984. 686pp [343] F.M. Selten. An efficient description of the dynamics of barotropic flow. J. Atmos. Sci., 52:915–936, 1995. [344] F.M. Selten. Baroclinic Empirical Orthogonal Functions as basis functions in an atmospheric model.  
J. Atmos. Sci., 54:2099–2114, 1997. [345] F.M. Selten. A statistical closure of a low-order barotropic model. J. Atmos. Sci., 54:1085–1093, 1997. [346] A. Shabbar and A.G. Barnston. Skill of seasonal climate forecasts in canada using canonical correlation analysis. Mon. Wea. Rev., 124:2370–2385, 1996. [347] Sir N. Shaw. Manual of Meteorology. Volume II: Comparative Meteorology. Cambridge University Press, second edition, 1936. 472pp. [348] D.J. Shea, S.J. Worley, I.R. Stern, and T.J. Hoar. An introduction to atmospheric and oceanographic data. Technical report, NCAR/TN-404+IA, 1994. 132pp. [361] H.J. Thiebaux. Anisotropic correlation functions for ´ objective analysis. Mon. Wea. Rev., 104:994–1002, 1976. [362] H.J. Thiebaux and M.A. Pedder. ´ Spatial Objective Analysis: with Applications in Atmospheric Science. Academic Press, London, 1987. [363] H.J. Thiebaux and F.W. Zwiers. The interpretation and ´ estimation of effective sample sizes. J. Clim. Appl. Meteor., 23:800–811, 1984. [364] R.B. Thomas. The Old Farmer’s Almanac. Yankee Publishing Inc., 1995. 224pp. [365] R.M. Thorndike. Correlational Procedures for Research. Garnder Press, New York, 1978. [366] J.E. Tillman, N.C. Johnson, P. Guttorp, and D.B. Percival. The Martian annual atmospheric pressure cycle: years without great dust storms. J. Geophys. Res., E98:10,963–10,971, 1993. [367] H. Tong. Threshold models in non-linear time series analysis. Springer-Verlag, 1983. 323pp. [349] S.S. Shen, G.R. North, and K.-Y. Kim. Spectral approach to optimal estimation of the global average temperature. J. Climate, 7:1999–2007, 1994. [350] B.W. Silverman. Density Estimation for Statistics and Data Analysis. Chapman and Hall, London, 1986. [351] E. Slutsky. The summation of random causes as the source of cyclic processes. Econometrica, 5:105–146,  
1937. Originally in Russian: Problems in Economic Conditions, 3, 1927. [352] B.T. Smith et al. Matrix eigensystem routines—eispack guide. In Lecture Notes in Computer Science, volume 6. Springer Verlag, New York, second edition, 1976. [353] P. Speth and E. Kirk. A one-year study of power spectra in wavenumber-frequency domain. Beitr. Phys. Atmos., 54:186–206, 1981. [354] P. Speth and R.A. Madden. Space-time spectral analyses of Northern Hemisphere geopotential heights.  
J. Atmos. Sci., 40:1086–1100, 1983. [355] H.R. Stanski, L.J. Wilson, and W.R. Burrows. Survey of common verification methods in meteorology. Technical Report 8, World Weather Watch, World Meteorological Organization WMO/TD 358, 1990. [356] M.A. Stephens. Use of the Kolmogorov-Smirnov, Cramer-von Mises and related statistics without extensive tables. J. R. Stat. Soc., B32:115–122, 1970. [357] M.A. Stephens. Tests based on EDF statistics. In R.B. D’Agostino and M.A. Stephens, editors, Goodness-of-fit techniques, pages 97–193. Marcel Dekker, 1986. [358] W. Stern and K. Miyakoda. Feasibility of seasonal forecasts inferred from multiple GCM simulations. J. Climate, 8:1071–1085, 1995. [359] M.J. Stevens and G.R. North. Detection of the climate response to the solar cycle. J. Atmos. Sci., 53:2594–2608, 1996. [360] G. Swartz. Estimating the dimension of a model. Ann. Statist., 6:461–464, 1978. [368] K.E. Trenberth. Some effects of finite sample size and persistence on meteorological statistics. Part I: Autocorrelations. Mon. Wea. Rev., 112:2359–2368, 1984. [369] K.E. Trenberth. Persistence of daily geopotential heights over the Southern Hemisphere. Mon. Wea. Rev., 113:38–53, 1985. [370] K.E. Trenberth and J.G. Olson. ECMWF global analyses 1979-86: Circulation indices and data evaluation. Technical report, NCAR/TN-300+STR,  
1988. 94pp. [371] K.E. Trenberth and J.G. Olson. Evaluation of NMC global analysis 1979–1987. Technical report, NCAR/TN-299+STR, 1988. 82pp. [372] K.E. Trenberth and D.J. Shea. On the evolution of the Southern Oscillation. Mon. Wea. Rev., 115:3078–3096, 1987. [373] K.E. Trenberth and W.-T. K. Shin. Quasi-biennial fluctuations in sea level pressures over the Northern Hemisphere. Mon. Wea. Rev., 112:761–777, 1984. [374] J. Tukey. Bias and confidence in not quite large samples. Ann. Math. Stat., 29:614, 1958. [375] J.W. Tukey. Exploratory Data Analysis. Addison-Wesley, Reading (Mass.), 1977. 688pp. [376] D.E. Tyler. On the optimality of the simultaneous redundancy transformations. Psychometrika, 47:77–86, 1982. [377] D.A. Unger. Skill assessment strategies for screening regression predictions based on a small sample size. In 13th Conference on Probability and Statistics in the Atmospheric Sciences: Feb. 21–23, 1996, San. Fran., Cal., pages 260–267. Amer. Meteor. Soc., Boston, Mass., 1996. [378] T. van Andel. New views on an old planet. A history of global change. Cambridge University Press, second edition, 1994. 439pp. [379] H.M. van den Dool. A bias in skill in forcasts based on analogues and antilogues. J. Clim. Appl. Meteor., 26:1278–1281, 1987.

[380] R. Vautard. Patterns in time: SSA and MSSA. In  
H. von Storch and A. Navarra, editors, Analysis of Climate Variability: Applications of Statistical Techniques, pages 259–279. Springer Verlag, 1995. [381] R. Vautard, P. Yiou, and M. Ghil. Singular spectrum analysis: A toolkit for short, noisy chaotic signal. Physica D., 58:95–126, 1992. [382] R.G. Veryard and R.A. Ebdon. Fluctuations in tropical stratospheric winds. Meteor. Mag., 90:125–143, 1961. [397] H. von Storch, E. Roeckner, and U. Cubasch. Intercomparison of extended-range January simulation with General Circulation Models: Statistical assessment of ensemble properties. Beitr. Phys. Atmos., 58:477–497, 1985. [398] H. von Storch, D. Schriever, K. Arpe, G.W. Branstator,  
R. Legnani, and U. Ulbrich. Numerical experiments on the atmospheric response to cold equatorial conditions (“La Nina”) during northern summer. ˜ Global Atmos. Oc. System, 2:99–120, 1994. [383] L. Vincent. Technique for the identification of inhomogeneities in annual temperature series. J. Climate, 11:1094–1104, 1998. [384] H. von Storch. A remark on Chervin/Schneider’s algorithm to test significance of climate experiments with GCMs. J. Atmos. Sci., 39:187–189, 1982. [385] H. von Storch. An accidental result: The mean 1983 January 500 mb height field significantly different from its 1967–81 predecessors. Beitr. Phys. Atmos., 57:440–444, 1984. [386] H. von Storch. A statistical comparison with observations of control and El Nino simulations using ˜ the NCAR CCM. Beitr. Phys. Atmos., 60:464–477, 1987. [387] H. von Storch. Spatial patterns: EOFs and CCA. In  
H. von Storch and A. Navarra, editors, Analysis of Climate Variability: Applications of Statistical Techniques, pages 227–257. Springer Verlag, 1995. [388] H. von Storch and D. Baumhefner. Principal Oscillation Pattern Analysis of the tropical 30- to 60-days oscillation. Part II: The prediction of equatorial velocity potential and its skill. Climate Dynamics, 5:1–12, 1991. [389] H. von Storch, T. Bruns, I. Fischer-Bruns, and K.F. Hasselmann. Principal Oscillation Pattern analysis of the 30- to 60-day oscillation in a General Circulation Model equatorial troposphere. J. Geophys. Res., 93:11,022–11,036, 1988. [390] H. von Storch, S. Guss, and M. Heimann. ¨ Das Klimasystem und seine Modellierung. Eine Einfuru ng ¨ Springer Verlag, 1999. [391] H. von Storch and G. Hannoschock. Comment on ¨ “Empirical Orthogonal Function analysis of wind vectors over the tropical Pacific region”. Bull. Am. Meteor. Soc., 65:162, 1984. [392] H. von Storch and G. Hannoschock. Statistical aspects ¨ of estimated principal vectors (EOFs) based on small sample sizes. J. Clim. Appl. Meteor., 24:716–724, 1986. [393] H. von Storch and H.A Kruse. The extratropical atmospheric response to El Nino events - a multivariate ˜ significance analysis. Tellus, 37A:361–377, 1985. [394] H. von Storch, M. Latif, and J. Biercamp. Simulation of the Southern Oscillation in a general circulation model. Phil. Trans. R. Soc. Lond., A329:179–188, 1989. [399] H. von Storch and A. Smallegange. The phase of the 30- to 60-day oscillation and the genesis of tropical cyclones in the Western Pacific. Max-Planck-Institut fur Meteorologie, Bundesstrasse 55, 20146 Hamburg, ¨ Germany, 1991. MPI Report 64. [400] H. von Storch, U. Weese, and J. Xu. Simultaneous analysis of space-time variability: Principal Oscillation Patterns and Principal Interaction Patterns with applications to the Southern Oscillation. Z. Meteor., 40:99–104, 1990. [401] H. von Storch and J. Xu. Principal Oscillation Pattern Analysis of the tropical 30- to 60-day oscillation. Part I: Definition on an index and its prediction. Climate Dynamics, 4:175–190, 1990. [402] H. von Storch and E. Zorita. Aspects of the origin of Iberian drought. In Proceedings of the 15th Annual Diagnostics Workshop, Ashville N. Carolina. US Department of Commerce, 1992. [403] H. von Storch, E. Zorita, and U. Cubasch. Downscaling of global climate change estimates to regional scales: An application to Iberian rainfall in wintertime. J. Climate, 6:1161–1171, 1993. [404] H. von Storch and F.W. Zwiers. Recurrence analysis of climate sensitivity experiments. J. Climate, 1:157–171, 1988. [405] J. von Storch. Multivariate statistical modelling: POP model as a first order approximation. In H. von Storch and A. Navarra, editors, Analysis of Climate Variability: Applications of Statistical Techniques, pages 281–297. Springer Verlag, 1995. [406] H. Wackernagel. Multivariate Geostatistics. Springer Verlag, 1995. 256pp. [407] P. Wadhams, M.A. Lange, and S.F. Ackley. The ice thickness distribution across the Atlantic sector of the Antarctic Ocean in mid-winter. J. Geophys. Res., 92C:14,535–14,552, 1987. [408] J.M. Wallace and R.E. Dickinson. Empirical orthogonal representation of time series in the frequency domain. Part I: Theoretical considerations. J. Appl. Meteor., 11:887–892, 1972. [409] J.M. Wallace and D. Gutzler. Teleconnections in the geopotential height field during the Northern Hemisphere winter. Mon. Wea. Rev., 109:784–812, 1981. [395] H. von Storch and A. Navarra. Analysis of Climate Variability: Applications of Statistical Techniques. Springer Verlag, 1995. [396] H. von Storch and E. Roeckner. Methods for the verification of general circulation models applied to the Hamburg University GCM. Part I: Test of individual climate states. Mon. Wea. Rev., 111:1965–1976, 1983. [410] J.M. Wallace, G.-H. Lim, and M.L. Blackmon. Relationship between cyclone tracks, anticyclone tracks and baroclinic waveguides. J. Atmos. Sci., 45:439–462, 1988. [411] J.M. Wallace, C. Smith, and C.S. Bretherton. Singular value decomposition of sea-surface temperature and 500 mb height anomalies. J. Climate, 5:561–576, 1992.

[412] J.E. Walsh and D. Allen. Testing the Old Farmer’s Almanac. Weatherwise, 34:212–215, 1982. [413] D.-P. Wang and C.N.K. Mooers. Long coastal-trapped waves off the West Coast of the United States, Summer  
1973. J. Phys. Oceano., 7:856–864, 1977. [414] X.L. Wang and F.W. Zwiers. Interannual variability of precipitation in an ensemble of AMIP climate simulations conducted with the CCC GCMII. J. Climate, in press, 1999. [430] J. Xu. On the relationship between the stratospheric QBO and the tropospheric SO. J. Atmos. Sci., 49:725–734, 1992. [431] J. Xu. The joint normal modes of the atmosphere-ocean system observed from 1967 to 1986. J. Climate, 6:816–838, 1993. [432] J. Xu and H. von Storch. “Principal Oscillation Patterns”—prediction of the state of ENSO. J. Climate, 3:1316–1329, 1990. [415] M.N. Ward and C. Folland. Prediction of seasonal rainfall in the north Nordeste of Brazil using eigenvectors of sea-surface temperatures. Int. J. Climatology, 11:711–745, 1991. [416] W.E. Watt, editor. Hydrology of Floods in Canada: A Guide to Planning and Design, page 245. National Research Council Canada: Associate Committee on Hydrology, 1989. [417] B.C. Weare and J.N. Nasstrom. Examples of extended empirical orthogonal function analyses. Mon. Wea. Rev., 110:481–485, 1982. [418] A.W. Weaver and T.M.C. Hughes. Stability and variability of the thermohaline circulation and its link to climate. Trends in Phys. Ocean., 1:15–70, 1992. [419] R.O. Weber and R.A. Madden. Evidence of traveling external Rossby waves in the ECMWF analyses. J. Atmos. Sci., 50:2994–3007, 1993. [420] S. Weisberg. Applied Linear Regression. Wiley & Sons, New York, Chichester, Brisbane, Toronto, Singapore, second edition, 1985. [421] R. Weisse, U. Mikolajewicz, and E. Maier-Reimer. Decadal variability of the North Atlantic in an ocean general circulation model. J. Geophys. Res., 99C6:12,411–12,421, 1994. [422] N. Wiener. Time Series. The M.I.T. Press, Cambridge, Massachusetts, 1949. 163pp. [423] D.S. Wilks. Resampling Hypothesis Tests for Autocorrelated Fields. J. Climate, 10:65–82, 1997. [424] E.F. Wood, D.P. Lettenmaier, and V.G. Zartarian. A land-surface hydrology parameterization with subgrid variability for General Circulation Models. J. Geophys. Res., 97 D3:2717–2728, 1992. [433] K.-M. Xu and S.K. Krueger. Evaluation of cloudiness parameterizations using a cumulus ensemble model. Mon. Wea. Rev., 119:342–367, 1991. [434] K.-M. Xu and D.A. Randall. Development and evaluation of cloudiness parameterizations for use in climate models. J. Atmos. Sci., 53:3084–3102, 1996. [435] N. Yacowar. Weather element forecasts using rule based systems. In 11th Conference on Probability and Statistics in Atmospheric Sciences: Oct. 1–5 (Monterey, California), pages 75–83. American Meteorological Society, Boston (Mass.), 1989. [436] J. Zhang and T.J. Crowley. Historical climate records in China and reconstruction of past climates. J. Climate, 2:833–849, 1989. [437] E. Zheng, R.E. Basher, and C.S. Thompson. Trend detection in regional-mean temperature series: maximum, minimum, mean, diurnal range and SST. J. Climate, 10:317–326, 1997. [438] E. Zorita, V. Kharin, and H. von Storch. The atmospheric circulation and sea surface temperature in the North Atlantic area in winter: Their interaction and relevance for Iberian precipitation. J. Climate, 5:1097–1108, 1992. [439] F.W. Zwiers. Case studies in data analysis, no. 3. Can.  
J. Statist., 13:83–108, 1985. [440] F.W. Zwiers. A potential predictability study conducted with an atmospheric general circulation model. Mon. Wea. Rev., 115:2957–2974, 1987. [441] F.W. Zwiers. Aspects of the statistical analysis of climate experiments with multiple integrations. Technical Report 18, Max-Planck-Institut fur¨ Meteorologie Report, Max-Planck-Institut fur¨ Meteorologie, Bundesstrasse 55, 20146 Hamburg, Germany, 1988. [425] S.D. Woodruff, R.H. Slutz, R.L. Jenne, and P.M. Steuer. A comprehensive ocean-atmosphere data set. Bull. Am. Meteor. Soc., 68:1239–1250, 1987. [442] F.W. Zwiers. The effect of serial correlation on statistical inferences made with resampling procedures.  
J. Climate, 3:1452–1461, 1991. [426] P.B. Wright. On the relationship between indices of the Southern Oscillation. Mon. Wea. Rev., 112:1913–1919, 1984. [443] F.W. Zwiers. Simulation of the Asian Summer Monsoon with the CCC GCM-1. J. Climate, 6:470–486, 1993. [427] P.B. Wright. The Southern Oscillation — An ocean-atmosphere feedback system. Bull. Am. Meteor. Soc., 66:398–412, 1985. [428] K. Wyrtki. Sea level rise: The facts and the future. Pacific Science, 44:1–16, 1990. [429] J. Xu. Analysis and prediction of the El Nino Southern ˜ Oscillation phenomenon using Principal Oscillation Pattern Analysis. Max-Planck-Institut fur Meteorologie ¨ Examensarbeiten 4, 1990. [444] F.W. Zwiers. Interannual variability and predictability in an ensemble of AMIP climate simulations conducted with the CCC GCMII. Climate Dynamics, 12:825–847, 1996. [445] F.W. Zwiers. Climate Change Detection: A review of Techniques and Applications. In H. von Storch and E. Raschke and G. Floser, ed itors, ¨ Anthropogenic Climate Change. Proceedings of the First GKSS Spring School on Environmental Research. Springer Verlag, 1999. 44pp.

[446] F.W. Zwiers and G.J. Boer. A comparison of climates simulated by a general circulation model when run in the annual cycle and perpetual modes. Mon. Wea. Rev., 115:2626–2644, 1987. [447] F.W. Zwiers and K. Hamilton. Simulation of Solar Tides in the Canadian Climate Centre General Circulation Model. J. Geophys. Res., 91D:11,877–11,896, 1986. [448] F.W. Zwiers and V. Kharin. Changes in the extremes of the climate simulated by the CCC GCMII under CO2 doubling. J. Climate, 11:2200–2222, 1998. [449] F.W. Zwiers and V. Kharin. Intercomparison of annual variability and potential predictability: An AMIP diagnostic subproject. Climate Dynamics, 14:517–528, 1998. [450] F.W. Zwiers and W.H. Ross. An alternative approach to the extreme value analysis of rainfall data. Atmosphere-Ocean, 29:437–461, 1991. [451] F.W. Zwiers and S.S. Shen. Errors in Estimating Spherical Harmonic Coefficients from Partially Sampled GCM Output. Climate Dynamics, 13:703–716, 1997. [452] F.W. Zwiers and H. von Storch. Multivariate recurrence analysis. J. Climate, 2:1538–1553, 1989. [453] F.W. Zwiers and H. von Storch. Regime dependent auto-regressive time series modelling of the Southern Oscillation. J. Climate, 3:1347–1363, 1990. [454] F.W. Zwiers and H. von Storch. Taking serial correlation into account in tests of the mean. J. Climate, 8:336–351, 1995.
