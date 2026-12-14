---
key: kuehn2013jnls
title: "A Mathematical Framework for Critical Transitions: Normal Forms, Variance and Applications"
doi: 10.1007/s00332-012-9158-x
original_file: "kuehn2013.pdf"
extracted_with: "marker-pdf, version 2.2.1 (--mode fast), 31s"
extracted: 2026-12-14
---
## A Mathematical Framework for Critical Transitions: Normal Forms, Variance and Applications

Christian Kuehn

Received: 23 November 2011 / Accepted: 12 October 2012 / Published online: 13 December 2012 © Springer Science+Business Media New York 2012

Abstract Critical transitions occur in a wide variety of applications including mathematical biology, climate change, human physiology and economics. Therefore it is highly desirable to find early-warning signs. We show that it is possible to classify critical transitions by using bifurcation theory and normal forms in the singular limit. Based on this elementary classification, we analyze stochastic fluctuations and calculate scaling laws of the variance of stochastic sample paths near critical transitions for fast-subsystem bifurcations up to codimension two. The theory is applied to several models: the Stommel–Cessi box model for the thermohaline circulation from geoscience, an epidemic-spreading model on an adaptive network, an activator– inhibitor switch from systems biology, a predator–prey system from ecology and to the Euler buckling problem from classical mechanics. For the Stommel–Cessi model we compare different detrending techniques to calculate early-warning signs. In the epidemics model we show that link densities could be better variables for prediction than population densities. The activator–inhibitor switch demonstrates effects in three time-scale systems and points out that excitable cells and molecular units have information for subthreshold prediction. In the predator–prey model explosive population growth near a codimension-two bifurcation is investigated and we show that earlywarnings from normal forms can be misleading in this context. In the biomechani-

Communicated by Philip Holmes.

C. Kuehn (-)

Max Planck Institute, Physics of Complex Systems, Dresden, 01187, Germany e-mail: ck274@cornell.edu

cal model we demonstrate that early-warning signs for buckling depend crucially on the control strategy near the instability which illustrates the effect of multiplicative noise.

Keywords Critical transition · Tipping point · Fast-slow system · Invariant manifold · Stochastic differential equation · Multiple time scales · Moment estimates · Asymptotic analysis · Laplace integral · Thermohaline circulation · Activator–inhibitor system · Adaptive networks · SIS-epidemics · Bazykin predator–prey model · Euler buckling

Mathematics Subject Classification 34F05 · 34E15 · 60H10

## 1 Introduction

A critical transition (or tipping point) is a rapid sudden change of a time-dependent system. For the introduction we shall rely on this intuitive notion; the mathematical development starts in Sect. 2. Typical examples of critical transitions are drastic changes in the climate (Lenton et al. 2008; Alley et al. 2003), in ecological systems (Clark et al. 2001; Carpenter et al. 2008), in medical conditions (Elger and Lehnertz 1998; Venegas et al. 2005) or in economics (Hong and Stein 2003; Huang and Wang 2008). Reviews of recent progress to develop early-warning signals for these critical transitions from an applied perspective can be found in (Scheffer et al. 2009; Scheffer 2009). The goal of a mathematical theory should be to provide qualitative and quantitative conditions to check whether a drastic change in a dynamical system can be predicted before it occurs; note that it is obvious that certain transitions are very difficult to predict, for example, due to large noise effects (Ditlevsen and Johnsen 2010) or non-smooth transitions (Hastings and Wysham 2010).

A basic assumption in many applications is that the underlying process is deterministic but is subject to small random fluctuations. Furthermore, one often assumes that the change occurs rapidly in comparison to the current state dynamics. Elementary remarks how the mathematical theory of stochastic fast-slow systems can be used to encapsulate these hypotheses can be found in Kuehn (2011). In particular, several one-parameter normal form models were studied and a more detailed link between rising variance (Carpenter and Brock 2006), rising autocorrelation (Dakos et al. 2008), time series analysis and dynamical models was pointed out. For additional references on critical transitions we refer the reader to Scheffer et al. (2009) and Kuehn (2011).

We outline our results without stating detailed technical assumptions. It will be assumed that the main dynamics near a critical transition is governed by an ordinary differential equation (ODE). A classification which bifurcations are critical transitions based on a definition suggested in Kuehn (2011) is explained. In a suitable singular limit this classification is a simple exercise dealing with all bifurcations up to codimension two. Some of the details for this classification are explained, since one has to determine, at least once, which conditions on the fast and slow subsystems of a multi-scale system near higher-codimension bifurcations lead to trajectories that resemble critical transitions observed in applications. To model the random fluctuations stochastic differential equations (SDEs) with sufficiently small

white noise are used. We calculate asymptotic formulas for all possible covariance matrices associated to sample paths approaching a critical transition. The setup for the calculations is straightforward and is based on normal form assumptions, approximation by Ornstein–Uhlenbeck processes and the solution of a few algebraic equations. An error estimate for the asymptotic expansions is proven for the fold bifurcation by analyzing stochastic difference processes and applying elementary moment estimates, thereby avoiding more advanced techniques (Berglund and Gentz 2006) for a certain regime. The focus on the fold bifurcation is justified as it is one of the most frequently encountered critical transitions (Thompson and Sieber 2011; Guttal and Jayaprakash 2007). For the same reason, we also provide higher-order asymptotic expansions for the variance as doubly singular limit expansions with small noise and small time-scale separation for the approach towards a fold point.

Then we use the mathematical results in a wide variety of models. For each application the theoretical predictions are compared with numerical results. We briefly describe which important results are obtained within the examples. In a box-model of atmospheric and ocean circulation we test different approaches to estimate the variance from a given time series and suggest a new method motivated by fast-slow systems. In a discrete epidemic-spreading model a moment expansion is used to simplify an adaptive network and to analyze the onset of an epidemic. It is shown that predictability in adaptive networks can be improved by focusing on link dynamics instead of node dynamics. A model from systems biology is used to explain the effect of two critical transitions linked in a three-time-scale system. A predator–prey model illustrates the effect of multiple system parameters which can potentially hide early-warning signals that are usually expected to occur in ecology. The last example treats buckling of a spring in the context of a biomechanics experiment. The model for this experiment shows how parameter-dependent non-additive noise influences, and systematically changes, observed early-warning signs. The examples from epidemics, biomechanics and systems biology also seem to be among the first (or even the first) ones where early-warning signs for critical transitions have been applied in the respective fields.

In summary, our theoretical results combine well-known elementary mathematical tools from bifurcation theory, fast-slow systems, real analysis, stochastic differential equations, probability, asymptotic analysis, numerical continuation/integration and time series analysis to systematize some of the aspects of critical transitions. In this way, we make progress towards the major open question to develop a unified critical transitions theory (Scheffer et al. 2009). Although no complicated technical steps are treated we hope that our work forms a starting point to motivate new mathematical insights into predictability for dynamical systems; see also Sect. 8. Our second contribution is to show that abstract critical transitions theory can yield very useful conclusions with immediate value for applications.

The paper is structured as follows. Section 2 describes the background from deterministic fast-slow systems. Section 3 contains the classification results. Section 4 reviews theory for stochastic fast-slow systems based on which we prove the error estimate for asymptotic moment results near folds. In Sect. 5 the leading-order asymptotic scaling laws for the covariance are obtained and in Sect. 6 these results are refined for the fold. Section 7 contains the five important examples. Section 8 provides an outlook how the framework developed here could be extended.

<span id="page-3-0"></span>Convention Whenever a citation with detailed page numbers at the beginning of a result (Theorem, Lemma, etc.) is given, then the statement and proof can be found in the reference.

## 2 Brief Review of Fast-Slow Systems

We recall the necessary definitions and results from multiple time-scale dynamics (Desroches et al. 2012; Jones 1995; Mishchenko and Rozov 1980; Grasman 1987) that are required to define critical transitions. A fast-slow system of (ODEs) is given by

$$\epsilon \frac { d x } { d s } = \epsilon \dot { x } = f ( x , y , \epsilon ) ,$$

<span id="page-3-2"></span><span id="page-3-1"></span>- (1) dy =˙y = g(x,y,-), ds

where  $0 < \epsilon \ll 1 , x \in \mathbb { R } ^ { m }$  are fast variables and  $y \in \mathbb { R } ^ { n }$  are slow variables. The maps  $f : \mathbb { R } ^ { m + n + 1 } \to \mathbb { R } ^ { m }$  and  $g : \mathbb { R } ^ { m + n + 1 } \to \mathbb { R } ^ { n }$  are assumed to be sufficiently smooth. If  $f , g$  do not depend on  $\epsilon$  we omit the  $\epsilon$  -argument and write, e.g.,  $f ( x , y )$  instead of  $f ( x , y , \epsilon )$ . Changing in (1) from the s1ow  $\tan e s$  to the fast  $\mathrm { ~ t ~ i ~ m e ~ } t = s / \epsilon$  gives

$$\frac { d x } { d t } = x ' = f ( x , y , \epsilon ) ,$$

<span id="page-3-3"></span>(2) - dy dt = y = -g(x,y,-).

Henceforth (˙) will denote differentiation with respect to the slow time s and prime differentiation with respect to the fast time t. The singular limit - → 0 in (1) yields the slow subsystem

0 = f (x,y, 0), - y˙ = g(xy0) - (3)

which is a differential-algebraic equation restricted to the critica1 manifold  $C _ 0 : = \{ ( x , y ) \in \mathbb { R } ^ { m + n } : f ( x , y , 0 ) = 0 \}$ . The fast subsystem is obtained as the singular limit of (2)

x = f (x,y, 0),  = 0

<span id="page-3-4"></span>(4)

where the slow variables can be viewed as parameters. The flows generated by (3) and (4) are called the s1ow  $\mathrm { ~ f ~ l o w ~ a n d }$  the fast  $\mathrm { ~ f ~ l o w }$  respectively. A point  $p \in C _ { 0 }$  is an equilibrium point of the fast subsystem. The critical manifold is normally hyperbolic at  $p \in C _ 0$  if the  $m \times m$  matrix  $D _ x f ( p )$  has no eigenvalues with zero real parts. In this case, the implicit function theorem provides a map  $h _ 0 : \mathbb { R } ^ n \to \mathbb { R } ^ m$  that describes  $C _ { 0 } ,$  locally near  $p ,$  as a graph  $C _ { 0 } = \{ ( x , y ) \in \mathbb { R } ^ { m + n } : x = h _ { 0 } ( y ) \} .$  Then

the slow subsystem (3) can be written more concisely as y˙ = g(h0(y),y). If all eigenvalues of  $D _ { x } f ( p )$  are negative (positive) then  $C _ { 0 }$  is attracting (repelling); other normally hyperbolic critical manifolds are of saddle type. Observe that C0 is attracting at p if and only if the fast subsystem has a stable hyperbolic equilibrium at p. Fenichel’s Theorem provides a complete description of the dynamics for normally hyperbolic invariant manifolds for sufficiently smooth vector fields (f,g). To state the result, we recall that the Hausdorff distance between two sets  $V , W \subset \mathbb { R } ^ { m + n }$  is given by

<span id="page-4-0"></span>dH (V,W) = max- sup w∈W inf v − w, sup v∈V inf v − w 

where · denotes the Euclidean norm.

Theorem 2.1 (Fenichel  $' \textrm { s }$  Theorem (Fenichel 1979)) Suppose  $S = S _ { 0 }$  is a compact normally hyperbolic submanifold (possibly with boundary) of the critical manifold C0. Then for -> 0 sufficiently small there exists a locally invariant manifold S- diffeomorphic to S0. S- has a Hausdorff distance of O(-) from S0 and the flow on S- converges to the slow flow as - → 0. S- is normally hyperbolic and has the same stability properties with respect to the fast variables as S0 (attracting, repelling or saddle type).

S- is called a slow manifold and is usually not unique. In regions that remain at a fixed distance from the boundary of S- , all manifolds satisfying Theorem 2.1 lie at a Hausdorff distance  $\mathcal { O } ( e ^ { - K / \epsilon } )$  from each other for some  $K > 0$  with  $K =$  O(1). The choice of representative will be irrelevant for the asymptotic analysis we are interested in here; see also Kolesov et al. (1994). If the choice of subset S0 is understood then we also write  $C _ { \epsilon }$  for the slow manifold associated to  $C _ { 0 }$  and refer to  $C _ { \epsilon }$  as “the’’ s1ow  $\mathrm { ~ m a n i f o l d }$ .

<span id="page-4-1"></span>A candidate trajectory γ0 is a concatenation of slow- and fast-subsystem trajectories; see Fig. 1. More precisely we define a candidate as a homeomorphic image  $\gamma _ { 0 } ( t )$  of a partitioned interval  $a = t _ { 0 } < t _ { 1 } < \cdots < t _ { m } = b ,$  where the image of each subinterval  $\gamma _ 0 ( t _ { j - 1 } , t _ j )$  is a trajectory of either the fast or the slow subsystem and the image  $\gamma _ { 0 } ( a , b )$  has an orientation that is consistent with the orientations on each subinterval  $\gamma _ { 0 } ( t _ { j - 1 } , t _ { j } )$  induced by the fast and slow flows. Note that the intervals (tj ,tj+1) do not necessarily correspond to the time parameterizations of the fast or slow subsystem; to achieve such a parametrization one has to pick a convention such as using the slow time and compactifying infinite time intervals as necessary.

If consecutive images  $\gamma _ { 0 } ( t _ { j - 1 } , t _ { j } )$  and  $\gamma _ { 0 } ( t _ { j } , t _ { j + 1 } )$  are trajectories for different subsystems then we say that γ0(tj ) is a transition point.

Definition 2.2 Let  $p = ( x _ { p } , \, y _ { p } ) \in C _ { 0 }$  be a point where the critical manifold  $C _ { 0 }$  is not normally hyperbolic. We say that  $p$  is a critical  $\mathrm { ~ t ~ r ~ a n s ~ i ~ t ~ i ~ o n ~ i f ~ t h e r e ~ i s ~ a ~ }$  candidate  $\gamma _ 0$  so that:

(C1)  $\ \gamma _ { 0 } ( t _ { j - 1 } , t _ { j } )$  is contained in a normally hyperbolic attracting submanifold of  $C _ { 0 }$  (C2)  $\ p = \gamma _ { 0 } ( t _ { j } )$  is a transition point, and

(C3)  $\ \gamma _ { 0 } ( t _ { j - 1 } , t _ { j } )$  is oriented from  $\gamma _ { 0 } ( t _ { j - 1 } )$  to  $\gamma _ { 0 } ( t _ { j } )$ 

 $\int \epsilon \dot { x } = y - x ^ 2$  10 = - -1

-0.4 -0.2 (R2) 0 0.2 0.4

<span id="page-5-0"></span>Fig. 1 Critical transition at a fold bifurcation of the fast subsystem. The critical manifold C0 splits into a repelling part (dashed grey) and an attracting part (solid black). A typical candidate trajectory γ0 (red) is shown. We have also sketched the two different regions: (R1, blue) where normal hyperbolicity of the critical manifold holds, and (R2, green) near the bifurcation point (Color figure online)

<span id="page-5-1"></span>Definition 2.2 was suggested in Kuehn (2011). It is related to the concept of “hard” or “catastrophic” loss of stability (Kuznetsov 2004, p. 87 or Arnold 1994, p. 36) but does not coincide with it. Note that Definition 2.2 is entirely based upon the singular limit  $\epsilon = 0 .$  Definition 2.2 is simple, easy to verify for a system, concretely includes the focus on the candidate orbit occurring in an actual time series and also seems to represent all the requirements laid out in Scheffer et al. (2009). Note carefully that (C1) excludes slow canard orbit segments in repelling parts of the critical manifold but see Sect. 8 for possible extensions.

Proposition 2.3 Suppose  $p = ( x _ { p } , y _ { p } )$  is Lyapunov stable with respect to the fast subsystem, then there is no critical transition at p.

 $P r o o f \,$  Suppose  $\gamma _ { 0 }$  is a candidate that satisfies (C1) of Definition 2.2. If  $p = \gamma _ { 0 } ( t _ { j } )$  is a transition point then the orientation condition (C3) implies that the γ0(tj ,tj+1) is an orbit segment in the fast subsystem starting from p. Since p is Lyapunov stable we have reached a contradiction. -

In this paper, we are interested in the approach of trajectories to critical transitions as illustrated in Fig. 1. This approach towards a critical transitions can be subdivided into two main regions: (R1) Fenichel’s Theorem applies near a normally hyperbolic critical manifold and (R2) Fenichel’s Theorem fails near the bifurcation point. Note that Fenichel’s Theorem implies that near a local bifurcation point (x,y) = (xp,yp) of the fast subsystem the region (R2) shrinks to  $( x _ p , y _ p )$  as  $\epsilon \rightarrow 0$ . By making  $\epsilon$  sufficiently small, we should start to focus on (R1). Whenever we consider decreasing  $y \rightarrow y _ { p }$  we shall make the assumption that  $\epsilon$  has been chosen small enough so that

## we stay inside region (R1). For example, for a fold point (Krupa and Szmolyan 2001c) it is known that the size of (R2) scales like

$$( x , y ) \sim ( \mathcal { O } ( \epsilon ^ { 1 / 3 } ) , \mathcal { O } ( \epsilon ^ { 2 / 3 } ) ) \in \mathbb { R } ^ 2$$

as  $\epsilon \rightarrow 0$  ; see also Lemma 6.1. Therefore we would assume that  $\epsilon ^ { 1 / 3 } \ll y$  as  $y$  gets small. We formalize our assumptions by restricting the analysis to a compact domain contained in the region (R1):

(A0) Fast-slow systems will be considered on a compact domain for  $\mathcal { D } ( \epsilon ) = \mathcal { D } =$   $\mathcal { D } _ { x } \times \mathcal { D } _ { y } \subset \mathbb { R } ^ { m } \times \mathbb { R } ^ { n }$  that depends smoothly on  $\epsilon . \, \mathcal { D } ( \epsilon )$  is chosen so that an attracting slow manifold  $C _ { \epsilon } ^ { a }$  is contained in  $\mathcal { D } ( \epsilon ) ,$  the intersection  $\partial \mathcal { D } ( \epsilon ) \cap C _ { \epsilon } ^ { a }$  is transverse and  $\mathcal { D } ( \epsilon )$  is contained in the basin of attraction of  $C _ { \epsilon } ^ { a }$  ; the slow manifold  $C _ { \epsilon } ^ { a }$  is given locally as a graph  $C _ { \epsilon } ^ { a } = \{ ( x , y ) \in \mathcal { D } ( \epsilon ) : x = h _ { \epsilon } ( y ) \} ,$  for  $h _ { \epsilon } : \mathcal { D } _ { y } \rightarrow \mathcal { D } _ { x } .$  Furthermore, fast-subsystem local bifurcation points will lie on  $\partial \mathcal { D } ( 0 )$  and asymptotics with respect to  $y \rightarrow y _ { p }$  is chosen depending on  $\epsilon$  so that normal hyperbolicity holds; see Fig. 1.

<span id="page-6-0"></span>Note that this means that all scaling estimates we derive are restricted to a bounded domain. Within this bounded domain no other attracting critical manifold perturbs to a slow manifold.

## 3 Fast Subsystem Normal Forms and Critical Transitions

We assume familiarity with the normal form approach to bifurcation theory (Guckenheimer and Holmes 1983, p. 138) and apply it in the singular limit to the fast subsystem viewing  $y \in \mathbb { R } ^ { n }$  as parameters. The number of slow variables  $y \in \mathbb { R } ^ { n }$  is chosen as the codimension of the bifurcation. We are going to check which bifurcations are critical transitions in the sense of Definition 2.2. Note carefully that this classification, although complete on the singular limit level  $\epsilon = 0$ , has interesting possible extensions which are discussed in Sect. 8.

Assume without loss of generality that the bifurcation point is at x = (0,..., 0) =: 0 and y = (0,..., 0) =: 0. To reduce the analysis to normal forms we will assume that all the necessary genericity conditions (non-degeneracy and transversality) are satisfied (Kuznetsov 2004):

(A2) The genericity conditions for bifurcations hold so that normal form theory applies.

The only generic codimension-one bifurcation with  $x \in \mathbb { R } ^ { 1 }$  is the  $\mathsf { f o l d } \ \ \mathrm { b i f f u r - }$  cation with normal form (Kuznetsov 2004, p. 84)

<span id="page-6-1"></span>

(A1)  $f \in C ^ { \mathrm { r } } ( \mathbb { R } ^ { m + n + 1 } , \mathbb { R } ^ { m } )$  where  $r \geq 1$  is chosen according to the differentiability required by normal form theory. We also assume that  $g \in C ^ 2 ( \mathbb { R } ^ { m + n + 1 } , \mathbb { R } ^ n )$ .

<span id="page-7-0"></span>Considering the dynamics of the slow variable as g(x, y) (Kuehn 2011) we get the fast-slow system

<span id="page-7-4"></span>where y \in R^{1 since we have a codimension-one bifurcation. The critical manifold for (6) is  $C _ 0 = \{ ( x , y ) \in \mathbb { R } ^ 2 : x = \pm \sqrt { - y } = : h _ 0 ^ \pm ( y ) , y \leq 0 \}$ .  $C _ 0 \cap \{ x =$   $\sqrt { - y } , y < 0 \}$  is attracting and  $C _ { 0 } \cap \{ x = - \sqrt { - y } , y < 0 \}$  is repelling. The linearization  $D _ { x } f ( h _ { 0 } ^ { + } ( y ) , \, y )$  around the attracting branch of the critical manifold will be crucial for the calculations in Sect. 5 as it describes the dynamics in the region (R1); therefore we will calculate/record this linearization for each critical transition.

Lemma 3.1 If g(0, 0) > 0 then (6) has a critical transition at (x, y) = (0, 0).

The proof is obvious and similar results hold for the pitchfork and transcritical normal forms

<span id="page-7-3"></span><span id="page-7-2"></span><span id="page-7-1"></span> $f ( x , y ) = y x + s x ^ 3 , \quad D _ x f ( h _ 0 ( y ) , y ) = y , \quad \text { f o r } s = \pm 1$  (Kuznetsov 2004, p. 284), (9)  $f ( x , y ) = y x - x ^ 2 , \qquad D _ x f ( h _ 0 ( y ) , y ) = y ,$  - (Guckenheimer and Holmes 1983, p. 149). - (8)

Lemma 3.2 If g(0, 0)  $> 0$  then (7) has a critical transition at  $( x , y ) = ( 0 , 0 )$  if and only if the pitchfork bifurcations is subcritical (s = 1). If g(0, 0) # 0 then (8) has a critical transition at (x, y) = (0, 0).

The remaining one-dimensional fast subsystem is the codimension-two cusp bi furcation. The normal form is (Kuznetsov 2004, pp. 304–305)

 $f ( x , y ) = y _ 1 + y _ 2 x + s x ^ 3 , \quad \text { f o r } s = \pm 1 \quad ( 9 )$  where the fast dynamics  $x ^ { \prime } = f ( x , y )$  is augmented with two-dimensional slow dynamics y = eg(x, y), y = (y\_{1},y\_{2)\in\mathbb R^{2 . The critical manifold for (9) is C\_{0 = ((x, y) \in\mathbb R}^{3 : 0 = y\_{1+ y{2x +s x^{3 ) . Due to the two-dimensional slow flow it is slightly less obvious to determine under which conditions the cusp bifurcation is a critical transition.

Lemma 3.3 There is no critical transition for (9) at  $( x , y ) = ( 0 , 0 )$  if  $s = - 1$ . If  $s = 1$  then (9) has a critical transition at  $( x , y ) = ( 0 , 0 )$  if and only if  $g _ 2 ( 0 , 0 ) > 0$   $a n d \ g _ 1 ( 0 , 0 ) = 0 .$ 

Proof First consider the case  $s = - 1 .$  At  $y _ { 1 } = 0 = y _ { 2 }$  the fast subsystem is  $x ^ { \prime } = - x ^ { 3 } .$  It is easy to see that x = 0 is asymptotically stable and Proposition 2.3 implies that there cannot be a critical transition at  $( x , y ) = ( 0 , 0 )$ . For  $s = 1$  the fast subsystem is

இ Springer

 $x ^ { \prime } = x ^ { 3 }$  so that a candidate orbit  $\gamma _ { 0 }$  can have a segment  $\gamma _ { 0 } ( t _ { j } , t _ { j + 1 } )$  in the fast subsystem oriented from  $\gamma _ 0 ( t _ j )$  to  $\gamma _ 0 ( t _ { j + 1 } )$ . To see that there exists an attracting critical manifold connecting to (x, y) = (0, 0), we need the unfolding of a cusp bifurcation. The linearization of (9) is D\_{x}f(x, y) = y\_{2 + 3x^{2}\$ and the stability of the slow manifold changes at fold points when  $D _ { x } f | _ { C _ { 0 } } = 0 .$  Given the two equations

$$0 = y _ 1 + y _ 2 x + x ^ 3 ,$$

<span id="page-8-0"></span>
$$0=y_2+3^{2},$$

the variable x can be eliminated, which yields the classical cusp curve. After a projection into the  $( y _ 1 , y _ 2 )$ -plane it is given by  $\Gamma : = \{ ( y _ 1 , y _ 2 ) \in \mathbb { R } ^ 2 : 4 y _ 2 ^ 3 + 2 7 y _ 1 ^ 2 = 0 \}$ . A repelling subset of the critical manifold is  $C _ { 0 } ^ { r } : = C _ { 0 } \cap \{ 4 y _ { 2 } ^ { 3 } + 2 7 y _ { 1 } ^ { 2 } > 0 \}$ . The set  $C _ { 0 } \cap \{ 4 y _ { 2 } ^ { 3 } + 2 7 y _ { 1 } ^ { 2 } < 0 \}$  splits into three branches corresponding to the three solutions of  $f ( x , y ) = 0$  where two branches  $C _ 0 ^ { n \pm }$  are repelling and one branch  $C _ 0 ^ { a }$  is attracting; observe that y\_{2 < 0 for any of the three branches. Now consider a candidate y\_{0}\$ with  $\gamma _ { 0 } ( t _ { j - 1 } , t _ { j } ) \subset C _ { 0 } ^ { a } = \{ x = h _ { 0 } ( y ) \} .$  The slow flow on  $C _ { 0 } ^ { a }$  is given by

<span id="page-8-1"></span>(10)

Since the y{2-component of y\gamma\_{0}(tj -1) is negative we must have g\_2(0, 0) > 0. Furthermore, we know that trajectories of (10) on  $C ^ { \mathrm { a } }$  reach  $( y _ { 1 } , y _ { 2 } ) = ( 0 , 0 )$  if and only if  $4 y _ 1 ^ 3 + 2 7 y _ 1 ^ 2 < 0$  holds for the  $y$ -components of  $\gamma _ 0 ( t _ { j - 1 } , t _ j )$ . Considering the branches of  $\Gamma$  we have

$$y _ 1 = I _ 2 ( y _ 2 ) = \pm \sqrt { \frac { 4 } { 2 7 } \gamma _ 2 ^ 3 } \quad \Rightarrow \quad \frac { 4 } { 4 y _ 2 } F _ { 2 ( y _ 2 ) } = \pm \frac { 3 2 } { \sqrt { 3 } } = I _ { 2 ( y _ 2 ) } .$$

In particular, we find that  $\lim _ { y _ { 2 } \rightarrow 0 } \Gamma _ { \pm } ^ { \prime } ( y _ { 2 } ) = 0$  which implies that  $g _ { 1 } ( 0 , 0 ) = 0$  if the candidate y\_{0\$ reaches (x, y) = (0,0). Hence there exists y\_0\$ as required by Definition 2.2 if and only if  $g _ { 2 } ( 0 , 0 ) > 0$  and  $g _ { 1 } ( 0 , 0 ) = 0 .$  □

The attracting part of the critical manifold  $C _ 0 ^ a$  (as introduced in the previous proof) is  $C _ { 0 } ^ { a } = \{ ( x , y _ { 1 } , y _ { 2 } ) \in \mathbb { R } ^ { 3 } : x = h _ { 0 } ( y ) \}$ . The linearization is

$$D _ x f ( h _ 0 ( y ) , y ) = y _ 2 + 3 h _ 0 ( y ) ^ 2 = \mathcal { O } _ y ( y _ 2 ) \quad \text { a s } y \rightarrow 0 , \quad ( 1 1 )$$

where the notation {O\_{3(-) indicates asymptotic scaling as y → 0 under the assumption that Fenichel Theory is still valid; see also Sect. 2 where this is referred to as region (R1). The asymptotic scaling in (11) holds since points on  $C _ { 0 } ^ { a }$  satisfy  $y _ { 2 } + 3 x ^ { 2 } < 0$  because on  $C _ { 0 } ^ { a }$  we have

$$y _ 2 < 0 , \quad x \in \left [ - ( - y _ 2 / 3 ) ^ { 1 / 2 } , \quad ( - y _ 2 / 3 ) ^ { 1 / 2 } \right ] , \quad y _ 1 = - x y _ 2 - x ^ 3 .$$

Therefore,  $x = h _ 0 ( y )$  grows at most like  $\sqrt { y _ 2 }$  as  $y \rightarrow 0$  and the scaling law in (11) follows. This concludes our discussion of one-dimensional fast-subsystem bifurcations.

For two fast-subsystem variables consider the codimension-one Hopf bi furcat ion normal form (Kuznetsov 2004, p. 98)

<span id="page-9-0"></span>fit. = x1x2 + x (2 x 2  $f _ 2 ( x , y ) = x _ 1 + y x _ 2 + l _ 1 x _ 2 ( x _ 1 ^ 2 + x _ 2 ^ 2 ) ,$ 

where \_1 is the first Lyapunov coefficient. The critical manifold for (12) is  $C _ { 0 } = \{ ( x , y ) \in \mathbb { R } ^ { 3 } : x = 0 \}$  where  $C _ { 0 } \cap \{ y < 0 \}$  is attracting and  $C _ { 0 } \cap \{ y > 0 \}$  is repelling and the linearization is

<span id="page-9-4"></span><span id="page-9-1"></span>
$$D _ x f ( 0 , y ) = \left ( \frac { y } { 1 } - \frac { 1 } { y } \right ) . \quad ( 1 3 )$$

Lemma 3.4 If  $g ( 0 , 0 ) > 0$  then (12) has a critical transition at  $( x , y ) = ( 0 , 0 )$  if and only if the Hopf bifurcation is subcritical (I1 > 0).

<span id="page-9-3"></span>For vanishing first Lyapunov coefficient  $( l _ { 1 } = 0 )$  a codimension-two general - ized Hopf (or Bautin) bifurcation occurs with normal form (Kuznetsov 2004, p. 313)

 $f _ 1 ( x , y ) = y _ 1 x _ 1 - x _ 2 + y _ 2 x _ 1 ( x _ 1 ^ 2 + x _ 2 ^ 2 ) + l _ 2 x _ 1 ( x _ 1 ^ 2 + x _ 2 ^ 2 ) ^ 2 ,$   $f _ 2 ( x , y ) = x _ 1 + y _ 1 x _ 2 + y _ 2 x _ 2 ( x _ 1 ^ 2 + x _ 2 ^ 2 ) + l _ 2 x _ 2 ( x _ 1 ^ 2 + x _ 2 ^ 2 ) ^ 2 ,$  (14)

where  $l _ { 2 } = \pm 1$  is the second  $\mathrm { ~ L y a p u n o v ~ }$  coefficient. The critical manifold is  $C _ { 0 } = \{ ( x , y ) \in \mathbb { R } ^ { 4 } : x = 0 = : h _ { 0 } ( y ) \}$ . The linearization  $D _ { x } f ( h _ { 0 } ( y ) , y )$  coincides with the linearization (13) for the Hopf bifurcation upon replacing y by y\_1.

Lemma 3.5 The Bautin bifurcation is not a critical transition if l2 < 0.

Proof Without loss of generality let  $l _ { 2 } = - 1$  then the fast subsystem at  $( y _ { 1 } , y _ { 2 } ) =$  (0, 0) is

<span id="page-9-2"></span>
$$x ' _ 1 = - x _ 1 ( x _ 1 ^ 2 + x _ 2 ^ 2 ) ^ 2 = : \tilde { f } _ 1 ( x ) , \quad ( 1 5 )
x ' _ 2 = - x _ 2 ( x _ 1 ^ 2 + x _ 2 ^ 2 ) ^ 2 = : \tilde { f } _ 2 ( x ) ,$$

where  $\tilde { f } = ( \tilde { f } _ { 1 } , \tilde { f } _ { 2 } ) .$  Define a function  $V : \mathbb { R } ^ { 2 } \to \mathbb { R }$  by  $V ( x _ { 1 } , x _ { 2 } ) : = x _ { 1 } ^ { 2 } + x _ { 2 } ^ { 2 } .$  Observe that  $V ( x ) > 0$  for  $x \neq 0$  and

## $\frac { d } { d t } V ( x ) = D _ x V ( \vec { f } ( x ) ) = - ( 2 x _ 1 ^ 2 + 2$ 2)( + 1 -0

for  $x \neq 0 .$  Therefore  $V ( x )$  is a Lyapunov function and  $x = 0$  is asymptotically stable as an equilibrium point of (15) and Proposition 2.3 finishes the proof.

Lemma 3.6 If 1\_2 > 0, then the Bautin bifurcation is a critical transition if and only  $i f g _ 1 ( 0 , 0 ) > 0$  and either (a)  $g _ 2 ( 0 , 0 ) \neq 0$  or (b)  $g _ 2 ( 0 , 0 ) = 0$  and  $\frac { \partial g _ 2 } { \partial y _ 2 } ( 0 , 0 ) < \frac { 1 } { 2 }$ .

இ Springer

Proof The critical manifold splits into two 2-dimensional planes  $C _ { 0 } ^ { a } = C _ { 0 } \cap \{ y _ { 1 } < 0 \}$  and  $C _ 0 ^ x = C _ 0 \cap \{ y _ 1 > 0 \}$  where  $C _ 0 ^ { a }$  is attracting and  $C _ 0 ^ { \pi }$  is repelling. The condition  $g _ { 1 } ( 0 , 0 ) > 0$  implies that the slow flow  $\dot { y } = g ( 0 , \, y )$  has trajectories that start in  $C _ { 0 } ^ { a }$  and reach (x,y) = (0, 0) in finite time. This guarantees the existence of a candidate γ0 satisfying (C1) and (C3) of Definition 2.2. The proof of Lemma 3.5 shows, upon reversal of time in (15), that x = 0 is an asymptotically unstable equilibrium point of the fast subsystem at  $y = 0$  when  $l _ 2 = 1$ . We note from the unfolding of a Bautin bifurcation (see Kuznetsov 2004, p. 314) that saddle-node bifurcations of limit cycles for the fast subsystem occur on the curve LPC  $: = \{ ( y _ 1 , y _ 2 ) \in \mathbb { R } ^ 2 : \frac { 1 } { 4 } y _ 1 ^ 2 = y _ 1 , y _ 2 < 0 \}$ . The conditions on the slow flow guarantee that the candidate orbit enters the fastsubsystem region without limit cycles and with an unstable equilibrium point; this region is given by

$$\left \{ ( y _ 1 , y _ 2 ) \in \mathbb { R } ^ 2 : y _ 2 < 0 , y _ 1 > \frac { 1 } { 4 } y _ 1 ^ 2 \right \} \cup [ ( y _ 1 , y _ 2 ) \in \mathbb { R } ^ 2 : y _ 2 > 0 , y _ 1 > 0 \} .$$

<span id="page-10-2"></span>The last codimension-two bifurcation with two fast variables is the Bogdanov– Takens bifurcation with normal form (Guckenheimer and Holmes 1983, p. 365)

<span id="page-10-0"></span>

| f,y) = x2, f,y) = y1 + y2x2 + x2 1 + sx1x2, 2(x 1(x | (16) |
|-----------------------------------------------------|------|
|-----------------------------------------------------|------|

where  $s = \pm 1$ . The critical manifold is  $C _ { 0 } = \{ ( x , y ) \in \mathbb { R } ^ { 4 } : x _ { 2 } = 0 , x _ { 1 } = \pm \sqrt { - y _ { 1 } } \}$  so that we always require  $y _ 1 \leq 0$ .

Lemma 3.7 The Bogdanov–Takens bifurcation (16) is a critical transition for  $s = - 1$  if and only if  $g _ 2 ( 0 , 0 ) > 0$  and  $g _ 1 ( 0 , 0 ) = 0$  and for  $s = 1$  if and only if if g2 )g1 (a)  $g _ 1 ( 0 , 0 ) > 0$  or (b)  $g _ 1 ( 0 , 0 ) = 0$ ,  $g _ 2 ( 0 , 0 ) > 0$ ,  $\frac { \partial g _ 2 } { \partial y _ 2 } ( 0 , 0 ) < - 2$ .

Proof As usual we consider the fast subsystem at y = 0,

<span id="page-10-1"></span>

| x 2 = x2 1 + sx1x2. x 1 = x2, - | -             | (17) |
|-----------------------------------|---------------|------|
| Dxf  C0 = ±2 √−y1 0               | y2 ± s 1 √−y1 | (18) |

The theory of non-hyperbolic equilibria in planar analytic vector fields (Perko 2001, p. 151; see also Andronov et al. 1973) implies that x = 0 is a cusp point. Hence there exists a candidate  $\gamma _ { 0 }$  with a fast-subsystem orbit segment  $\gamma _ { 0 } ( t _ { j } , t _ { j + 1 } )$  oriented from  $\gamma _ { 0 } ( t _ { j } ) = ( 0 , 0 )$  to  $\gamma _ { 0 } ( t _ { j + 1 } ) .$  It remains to show when we can approach  $( x , y ) =$  (0, 0) via the slow flow on an attracting critical manifold. The linearization around the critical manifold is

with Tr(Dxf |C0 ) = y2 ± s √−y1 and det(Dxf |C0 ) =−2(±√−y1). Hence the critical manifold is attracting if and only if  $y _ { 2 } \pm s \sqrt { - y _ { 1 } } < 0$  and  $2 ( \pm \sqrt { - y _ { 1 } } ) < 0 .$  For

## s = -1 this yields the set

$$C _ 0 ^ 4 = \{ ( x _ 1 , x _ 2 , y _ 1 , y _ 2 ) \in \mathbb { R } ^ 4 : y _ 1 < 0 , x _ 2 = 0 , x _ 1 = - \sqrt { - y _ 1 } , y _ 2 < - \sqrt { - y _ 1 } \} .$$

A candidate orbit starting in  $C _ { 0 } ^ { a }$  will reach  $( x , y ) = ( 0 , 0 )$  if and only if  $g _ { 2 } ( 0 , 0 ) > 0$  and g\_{1(0,0) = 0 where the second condition is required since the curve {y\_2 =  $- \sqrt { - y _ 1 } \}$  approaches the origin tangentially i.e.  $\frac { d } { 4 y _ 2 } ( - y _ 2 ^ 2 ) | _ { y = 0 } = 0$ . The second case for  $s = 1$  is similar and follows using the symmetry  $( x _ 1 , x _ 2 , y _ 1 , y _ 2 , t ) \mapsto$   $( x _ 1 , - x _ 2 , y _ 1 , - y _ 2 , - t ) .$ 

The linearization for the Bogdanov–Takens bifurcation has already been recorded in (18) but notice that we must have the condition  $y _ { 2 } < \mp s \sqrt { - y _ { 1 } }$  to be on  $C _ { 0 } ^ { a }$  . The asymptotic result as y → 0 for the linearization is

The two remaining codimension-two bifurcations (fold-Hopf and Hopf–Hopf) require three and four fast dimensions. The fold-Hopf (or Gavrilov-Guckenheimer) bifurcation has normal form (Kuznetsov 2004, p. 338)

<span id="page-11-2"></span>
$$f _ 1 ( x , y ) = y _ 1 + x _ 1 ^ 2 + s ( x _ 2 ^ 2 + x _ 3 ^ 2 ) ,$$

$$f _ 2 ( x , y ) = y _ 2 x _ 2 - \omega x _ 3 + \theta x _ 1 x _ 2 - x _ 1 x _ 3 + x _ 1 ^ 2 x _ 2 , \quad ( 2 0 )
f _ 3 ( x , y ) = \omega x _ 2 + y _ 2 x _ 3 + x _ 1 x _ 2 + \theta x _ 1 x _ 3 + x _ 1 ^ 2 x _ 3 ,$$

<span id="page-11-1"></span>where  $s = \pm 1$  and  $\theta = \theta ( y )$  satisfies  $\theta ( 0 ) \neq 0$  and  $\omega \neq 0$ . The critical manifold is given by

$$C _ 0 = \{ ( x , y ) \in \mathbb { R } ^ 5 : x _ 2 = 0 = x _ 3 , x _ 1 = \pm \sqrt { - y _ 1 } , y _ 1 \leq 0 \} .$$

Lemma 3.8 The fold-Hopf bifurcation is a critical transition:

• For ø(0) > 0, s = 1 if and only if (a) g\_1 (0,0) > 0 or (b) g{1(0,0) = 0 and  $g _ 2 ( 0 , 0 ) > 0$   
• For ø(0) > 0, s = -1 if and only if g\_{1(0, 0) > 0 and g\_2 (0,0) < J\_2(0,0) where J\_2(0, 0) is the y2-component of the tangent vector to the “cycle blow-up curve” (cf. Kuznetsov 2004, p. 343)  
• For ø(0) < 0, s = 1 if and only if g\_1 (0, 0) = 0 and g\_2 (0, 0) > 0  
• For ø(0) < 0, s = -1 if and only if g\_1 (0, 0) = 0 and g\_{2(0, 0) > 0

Proof The same techniques as before will apply so we just sketch the proof. The fast subsystem at y = 0 is

<span id="page-11-0"></span> $x ' _ 1 = x _ 1 ^ 2 + s ( x _ 2 ^ 2 + x _ 3 ^ 2 ) ,$  x2 = x3 + x\_1\_2\_1\_1\_12 2  $x _ 3 ^ f = \omega x _ 2 + x _ 1 x _ 2 + \theta x _ 1 x _ 3 + x _ 1 ^ 2 x _ 3 .$  (21)

Changing to cylindrical coordinates  $( x _ 2 , x _ 3 ) = ( r \cos \phi , r \sin \phi )$  in (21) and neglecting the angular component \phi, since it is always a neutral direction with respect to attraction and repulsion for the critical manifold of equilibrium points, we get a twodimensional system,

It can be checked that the origin  $( x _ { 1 } , r ) = ( 0 , 0 )$  is unstable for (21). Therefore we can find a candidate that leaves the bifurcation point in a fast direction. The attracting part of the critical manifold is computed from the linearization

and is given by C\_0=C\_0 x = {y1,y\_2 <0 {y}. The conditions on the slow flow  $\dot { y } = g = ( g _ { 1 } , g _ { 2 } )$  can be derived from the unfolding of the fold-Hopf bifurcation (see Kuznetsov 2004, pp. 339–345). □

The linearization is given by (23); we note that the condition of the approach via  $C _ { 0 } ^ { a }$  means that the leading-order approximation to  $D _ { x } f | _ { C _ { 0 } \cap C _ { 0 } ^ { a } }$  as  $( y _ { 1 } , y _ { 2 } ) \rightarrow ( 0 ^ { - } , 0 )$  is given by

<span id="page-12-0"></span>22) Di Dina - 0 0 0 00 24

As the last case we are going to consider is the Hopf-Hopf bifurcation. We shall not discuss the complicated unfolding (Kuznetsov 2004, pp. 351–370; Guckenheimer and Holmes 1983, pp. 396–411) in detail to show when the Hopf-Hopf bifurcation is a critical transition. A normal form in polar coordinates (r\_1 , r2,\_1,\theta\_{2) =  $( r , \theta )$  is (Kuznetsov 2004, p. 358)

<span id="page-12-1"></span> $f _ 1 ( r , \theta , y ) = r _ 1 ( y _ 1 + p _ { 1 1 } r _ 1 ^ 2 + p _ { 1 2 } r _ 2 ^ 2 + s _ 1 r _ 2 ^ 4 ) ,$   $f _ 2 ( r , \theta , y ) = r _ 2 ( y _ 2 + p _ { 2 1 } r _ 1 ^ 2 + p _ { 2 2 } r _ 2 ^ 2 + s _ 2 r _ 1 ^ 4 ) ,$   $f _ 3 ( r , \theta , y ) = \omega _ 1 ,$   $f _ 4 ( r , \theta , y ) = \omega _ 2 ,$  (25)

where  $\omega _ { 1 , 2 }$  are the imaginary parts of the eigenvalues at the bifurcation point  $y = 0$  ;  $p _ { i j }$  and  $s _ { 1 , 2 }$  are further parameters. We note that all parameters also depend on the slow variables y but are usually assumed to be non-zero at the bifurcation point. Observe from (25) that the critical manifold is

$$C _ 0 = \{ ( r , \theta , y ) \in \mathbb { R } ^ 4 \times \mathbb { R } ^ 2 : r _ 1 = 0 = r _ 2 \}$$

$$= \{ ( x , y ) \in \mathbb { R } ^ 4 \times \mathbb { R } ^ 2 : x _ j = 0 \text { f o r } j = 1 , 2 , 3 , 4 \} .$$

To study whether candidate orbits can leave the fast subsystem for y = 0 we would have to study the nonlinear stability of the origin depending on the parameters. It is not difficult to see that the Hopf–Hopf bifurcation is not always a critical transition depending on parameter values but there are cases when it is a critical transition. Instead of providing this detailed study (which can be inferred from the unfoldings in Kuznetsov 2004) we shall only state one important linearization:

<span id="page-13-1"></span>

|                 | ⎜ ⎛ ω1 y1 0 = ⎜ 00 y1 | −ω1 | 0  | 0 ⎞              |      |
|-----------------|-----------------------|-----|----|------------------|------|
| Dxf (x,y) C0∩Ca |                       |     |    | y2 00 − ⎟ ⎟ . ω2 | (26) |
|                 | 0                     | 0   | ω2 | y2 ⎠             |      |

It will always be assumed for (26) that  $\omega _ { 1 , 2 } \neq 0$  ; note that we also exclude resonances  $k \omega _ { 1 } = l \omega _ { 2 }$  for  $k + l \leq 3$  as non-resonance conditions are non-degeneracy conditions for the Hopf–Hopf bifurcation (cf. assumption (A2)). We remark that the main bifurcation phenomena of interest near a Hopf–Hopf bifurcation are global orbits (limit cycles and tori), which would not be captured by our local analysis anyway.

Having finished the exercise it is now clear which local fast-subsystem bifurcation points are critical transitions under suitable slow flow conditions. We record the results developed in Lemmas 3.1–3.8 as well as the resulting linearizations  $D _ x f | _ { C _ 0 \cap C ^ a }$  in Table 1 where we introduced the shorthand notation  $A _ 0 ( y ) : = D _ x f ( h _ 0 ( y ) , y ) =$   $D _ x f | _ { C _ 0 \cap C _ 0 ^ a } .$ 

<span id="page-13-0"></span>Let us point out again that the classification results are for the singular limit  $\epsilon = 0 .$  Detailed unfoldings for the deterministic case for  $\epsilon > 0$  are known for the fold, pitchfork, transcritical and Hopf bifurcations (Krupa and Szmolyan 2001a, 2001b, 2001c; Neishtadt 1987). Partial results are available for the Bogdanov–Takens bifurcation (Chiba 2011) and the cusp (Broer et al. 2012) is work in progress. Section 8 provides an overview where future work is needed.

## 4 Sample Paths and Moments for Stochastic Fast-Slow Systems

Let  $\{ W _ { s } \} _ { s \geq 0 }$  be a  $k$ -dimensional Brownian motion on a probability space  $( \Omega , \mathcal { F } , \mathbb { P } )$ . Consider the fast-slow stochastic differential equation (fast-slow SDE)

<span id="page-13-2"></span>
$$d x _ s = \frac { 1 } { \epsilon } f ( x _ s , y _ s ) d s + \frac { \sigma } { \sqrt { \epsilon } } F ( x _ s , y _ s ) d W _ s , \quad ( 2 7 )
d y _ s = g ( x _ s , y _ s ) d s ,$$

which is understood as an Itô-SDE (Øksendal 2003). Noise acting on the slow variables y will not be considered explicitly but it is implicitly included in all of our results, as it appears as a higher-order term (Berglund and Gentz 2006, p. 145; Kuehn 2011, p. 1026). In addition to the assumptions (A0)–(A1) that hold for the deterministic part of (27) we require the following hypothesis:

(A3)  $F \in C ^ 2 ( \mathbb { R } ^ { m + n } , \mathbb { R } ^ { m \times k } )$  and the noise 1eve1  $\sigma = \sigma ( \epsilon )$  depends continu-

ously on -.

(A4) We consider smal1 noise with  $\lim _ { \epsilon \rightarrow 0 } \sigma ( \epsilon ) = 0$ .

<span id="page-14-0"></span>Table 1 Results for fast-subsystem bifurcations. The additional hypotheses on the slow flow  $\dot { y } = g ( x , y )$  at  $( x , y ) = ( 0 , 0 )$  are abbreviated and we always understand  $g _ { j }$  as  $g _ { j } ( 0 , 0 )$  for  $j = 1 , 2$  and  $g$  as  $g ( 0 , 0 )$  in this table. The Hopf-Hopf bifurcation has not been analyzed in detail and only a particular case is stated. The last column records the linearization around the attracting branch of the critical manifold

| Name      | N.-Form  | Critical, if.                                                                                                                                    | Dx fon: 0 ( )             |
|-----------|----------|--------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Fold      | Eq. (5)  | g > 0                                                                                                                                            | -2                        |
| Pitchfork | Eq. (7)  | s = 1, g > 0\$                                                                                                                                   |                           |
| Transcr.  | Eq. (8)  | g\neq0                                                                                                                                           |                           |
| Hopf      | Eq. (12) | \$t_1 > 0, g > 0                                                                                                                                 | (7)                       |
| Cusp      | Eq. (9)  | \$s = - 1 , g _ 1 = 0 , g _ 2 > 0\$                                                                                                              | \$O_(_2)\$                |
| Bautin    | Eq. (14) | \$_{2}>0,g_{1>0\$ and (a) g 2 = 0 or (b) g 2 = 0, მ282 < 1/2                                                                                     | (7)                       |
| Bog.-Tak. | Eq. (16) | \$s = - 1 , g _ 1 > 0 , g _ 2 = 0\$ s = 1 and (a) g{1 > 0 or (b) g_1 = 0, g_{2 > 0, \$\partial _ { y _ 2 } < - 2\$                               | (2015) (22/75 0           |
| Fold-Hopf | Eq. (20) | \$\theta < 0 , g _ 1 > 0 , g _ 2 = 0\$ \theta > 0, s = 1 and (a) g_1 > 0, or (b) g_1 =0, g_{2} >0 \$\theta > 0 , s = - 1 , g _ 1 > 0 ,\$ g2 < _2 | o • 1 - 1 0 0             |
| Hopf–Hopf | Eq. (25) | Special case only                                                                                                                                | 1 y 1 0 0 0 0 y_2_2 0 2 2 |

To understand the effect of a deterministic smooth invertible normal form transformation (coordinate change)  $u ( x , y ) = ( X , Y ) \in \mathbb { R } ^ { m } \times \mathbb { R } ^ { n } ,$  with  $u \in C ^ { \mathrm { r } } ( \mathbb { R } ^ { m } \times \mathbb { R } ^ { n } ,$  R^{n × R^n) we need the following result, which directly follows from Itô’s formula (Øksendal 2003, p. 44).

<span id="page-14-1"></span>

Lemma 4.1 Consider the fast variable equation for (27)

$$d x _ s = \frac { 1 } { \varepsilon } f ( x _ 5 , y _ s ) d s + \frac { \sigma } { \sqrt { \epsilon } } F ( x _ s , y _ s ) d W _ s ;$$

then, using the notation  $z _ { s } = ( x _ { s } , y _ { s } )$  and  $Z _ { s } = ( X _ { s } , Y _ { s } )$  , we have

$$d X _ 2 ^ { ( l ) } = \left [ \frac { 1 } { \epsilon } \sum _ { j = 1 } ^ { m } \frac { \partial u ^ { ( l ) } } { \partial x _ j } f ^ { ( l ) } ( u ^ { - 1 } ( Z _ j ) ) + \sum _ { j = 1 } ^ { n } \frac { \partial u ^ { ( l ) } } { \partial y _ j } g ^ { ( l ) } ( u ^ { - 1 } ( Z _ { j } ) \right ) + \mathcal { O } \left ( \frac { \sigma ^ 2 } { \epsilon } \right ) \right ] d s$$

$$+ \frac { \sigma } { \sqrt { \epsilon } } F ^ { ( i ) } \left ( u ^ { - 1 } ( Z _ s ) \right ) d W _ s$$

$$= \left [ \frac { 1 } { c } f ^ { ( l ) } ( X _ s , Y _ s ) + C ( 1 ) + C \left ( \frac { \sigma ^ 2 } { c } \right ) \right ] d s + \frac { \sigma } { \sqrt { \epsilon } } F ^ { ( l ) } ( X _ s , Y _ s ) d W , \quad ( 2 8 )$$

where superscripts (i), ( j) denote the ith, resp., jth row/component.

Since  $g ( x _ { s } , y _ { s } ) = \mathcal { O } ( 1 )$  is smaller than the first term, the only term that could be of leading order and obstruct the transformation to normal form for the deterministic part of (27) is of order  $\mathcal { O } ( \sigma ^ { 2 } / \epsilon ) .$  By (A4) we have  $\sigma ^ { 2 } ( \epsilon ) / \epsilon \ll 1 / \epsilon$  which implies that the third term is also of higher-order after the normal form transformation in comparison to the deterministic O(1/-)-term. We now formally truncate (28) by discarding the two terms of order lower than  $\mathcal { O } ( 1 / \epsilon )$  as well as the polynomial terms appearing in f(i)(Xs,Ys) which are of higher-order than the leading normal form terms (e.g. for the fold  $X ^ 2 - Y + \mathcal { O } ( Y ^ 2 , X Y , X ^ 3 ) + \mathcal { O } ( \epsilon ) + \mathcal { O } ( \sigma ^ 2 / \epsilon ) \approx X ^ 2 - Y )$ . On the basis of this formal truncation we now work with (27) where f is chosen from the set of deterministic normal forms discussed in Sect. 3. There are several interesting remarks regarding the formal truncation; see also Sect. 8.

Remark 1 In the deterministic case on the fast time scale, discarding higher-order polynomial and  $\mathcal { O } ( \epsilon )$  terms is well understood for generic fast-subsystem bifurcations as shown, e.g., in Szmolyan and Wechselberger (2001, Proposition 2.1, Sect. 4.1), Krupa and Szmolyan (2001a, Eq. (2.5), Sect. 2.4). Intuitively this is also clear since small perturbations do not change the unfolding of 1- or 2-parameter generic bifurcations for general smooth vector fields (Wiggins 2003).

Remark 2 For the deterministic  $( \sigma = 0 )$  pitchfork and transcritical bifurcations, which are not generic for general smooth vector fields, the O(1)-term in (28) is relevant as shown, e.g., in Krupa and Szmolyan (2001b, Lemma 2.1, Theorem 2.1) in a region of the type (R2) near the singularity. The stochastic early-warning signs in a normally hyperbolic attracting region, such as (R1), are not expected to depend upon these terms (see the discussion of the attracting regime in Berglund and Gentz 2002c) but we do not verify this here and work with the formal truncation.

Remark 3 It might be possible to weaken the assumption (A4) and to give a rigorous proof for a suitable ‘equivalence’ of a given SDE and its normal form. For the deterministic case, topological equivalence is known but for the stochastic case one needs different concepts such as random normal form transformations as suggested by Arnold (1995).

<span id="page-15-0"></span>Once the SDE (27) has been transformed into normal form we study sample paths (xs,ys) that solve (27) as suggested in Berglund and Gentz (2006). By (A0) there exists a deterministic attracting slow manifold

$$C _ c ^ a = \{ ( x , y ) \in \mathbb { R } ^ m \times \mathbb { R } ^ n : x = h _ \epsilon ( y ) \}$$

$$d \xi _ s = d x _ s - D _ y h _ \epsilon ( y _ s ) \, d y _ s$$

$$= \frac { 1 } { e } [ f ( h _ \epsilon ( y _ s ) + \xi _ s , y _ s ) - \epsilon D _ y h _ \epsilon ( y _ s ) g ( h _ \epsilon ( y _ s ) + \xi _ s , y _ s ) ] d s$$

$$+ \frac { \sigma } { \sqrt { \epsilon } } F \left ( h _ e ( y _ s ) + \xi _ s , y _ s \right ) d W _ s .$$

for  $h _ { \epsilon } : { \mathcal { D } } _ { y } \rightarrow { \mathcal { D } } _ { x } .$  The deviation of sample paths from this deterministic slow manifold is  $\xi _ { s } = x _ { s } - h _ { \epsilon } \left ( y _ { s } \right )$  and the variational SDE for  $\xi _ { s }$  is

Let  $y _ { s } ^ { \mathrm { d e t } }$  denote the deterministic solution of (27) (i.e. a solution for  $\sigma = 0 ) .$  For  $\xi _ { s } = 0$  the drift term in (29) satisfies the invariance equation (Zagaris et al. 2004) for a slow manifold

<span id="page-16-3"></span><span id="page-16-0"></span>
$$f \left ( h _ \epsilon \left ( y _ s ^ { \mathrm { d e t } } \right ) , y _ s ^ { \mathrm { d e t } } \right ) - \epsilon D _ y h _ \epsilon \left ( y _ s ^ { \mathrm { d e t } } \right ) g \left ( h _ \varepsilon \left ( y _ s ^ { \mathrm { d e t } } \right ) , y _ s ^ { \mathrm { d e t } } \right ) = 0 .$$

Linearizing (29) around  $\xi _ { s } = 0$  and replacing  $y _ { s }$  by  $y _ { s } ^ { \mathrm { d e t } }$  yields a lowest-order system for the proces \$\_} , yi) given by

<span id="page-16-4"></span> $d \xi _ s ^ l = \frac { 1 } { c } [ D _ x f ( h _ e ( y _ s ^ { \mathrm { d e t } } ) , y _ s ^ { \mathrm { d e t } } ) - \epsilon D _ y h _ c \left ( y _ s ^ { \mathrm { d e t } } \right ) D _ x g ( h _ e \left ( y _ s ^ { \mathrm { d e t } } ) , y _ s ^ { d e t } ) ] \xi _ s ^ l d s$  an  $+ \frac { \sigma } { \sqrt { \epsilon } } F \left ( h _ \epsilon \left ( y _ s ^ { \mathrm { d e t } } \right ) , y _ s ^ { \mathrm { d e t } } \right ) d W _ s ,$  a)  $d y _ s ^ { \mathrm { d e t } } = g ( h _ \epsilon ( y _ s ^ { \mathrm { d e t } } ) , y _ s ^ { \mathrm { d e t } } ) d s .$ 

## For notational simplicity we let

<span id="page-16-2"></span> $A _ \epsilon ( y _ s ^ { \text { d e t } } ) : = D _ x f ( h _ \epsilon ( y _ s ^ { \text { d e t } } ) , y _ s ^ { \text { d e t } } ) - \epsilon D _ y h _ \epsilon ( y _ s ^ { \text { d e t } } ) D _ x g ( h _ \epsilon ( y _ s ^ { \text { d e t } } ) , y _ s ^ { \text { d e t } } ) , y _ s ^ { \text { d e t } } ) ,$   $F _ \epsilon \left ( y _ s ^ { \mathrm { d e t } } \right ) : = F \left ( h _ \epsilon \left ( y _ s ^ { \mathrm { d e t } } \right ) , y _ s ^ { \mathrm { d e t } } \right ) .$  (33)

Note carefully that for  $\epsilon = 0$  we get the matrix  $A _ 0 ( y ) = D _ x f ( h _ 0 ( y ) , y )$  which is precisely the linearization recorded in Table 1. We shall always assume that initial conditions for (31) are deterministic and given by (\_0},y{0) = (0, y\_{0) which corresponds to starting on the deterministic slow manifold. Now we can state an important result about the covariance Cov (\xi\_1) of the linearized process.

Lemma  $\mathbf { 4 . 2 }$  (Berglund and Gentz 2006, pp. 146-147) Let  $X _ { s } : = \sigma ^ { - 2 } \, \mathrm { C o v } ( \xi _ { s } ^ { l } )$  then X\_3 satisfies a fast-slow ODE

<span id="page-16-1"></span>
$$\epsilon \dot { X } = A _ \epsilon ( y ) X + X A _ \epsilon ( y ) ^ T + F _ \epsilon ( y ) F _ \epsilon ( y ) ^ T ,
\dot { y } = g \left ( h _ \epsilon ( y ) , y \right ) .$$

Furthermore, for 0 < \epsilon < 1, the critical manifold for (34) is attracting for y\mathbb D\_{3 and given by

$$\mathcal { C } _ 0 = \{ X \in \mathbb { R } ^ m \times m : A _ 0 ( y ) X + X A _ 0 ( y ) ^ T + F _ 0 ( y ) F _ 0 ( y ) ^ T = 0 \} .$$

Fenichel’s Theorem provides an associated slow manifold  $\mathcal { C } _ { \epsilon } = \{ X = H _ { \epsilon } ( y ) \}$  for  $H _ { \epsilon } : \mathbb { R } ^ { n } \to \mathbb { R } ^ { m \times m } .$  Assuming that the matrix  $H _ { \epsilon } ( y )$  is invertible and that the operator norm  $\| H _ { \epsilon } ^ { - 1 } ( y ) \|$  is uniformly bounded for  $y \in { \mathcal { D } } _ { y }$  one can define the  $\operatorname { c o v a r i a n c e }$  neighborhood

$$\mathcal { B } ( r ) : = \left \{ ( x , y ) \in \mathcal { D } : \left [ x - h _ \epsilon ( y ) \right ] ^ T \cdot H _ \epsilon ( y ) ^ { - 1 } \left [ x - h _ \epsilon ( y ) \right ] < r ^ 2 \right \} .$$

Define the first-exit time of the original process  $( x _ s , y _ s )$  , starting at  $s = s _ 0$ , from a set A as

$$\tau _ { \mathcal { A } } : = \operatorname { i n f } \{ s \in [ s _ 0 , \infty ) : ( x _ s , y _ s ) \notin \mathcal { A } , ( x _ 0 , y _ 0 ) \in \mathcal { A } ) \}$$

<span id="page-17-0"></span>where A is chosen so that τA is a stopping time w.r.t. the filtration generated by  $\{ ( x _ { s } , y _ { s } ) \} _ { s \geq s _ { 0 } } .$ 

Theorem 4.3 (Berglund and Gentz 2003, pp. 149–150) Sample paths stay inside B(r) with high probability. More precisely, there exist K(s,-,σ) and κ> 0 such that  $\mathbb { P } \{ \tau _ { B ( r ) } < \operatorname* { m i n } ( s , \tau _ { D _ { y } } ) \} \leq K ( s , \epsilon , \sigma ) e ^ { - \kappa r ^ { 2 } / ( 2 \sigma ^ { 2 } ) } ,$  where the pre-factor  $K ( s , \epsilon , \sigma )$  grows at most polynomially in its arguments as (-,σ) → (0, 0) and s →∞.

The main conclusion of Theorem 4.3 is that sample paths near normally hyperbolic attracting slow manifolds are metastable, i.e., they stay near the manifold for exponentially long times except when the slow dynamics moves the system near a fast-subsystem bifurcation point so that the stopping time τDy is reached. Theorem 4.3 does not immediately guarantee that we can use moments from the linearized process  $\xi _ { s } ^ { l }$  to approximate the moments of the nonlinear process  $\xi _ { s } .$  For an approach to this problem re-consider the general fast–slow SDE (27). The associated slow flow ODE is  $d y _ { s } ^ { 0 } = g ( h _ { 0 } ( y _ { s } ^ { 0 } ) , \, y _ { s } ^ { 0 } )$  ds. Define  $x _ { s } ^ { 0 } : = h _ { 0 } ( y _ { s } ^ { 0 } )$  and observe that the solutions (xs,ys) of (27) depend implicitly on -. A result complementary to Theorem 4.3 by Kabanov and Pergamenshchikov provides a convenient convergence in probability of the process  $( x _ { s } , y _ { s } )$  to  $( x _ { s } ^ { 0 } , y _ { s } ^ { 0 } )$  as  $\epsilon \rightarrow 0$ .

Theorem 4.4 (Kabanov and Pergamenshchikov 2003, pp. 45–46) Suppose (A0)– (A2) and (A4) hold. We start at s = s0 and consider a final time S> 0 such that (xs,ys) has not left D. Then for any s ∈[s0,S]

<span id="page-17-1"></span>0≤s≤S sup xs − x0 s → 0 and sup P 0≤s≤S ys − y0 s → 0 P

<span id="page-17-2"></span>as - → 0 where P → indicates convergence in probability.

As a direct corollary to this result the linearized process  $\xi _ { s } ^ { l }$  also approximates  $\xi _ { s }$  in probability as both processes tend to the same deterministic limit as  $\epsilon \rightarrow 0$ .

Proposition 4.5 Under the assumptions (A0)–(A2) and (A4) we have  $\operatorname { s u p } _ { 0 \leq s \leq S } | \xi _ { s } - \xi _ { s } ^ { l } | \implies 0$  ,  $a s \in \epsilon \rightarrow 0$ . In particular, we have convergence in distribution  $\xi _ s \xrightarrow { d } \xi _ s ^ l a s \epsilon \rightarrow 0$ .

Proof Observe that Theorem (4.4) can also be applied to the processes  $\xi _ { s }$  and  $\xi _ { s } ^ { l }$  instead of  $x _ { s }$  with  $\tilde { h } _ { 0 } ( y _ { s } ^ { 0 } ) = \xi _ { s } ^ { 0 } \equiv 0$ . This yields

0≤s≤S sup ξs − ξ l s = sup 0≤s≤S ξs − ξ 0 s + ξ 0 s − ξ l s

≤ sup 0≤s≤S |ξs − 0|+ up s≤S ξ l s − 0 → 0. - P 0≤ s

Proposition 4.5 only states that the two stochastic processes converge to the same deterministic process as  $\epsilon \rightarrow 0$ . However, for a metastable approximation one must இ Springer

check how the kth moment approximation depends on the time s and the time-scale separation -. In particular, we are interested in the first and second moments and let

$$\delta _ 1 ( s , \epsilon ) : = \mathbb { E } [ \xi _ s ] - \mathbb { E } [ \xi _ s ^ l ] , \qquad \delta _ 2 ( s , \epsilon ) : = \operatorname { C o v } ( \xi _ s ) - \operatorname { C o v } ( \xi _ s ^ l ) .$$

It is certainly possible to adapt previous results such as the work by Berglund and Gentz (2006) to achieve explicit moment bounds. However, the techniques are rather complicated and based upon martingale methods, Bernstein-type inequalities, subdivision of suitable time intervals and calculating new explicit moment bounds and aim to control probabilities path-wise. Here we are going to develop a very short and essentially ‘algorithmic’ argument for moment bounds for truncated normal forms. The technique is elementary and only uses a suitable difference process, well-known even-moment bounds and the Cauchy–Schwartz inequality; this approach may even have the potential to simplify calculations for path-wise control such as Berglund and Gentz (2002a, Sect. 4).

We shall only discuss moment approximation for the fold bifurcation which provides an outline how moments can be controlled in the general case. The simplest normal form model for a fold bifurcation with additive noise is

<span id="page-18-2"></span><span id="page-18-0"></span>
$$d x _ s = \frac { 1 } { c } \left ( - y _ s - x _ s ^ 2 \right ) d s + \frac { \sigma } { \sqrt { \epsilon } } d W _ s , \quad ( 3 5 )
d y _ s = 1 \, d s ,$$

where we can also view ys = (s − s0) + ys0 as a time variable. The attracting critical manifold is  $C _ { 0 } ^ { a } = \{ ( x , y ) \in \mathbb { R } ^ { 2 } : x = \sqrt { - y } = h _ { 0 } ( y ) \}$  with an associated slow manifold  $C _ { \epsilon } ^ { \mathrm { a } } = \{ x = h _ { \epsilon } ( y ) = h _ { 0 } ( y ) + \mathcal { O } ( \epsilon ) \} .$  Note that for (35) we have  $y _ { s } = y _ { s } ^ { \mathrm { d e t } } .$  Therefore we find that (29) is given by

= 1 -  −2 √−ysξs − ξ 2 s + O(-) ds + σ √- dWs, (36) dys dξs  $d y _ s = 1 \, d s ,$ 

were we are going to formally drop the higher-order term O(-)-term from now on. The linearized problem (31) is

<span id="page-18-1"></span>dξ l s = 1 - (−2 √−ys)ξ l s ds + σ √- dWs,  $d y _ s = 1 \, d s .$  (37)

To analyze the transient behavior we consider the difference process vs :=  $\xi _ { s } - \xi _ { s } ^ { l } .$  It satisfies the differential equation

$$d v _ s = \frac { 1 } { e } [ - y _ s - h _ \epsilon ( y _ s ) ^ 2 - 2 h _ \epsilon ( y _ s ) v _ s - \xi _ s ^ 2 - \epsilon D _ y h _ \epsilon ( y _ s ) ] d s$$

$$= \frac { 1 } { c } [ - 2 \sqrt { - y _ s } v _ s - \xi _ s ^ 2 + \mathcal { O } ( \epsilon ) ] d s , \quad ( 3 8 )$$

where the O(-)-term will again be dropped. We always consider an initial condition  $y _ { 0 }$  at time  $s _ { 0 } = 0$  such that  $y _ { s } = s + y _ { 0 }$  and  $y _ { s } < 0$  for  $s \in [ 0 , s ^ { * } ]$  for some  $s ^ { * } > 0$  such that  $y _ { s }$  remains in the compact region  $\mathcal { D } .$ 

## Lemma 4.6 The expected value of the difference process satisfies the ODE

 $\frac { d } { d s } \mathbb { E } [ v _ s ] = \frac { 1 } { c } \left ( - 2 \sqrt { - y _ s } \mathbb { E } [ v _ s ] - \mathbb { E } [ \xi _ s ^ 2 ] \right ) .$  Proof Subtract (37) from (36) and take the expectation. - □

By the variation of constants formula (Hale 2009, p. 82) the solution of (39) is given by

<span id="page-19-2"></span><span id="page-19-1"></span><span id="page-19-0"></span>
$$\mathbb { E } [ v _ 3 ] = \operatorname { E } [ v _ 0 ] X ( s , s _ 0 ) - \int _ 0 ^ x \frac { \pi \xi \xi _ 0 ^ 2 ] } { \epsilon } X ( s , r ) \, d r \quad ( 4 0 )$$

where  $X ( s , r )$  is the fundamental solution of  $\frac { \mathrm { d } } { \mathrm { d s } } \mathbb { E } [ v _ { s } ] = \frac { 1 } { \epsilon } ( - 2 \sqrt { - y _ { s } \mathbb { E } [ v _ { s } ] )$ . If we can show that E [2] is "small" then (40) provides a way to show that the mean of \_ remains small as well.

Lemma 4.7 (Kabanov and Pergamenshchikov 2003, pp. 20–25) Suppose the stochastic differential equation  $\mathrm { d } X _ { s } = \alpha ( X _ { s } , s ) \, \mathrm { d } s + \beta ( s ) \, \mathrm { d } W _ { s }$  with  $X \in \mathbb { R } ^ { m }$  and  $\beta ( s ) \in \mathbb { R } ^ { m \times k }$  satisfies for  $s \in [ s _ { 1 } , s _ { 2 } ]$  the stability condition  $X ^ { T } \alpha ( X , s ) \leq - \kappa \| X \| ^ { 2 }$  and has uniformly bounded noise term sup\_1n}\_1}|ß(s) \leq M then

<span id="page-19-6"></span><span id="page-19-4"></span><span id="page-19-3"></span>
$$\operatorname { E } [ X _ s ^ 2 p ] \leq p ! \left ( \frac { M ^ 2 } { \kappa } \right ) ^ p . \quad ( 4 1 )$$

Applying Lemma 4.7 to  $\xi _ { s } = X _ { s }$  and (36) we see that  $\kappa = { \cal O } ( 1 / \epsilon )$  and  $M = { \sqrt { \sigma } } / \epsilon \, .$  Therefore using (41) with p = 1 yields

where  $s \in [ 0 , \, s ^ { * } ]$  to ensure normal hyperbolicity with  $\kappa = \mathcal { O } ( 1 / \epsilon ) .$  Using the estimate (42) in (40) and assuming that  $\mathbb { E } [ v _ { 0 } ] = \mathbb { E } [ \xi _ { 0 } - \xi _ { 0 } ^ { l } ] = 0$  we get the inequality

<span id="page-19-7"></span>In particular, we can use the linearized process to approximate the mean

<span id="page-19-5"></span>
$$| \mathbb { E } [ v _ s ] | = | \mathbb { E } [ \xi _ s ] - E [ \xi _ s ^ l ] | \leq \delta _ 1 ( s , \epsilon ) .$$

Next, we define  $V _ s : = \text { V a r } ( \xi _ s ) - \text { V a r } ( \xi _ s ^ l )$ .

Lemma 4.8 The difference process V\_+ for the variance satisfies the ODE

$$\frac { d } { d s } V _ s = \frac { 2 } { c } \left ( - 2 \sqrt { - y _ s } V _ s - \mathbb { E } [ \xi _ s ^ 2 \xi _ s ] + \mathbb { E } [ \xi _ s ^ 2 ] \mathbb { E } [ \xi _ s ] \right ] \mathbb { E } [ \xi _ s ] \Big ] .$$

<span id="page-20-0"></span>Proof A direct calculation using Itô’s formula (Socha 2008, p. 87) shows that

 $\frac { d } { d s } \text { V a r } \xi _ s ) = 2 \mathbb { E } \left [ \frac { 1 } { c } ( - 2 \sqrt { - y _ s \xi _ s } - \xi _ s ^ 2 ) ( \xi _ s - \mathbb { E } [ \xi _ s ] ) \right ] + \frac { \sigma ^ 2 } { c } .$  { ()()().

<span id="page-20-1"></span>(45)

Then using  $\mathrm { V a r } ( \xi _ { s } ) = \mathbb { E } [ \xi _ { s } ^ { 2 } ] - \mathbb { E } [ \xi _ { s } ] ^ { 2 }$  and  $\mathrm { V a r } ( \xi _ { s } ^ { l } ) = \mathbb { E } [ ( \xi _ { s } ^ { l } ) ^ { 2 } ] - \mathbb { E } [ \xi _ { s } ^ { l } ] ^ { 2 }$  gives (44). Lemma 4.9  $| \mathbb { E } [ \xi _ { s } ^ { 2 } \xi _ { s } ^ { l } ] | \leq \mathcal { O } ( \sigma ^ { 3 } ) ~ a n d ~ | \mathbb { E } [ \xi _ { s } ^ { 2 } ] \mathbb { E } [ \xi _ { s } ^ { l } ] | \leq \mathcal { O } ( \sigma ^ { 3 } )$ .

Proof By a combination of Lemma (4.7) and the Cauchy–Schwarz inequality its follows that

$$\mathbb { E } [ \xi _ s ^ 2 \xi _ s ^ l ] \leq \mathbb { E } [ \xi _ s ^ 4 ] ^ { 1 / 2 } \mathbb { E } [ \left ( \xi _ s ^ l \right ) ^ { 2 } ] ^ { 1 / 2 } \leq \mathcal { O } ( \sigma ^ 2 ) \mathcal { O } ( \sigma ) = \mathcal { O } ( \sigma ^ 3 ) .$$

The second result is proven similarly.

<span id="page-20-2"></span>As in the derivation of the bound (43) we now use Lemma 4.8 and Lemma 4.9 to conclude that

where  $\tilde { X } ( s , r )$  is the fundamental solution of  $\frac { d } { d s } \mathbb { E } [ V _ s ] = \frac { 1 } { \epsilon } ( - 4 \sqrt { - y _ s } \mathbb { E } [ V _ s ] )$ . The estimates (43) and (46) require the fundamental solutions of systems of the form

$$\frac { d } { d s } w ( s , r ) = - \frac { k } { c } \sqrt { - s - y _ 0 } w ( s , r ) , \quad w ( r , r ) = 1$$

## (5.7) (-) (-)

<span id="page-20-3"></span>(47)

where  $\kappa > 0$  is a constant; here  $\kappa = 2 , 4$  for the first and second moment estimates. We remark that in (47) the formal condition  $( - s - y _ { 0 } ) ^ { 3 / 2 } \sim \epsilon$  with  $s = 0$  yields the critical scaling  $y \sim \epsilon ^ { 2 / 3 }$  as expected from the loss of normal hyperbolicity near a fold (Krupa and Szmolyan 2001a, p. 291; Berglund and Gentz 2006, p. 87). To estimate  $\delta _ { 1 } ( s , \epsilon )$  and  $\delta _ { 2 } ( s , \epsilon )$  one must consider the integral

$$\int _ 0 ^ x e ^ { \theta ( r ) / \epsilon } d r \quad \text { w i t h } \varphi ( r ) : = \frac { 2 \kappa } { 3 } [ ( - s - y _ 0 ) ^ { 3 / 2 } - ( - r - y _ 0 ) ^ { 3 / 2 } ] . \quad ( 4 8 )$$

Note carefully that (48) has asymptotics that can be determined via Laplace’s method (see Bender and Orszag 1999, pp. 265–267). If no formal truncation, e.g. in (36), is applied there are much more detailed results available in Berglund and Gentz (2002a) using explicit calculations where Laplace-type integrals still appear (Berglund and Gentz 2006). However, it seems that the ideas used here, utilizing the difference process, the direct moment estimates from Lemma 4.7 and the Cauchy–Schwarz inequality, are a simple, and essentially algorithmic, shortcut to lead to a Laplace-type integral.

<span id="page-21-0"></span>Proposition 4.10 Suppose  $( - s + y _ 0 ) = \mathcal { O } ( \epsilon ^ { 2 \alpha } )$  with  $\alpha < 1 / 3$  then  $\int _ 0 ^ { S } e ^ { \varphi ( r ) / \epsilon }$  dr  $\sim$   $\epsilon ^ { 1 - \alpha } \ a s \ \epsilon \rightarrow 0 .$ 

Proof One calculates that  $\varphi ' ( r ) > 0$  for  $r \in [ 0 , s ]$  if  $s < s ^ { * } .$  Then applying the standard asymptotic Laplace approximation at the endpoint \$s (see Bender and Orszag 1999, p. 266, (6.4.19b)) yields

Hence we obtain from (43), (46) and Proposition 4.10 that in the normally hyperbolic regime  $\mathcal { D }$  with  $y = \mathcal { O } ( \epsilon ^ { 2 \alpha } )$  and  $\alpha < 1 / 3$  the moment estimates are

<span id="page-21-1"></span>
$$\delta _ 1 ( s , \epsilon ) = \mathcal { O } ( \sigma ^ 2 \epsilon ^ { - \alpha } ) \quad \text { a n d } \quad \delta _ 2 ( s , \epsilon ) = \mathcal { O } ( \sigma ^ 3 \epsilon ^ { - \alpha } ) .$$

Lemma 4.2 gives for the fold bifurcation the desired moment approximation for the linearized process  $\operatorname { V a r } ( \xi _ { s } ^ { l } ) = \sigma ^ { 2 } [ H _ { \epsilon } ( y ) ]$  so that the approximation result for the variance is

Va (En)=(e)2 [H+(y))+O(e) e-mase-0. (49)

For  $\alpha = 0$  the process is at an  $\mathcal { O } ( 1 )$ -distance from the critical transition point at the fold and  $\mathrm { V a r } ( \xi _ { s } ) = \sigma \left ( \epsilon \right ) ^ { 2 } [ H _ { \epsilon } ( y ) ] + \mathcal { O } ( \sigma \, ( \epsilon ) ^ { 3 } ) .$  As expected, the estimate of variance becomes less accurate the closer sample paths move towards  $( x _ { p } , y _ { p } ) = ( 0 , 0 ) .$  For  $\alpha > 0$  , the error term in formula (49) is asymptotic if and only if  $\sigma ^ { 2 } \gg \sigma ^ { 3 } \epsilon ^ { - \alpha }$  or  $\epsilon ^ { \alpha } \gg \sigma \, .$ 

Note that if  $\epsilon ^ { k _ { 0 } + \alpha } H _ { k _ { 0 } } ( y ) = \mathcal { O } ( \sigma )$  for all  $k \geq k _ { 0 } > 0$  then

since we can absorb the correction terms for the slow manifold of the variance into  $\mathcal { O } ( \sigma ^ { 3 } \epsilon ^ { - \alpha } ) .$  In particular, if  $k _ { 0 } = 1$  then it follows that

<span id="page-21-3"></span><span id="page-21-2"></span>
$$\text { V a r } ( \xi _ s ) = \sigma ^ 2 H _ 0 ( y ) + \mathcal { O } ( \sigma ^ 3 \epsilon ^ { - \alpha } ) .$$

In principle, we could also calculate higher-order corrections to the slow manifold defined by  $X = H _ { \epsilon } \left ( Y \right )$  ; see Berglund and Gentz (2006, p. 147) and Sect. 6. For simplicity, we shall only consider the lowest-order approximation for a general codimensiontwo fast-subsystem bifurcation.

For another fast-subsystem bifurcation, we will get another approximation of the moments as we used  $\sqrt { - y } = x$  for the slow manifold in the fold scenario. However, we still expect that

Cov (n) = 2 [H+ (y)) + 52 (6.5). (51)

where  $H _ { \epsilon } ( y ) = \sum _ { k = 0 } ^ { \infty } \epsilon ^ { k } H _ { k } ( y )$  and  $\delta _ { 2 } ( \epsilon , s )$  denotes a small  $\epsilon$ -dependent error term for the second moments. In fact, the methods we use here based upon moment equations, integral estimates and direct asymptotics all generalize to higher-dimensional

இ Springer

phase space and higher-codimension bifurcations. Hence we conjecture that (51) is still valid for these cases. Although we do not calculate the asymptotic relations here, our approach provides a direct computational method for the relevant scalings.

<span id="page-22-0"></span>It is very important to recall the result is still only local around the attracting slow manifold in a compact set  $\mathcal { D } = \mathcal { D } ( \epsilon )$ . Although  $( x _ p , y _ p ) \in \partial \mathcal { D } ( 0 )$  one always has to use the moment approximations by a linearized process outside of a  $( \epsilon , \sigma ( \epsilon ) )$ - dependent neighborhood of the critical transition point  $( x _ p , y _ p )$ . Small  $( \epsilon , \sigma ( \epsilon ) )$ - dependent neighborhoods (R2) near the bifurcation point have to be considered separately (Berglund et al. 2012; Kuske 1999; Berglund and Gentz 2002c). For earlywarning signs it is very reasonable to ask for the earliest possible statistical indicators. Once a sample path reaches (R2) it is extremely close to a fast jump, so a warning sign may be difficult to utilize in applications.

## 5 Covariance Scaling Laws Near Critical Transitions

To calculate H0(y) we have to solve the algebraic equation

<span id="page-22-2"></span><span id="page-22-1"></span>
$$0 = A _ 0 ( y ) X + X A _ 0 ( y ) ^ T + F _ 0 ( y ) F _ 0 ( y ) ^ T ,$$

where the matrices A0(y) are chosen according to normal form theory from Table 1 (see also (32)–(33) for definitions). It will be convenient to introduce a notation for the symmetric matrix  $F _ { 0 } ( y ) F _ { 0 } ( y ) ^ { T }$  that describes the noise term

 $\left ( N _ { i j } ( y ) \right ) = N ( y ) : = F _ 0 ( y ) F _ 0 ( y ) ^ T \quad ( 5 3 )$  for  $i , \, j \in \{ 1 , \, 2 , \ldots , m \} .$  If  $N ( y )$  is a constant matrix then we deal with purely additive noise while dependence on y indicates multiplicative (or slowly parameterdependent) noise. To distinguish between the small noise asymptotics

$$\epsilon \rightarrow 0 \quad \Rightarrow \quad \sigma = \sigma ( \epsilon ) \rightarrow 0$$

and the approach towards the fast-subsystem bifurcation point y tending to the origin, we use the order notation O∗ y for y → 0. Recall that (A0) specifies what type of double asymptotics we allow and that all results are constrained to a bounded domain i.e. a result  $w ( y ) = \mathcal { O } _ y ^ * ( W ( y ) )$  is to be understood as, for a given sufficiently small  $\epsilon > 0 ,$  and hence a given  $\sigma \left ( \epsilon \right ) > 0 ,$  there exist a compact non-empty domain  $\mathcal { D } _ { y } ( \epsilon ) \subset$   $\mathbb { R } ^ { n }$  with  $0 \in \partial \mathcal { D } ( 0 )$  but  $0 \notin \mathcal { D } ( \epsilon )$  (cf. (R1) in Fig. 1) and constants  $K _ { i } , \, i = 1 , \, 2$  such that

$$K _ 1 W ( y ) \leq w ( y ) \leq K _ 2 W ( y )$$

for all y ∈ Dy (-). In particular, the early-warning signs we are going to derive are for fixed  $( \epsilon , \sigma ( \epsilon ) )$  sufficiently small, a fixed domain  $\mathcal { D } ( \epsilon ) = \mathcal { D } _ { x } ( \epsilon ) \times \mathcal { D } _ { y } ( \epsilon )$  chosen around a slow manifold so that the approximation is good as y tends to the transition point but will eventually break down in a small region near the critical transition that scales with  $\epsilon$  and  $\sigma$  and includes the critical transition point in its boundary

<span id="page-23-1"></span>for  $\epsilon = 0 = \sigma .$  Small  $( \epsilon , \sigma )$  -dependent regions containing a critical transition point require a special analysis and will not be considered; see the remarks on additional literature in Sect. 8.

Furthermore, we agree to the convention that any limit as y → 0 is always understood as the natural one-sided limit if necessary, e.g., O∗ y ( √−y) means y → 0−.

Theorem 5.1 Suppose  $0 < \epsilon \ll 1$  and (A0)-(A4) hold for a fast-subsystem bifurcation with one fast variable (fold, transcritical, pitchfork, cusp) and -> 0 is sufficiently small. Then the variance of the process ξs near an attracting slow manifold approaching the bifurcation satisfies

$$\text { V a r } ( \xi _ s ) = \sigma ^ 2 [ H _ \epsilon ( y ) ] + \delta _ 2 ( s , \epsilon ) ,$$

$$w h e r e ~ H _ { \epsilon } ( y ) = H _ { 0 } ( y ) + \mathcal { O } ( \epsilon ) ~ a n d$$

(V1)  $( F o l d ) H _ 0 ( y ) = \mathcal { O } _ y ^ * ( \frac { N ( y ) } { \sqrt { y } } )$ 

(V2) (Transcritical, pitchfork)  $H _ 0 ( y ) = \mathcal { O } _ y ^ * ( \frac { N ( y ) } { y } )$ 

## (V3) (Cusp) H0(y) = O∗ y2 ( N(y) y2 ); here the slow variable y2 multiplies the linear term in the fast-subsystem normal form (9)

In particular, if δ2(s,-) - σ2 and N(y) is constant then the variance scales, to lowest order, as σ2/ √y for the fold, as σ2/y for the transcritical/pitchfork and as σ2/y2 for the cusp transition.

 $P r o o f$  We can approximate the variance of the process  $\xi _ { s }$  by its linearization  $\xi _ { s } ^ { l }$  if  $\epsilon$  is sufficiently small. The linearized process has variance

<span id="page-23-0"></span>

| Var ξ s l  = σ2 H0(y) + O(-) + δ2(s,-), | (54) |
|---------------------------------------------|------|
|---------------------------------------------|------|

where  $X = H _ { 0 } ( y ) \in \mathbb { R } ^ { + }$  is the solution of

$$0 = 2 A _ 0 ( y ) X + N ( y ) \Rightarrow X = H _ 0 ( y ) = - \frac { N ( y ) } { 2 A _ 0 ( y ) } . \quad ( 5 5 )$$

The non-degeneracy assumptions of the four bifurcations considered are satisfied. By using normal forms, we know from Table 1 that A0(y) = O∗ y ( √y) for the fold transition, A0(y) = O∗ y (y) for the transcritical and pitchfork transitions while A0(y) = O∗ y2 (y2) for the cusp transition. Direct substitution of these results for A0(y) into (55) gives the result. -

The codimension-one fold and the transcritical/pitchfork case in Theorem 5.1 can also be inferred from previous work; see e.g. Berglund and Gentz (2006). In fact, rigorous proofs without formal truncation are available. In these results the higherorder terms do not seem to influence the scaling law in region (R1); this is one of the motivations to consider a formal truncation. The stochastic cusp, and all the following codimension-two results, have not been considered previously. It should be noted that for fast subsystems with dimension greater than one the stochastic scaling effects are much more interesting as the next result shows.

<span id="page-24-1"></span>Theorem 5.2 Suppose 0 <- - 1 and (A0)–(A4) hold for a fast-subsystem bifurcation with two fast variables (Hopf, Bogdanov–Takens, Bautin) and -> 0 is sufficiently small. Then the covariance matrix of the process ξs near an attracting slow manifold approaching the bifurcation satisfies

$$\text { C o v } ( \xi _ s ) = \sigma ^ 2 [ H _ \epsilon ( y ) ] + \delta _ 2 ( s , \epsilon ) ,$$

where  $H _ \epsilon ( y ) = H _ 0 ( y ) + \mathcal { O } ( \epsilon )$  and

## (V4) (Hopf, Bautin)

| \$H _ 0 ( y )\$ |                                            |                                              |
|-----------------|--------------------------------------------|----------------------------------------------|
| ⎛               | −2N11(y)y2+2N12(y)y+N11(y)+N22(y) 4y(y2+1) | N11(y)−N22(y)−2N12(y)y 4(y2+1)               |
|                 | N11(y)−N22(y)−2N12(y)y 2                   | −2N22(y)y2−2N12(y)y+N11(y)+N22(y) ⎠ 4y(y2+1) |

In particular, N is a constant matrix with  $N _ { 1 1 } + N _ { 2 2 } \neq 0$  then

H0(y) = ⎛ ⎝ N11−N22 O∗ y ( + O∗ y ) 1122 () O∗ 4 + O∗ ( 1 ) y (y) ⎞ ⎠

(V5) (Bogdanov-Takens; we set  $\mathcal { O } _ y ^ * ( \sqrt { - y _ 1 } ) = k \sqrt { - y _ 1 } f o r A _ 0 ( y ) )$ 

$$H _ 0 ( y )$$

⎛ −N22(y)+2kN12(y)√−y1±2N11(y)√−y1+N11k2y1 ±4ky1 −N11(y) 2 −N11(y) 2 - - ±2N11(y)+N22(y)y1/(−y1)3/2 ⎠

In particular, if N is a constant matrix and N22 = 0, then

<span id="page-24-0"></span>H0(y) = ⎛ ⎝ O −N11 y ( 2 ±N11 y1 ) − k + O∗ 2 ( 1 ) ⎞ ⎠

Proof The proof follows the same outline as the proof of Theorem 5.1. Therefore we shall only detail the calculations for the proof of (V4). We can again reduce to the linearized process and apply the formula

$$\text { C o v } ( \xi _ s ) = \sigma ^ 2 ( H _ 0 ( y ) + \mathcal { O } ( \epsilon ) ) + \delta _ 2 ( s , \epsilon ) .$$

Denote the elements of the scaled covariance matrix as follows:

X = σ −2 Cov ξ l s  := v12 v22 v11 v12 .

<span id="page-25-0"></span>

## Using the normal form matrix A0(y) from Table 1 we calculate

$$0 = A _ 0 ( y ) X + X A _ 0 ( y ) ^ T + N ( y )$$

= −v12 + v11yv12y − v22 v11 + v12yv12 + v22y + −v12 + v11yv11 + v12y v12y − v22 v12 + v22y

$$+ \left ( \frac { N _ 1 1 ( y ) } { N _ 1 2 ( y ) } \right )$$

= N12(y) + v11 − v22 + 2v12yN22(y) + 2v12 + 2v22y N11(y) − 2v12 + 2v11yN12(y) + v11 − v22 + 2v12y . (57)

Equation (57) yields three independent conditions. Hence we get a linear system

⎛ ⎝ 2y 0 −2 02y 2 1 −12y ⎞ ⎠ ⎛ ⎝ v11 v22 v12 ⎞ ⎠ = ⎛ ⎝ −N11(y) −N22(y) −N12(y) ⎞ ⎠,

which can be solved for  $( v _ { 1 1 } , v _ { 2 2 } , v _ { 1 2 } )$ . This result can be substituted as  $X = H _ { 0 } ( y )$  in (56) and this yields the first part of (V4). If N is a constant matrix then direct asymptotics shows that

$$v _ { 1 1 } \sim - \frac { N _ 1 + N _ 2 } { 4 y } = \mathcal { O } _ 2 ^ 2 \left ( \frac { 1 } { y } \right ) , \quad v _ 2 2 \sim - \frac { N _ 1 + N _ 2 } { 4 y } = C _ y ^ 2 \left ( \frac { 1 } { y } \right )$$

where y → 0− as we approach the critical transition via the attracting slow manifold. For the covariance we get

$$v _ { 1 2 } \sim \frac { N _ { 1 1 } - N _ { 2 2 } } { 4 } - \frac { 2 N _ { 1 2 } } { 4 } y = \frac { N _ { 1 1 } - N _ { 2 2 } } { 4 } + \mathcal { O } _ { 3 2 } ^ { 2 6 } ( y ) .$$

The result for the Bogdanov–Takens transition follows by the same techniques. -

Before we continue to codimension-two bifurcations in R3 and R4, let us interpret the results of Theorem 5.2 for  $\delta _ { 2 } ( s , \epsilon ) \ll \sigma ^ { 2 } .$  For the Hopf transition with a fixed noise level  $\sigma > 0$  we have found that the variance of the coordinates increases as O∗ y (1/y) as the bifurcation point is approach with y → 0. This result is expected as we already saw an increase in variance for the one-dimensional fast-subsystem bifurcations. However, for the covariance the additive noise case with a constant matrix N yields

$$\frac { N _ 1 - N _ 2 } { 4 } + \mathcal { C } _ y ^ * ( y ) .$$

This implies that the covariance tends to a constant as y → 0; even more surprisingly, for the reasonable assumption of equal individual diffusion  $N _ { 1 1 } = N _ { 2 2 }$  we see that the covariance tends to zero as the bifurcation is approached. Hence we can already conclude that measuring covariances can also provide important information to predict critical transitions. For the Hopf transition with multiplicative noise, let

us just consider the simplest case of linear multiplicative noise without correlation  $N _ { 1 1 } ( y ) = c _ { 1 } y , N _ { 2 2 } ( y ) = c _ { 2 } y , N _ { 1 2 } ( y ) = 0$ . Then we find

$$\text { V a r } ( \xi _ { 1 , s } ) \sim - \frac { ( c _ 1 + c _ 2 ) y } { 4 y } - \frac { 2 c _ 1 y ^ 3 } { y } = \mathcal { O } _ y ^ * ( 1 ) + \mathcal { O } _ y ^ 2 ( y ^ 2 ) , \quad \text { i f } c _ 1 \neq - c _ 2 ,
\text { V a r } ( \xi _ { 2 , s } ) \sim - \frac { ( c _ 1 + c _ 2 ) y } { 4 y } - \frac { 2 c _ 2 y ^ 3 } { y } = \mathcal { O } _ y ^ * ( 1 ) + \mathcal { O } _ y ^ 2 ( y ^ 2 ) , \quad \text { i f } c _ 1 \neq - c _ 2 ,$$

$$\text { C o v } ( \xi _ { 1 , s } , \xi _ { 2 , s } ) \sim - \frac { ( c _ 1 - c _ 2 ) y } { 4 } = \mathcal { O } _ y ^ * ( y ) , \quad \text { i f } c _ 1 \neq c _ 2 .$$

<span id="page-26-0"></span>Therefore measuring the variance alone is not expected to yield valuable information; indeed, variance tending to a constant could be interpreted as a normally hyperbolic regime without critical transitions for additive noise (Kuehn 2011). Obviously one could discuss further interesting scalings depending on the matrix N(y). It should be clear from the formulas (V1)–(V5) and the previous discussion how to approach these situations as long as the system is in normal form near the bifurcation point. We proceed to look at some results for the remaining codimension-two bifurcations.

Theorem 5.3 Suppose 0 <- - 1 and (A0)–(A4) hold for a codimension-two fastsubsystem bifurcation with at least three fast variables (Gavrilov–Guckenheimer, Hopf-Hopf). Assume that  $\epsilon$  is sufficiently small and that  $N = N ( y )$  is a constant matrix. Then the covariance matrix of the process ξs near an attracting slow manifold approaching the bifurcation satisfies

$$\text { C o v } ( \xi _ s ) = \sigma ^ 2 [ H _ \epsilon ( y ) ] + \delta _ 2 ( s , \epsilon ) ,$$

$$w h e r e ~ H _ { \epsilon } ( y ) = H _ { 0 } ( y ) + \mathcal { O } ( \epsilon ) ~ a n d$$

(V6) (Gavrilov-Guckenheimer) if  $N _ { 1 1 } \neq 0$  and  $N _ { 2 2 } + N _ { 3 3 } \neq 0$  then

| ⎛ √ 1 y1                 | N13        | N12 ω      |
|--------------------------|------------|------------|
| H0(y) = O∗ y ⎜ ⎜ ⎜ N13 ω | y2 1       | N22−N33 4ω |
| N12                      | N22−N33 4ω | 1 y2       |

(V7) (Hopf-Hopf, special case: A0(y) given by (26)) if  $N _ { 1 1 } + N _ { 2 2 } \neq 0$  and  $N _ { 3 3 } +$   $N _ { 4 4 } \neq 0$  then

|              |             | N11−N22 4ω1 ω 1−ω 2 ω 1−ω 2 | N14ω2−N23ω1           | −N24ω1−N13ω2          |
|--------------|-------------|-----------------------------|-----------------------|-----------------------|
|              | N11−N22     | 1 y1                        | N13ω1+N24ω2 ω2 1−ω2 2 | N14ω1−N23ω2 ω2 1−ω2 2 |
| H0(y) = O∗ y | N14ω2−N23ω1 | N13ω1+N24ω2 ω 1−ω 2         | 1 y2                  | N33−N44 4ω2           |
|              | N13ω2       | N14ω1−N23ω2                 | N33−N44 4ω2           | 1 y2                  |

We shall omit the calculations for the proof of Theorem 5.3, as they follow the same steps as the proofs of Theorems 5.1–5.2. We remark that the solution of the algebraic equation (52) becomes much more cumbersome for systems in R3 and R4 and

<span id="page-27-0"></span>we compared our solution to the results obtained by a computer algebra system (Research Inc 2010). Another important note on Theorem 5.3 is that we do not have to assume explicitly that  $\omega _ { 1 } \neq \omega _ { 2 }$  for the Hopf-Hopf bifurcation since this is included in assumption (A2). The  $1 : 1$  resonance case at a Hopf-Hopf bifurcation  $\omega _ { 1 } = \omega _ { 2 }$  (see van Gils et al. 1990; Guckenheimer and Holmes 1983) naturally appears as a special case in our analysis. In particular, when |ω2 1 −ω2 2| is small then the covariances of the two-by-two off-diagonal blocks in (V7) can also get large near a Hopf–Hopf critical transition.

## 6 Double-Singular Variance Asymptotics for the Fold

In the last section we have computed the leading-order term for the covariance near a critical transition for all fast-subsystem bifurcations up to codimension two. In current applications of critical transitions one frequently encounters the fold bifurcation. From a mathematical viewpoint, the fold bifurcation is the lowest slow codimension, lowest fast dimension generic bifurcation without further assumptions. Both reasons warrant a more detailed asymptotic study to determine higher-order correction terms to the formula

## Var(ξs) = σ2  O∗ y √y 1 + O(-) + O -α σ3

from Theorem 5.1 for additive noise. We can always assume a preliminary normal form transformation (Mishchenko and Rozov 1980; Kuznetsov 2004) and consider on the slow time scale

<span id="page-27-2"></span>dx = 1 (y − x2) ds + σ √- dWs, (58) dy =−1ds, -

<span id="page-27-1"></span>where we assume additive noise to simplify the algebraic manipulations to follow. We also refer to Fig. 1 and consider the attracting branch  $C _ 0 ^ a = \{ ( x , y ) \in \mathbb { R } ^ 2 : x = \sqrt { y } =$  h0(y)} of the critical manifold. Fenichel’s Theorem provides an attracting slow manifold  $C _ { \epsilon } ^ { a } = \{ ( x , y ) \in \mathbb { R } ^ { 2 } : x = h _ { \epsilon } ( y ) = h _ { 0 } ( y ) + \mathcal { O } ( \epsilon ) \} .$  A converging series expansion for  $C _ { 0 } ^ { a }$  can easily be derived by direct regular asymptotics where convergence of the asymptotic series is guaranteed by Fenichel’s Theorem.

## Lemma 6.1 The attracting slow manifold Ca - for the fold bifurcation normal form is given by

$$h _ e ( y ) = \sqrt { y } + c \frac { 1 } { 4 y } - c ^ 2 \frac { 5 } { 3 2 y ^ 3 / 2 } + c ^ 3 \frac { 1 5 } { 6 4 y ^ 4 } - \epsilon ^ 4 \frac { 1 1 0 5 } { 2 0 . 8 y ^ 3 / 2 } + C ( \epsilon ^ 5 ) . \quad ( 5 9 )$$

Setting  $\xi _ s = x _ s - h _ \epsilon ( y )$  and using Lemma 4.2 for (58) we find that the scaled s ξs - (y ξs variance  $X _ { s } = \sigma ^ { - 2 }$  Var( $\xi _ { s } )$  satisfies the ODE

<span id="page-28-1"></span><span id="page-28-0"></span>-X=−4h- (y)X + 1, ˙ (60)

<span id="page-28-2"></span>The attracting critical manifold of (60) is given by  $\mathcal { C } _ { 0 } = \{ ( X , \, y ) \in \mathbb { R } ^ { 2 } : X = H _ { 0 } ( y ) \} .$  Fenichel’s Theorem yields an associated attracting slow manifold  $\mathcal { C } _ { \epsilon } = \{ ( X , y ) \in \mathbb { R } ^ { 2 }$  :  $X = H _ { \epsilon } ( y ) = H _ { 0 } ( y ) + { \cal O } ( \epsilon ) \} .$  We already know from the proof of Theorem 5.1 that  $H _ { 0 } ( y ) = 1 / ( 4 \sqrt { y } ) .$ 

Proposition 6.2 The attracting slow manifold Ca - associated to (60) has an asymptotic expansion given by

$$H _ e ( y ) = \frac { 1 } { 4 \sqrt { 5 } } - \epsilon \frac { 3 } { 3 2 y ^ 2 } + \epsilon ^ 2 \frac { 7 } { 6 4 y ^ 2 / 2 } - \epsilon ^ 3 \frac { 2 0 1 } { 1 0 2 4 y ^ 5 } + \epsilon ^ 4 \frac { 3 8 3 7 } { 3 1 3 2 y ^ 3 / 2 } + C ' ( \epsilon ^ 5 ) . \quad ( 6 1 )$$

Terms of order O(-5) or higher are omitted but can easily be calculated from a recursive solution of algebraic equations.

Proof We make the ansatz  $H _ { \epsilon } ( y ) = H _ { 0 } ( y ) + \epsilon H _ { 1 } ( y ) + \epsilon ^ { 2 } H _ { 2 } ( y ) + \cdots$  Using this ansatz and the result from Lemma 6.1 in (60) we get a hierarchy of algebraic equations at different orders

$$0 = 1 - 4 h _ 0 ( y ) H _ 0 ( y )$$

dHk−1 dy = 4  ij : i+j=k Hi(y)hj (y)

where  $k \in \{ 1 , \, 2 , \, \ldots \} .$  The result (61) follows by direct calculation.

<span id="page-28-3"></span>-

We expect that the expansion up to fourth order of  $H _ { \epsilon }$  is sufficient for all practical purposes. Recall from the end of Sect. 4 that the condition  $\epsilon ^ { k _ { 0 } + \alpha } H _ { k _ { 0 } } ( y ) = \mathcal { O } ( \sigma )$  determines whether terms of the expansion for  $H _ \epsilon$  can be moved to the higher-order correction  $\mathcal { O } ( \sigma ^ { 3 } / \epsilon ^ { \alpha } ) .$  Proposition  $6 . 2$  yields the conditions

y(3k0+1)/2 = O(σ) for k0 ∈{1, 2,...}. (62) -0+α

For the fold bifurcation, we know that the critical scaling of y to stay inside the normally erbolic regime is y ∼ -2/3; see Sect. 2 and assumption (A0) as well as .1. S hyp Lemma 6.1. Suppose  $y \sim \epsilon ^ { 2 \alpha }$  for some  $\alpha < 1 / 3$  and use the scaling in (62) for  $k _ { 0 } = 1$  then  $\epsilon ^ { 1 - 3 \alpha } = \mathcal { O } ( \sigma )$  is the condition to move all slow manifold correction terms into the higher-order for the variance estimate; for  $\alpha = 0$  this condition obviously reduces to the known fact  $\epsilon = \mathcal { O } ( \sigma )$  from (50).

Using the critical scaling  $2 \alpha = 2 / 3$  in (62) we get the condition  $\epsilon ^ { 1 - 1 } = 1 = \mathcal { O } ( \sigma )$  which can never hold under assumption that  $\sigma ( \epsilon ) \to 0$  as  $\epsilon \to 0$  by assumption (A4). Therefore, the slow manifold approximation in (R1) obtained by the linearized process  $\xi _ s$  for the moments is not valid in (R2).

<span id="page-29-0"></span>

## 7 Applications

We are going to present five applications to illustrate the previous results. We also indicate how novel conclusions about the applications follow from the theory.

## 7.1 A Climate Box-Circulation Model

<span id="page-29-1"></span>The Stommel model (Stommel 1961) describes the North Atlantic Thermohal ine  $\mathrm { ~ C i r c u l a t i o n ~ }$  (THC) by two boxes  $B _ { 1 }$  and  $B _ { 2 }$  representing low and high latitudes, respectively. An atmospheric freshwater flux and differences in insolation can induce temperature and salinity differences  $\Delta T = T _ 1 - T _ 2$  and  $\Delta S = S _ 1 - S _ 2$ . The resulting system has an Atlantic northward surface current and an Atlantic southward bottom current. For a version of Stommel’s box model (Cessi 1994) it can be shown that (ΔT, \Delta S) obey a two-dimensional fast-slow system where the temperature difference represents the fast variable (Berglund and Gentz 2002b). After reduction to an attracting slow manifold and a re-scaling of the variables the dynamics reduces to

 $\dot { Y } = \mu - Y ( 1 + \eta ^ 2 ( 1 - Y ) ^ 2 ) \quad ( 6 3 )$  where  $Y$  represents the salinity difference, we fix  $\eta ^ { 2 } = 7 . 5$  and  $\mu$  is a parameter proportional to the atmospheric freshwater flux. Obviously the freshwater flux can also be viewed as a dynamical variable and we assume that it changes slower than Y. Furthermore we assume that (63) is subject to small stochastic perturbations which is reasonable if we decide not to model the system in more detail. Setting x := Y and  $y : = \mu$  we get another two-dimensional fast-slow system

<span id="page-29-2"></span>
$$d x _ 5 = \frac { 1 } { \epsilon } [ y _ 5 - x _ 5 ( 1 + 7 . 5 ( 1 - x _ 5 ) ^ 2 ) ] d s + \frac { \sigma } { \sqrt { \epsilon } } F ( y _ 5 ) d W _ s ,$$

$$d y _ s = g ( x _ s , y _ s ) d s .$$

The deterministic critical manifold is  $C _ { 0 } = \{ ( x , y ) \in \mathbb { R } ^ { 2 } : y = x ( 1 + 7 . 5 ( 1 - x ) ^ { 2 } ) = :$  h\_0(x)], which is immediately recognized as a classical S-shaped (or cubic) fastsubsystem nonlinearity. There are two fold points (fast-subsystem fold bifurcations) at

$$( x ^ - , y ^ - ) = \left ( \frac { 1 } { 1 5 } ( 1 0 - \sqrt { 1 5 } ) \cdot \frac { 1 1 } { 9 } + \frac { 1 } { \sqrt { 1 5 } } \right ) \quad \text { a n d }$$

$$( x ^ + , y ^ + ) = \left ( \frac { 1 } { 1 5 } ( 1 0 + \sqrt { 1 5 } ) \cdot \frac { 1 1 } { 9 } - \frac { 1 } { \sqrt { 1 5 } } \right ) .$$

The critical manifold splits into three parts  $C _ 0 ^ { a , - } : = C _ 0 \cap \{ x < x _ - \}$ ,  $C _ 0 ^ r : = C _ 0 \cap$   $\{ x ^ - < x < x ^ + \}$ , and  $C _ 0 ^ { a , + } : = C _ 0 \cap \{ x > x ^ { + } \}$  where  $C _ 0 ^ { a , \pm }$  are attracting and  $C _ 0 ^ r$  is repelling. The lower branch  $C _ { 0 } ^ { a , - }$  represents small salinity difference which corresponds to a weak THC. The upper branch  $C _ { 0 } ^ { a , + }$  corresponds to a strong THC which can be viewed as the present state of the climate. A critical transition from a strong to

1.2

(b)

| 0.  | 0.015 |     |
|-----|-------|-----|
| 95  | 1.15  | 1.3 |
| 1.0 | 1.05  |     |

.04 y

<span id="page-30-0"></span>100

<span id="page-30-1"></span>Fig. 2 Illustration of the different techniques (M1)–(M4) to approximate the variance Var(x(y)); we use the Stommel–Cessi model (64) with parameters given in (65). (a) Typical time series (black) near the attracting critical manifold Ca,+ (red) up to the fold point (x+,y+) (black dot). We also show two sliding windows (green) where the dashed green line is a linear trend and the solid green line is given by Ca,+ 0 i.e. the green curves are used for linear and CM detrending, respectively. (b) Detrended time series xd from (a) corresponding to the two (green) sliding windows. (c) Zoom near y = 1.05; five sample paths are shown. The dots (magenta) mark the five points of the paths at y = 1.05. To calculate the variance  $\operatorname { V a r } ( x ( y = 1 . 0 5 ) )$  one simulates many paths.  $\mathbf { ( d ) }$  Simulation of the fast subsystem of (64) with  $y = 1 . 0 5$  for a fixed fast time  $t \in [ 0 , 1 0 0 ]$  (Color figure online)

a weak THC would mean a significant cooling of the mild European climate. Therefore, we shall focus on the critical transition  $( x ^ { + } , \, y ^ { + } )$  with initial conditions on  $C _ { 0 } ^ { a , + }$ . The initial condition will be fixed at  $( x _ { 0 } , y _ { 0 } ) = ( x _ { 0 } , \, 3 / 2 ) \in C _ { 0 } ^ { a , + }$  which roughly corresponds to the drop point (Kolesov et al. 1994) on the upper attracting critical manifold after a transition at (x−,y−).

## We start by simulating (64) using an Euler–Maruyama method (Highham 2001) using

 $\epsilon = 0 . 0 1 , \quad \sigma = 0 . 0 1 , \quad F ( y ) \equiv 1 , \quad g ( x , y ) \equiv - 1 , \quad ( 6 5 )$  where the assumptions on g mean that one may also interpret y as a time variable. A typical sample path is shown in Fig. 2(a); the path is stopped at a final value y = 0.95. We want to estimate the variance Var(ys) from a time series

<span id="page-30-2"></span>
$$y _ 0 = y _ { s _ 0 } , y _ { s _ 1 } , \dots , y _ { s _ N } = 0 . 9 5 , \quad x _ { s _ 0 } , x _ { s _ 1 } , \dots , x _ { s _ N } .$$

The values  $x _ { s _ j } = : x _ j$  can be viewed as functions of  $y$  since  $y _ s = ( s - s _ 0 ) + y _ 0$  and we indicate this by writing Var(x(y)) := Var(xs). The goal is to estimate the variance. There are several possibilities to extract an approximation:

(M1) Consider a single time series. Select a moving window of fixed length M and compute the sample variance for  $M + 1$  consecutive points  $x _ { j } , \dots , x _ { j + M }$  ; see Fig. 2(a)–(b). This provides an estimate for the variance Var(x(y)) roughly at the midpoint of the moving window 1 M k=0 yj+k . The idea is that if the M window is sufficiently small and we have sufficiently many data points inside each window then we can calculate a good approximation to Var(x(y)) for each y. (M2) Consider a single time series as for (M1). We can remove a given trend from (66) before calculating the variance. For example, interpolating (66) linearly and subtracting the resulting linear function from the time series yields a variance estimate with linear detrending. Another natural possibility is to remove the critical manifold as a trend; we call this critical manifold (CM) detrending. See also Fig. 2(a)–(b). (M3) Another possibility is to consider a large number  $R$  of time series  $x _ { 0 } ^ { ( r ) } , x _ { 1 } ^ { ( r ) } , \dots ,$   $x _ { N } ^ { ( r ) }$  for  $r \in \{ 1 , 2 , \ldots , R \}$  and then calculate the variance  $\operatorname { V a r } ( x ( y _ { j } ) )$  at  $y _ { j }$  as the sample variance of  $\{ x _ i ^ { ( 1 ) } , x _ j ^ { ( 2 ) } , \dots , x _ j ^ { ( R ) } \}$ . This idea is illustrated in Fig. 2(c) and avoids the moving window technique. However, it does require multiple time series passing near the same critical point. (M4) Instead of simulating the entire SDE (64) we can also assume that y = yj is constant, simulate the fast subsystem for a sufficiently long time and then calculate Var(x(yj )) from this fast-subsystem time series; see Fig. 2(d).

Each of the methods (M1)–(M4) has different advantages and disadvantages. A direct sample variance measurement using the sliding-window technique (M1) does include the curvature of the critical manifold in the estimate as demonstrated in Kuehn (2011). Linear detrending requires no a priori knowledge about the dynamics but can obviously not remove curvature near the fold point. CM detrending corresponds to the change of variable  $\xi _ s : = x _ s - h _ 0 ( y _ s )$  which is closest to the theoretical situation discussed in Sects. 4–6. However, this requires a priori knowledge of the critical manifold. The method (M3) requires many sample paths which is a restriction while the method (M4) requires the ability to simulate/measure the fast subsystem for a long time. In Fig. 3 we compare the different methods for the Stommel–Cessi model. Figures 3(a)–(e) provide the variance estimates together with a least squares fit of

<span id="page-31-0"></span>
$$\text { V a r } ( x ( y ) ) = \frac { A } { \sqrt { y - y ^ 2 } } \quad ( 6 7 )$$

with fitting parameters A and yc. The results in Fig. 3 show that all methods can capture the variance increase as predicted by the theory. The sliding-window technique seems to deviate the most from the theory compared to the other four methods but it requires the least amount of data as one basically produces a plot similar to Fig. 3(a) with just a single time series. By fitting (67) we also obtain an

| x 10 |     |       | x 10 |       |     |     |
|------|-----|-------|------|-------|-----|-----|
|      |     | (a)   |      |       | (b) |     |
| x 10 | 1.2 | 1.4 y | x 10 | 1.2 y |     | 1.4 |
|      |     | (c)   |      |       | (d) |     |
|      | 1.2 | Y     |      | 1.2   |     | 1.4 |
|      |     |       |      | 0.95  |     |     |

<span id="page-32-0"></span>Fig. 3 Comparison of different methods to estimate the variance  $V = \mathrm { V a r } ( x ( y ) )$  for the Stommel-Cessi model (64) with parameters given in (65). The black curves in (a)–(e) indicate the variance estimate and the green curves are obtained by least squares fit of (67). (a) Sliding-window technique (M1) without detrending, average over 1,000 sample paths. (b) Sample paths “pointwise variance” (M3), average over 1,000 sample paths. (c) Sliding window with linear detrending (M2), average over 100 sample paths. (d) Sliding window with CM detrending, average over 100 sample paths. (e) Fast-subsystem simulation (M4) for a fast time  $t \in [ 0 , 1 0 0 ]$ . (f) The critical manifold  $( r e d / b l u e )$  with fold point (black) is shown. The green markers indicate the estimators for yc from a least squares fit of (67) plotted at the same x-value as the fold point; the green star “\*” is the lower bound estimate for yc from (a) and (e), the green circle “o” marks yc for (b), the green plus “+” corresponds to (c) and the green “×” marks yc for (d) (Color figure online)

estimate for the critical transition point yc which is slightly delayed due to positive -. All techniques capture this effect. We get the estimate that yc ∈[0.92, 0.95] which is a very good prediction compared to direct simulations. Overall one may conclude that the theoretical predictions of variance increase near a fold point apply very well in the context of the Stommel–Cessi model (64) and that the different time series analysis methods all have advantages as well as disadvantages depending on the situation. Obviously we do not make any claims about the real THC with our calculations as this requires the analysis of temperature data sets.

## 7.2 Epidemics on Complex Adaptive Networks

Consider a network of social contacts and a disease that can be spread via these contacts as described in Gross et al. (2006). Individuals of the population correspond to nodes (or vertices) and social contacts correspond to undirected links (or edges). Denote the total number of nodes by N and the number of links by

K and assume that N and K are constant; define the mean degree μ := 2K/N. The dynamical states of the nodes are either susceptible or infected giving classical SIS dynamics. If a link between an infected and a susceptible node exists, then the susceptible node becomes infected with probability p at each time step. Infected nodes recover to susceptible status with probability r. Susceptibles might try to change their connection from an infected node to a susceptible one. To model this effect we assume that the network is adaptive so that the topology of the network influences the dynamics of the nodes and vice versa. We use the following dynamical variables to describe the SIS adaptive network:

x1 := # {infected} = “density of infected individuals”,

 $x _ 2 : =$  # {links between infected and infected} N = “per capita density of II-links” # {links between susceptible and susceptible} N = “per capita density of SS-links”.

Note that the density of susceptible individuals is (1 − x1) and the per capita density of SI-links is (μ/2 − x2 − x3). To capture the full adaptive network dynamics one would have to take into account also triples (triangle subgraphs) and all other higherorder (network) moments. We use the moment closure pair approximation (Keeling et al. 1997) to express the higher-order moments in terms of x, which yields (Gross et al. 2006)

<span id="page-33-0"></span>
$$x ' _ 1 = p \left ( \frac { \mu } { 2 } - x _ 2 - x _ 3 \right ) - r x _ 1 ,$$

<span id="page-33-1"></span>
$$x ' _ 2 = p \left ( \frac { \mu } { 2 } - x _ 2 - x _ 3 \right ) \left ( \frac { \frac { \mu - x _ 2 - x _ 3 } { 1 - x _ 1 } + 1 \right ) - 2 r x _ 2 , \quad ( 6 8 )$$

x 3 = (r + w) μ 2 − x2 − x3 − 2p(μ 2 − x2 − x3)x3 1 − x .

For our analysis we fix the following parameters:

$$r = 0 . 0 0 2 , \quad w = 0 . 4 , \quad N = 1 0 ^ 5 , \quad K = 1 0 ^ 6 \quad \Rightarrow \quad \mu = 2 0 . \quad ( 6 9 )$$

Assume that p is a slow variable and increases over time. For example, we could think of a virus that evolves towards a more infectious variant in time. Using the standard notation for slow variables we let  $y : = p$  and assume  $y ' = \epsilon$ . It is also reasonable to consider the scenario that the density of infected nodes and the link densities can exhibit stochastic fluctuations; in particular, this might lead to a model that is more realistic than the moment closure ODEs. Combining this assumption, the slow equa-

## tion, and (68), we get

<span id="page-34-0"></span> $d x _ 1 = \frac { 1 } { c } \left [ y \left ( \frac { \mu } { 2 } - x _ 2 - x _ 3 \right ) - r x _ 1 \right ] d s + \frac { \sigma _ 1 } { \sqrt { \epsilon } } d W ^ { ( 1 ) } ,$   $d x _ 2 = \frac { 1 } { \epsilon } \left [ y \left ( \frac { \mu } { 2 } - x _ 2 - x _ 3 \right ) \left ( \frac { 2 - x _ 2 - x _ 3 } { 1 - x _ 1 } + 1 \right ) - 2 r x _ 2 \right ] d s + \frac { \sigma _ 2 } { \sqrt { \epsilon } } d W ^ { ( 2 ) } ,$  (70) dx3 = 1 -  (r + w) μ 2 − x2 − x3 − 2y(μ 2 − x2 − x3)x3 1 − x1 ds + σ3 √- dW(3) ,

## dy = 1ds,

where we omit the subscript  $s$  for  $x _ { s }$  and  $W _ { s } = ( W _ { s } ^ { ( 1 ) } , W _ { s } ^ { ( 2 ) } , W _ { s } ^ { ( 3 ) } ) ^ { T }$  for notational bra or ni- al convenience. Although the algeic expression for the deterministic critical ma fold  $C _ { 0 }$  of (70) can be computed we shall only focus on the subset

$$C _ 0 ^ * : = \left \{ ( x , y ) \in \left ( [ 0 , 1 ] \times [ 0 , \mu / 2 ] ^ 2 \right ) \times [ 0 , 1 ] : x _ 1 = 0 = x _ 0 , x _ 3 = \frac { \mu } { 2 } \right \} \subset C _ 0 .$$

The solution  $x _ { 1 } = 0 = x _ { 2 }$  and  $x _ { 3 } = \mu / 2$  corresponds to an equilibrium point of (68) with no infected nodes that can also be obtained by considering the initialization of the network as a random graph (Gross et al. 2006). The fast-subsystem linearization around  $C _ 0 ^ *$  is given by

<span id="page-34-1"></span>Dxf |C∗ 0 = ⎛ ⎝ −r −y −y 0 −y − 2r −y 0 − r − w yμ − r − w ⎞ ⎠. (71) yμ

Using the parameter values (69) and (71) we can easily calculate that a single eigenvalue of (71) crosses the imaginary axis at  $y = y _ { c } = 0 . 0 2 0 1 .$  Another direct calculation shows that  $C _ 0 ^ *$  splits into two subsets  $C _ 0 ^ { * a } = \{ y < y _ c \} \cap C _ 0 ^ *$  and  $C _ { 0 } ^ { * r } = \{ y > y _ { c } \} \cap C _ { 0 } ^ { * a }$  is normally hyperbolic attracting and  $C _ { 0 } ^ { * r }$  is normally hyperbolic repelling. Note that the fast-subsystem bifurcation of the trivial solution  $C _ { 0 } ^ { * }$  to (68) suggests a transcritical or a pitchfork bifurcation. In Fig. 4 we show part of the critical manifold C0 including the trivial solution C∗ 0 ; the computation has been carried out using numerical continuation (Govaerts and Kuznetsov 2010). Figure  $4$  shows that the bifurcation is transcritical and  $y = y _ { c }$  is the infection probability threshold.

For direct simulation of (69) one has to ensure that  $x \in [ 0 , 1 ] \times [ 0 , \mu / 2 ] ^ { 2 }$  as the densities are constrained. Therefore, we set a point that lands outside of the domain at a time step to its associated boundary value; e.g., if  $x _ { 1 } ( s _ { j } ) < 0$  for some numerical time step sj , then we set  $x _ 1 ( s _ j ) = 0$ . This simulation is formally outside of the theory developed in Sects. 2–6. Nevertheless, Fig. 5 shows that the theoretical results are useful. Figure 5(a)–(c) shows a typical sample path and we see that the x3-coordinate in (c) starts to decrease beyond the singular limit critical point whereas the other two variables do not show any recognizable trend in (a)–(b). It is interesting to note that the density of infected individuals does not seem to play a role as an early-warning sign for the epidemic outbreak.

11

0.02 0.04 11 0.06

<span id="page-35-0"></span>Fig. 4 Parts of the critical manifold  $C _ 0$  for the SIS-model (70) where attracting branches are  $r e d$  and repelling branches are blue; parameters are given by (69). The manifolds (fast-subsystem equilibrium branches) have been computed using numerical continuation (Govaerts and Kuznetsov 2010). A transcritical bifurcation (branch point,  $[ B P ] )$  is detected at  $y = y _ c = 0 . 0 2 0 1 .$  For the number of infected nodes we show the continuation of  $C _ { 0 }$  away from the branch point; it undergoes a fold bifurcation (limit point,  $[ L P ] )$  and stabilizes at a supercritical Hopf bifurcation [H] (Color figure online)

.02

025

0.05

<span id="page-35-1"></span>Fig. 5 Simulation results for (70) with boundary conditions to constrain x = (x1,x2,x3) ∈ [0, 1]  $\times [ 0 , \mu / 2 ] ^ 2$  ; parameter values are given in (69) and  $( \sigma _ { 1 } , \sigma _ { 2 } , \sigma _ { 3 } , \epsilon ) = ( 0 . 0 1 , 0 . 0 1 , 0 . 0 0 5 ) .$  (a)–(c) show a time series and (d) shows the associated variance of this series calculated by a sliding-window technique. (e) Average Vof the sliding-window variance for 1,000 sample paths; we see that V 3 shows an increase near the bifurcation. (f) Inverse of averaged variance 1/Vwhere we clearly see that V 3 scales like 1/(y- c − y) up to a delayed epidemic threshold y- c . We also show two linear fits to (V 3)−1, one before the threshold (early-warning regime) and one after the threshold (start of critical transition). The actual full epidemic outbreak is not shown in the plot and occurs roughly between  $y = 0 . 0 5$  and  $y = 0 . 0 7$ 

Figure 5(d) shows the variance  $V = ( V _ 1 , V _ 2 , V _ 3 ) = ( \mathrm { V a r } ( x _ 1 ) , \mathrm { V a r } ( x _ 2 ) , \mathrm { V a r } ( x _ 3 ) )$  associated to the sample path in (a)–(c) by using a sliding-window technique; the size of the sliding window corresponds to the gap in the curves near y = 0. Figure 5(e) shows an average variance  $\bar { V } _ i$  for  $i = \{ 1 , 2 , 3 \}$  over 1,000 sample paths. Observe that x3 is the best predictor variable and this leads to the conjecture that

<span id="page-36-1"></span>the increase in variance should scale like the inverse of the distance to the critical transition; see Fig. 5(f). Note that the critical transition at  $y = y _ c$  for  $\epsilon = 0$  is delayed due to the time-scale separation (Kuehn 2011). We conclude from our results that it is crucial what property of a complex system we actually measure to make predictions. Indeed, the SIS-epidemic model suggests that measuring the variance in links can be much more important than just the number of infected individuals. Furthermore, the technique we developed here can also be applied to adaptive networks in completely different contexts (Gross and Sayama 2009; Kuehn et al. 2012).

## 7.3 A Switch in Systems Biology

To understand complex molecular networks one often seeks to construct models of simpler building blocks of the network. These building blocks are composed of genes and proteins and can often act as various kinds of “switches” inside a more complex system. Dynamical systems methods for these systems biology questions are a highly active research area (Brackley et al. 2010). Low-dimensional dynamical systems have been proposed to model the smallest units in a molecular network. A typical example is the activator–inhibitor system. Suppose the activator species R is produced in an autocatalytic reaction but rising R also promotes the production of an inhibitor species X. More concretely, one may think of both species (R,X) as concentrations of proteins. Activator–inhibitor systems incorporate positive and negative feedback which can lead to oscillations. One model proposed for activator– inhibitor oscillators (Tyson et al. 2003) is

R= k0G(k3R,k4,J1,J2) + k1S − k2R − k7XR, (72)

where the Goldbeter–Koshland function G (Goldbeter and Koshland 1981; Novak et al. 2001) is

<span id="page-36-0"></span>

## 2uK

G(u,v,J,K) = v − u + vJ + uK + ! (v − u + vJ + uK)2 − 4(v − u)uK and  $k _ j$  for  $j \in \{ 1 , 2 , 3 , 4 , 5 , 6 , 7 \}$ ,  $J _ i$  for  $i \in \{ 1 , 2 \}$  and  $S$  are parameters. The main bifurcation parameter is the signal strength S which can be viewed as an external input to the system (72). We are going to fix the other parameters following (Tyson et al. 2003) as

$$k _ 0 = 4 , \quad k _ 1 = k _ 2 = k _ 3 = k _ 4 = k _ 7 = 1 , \quad k _ 5 = 0 . 1 , \quad k _ 6 = 0 . 0 7 5 ,$$

$$J _ 1 = J _ 2 = 0 . 3 .$$

Let us consider the case when the external input S is a slow signal that starts out sufficiently low so that no oscillations occur for (72). Then we let S =: y increase until a transition to large oscillations is observed. It is reasonable to assume

<span id="page-37-1"></span>

Fig. 6 Dynamics for  $\epsilon = 0$  for the deterministic version of the activator-inhibitor system (73). The critical manifold C0 is the red–blue curve, which loses normal hyperbolicity at a fast-subsystem subcritical Hopf bifurcation (black dot,[H]) at y ≈ 0.09146. The generated small limit cycles (blue) are first repelling and then undergo a fold (or saddle-node, or limit point [LPC]) bifurcation; the large fast-subsystem limit cycles (red) are attracting. A critical transition occurs near the Hopf bifurcation as trajectories leave the critical manifold and jump to a large limit cycle. See also Fig. 7 for the fast-subsystem phase portraits (Color figure online)

<span id="page-37-0"></span>that the variables  $( R , X ) = : ( x _ 1 , x _ 2 )$  are stochastic with correlated noise. Under these assumptions we can write (72) as the SDE

$$d x _ 1 = \frac { 1 } { c } [ 4 G ( x _ 1 , 1 , 0 . 3 , 0 . 3 ) + y - x _ 1 - x _ 1 x _ 2 ] d s + \frac { \sigma } { \sqrt { \epsilon } } ( F _ { 1 1 } d W ^ { ( 1 ) } + F _ { 1 2 } d W ^ { ( 2 ) } ) ,
d x _ 2 = \frac { 1 } { \epsilon } [ 0 . 1 x _ 1 - 0 . 0 7 5 x _ 2 ] d s + \frac { \sigma } { \sqrt { \epsilon } } ( F _ { 2 1 } d W ^ { ( 1 ) } + F _ { 2 2 } d W ^ { ( 2 ) } ) ,$$

## dy = 1ds.

The critical manifold  $C _ 0$  for the deterministic part of (73) is given by

$$C _ 0 = \left \{ ( x _ 1 , x _ 2 , y ) \in \mathbb { R } ^ 3 : x _ 2 = \frac { 4 } { 3 } x _ 1 , y = x _ 1 + \frac { 4 } { 3 } x _ 1 ^ 2 - 4 G ( x _ 1 , 1 , 0 . 3 , 0 . 3 ) \right \} .$$

It is easy to check that the critical manifold is attracting for y<yH,1 and y>yH,2 and repelling for  $y _ { H , 1 } < y < y _ { H , 2 }$  where  $y _ { H , 1 } \approx 0 . 0 9 1 4 6 2$  and  $y _ { H , 2 } \approx 0 . 4 4 0 9 0 3$  are fast-subsystem Hopf bifurcation points. We focus on the subcritical Hopf bifurcation at y = yH,1. Figure 6 shows an illustration of the singular limit dynamics near this Hopf bifurcation point. Repelling fast-subsystem limit cycles are generated at the Hopf bifurcation. These cycles undergo a further fold (or saddle-node, or limit point) bifurcation to attracting cycles which grow rapidly. By looking at the phase plane of the fast subsystem in Fig. 7 we observe that the x1-nullcline can also be viewed as another critical manifold of the two-dimensional system  $( x _ { 1 } , x _ { 2 } )$  where  $x _ { 2 }$  would be fast and x1 be even faster which yields a three-scale system with canard explosion (Krupa et al. 2008). The important outcome of this mechanism is that passing from

22 21  $x _ 2$  - - ++++++

| (b) | (c)       |   |
|-----|-----------|---|
|     | \$x _ 1\$ | 2 |

<span id="page-38-0"></span>Fig. 7 Illustration of the subcritical Hopf bifurcation for the deterministic fast subsystem of (73); equivalently the results apply to (72) with  $( R , X ) = ( x _ 1 , x _ 2 )$ . Nullclines are shown in magenta for  $x _ 1$  and in orange for  $x _ { 2 }$ . Trajectories are  $b l a c k$  and invariant sets are  $r e d$  (stable) and  $b l u e$  (unstable). (a)  $y = 0 . 0 1 :$  The system has a stable spiral sink. (b) y = 0.085: In addition to the spiral sink there exist a small unstable and large stable limit cycle. (c) y = 0.12: The equilibrium point is a spiral source, and only the large stable limit cycle exists (Color figure online)

the attracting critical manifold

$$C _ 0 ^ 4 : = \{ ( x _ 1 , x _ 2 , y ) \in \mathbb { R } ^ 3 : y < y _ { H , 1 } \} \cap C _ 0$$

through the Hopf bifurcation produces a critical transition to large limit cycle oscillations. The critical transition can be viewed as an almost instantaneous switch to sustained oscillations. For the stochastic simulation we recall from the definition in (53) that

$$N = \left ( \frac { N _ 1 1 } { N _ 1 2 } \cdot N _ 2 \right ) = \left ( \frac { F _ 2 ^ 2 + F _ 2 ^ 2 } { F _ 1 [ E _ 2 ] F _ 2 ^ 2 } - \frac { F _ 1 F _ 2 F _ 2 F _ 2 } { F _ 1 I _ 2 + F _ 2 ^ 2 } \right ) .$$

For numerical simulations fix  $N _ { 1 1 } = 1 = N _ { 2 2 }$  and  $N _ { 1 2 } = 0 . 2$ . In Fig. 8(a1)-(a3) the variance and covariance near the subcritical Hopf bifurcation at  $y = y _ { H , 1 }$  for the activator–inhibitor system (73) are shown. The variances Var(x1,2) have been fitted using

<span id="page-38-1"></span>Var xj (y) = A y − y , for j ∈{1, 2} (74)

with fit parameters A and yc. The covariance has been fitted linearly. The variance of the fastest variable Var(x1(y)) behaves approximately as predicted near the critical transition as O(1/y). However, the variance Var(x2(y)) of the slower variable x2 does not show a clear increase and the covariance near the critical transition is not constant. This shows that the three-time-scale structure requires a very careful analysis and a transformation to normal form would be needed to apply Theorem 5.2. A prediction of the critical transition point can still work, e.g., using Var(x1(y)) produces the estimate yc ≈ 0.094. We have also compared the activator–inhibitor results

| x 10 Vi   | Act.-Inh. (73) |      | x 10-     | Hopf n.f. (75) |       |
|-----------|----------------|------|-----------|----------------|-------|
|           | (a1)           |      | 3         | (b1)           |       |
| 0.02 x 10 |                | 0.08 | -0.2 x 10 | -0.1           |       |
| .5 2      | (a2)           |      | 3         | (b2)           |       |
| 0.0 02 10 |                | 0.08 | -0.2 x 10 | -0.1           |       |
|           | (a3)           |      |           | (b3)           |       |
| 5.02      | y              | 0.08 | -0.2      | -0.1           | -0.01 |

<span id="page-39-0"></span>Fig. 8 The  $m w$  labels denote  $V _ 1 = \text { V a r } ( x _ 1 )$ ,  $V _ 2 = \text { V a r } ( x _ 2 )$  and  $C _ { 1 , 2 } = \text { C o v } ( x _ 1 , x _ 2 )$ . (a1)-(a3) Parameter values are  $\epsilon = 1 0 ^ { - 5 }$  and  $\sigma = 1 0 ^ { - 3 }$  for (73). (b1)–(b3) Parameter values are  $\epsilon = 5 \times 1 0 ^ { - 4 }$  and  $\sigma = 1 0 ^ { - 3 }$  for (75). All figures have been computed from 100 sample paths by a sliding-window technique (black curves). The variances have been fitted using (74) and the covariance have been fitted linearly (green curves). We observe that the normal form corresponds perfectly to the theory but that the three-time-scale structure of the activator–inhibitor system becomes visible in the variance and covariance measurements (Color figure online)

## to a Hopf bifurcation normal form system

<span id="page-39-1"></span>
$$d x _ 1 = \frac { 1 } { \epsilon } [ y x _ 1 - x _ 2 + x _ 1 ( x _ 1 ^ 2 + x _ 2 ^ 2 ) ] d s + \frac { \sigma } { \sqrt { \epsilon } } ( F _ { 1 1 } d W ^ { ( 1 ) } + F _ { 1 2 } d W ^ { ( 2 ) } ) ,
d x _ 2 = \frac { 1 } { \epsilon } [ x _ 1 + y x _ 2 + x _ 2 ( x _ 1 ^ 2 + x _ 2 ^ 2 ) ] d s + \frac { \sigma } { \sqrt { \epsilon } } ( F _ { 2 1 } d W ^ { ( 1 ) } + F _ { 2 2 } d W ^ { ( 2 ) } ) ,$$

## dy = 1 ds.

Figure 8(b1)–(b3) shows the results which match Theorem 5.2 as expected. For the covariance there is a clear difference between (75) and the activator–inhibitor system; compare Figs. 8(a3) and 8(b3). The increase of the covariance near the critical transition is not expected and might be related to deterministic rotation around the slow manifold  $C _ { \epsilon } ^ { a }$  i.e. the manifold is attracting but also a spiral sink of the fast subsystem; see also Sect. 7.4 where another possible explanation is given.

To conclude, observe that the bifurcation structure displayed by (73) has a fast subsystem with an S-shaped (cubic) critical manifold which makes the results applicable also to typical neuroscience models such as bursting neurons (Izhikevich 2000; Rinzel 1986). Therefore, we have shown that subunits of molecular networks as well as neurons in neural networks do have information available that allows them to predict a future state without previous knowledge of the exact position of this state. Whether this predictive potential is actually used in a real molecular or neural network is far beyond the scope of this paper but certainly constitutes a fascinating ques-

$$Q _ 1$$

y1

<span id="page-40-2"></span>Fig. 9 Partial bifurcation diagram of the Bazykin predator-prey model (76) with  $\gamma = 1$  and  $\xi = 0 . 0 1$ . The parameters (y1,y2) can be viewed as slow variables. The main organizing center in the diagram is the codimension-two Bogdanov–Takens (black dot,[BT]) point that occurs at a tangency of Hopf (red,[H]) and fold (blue, [LP]) bifurcation curves. Phase space diagrams for the different regions  $Q _ 1 , \, Q _ 2$  and  $Q _ 3$  are shown in Fig. 10; note that Q3 splits into two sub-regions by a homoclinic bifurcation curve which we do not show here. The dashed curve (green) shows a slow subsystem trajectory that approaches the BT-point (Color figure online)

<span id="page-40-0"></span>tion. For a recent application to excitable neuron models and epileptic seizures see Meisel and Kuehn (2012).

## 7.4 A Predator–Prey Systems Near Codimension Two Bifurcation

Sudden shifts in ecosystems have been a primary motivation to develop the theory of critical transitions (Scheffer and Carpenter 2003). Recently also experimental evidence has been provided (Drake and Griffen 2010). However, many studies seem to view fold critical transitions as the only relevant transition (van Nes and Scheffer 2007). This viewpoint does not seem to be appropriate as codimensiontwo (and higher-codimension) bifurcations occur very frequently in ecological models (Bazykin 1998). Here we focus on the analysis of a classical predator–prey model (Bazykin 1998)

<span id="page-40-1"></span>
$$x ' _ 1 = x _ 1 - \frac { x _ 1 x _ 2 } { 1 + \alpha x _ 1 } - \xi x _ 1 ^ 2 ,$$

αx1 x 2 =−γx2 + x1x2 − δx2 2 , (76)

where  $x _ { 1 }$  represents prey,  $x _ { 2 }$  represents predators and  $\alpha , \, \delta , \, \xi , \, \gamma$  are positive parameters. The bifurcation analysis of (76) in the (α,δ)-parameter plane has been nicely described by Kuznetsov (2004, pp. 327–332) under the assumptions  $\gamma = 1$  and  $0 < \xi \ll 1$ . For numerical simulation we fix  $\gamma = 1$  and  $\xi = 0 . 0 1$ .

We set  $y _ { 1 } : = \alpha$  and  $y _ { 2 } : = \delta$  to indicate that these parameters will be viewed as slow variables. Part of the bifurcation diagram for (76) is shown in Fig. 9. Figure 9 shows two curves of fold bifurcations, which actually form a closed curve cLP (“isola”) in parameter space. This curve has a tangency with a supercritical Hopf bifurcation curve cH at a codimension-two Bogdanov–Takens (BT) point. We do not show the homoclinic bifurcation curve originating at the BT-point in Fig. 9. The curves cLP and

<span id="page-41-0"></span>Fig. 10 Phase space diagrams for different parameter regions in Fig. 9; black curves are trajectories. Q1:  $( y _ { 1 } , y _ { 2 } ) = ( 0 . 4 5 , 0 . 3 5 ) ; ~ Q _ { 2 } \colon ( y _ { 1 } , y _ { 2 } ) = ( 0 . 3 5 , 0 . 3 ) ; ~ Q _ { 3 } \colon ( y _ { 1 } , y _ { 2 } ) = ( 0 . 4 5 , 0 . 1 5 ) .$  In  $Q _ { 1 }$  there is a stable spiral sink outside of the chosen range at  $( x _ 1 , x _ 2 ) \approx ( 9 2 . 1 2 , 3 . 3 4 )$ . A spiral sink equilibrium point also exists in  $Q _ { 2 }$  and  $Q _ { 3 }$  outside of the displayed ranges. In  $Q _ { 2 }$  we have a spiral sink  $( r e d \, d o t )$  and a saddle point (blue dot) that correspond to attracting and saddle-type branches of the critical manifold. In Q\_3 we have a spiral source and a saddle point corresponding to unstable and saddle-type critical manifolds (Color figure online)

c{4 can be calculated explicitly (Kuznetsov 2004). One simply uses the linearization of  $D _ { x } F ( x ^ { * } )$  of (76) at an equilibrium point  $( x _ { 1 } , x _ { 2 } ) = x ^ { * }$  and applies the conditions  $\operatorname { d e t } ( D _ x F ( x ^ * ) ) = 0$  and  $\operatorname { T r } ( D _ x F ( x ^ * ) ) = 0$  ; this gives

$$c _ { L P } = \{ y \in \mathbb { R } ^ 2 : 4 \xi ( y _ 1 - 1 ) ^ 3 + ( ( y _ 1 ^ 2 - 2 0 y _ 1 - 8 ) \xi ^ 2 + 2 y _ 1 \xi ( y _ 1 ^ 2 - 1 1 y _ 1 + 1 0 )
+ y _ 1 ^ 2 ( y _ 1 - 1 ) ^ 2 ) y _ 2 - 4 ( y _ 1 + \xi ) ^ 3 y _ 2 ^ 2 = 0 \} ,$$

$$c _ H = \{ y \in \mathbb { R } ^ 2 : 4 \xi ( y _ 1 ( y _ 1 - 1 ) + \xi ( y _ 1 + 1 ) ) + ( 2 ( \xi + 1 ) y _ 1 ^ 2 + ( 3 \xi ^ 2 - 2 \xi - 1 ) y _ 1
+ \xi ( \xi ^ 2 - 2 \xi + 5 ) ) y _ 2 + ( y _ 1 + \xi - 1 ) ^ 2 y _ 2 ^ 2 \} .$$

The Bogdanov–Takens point satisfies all genericity conditions required by assumption (A2) so that Lemma 3.7 and Theorem 5.2 apply. The normal form coefficient is s = -1 in (16). Hence the only stable equilibrium point near the BT-point can be found between the Hopf and fold curves in region Q\_2 in Fig. 9. Phase portraits for different regions are shown in Fig. 10. A stable limit cycle can occur between the Hopf and homoclinic bifurcation curves in region Q\_{3 but we ignore this possibility and restrict ourselves to critical transitions via fast-subsystem stable equilibrium points. It is natural to assume that the populations (x\_1, x\_2) are subject to stochastic fluctuations and to view (y\_1, y\_2) as slow dynamic variables, changing slowly due to evolutionary or environmental effects. This converts (76) into the SDE

<span id="page-41-1"></span>
$$d x _ 1 = \frac { 1 } { c } \left [ x _ 1 - \frac { x _ 1 x _ 2 } { 1 + a x _ 1 } - \xi x _ 1 ^ 2 \right ] d s + \frac { \sigma _ 1 } { \sqrt { c } } d W ^ { ( 1 ) } ,$$

$$d x _ 2 = \frac { 1 } { c } \left [ - \gamma x _ 2 + \frac { x _ 1 x _ 2 } { 1 + \alpha x _ 1 } - \delta x _ 2 ^ 2 \right ] d s + \frac { \sigma _ 2 } { \sqrt { \epsilon } } d W ^ { ( 2 ) } ,$$

$$d y _ 1 = g _ 1 ( x , y ) \, d s ,$$

$$d y _ 2 = g _ 2 ( x , y ) \, d s ,$$

## Fits of Vi

x 10 3. Vi  $x _ i ) \downarrow$ 

$$y _ { 1 }$$

<span id="page-42-2"></span>Fig. 11 Simulations averaged over 50 sample paths of the Bazykin predator-prey model (77) with  $\gamma = 1$ ,  $\xi = 0 . 0 1$  and  $( \epsilon , \sigma ) = ( 3 \times 1 0 ^ { - 5 } , 1 \times 1 0 ^ { - 3 } )$ . (a) Variance curves  $V _ { i } = \mathrm { V a r } ( x _ { i } ( y ) )$  for  $i \in 1 , 2$  ; the red curve corresponds to V1 and the black curve to V2. In (b) and (c) we repeat these curves and show different fits. The green curves correspond to (78) and the blue curve to (79) (Color figure online)

where we have assumed uncorrelated noise in the fast variables. The critical manifold  $C _ { 0 }$  of the deterministic version of (77) has an attracting branch  $C _ { 0 } ^ { a }$  in the region Q2 (see Figs. 9 and 10) corresponding to a spiral sink of the fast subsystem (76). We want to approach the Bogdanov–Takens critical transition via a slow flow inside the region Q2. Figure 10 shows a dashed curve (green) which is a possible slow subsystem trajectory. It is part of a candidate γ0 that undergoes a critical transition according to Lemma 3.7. In principle, we could try to embed such a candidate into an explicit slow flow  $\dot { y } = g ( x , y ) = ( g _ 1 ( x , y ) , g _ 2 ( x , y ) ) ^ T$  .

For numerical simulations of (77) it will suffice to define a single trajectory γ0 along which we approach the BT transition. We can obtain γ0, for example, by polynomial interpolation of a suitable set points lying in Q2 and the BT-point. The initial condition for our numerical simulation is chosen as (x1,x2,y1,y2) ≈ (3.1544, 1.8849, 0.3, 0.3293), where the y-coordinates lie on the dashed curve indicated in Fig. 9 and the x-coordinates are on the attracting critical manifold Ca 0. Calculations have been carried out for 50 sample paths and the variance has been calculated via a moving window method for each path (see the gap in Fig. 11(a) for the window size) with linear detrending. Then the results is averaged over the 50 paths. Figure 11(a) compares the variances  $V _ { i } = \mathrm { V a r } ( x _ { i } ( y ) )$  for  $i \in \{ 1 , 2 \}$ .

Figures 11(b)–(c) show fits (green curves) of the variances

<span id="page-42-0"></span>
$$\text { V a r } ( x _ i ( y ) ) = \frac { A } { y _ 1 e - y _ 1 } , \quad \text { f o r } i \in [ 1 , 2 ]$$

and also an inverse square-root fit (blue curve)

<span id="page-42-1"></span>

| Var x2(y) = √y1,c A − y1 | (79) |
|----------------------------|------|
|----------------------------|------|

where A, y1,c are the fitting parameters. Note that both variances increase like  $\mathcal { O } _ { y } ^ { * } ( 1 / ( y _ { 1 , c } - y _ { 1 } ) )$  near the critical transition and that (78) is a good fit for  $V _ { 2 }$  while (79) is not. At first, this might look unexpected since the normal form analysis predicts one variance to increase like  $\mathcal { O } _ y ^ * ( 1 / \sqrt { y _ { 1 , c } - y _ 1 } )$ . However, (77) is not in normal

form. To explain the effect let us consider the Bogdanov–Takens normal form

 $d \bar { x } _ 1 = \frac { 1 } { \epsilon } [ \tilde { x } _ 2 ] d s + \frac { \sigma } { \sqrt { \epsilon } } F _ 1 d W ^ { ( 1 ) } ,$  -  $d \tilde { x } _ 2 = \frac { 1 } { \epsilon } [ y _ 1 + y _ 2 \tilde { x } _ 2 + \tilde { x } _ 1 ^ 2 + s \tilde { x } _ 1 \tilde { x } _ 2 ] d s + \frac { \sigma } { \sqrt { \epsilon } } F _ 2 d W ^ { ( 2 ) } ,$  (80)

with suitable slow variables y = (y1,y2), so that we approach the critical BTtransition at  $( \tilde { x } , y ) = ( 0 , 0 )$ . Consider a linear map

$$\left ( \frac { x _ 1 } { x _ 2 } \right ) = \left ( \frac { b _ 1 1 } { b _ 2 1 } \quad \frac { b _ 1 } { b _ 2 2 } \right ) \left ( \frac { x _ 1 } { x _ 2 } \right ) = B \left ( \frac { \bar { x } _ 1 } { x _ 2 } \right )$$

where  $B \in \mathbb { R } ^ { 2 \times 2 }$  is invertible. We know that

Var x˜1(y) = O∗ y y1 1 , Var x˜2(y) = O∗ y √y1 1 ,

$$\text { C o v } ( \tilde { x } _ 1 ( y ) , \tilde { x } _ 2 ( y ) ) = \mathcal { O } _ y ^ * ( 1 )$$

as  $y _ 1 \rightarrow 0$ . After applying the transformation  $B$  a formal calculation yields

$$\text { V a r } ( x _ 1 ) = \text { V a r } ( b _ { 1 1 } \tilde { x } _ 1 + b _ { 1 2 } \tilde { x } _ 2 ) = b _ { 1 1 } ^ 2 \text { V a r } ( \tilde { x } _ 1 ) + b _ { 1 2 } ^ 2 \text { V a r } ( \tilde { x } _ 1 ) + 2 b _ { 1 1 } b _ { 1 2 } \text { C o v } ( \tilde { x } _ 1 , \tilde { x } _ 2 )
= \mathcal { O } _ y ^ * \left ( \frac { 1 } { y _ 1 } \right ) + \mathcal { O } _ y ^ * \left ( \frac { 1 } { \sqrt { 3 } } \right ) + \mathcal { O } _ y ^ * ( 1 ) = \mathcal { C } _ y ^ * \left ( \frac { 1 } { y _ 1 } \right ) .
\text { V a r } ( x _ 2 ) = \text { V a r } ( b _ { 2 1 } \tilde { x } _ 1 + b _ { 2 2 } \tilde { x } _ 2 ) = b _ { 2 1 } ^ 2 \text { V a r } ( \tilde { x } _ 1 ) + b _ { 2 2 } ^ 2 \text { V a r } ( \tilde { x } _ 1 ) + 2 b _ { 2 1 } b _ { 2 2 } \text { C o v } ( \tilde { x } _ 1 , \tilde { x } _ 2 )$$

= O∗ y y1 1 + O∗ y √y1 1 + O∗ y (1) = O∗ y y1 1 .

This an explanation why both variances  $V _ { i }$  increase like  $\mathcal { O } _ { y } ^ { * } ( 1 / ( y _ { 1 , c } - y _ { 1 } ) )$  in Fig. 11. The scaling law from the Hopf bifurcation dominates the scaling law from the saddlenode bifurcation near a codimension-two Bogdanov–Takens point when the system is not in normal form.

We conclude this section with some potential implications for ecological modeling and ecosystem management. Once we have passed the BT-point the system transitions with high probability to a far-away equilibrium (see Fig. 10). In particular, the density of the prey population increases dramatically. In this scenario it will be very difficult to reverse the system to the original state as the region Q2 of slow variable/parameters is very narrow near the BT-point. The most interesting aspect of the BT-transition in the Bazykin model (77) is that just measuring the variances, without a preliminary normal form transformation, can be misleading. Measurement and fitting indicate a variance increase governed by O∗ y (1/y) which could just indicate a supercritical Hopf transition from region  $Q _ 2$  to  $Q _ 3$  i.e. passing the (red) Hopf curve in Fig. 9. This transition would not be critical and can easily be reversed. The slower variance increase of the critical fold transition is hidden near the BT-point!

|   | \$\mathcal { F } _ { s }\$ |   |   | LP | LP |
|---|----------------------------|---|---|----|----|
| A |                            | B | F |    |    |

<span id="page-44-2"></span>Fig. 12 Panels A and B show a sketch of the Euler buckling experiment as considered in Venkadesan et al. (2007). The force  $\mathcal { F } _ s$  compresses the spring which should stay in the upright/vertical position as shown in B. The bifurcation diagram on the right shows the subcritical pitchfork (81) with parameter values (82). The pitchfork (branch point [BP]) from the attracting equilibrium branch (think red line) occurs at  $F _ { s } = 3 . 3 .$  The unstable branches  $( d a s h e d ~ b l u e )$  undergo a further fold bifurcation (limit point  $[ L P ] ) .$  In  $A$  we see what happens when the spring buckles and leaves the vertical position (Color figure online)

## 7.5 Biomechanics and Control Near Instability

<span id="page-44-0"></span>In Venkadesan et al. (2007) the authors investigate how humans control a spring near instability. The experimental setup asks participants to use their thumbs to compress the spring near the threshold of the classical Euler buckling instability; see Fig. 12. A mathematical model for this problem is provided by a subcritical pitchfork bifurcation with quintic non-linearity given by

 $\theta ' = p _ 1 ( \mathcal { F } _ s - p _ 2 ) \theta + p _ 3 \theta ^ 3 - p _ 4 \theta ^ 5$  where  $\mathcal { F } _ { s } , \ p _ { j }$  for  $j \in \{ 1 , 2 , 3 , 4 \}$  are parameters and  $\theta$  represents the angle of the spring with respect to its vertical/upright position (Venkadesan et al. 2007). The parameter  $\mathcal { F } _ s$  is viewed as the force applied to the spring. The bifurcation diagram of (81) is shown in Fig. 12. To stay within the framework of Venkadesan et al. (2007) we have chosen fixed parameter values

<span id="page-44-3"></span><span id="page-44-1"></span>
$$p _ 1 = 2 . 6 3 9 , \quad p _ 2 = 3 . 3 , \quad p _ 3 = 1 0 6 . 5 1 2 , \quad p _ 4 = 3 8 5 . \quad ( 8 2 )$$

The experiment in Venkadesan et al. (2007) asked participants to slowly compress the spring so that it does not buckle but also comes as close as possible to the pitchfork bifurcation. In Fig. 12 this corresponds to moving along the stable equilibrium branch  $\{ ( \theta , F _ { s } ) \in \mathbb { R } ^ { 2 } : F _ { s } < 3 . 3 \} .$  The experimental data do contain quite a bit of noise, so that it is very reasonable to consider the system

$$d x = \frac { 1 } { \epsilon } [ p _ 1 ( y - p _ 2 ) x + p _ 3 x ^ 3 - p _ 4 x ^ 5 ] d s + \frac { \sigma } { \sqrt { \epsilon } } F ( y ) d W , \quad ( 8 3 )$$

## dy = 1ds.

The deterministic critical manifold of (83) is  $C _ 0 = \{ ( x , y ) \in \mathbb { R } ^ 2 : p _ 1 ( y - p _ 2 ) x +$   $p _ 3 x ^ 3 - p _ 4 x ^ 5 = 0 \}$ . We focus on the trivial branch  $C _ 0 ^ * = \{ x = 0 \}$  and the attracting

2 x 10 V (a)

2.2 2.

2.6

2.6

<span id="page-45-1"></span>3.2

<span id="page-45-0"></span>Fig. 13 (b)–(d) Sample paths for (83) with  $F ( y ) = 1$  (red),  $F ( y ) = \sqrt { y _ c - y }$  (green),  $F ( y ) = y _ c - y$  (blue) and  $g ( x , y ) = 1$  ; fixed parameter values are given in (82) and  $( \epsilon , \sigma ) = ( 0 . 0 0 5 , 0 . 0 1 )$ . The initial condition is  $( x _ 0 , y _ 0 ) = ( 0 , 2 )$ . The realization of the noise  $W = W _ s$  is the same for all three paths. In (a) we calculate the variance  $V = \text { V a r } ( x ( y ) )$  for each path using a sliding-window technique. Note that we can already spot in the time series that the variance increases for F(y) = 1, stays roughly constant for  $F ( y ) = \sqrt { y _ { c } - y }$  and decays to zero for  $F ( y ) = y _ { c } - y$  as  $y$  tends towards the pitchfork critical transition at  $y _ c = 3 . 3$  (Color figure online)

subset  $C _ 0 ^ a : = C _ 0 ^ * \cap \{ y < 3 . 3 \}$ . In the previous applications we usually assumed that F(y) = const. which corresponds to additive noise. For the spring compression experiment this does not seem reasonable since participants could try to minimize the noisy fluctuations once they are very close the subcritical pitchfork bifurcation; in fact, they know that a noise-induced critical transition could occur before the bifurcation point. Figure 13(b)–(d) shows sample paths for different types of noise:

$$F ( y ) = 1 , \quad F ( y ) = \sqrt { y _ c - y } , \quad F ( y ) = y _ c - y . \quad ( 8 4 )$$

We used the same realization for dW for all three paths. It can already be observed that we have three different types of behavior (“increase, constant, decay”) for the variance  $V = { \mathrm { V a r } } ( x ( y ) ) .$  Figure 14 confirms this behavior as it shows the average variance over 100 sample paths for the different types of noise given in (84). We can calculate from Theorem 5.1 that to leading order in the approach towards the pitchfork, but not in a small neighborhood near it, we have the scaling laws

Var x(y) = O∗ y yc − y N(y) = O∗ y yc − y F2(y) = ⎪⎪⎨ ⎪ O∗ y y (1) if F(y) = √yc − y, y−yc This explains precisely what is shown in Fig. 14 and shows that multiplicative noise can yield a wide variety of different early-warning signals or even no visible இ Springer

x 10 V

2.6 yc  $\sqrt { y _ { c } }$  3.2

<span id="page-46-1"></span>Fig. 14 Average variance  $V = \text { V a r } ( x ( y ) )$  for (83) for  $F ( y ) = 1$  (red),  $F ( y ) = \sqrt { y _ c - y }$  (green),  $F ( y ) = y _ { c } - y$  (blue) and  $g ( x , y ) = 1$  over  $1 0 0$  sample paths; fixed parameter values are given in (82) and  $( \epsilon , \sigma ) = ( 0 . 0 0 5 , 0 . 0 0 7 )$ . The initial condition is  $( x _ 0 , y _ 0 ) = ( 0 , 2 )$ . The point where the three variances cross corresponds approximately to  $y ^ * = 2 . 3$ . This is expected since the three functions in (84) are equal at  $y = y ^ *$  (Color figure online)

<span id="page-46-0"></span>trend of the variance near a critical transition. Hence we can conjecture that balancing/controlling objects near an instability involves suitable noisy perturbations and the quick processing of a time series history to generate the appropriate control.

## 8 Discussion and Outlook

This paper has only started to develop a mathematical framework for critical transitions and prediction. Here we briefly outline the main steps and how this framework can be extended to address future problems.

The first part of this paper, motivated by Definition 2.2, only covers the singular limit  $\epsilon = 0 , \, \sigma = 0 .$  We derive slow flow conditions to reach a critical transition and record the relevant linearizations to develop stochastic scaling laws. Although this is the most precise starting point one could consider extensions. In fact, the sample paths viewpoint of Definition 2.2 naturally is extended. Let

$$\gamma _ { \epsilon , \sigma } = \gamma _ { \epsilon , \sigma } ( t ) : [ 0 , T ] \rightarrow \mathbb { R } ^ { m + n } , \qquad \gamma _ { \epsilon , \sigma } ( 0 ) = \gamma ( 0 ) = ( x ( 0 ) , y ( 0 ) )$$

be a sample path of (27). The first deterministic extension is to consider γ0,0 but remove the requirement from Definition 2.2 that the transition point p is normally hyperbolic and to change (C1) so that a candidate γ0,0(tj−1,tj ) can lie in any part of the critical manifold. This allows for canard orbits and delay as shown in Fig. 15(b). As an example consider the pitchfork bifurcation (7) with y(0)< 0 then the point  $( x , y ) = ( 0 , \operatorname* { m i n } ( - y ( 0 ) , \, y _ { b } ) )$  becomes a critical transition where  $y _ { b } > 0$  is the buffer point Neishtadt (1987, 1988). For delays and canards the problem of critical transitions becomes global in at least two ways:

(G1) The initial condition matters to determine which points are critical transitions. (G2) The global distance between critical manifolds becomes relevant.

$$y$$

<span id="page-47-0"></span>Fig. 15 Illustration of possible extensions to Definition 2.2.(a) Phase space for (27) with  $f ( x , y ) = y x - x ^ { 3 } , \ F ( x , \ y ) = 1$  and  $g ( x , \ y ) = 1 .$  The critical manifold  $C _ { 0 }$  (grey) and two sample paths  $\gamma _ { \epsilon , 0 }$  and  $\gamma _ { \epsilon , \sigma }$  (black) for  $\epsilon = 0 . 0 1 = \sigma$  with initial condition  $( x ( 0 ) , y ( 0 ) ) = ( 0 . 9 , - 0 . 9 )$  are shown. (b) Phase space for (27) with  $f ( x , y ) = y - \frac { x - } { 3 } - x$ ,  $g ( x , y ) = 1 - x$  and  $F ( x , y ) = 1$  with a non-generic fold at (x,y) = (1,−2/3). Again we show two sample paths (black) and the critical manifold (grey). Note that the path  $\gamma _ { 0 , \sigma }$  for  $\sigma = 0 . 5$  cannot drift in  $y$  but will switch, on exponentially long time scales, between the two attracting branches of the critical manifold. The inset shows a time series for this path on a subexponential time scale

To understand (G2) consider the supercritical pitchfork bifurcation (7). Depending on the initial condition there may be a jump at  $p = ( x _ { p } , y _ { p } )$  for  $0 < y _ { p } \ll 1$  or 0 <yp = 1. The length of the fast segment to the next attracting critical manifold  $y = x ^ { 2 }$  from  $p$  is  $\sqrt { y _ { p } }$  ; see Fig. 15. Applications clearly  $r e q u i r e$  a case distinction between  $\sqrt { y _ { p } } \ll 1$  which is usually not viewed as critical and  $\sqrt { y _ { p } } = 1$  which should probably be called critical. Hence an extension to canards must append a global distance measure to the sample path space, e.g., the minimum or maximum distance from the transition point to the fast-subsystem attractor; see Fig. 15(b), where canards with or without head usually yield two different distances. Since this paper entirely is restricted to a local theory, we do not discuss this aspect further.

Another possible extension is to consider sample paths  $\gamma _ { \epsilon , 0 }$  for  $0 < \epsilon \ll 1$  ; see Fig. 15(a). In this case, the extension can just be defined by requiring that  $d _ H ( \gamma _ { \epsilon , 0 } , \gamma _ { 0 , 0 } ) \rightarrow 0$  as  $\epsilon \rightarrow 0$  i.e. by checking whether candidates that have a critical transition in the singular limit perturb. The perturbation results are known for the fold, pitchfork, transcritical and Hopf bifurcations (Krupa and Szmolyan 2001a, 2001b, 2001c; Neishtadt 1987). Partial results are available for the Bogdanov–Takens bifurcation (Chiba 2011), and the cusp (Broer et al. 2012) is work in progress; the remaining codimension-two problems are expected to be solvable with similar ideas. One could also add generic cases for higher-dimensional and non-minimal slow variables such as folded singularities in R3 (Szmolyan and Wechselberger 2001).

The case  $\gamma _ { \epsilon , 0 }$  is primarily of mathematical interest since for  $\gamma _ { \epsilon , \sigma }$  and  $\sigma > 0$  a delay/canard effect is shortened substantially by noise in applications (see e.g. Theorem 2.11 of Berglund and Gentz 2002c) as long as the noise is not exponentially small (Sowers 2008). A typical delay time is of order  $\sqrt { \epsilon | \ln \sigma | }$  so the local singular limit results are relevant; see also Fig. 15(a). However, there is a major open issue

for applications we do not address here corresponding to transitions driven purely by noise or a combination of noise and bifurcations.

The case γ0,σ for a sample path starting near an attracting critical manifold Ca1 0 is covered by the theory of large deviations (Freidlin and Wentzell 1998) and purely noise-induced transitions can occur to an attracting critical manifold Ca2 0 ; see Fig. 15(b) where the upper path will eventually escape. Again, the sample path viewpoint is well-suited as we ask for an estimate of probabilities, e.g.,

<span id="page-48-0"></span>
$$\mathbb { P } \left ( \left [ \lim _ { t \to T } t : d _ { h } ( y _ { 0 , \sigma } ( t ) , C _ 0 ^ { a 2 } \right ) < \delta _ 2 , d _ H \left ( \gamma _ { 0 , \sigma } ( 0 ) , C _ 0 ^ { a 1 } \right ) < \delta _ 1 \right ] > t ^ * \right )$$

for suitable small constants  $\delta _ { 1 , 2 }$  and a given time  $t ^ { * } > 0 .$  Hence one can again use paths and Definition 2.2 as a basis but then has to add for each point on Ca1 0 a probabilistic description how likely the escape is which usually yields exponentially long time scales to escape. This is again a global problem. For cases with one fast variable and  $\epsilon = 0$  it is often possible to obtain explicit solutions using the Fokker-Planck equations; e.g. see Gardiner (2009), Arnold (2003), Lindner and Schimansky-Geier (1999), Thompson and Sieber (2011), Kuehn (2011).

Remark After the suggestion of the Definition 2.2 in Kuehn (2011), recent work of Ashwin et al. (2012) suggested a related applied classification of critical transitions distinguishing between B-tipping (‘bifurcation-induced’), N-tipping (‘noiseinduced’) and R-tipping (‘rate-induced’). Basically B-tipping aims to cover paths γ-,0 for  $\epsilon \rightarrow 0$  and N-tipping considers paths  $\gamma _ { 0 , \sigma }$  ; it is currently work in progress to understand R-tipping better.

The most general case is to consider  $\gamma _ { \epsilon , \sigma }$  for  $\sigma , \epsilon > 0$  where noise-induced escape shortly before a fast-subsystem bifurcation point on non-exponential time scales becomes relevant. One of the key goals of the mathematical framework presented in this paper was to also allow for a natural extension of the methods and definitions to this case. It is future work to combine the ideas from Definition 2.2 by adding to it pathwise probability estimates of the form (85). This should yield the full mathematical framework based upon sample paths with all parameters:  $\sigma > 0 , \, \epsilon > 0 ,$  distance to the next attractor, and escape probability during [0,T ].

For the local theory of codimension-one bifurcations several studies on various regimes with σ,- > 0 near bifurcation points exist. Overall, the fold (Berglund and Gentz 2002a; Sowers 2008), pitchfork/transcritical (Kuske 1999; Berglund and Gentz 2002c) and Hopf bifurcations (Berglund and Gentz 2004; Su et al. 2004; Berglund and Gentz 2012) are quite well understood. One basic insight is that scaling regimes are identified under which noise-induced effects or deterministic drift dominate. Another important conclusion are probabilistic estimates for certain distinct dynamical regimes to occur. For higher-codimension phenomena, not many results are known; but see e.g. Berglund et al. (2012), Berglund and Landon (2012). As far as the stochastic scaling laws for codimension-two cases considered in this paper are concerned there does not seem to be any work prior to this paper in this direction.

The second contribution of this paper is to understand fluctuations and scaling laws of paths better before fast-subsystem bifurcations to determine early-warning signs. In particular, leading-order scaling behavior for covariance matrices have been derived. We have only covered the basic case of local bifurcations up to codimension two with white noise in the region (R1) with a suitable scaling of noise and time-scale separation, which makes early-escapes unlikely. Large fluctuations before the bifurcation and scaling results near bifurcations are certainly not well-studied for all bifurcations up to codimension two. Early-warning signs for other types of noise (colored noise, shot/burst noise Gardiner 2009), for degenerate noise terms (Touboul and Wainrib 2012) and for more general stochastic processes (e.g. Lévy processes Kallenberg 2002; Imkeller and Pavlyukevich 2006) are interesting directions. As before, sample paths and singular limits are still available, even for very general highdimension bifurcations and stochastic processes.

Global bifurcations (Kuznetsov 2004) have not been considered and would be an interesting direction for future analysis. There is work in progress to understand these bifurcations and their warning signs in models as well as in a normal form setup. Another possible extension are early-warning signs for spatially extended problems; see Dakos et al. (2009, 2011), Donangelo et al. (2010), for models from ecology. In this context, it is well-known that many classes of pattern-forming partial differential equations (PDEs) and stochastic partial differential equations (SPDEs) can be written as evolution equations with well-defined paths or stochastic sample paths (Henry 1981; Da Prato and Zabczyk 1992). Several relevant PDEs, such as excitable systems (Nagumo et al. 1962; Barkley 1991) with diffusion, are often already in a natural fastslow form. Presumably one should find many other interesting early-warning signs for spatial systems but these could also be more difficult to measure and apply in practical applications since the collection and analysis of much larger data sets arises; a typical area where this already proved to be very difficult are epileptic seizures (Mormann et al. 2007; Meisel and Kuehn 2012)

The third contribution of the current work are examples, several of them in application domains (epidemics, systems biology and biomechanics) where the new techniques for early-warning signs have not been considered. Furthermore, the examples provide illustrations of the theory and also show its limitations where prediction becomes impossible or misleading if one relies on the scaling of the variance. There are many important directions for making the theory more applicable, e.g., detailed statistical tests such as receiver-operator curves (Hallerberg and Kantz 2008; Kuehn et al. 2012; Boettinger and Hastings 2012), analysis of limited data and its interpretation (Ditlevsen and Johnsen 2010), linking critical transitions to experiments (Drake and Griffen 2010; Veraart et al. 2012), desirable tipping points in applications and their control (Jensen 1998; Kuehn 2012) as well as networks and deterministic metastability (Kuehn et al. 2012).

Acknowledgements I would like to thank Martin Zumsande for suggesting the model from systems biology in Sect. 7.3 and Thilo Gross for insightful discussions regarding network dynamics. I also would like to thank two anonymous referees and the editor for many helpful comments that helped to improve the manuscript. Part of this work was supported by the European Commission (EC/REA) via a Marie-Curie International Re-integration Grant.

<span id="page-50-28"></span><span id="page-50-27"></span><span id="page-50-26"></span><span id="page-50-25"></span><span id="page-50-24"></span><span id="page-50-23"></span><span id="page-50-22"></span><span id="page-50-21"></span><span id="page-50-20"></span><span id="page-50-19"></span><span id="page-50-18"></span><span id="page-50-17"></span><span id="page-50-16"></span><span id="page-50-15"></span><span id="page-50-14"></span><span id="page-50-13"></span><span id="page-50-12"></span><span id="page-50-11"></span><span id="page-50-10"></span><span id="page-50-9"></span><span id="page-50-8"></span><span id="page-50-7"></span><span id="page-50-6"></span><span id="page-50-5"></span><span id="page-50-4"></span><span id="page-50-3"></span><span id="page-50-2"></span><span id="page-50-1"></span><span id="page-50-0"></span>

## References

Alley, R.B., Marotzke, J., Nordhaus, W.D., Overpeck, J.T., Peteet, D.M., Pielke, R.A. Jr., Pierrehumbert, R.T., Rhines, P.B., Stocker, T.F., Talley, L.D., Wallace, J.M.: Abrupt climate change. Science 299, 2005–2010 (2003) Andronov, A.A., Leontovich, E.A., Gordon, I.I., Maier, A.G.: Qualitative Theory of Second-Order Dynamical Systems. Wiley, New York (1973) Arnold, L.: Random dynamical systems. In: Dynamical Systems (Montecatini Terme, 1994), pp. 1–43. Springer, Berlin (1995) Arnold, L.: Random Dynamical Systems. Springer, Berlin (2003) Arnold, V.I.: Encyclopedia of Mathematical Sciences: Dynamical Systems V. Springer, Berlin (1994) Ashwin, P., Wieczorek, S., Vitolo, R., Cox, P.: Tipping points in open systems: bifurcation, noise-induced and rate-dependent examples in the climate system. Philos. Trans. R. Soc. A 370, 1166–1184 (2012) Barkley, D.: A model for fast computer simulation of waves in excitable media. Physica D 49, 61–70 (1991) Bazykin, A.D.: In: Khibnik, A.I., Krauskopf, B. (eds.) Nonlinear Dynamics of Interacting Populations. World Scientific, Singapore (1998) Bender, C.M., Orszag, S.A.: Asymptotic Methods and Perturbation Theory. Springer, Berlin (1999) Berglund, N., Gentz, B.: The effect of additive noise on dynamical hysteresis. Nonlinearity 15, 605–632 (2002a) Berglund, N., Gentz, B.: Metastability in simple climate models: pathwise analysis of slowly driven Langevin equations. Stoch. Dyn. 2, 327–356 (2002b) Berglund, N., Gentz, B.: Pathwise description of dynamic pitchfork bifurcations with additive noise. Probab. Theory Relat. Fields 3, 341–388 (2002c) Berglund, N., Gentz, B.: Geometric singular perturbation theory for stochastic differential equations. J. Differ. Equ. 191, 1–54 (2003) Berglund, N., Gentz, B.: On the noise-induced passage through an unstable periodic orbit I: two-level model. J. Stat. Phys. 114(5), 1577–1618 (2004) Berglund, N., Gentz, B.: Noise-Induced Phenomena in Slow-Fast Dynamical Systems. Springer, Berlin (2006) Berglund, N., Gentz, B.: On the noise-induced passage through an unstable periodic orbit II: the general case (2012). arXiv:1208.2557 Berglund, N., Landon, D.: Mixed-mode oscillations and interspike interval statistics in the stochastic FitzHugh–Nagumo model. Nonlinearity 25, 2303–2335 (2012) Berglund, N., Gentz, B., Kuehn, C.: Hunting French ducks in a noisy environment. J. Differ. Equ. 252(9), 4786–4841 (2012) Boettinger, C., Hastings, A.: Quantifying limits to detection of early warning for critical transitions. J. R. Soc. Interface 9(75), 2527–2539 (2012) Brackley, C.A., Ebenhöh, O., Grebogi, C., Kurths, J., de Moura, A., Romano, M.C., Thiel, M.: Introduction to focus issue: dynamics in systems biology. Chaos 20, 045101 (2010) Broer, H.W., Kaper, T.J., Krupa, M.: Geometric desingularization of a cusp singularity in slow-fast systems with applications to Zeeman’s examples. J. Differ. Equ., 1–46 (2012, submitted). Preprint Carpenter, S.R., Brock, W.A.: Rising variance: a leading indicator of ecological transition. Ecol. Lett. 9, 311–318 (2006) Carpenter, S.R., Brock, W.A., Cole, J.J., Kitchell, J.F., Place, M.L.: Leading indicators of trophic cascades. Ecol. Lett. 11, 128–138 (2008) Cessi, P.: A simple box model of stochastically forced thermohaline circulation. J. Phys. Oceanogr. 24, 1911–1920 (1994) Chiba, H.: Periodic orbits and chaos in fast-slow systems with Bogdanov–Takens type fold points. J. Differ. Equ. 250, 112–160 (2011) Clark, J.S., Carpenter, S.R., Barber, M., Collins, S., Dobson, A., Foley, J.A., Lodge, D.M., Pascual, M., Pielke, R. Jr., Pizer, W., Pringle, C., Reid, W.V., Rose, K.A., Sala, O., Schlesinger, W.H., Wall, D.H., Wear, D.: Ecological forecasts: an emerging imperative. Science 293, 657–660 (2001) Dakos, V., Scheffer, M., van Nes, E.H., Brovkin, V., Petoukhov, V., Held, H.: Slowing down as an early warning signal for abrupt climate change. Proc. Natl. Acad. Sci. USA 105(38), 14308–14312 (2008) Dakos, V., van Nes, E.H., Donangelo, R., Fort, H., Scheffer, M.: Spatial correlation as leading indicator of catastrophic shifts. Theor. Ecol. 3(3), 163–174 (2009) Dakos, V., Kéfi, M., Rietkerk, M., van Nes, E.H., Scheffer, M.: Slowing down in spatially patterned systems at the brink of collapse. Am. Nat. 177(6), 153–166 (2011)

Da Prato, G., Zabczyk, J.: Stochastic Equations in Infinite Dimensions. Cambridge University Press, Cambridge (1992) Desroches, M., Guckenheimer, J., Kuehn, C., Krauskopf, B., Osinga, H., Wechselberger, M.: Mixed-mode oscillations with multiple time scales. SIAM Rev. 54(2), 211–288 (2012) Ditlevsen, P.D., Johnsen, S.J.: Tipping points: early warning and wishful thinking. Geophys. Res. Lett. 37, 19703 (2010) Donangelo, R., Fort, H., Dakos, V., Scheffer, M., Van Nes, E.H.: Early warnings for catastrophic shifts in ecosystems: comparison between spatial and temporal indicators. Int. J. Bifurc. Chaos 20(2), 315– 321 (2010) Drake, J.M., Griffen, B.D.: Early warning signals of extinction in deteriorating environments. Nature 467, 456–459 (2010) Elger, C.E., Lehnertz, K.: Seizure prediction by non-linear time series analysis of brain electrical activity. Eur. J. Neurosci. 10, 786–789 (1998) Fenichel, N.: Geometric singular perturbation theory for ordinary differential equations. J. Differ. Equ. 31, 53–98 (1979) Freidlin, M.I., Wentzell, A.D.: Random Perturbations of Dynamical Systems. Springer, Berlin (1998) Gardiner, C.: Stochastic Methods, 4th edn. Springer, Berlin (2009) Goldbeter, A., Koshland, D.E.: An amplified sensitivity arising from covalent modification in biological systems. Proc. Natl. Acad. Sci. USA 78, 6840–6844 (1981) Govaerts, W., Kuznetsov, Yu.A.: Matcont (2010). http://www.matcont.ugent.be/ Grasman, J.: Asymptotic Methods for Relaxation Oscillations and Applications. Springer, Berlin (1987) Gross, T., Sayama, H. (eds.): Adaptive Networks: Theory, Models and Applications. Springer, Berlin (2009) Gross, T., Dommar D’Lima, C.J., Blasius, B.: Epidemic dynamics on an adaptive network. Phys. Rev. Lett. 96, 208701 (2006) Guckenheimer, J., Holmes, P.: Nonlinear Oscillations, Dynamical Systems, and Bifurcations of Vector Fields. Springer, New York (1983) Guttal, V., Jayaprakash, C.: Impact of noise on bistable ecological systems. Ecol. Model. 201, 420–428 (2007) Hale, J.K.: Ordinary Differential Equations. Dover, New York (2009) Hallerberg, S., Kantz, H.: Influence of the event magnitude on the predictability of extreme events. Phys. Rev. E 77, 011108 (2008) Hastings, A., Wysham, D.B.: Regime shifts in ecological systems can occur with no warning. Ecol. Lett. 13, 464–472 (2010) Henry, D.: Geometric Theory of Semilinear Parabolic Equations. Springer, Berlin (1981) Highham, D.J.: An algorithmic introduction to numerical simulation of stochastic differential equations. SIAM Rev. 43(3), 525–546 (2001) Hong, H., Stein, J.C.: Differences of opinion, short-sales constraints, and market crashes. Rev. Financ. Stud. 16(2), 487–525 (2003) Huang, J., Wang, J.: Liquidity and market crashes. Rev. Financ. Stud. 22(7), 2607–2643 (2008) Imkeller, P., Pavlyukevich, I.: First exit times of SDEs driven by stable Lévy processes. Stoch. Process. Appl. 116(4), 611–642 (2006) Izhikevich, E.: Neural excitability, spiking, and bursting. Int. J. Bifurc. Chaos 10, 1171–1266 (2000) Jensen, H.J.: Self-Organized Criticality. CUP (1998) Jones, C.K.R.T.: Geometric singular perturbation theory. In: Dynamical Systems (Montecatini Terme, 1994). Lecture Notes in Mathematics, vol. 1609, pp. 44–118. Springer, Berlin (1995) Kabanov, Y., Pergamenshchikov, S.: Two-Scale Stochastic Systems. Springer, Berlin (2003) Kallenberg, O.: Foundations of Modern Probability, 2nd edn. Springer, New York (2002) Keeling, M.J., Rand, D.A., Morris, A.J.: Correlation models for childhood epidemics. Proc. R. Soc. B 264(1385), 1149–1156 (1997) Krupa, M., Szmolyan, P.: Extending geometric singular perturbation theory to nonhyperbolic points—fold and canard points in two dimensions. SIAM J. Math. Anal. 33(2), 286–314 (2001a) Krupa, M., Szmolyan, P.: Extending slow manifolds near transcritical and pitchfork singularities. Nonlinearity 14, 1473–1491 (2001b) Krupa, M., Szmolyan, P.: Geometric analysis of the singularly perturbed fold. In: Multiple-Time-Scale Dynamical Systems. IMA, vol. 122, pp. 89–116 (2001c) Krupa, M., Popovic, N., Kopell, N.: Mixed-mode oscillations in three time-scale systems: a prototypical example. SIAM J. Appl. Dyn. Syst. 7(2), 361–420 (2008)

Kuehn, C.: A mathematical framework for critical transitions: bifurcations, fast-slow systems and stochastic dynamics. Physica D 240(12), 1020–1035 (2011) Kuehn, C.: Time-scale and noise optimality in self-organized critical adaptive networks. Phys. Rev. E 85(2), 026103-7 (2012) Kuehn, C., Zschaler, G., Gross, T.: Early warning signs for critical saddle-escape in complex systems. Preprint (2012) Kuske, R.: Probability densities for noisy delay bifurcation. J. Stat. Phys. 96(3), 797–816 (1999) Kuznetsov, Yu.A.: Elements of Applied Bifurcation Theory, 3rd edn. Springer, New York (2004) Lenton, T.M., Held, H., Kriegler, E., Hall, J.W., Lucht, W., Rahmstorf, S., Schellnhuber, H.J.: Tipping elements in the Earth’s climate system. Proc. Natl. Acad. Sci. USA 105(6), 1786–1793 (2008) Lindner, B., Schimansky-Geier, L.: Analytical approach to the stochastic FitzHugh-Nagumo system and coherence resonance. Phys. Rev. E 60(6), 7270–7276 (1999) Meisel, C., Kuehn, C.: On spatial and temporal multilevel dynamics and scaling effects in epileptic seizures. PLoS ONE 7(2), 1–11 (2012) (e30371) Mishchenko, E.F., Rozov, N.Kh.: Differential Equations with Small Parameters and Relaxation Oscillations. Plenum, New York (1980) (translated from Russian) Mishchenko, E.F., Kolesov, Yu.S., Kolesov, A.Yu., Rozov, N.Kh.: Asymptotic Methods in Singularly Perturbed Systems. Plenum, New York (1994) Mormann, F., Andrzejak, R.G., Elger, C.E., Lehnertz, K.: Seizure prediction: the long and winding road. Brain 130, 314–333 (2007) Nagumo, J., Arimoto, S., Yoshizawa, S.: An active pulse transmission line simulating nerve axon. Proc. IRE 50, 2061–2070 (1962) Neishtadt, A.I.: Persistence of stability loss for dynamical bifurcations. I. Differ. Equ. Transl. 23, 1385– 1391 (1987) Neishtadt, A.I.: Persistence of stability loss for dynamical bifurcations. II. Differ. Equ. Transl. 24, 171–176 (1988) Novak, B., Pataki, Z., Ciliberto, A., Tyson, J.J.: Mathematical model of the cell division cycle of fission yeast. Chaos 11(1), 277–286 (2001) Øksendal, B.: Stochastic Differential Equations, 5th edn. Springer, Berlin (2003) Perko, L.: Differential Equations and Dynamical Systems. Springer, Berlin (2001) Rinzel, J.: A formal classification of bursting mechanisms in excitable systems. In: Proc. Int. Congress Math., Berkeley, pp. 1578–1593 (1986) Scheffer, M.: Critical Transitions in Nature and Society. Princeton University Press, Princeton (2009) Scheffer, M., Carpenter, S.R.: Catastrophic regime shifts in ecosystems: linking theory to observation. Trends Ecol. Evol. 18(12), 648–656 (2003) Scheffer, M., Bascompte, J., Brock, W.A., Brovkhin, V., Carpenter, S.R., Dakos, V., Held, H., van Nes, E.H., Rietkerk, M., Sugihara, G.: Early-warning signals for critical transitions. Nature 461, 53–59 (2009) Socha, L.: Linearization Methods for Stochastic Dynamic Systems. Springer, Berlin (2008) Sowers, R.B.: Random perturbations of canards. J. Theor. Probab. 21, 824–889 (2008) Stommel, H.: Thermohaline convection with two stable regimes of flow. Tellus 13, 224–230 (1961) Su, J., Rubin, J., Terman, D.: Effects of noise on elliptic bursters. Nonlinearity 17, 133–157 (2004) Szmolyan, P., Wechselberger, M.: Canards in R3. J. Differ. Equ. 177, 419–453 (2001) Thompson, J.M.T., Sieber, J.: Climate tipping as a noisy bifurcation: a predictive technique. IMA J. Appl. Math. 76(1), 27–46 (2011) Touboul, J., Wainrib, G.: Bifurcations of stochastic differential equations with singular diffusion coefficients, pp. 1–39 (2012). arXiv:1205.0172v1 Tyson, J.J., Chen, K.C., Novak, B.: Sniffers, buzzers, toggles and blinkers: dynamics of regulatory and signaling pathways in the cell. In: Current Opinion in Cell Biology, vol. 15, pp. 221–231 (2003) van Gils, S., Krupa, M., Langford, W.F.: Hopf bifurcation with non-semisimple 1:1 resonance. Nonlinearity 3, 825–850 (1990) van Nes, E.H., Scheffer, M.: Slow recovery from perturbations as generic indicator of a nearby catastrophic shift. Am. Nat. 169(6), 738–747 (2007) Venegas, J.G., Winkler, T., Musch, G., Vidal Melo, M.F., Layfield, D., Tgavalekos, N., Fischman, A.J., Callahan, R.J., Bellani, G., Harris, R.S.: Self-organized patchiness in asthma as a prelude to catastrophic shifts. Nature 434, 777–782 (2005) Venkadesan, M., Guckenheimer, J., Valero-Cuevas, F.J.: Manipulating the edge of instability. J. Biomech. 40, 1653–1661 (2007)

Veraart, A.J., Faassen, E.J., Dakos, V., van Nes, E.H., Lurling, M., Scheffer, M.: Recovery rates reflect distance to a tipping point in a living system. Nature 481, 357–359 (2012) Wiggins, S.: Introduction to Applied Nonlinear Dynamical Systems and Chaos, 2nd edn. Springer, New York (2003) Wolfram Research Inc.: Mathematica Edition: Version 8.0 (2010). Wolfram Research, Inc. Zagaris, A., Kaper, H.G., Kaper, T.J.: Analysis of the computational singular perturbation method for chemical kinetics. J. Nonlinear Sci. 14, 59–91 (2004)
