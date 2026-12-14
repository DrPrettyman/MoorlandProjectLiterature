---
key: north1982mwr
title: "Sampling Errors in the Estimation of Empirical Orthogonal Functions"
doi: 10.1175/1520-0493(1982)110<0699:seiteo>2.0.co;2
file_version: "Scanned copy (no text layer); text is OCR"
original_file: "north1982.pdf"
extracted_with: "marker-pdf, version 2.2.1 (--mode fast), 8s"
extracted: 2026-12-14
---
## Sampling Errors in the Estimation of Empirical Orthogonal Functions

## Gerald R. North, Thomas L. Bell and Robert F. Cahalan

Goddard Laboratory for Atmospheric Sciences, NASA/Goddard Space Flight Center, Greenbelt, MD 20771

Fanthune J. Moeng

Applied Research Corporation, Landover, MD 20771 and Goddard Laboratory for Atmospheric Sciences,

NASA/Goddard Space Flight Center, Greenbelt, MD 20771

(Manuscript received 23 November 1981, in final form 5 April 1982)

## ABSTRACT

Empirical Orthogonal Functions (EOF's), eigenvectors of the spatial cross-covariance matrix of a meteorological field, are reviewed with special attention given to the necessary weighting factors for gridded data and the sampling errors incurred when too small a sample is available. The geographical shape of an EOF shows large intersample variability when its associated eigenvalue is "close" to a neighboring one. A rule of thumb indicating when an EOF is likely to be subject to large sampling fluctuations is presented. An explicit example, based on the statistics of the 500 mb geopotential height field, displays large intersample variability in the EOF’s for sample sizes of a few hundred independent realizations, a size seldom exceeded by meteorological data sets.

## 1. Introduction

Climate may be defined as the multivariate, multiple-time probability distribution of states of the ocean-ice-atmosphere system. A primary goal in modern climatology is the measurement and understanding of the parameters describing the stationary probability distribution. Secular changes in these parameters are of interest since they constitute a measure of climatic change. The task of determining the parameters is not easy since the natural variability of the climate system can lead to large sampling errors in estimates of properties of the parent distribution, Many climate variables have long time scales so that even a very long record may contain only a few statistically independent samples. For example, while the time between independent samples for estimating the mean of the 500 mb geopotential height field at a point is between 6 and 10 days, for sea-surface temperatures this time may be up to several months. The independent sampling time depends upon the parameter being estimated and the statistical model used for the variable in the estimation procedure (Leith, 1973; Jones, 1975).

Since their introduction in meteorology (Obukhov, 1947; Lorenz, 1956; Kutzbach, 1967), empirical orthogonal functions (EOF’s) or principal components have become very popular as a convenient means of representing climatological fields. The EOF’s are defined as the eigenvectors of the cross-covariance matrix between grid points. The eigenvectors are lin-

ear combinations of the individual station data with weights chosen so that the sums are uncorrelated with each other. These weights for the various stations can be represented as a contour map. EOF’s (the weights) are a property of the parent probability distribution of the climate; hence, their forms are of great interest. We cannot know the exact EOF’s for climate but must be satisfied with estimates of them based upon a finite number of independent realizations of the instantaneous state of the field. The purpose of this paper is to provide an estimate of the sampling errors encountered in some common climatological applications. While much of the underlying theory exists in the statistical literature (e.g., Girschick, 1939; Anderson, 1963), it is usually not in a form convenient to the climatologist. We were guided by some earlier applied studies by Preisendorfer and Barnett (1977) and Buell (1979).

The outline of the paper is as follows: Section 2 introduces EOF’s for continuous stochastic fields and establishes notation. Section 3 makes use of linear algebra to estimate the first-order perturbation of eigenvalues and eigenvectors of the covariance matrix due to sampling errors. Section 4 provides a numerical example of how a homogeneous field with parameters comparable to those encountered in meteorology generates rather large intersample variability even with a population of a few hundred. Conclusions and a "rule of thumb" are presented in the last section.

## 2. Empirical orthogonal functions

In this section we define empirical orthogonal functions (EOF’s), establish notation, and recall some properties of EOF’s. We shall be examining a sequence of fields, each example or realization of which is a continuous function in space. The sequence may be constructed from a single field which evolves in time. If the correlation of the field with itself at a later time becomes small for long enough time intervals, then independent realizations may be obtained by choosing them at sufficiently long intervals. Just how long these intervals must be is often difficult to determine in advance since different spatial scales frequently have different autocorrelation times. We assume here that a long enough interval between realizations is used and that all realizations are independent. Measurement and analysis errors are ignored here although in practice they can be significant, we intend to study this additional effect in a later paper. The fluctuations from one realization to the next are just the natural variations of the field. By examining enough realizations and assuming the time series to be stationary (i.e., ignoring seasonal and secular trends) we can learn as much as we please about the probability distribution underlying the process. In this section we discuss the EOF’s for such a process. By considering continuous fields first, a natural choice of the weighting of data at discrete grid points can be formulated.

Consider a meteorological field T(r) defined at the point r on a two-dimensional domain (the arguments given here are easily generalized to 3 dimensions). It will be assumed that the mean of T(r) has been subtracted out so that (T(r)) = 0, where the angular brackets denote ensemble average or expectation value. The covariance of the field between any two points  $\mathbf { r }$  and  $\mathbf { r } '$  may be defined

$$\gamma ( \mathbf { r } , \mathbf { r } ^ { \prime } ) = \langle T ( \mathbf { r } ) T ( \mathbf { r } ^ { \prime } ) \rangle$$

Principle components or EOF’s are ordinarily defined as the eigenvectors of a finite-dimensional covariance matrix, but since the covariance matrix here is a continuous function of two vector variables it is more natural to consider y(r, r’) as the kernel of an integral equation eigenvalue problem. The formalism is often referred to as the Karhunen-Loève expansion of T, and the basis functions or EOF’s are the eigenfunctions of the integral equation

. , r = a(e). (2)

where A is the area of the domain, \lambda\_n is the eigenvalue associated with the eigenfunction \_{„(r), and \alpha is an integer index. The integral extends over the finite domain of interest. It is obvious that EOF shapes will depend upon the geometry of the domain.

Since the covariance y is bounded, continuous and symmetric in its arguments, several properties of the system follow (Courant and Hilbert, 1953):

1) The eigenvalues are positive and discrete, although some eigenfunctions may have the same eigenvalue (degeneracy). In general there will be infinitely many.

2) The functions \phi{„(r) may be normalized so that they form an orthonormal set:

3) The functions \_„(r) are a complete set:

2 (1), (1) = (x). (4)

It follows from (3) and (4) that each realization of the field T(r) can be expanded into an infinite series of the \_„(r)

where 70 - 27.0.0. 7. - 3 , 0. (5) (6)

Each realization of the field T(r) is represented via (6) by a set of mode amplitudes T\_{n, \alpha = 1, 2, . . . The statistics of T(r) require that the T\_n have a probability distribution satisfying

Tn) = 0 and  $\langle T _ \alpha T _ \beta \rangle = \lambda _ \alpha \delta _ { \alpha \beta } ,$  - (7) i.c., the different components of the series (5) are uncorrelated with each other and the variance of the mode \alpha is just the eigenvalue \lambda n associated with mode «. Generating random fields using Eqs. (5) and (7) can be useful for many different purposes such as that of stochastic modeling (see North and Cahalan, (1) 1981) or that of estimating sampling errors as in Section 3 of this paper.

It can be shown directly from (5) and (7) that the variance of the field at a point is

(T) - 2 ( (8) and the average variance integrated over the domain is  $\frac { 1 } { A } \int _ A \sqrt { T ( \mathbf { r } ) ^ 2 } d \mathbf { r } = \sum _ { m = 1 } ^ m \lambda _ m . \quad ( 9 )$ 

Because of Eq. (9) we may think of \_n as the portion of total variance "explained” by the EOF ().

It is convenient to label the eigenfunctions so that the eigenvalues are in descending order, i.e.,

$$\lambda _ 1 > \lambda _ 2 > \lambda _ 3 \cdots ,$$

(10)

We can then consider truncating the sequence at some level n by retaining only the first n terms in the

formulas (5), (8) and (9). By the ordering (10) we are assured of keeping the largest contributors to the total variance (9). The property of EOF’s which makes them special is that they are the optimum set of basis functions for a given truncation n. That is, for a given n no other basis set can explain more of the average variance, i.e., generate a larger subsum approximating (9). The proof of this theorem can be found in various forms in the literature (e.g., Lorenz, 1956; Davis, 1976).

In practice we never have continuous measurements of T(r) at each point r but must be satisfied with a finite and sometimes irregularly spaced discrete grid of m points in the domain A. If it is our aim to learn about the intrinsic EOF’s \phi{„(r), independent of the grid, we must find an appropriate scaling which eliminates the geometrical effects of grid spacing. The integral equation (2) may be approximated by the finite sum

where ri, i = 1, 2.., m are the sequence of m individual grid points and (Δ4), is an area element containing the point r\_i. The shapes of the elements might for example be chosen as polygons. Multiplying (11) through by (\Delta A4), 2 allows us to define a new symmetric matrix and the associated finite-dimensional eigenvalue problem (Buell, 1971, 1978) 2 1A - ኢዲ0.

where

$$\Gamma _ { i j } = ( \Delta A ) _ i ^ { 1 / 2 } \gamma ( \mathbf { r } _ i , \mathbf { r } _ j ) ( \Delta A ) _ j ^ { 1 / 2 } / A ,$$

Although the metric factors (\Delta4), 12 enter the definitions of \_\_ and \_ (i), they do not affect the scaling of the eigenvalues \lambda„. Hence, the eigenvalues computed from (12) are approximations to the first few eigenvalues of the continuous field EOF's. Approximations to the true continuous EOF’s can be obtained by solving (14) for \_„(ri). Note that the resulting EOF shapes and eigenvalues \_n will be different from the true EOF shapes and eigenvalues unless the metric factor is included. In what follows we shall see that the sampling errors incurred in estimating EOF’s depend strongly upon the spectrum of eigenvalues. Since we want to estimate the EOF’s and eigenvalues characterizing the true field independent of the station or grid point locations it is important that we have an idea about the spacing of the true eigenvalues. The metric factor introduced here insures that we at least have an approximation to the true eigenvalues which in principle becomes exact for a large enough number of grid points. In an actual case one should be sure that the spacing of grid points is smaller than an autocorrelation

length for the field; otherwise important contributions to the variance at smaller scales will be lost and the result will include a kind of aliasing error in the retained modes. For a further discussion of this point we recommend the article by Buell (1978).

Before turning to the sampling problem we wish to mention a few peculiarities connected with the physical interpretation of EOF’s for real physical fields. An obvious difficulty arises in physically interpreting an EOF if it is not even well-defined intrinsically. This can happen for instance if two or more EOF’s have the same eigenvalue. It is easily demonstrated that any linear combination of the members of the degenerate multiplet is also an EOF with the same eigenvalue. Hence, in the case of a degenerate multiplet one can choose a continuous range of linear combinations which will all satisfy the Karhunen-Loève Equation (2) and which are indistinguishable in terms of their contribution to the average variance (9). This ambiguity for degenerate multiplets is central to understanding the sampling theory in this paper. Such degeneracies often arise from a symmetry in the problem but they can be present for no apparent reason (accidental degeneracy).

There are a few cases in which the EOF’s can be found analytically and since these are instructive as well as useful we mention a few here:

1) Rotational invariance of statistics on the sphere (Obukhov, 1947; North and Cahalan, 1981) leads (12) to the spherical harmonics as EOF’s. Similarly on the circle the EOF’s are the sine and cosine Fourier basis.

(13) 2) Translational invariance on the infinite line leads to the Fourier integral representation and is (14) the foundation of spectral analysis of stationary time series (Papoulis, 1965).

3) Linear mechanical systems such as a drum head observed at a fixed interval after evolving from random initial conditions lead to the normal modes as the EOF’s (North, 1982).1

## 3. Perturbation of EOF’s by sampling errors

The EOF’s of a stochastic field are a property of the underlying multi-dimensional probability distribution. Any estimate of the EOF’s from a finite number of realizations will be subject to sampling errors. It is obviously important to establish some estimate of the sampling errors involved before interpreting sample EOF’s. In this section we present an estimate of the errors which is first order in (N^{-1)1/2 , where N is the number of realizations. From this error es-

1 Preisendorfer has also found examples of linear mechanical systems whose EOF’s can be found. The work is described in "Principal Components and the Motions of Simple Dynamical Systems," Scripps Institution of Oceanography. Reference Series, 79-11, April, 1979.

timate we derive a rule of thumb determining whether a sample EOF is expected to be a faithful representation of the true EOF.

The familiar methods of linear analysis can be used to estimate the shifts in eigenvectors and eigenvalues when the covariance matrix they are derived from has added to it a small symmetric perturbation matrix (Mathews and Walker, 1965; Anderson, 1963). Let the ij element of the exact m gridpoint covariance matrix be \_ij. (We use the discrete index notation in this section for convenience; we use Greek letters for population quantities and Latin letters for sample quantities.) We denote the exact eigenvectors of I by \Phi\_n, corresponding to eigenvalues „\alpha = 1, 2 •• • m. The eigenvalue equation is

-

In practice one has only an estimate of \_i. In fact we may write

$$S _ { i j } = \Gamma _ { i j } + \epsilon V _ { i j } \, ,$$

where for a particular sample of N realizations, S\_ij is the (symmetric) sample covariance matrix, \epsilon V\_i represents the sampling error with \epsilon a parameter of order (2/N) 1/2 , and Vij is of the order of

$$V _ { i j } \approx [ ( \Gamma _ { u } \Gamma _ { j j } + \Gamma _ { i j } ^ 2 ) / 2 ] ^ { 1 / 2 } .$$

These last statements come from the standard error of a covariance between Gaussian random variables.

From the sample covariances S\_ij one can determine sample eigenvectors  $f _ { \alpha }$  and eigenvalues  $l _ { \alpha }$  by solving

-

We wish to know how the sample eigenvectors f\_„(i) and eigenvalues In differ from the exact ones \Phi\_{„(i) and \lambda„. We use the standard method of expanding all perturbed quantities into m power series in the small parameter e:

where we have again used the inner product notation introduced in (22).

We proceed now to find simple practical approximations to these first-order quantities to facilitate their use. First note the qualitative difference between the two expressions: At this order the shift in eigenvector depends strongly upon the spacing of eigenvalues, whereas the shift of eigenvalues does not.

We shall be content with the first-order corrections in this paper, although equations for higher orders can be developed (Anderson, 1963). Such a crude estimate should be sufficient in many climatological applications. After inserting the expansions (19) and (20) into (18) and collecting the coefficients of the various powers of \epsilon, we may make use of the orthogonality of the f\_„(i) to arrive at the first-order estimates

$$l _ \alpha ^ { ( 1 ) } = \sum _ i \Phi _ \alpha ( i ) V _ i \Phi _ \alpha ( j ) ,$$

= (\_n,V\_n),

To first order the shift in eigenvalue \_n is given by  $\delta \lambda _ \alpha \equiv \epsilon l _ \alpha ^ { ( 1 ) } \approx \lambda _ \alpha ( 2 / N ) ^ { 1 / 2 } , \quad ( 2 4 )$ 

where we have estimated the inner product (22) by (15) „ and \epsilon by (2/N)1/2 based upon (17). The difference denominators in (23) largely determine whether 5\Phi\_4 is large. If no other eigenvalue is close to \lambda\_{n the error is very small for f„. On the other hand, if an- (16) other eigenvalue \lambda\_„ is very close to \lambda\_{n} then we can expect the term  $\beta = \alpha '$  to dominate the sum in (23) and we obtain the estimate

.0 - 4,0 = (2/N) ಸ್ಥ 40. (25) (17) where n is the spacing n - a, and we have ess timated the inner product in (23) by \lambda„. Making use of (24) we may write

4.0 = 0. (20

the latter in an inner product notation, and

In other words if the sampling error in the eigenvalue (18) is comparable to the distance to a nearby eigenvalue, then the sampling errors in the EOF will be comparable to the "nearby" EOF. The instability due to sampling when the eigenvalues are closely spaced is, of course, implicit in the statistical literature cited earlier (Anderson, 1963).

A physical interpretation of this result is immediately apparent. If the sampling error in eigenvalue (19) is comparable to the spacing, a kind of "effective (20) degeneracy" occurs. We have already seen that degeneracy leads to an intrinsic ambiguity in defining the EOF, since any linear combination of the possible eigenvectors in the multiplet (subspace) is also an eigenvector. But even if no degeneracy actually exists, some eigenvalues may be close enough to each other that sampling errors lead to an effective degeneracy and mixing occurs. That is, a particular sample will lead to one linear combination and another sample may pick out a drastically different linear combination of the nearby eigenvectors. The re- (21) sult is wildly differing patterns from one sample to the next.

(22) The derivation of formulas (22) and (23) does not hold if there is degeneracy in the unperturbed case. In this case it is clear that one must choose the un-

perturbed degenerate eigenvectors carefully to avoid the singularity in the sum (23). This can be done in practice but need not concern us here, since the qualitative effects are clear from the discussion above.

In the next section we present a numerical example that illustrates the preceding formal discussion.

## 4. Numerical example

In this section we illustrate the sampling error problem by considering a numerical example with a statistical structure reasonably close to a climatological field. Although we use statistics derived from the statistics of the 500 mb geopotential height field, the calculations are not to be construed as a theory or empirical study of the EOF’s of the 500 mb height field.

We shall construct a Karhunen-Loève expansion to generate independent realizations of a stochastic field having homogeneous statistics on the sphere. As noted in Section 2, this can be accomplished by using the complex spherical harmonics as a basis set

$$F ( \hat { \mathbf { r } } ) = \sum _ { i = 0 } ^ { \infty } \sum _ { i = 1 } ^ { \infty } f _ { i m } Y _ i ^ m ( \hat { \mathbf { r } } ) ,$$

where the radial unit vector f denotes position on the sphere. The spherical harmonics are standard Y\_"(f) = Nim P (sine e me , P are the associated Legendre polynomials,  $\theta$  latitude,  $\phi$  longitude and the  $N _ { l m }$  = N\_{1\_m} are real constants chosen so that the spherical harmonics have unit normalization: f d\Omega|Y\_{t m2 = 1. The f\_tm}\$ are random complex variables constrained by the realness of F(t) to satisfy fi{n}=f\_1\_m (asterisks denote complex conjugation). It can be shown (for details see North and Cahalan, 1981; North et al., 1982) that the f\_im} are to be drawn from a probability distribution such that (f\_{im}) = 0 and

We have normalized the spectrum  $\sigma _ { l } ^ { 2 }$  to give unit variance at each point while the wavenumber dependence is at our discretion. For the purposes of this example we have chosen the spherical wavenumber dependence shown in Fig. 1. The spectrum is similar to the one exhibited by the 500 mb geopotential height field in midlatitudes (North et al., 1982). Although we could study sampling errors for the Y,"(f) by looking at sample estimates of the covariance of F(f) over the whole sphere, to create a situation more common to empirical studies we have restricted the data to a rectangular patch on the sphere of dimensions 20–60°N in latitude and 100° of width in longitude. Such a domain is large enough to be of interest climatologically and is typical of a regional study. We shall examine the EOF’s of the field F(f) generated by (27) restricted to the patch. The EOF’s in this case are not the spherical harmonics but an orthonormal set defined only on the

1.0

0

0.

20

FIG. 1. Standard deviation spectrum of spherical harmonic components of the random field used in covering the sphere for the numerical example of Section 4. The field is defined by (27) and (28).

patch and satisfying (2) with the integral so restricted.

The patch (20–60°N and 100° longitude) is represented by a grid of 189 points. In our computations we have omitted the area metric factors in the covariance matrix (13), hence we must caution the (28) reader again about relating the results directly to the 500 mb surface. The results we obtain satisfactorily illustrate the sampling theory.

The exact covariance matrix can be computed from the exact covariance statistics with the formula (27) and (28) for the grid points on the patch. After this is done the exact eigenvectors may be computed numerically. Fig. 2 shows coarse contour maps of the first four EOF’s for this field. Note that the EOF’s are left-right symmetric (because of the left-right symmetry of the patch) but not up-down symmetric because of the spherical geometry. Also shown above each pattern is the corresponding eigenvalue \lambda m. It is especially noteworthy that  $( \lambda _ { 3 } - \lambda _ { 4 } ) / \lambda _ { 3 } \approx 0 . 0 2$  is small compared to the other separations. A sample covariance matrix can be computed from a collection of N realizations of the field on the patch, leading to a set of sample EOF’s. Figs., 3a-c show the first four sample EOF’s from three experiments, each experiment having N = 300 realizations. Evidently the six sets of sample EOF’s vary considerably from

FIG. 2. The first four exact EOF patterns for the field (27) restricted to a patch on the sphere (20 to 60°N and 100° of width in longitude). The number above each contour map is the exact eigenvalue associated with the corresponding EOF pattern.

each other and from the exact EOF’s in Fig. 2. For N = 300 we can estimate from (24) that the sampling error in the first four eigenvalues is typically about  $1 2 ( 2 / 3 0 0 ) ^ { 1 / 2 } = 0 . 9 8 \, \mathrm { ~ o r ~ }$ 

$$\delta \lambda \approx 1 . 0 , \quad N = 3 0 0 .$$

In Fig. 4 we illustrate schematically the spacing of eigenvalues with error bars indicative of the sampling error ±\lambda. To the extent that the large N treatment of the statistics is valid, sample eigenvalues should lie within the error bars ~68% of the time. Fig. 4 also shows the error bars for N = 1000, and

a corresponding group of N = 1000 sample EOF’s are mapped in Fig. 5a, b, c. As can be seen in Fig. 4 the sampling errors in this case are smaller than the spacing for \alpha = 1 and 2 but still larger than the spacing for \alpha = 3 and 4. This is reflected in the sample EOF’s of Fig. 5. In fact many thousands of realizations would be necessary to resolve the EOF’s for  $\alpha = 3$  and 4.

## 5. Conclusions

In this paper we have reviewed some properties of EOF’s, shown how they may be computed from grid point information, and used standard linear analysis to estimate sampling errors. The discussion has focussed on the application to climatology where the EOF’s are considered to be a manifestation of the parent probability distribution. Any secular changes in time of the EOF’s would indicate climatic change. Unfortunately, the problem of detecting such a change is complicated by the sampling errors incurred in estimating the shapes of the EOF's. We suggest a rule of thumb for estimating the sampling errors. The rule is simply that if the sampling error of a particular eigenvalue \lambda[ô\lambda~ \lambda(2/N)/2] is comparable to or larger than the spacing between \lambda and a neighboring eigenvalue, then the sampling errors for the EOF associated with \lambda will be comparable to the size of the neighboring EOF. The interpretation is that if a group of true eigenvalues lie within one or two ô\lambda of each other, then they form an “effectively degenerate multiplet,” and sample eigenvectors are a random mixture of the true eigenvectors. The ambiguity in choosing the proper linear combination within the multiplet leads to enhanced sampling error.

The example shown in this paper suggests that in many cases of climatological interest the sampling errors are unacceptably large for samples of a few hundred independent realizations. In fact, depending upon the spectrum of eigenvalues thousands of realizations may be necessary even to resolve the correct number of maxima and minima for the EOF’s. Each EOF will have different sampling requirements depending upon the nearness of neighboring eigenvalues. Wallace and Gutzler (1981) provide another example of the variability of EOF patterns from one sample to another in their investigation of EOF’s for the Northern Hemisphere wintertime geopotential height field. The rule of thumb described here indicates that the first two pairs of EOF’s derived from the record available to them are likely to be mixed by sampling fluctuations, and this is borne out in their analysis of a similar but independent record.

Of course, in many applications one EOF will stand out, accounting for a large part of the variance. Such "stand out" EOF’s will have small sampling errors (Δ\lambda large, ô\lambda small) and often can be related to some physical inhomogeneity in the problem. We

FIG. 3a, b, c. The columns are three separate N = 300 sample estimates of the exact EOF’s shown in Fig. 2. Above each sample EOF is the corresponding sample eigenvalue. Note that the intersample variability is so large that the true patterns are scarcely recognizable.

have examined some cases (not discussed here) of this type with an "island” in the patch contributing enhanced variability within its borders. Our rule of thumb worked as expected with a stand-out EOF showing small sampling errors but the others showing errors in accord with the rule.

We should note that often one is not especially interested in the shapes of the EOF’s per se. In many applications one may wish only to have a convenient basis set for representing data. The sample EOF’s still form a complete basis set and a subsum may account for about as much variance as the corresponding subsum of true EOF’s. The problem focussed upon in this paper occurs when near multiplets get mixed by sampling error. So long as all of the mixed multiplet members are included there is no special problem in representing data at the same level of fit. However, in choosing the point of truncation, one should take care that it does not fall in the middle of an "effective multiplet" created by the sampling problem, since there is no justification for choosing to keep part of the multiplet and discarding the rest. Other than this, the rule of thumb unfortunately provides no guidance in selecting a truncation point

| 13.   |       |        | RUE SENVALUE |
|-------|-------|--------|--------------|
| 12.0  |       |        |              |
| 11    |       |        |              |
| 10.0  |       |        |              |
| 9.0 - | N=300 | N=1000 |              |

FIG. 4. Schematic diagram of the first four eigenvalues „ corresponding to the exact patterns of Fig. 2. The error bars represent the standard error (one standard deviation error due to sampling) for each eigenvalue. For N = 300 (left) the standard error is comparable to or larger than the eigenvalue spacing for all four eigenvalues, whereas for  $N = 1 0 0 0$  (right)  $\lambda _ 1$  and  $\lambda _ 2$  are resolved but  $\lambda _ 3$  and  $\lambda _ 4$  still are close compared to the sampling error.

1.24

337

for using a subset of EOF’s to represent a large data set efficiently. Additional assumptions about the nature of the “noise” in the data must be made. Acknowledgments. We are grateful to C. E. Buell and R. D. Preisendorfer for their helpful suggestions for improving the manuscript.

REFERENCES Anderson, T. W., 1963: Asymptotic theory for principal component analysis. Ann. Math. Stat., 34, 122–148. Buell, C. E., 1971: Integral equation representation for factor analysis. J. Atmos. Sci., 28, 1502–1505. —, 1978: The number of significant proper functions of twodimensional fields. J. Appl. Meteor., 17, 717-722. —, 1979: On the physical interpretation of empirical orthogonal functions. Preprints 6th Conf. on Probability and Statistics in Atmospheric Sciences, Banff, Amer. Meteor. Soc., 112- 117. Courant, R., and D. Hilbert, 1953: Methods of Mathematical Physics, Vol. 1. Interscience, 560 pp. Davis, R. E., 1976: Predictability of sea surface temperature and sea level pressure anomalies over the North Pacific Ocean.  
J. Phys. Oceanogr., 6, 249–266. Girshick, M. A., 1939: On the sampling theory of roots of determinantal equations. Ann. Math. Stat., 10, 203–224. Jones, R. H., 1975: Estimating the variance of time averages. J. Appl. Meteor. , 14 , 159-163. Kutzbach, J., 1967: Empirical eigenvectors of sea level pressure, surface temperature, and precipitation complexes over North America. J. Appl. Meteor., 6, 791–802. Leith, C. E., 1973: The standard error of time-average estimates of climatic means. J. Appl. Meteor. , 12, 1066–1069. Lorenz, E. N., 1956: Empirical orthogonal functions and statistical weather prediction. Sci. Rep. No. 1, Statist. Forecasting Proj., Dept. Meteor., MIT, 49 pp. Mathews, J. and R. L. Walker, 1965: Mathematical Methods of Physics. W. A. Benjamin, 475 pp. North, G. R., 1982: Empirical orthogonal functions and normal modes. To appear in Amer. J. Phys. –, and R. F. Cahalan, 1981: Predictability in a solvable stochastic climate model. J. Atmos. Sci., 38, 504–513. —, F. J. Moeng, T. L. Bell and R. F. Cahalan, 1982: The latitude dependence of the variance of zonally averaged quantities. Mon. Wea. Rev., 110, 319-326. Obukhov, A. M., 1947: Statistically homogeneous fields on a sphere. Usp. Mat. Nauk, 2, 196–198. Papoulis, A., 1965: Probability, Random Variables, and Stochastic Processes. McGraw-Hill, 583 pp. Preisendorfer, R. W., and T. P. Barnett, 1977: Significance tests for empirical orthogonal functions. Preprints 5th Conf. on Probability and Statistics in Atmospheric Sciences, Las Vegas, Amer. Meteor. Soc., 169–172. Wallace, J. M., and D. S. Gutzler, 1981: Teleconnections in the geopotential height field during the Northern Hemisphere winter. Mon. Wea. Rev., 109, 784–812.
