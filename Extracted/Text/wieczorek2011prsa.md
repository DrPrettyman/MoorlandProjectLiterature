---
key: wieczorek2011prsa
title: "Excitability in ramped systems: the compost-bomb instability"
doi: 10.1098/rspa.2010.0485
original_file: "rspa.2010.0485.pdf"
extracted_with: "marker-pdf, version 2.2.1 (--mode fast), 22s"
extracted: 2026-12-17
---
## Excitability in ramped systems: the compost-bomb instability

## BY S. WIECZOREK\*, P. ASHWIN, C. M. LUKE AND P. M. COX

Mathematics Research Institute, University of Exeter, Exeter EX4 4QF, UK The paper studies a novel excitability type where a large excitable response appears when a system’s parameter is varied gradually, or ramped, above some critical rate. This occurs even though there is a (unique) stable quiescent state for any fixed setting of the ramped parameter. We give a necessary and a sufficient condition for the existence of a critical ramping rate in a general class of slow–fast systems with folded slow (critical) manifold. Additionally, we derive an analytical condition for the critical rate by relating the excitability threshold to a canard trajectory through a folded saddle singularity. The general framework is used to explain a potential climate tipping point termed the ‘compost-bomb instability’—an explosive release of soil carbon from peatlands into the atmosphere occurs above some critical rate of global warming even though there is a unique asymptotically stable soil carbon equilibrium for any fixed atmospheric temperature.

Keywords: excitability; singular perturbation theory; climate tipping points; soil carbon; folded saddle; non-autonomous systems

## 1. Introduction

An excitable system remains in a quiescent state, if undisturbed, produces a small response to a ‘small’ stimulus but fires a large transient response when the small stimulus exceeds a certain threshold. The notion of excitability was first introduced in biology and physiology in an attempt to understand the spiking behaviour of neurons (Hodgkin & Huxley 1952; FitzHugh 1955, 1961) and their electronic simulators (Nagumo et al. 1962). Soon after this work, excitability was found in chemical reactions (Zaikin & Zhabotinsky 1970; Ruoff 1982). More recently, there have been a number of theoretical and experimental demonstrations of excitability in liquid crystals (Coullet et al. 1994), optical systems including lasers (Dubbeldam et al. 1999; Yacomotti et al. 1999; Tredicce 2000; Wieczorek et al. 2002; Wünsche et al. 2002; Krauskopf et al. 2003; Goulding et al. 2007) and photonic crystals (Yacomotti et al. 2006). A hallmark of excitability is a genuine or apparent discontinuity in the system’s response versus the stimulus strength (FitzHugh 1955; Hoppensteadt & Izhikevich 1997; Doi et al. 1999; Izhikevich 2006). It has become clear that this strongly nonlinear \*Author for correspondence (s.m.wieczorek@exeter.ac.uk).

phenomenon is mathematically intriguing and relevant to different fields of science. In this paper, we demonstrate a new form of excitability that is relevant to the stability of peatlands under global warming.

From the original notion of excitability, which is purely phenomenological, one can conclude that an excitable system has to have the following properties:

## (P1) A quiescent state.

(P2) An excitability threshold above which the system initially evolves away from the quiescent state giving rise to an excitable response. (P3) A return mechanism that specifies the type of excitable response and, when the stimulus is off, brings the system back to the quiescent state so it can be excited again.

A typical candidate for a stimulus that perturbs the system from the quiescent state to above the excitability threshold is a fast and large enough change in one of the system parameters, a short impulse, for example (Wünsche et al. 2002). Other possibilities include stochastic fluctuations in the system variable(s) (Lindner et al. 2004). This work studies excitability owing to parameter ramping—a steady, slow and monotonic change in one of the system parameters referred to as the ramped parameter. In the problem considered here, a (unique) quiescent state exists for any fixed setting of the ramped parameter. However, a very large excitable response appears when the parameter is ramped sufficiently fast from one setting to another.

## (a) Summary of main results

In §2, we define the excitability phenomena in rigorous terms of dynamical systems, give a brief survey on classification of excitability, and describe two different types of excitability, namely type A and type B. This work focuses on an in-depth analysis of type B excitable models, and §3 describes excitability properties in these models with state jumps.

In §4, we study a general class of type B excitable models with parameter ramping, of which the compost-bomb problem is a representative. We show that if a suitable parameter is ramped in a slow–fast system with an asymptotically stable equilibrium and locally folded critical (slow) manifold, then there may be a critical value of the ramping rate above which an excitable response appears. This result is obtained in two steps using concepts from singular perturbation theory. In the first step, we show that a necessary and sufficient condition for the existence of a critical ramping rate is a folded saddle singularity in the corresponding desingularized system. In the second step, we derive an analytical condition for calculating the critical ramping rate.

The general analysis in §4 is motivated by a need to understand the response of peatlands to global warming (or atmospheric temperature ramping), which represents a potential tipping point in the response of the climate system to anthropogenic forcing (Lenton et al. 2008). It is estimated that peatland soils contain 400–1000 billion tonnes of carbon, which is of the same order of magnitude as the carbon content of the atmosphere. Peat carbon is increased by plant litter and reduced by microbial decomposition in the soil. Peat decomposition is expected to accelerate under global warming, leading to concerns that carbon

could be released to the atmosphere, accelerating the rate of carbon dioxide increase and providing a positive feedback to global warming (Cox et al. 2000; Khvorostyanov et al. 2008b). There is also strong empirical evidence of peat instability in response to warm and dry climate anomalies, such as the peatland fires in Russia in summer 2010.

Although many global climate-carbon cycle models predict loss of soil carbon under global warming (Friedlingstein et al. 2006), few properly deal with organic soils such as peats, and all ignore the effects of biochemical heat release associated with microbial decomposition (Khvorostyanov et al. 2008a). In their recent work, Luke & Cox (in press) define the peatland soil system in terms of its vertically integrated soil carbon content, C (kg m−2) and soil temperature, T (◦C). Soil carbon is increased by litter fall from plants, P = 1.055 (kg m−2 yr−1), and reduced by microbial decomposition, which depends on the store of carbon, C, and also the temperature sensitivity of the decomposition rate per unit carbon, r(T),  $\frac { d C } { d t } = H - C r ( T ) .$ 

(1.1)

Empirical studies suggest that r(T) is approximately exponential in temperature, such that it increases by a factor of 2 to 5 for each 10◦C of warming (Kirschbaum 1995). We choose

$$r ( T ) = r _ 0 \exp \left ( \alpha T \right ) ,$$

with  $\mathrm { r } _ 0 \! = \! 0 . 0 1 \, ( \mathrm { y r } ^ { - 1 } ) \,$  and  $\, \alpha = \ln ( 2 . 5 ) / 1 0 \, ( ^ { \circ } \mathrm { C } ^ { - 1 } )$ . Soil temperature relaxes back to the prescribed atmospheric temperature, Ta, with a time scale dependent on the thermal inertia,  $\mu = 2 . 5 \times 1 0 ^ 6 \, ( \text { J m } ^ { - 2 \, \circ } \text { C } ^ { - 1 } )$  , and the soil-to-atmosphere heat transfer coefficient,  $\lambda = 5 . 0 4 9 \times 1 0 ^ { 6 } \, ( \mathrm { J \, y r } ^ { - 1 } \, \mathrm { m } ^ { - 2 \, \circ } \mathrm { C } ^ { - 1 } )$ . Soil temperature is increased by microbial respiration, Cr(T), with a constant of proportionality,  $A = 3 . 9 \times 1 0 ^ 7 \, \mathrm { ( J \, k g ^ { - 1 } ) } , \, \mathrm { d e r i v e d ~ f r o m ~ t h e ~ e n t h a l p y ~ o f ~ t h e ~ r e s p i r a t i o n ~ r e a c t i o n }$  (Thornley 1971). This gives the soil temperature equation

$$\epsilon \frac { d T } { d t } = C r ( T ) - \frac { \lambda } { A } ( T - T _ { 1 } ) , \quad ( 1 . 2 )$$

with a small parameter  $\mathrm { \epsilon = \mu / A \approx 0 . 0 6 4 \ \ ( k g ^ { \circ } C ^ { - 1 } \, m ^ { - 2 } )$ . Global warming is approximated by an atmospheric temperature ramp

$$\frac { d T _ b } { d t } = v > 0 , \quad ( 1 . 3 )$$

with a constant rate v in units of ◦C yr−1. Equations (1.1)–(1.3) are the climatecarbon cycle model with global warming. The system (1.1)–(1.2) has a unique asymptotically stable equilibrium for any fixed atmospheric temperature Ta. However, numerical simulations of equations (1.1)–(1.3) suggest that biochemical heat release could destabilize peatland above some critical rate of global warming, vc. The result is an explosive increase in the soil temperature accompanied by a catastrophic release of peatland soil carbon into the atmosphere, which has been termed the ‘compost-bomb instability’ (Luke & Cox in press). Until now, the reason for the rate dependence of the compost-bomb instability has not been rigorously understood, but the present paper shows that this arises from a novel form of excitability.

In §5, we use the results of §4 to show that for an initial condition at the unique stable equilibrium of equations (1.1)–(1.2) and e small, the climate-carbon cycle model (1.1)–(1.3) undergoes a very large excitable response (the compost-bomb instability) if the global warming rate exceeds the critical value

$$v _ e \approx \frac { m } { 2 B \alpha } \exp \left [ \alpha T _ 0 ^ 0 + 1 + \frac { 1 } { 2 B ( B + \sqrt { 1 + B ^ 2 ) } } \right ] \approx 0 . 0 8 ^ \circ C y r ^ { - 1 } , \quad ( 1 . 4 )$$

where  $T _ { \alpha } ^ { 0 }$  is the initial atmospheric temperature and

$$B = [ 2 ( 1 - \alpha A H \lambda ^ { - 1 } ) ] ^ { - 1 } \approx 1 . 9 7$$

is a dimensionless coefficient.

## 2. Excitable dynamical systems

To define the excitability phenomenon in the language of dynamical systems, we consider an n-dimensional autonomous dynamical system referred to as a stimulus-free problem  $\frac { d X } { d t } = \mathcal { F } ( X , P ) , \quad ( 2 . 1 )$ 

where  $X \in \mathbb { R } ^ { n }$  is the state vector and  $P \in \mathbb { R } ^ { m }$  the (constant) parameter vector. A stimulus is represented by some prescribed time dependence of the parameter vector,  $P ( t ) \in \mathbb { R } ^ { m } ,$  so the corresponding non-autonomous  $s t i m u l u s$  problem reads  $\frac { d X } { d t } = \mathcal { F } ( X , P ( t ) ) . \quad ( 2 . 2 )$ 

To be able to express the phenomenological properties (P1)–(P3) of equations (2.1) and (2.2) in more rigorous terms, let  $B _ r [ a ( P ( t ) ) ] \subset \mathbb { R } ^ n$  denote a ball of radius r about a(P(t)) such that a(P) is the only attractor for system (2.1) within  $B _ r [ a ( P ) ] ,$  and define:

Definition 2.1. A quiescent state a(P) ∈ Rn is an asymptotically stable state for the stimulus-free problem (2.1).

Definition 2.2. An excitable response (with respect to suitably chosen d and  $\sigma$  such that  $0 < \delta \leq \sigma )$  is a trajectory  $X ( t ) \in \mathbb { R } ^ n$  that starts within  $B _ { \delta } [ a ( P ( 0 ) ) ] ,$  leaves  $B _ { \sigma } [ a ( P ( t ) ) ]$  for some time, before entering into  $B _ { \delta } [ a ( P ( t ) ) ] .$  As  $t \rightarrow \infty$ ,  $X ( t )$  may remain within  $B _ { \delta } [ a ( P ( t ) ) ]$  or leave and return to  $B _ { \delta } [ a ( P ( t ) ) ]$  repeatedly.

Definition 2.3. Given P(t), an excitability threshold is a boundary in the phase space  $X \in \mathbb { R } ^ { n }$  separating initial conditions  $X ( 0 )$  that give excitable responses from those that give no excitable responses.

Definition 2.4. The stimulus-free problem (2.1) is called excitable if it has properties (P1)–(P3).

A typical candidate for a quiescent state is a stable equilibrium but other possibilities include small-amplitude periodic orbits or even ‘small’ chaotic attractors (Marino et al. 2004, 2007; Al-Naimee et al. 2009). An excitable response

<span id="page-4-0"></span>(a)

(b)

$$\dot { X } = \mathcal { F } ( X , P ) , \quad X \in \mathbb { R } ^ { n \geq 2 } , \quad P \in \mathbb { R } ^ { m }$$

$$\dot { x } = f \left ( x , z , P , \epsilon \right ) , \quad x , z \in \mathbb { R } , \quad P \in \mathbb { R } ^ m ,$$

$$\epsilon \dot { z } = g ( x , z , P , \epsilon ) , \quad 0 < \epsilon \ll 1$$

$$x _ 2$$

Figure 1. Examples of phase portraits illustrating two different excitability types in system (2.1) with a stable equilibrium a:(a) type A excitability near a saddle point s and (b) type B excitability near a fold  $L$  of critical manifold  $S = S _ { \mathrm { a } } \cup L \cup S _ { \mathrm { r } } .$  Shown are trajectories starting at initial conditions below and above the excitability threshold. The excitable response depends on the return mechanism (dashed) specified by the form of f in (a) and the form of g in (b).

in definition 2.2 is a trajectory that (repeatedly) moves far enough from a(P(t)) before coming close to  $a ( P ( t ) ) ,$  where ’far enough’ is quantified by the choice of  $\sigma$ . In definition 2.3, if the time-dependent component of  $P ( t ) ,$  namely  $p _ { r } ( t ) \in \mathbb { R } ^ { k \leq m } ,$  is a solution to an autonomous differential equation, pr can be treated as an additional state variable. Then, the excitability threshold is a boundary in the phase space  $X \times p _ r \in \mathbb { R } ^ { n + k }$  separating initial conditions  $( X ( 0 ) , p _ r ( 0 ) )$  that give excitable responses from those that give no excitable responses. Unlike a quiescent state, an excitability threshold can be defined in both the stimulus free (2.1) and the stimulus (2.2) problems. However, the threshold may change in the presence of a stimulus and it may depend on the form of P(t).

## (a) Classification of excitability

Here, in the spirit of the original work by FitzHugh (1955), we classify excitability by the type of threshold and the resulting increase in the system’s response versus the stimulus strength. Specifically, we distinguish two excitability types. In type A excitability, there is a unique threshold given by the stable manifold of an unstable state, and an increase in the excitable response is discontinuous (related to the singular-point threshold phenomenon of FitzHugh (1955)). In type B excitability, the threshold is not unique, meaning that it weakly depends on the choice of  $\sigma$  in definition 2.2, and an increase in the response is abrupt but continuous (related to the quasi-threshold phenomenon of FitzHugh (1955)). Figure 1 shows examples of type A and B systems that produce excitable responses following a state jump from below to above the excitability threshold.

Both examples have the time-scale separation resulting in slow–fast dynamics near a. However, a different shape of the critical manifold (green in figure 1) approximating the slow dynamics, and the fact that the type A system has an unstable (saddle) state near a while the type B system does not, give rise to different types of excitability threshold.

In an example of the type A excitability from figure 1a, the unique excitability threshold for the stimulus-free problem is the stable invariant manifold Ws (s) of the saddle s. For state jumps of magnitude D, the plot of the maximum (Euclidean) distance between  $X ( t )$  and  $a ( P ( t ) )$  following a jump versus  $\boldsymbol { \Delta }$  has a discontinuity defining a unique threshold value for D. The return mechanism specified by f(x, p) is less obvious. Previous studies focused on systems near to a homoclinic bifurcation (Kuznetsov 1995). After a single and suitably chosen jump from  $a$  to above  $W ^ { s } ( s ) ,$  the system follows the upper branch of  $W ^ { u } ( s )$  and produces a single-pulse response near to a 1-homoclinic bifurcation (Plaza et al. 1997; Ventura et al. 2002; Krauskopf et al. 2003), a n-pulse response near to a n-homoclinic bifurcation (Wieczorek et al. 2002), or an irregular and unpredictable response near to the so-called chaotic Shil’nikov case. An example of the type B excitable system from figure 1b does not have a unique excitability threshold, except in the singular limit e → 0, as explained in §3. This system is the main focus of this work and its in-depth analysis is presented in §3 for state jumps and in §4 for parameter ramping.

Here, we consider an excitability problem where the stable state a(P) for system (2.1) exists for any fixed value of the ramped parameter P. More recently, various classifications of excitability have emerged in the context of a different but related problem of excitable bursting where the stable state a(P) for system (2.1) loses stability or disappears at a certain setting of the ramped parameter P (Rinzel & Ermentrout 1989). For example, Hoppensteadt & Izhikevich (1997) and Izhikevich (2006) distinguish between class 1 and class 2 neuronal excitability depending on the bifurcation of the quiescent state and the associated continuous or discontinuous increase in the frequency of bursting. Similarly, Gerstner & Kistler (2002) distinguish between type I and type II excitabilities that are the same as Hoppensteadt & Izhikevich’s class 1 and 2 excitabilities, respectively. More generally, Golubitsky et al. (2001) classify excitable bursters by the codimension of the bifurcation in whose unfolding they first appear. Clearly, class 1 and 2, type I and II as well as Golubitsky’s excitabilities cannot be directly compared to our type A and B excitabilities because they refer to a different dynamical problem. Nonetheless, different excitability problems can be related in the following sense. For example, type A excitability occurs near a saddlenode-homoclinic bifurcation (Kuznetsov 1995) that gives rise to class 1/type I excitability, and type B excitability occurs near a singular Hopf bifurcation followed by a canard explosion (Benoît et al. 1981) that gives rise to class 2/type II excitability (Gerstner & Kistler 2002; Izhikevich 2006).

## 3. Type B excitability with state jumps

In this section, we fix P and discuss excitability in the (autonomous) stimulusfree problem (2.1) with instantaneous jumps of magnitude D in the state vector X. This is a convenient framework for discussing excitability thresholds and the

novel return mechanism found in the climate-carbon cycle model (1.1)–(1.2). It is also a good starting point for the analysis of the more complicated problem (2.2) with a time-dependent parameter in §4.

We focus on an example of the type B excitable behaviour shown in figure 1b in a singularly perturbed system of the form

$$\frac { d x } { d t } = f ( x , z , P , \epsilon ) \Big |$$

and (3.1) -  $\epsilon \frac { d z } { d t } = g ( x , z , P , \epsilon ) , \int$ 

with slow variable  $x \in \mathbb { R } ,$  fast variable  $z \in \mathbb { R } ,$  and parameter vector  $P \in \mathbb { R } ^ { m } .$  There is a singular perturbation parameter  $0 < \epsilon \ll 1$  , meaning that the system evolves on fast  $( t / \epsilon )$  and slow  $( t )$  time scales. It is useful to introduce a critical manifold  $S ( P ) = \{ ( x , z ) \in \mathbb { R } ^ 2 : g ( x , z , P , 0 ) = 0 \}$ 

that approximates the slow dynamics and is the  $\mathrm { d } z / \mathrm { d } t \! = \! 0$  isocline when  $g$  does not depend on e. Assume that system (3.1) satisfies the following conditions:

## (A1) There is an asymptotically stable equilibrium

$$a ( P , \epsilon ) \in \{ ( z , x ) \in \mathbb { R } ^ 2 : f ( x , z , P , \epsilon ) = g ( x , z , P , \epsilon ) = 0 \} .$$

(A2)  $\partial g ( x , z , P , 0 ) / \partial x \neq 0$  for any  $( x , z ) \in S ( P )$  so that the critical manifold can be written as  $x = h ( z , P )$ . Furthermore, near to  $a ( P , \epsilon )$ , the critical manifold has a fold transverse to the (slow) x direction, L(P), where  $\partial h / \partial z = 0$  and  $\partial ^ 2 h / \partial z ^ 2 \neq 0$ . Differentiating the critical manifold condition,  $g ( h ( z , P ) , z , P , 0 ) = 0$  , with respect to  $z$  shows that  $\partial h / \partial z = 0$  is the same as  $( \partial g ( x , z , P , 0 ) / \partial z ) | _ { x = h ( z , P ) } = 0$ , and  $\partial ^ 2 h / \partial z ^ 2 \neq 0$  requires  $\partial ^ 2 g ( x , z , P , 0 ) / \partial z ^ 2 | _ { x = h ( z , P ) } \neq 0$ . Therefore,

,P)

 $L ( P ) \in \left \{ ( x , z ) \in \mathbb { R } ^ 2 : \frac { \partial g ( x , z , P , 0 ) } { \partial z } \right | _ { x = M ( z , P ) } = 0 , \frac { \partial ^ 2 g ( x , z , P , 0 ) } { \partial z ^ 2 } \Big | _ { x = M ( z ) } \neq 0 \right \} .$  (A3) Initial conditions from within  $B _ { \delta } ( a ( P , \epsilon ) ) \supset L ( P )$  in the  $( x , z )$  phase space converge to  $a ( P , \epsilon )$  as  $t \rightarrow \infty$ .

System (3.1) satisfying assumptions (A1)–(A3) has properties (P1)–(P3) so we call this system excitable. In particular, fold L(P) provides an excitability threshold as shown in figure 1b, and  $g ( x , z , P , \epsilon )$  specifies the return mechanism, that is the shape, magnitude and duration of excitable responses. We will now describe the excitability threshold owing to a locally folded critical manifold, and the new return mechanism found in the climate-carbon cycle model (1.1)–(1.2).

## (a) Excitability threshold

In contrast to the example from figure 1a, the excitability threshold in the singularly perturbed system (3.1) from figure 1b is not unique. This property is best understood by looking at the limiting problem  $\epsilon \rightarrow 0$  on different time scales

<span id="page-7-0"></span>(a)

(b) - = 0

$$0 < \epsilon \ll 1$$

canard trajectories

Figure 2. Sketches of phase portraits near locally folded critical manifold  $S = S _ { \mathrm { a } } \cup L \cup S _ { \mathrm { r } }$  (green) illustrating excitability threshold in (a) the reduced system (3.2) and (b) the singularly perturbed system (3.1) with canard trajectories (blue). Wc lay denotes the centre manifold of the saddle-node equilibrium L for the one-dimensional layer system (3.3), a denotes the stable equilibrium for system (3.1),  $S _ { \mathrm { a } , \epsilon }$  and  $S _ { \mathrm { r } , \epsilon }$  (red) denote the attracting and repelling part of the slow manifold for system (3.1), respectively.

(Arnol’d 1994; Szmolyan & Wechselberger 2001). On the slow time scale t, one obtains the reduced system:

| and | dx dt = f(x, z,P, 0) ⎫ ⎬ 0 = g(x, z,P, 0) ⎭ |                   | - | (3.2) |
|-----|---------------------------------------------|-------------------|---|-------|
| and | dx = 0 dt dt dz = g(x,                      | ⎫ ⎪⎪⎬ z,P, 0) ⎪⎪⎭ |   | (3.3) |

that describes the evolution of the fast variable  $z$  for fixed  $x ,$  in fast time  $\tau = t / \epsilon$ .  $S _ { \mathrm { a } } ( P )$  and  $S _ { \mathrm { r } } ( P )$  correspond to the stable and unstable equilibrium, respectively, of the layer system. A fold L(P) of S(P) transverse to the slow x direction corresponds to a saddle-node bifurcation for the layer system. Therefore, in the limit  $\epsilon \rightarrow 0$  there is a unique excitability threshold,  $W _ { \mathrm { l a v } } ^ { c } ( L ( P ) ) \cup L ( P ) \cup S _ { \mathrm { r } } ( P )$  (figure  $2 a )$  , where  $W _ { \mathrm { l a y } } ^ { c } ( L ( P ) )$  is the left branch of the centre manifold of the saddle-node equilibrium L(P) for the one-dimensional layer system (3.3).

The geometric singular perturbation theory describes how to paste together the dynamical behaviour of the fast and slow limiting problems to obtain dynamics for the singularly perturbed problem with sufficiently small but non-zero e (Fenichel 1979; Jones 1995). Away from  $L ( P ) ,$  the normally hyperbolic manifolds  $S _ { \mathrm { a } } ( P )$  and

Sr(P) of hyperbolic equilibria for the layer system persist for sufficiently small  $\epsilon$  as invariant (and still normally hyperbolic) attracting  $S _ { \mathrm { a } , \epsilon } ( P , \epsilon )$  and repelling Sr,e(P,e) slow manifolds (shown in red in figure 2b) for the singularly perturbed system (3.1). The smaller the  $\epsilon$ , the closer to  $L ( P )$  is this persistence valid. In figure 2, the non-hyperbolic equilibrium L(P) for the layer system is the only place where normal hyperbolicity fails on  $S ( P )$ . Near to  $L ( P ) , \, S _ { \mathrm { a } , \epsilon } ( P , \epsilon )$  and  $S _ { \mathrm { r } , \epsilon } ( P , \epsilon )$  typically split, allowing for canard trajectories or ducks that follow the repelling slow manifold for a considerable amount of time before rapidly moving away from  $S _ { r , \epsilon } ( P , \epsilon )$  in the fast  $z$  direction (figure 2b; Benoît  $e t \ a l .$  1981; Benoît 1983; Arnol’d 1994; Krupa & Szmolyan 2001; Szmolyan & Wechselberger 2001). Owing to the  $\epsilon$ -dependent splitting between  $S _ { \mathrm { a } , \epsilon }$  and  $S _ { \mathrm { r } , \epsilon }$  and the associated continuum of canard trajectories, the unique excitability threshold of the limiting problem does not persist in the singularly perturbed system (3.1). Rather, for different choices of  $\sigma$  in definition 2.2, the excitability threshold is given by a different canard trajectory. One may want to choose  $\sigma$  such that the excitability threshold is the canard trajectory that follows  $S _ { \mathrm { r } , \epsilon } ( P , \epsilon )$  for the longest time. In contrast to type A excitability, the plot of  $\operatorname* { m a x } [ z ( t ) / z ^ { a } ]$  versus the jump magnitude  $\Delta$  is continuous giving no unique threshold value for D, where z a denotes the z component of  $a ( P , \epsilon )$ .

We illustrate these effects for the excitable system

and with

 $\frac { d x } { d t } = p _ 1 - x \, Q ( z , P )$  ⎪⎪⎬ ⎪ (3.4) e dz dt = p2 + p3z + xQ(z,P), ⎪⎭  $Q ( z , P ) = \sum _ { n = 0 } ^ n z ^ n p _ { n + 4 } .$ 

Figure 3 shows the response of system (3.4) to jumps of magnitude D in x, with dependence on the singular perturbation parameter  $\epsilon$  and the order  $N$  of the specific polynomial function  $Q ( z , P ) = \sum _ { n = 0 } ^ { N } z ^ { n } / n !$ . While the increase in the response remains distinct as an apparent discontinuity for  $\epsilon \leq 1 0 ^ { - 2 }$  and  $N \geq 2 ,$  its position on the A-axis varies noticeably with  $\epsilon \geq 1 0 ^ { - 3 }$  and  $N \leq 4$ . The unusually large response  $\operatorname* { m a x } [ z ( t ) / z ^ { a } ]$  in figure  $3 a$  is shown to scale as  $\epsilon ^ { - 1 }$  owing to the novel return mechanism described in the following section.

## (b) The return mechanism

The most commonly studied return mechanism is found in variants of the excitable van der Pol and FitzHugh–Nagumo equations (van der Pol 1920; FitzHugh 1961; Nagumo et al. 1962; Doi et al. 1999; Izhikevich 2006) and can be modelled using excitable systems of the form:

|     | x | dt = p1 + p2x +                                        | p3z ⎫ ⎪⎪ | - | (3.5) |
|-----|---|--------------------------------------------------------|----------|---|-------|
| and |   | \$\epsilon \frac { d z } { d t } = x + Q ( z , P ) .\$ | ⎪⎪⎭ ⎬    |   |       |

<span id="page-9-0"></span>

| (a)           | 104 |        |     | 0−4 |                    | (b) 102 |         |  |     |
|---------------|-----|--------|-----|-----|--------------------|---------|---------|--|-----|
| max [z(t)/za] | 103 |        |     | 0−2 | 10−3 max [z(t)/za] |         |         |  |     |
|               |     |        |     | 10  |                    |         |         |  |     |
|               |     | 0. 0.4 | 0.6 |     |                    |         | 0.2 0.4 |  | 0.6 |
| D D           |     |        |     |     |                    |         |         |  |     |

Figure 3. Response of the excitable system (3.4) to jumps in  $x$  of magnitude  $\Delta .$  We used  $p _ { 1 } = 0 . 5 ,$   $p _ 2 = 0 . 1 , p _ 3 = - 1$  and  $Q ( z , P ) = \sum _ { n = 0 } ^ N z ^ n / n ! .$  (a) Responses for  $N = 3$  and different  $\epsilon . ( b )$  Responses for  $\epsilon = 1 0 ^ { - 2 }$  and different  $N = 2 , 3 , 4 ,$  and  $\infty$  (from right to left). Note the logarithmic vertical scale in both panels.

Specifically, for  $Q ( z , P ) = p _ 7 z ^ 3 + p _ 6 z ^ 2 + p _ 5 z + p _ 4$  and  $\ 3 p _ 5 p _ 7 < p _ 6 ^ 2$  , the return mechanism is given by a cubic or an N-shaped critical manifold x =  $- Q ( z , P )$ . This is illustrated in figure 4a for  $Q ( z , P ) = - ( z - 1 . 2 ) ^ 3 + z - 1 . 2$ . Upon perturbing such a system from the stable equilibrium a to above the excitability threshold where |˙z||˙x|, the trajectory rapidly moves away from  $a$  towards larger  $z$  at a speed  $\sim O ( \epsilon ^ { - 1 } )$  until it slows down by the attracting part  $S _ { a 2 }$  of critical manifold  $S$  (figure 4a). Then, the trajectory crosses  $S _ { a 2 }$  towards smaller  $x$  and moves along  $S _ { a 2 }$  at a speed  $\sim O ( 1 )$  until it reaches fold  $L _ { 2 } .$  Next, the trajectory rapidly moves towards smaller z, slows down by  $S _ { a 1 }$  , crosses  $S _ { a 1 }$  towards larger  $x$  and approaches  $a$  along  $S _ { a 1 }$ . Such an excursion in the phase space results in a square-like excitable response (figure 4b) whose magnitude is given approximately by the horizontal distance between  $L _ { 1 }$  and  $L _ { 2 }$ ,

A ∼ 2 p2 6 − 3p5p7 3 ,

## and whose duration is ∼ O(1).

The same type of excitability threshold with a distinctively different return mechanism is found in the climate-carbon cycle model (1.1)–(1.2) and system (3.4). In system (3.4), the critical manifold  $\ x = - ( p _ 2 + p _ 3 z ) / Q ( z , P )$  grows monotonically with z, then folds and decays monotonically to zero if  $p _ 4 , p _ 6 > 0 , \ p _ 5 \geq 0$  and  $\ p _ j \geq 0$  for  $j = 7 , 8 , \dots$  This is illustrated in figure 4c for  $Q ( z , P ) = z ^ { 3 } / 3 ! + z ^ { 2 } / 2 ! + z + 1 .$  Upon perturbing such a system from  $a$  to above the excitability threshold where |˙z||˙x|, the trajectory rapidly moves away from a towards larger z but it does not encounter any slow manifold that would abruptly stop its predominantly horizontal motion. Rather, for small enough e, the trajectory converges rapidly to a line  $x = K - \epsilon z$  , where  $K > 0$  , and moves along this line until it arrives at approximately (zmax, 0), where zmax ∼ K/e. To see this, assume that the trajectory starts at  $( z ^ 0 , x ^ 0 )$  at time  $t _ 0 ,$  and  $P$  is such that

<span id="page-10-0"></span>

| (a) 0.5 | (b) |
|---------|-----|
|---------|-----|

|         |   |    |     |          | 0.5 1.0 |     |       |       |         |
|---------|---|----|-----|----------|---------|-----|-------|-------|---------|
| (c) 0.4 |   |    |     |          |         |     | (e) 0 |       |         |
|         |   |    |     | 0 101 00 |         |     |       |       |         |
| 0.1     | 1 | 10 | 102 |          | 5       | 1.0 |       | 02.52 | 102.530 |

Figure 4. Different return mechanisms ((a) and (c)) give rise to different types of excitable response ((b) and (d)). Shown are trajectories starting at initial conditions below (blue) and above (red) the excitability threshold, and the two nullclines (green). (a), (b) are obtained using equation (3.5) with \$\ p \_ { 1 } = 0 . 5 , \ p \_ { 2 } = p \_ { 3 } = - 1 , \ \epsilon = 1 0 ^ { - 3 } \ \$ and  $\ Q ( z , P ) = - ( z - 1 . 2 ) ^ { 3 } + z - 1 . 2$ .  $( c ) - ( e )$  are obtained using equation (3.4) with  $p _ 1 = 0 . 5 , p _ 2 = 0 . 1 , p _ 3 = - 1 , \epsilon = 1 0 ^ { - 3 }$  and  $Q ( z , P ) = z ^ 3 / 3 ! + z ^ 2 / 2 ! + z + 1$ . (e) expanded view around the right-most turning point of the (red) excitable trajectory from (c). Note the logarithmic vertical scales in (c)–(e).

 $Q ( z , P ) > K z ^ { n }$  for some  $K > 0$  and  $n \geq 3$  to the right of  $z ^ { 0 }$ . Then, for fixed  $x \neq 0 ,$  the term  $( - 1 , \epsilon ^ { - 1 } ) x Q ( z , P )$  in the vector field for  $( \mathrm { d } x / \mathrm { d } t , \mathrm { d } z / \mathrm { d } t )$  will dominate for large enough z, to the extent that away from x = 0, trajectories will run parallel to a line  $x = K - \epsilon z .$  As the trajectory approaches  $x \sim 0 ,$  it sharply turns around by crossing the two nullclines  $\mathrm { d } z / \mathrm { d } t = 0$  and  $\mathrm { d } x / \mathrm { d } t = 0$  (figure 4e). Next, the trajectory moves towards smaller z, slows down by  $S _ { \mathrm { a } }$  , crosses  $S _ { \mathrm { a } }$  towards larger  $x ,$  and approaches  $a$  at a speed  $\sim O ( 1 )$  along  $S _ { \mathrm { a } } .$  Such an excursion in the phase space results in an excitable response that is much shorter and has a much larger amplitude when compared with the response in systems (3.5). As  $\epsilon \rightarrow 0$ , the response amplitude becomes

$$A = z _ { \max } - z ^ 0 \sim \frac { K } { c } - z ^ 0 ,$$

where  $K$  depends linearly on  $x ^ 0$ . This result explains the  $\epsilon ^ { - 1 }$  scaling of the amplitude of excitable responses plotted in figure 3a. The time at which maximum is reached can be estimated using the time to blow-up for the singular system and will be  $t _ { \max } \sim t _ 0 + O ( \epsilon )$ .

## 4. Type B excitability with parameter ramping

This section discusses excitability in the (non-autonomous) stimulus problem (2.2), where one component of the parameter vector  $P ( t ) ,$  namely  $p _ { r } ( t ) \in \mathbb { R } ,$  is ramped at a rate v,

$$p _ r ( t ) = p _ r ( 0 ) + v t , \quad ( 4 . 1 )$$

and all the remaining components of  $P ( t ) ,$  including  $p \in \mathbb { R } ^ { k }$  and a small parameter  $\epsilon \in \mathbb R$ , do not vary in time. Henceforth, we refer to  $p _ r ( t )$  as the ramped parameter, to the stimulus-free problem (2.1) as the unramped system, and to the stimulus problem (2.2) as the ramped system. In addition to assumptions (A1)–(A3), we make two extra assumptions:

(A4) v is constant and, without any loss of generality, v> 0. (A5) In the unramped system (2.1), given by setting v = 0, a stable equilibrium a(P) and excitability threshold, e.g. due to a fold L(P) in type B systems from figure 1b, exist for any fixed setting of the ramped parameter  $p _ { r } ( t )$ .

Whether the ramped system (2.2) produces an excitable response depends on the initial condition X(0) and on pr (t). This brings us to an interesting question: what is the excitability threshold in ramped systems that preserve a quiescent state and, given  $X ( 0 )$  and  $p _ { r } ( 0 )$  , what is the critical rate,  $v _ { \mathrm { c } }$  , required to trigger an excitable response? In the context of the climate-carbon cycle problem with global warming (1.1)–(1.3), this question has relevance to the notion of dangerous rates of climate change.

We focus on type B excitable systems from figure 1b with parameter ramping. If  $v$  is small compared with the fast time scale of system (3.1), that is  $v \ll \epsilon ^ { - 1 }$  , then pr (t) becomes an additional slow variable and one has to consider a singularly perturbed problem

|     | dx dt = f(x,                 | z, pr , | p,e), | ⎫ ⎪⎪⎪  |       |
|-----|------------------------------|---------|-------|--------|-------|
|     | d = v pr t d                 |         |       | ⎪⎪ ⎬ ⎪ | (4.2) |
| and | e dz dt = g(x, z, pr , p,e), |         |       | ⎪⎪⎪⎭   |       |

with two slow variables  $x , p _ { r } \in \mathbb { R }$  and one fast variable  $z \in \mathbb { R } .$  System (4.2) has no equilibrium points when v = 0. Rather, a one-dimensional manifold

$$a ( p , \epsilon ) \in \{ ( x , z , p _ r ) \in \mathbb { R } ^ 3 : f ( x , z , p _ r , p , \epsilon ) = g ( x , z , p _ r , p , \epsilon ) = 0 \}$$

indicates the position of the stable equilibrium of the unramped system (3.1) for different fixed settings of  $p _ { r } ( t )$  in the  $( x , z , p _ { r } )$  phase space.

In §3, we showed that the excitability threshold in the unramped system (3.1) is unique only in the limiting case e → 0. Guided by this result we seek answers to the questions about the excitability threshold and critical rate in the ramped

## system (4.2) by analysing the ‘slow’ reduced system given by

and  $\frac { d x } { d t } = f ( x , z , p _ r , p , 0 ) ,$   $\frac { d p _ r } { d t } = v$  ⎪⎪⎪ ⎬ - (4.3)  $0 = g ( x , z , p _ r , p , 0 ) . \mathbf { J }$ 

With q denoting  $f$  or  $g$  and  $k$  denoting  $x , ~ z$  or  $p _ { r } , ~ \mathrm { w e }$  simplify notation by introducing

$$q ^ S ( z , p _ r , p ) = q ( x , z , p _ r , p , 0 ) | _ { x = h ( z , p _ r , p ) } ,$$

$$q _ k ( x , z , p _ r , p , \epsilon ) = \frac { \partial q ( x , z , p _ r , p , \epsilon ) } { \partial k } ,$$

qS k (z, pr , p) = vq(x, z, pr , p, 0) vk

and qS kk (z, pr , p) = v2q(x, z, pr , p, 0) vk2 h .

In the (x, z, pr ) phase space, the reduced system evolves on a folded twodimensional critical manifold

$$S ( p ) = \{ ( x , z , p _ r ) \in \mathbb { R } ^ 3 : g ( x , z , p _ r , p , 0 ) = 0 \} .$$

Near to  $a ( p , \epsilon )$  ,  $S ( p )$  is partitioned into the attracting part  $S _ { \mathrm { a } } ( p )$  , repelling part  $S _ { \mathrm { r } } ( p ) ,$  and a one-dimensional fold transverse to the (slow)  $x$  direction

$$L ( p ) \in \{ ( x , z , p _ r ) \in \mathbb { R } ^ 3 : g _ z ^ S ( z , p _ r , p ) = 0 \text { a n d } g _ { x z } ^ S ( z , p _ r , p ) \neq 0 \} ,$$

which follows from assumptions (A2) and (A5). Furthermore, S(p) is a graph over  $p _ r$  and  $z$ ,

$$x = h ( z , p _ r , p ) , \quad ( 4 . 4 )$$

which follows from  $g _ x ^ S ( z , p _ r , p ) \neq 0$  in assumption (A2) and the implicit function theorem.

Since excitable responses appear in the fast variable z (figure 4c–d), we need to study the evolution of z on S(p) in slow time t, and this is obtained by differentiating the algebraic constraint in equations (4.3) with respect to t,

$$g _ z ( x , z , p _ r , p , 0 ) \frac { d z } { d t } = - g _ x ( x , z , p _ r , p , 0 ) f ( x , z , p _ r , 0 ) - g _ { p r } ( x , z , p _ r , p , 0 ) v . \quad ( 4 . 5 )$$

## Then, the reduced system (4.3) becomes

$$\frac { d x } { d t } = f ( x , z , p _ r , p , 0 ) ,$$

and dpr = v dt dz dt =−gx (x, z, pr , p, 0)f(x, z, pr , p, 0) + gpr (x, z, pr , p, 0) v (0) (4.6)

Furthermore, it is useful to project  $( 4 . 6 )$  onto the  $( z , p _ { r } )$  plane using equation (4.4) to get the projected reduced system

$$\frac { d p _ r } { d t } = v$$

and ( 4.7) dz dt =−gS x (z, pr , p)f S (z, pr , p) + S S (z) . r (z, pr , p) v ⎪⎪⎪ ⎬ g p

Note that system (4.7) is singular at a fold,  $L ( p )$  , where  $g _ { z } ^ { S } ( z , p _ { r } , p ) = 0$ . As a result, z(t) blows up (diverges off to infinity in finite time t) when trajectories reach typical points on L(p). However, trajectories that approach special points on  $L ( p )$  where  $g _ { x } ^ { S } ( z , p _ { r } , p ) f ^ { S } ( z , p _ { r } , p ) + g _ { p r } ^ { S } ( z , p _ { r } , p ) \, v = 0$  in a (hyperbolic) direction so that  $\mathrm { d } z / \mathrm { d } t$  remains finite may cross a fold with finite speed (Benoît 1983). Such special points

 $F ( p , v ) \in \{ ( x , z , p _ r ) \in \mathbb { R } ^ 3 : g _ z ^ S ( z , p _ r , p ) = g _ x ^ S ( z , p _ r , p ) f ^ S ( z , p _ r , p ) + g _ { p r } ^ S ( z , p _ r , p ) v = 0 \} ,$  are called folded singularities (Takens 1976; Arnol’d 1994), pseudo singularities (Argemi 1978) or canard points (Szmolyan & Wechselberger 2001). In graphical terms, folded singularities are intersection points between one-dimensional manifolds L(p) and

 $\hat { S } ( p , v ) = \{ ( x , z , p _ r ) \in \mathbb { R } ^ 3 : g _ x ^ S ( z , p _ r , p ) f ^ S ( z , p _ r , p ) + g _ { p r } ^ S ( z , p _ r , p ) v = 0 \} \in S ( p ) ,$  in the  $( x , z , p _ { r } )$  phase space. To eliminate certain degenerate cases, we assume that (A6)  $\hat { S } ( p , v )$  is a graph over  $p _ r$  and can be expressed as  $z = u ( p _ r )$ .

The associated trajectories that cross from  $S _ { \mathrm { a } } ( p )$  to  $S _ { \mathrm { r } } ( p )$  via  $F ( p , v )$  are called singular canards. Folded singularities are absolutely essential to the understanding of the excitability threshold in slowly ramped systems that preserve stable equilibrium and, to make progress, we need to analyse the flow near folded singularities of the projected reduced system (4.7). The analysis is greatly facilitated by the following scaling also known as desingularization (Dumortier & Roussarie 1996; Krupa & Szmolyan 2001),

$$t = - \hat { t } g _ z ^ S ( z , p _ r , p ) , \quad ( 4 . 8 )$$

which preserves the direction of time on  $S _ { \mathrm { a } } ( p )$  but reverses it on  $S _ { \mathrm { r } } ( p )$ . The scaling gives the desingularized system,

$$\frac { d p _ r } { d t } = - g _ z ^ S ( z , p _ r , p ) v$$

⎪⎪⎬ ⎪ (4.9)

and dz dˆt = gS x (z, pr , p)f S (z, pr , p) + gS pr (z, pr , p)v. ⎪⎪⎭

Clearly, a folded singularity of the projected reduced system (4.7) is a regular equilibrium of the desingularized system (4.9). This means that we can study the phase portrait of the desingularized system (4.9) in a neighbourhood of F(p, v) using standard techniques. Then, we obtain the phase portrait of the projected reduced system (4.7) simply by changing the direction of time on Sr(p) in the phase portrait of (4.9). In general, folded singularities are classified as folded nodes, folded foci, folded saddles and folded saddlenodes, based on their classification as equilibria of the desingularized system. The relevant problem of possible types of folded singularities and singular canards in R3 with a folded two-dimensional critical manifold was addressed by Szmolyan & Wechselberger (2001).

In the phase portrait of the projected reduced system (4.7), one should be able to identify up to three different types of initial condition within Sa(p). The first type consists of initial conditions for which trajectories approach L(p) and then blow-up along a fast direction. They represent initial states of the ramped system that lead to excitable responses. The second type consists of initial conditions for which trajectories remain within  $S _ { \mathrm { a } } ( p )$  for all time. If these trajectories additionally approach and remain near  $a ( p , \epsilon )$  as  $t \rightarrow \infty$  , we say that the ramped system adiabatically follows the stable but changing equilibrium of the unramped system. The third type is initial conditions that give rise to canard trajectories crossing from  $S _ { \mathrm { a } } ( p )$  to  $S _ { \mathrm { r } } ( p )$  via the folded singularity  $F ( p , v )$ . According to definition 2.3, a boundary separating regions of the first and second type is the excitability threshold within  $S _ { \mathrm { a } } ( p )$ .

## (a) Necessary and sufficient condition for critical rate

Given assumptions (A1)–(A6), a phase portrait of the projected reduced system (4.7) has the following properties:

(i)  $a ( p , \epsilon ) \cap L ( p ) = \emptyset$  or  $a ( p , \epsilon ) \subset S _ { \mathrm { a } } ( p )$  (an intersection between  $a ( p , \epsilon )$  and L(p) would correspond to a Hopf bifurcation (Benoît et al. 1981) of the stable equilibrium for the unramped system (3.1) and violate (A5)). (ii)  $\hat { S } ( p , v )$  contains no folds transverse to the  $x$  direction nor self-intersections by assumption (A6). (iii) A folded singularity F(p, v) corresponds to an intersection between L(p) and  $\hat { S } ( p , v )$  ; this follows from equations (4.7) and definitions of  $L ( p )$  and  $\hat { S } ( p , v ) .$  (iv) The vector field points in the direction of increasing pr for all (z, pr ) ∈  $S ( p ) \setminus ( L ( p ) \setminus F ( p , v ) )$  ; this follows from equations (4.7) and (A7).

(v) If  $v \neq 0$ , given  $g _ { x } ^ { S } ( z , p _ { r } , p ) \neq 0$  in (A2) and definitions of  $a ( p , \epsilon ) , \, S ( p )$  and  $\hat { S } ( p , v )$ , it follows that  $\hat { S } ( p , v )$  intersects  $a ( p , \epsilon )$  only at special points  $( z , p _ r )$ , such that  $g _ { p r } ^ S ( z , p _ r , p ) = 0$ . Also,  $\hat { S } ( p , v ) \rightarrow a ( p , \epsilon )$  in the limit  $v \rightarrow 0$  (figure 5a).

One can check that properties (i)–(v) allow for two qualitatively different phase portraits of the projected reduced system (4.7) without a folded singularity, shown in figure 5b,c, one of the eight different portraits with a single-folded singularity shown in figure 5d–k, or combinations of these.

An excitable portrait requires an excitability threshold defining a critical value of  $v .$  In the two simple cases, either  $\hat { S } ( p , v )$  remains within  $S _ { \mathrm { a } } ( p )$  and can intersect  $a ( p , \epsilon )$  if  $g _ { p _ { r } } ^ { S } ( z , p _ { r } , p ) = 0$  (figure  $5 b ) ,$  or  $\hat { S } ( p , v )$  lies entirely within  $S _ { \mathrm { r } } ( p )$  (figure  $5 c ) .$  Neither case involves an excitability threshold within  $S _ { \mathrm { a } } ( p )$  because all initial conditions from  $S _ { \mathrm { a } } ( p )$  remain in  $S _ { \mathrm { a } } ( p )$  for all time (figure  $5 b )$  or reach  $L ( p )$  and blow-up (figure 5c). More interesting are transition cases between figure 5b and c, because these involve a folded singularity F(p, v)(figure 5d–k). A necessary condition for a folded singularity

gS pr (z, pr , p) =−gS x (z, pr , p)f S (z, p r , p) v = 0, (4.10)

requires the ramped parameter  $p _ { r } ( t )$  in the fast  $\mathrm { d } z / \mathrm { d } t$  component of the vector field; see appendix A(a) for details. Guided by the grey-shaded regions indicating subsets of  $S _ { \mathrm { a } } ( p )$  that remain in  $S _ { \mathrm { a } } ( p )$  for all time, we identify only two cases that involve an excitability threshold within  $S _ { \mathrm { a } } ( p )$ . These are a folded saddle in phase portrait (figure 5d) and a folded saddle-node in figure 5e. Since a folded saddlenode is not structurally stable (Kuznetsov 1995), it will unfold under typical changes in the parameter vector p into either phase portrait in figure 5b or a pair of folded singularities including folded saddle from figure 5d and folded node from figure 5j. This leaves only one phase portrait involving an excitability threshold that is structurally stable.

Hence, under assumptions (A1)–(A6), the ramped system (4.2) has an excitability threshold defining a critical ramping rate, vc, if the desingularized system (4.9) has an equilibrium F(p, v), and

v - vgS vz z  f S vgS vpr x + gS x vf S vpr + vgS vpr pr v  − vgS vpr z  f S vgS vz x + gS x vf S vz + vgS vz pr v  < 0,

(4.11)

meaning that F(p, v) is a saddle; see appendix A(b) for a derivation of equation (4.11). Furthermore, in the limit  $\epsilon \rightarrow 0$ , the excitability threshold is unique. Within  $S _ { \mathrm { a } } ( p )$  , this threshold is typically given by the singular canard trajectory through a folded saddle (shown in dark blue in figure 5d). In the threedimensional (x, z, pr ) phase space, the excitability threshold consists of three components: (I) the singular canard trajectory within  $S _ { \mathrm { a } } ( p )$  and all trajectories that converge to it, (II) the part of the fold curve L(p) past the folded saddle  $F ( p )$  and all trajectories that converge to it, and (III) the subset of  $S _ { \mathrm { r } } ( p )$ 

<span id="page-16-0"></span> $( a ) \quad \text { n o s i n g u l a r i t y , } v \rightarrow 0$  S = a

$$( b ) \quad \text { n o s i n g u l a r i t y } , v > 0$$

(c) no singularity, v > 0

$$p _ { r }$$

(d) folded saddle, v > 0

 $S _ { \mathrm { a } }$  Sr

(e) folded saddle-node, v > 0

(f) folded saddle-node, v > 0

(g) folded (stable) focus,

v > 0

$$( h ) \quad \text { f o l d e d c e n t r e , } v > 0$$

(i) folded (unstable) focus, v > 0

folded (stable) deg. node

Figure 5. Phase portraits of the projected reduced system system (4.7) satisfying assumptions (A1)–(A6) corresponding to the projections of critical manifold  $S$  onto the  $( z , p _ r )$  plane in the reduced system (4.6).  $S _ { \mathrm { a } } , L$  and  $S _ { \mathrm { r } }$  denote the attracting part, fold and the repelling part of  $S ,$  respectively. Initial conditions from  $S _ { \mathrm { a } }$  that remain in  $S _ { \mathrm { a } }$  for all time are shaded in grey.  $a$  denotes the stable equilibrium of the unramped system (dashed curve),  $S$  denotes the  $\mathrm { d } z / \mathrm { d } t \! = \! 0$  isocline of desingularized system (4.9) (green curve) and F denotes folded singularities (black dots). Canard trajectories that cross from Sa to  $S _ \mathrm { r }$  through  $F$  are shaded in light blue and unique singular canards tangent to the strong stable manifold of the equilibrium for the desingularized system are in dark blue.

(a)

(b)

Figure 6. A sketch of the phase portrait of the ramped system (4.2) near a folded saddle F.(a) Three components of the excitability threshold (I)–(III) in the limit  $\epsilon \rightarrow 0 .$  Perturbations that take trajectories from the shaded region across (I), (II) or (III) will cause an excitable response. The trajectory through  $F$  is the singular canard (dark blue).  $S _ { \mathrm { a } } , \, L$  and  $S _ { \mathrm { r } }$  denote the attracting part, fold and repelling part of critical manifold S, respectively (cf. figure 5d). (b) Phase portrait for  $0 < \epsilon \ll 1 .$  The slow attracting manifold,  $S _ { \mathrm { a } , \epsilon } ,$  and the slow repelling manifold,  $S _ { \mathrm { r } , \epsilon } ,$  intersect along the maximal canard trajectory (dark blue).

dividing initial conditions that end up on the grey-shaded part of  $S _ { \mathrm { a } } ( p )$  from those that blow-up (figure 6a). For sufficiently small but non-zero e and away from  $L ( p )$  , the (normally hyperbolic) attracting  $S _ { \mathrm { a } } ( p )$  and repelling  $S _ { \mathrm { r } } ( p )$  parts of the critical manifold S(p) perturb to nearby invariant (and still normally hyperbolic) slow manifolds  $S _ { \mathrm { a } , \epsilon } ( p , \epsilon )$  and  $S _ { \mathrm { r } , \epsilon } ( p , \epsilon )$  , respectively (Fenichel 1979; Jones 1995). At the fold curve, however,  $S _ { \mathrm { a } , \epsilon } ( p , \epsilon )$  and  $S _ { \mathrm { r } , \epsilon } ( p , \epsilon )$  typically split except for where they intersect along a special trajectory that is called a maximal canard (figure 6b). Specifically, Szmolyan & Wechselberger (2001) prove that a singular canard through a folded saddle for the limiting problem perturbs to a maximal canard for sufficiently small e. As the excitability threshold is no longer unique in analogy to the two-dimensional problem in figure 2, one may want to choose  $\sigma$  in definition 2.2 such that the threshold component (I) in the singularly perturbed system is the maximal canard trajectory and all trajectories that converge to it.

## (b) A framework for calculating the critical rate

To calculate the critical rate of ramping, vc, consider a phase portrait as in figure  $5 d$  with folded saddle at  $( z ^ { F } ( p , v ) , p _ { r } ^ { r } ( p , v ) )$  and assume the system to be at  $( z ^ 0 , p _ r ^ 0 ) \in S _ a ( p )$  at  $t = 0$ . Then, the critical rate is the value of v at which the (v-dependent) excitability threshold crosses  $( z ^ { 0 } , p _ { r } ^ { 0 } )$ . In most cases, the threshold can be computed only numerically as the stable invariant manifold  $W ^ s ( F )$  of the saddle equilibrium  $F ( p , v )$  for the desingularized system (4.9). This means that  $v _ { \mathrm { c } }$  too has to be obtained numerically. However, if  $( z ^ { 0 } , p _ { r } ^ { 0 } )$  is sufficiently close to F(p, v), the threshold can be approximated by its linearization at  $F ( p , v )$  , that is a straight line through  $F ( p , v )$  in the direction of the eigenvector

 $w ( p , v ) = ( w _ 1 ( p , v ) , w _ 2 ( p , v ) ) ^ { \mathrm { T } }$  corresponding to the negative eigenvalue of saddle equilibrium  $F ( p , v )$ . Then,  $v _ c$  can be calculated from the condition for the threshold line to cross (z 0, p0 r ):

$$p _ r ^ 0 - p _ r ^ F ( p , v _ c ) = \frac { w _ 2 ( p , v _ c ) } { w _ 1 ( p , v _ c ) } [ z ^ 0 - z ^ F ( p , v _ c ) ] . \quad ( 4 . 1 2 )$$

In some cases, this implicit general condition simplifies to an explicit formula for the critical rate vc. For example, later equation (5.5) gives such a formula for the climate-carbon cycle model (1.1)–(1.3).

## 5. The compost-bomb instability

In this section, we explain the compost-bomb instability reported in Luke & Cox (in press). Specifically, we derive the critical speed of global warming above which the mechanism of type B excitability causes an abrupt increase in peatland soil temperature that is accompanied by a potentially catastrophic release of peatland carbon into the atmosphere.

To use the general framework developed in §4, we recognize that the climatecarbon cycle model with global warming (1.1)–(1.3) is a singularly perturbed system with two slow variables  $C , T _ { \mathrm { a } } \in \mathbb { R }$  , one fast variable  $T \in \mathbb { R }$  and singular perturbation parameter e. The slow dynamics of equations (1.1)–(1.3) can be approximated by the reduced flow, obtained by setting  $\epsilon = 0$  , evolving on a two-dimensional critical manifold

 $S = \{ ( C , T , T _ a ) \in \mathbb { R } ^ 3 : C = \lambda ( T - T _ a ) [ A r ( T ) ] ^ { - 1 } \}$  that has a unique fold transverse to the (slow) C direction

$$L = \{ ( C , T , T _ a ) \in \mathbb { R } ^ 3 : T _ a = T - \alpha ^ { - 1 } \} .$$

The ramped system (1.1)–(1.3) has no equilibrium points but the unramped system, obtained by setting v = 0 in equations (1.1)–(1.3), has a unique equilibrium at

$$( C ^ { \text { e q } } , T ^ { \text { e q } } ) = ( H \, r ( T ^ { \text { e q } } ) ^ { - 1 } , T _ { \text { a } } + A H \lambda ^ { - 1 } ) .$$

We find from linearizing (1.1)–(1.2) that  $( C ^ { \mathrm { e q } } , T ^ { \mathrm { e q } } )$  is asymptotically stable if  $\exp [ \alpha ( A H \lambda ^ { - 1 } + T _ n ) ] > \frac { \alpha A H - \lambda } { \mu _ 0 } \approx - 5 1 . 1 6 \quad \text { a n d } \quad \frac { \lambda } { \mu r ( T ^ { + 1 } ) } > 0 ,$ 

that is for all  $T _ { \mathrm { a } } \in \mathbb { R } .$  In the phase space of the ramped system (1.1)–(1.3),  $a = \{ ( C , T , T _ a ) \in \mathbb { R } ^ 3 : T _ a = T - A H \lambda ^ { - 1 } \} \subset S$ 

indicates the position of the unique asymptotically stable equilibrium of the unramped system for different but fixed settings of Ta. It follows that, for the given parameter values, the climate-cycle carbon model (1.1)–(1.3) satisfies requirements (A1)–(A5) for all  $T _ { \mathrm { a } } \in \mathbb { R }$ .

To describe the evolution of the fast variable T on S in slow time t, we set  $\epsilon = 0$  in equations (1.1)–(1.3) to get the reduced system, differentiate the resulting algebraic equation with respect to t, and rewrite the reduced system as

$$\frac { d C } { d t } = H - C r ( T ) ,$$

and

 $\frac { d T _ n } { d x } = v$  dt dT =−r(T)(APl−1 + Ta − T) + v Al−1C(T) − 1 . dt

(5.2)

Then, we use the condition for S in equation (5.1) to obtain the projection of the reduced system onto the  $( T , T _ { \mathrm { a } } )$  plane

and dT = v dt a dT =−r(T)(APl−1 + Ta − T) + v ⎪⎪ ⎬ (5.3)

that is singular at the fold  $L$  where  $\alpha ( T - T _ { \mathrm { a } } ) - 1 = 0$ . This singularity is removed by the following scaling

$$t = - \hat { t } [ \alpha ( T - T _ a ) - 1 ] ,$$

which gives the desingularized system

and

dTa ˆ= v[1 + a(Ta − T)] ⎫ v. ⎪⎪⎬ ⎪⎪ (5.4)  $\frac { d T } { d t } = r ( T ) ( A H \lambda ^ { - 1 } + T _ n - T ) + v .$ 

In the desingularized system (5.4), the  $\mathrm { d } T / \mathrm { d } \hat { t } = 0$  isocline

$$\hat { S } = \{ ( C , T , T _ a ) \in \mathbb { R } ^ 3 : T _ a = T - ( A H \lambda ^ { - 1 } + v \, r ( T ) ^ { - 1 } ) \} ,$$

intersects the  $\mathrm { d } T _ a / \mathrm { d } \hat { t } = 0$  isocline  $L$  at a point

$$F = ( T ^ F , T _ 0 ^ F ) = \left ( \frac { 1 } { \alpha } \log \left [ \frac { v } { r ( \alpha ^ { - 1 } - A T h ^ { - 1 } ) } \right ] , T ^ F - \frac { 1 } { \alpha } \right ) .$$

For the given parameter values, condition (4.11) is satisfied so F is a saddle equilibrium of the desingularized system (5.4) (and, hence, a folded saddle of the reduced system (5.3)) with eigenvalues

$$s _ { \pm } = ( \pm \sqrt { B ^ 2 + 1 } - B ) \alpha v ,$$

and the eigenvector w = (w1, w2)T corresponding to the negative eigenvalue s− is given by

$$w = ( 1 + B + \sqrt { B ^ 2 + 1 } , 1 ) ^ T ,$$

$$B = [ 2 ( 1 - \alpha A H \lambda ^ { - 1 } ) ] ^ { - 1 } \approx 1 . 9 7 .$$

<span id="page-20-0"></span>

| (a) υc (°Cyr–1)×102 |      |      |      |      | (b)     |        |                                                                                                             |      |
|---------------------|------|------|------|------|---------|--------|-------------------------------------------------------------------------------------------------------------|------|
|                     |      |      |      |      | tc (yr) |        |                                                                                                             |      |
|                     |      |      |      |      | 0       |        |                                                                                                             | س    |
|                     | 10–4 | 10–3 | 10–2 | 10–1 |         | 10–4 - | 10–3 10–2 - (kg °C−1m−2) \$\epsilon ( \text { k g } ^ \circ \text { C } ^ { - 1 } \text { m } ^ { - 2 } )\$ | 10–1 |

Figure 7. (a) Critical rate of global warming,  $v _ { \mathrm { c } }$  as a function of  $\epsilon = \mu / A$  with fixed  $A = 3 . 9 \times$  107 (J kg−1) and varied m, obtained using (solid curve) numerical solutions to equations (1.1)– (1.3) as well as analytical formulae (dashed line) (5.6) and (dotted line) (5.7) derived for  $\epsilon \rightarrow 0$ .  $( b )$  Critical time to reach  $1 0 0 ^ { \circ } \mathrm { C } , \, t _ { \mathrm { c } } ,$  calculated for  $v = v _ { \mathrm { c } } + 0 . 0 0 1 ~ ( ^ { \circ } \mathrm { C \, y r } ^ { - 1 } ) .$  The initial condition is the stable equilibrium of the unramped system with  $T _ { a } ^ { 0 } \! = \! 0$  ( CC). The dots indicate  $\epsilon \approx 0 . 0 6 4$   $( \mathrm { k g } \, ^ { \circ } \mathrm { C } ^ { - 1 } \, \mathrm { m } ^ { - 2 } )$  for  $\mu = 2 . 5 \times 1 0 ^ { 6 } ~ ( \mathrm { J \, m ^ { - 2 \, \circ } C ^ { - 1 } ) .$ 

We now have all the necessary ingredients to extract the critical rate of global warming, vc, from the general condition (4.12). Given an initial condition  $( C ^ 0 , T ^ 0 , T _ a ^ 0 ) \in S _ a$  sufficiently close to  $F ,$  using equation (4.12), and as far as  $\epsilon = \mu / A \rightarrow 0 ,$  the climate-carbon cycle model  $( 1 . 1 ) { - } ( 1 . 3 )$  will exhibit a very large excitable response (the compost-bomb instability) if the rate of global warming exceeds the critical value

vc = r0 2Ba exp - (1 + B + √1 + B2)(aT0 B + √1 + B2 a + 1) − aT0  + Elin + Ee, (5.5) where  $E _ { \mathrm { l i n } }$  accounts for the deviation of the actual stable manifold of  $F$  from its linearization at the initial condition (C0, T0, T0 a ) used in the derivation of equation (4.12), and Ee is a correction for non-zero e. In the special but realistic case with the initial condition at the unique stable equilibrium of the unramped system, that is  $( C ^ 0 , T ^ 0 , T _ 0 ^ 0 ) = ( H r _ 0 ^ { - 1 } \text { e } ^ { - \alpha T ^ 0 } , T _ 0 ^ 0 + A H \lambda ^ { - 1 } , T _ 0 ^ 0 )$ , the critical rate a (5.5) , that formul simplifies to

 $v _ c \approx \frac { m } { 2 B \alpha } \exp \left [ \alpha T _ 0 ^ 0 + 1 + \frac { 1 } { 2 B ( B + \sqrt { 1 + B ^ 2 ) } } \right ] , \quad ( 5 . 6 )$  where “ $\approx$  arises from neglecting  $\textit { E } _ { \mathrm { l i n } }$  and  $\textit { E } _ { \epsilon }$ . Furthermore, if  $2 B ^ 2 \gg 1$ , equation (5.6) simplifies to

 $v _ c \approx \frac { m } { 2 B \alpha } \exp ( \alpha T _ 0 ^ 0 + 1 ) \quad ( 5 . 7 )$  that is independent of the initial conditions  $C ^ 0$  and  $T ^ 0$  . A comparison in figure  $7 a$  between numerically calculated vc (solid curve) and its approximation given by equations (5.6) (dashed line) and (5.7) (dotted line) reveals a very good agreement for sufficiently small e. A small discrepancy between the solid curve and the

<span id="page-21-0"></span>

| (a)     |     |        |                                                |    |         | 103 |              |    |
|---------|-----|--------|------------------------------------------------|----|---------|-----|--------------|----|
| 60      |     |        |                                                |    |         |     |              |    |
| m–2)    |     |        |                                                |    | Ta (°C) |     |              |    |
|         |     |        |                                                |    |         | 103 |              |    |
| C (kg   |     |        | (b) T (°C) T (°C) T (°C) m–2) C (kg m–2) C (kg |    | Ta (°C) |     |              |    |
| (c)     |     |        |                                                |    |         | 103 |              |    |
| Ta (°C) |     |        |                                                |    |         |     |              |    |
|         | 103 | 10 2   |                                                | 10 |         | 0   | 40 time (yr) | 80 |
|         |     | T (°C) |                                                |    |         |     |              |    |

Figure 8. Spiky excitable responses in the climate-carbon cycle model with global warming (1.1)– (1.3) with  $\epsilon \approx 0 . 0 6 4 ~ ( \text { k g } ^ { \circ } \text { C } ^ { - 1 } \text { m } ^ { - 2 } )$  and  $r ( T ) = r _ { 0 } \sum _ { n = 0 } ^ { 0 } ( \alpha T ) ^ n / n !$ . The solution starting at the equilibrium of the unramped system  $( C , T , T _ { \mathrm { a } } ) = ( 5 0 , 8 . 1 5 , 0 )$  (red dot) is shown as (left column) a trajectory in the (C, T, Ta) phase space and (right column) a response of the soil temperature  $T$  in time  $t$ . Different rows show (a) sub-threshold response for  $\textit { v = 0 . 0 7 5 \, ( ^ { \circ } \text { C y r } ^ { - 1 } ) < v _ { \mathrm { c } }$ , (b) single-spike excitable response for  $v = 0 . 0 9 \, ( { } ^ { \circ } \text { C } \, \text { y r } ^ { - 1 } ) > v _ { \text { c } }$  and  $( c )$  double-spike excitable response for v = 0.3 (◦C yr−1) >vc. For reference, included are: the two-dimensional critical manifold  $S = S _ { \mathrm { a } } \cup L \cup S _ { \mathrm { r } }$  (grey surface), the unique fold  $L$  of  $S$  and the unique asymptotically stable equilibrium a of the unramped system (black curves), the folded saddle F (black dot) and the singular canard trajectory (blue) indicating the excitability threshold within  $S _ { \mathrm { a } }$  (for  $\epsilon \rightarrow 0$ ). Note the logarithmic T-scale.

dashed line is expected even as  $\epsilon \rightarrow 0$  because of  $E _ { \mathrm { l i n } }$ . Given a value of  $v _ { \mathrm { c } }$  it is interesting to calculate the critical time, tc, defined as the time to reach the temperature of 100 (◦C). Results in figure 7b suggest that about 20 years of global warming at a constant rate  $v _ { \mathrm { c } } \approx 0 . 0 9$  (  $\mathrm { { ^ \circ C \, y r ^ { - 1 } } }$  ) may already cause spontaneous combustion of peatlands.

In figure 8, we fix the initial condition (red dot) and explain three qualitatively different responses of the climate-carbon cycle model (1.1)–(1.3) for different rates of global warming v. To avoid numerical problems encountered in Luke & Cox (in press) owing to the model stiffness illustrated in figure 4e, we used  $r ( T ) = r _ { 0 } \sum _ { n = 0 } ^ { 0 } ( \alpha T ) ^ { n } / n !$  rather than  $r ( T ) = r _ { 0 } \exp \left ( \alpha T \right ) = r _ { 0 } \sum _ { n = 0 } ^ { \infty } ( \alpha T ) ^ { n } / n ! .$  For  $v = 0 . 0 7 5 \, ( { } ^ { \circ } \mathrm { C \, y r } ^ { - 1 } ) < v _ { \mathrm { c } }$  (figure  $8 a ) ,$  the initial condition is below the excitability threshold approximated by the singular canard trajectory (blue), so the system does not produce any excitable responses. Rather, the (red) trajectory moves towards a straight away, meaning that the ramped system quickly approaches and then adiabatically follows the stable but changing equilibrium of the unramped system. However, as the rate of global warming is increased to  $v = 0 . 0 9 \ ( \mathrm { ^ \circ C y r ^ { - 1 } } )$   $> v _ { \mathrm { c } }$  (figure  $8 b ) ,$  the folded singularity  $F$  and the excitability threshold shift their position such that the same initial condition is now above the excitability threshold. As a result, the ramped system reaches the fold of the slow manifold and exhibits an explosive increase in the soil temperature, T, associated with a catastrophic release of soil carbon into the atmosphere. After the excitable spike, the system returns to the attracting part of the slow manifold approximated by Sa, finds itself below the excitability threshold, approaches and then adiabatically follows the stable but changing equilibrium a of the unramped system. Clearly, for large enough v, the system can exhibit more than one excitable spike. In figure  $8 c$  for  $v = 0 . 3 \ ( ^ { \circ } \text { C } \, \text { y r } ^ { - 1 } ) > v _ { \text { c } }$  , when the system returns to the attracting part of the slow manifold following the first excitable spike, it still finds itself above the excitability threshold and produces the second spike only after which the trajectory approaches a. Note that the phenomenon of multi-pulse excitability was first described by Wieczorek et al. (2002) in connection with n-homoclinic orbits to a saddle focus. The multiple-spike excitable response described here manifests in a similar way but has a rather different underlying dynamical mechanism.

## 6. Conclusions

This work identifies and analyses a novel excitability type in systems with ramping—a steady, slow and monotonic change in one of the parameters, pr , called the ramped parameter. The unramped system considered here is of slow– fast nature and its (unique) asymptotically stable equilibrium exists for any fixed setting of  $p _ { r }$ . When  $p _ { r }$  is ramped sufficiently slowly from one setting to another, the system can adiabatically follow the stable but changing equilibrium. However, very large excitable responses appear when  $p _ { r }$  is ramped above some critical rate of ramping.

We showed that such an excitable system forms a singularly perturbed problem with at least two slow variables and focused on the case with locally folded critical (slow) manifold. Using concepts from singular perturbation theory, we studied the system dynamics in terms of folded singularities and associated

canard trajectories corresponding to the intersection of an attracting and repelling slow manifold. In this way, we uncovered possible phase portraits of the ramped system, identified those that give rise to excitability, and gave a necessary and sufficient condition for the existence of a critical ramping rate. Furthermore, we identified a novel type of excitability threshold related to a singular canard trajectory through a folded saddle, and explained the very large amplitude of excitable responses by revealing a novel slow–fast return mechanism that allows for single- or multiple-spike excitable responses. Finally, we derived a general condition for calculating the critical rate of ramping.

The general analysis was motivated by the recently reported ‘compostbomb instability’ (Luke & Cox in press)—a potentially catastrophic explosive release of peatland soil carbon into the atmosphere as the greenhouse gas carbon dioxide, which could significantly accelerate anthropogenic global warming (Khvorostyanov et al. 2008b). Such apparent discontinuities in the response of the climate system to forcing are commonly termed ‘climate tipping points’. Previous studies of climate tipping points have tended to focus on bifurcations or the levels of equilibrium global warming beyond which each tipping point is likely to be excited (Lenton et al. 2008; Thompson & Sieber in press). In contrast, we have shown here that there is a general class of dynamical systems, including the climate-carbon cycle model (1.1)–(1.3), which define a dangerous rate rather than a dangerous level per se. We suspect that such rate-dependent tipping points are much more common in the climate system than is typically assumed, and suggest that deriving the associated critical rates of global warming, as we have done here for the ‘compost-bomb instability’, would provide valuable guidance for climate change policy.

S.W. thanks Mark Holland for useful remarks. P.A. thanks Kiyoyuki Tchizawa for helpful discussions about canards in singular systems.

## Appendix A

## (a) Folded singularity condition

A point (pr , z) ∈ S is a folded singularity for system (4.7) iff (pr , z) is an equilibrium for system (4.9) or  $g _ { z } ^ S ( z , p _ r , p ) = g _ { x } ^ S ( z , p _ r , p ) f ^ S ( z , p _ r , p ) +$   $v g _ { p _ r } ^ S ( z , p _ r , p ) = 0$ . By definition of  $L , \ ( p _ r , z )$  is an equilibrium for system (4.9) if  $( p _ r , z ) \in L$ . Because  $f ^ S ( z , p _ r , p ) = 0$  iff  $( p _ r , z ) \in a$  by definition of a, and  $a \cap L = \emptyset$  by property (i), we have  $f ^ S ( z , p _ r , p ) \neq 0$  if  $( p _ r , z ) \in L$ . Also,  $g _ x ^ S ( z , p _ r , p ) \neq 0$  is required by assumption (A2). Hence, (pr , z) is an equilibrium for system (4.9) iff  $( p _ r , z ) \in L$  and  $g _ { p r } ^ S ( z , p _ r , p ) = - g _ x ^ S ( z , p _ r , p ) f ^ S ( z , p _ r , p ) / v \neq 0$ .

## (b) Folded saddle condition

Linearizing system (4.9) at  $F$  gives a  $2 \times 2$  Jacobian matrix with entries  $J _ { 1 1 } =$   $- v ( \partial g _ z ^ S ( z , p _ r , p ) / \partial p _ r ) | _ F , \ J _ { 1 2 } = - v ( \partial g _ z ^ S ( z , p _ r , p ) / \partial z ) | _ F , J _ { 2 1 } = ( \partial [ g _ x ^ S ( z , p _ r , p ) f ^ S ( z , p _ r ,$   $p ) + g _ { p _ r } ^ S ( z , p _ r , p ) v ] ) / \partial p _ r | _ F$ , and  $J _ { 2 2 } = ( \partial [ g _ x ^ S ( z , p _ r , p ) f ^ S ( z , p _ r , p ) + g _ { p _ r } ^ S ( z , p _ r , p ) v ] ) /$   $\partial z | _ F$ . If  $J _ { 1 1 } J _ { 2 2 } - J _ { 1 2 } J _ { 2 1 } < 0$ , the Jacobian matrix has two real eigenvalues of opposite sign so F is a saddle equilibrium of the desingularized system (4.9) and a folded saddle of the projected reduced system (4.7).

<span id="page-24-0"></span>

## References

Al-Naimee, K., Marino, F., Ciszak, M., Meucci, R. & Arecchi, F. T. 2009 Chaotic spiking and incomplete homoclinic scenarios in semiconductor lasers with optoelectronic feedback. New J. Phys. 11, 1–11 (073022). Argemi, J. 1978 Approche qualitative d’un probléme de perturbations singuliéres dans  $R ^ { 4 } .$  In Equadiff 1978 (eds R. Conti, G. Sestini & G. Villari), pp. 333–340. Firenza: Italia. Arnol’d, V. I. 1994 Relaxation oscillation in dynamical systems V: bifurcation theory and catastrophe theory (ed. V. I. Arnol’d), ch. 4. Berlin, Germany: Springer. Benoît, E. 1983 Systèmes lents-rapides dans  $R ^ { 3 }$  et leur canards.  $A s t e r i s q u e$  109–110, 159–191. Benoît, E., Callot, J. F., Diener, F. & Diener, M. 1981 Chasse au canard. Collectanea Mathematica 31–32, 37–119. Coullet, P., Frisch, T., Gilli, J. M. & Rica, S. 1994 Excitability in liquid crystal. Chaos 4, 485–489. (doi:10.1063/1.166026) Cox, P. M., Betts, R. A., Jones, C. D., Spall, S. A. & Totterdell, I. J. 2000 Acceleration of global warming due to carbon-cycle feedbacks in a coupled climate model. Nature 408, 184–187. (doi:10.1038/35041539) Doi, S., Inoue, J., Sato, S. & Smith, C. E. 1999 Bifurcation analysis of neuronal excitability and oscillations. In Modeling in the neurosciences: from ionic channels to neural networks (ed.  
R. Poznanski), pp. 443–473. New York, NY: Harwood Academic Publishers. Dubbeldam, J. L. A., Krauskopf, B. & Lenstra, D. 1999 Excitability and coherence resonance in lasers with saturable absorber. Phys. Rev. E 60, 6580–6588. (doi:10.1103/PhysRevE.60.6580) Dumortier, F. & Roussarie, R. 1996 Canard cycles and center manifolds (with an appendix by Chengzhi Li). Memoirs of the American Mathematical Society, No. 577. Providence, RI: American Mathematical Society. Fenichel, N. 1979 Geometric singular perturbation theory. J. Diff. Equ. 31, 53–98. (doi:10.1016/ 0022-0396(79)90152-9) FitzHugh, R. 1955 Mathematical models of threshold phenomena in the nerve membrane. Bull. Math. Biophys. 17, 257–278. (doi:10.1007/BF02477753) FitzHugh, R. 1961 Impulses and physiological states in theoretical models of nerve membrane. Biophys. J. 1, 445–466. (doi:10.1016/S0006-3495(61)86902-6) Friedlingstein, P. et al. 2006 Climate-carbon cycle feedback analysis: results from the C4MIP model intercomparison. J. Clim. 19, 3337–3353. (doi:10.1175/JCLI3800.1) Gerstner, W. & Kistler, W. M. 2002 Spiking neuron models. Single neurons, populations, plasticity. Cambridge, UK: Cambridge University Press. Golubitsky, M., Josi´c, K. & Kaper, T. 2001 An unfolding theory approach to bursting in fast–slow systems. In Global analysis of dynamical systems: Festschrift dedicated to Floris Takens for his 60th birthday (eds H. W. Broer, B. Krauskopf & G. Vegter), pp. 277–308. Bristol, UK and Philadelphia, PA: Institute of Physics Publishing. (doi:10.1887/0750308036/b1058c10) Goulding, D., Hegarty, S. P., Rasskazov, O., Melnik, S., Hartnett, M., Greene, G., McInerney,  
J. G., Rachinskii, D. & Huyet, G. 2007 Excitability in a quantum dot semiconductor laser with optical injection. Phys. Rev. Lett. 98, 1–4 (153903). Hodgkin, A. & Huxley, A. 1952 A quantitative description of membrane current and its application to conduction and excitation in nerve. J. Physiol. 117, 500–544. Hoppensteadt, F. C. & Izhikevich, E. M. 1997 Weakly connected neural networks. New York, NY: Springer. Izhikevich, E. M. 2006 Dynamical systems in neuroscience: the geometry of excitability and bursting. Cambridge, MA: The MIT Press. Jones, C. K. R. T. 1995 Geometric singular perturbation theory. In Dynamical systems (Montecatini Terme, 1994). Lecture Notes in Mathematics, vol. 1609, pp. 44–118. Berlin, Germany: Springer. (doi:10.1007/BFb0095239) Khvorostyanov, D. V., Krinner, G., Ciais, P., Heimann, M. & Zimov, S. A. 2008a Vulnerability of permafrost carbon to global warming. Part I. Model description and role of heat generated by organic matter decomposition. Tellus 60B, 250–264. (doi:10.1111/j.1600-0889.2007.00333.x)

Khvorostyanov, D. V., Ciais, P., Krinner, G., Zimov, S. A., Corradi, Ch. & Guggenberger, G. 2008b Vulnerability of permafrost carbon to global warming. Part II: sensitivity of permafrost carbon stock to global warming. Tellus 60B, 265–275. (doi:10.1111/j.1600-0889.2007.00336.x) Kirschbaum, M. U. F. 1995 The temperature dependence of soil organic matter decomposition, and the effect of global warming on soil organic C storage. Soil Biol. Biochem. 27, 753–760. (doi:10.1016/0038-0717(94)00242-S) Krauskopf, B., Schneider, K., Sieber, J., Wieczorek, S. & Wolfrum, M. 2003 Excitability and selfpulsations near homoclinic bifurcations in semiconductor laser systems. Opt. Commun. 215, 367–379. (doi:10.1016/S0030-4018(02)02239-3) Krupa, M. & Szmolyan, P. 2001 Extending geometric singular perturbation theory to nonhyperbolic points—fold and canard points in two dimensions. SIAM J. Math. Anal. 33, 286–314. (doi:10.1137/S0036141099360919) Kuznetsov, Y. A. 1995 Elements of applied bifurcation theory. Applied Mathematical Sciences, vol. 112. Berlin, Germany: Springer. Lenton, T. M., Held, H., Kriegler, E., Hall, J. W., Lucht, W., Rahmstorf, S. & Schellnhuber, H. J. 2008 Tipping elements in the Earth’s climate system. Proc. Natl Acad. Sci. USA 105, 1786–1793. (doi:10.1073/pnas.0705414105) Lindner, B. García-Ojalvo, J., Neiman, A. & Schimansky-Geier, L. 2004 Effects of noise in excitable systems. Phys. Rep. 392, 321–424 (063901). (doi:10.1016/j.physrep.2003.10.015) Luke, C. M. & Cox, P. M. In press. Soil carbon and climate change: from the Jenkinson effect to the compost-bomb instability. Eur. J. Soil Sci.(10.1111/j.1365-2389.2010.01312.x) Marino, F., Catalán, G., Sánchez, P., Balle, S. & Piro, O. 2004 Thermo-optical canard orbits and excitable limit cycles. Phys. Rev. Lett. 92, 1–4 (073901). (doi:10.1103/PhysRevLett. 92.073901) Marino, F., Marin, F., Balle, S. & Piro, O. 2007 Chaotically spiking canards in an excitable system with 2D inertial fast manifolds. Phys. Rev. Lett. 98, 1–4 (074104). (doi:10.1103/PhysRevLett. 98.074104) Nagumo, J., Arimoto, S. & Yoshizawa, S. 1962 An active pulse transmission line simulating nerve axon. Proc. IRE. 50, 2061–2070. (doi:10.1109/JRPROC.1962.288235) Plaza, F., Velarde, M. G., Arecchi, F. T., Boccaletti, S., Ciofini, M. & Meucci, R. 1997 Excitability following an avalanche-collapse process. Europhys. Lett. 38, 85–90. (doi:10.1209/epl/i1997- 00205-7) Rinzel, J. & Ermentrout, G. B. 1989 Analysis of neural excitability and oscillations. In Methods in neuronal modeling (eds C. Koch & I. Segev). Cambridge, MA: The MIT Press. Ruoff, P. 1982 Excitability in a closed stirred Belousov–Zhabotinskii system. Chem. Phys. Lett. 90, 76–80. (doi:10.1016/0009-2614(82)83328-9) Szmolyan, P. & Wechselberger, M. 2001 Canards in R3. J. Diff. Equ. 177, 419–453. (doi:10.1006/ jdeq.2001.4001) Takens, F. 1976 Constrained equations: a study of implicit differential equations and their discontinuous solutions. In Structural stability, the theory of catastrophes, and applications in the sciences (Proc. Conf. Battelle, Seattle Research Center, Seattle, Washington, 1975). Lecture Notes in Mathematics, vol. 525, pp. 143–234. Berlin, Germany: Springer. Thompson, J. M. T. & Sieber, J. In press. Predicting climate tipping as a noisy bifurcation: a review. Int. J. Bifurcations Chaos. Thornley, J. H. M. 1971 Energy, respiration and growth in plants. Ann. Bot. 35, 721–728. Tredicce, J. R. 2000 Fundamental issues of nonlinear laser dynamics. In AIP Conf. Proc. (eds B. Krauskopf & D. Lenstra), vol. 548, pp. 238. Melville, NY: AIP. van der Pol, B. 1920 A theory of the amplitude of free and forced triode vibrations. Radio Rev. 1, 701–710, 754–762. Ventura, A. C., Mindlin, G. B. & Ponce Dawson, S. 2002 Generic two-variable model of excitability. Phys. Rev. E 65, 1–7 (046231). (doi:10.1103/PhysRevE.65.046231) Wieczorek, S., Krauskopf, B. & Lenstra, D. 2002 Multipulse excitability in a semiconductor laser with optical injection. Phys. Rev. Lett. 88, 1–4 (063901). (doi:10.1103/PhysRevLett.88. 063901)

Wünsche, H. J., Brox, O., Radziunas, M. & Henneberger, F. 2002 Excitability of a semiconductor laser by a two-mode homoclinic bifurcation. Phys. Rev. Lett. 88, 1–4 (023901). (doi:10.1103/ PhysRevLett.88.023901) Yacomotti, A. M., Eguia, M. C., Aliaga, J., Martinez, O. E., Mindlin, G. B. & Lipsich, A. 1999 Interspike time distribution in noise driven excitable systems. Phys. Rev. Lett. 83, 292–295 (153903). (doi:10.1103/PhysRevLett.83.292) Yacomotti, A. M., Monnier, P., Raineri, F., Ben Bakir, B., Seassal, C., Raj, R. & Levenson, J. A. 2006 Fast thermo-optical excitability in a two-dimensional photonic crystal. Phys. Rev. Lett. 97, 1–4 (143904). (doi:10.1103/PhysRevLett.97.143904) Zaikin, A. N. & Zhabotinsky, A. M. 1970 Concentration wave propagation in two-dimensional liquid-phase self-oscillating system. Nature 225, 535–537. (doi:10.1038/225535b0)
