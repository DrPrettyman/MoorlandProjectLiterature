---
key: kuehn2011physd
title: "A mathematical framework for critical transitions: Bifurcations, fast–slow systems and stochastic dynamics"
doi: 10.1016/j.physd.2011.02.012
original_file: "kuehn2011.pdf"
extracted_with: "marker-pdf, version 2.2.1 (--mode fast), 16s"
extracted: 2026-12-14
---
## Physica D

EI R journal homepage: www.elsevier.com/locate/physd

## A mathematical framework for critical transitions: Bifurcations, fast–slow systems and stochastic dynamics

## Christian Kuehn

Center for Applied Mathematics, Cornell University, United States

a r t i c l e

i n f o

Article history:

Received 9 July 2010

Received in revised form

21 February 2011

Accepted 23 February 2011

Available online 1 March 2011

Communicated by T. Sauer

Keywords:

Critical transition

Tipping point

Multiple time scales

Bifurcation delay

Stochastic dynamics

Fokker–Planck equation

## a b s t r a c t

Bifurcations can cause dynamical systems with slowly varying parameters to transition to far-away attractors. The terms ‘‘critical transition’’ or ‘‘tipping point’’ have been used to describe this situation. Critical transitions have been observed in an astonishingly diverse set of applications from ecosystems and climate change to medicine and finance. The main goal of this paper is to give an overview which standard mathematical theories can be applied to critical transitions. We shall focus on early-warning signs that have been suggested to predict critical transitions and point out what mathematical theory can provide in this context. Starting from classical bifurcation theory and incorporating multiple time scale dynamics one can give a detailed analysis of local bifurcations that induce critical transitions. We suggest that the mathematical theory of fast–slow systems provides a natural definition of critical transitions. Since noise often plays a crucial role near critical transitions the next step is to consider stochastic fast–slow systems. The interplay between sample path techniques, partial differential equations and random dynamical systems is highlighted. Each viewpoint provides potential early-warning signs for critical transitions. Since increasing variance has been suggested as an early-warning sign we examine it in the context of normal forms analytically, numerically and geometrically; we also consider autocorrelation numerically. Hence we demonstrate the applicability of early-warning signs for generic models. We end with suggestions for future directions of the theory.

© 2011 Elsevier B.V. All rights reserved.

<span id="page-0-0"></span>

## 1. Introduction

In this paper ‘‘critical transitions’’ or ‘‘tipping points’’ are viewed from the perspective of dynamical systems. Our aim is to point out that various observations, assumptions and ideas developed in diverse scientific disciplines can be expressed naturally using standard mathematical theory. In particular, we hope that this paper can be viewed as a mathematical complement to the excellent review by Scheffer et al. [1]. A non-mathematical working definition of a critical transition is an abrupt change in a dynamical system. To illustrate the concept we list four examples

• In ecosystems rapid changes to desertification or extinctions of species can occur [2,3].  
• Medical conditions can quickly change from regular to irregular behavior; examples are asthma attacks [4] or epileptic seizures [5].  
• Financial markets can transition from a balanced market to a financial crisis [6].  
• Changes in the climate and its constituent subsystems can occur abruptly [7–9].

It is clear that we would like to understand and predict these phenomena. At first glance it might be surprising that all four examples have anything in common as they arise in completely different contexts and situations. Nevertheless, it has become apparent that critical transitions share several attributes [10,1]:

(1) An abrupt qualitative change in the dynamical system occurs. (2) The change occurs rapidly in comparison to the regular dynamics. (3) The system crosses a special threshold near a transition. (4) The new state of the system is far away from its previous state.

Furthermore, significant progress has been made in predicting a critical transition before it occurs. The goal is to infer from previous data when a catastrophic shift in the dynamics is going to occur. Ideally we would like to have a comprehensive list of early-warning signs. A variety of system-specific criteria could be introduced; but we are more interested in generic indicators that are expected to be applicable to large classes of transitions. The following assumption will be of major importance [1].

(5) There is small noise in the system i.e. the data has a major deterministic component with small ‘‘random fluctuations’’. There are several characteristics that have been observed in systems before critical transitions. We shall only list a few of them here:

E-mail address: ck274@cornell.edu.

(6) The system recovers slowly from perturbations (‘‘slowing down’’). (7) The variance of the system increases as the transition is approached. (8) The noisy fluctuations become more asymmetric. (9) The autocorrelation increases before a transition.

Fig. 1 shows time series with critical transitions; the times series have been generated by simulating two generic models discussed in Sections 7–9 for the fast–slow fold and transcritical bifurcations. Many natural questions arise regarding analysis and comparison of these two time series. The observations (1)–(9) are extremely important for this purpose. However, it is desirable to embed these observations into a mathematically precise description of the system dynamics and to identify them in generic models. Relations to bifurcation theory and some indicators have been partially analyzed using statistical techniques such as autoregressive models [1].

The major goal of the current paper is to argue that the observations (1)–(9), that are usually made in applications, should be understood from a mathematical viewpoint by using deterministic and stochastic multiscale dynamical systems. We shall try to provide an overview which mathematical concepts and tools can be used to develop a theory of critical transitions. The natural starting point is bifurcation theory [11,12] and in this respect our approach is closest to recent work by Sieber and Thompson [13,14] that realizes the need for a detailed bifurcationtheoretic analysis of tipping points. Given a dynamical system, such as a differential equation or iterated map, bifurcation theory can be used to classify qualitative transitions under the variation of parameters. It has been successfully applied in fields ranging from physics, engineering and chemistry to modern developments in neuroscience and mathematical biology [15]. Here we shall focus on differential equations to simplify the discussion but remark that discrete time systems can also be studied from this perspective. As a second step we introduce stochasticity into the dynamics. Our approach is closest to the work by Berglund and Gentz [16,17]; they demonstrated the applicability of stochastic multiscale differential equations in a variety of contexts such as climate modeling and neuroscience. Here we point out what their approach implies for critical transitions. We also use numerical simulation of ‘‘normal-form’’-type models and compare our results to theoretic results obtained from Fokker–Planck equations. Our numerical approach can also provide benchmark data for time series analysis methods [18,19].

The structure of the paper is as follows. In Section 2 we explain why the differential equations describing critical transitions should have multiple time scales. The focus will be on two scales described by a fast–slow system. We suggest that fast–slow systems theory provides a natural definition for a critical transition and check that certain bifurcations satisfy this definition. Furthermore we review the basic calculation for ‘‘slowing down’’ and point that slowing down differs for different types of critical transitions. In Section 3 we review the concept of normal hyperbolicity that separates regular fast–slow system dynamics from dynamic bifurcations; the application in the context of critical transitions is indicated. In Section 4 we recall some basic tools and viewpoints in stochastic analysis. Stochastic fast–slow systems are introduced and some recent results are stated. The case of a fast–slow stochastic system away from a critical transition is defined and its properties are investigated; this provides a comparative method to detect transitions and also to estimate system parameters. In Section 5 we review recent progress in stochastic bifurcation theory and show how this theory should apply to and interact with a critical transition involving noise. The concept of stochastic bifurcation is much less developed.

However, we introduce an example that shows that so-called Pbifurcations can be early-warning signs. In Section 6 noise-induced phenomena are discussed that have recently been discovered in many mathematical models. The prediction of critical transitions is more complicated in this context and a numerical example illustrates this point. In Section 7 we consider critical transitions under the simplest mathematical assumptions. We calculate the variance of distributions of trajectories near a stochastic critical transition point using a Fokker–Planck approach. In Section 8 we use numerical simulations to expand on our modeling approach and we discuss the variance as an indicator if only a single sample path is available. Section 9 extends the numerical simulation approach to autocorrelation. Section 10 concludes the paper with a discussion of the current state of the theory and a discussion of topics we omitted. We also sketch some directions for future work.

<span id="page-1-0"></span>

## 2. Fast–slow systems I: critical transitions

We start with the deterministic theory. Our first goal is to make the term ‘‘critical transition’’ mathematically more precise. Consider the parametrized family of ordinary differential equation:

<span id="page-1-1"></span>dx dt  $= x ^ { \prime } = f ( x ; y )$   $x ' = f ( x , y ) ,$   $y ^ { \prime } = 0 .$  (1) (2)

where x ∈ R m are phase space variables and y ∈ R m represent parameters. A general statement that can often be found in the description of critical transitions in applications is that ‘‘a parameter evolves slowly until the tipping point is reached’’. Therefore it is a natural approach to include the parameters into the original differential equation. The parametrized family (1) can be written as

<span id="page-1-3"></span><span id="page-1-2"></span>Using (2) it is easy to incorporate slowly varying parameters by adding a slow evolution to y  $x ' = f ( x , y ) ,$   $y ' = \epsilon g ( x , y ) ,$  - (3) where 0 < ϵ ≪ 1 is a small parameter and g is assumed to be sufficiently smooth. In many cases it suffices to assume that the parameter dynamics is decoupled from phase space dynamics and one assumes g ≡ 1. The ODEs (3) form a fast–slow system where the variables  $x \in \mathbb { R } ^ { m }$  are the fast variables and  $y \in \mathbb { R } ^ { m }$  are the slow variables. The parameter ϵ describes the time scale separation. We point out that the ‘‘inclusion of dynamic slow parameters’’ is entirely standard and well known in the theory of multiple time scale dynamics.

Remark. A new introductory book to fast–slow systems is currently being written [20]. The book is going to include the deterministic theory as well as numerical and stochastic components that are relevant in Sections 4–8. Classical references for deterministic fast–slow systems are [21–23]. In the current paper we restrict ourselves to review the necessary definitions and concepts that can directly be applied to critical transitions.

Eq. (3) can be re-written by changing from the fast time scale t to the slow time scale  $\tau = \epsilon t$ 

<span id="page-1-4"></span> $\epsilon \frac { d x } { d \tau } = \epsilon \dot { x } = f ( x , y ) ,$  (4)

dy = y˙ = g(x, y).

dτ

The first step to analyze a fast–slow system is to consider the singular limit ϵ → 0. In the formulation (3) this yields the

<span id="page-2-0"></span>

Fig. 1. Two time series with critical transitions. The red dashed vertical lines have been added to indicate where a clear visual change in the time series behavior appears; both series have been generated using fast–slow stochastic dynamical systems: (a) fold and (b) transcritical. The time series for the generic models we propose resemble time series from experiments.

parametrized family (2) which is also known as the fast subsystem or layer equations. Considering the singular limit in (4) gives the slow subsystem or reduced system

$$0 = f ( x , y ) ,$$

$$\dot { y } = g ( x , y ) .$$

The associated subsystem flows are naturally called the fast flow and the slow flow. Eq.(5)is a differential-algebraic equation so that the slow flow is constrained to

$$C = \{ ( x , y ) \in \mathbb { R } ^ { m + n } : f ( x , y ) = 0 \} .$$

The set C is called the critical set or the critical manifold if C is manifold. The points in C are equilibria for the fast subsystem (2).  $C$  is normally hyperbolic at  $p \in \mathbb { R } ^ { m + n }$  if the matrix  $( D _ { x } f ) ( p )$  is hyperbolic i.e. all its eigenvalues have non-zero real parts. If all eigenvalues have negative/positive real parts then C is attracting/repelling at p; if C is normally hyperbolic and neither attracting nor repelling we say it is of saddle type. For a normally hyperbolic critical manifold the implicit function theorem gives

$$C = \{ ( x , y ) \in \mathbb { R } ^ { m + n } : h _ { 0 } ( y ) = x \}$$

where  $h _ { 0 } : \mathbb { R } ^ { n } \to \mathbb { R } ^ { m }$  satisfies  $f ( h _ { 0 } ( y ) , y ) = 0 .$  Then the slow flow

can be written as

$$\dot { y } = g ( h _ 0 ( y ) , y ) .$$

Fenichel’s Theorem [24–26] provides a complete description of the dynamics for normally hyperbolic invariant manifolds.

Theorem 2.1 (Fenichel’s Theorem). Suppose S = S0 is a compact normally hyperbolic submanifold (possibly with boundary) of the critical manifold C. Then for ϵ > 0 sufficiently small there exists a locally invariant manifold Sϵ diffeomorphic to S0. Sϵ has a Hausdorff distance of O(ϵ)from S0 and the flow on Sϵ converges to the slow flow as ϵ → 0.

Sϵ is called a slow manifold. Different slow manifolds Sϵ lie at a distance O(e −K/ϵ ) from each other and so we will often simply refer to ‘‘the’’ slow manifold as the choice of representative is irrelevant for many asymptotic results. A normally hyperbolic critical manifold C0 has associated local stable and unstable manifolds

## Ws (C0) =  Ws (p), and Wu (C0) =  Wu (p),

p∈C0 p∈C0 where Ws (p) and Wu (p) are the local stable and unstable manifolds of p as a hyperbolic equilibrium of the fast subsystem. These manifolds also persist for ϵ > 0 sufficiently small. In addition to Fenichel’s Theorem there are coordinate changes that simplify a fast–slow system considerably near a critical manifold [24,27] if the slow flow has no bounded invariant sets.

<span id="page-2-4"></span>Theorem 2.2 (Fenichel Normal Form). Suppose S0 is a compact normally hyperbolic submanifold of C with mu unstable and ms stable fast directions and that the slow flow is rectifiable on S0. Then there exists a smooth invertible coordinate change (x, y) → (a, b, v) ∈ (5) R mu × R ms × R n so that a fast–slow system (3) can be written as:

<span id="page-2-1"></span>
$$a ^ \prime = A ( a , b , v , \epsilon ) a ,
b ' = \Gamma ( a , b , v , \epsilon ) b ,
v ^ { \prime } = \epsilon ( e _ { 1 } + H ( a , b , v , \epsilon ) a b ) ,$$

(6)

where Λ, Γ are matrix-valued functions. Λ has mu positive and Γ has  $m _ u$  negative eigenvalues,  $e _ 1 = ( 1 , 0 , \dots , 0 ) ^ T \in \mathbb { R } ^ n$  is a unit vector and H is bilinear in a, b.

The manifold S0 perturbs to a slow manifold Sϵ by Fenichel’s Theorem. Then this slow manifold is ‘‘straightened’’ together with its stable and unstable manifolds that become coordinate planes [21]. Therefore we can basically assume that the fast subsystem near a normally hyperbolic critical manifold is linear with eigendirections aligning with the coordinates. This will provide the basis for our discussion of dynamical behavior far away from critical transition points. The next classical example illustrates the definitions and shows how normal hyperbolicity can fail.

<span id="page-2-3"></span>Example 2.3. Consider a planar fast–slow system modeling a fold bifurcation with slow parameter drift [28]:

$$\epsilon \dot { x } = - y - x ^ 2 ,
\dot { y } = 1 .$$

<span id="page-2-2"></span>(7)

The critical manifold  $C = \{ ( x , y ) \in \mathbb { R } ^ { 2 } : y = - x ^ { 2 } \}$  is normally hyperbolic away from the fold bifurcation point (x, y) = (0, 0) of the fast subsystem; the point (0, 0) ∈ C is also referred to as a fold point. Observe that the set C a := C ∩ {x > 0} are attracting equilibrium points for the fast subsystem while points on C r := C ∩ {x < 0} are repelling; see Fig. 2. To derive an expression for the slow flow one can differentiate y = −x 2 implicitly with respect to  $\tau$  giving  $\dot { y } = - 2 x \dot { x }$  which yields

$$\dot { x } = - \frac { 1 } { 2 } .$$

## 2x

Note that the slow flow is not well defined at x = 0. However, by rescaling of time τ → 2xτ , which reverses the direction of trajectories on C r , the slow flow can be desingularized. The flow of  $( 7 )$  for  $\epsilon = 0$  can be described by combining trajectories of the fast and slow subsystems; see Fig. 2(a). A solution starting in Ws (C a ) approaches it rapidly, then it follows the slow flow on C and finally ‘‘jumps’’ at the fold bifurcation point toward x = −∞.

<span id="page-3-0"></span>

Fig. 2. Illustration for (7). (a) Singular limit ϵ = 0 with a candidate trajectory γ0 consisting of two fast and one slow segment is shown. (b) Trajectory γϵ for (7) with ϵ = 0.02 and initial condition (x(0), y(0)) = (1.2, −0.6).

Recall that assumption (1) in Section 1 requires a critical transition to occur at a point when there is a sudden change from slow dynamics to a fast repelling segment. To make this idea more precise we recall one more definition from fast–slow systems. In the singular limit  $\epsilon = 0$  trajectories can be considered as concatenations of trajectory segments of the fast and slow subsystems. A candidate [29,30] is defined as a homeomorphic image  $\gamma _ { 0 } ( t )$  of a real interval  $( a , b )$  with  $a < b$  where

• the interval is partitioned as  $a = t _ 0 < t _ 1 < \cdots < t _ m = b$ ,  
• the image of each subinterval γ0(tj−1, tj)is a trajectory of either the fast or the slow subsystem,  
• and the image γ0(a, b) has an orientation that is consistent with the orientations on each subinterval γ0(tj−1, tj) induced by the fast and slow flows.

Note that we can also view a candidate as a trajectory of a hybrid system. If consecutive images γ0(tj−1, tj) and γ0(tj, tj+1) are trajectories for different subsystems, i.e. there is a transition at tj from fast to slow or from slow to fast, then we say that γ0(tj) is a transition point. Using candidates and transition points we can easily give a rigorous definition of critical transitions.

<span id="page-3-1"></span>Definition 2.4. Let  $p = ( x _ { p } , y _ { p } ) \in C$  be a point where the critical manifold C is not normally hyperbolic. We say that p is a critical transition if there is a candidate γ0 so that (C1) γ0(tj−1, tj) is a normally hyperbolic attracting submanifold of

(C2)  $p = \gamma _ { 0 } ( t _ { j } )$  is a transition point,

(C3) and γ0(tj−1, tj) is oriented from γ0(tj−1) to γ0(tj).

From a fast–slow systems perspective a critical transition occurs at a bifurcation point y = yp of the fast subsystem that induces switching from a stable slow motion to a fast motion. Definition 2.4 can easily be generalized to more complicated invariant sets of the fast subsystem. For example, if p is a point that lies on a family of fast subsystem periodic orbits we can again define a slow flow by averaging over the periodic orbit [31,32]. Then the same definition applies. The next steps are straightforward checks whether several classical bifurcations are critical transitions. From now on we shall restrict ourselves to the case n = 1 reflecting slow variation of one parameter; without loss of generality we can assume that the bifurcation point of the fast subsystem is located at  $( x , y ) = ( 0 , \, 0 )$  and we assume that  $g \equiv 1$  near the origin to simplify the exposition (in principle we will only need that g(x, y) ≥ K > 0 near the origin for some constant K independent of (x, y)).

Proposition 2.5. Suppose m = 1 so that (1) is 1-dimensional and that there is a generic fold (or saddle–node) bifurcation at y = 0. Then the fold bifurcation is also a critical transition.

Proof. Near a generic fold bifurcation the flow is topologically conjugate to the normal form [11] of a fold bifurcation

$$x ' = - y - x ^ 2 ,$$

$$y ' = \epsilon .$$

The critical manifold is  $C = \{ y = - x ^ 2 \}$  and  $C ^ a : = C \cap \{ x > 0 \}$  is

normally hyperbolic and attracting. Then the candidate

$$\gamma _ 0 = C ^ a \cup \{ [ 0 , - \infty ) , \times \{ 0 \} \}$$

shows that the fold bifurcation is a critical transition. 

The main idea for the fold bifurcation and all the other bifurcations discussed below is illustrated in Fig. 3.

Proposition 2.6. Suppose m = 2 so that (1) is a planar system. Suppose there is a generic Hopf bifurcation of the fast subsystem at  $y = 0$  with first Lyapunov coefficient  $l _ 1 \neq 0$ . The Hopf bifurcation is a critical transition if it is subcritical (l1 > 0). If it is supercritical (l1 < 0) then the transition is not critical.

Proof. By genericity of the Hopf bifurcation we can consider the normal form

x ′ 1 = yx1 − x2 + l1x1(x 2 1 + x 2 2 ),

x ′ 2 = x1 + yx2 + l1x2(x 2 1 + x 2 2 ),

<span id="page-3-2"></span> $y ^ { \prime } = \epsilon .$  (8)

The equilibrium point  $x ^ * = 0$  of the fast subsystem is stable for y < 0 and loses stability at y = 0 as a pair of complex conjugate eigenvalues of (Dx f)(0, y) passes through the imaginary axis at  $y = 0 .$  Suppose first that  $l _ 1 > 0$  and consider the candidate

$$\gamma _ 0 = \{ x = 0 , y < 0 \} \cup \delta$$

where S is a spiral trajectory lying in fast subsystem unstable manifold of  $( x _ { 1 } , x _ { 2 } ) = ( 0 , \, 0 )$  at  $y = 0$  ; this concludes the first part of the proof. If l1 < 0 then the fast subsystem Hopf bifurcation is supercritical so that there are stable periodic orbits of amplitude  $\sqrt { y }$  for  $y > 0 .$  Suppose there exists a candidate  $\gamma _ { 0 }$  through  $( x , y ) =$  (0, 0) that satisfies (C1)-(C3) with  $\gamma _ { 0 } ( t _ { j } ) ~ = ~ ( 0 , ~ 0 ) .$  Note that by (C1) we must have that  $\gamma _ 0 ( t _ { j - 1 } , t _ j )$  is contained in  $\{ y < 0 , x _ 1 =$   $0 = x _ 2 \}$ . By (C2) we note that  $\gamma _ 0 ( t _ j , t _ { j + 1 } )$  cannot be contained in the bifurcating family of periodic orbits or in  $\{ y > 0 , x _ { 1 } = 0 = x _ { 2 } \} .$  Since  $( 0 , 0 ) = ( x _ 1 , x _ 2 )$  is asymptotically stable as an equilibrium point for the fast subsystem we can conclude that (C2) can never be satisfied for any candidate. 

-0.5

<span id="page-4-0"></span>(a) Fold bifurcation. (b) Hopf bifurcation.

-0.5 0.5 (c) Pitchfork bifurcation.

(d) Transcritical bifurcation.

Fig. 3. Fast subsystem bifurcation diagrams for four bifurcations that are critical transitions. Solid curves indicate stability, dashed curves instability. For the Hopf bifurcation in (b) only the projection onto (x\_1, y) is shown. Double arrows indicate the flow of the fast subsystem.

The fold and Hopf bifurcations are the only generic bifurcations occurring in one-parameter families of equilibrium points of flows [12]. Under additional assumptions on the structure of the equations (e.g. assuming symmetries) one also often considers the following two one-parameter bifurcations:

$$x ' = y x + \alpha x ^ 2 \quad \text { p i t c h f o r k b i f u r c a t i o n } ,$$

 $x ' = y x - x ^ 2 \quad$  transcritical bifurcation.

The analysis of the pitchfork bifurcation is completely analogous to the Hopf bifurcation case. Indeed, recall that the Hopf normal form (8) can be transformed into polar coordinates (r, \theta) \in (R^+ , S^{1 )

$$\theta ' = 1 .$$

$$r ^ { \prime } = y r + l _ { 1 } r ^ { 3 } ,$$

Proposition 2.7. The pitchfork bifurcation is a critical transition when it is subcritical (\alpha > 0) and it is not a critical transition if it  $\mathrm { i s \ s u p e r c r i t i c a l \ ( \alpha \ < \ 0 ) . }$ 

The transcritical bifurcation case is slightly more interesting.

Proposition 2.8. The transcritical bifurcation is a critical transition.

Proof. We can again work with the normal form. Consider the candidate

$$\gamma _ { 0 } = \{ x = 0 , y < 0 \} \cup \{ x < 0 , y = 0 \}$$

which shows that we have a critical transition. □

Note carefully that there is a candidate trajectory for the transcritical case that has (0, 0) as a transition point but that does not satisfy (C1). In particular, not all fast segments escape at a critical transition. Furthermore, the assumption that g 0 near the origin does suffice to make the transcritical bifurcation a critical transition. The fast–slow structure naturally suggests additional quantitative measures for critical transitions; see e.g. Definitions 2.9 and 3.1 below. Furthermore our definition can easily be extended to any possible bifurcation scenario in a fast–slow system including higher codimension bifurcations and

global bifurcations e.g. the lists of bifurcations in [13] can be

subsumed into a fast–slow systems framework.

Critical slowing down is an indicator of how far we are away from a critical transition point [33]. Recall that if we have a stable solution point X = X (t) for (1) and want to consider the evolution of perturbations  $X + u$  for  $\| u \|$  sufficiently small then  $u ^ { \prime } = f ( X + u ) - f ( X ) \approx ( D _ { \mathcal { X } } ) ( X ) u$  (9)

<span id="page-4-2"></span>which is the usual variational equation [12]. It can be used to describe how quickly a perturbation of an asymptotically stable equilibrium point will decay to zero.

<span id="page-4-1"></span>Definition 2.9. For (x, y) in the attracting sheet C^a of the critical manifold, perturbations z = (x + u, y) decay to (x, y) at an exponential rate  $\exp ( \lambda _ u )$ . Note that  $\lambda _ u < 0$  is negative; it is called the Lyapunov exponent of z. The largest Lyapunov exponent has smallest magnitude and is called the leading Lyapunov exponent. If the leading Lyapunov exponent of  $( x , y ) \in C ^ a$  is  $O ( y ^ \alpha )$  then we suggest to call a\$ the recovery exponent.

The exponent \alpha provides a measure how quickly perturbations in the fast direction will decay near a bifurcation depending on the distance in parameter space to the critical transition. A larger \alpha indicates slower decay. The recovery exponent can easily be calculated for the four bifurcations discussed above.

<span id="page-4-3"></span>Proposition 2.10. The recovery exponent \alpha is given by

a 2 fold bifurcation, Hopf, pitchfork and transcritical bifurcation.

Proof. Center manifold theory [34] implies that it suffices to consider the vector field on the center manifold to compute the leading Lyapunov exponent for an asymptotically stable equilibrium point near a bifurcation. For the fold bifurcation we find that (9) is given by

$$u ' = \frac { \partial } { \partial X } ( - Y - X ^ 2 ) \Big | _ { x = 0 } u = - 2 \sqrt { - Y } u .$$

Therefore  $H = - 2 \sqrt { - Y } = O ( Y ^ { 1 / 2 } )$ . For the pitchfork bifurcation one gets

u ′ = ∂X ∂ (YX + X 3 )    u = Yu.

The calculations for Hopf and transcritical bifurcations are equally easy. 

Although Proposition 2.10 is almost entirely obvious from a mathematical perspective it is often ignored in applications. In particular, we point out that different bifurcations can also lead to different quantitative slowing down effects. This idea is detailed for all bifurcations up to codimension two in [35].

<span id="page-5-0"></span>

## 3. Fast–slow systems II: dynamic bifurcation

In the previous section we have seen that fast–slow systems provide a structural view on critical transitions. The slow change of the parameter drives the system toward a fast subsystem bifurcation at which a rapid transition occurs. We suggest to quantify the fast–slow critical transitions further.

<span id="page-5-1"></span>Definition 3.1. Let γ 0 c denote the first fast segment of a candidate trajectory starting at a critical transition point p. Let ωc (p) denote the  $\omega$ -limit set of  $\gamma _ 0 ^ c$  under the fast flow. Define

$$l ^ 1 ( p ) : = \operatorname { i n f } \{ d ( p , \omega _ c ( p ) ) \} ,$$

$$F ( p ) : = \operatorname { s u p } \{ d ( p , \omega _ c ( p ) ) \} .$$

## γ 0 c

Basically l i (p) is the distance to the closest fast subsystem attractor we can jump to by starting at a critical transition while l s (p) measures the distance to the most distant attractor. In Example 2.3 we have l i (0, 0) = ∞ = l s (0, 0); the same holds for normal forms of subcritical Hopf and pitchfork bifurcations. However, it is interesting to note that for the transcritical bifurcation we have  $l ^ { l } = 0$  and  $l ^ { s } = \infty$  . We can use  $l , s ( p )$  to quantify what we described in Section 1 as ‘‘jumping to a far-away attractor’’.

The theory of fast–slow systems provides a description of the flow near a fold critical transition for the full system with 0 < ϵ ≪ 1. We briefly review this result here; see also [36,37] for further details. Consider the planar fast–slow system given by

$$x ^ { \prime } = - y - x ^ { 2 } ,$$

$$y ' = - \epsilon .$$

Decompose the critical manifold as  $C = C ^ { a } \cup \{ ( 0 , 0 ) \} \cup C ^ { r }$  where  $C ^ { a } = C \cap \{ x > 0 \} \quad \operatorname { a n d } \quad C ^ { r } = C \cap \{ x < 0 \} .$ 

For  $\rho > 0$  sufficiently small and a suitable interval  $J \subset \mathbb { R }$ , define a section  $\Delta ^ { \mathrm { i n } } = \{ ( x , - \rho ^ { 2 } ) \ : \ x \in J \}$  transverse to  $C ^ { a }$  and define a section ∆out = {(−ρ, y) : y ∈ R} transverse to the fast subsystems. The next result describes the resulting flow map between the two sections [37].

<span id="page-5-2"></span>Theorem 3.2. Near a generic fold bifurcation of the fast subsystem the extension of Ca ϵ under the flow passes through ∆out at a point (−ρ, O(ϵ2/3 )). Furthermore, the transition map from ∆in to ∆out is a contraction with contraction rate O(e −K/ϵ ).

One way to think of Theorem 3.2 is that the trajectory of the full system does not jump at the exact fold bifurcation point but is shifted or delayed in the slow direction by O(ϵ2/3 ); see Fig. 2(b). For Hopf, pitchfork and transcritical bifurcations we also observe bifurcation delay. We shall briefly review the results

<span id="page-5-3"></span>0.2

<span id="page-5-4"></span>-0.2 0.2 0.4 0.6

Fig. 4. Simulation of (8) with the appended equation  $y ' = \epsilon ; l _ 1 = 1 , \epsilon = 0 . 0 1$  and the initial point is  $( x _ 1 ( 0 ) , x _ 2 ( 0 ) , y ( 0 ) ) = ( 0 . 3 , 0 . 3 , - 0 . 5 )$ . The trajectory  $\gamma$  approaches C, enters a neighborhood  $U = \{ | x _ 1 | < \epsilon \}$  (dotted lines) at ya, follows the attracting part of the critical manifold exponentially closely, experiences a delay near a subcritical Hopf bifurcation of the fast subsystem and then leaves U at yr .

for the delayed Hopf bifurcation in the simplest case; for details see [38–40]. Consider a fast–slow system

 $x ' = f ( x , y ) ,$   $y ' = \epsilon ,$  (10)

with (x, y) ∈ R 2+1 . Suppose the fast subsystem has a generic Hopf critical transition at y = 0. Suppose for simplicity that

$$C = \{ x _ 1 = 0 = x _ 2 \} = C ^ a \cup \{ ( 0 , 0 , 0 ) \} \cup C ^ r$$

where C a is attracting for y < 0 and repelling for y > 0. Denote the complex conjugate pair of eigenvalues of (Dx f)(0, 0, y) by λ1,2(y). Consider a trajectory of the full system that enters an O(ϵ)- neighborhood of  $S ^ { a }$  at  $y _ { a }$  and leaves an  $O ( \epsilon )$ -neighborhood at  $y _ { r } ;$  see Fig. 4. The complex phase is defined as

$$U ( \tau ) = \int _ 0 ^ T \lambda _ 1 ( s ) d s$$

and the way-in/way-out map  $\Pi$  that maps a time  $\tau < 0$  to a time

<span id="page-5-5"></span>Π(τ ) > 0 is

 $\operatorname { R e } [ U ( \tau ) ] = \operatorname { R e } [ \Psi ( \Pi ( \tau ) ) ] .$  - (11)

In principle, a few additional technical assumptions are needed on the smoothness of f and the structure of the complex time level sets  $\{ \tau \in \mathbb { C } : \text { R e } [ \Psi ( \Pi ( \tau ) ) ] = k \} \subset \mathbb { C }$ . Unfortunately these are lengthy to state in full generality (see [38]) but the following theorem provides the basic idea for most cases of practical interest.

<span id="page-5-6"></span>Theorem 3.3. For 0 < ϵ ≪ 1 a solution γ (τ ) = γ (ϵt) of (10) approaching Ca near ya at time τ0 will be delayed and track the unstable branch Cr . The map (11) can be used to approximate the delay time Π(τ0) and hence to approximate yr ≈ Π(τ0) + ya.

Further details about bifurcation delay and intricate special assumptions of Theorem 3.3 can be found in [38,41]. Pitchfork and transcritical transitions are treated in [42]. The delay effect shifts the critical transition in a slowly varying parameter space from  $y = 0$  to  $y \approx y _ { r } > 0$ . For  $y < 0$  we can predict that a critical transition is going to occur by critical slowing down; alternatively, for y > 0 we could also observe perturbations growing exponentially. In particular, if we know ϵ, ya and the type of the critical transition then we can use the theory of bifurcation delay (or dynamic bifurcation) to predict yr accurately. Let us point out that it is a key new observation that the delay effect has to be incorporated in the prediction of critical transitions and that it can potentially be useful to find early-warning signs.

<span id="page-6-0"></span>

## 4. Stochastic dynamical systems

The next step is to incorporate stochastic effects to capture the role of noise in critical transitions. We start by reviewing several different viewpoints in the theory of stochastic dynamical systems. Currently the theory is less complete and structured than deterministic ODE theory. Therefore our presentation is necessarily less complete in comparison to deterministic fast–slow theory and just highlights some important ideas and methods.

Fix a probability space (Ω, F , P) and consider a general Itô stochastic differential equation (SDE)

$$\mathrm { d } z _ { t } = A ( z _ { t } , \, t ) \mathrm { d } t + B ( z _ { t } , \, t ) \mathrm { d } W _ { t }$$

where  $z \in \mathbb { R } ^ N , A : : \mathbb { R } ^ N \times \mathbb { R } \rightarrow \mathbb { R } ^ N , B$  is an  $l \times N$ -matrix and  $W _ { t } = ( W _ { 1 , t } , \dots , W _ { N , t } ) ^ { T }$  is standard Brownian motion with components defined on (Ω, F , P); we always assume that the initial conditions are deterministic and that A and B are sufficiently smooth maps so that existence and uniqueness results for SDEs hold [43]. Alternatively we could also consider a Stratonovich SDE

$$\mathrm { d } z _ { t } = \widetilde { A } ( z _ { t } , t ) \mathrm { d } t + \widetilde { B } ( z _ { t } , t ) \circ \mathrm { d } W _ { t }$$

which can, of course, be converted to an Itô SDE and vice versa [44]. Nevertheless, it is an important modeling question what formulation one chooses [45]. There are several complementary viewpoints to analyze (12)–(13) that are all envisioned to be helpful in the understanding of critical transitions.

• Sample paths: The map ω → zt(ω) describes a sample path for a given randomness/noise ω ∈ Ω. Analyzing sample paths most closely resembles the study of ODEs as one still deals with trajectories.  
• Transition probability: Denote the probability density of zt starting at z0 at time  $t _ 0$  by  $p ( z , t ) = p ( z , t | z _ 0 , t _ 0 )$  associated to (12). Then p satisfies the forward Kolmogorov or Fokker–Planck equation [46]

$$\frac { \partial } { \partial t } p ( x , t ) = - \sum _ { j = 1 } ^ M \frac { \partial } { \partial z _ j } ( t _ j ( x , t ) p ( t , t ) )$$

## + 2 1 jk=1 −N ∂zj∂zk ∂ 2 (bjk(z, t)p(z, t))

where  $b _ { j k }$  are elements of the diffusion matrix  $B B ^ T$ . We shall not use the associated backward Kolmogorov equation here that is defined via the adjoint of the right-hand side of (14) in the variables (z0, t0). Via the forward and backward Kolmogorov equations we can use the theory of parabolic partial differential equations to understand the SDE (12).  
• Random Dynamical System: Under suitable conditions any SDE generates a random dynamical system given by a skew-product flow

$$( \omega , z ) \mapsto ( \theta ( t ) \omega , \varphi ( t , \omega ) z ) = : \Theta ( t ) ( \omega , z )$$

where the noise level  $( \sigma _ { f } ^ { 2 } + \sigma _ { g } ^ { 2 } ) ^ { 1 / 2 } = \sigma = \sigma ( \epsilon )$  is usually assumed to depend on ϵ; the scaling of the fast equation σf / √ ϵ has been chosen due to the scaling law for Brownian motion (recall:  $W _ { \lambda \tau } = \lambda ^ { 1 / 2 } W _ \tau$  in distribution for  $\lambda \geq 0$ , [53]). To understand critical transitions we would like to distinguish the region of y-values close to the transition from those far away. Let us first analyze the situation away from a critical transition where the deterministic critical manifold C is normally hyperbolic and attracting. The deterministic slow manifold is given by

$$C _ \epsilon = \{ ( x , y ) \in \mathbb { R } ^ 2 : x = h _ \epsilon ( y ) \}$$

<span id="page-6-1"></span>(12) where  $h _ \epsilon ( y ) = h _ 0 ( y ) + O ( \epsilon )$  by Fenichel’s Theorem.

on Ω × R N ; for details of this construction see [47,48]. The key point of (15) is that it provides a convenient framework to analyze invariant measures. Let B denote the Borel σ-algebra on  $\mathbb { R } ^ N$ . Then a measure  $\mu$  on  $\Omega \times \mathbb { R } ^ N$  is an invariant measure on  $( \Omega \times X , \mathcal { F } \times \mathfrak { B } )$  if  $\Theta \mu = \mu$  and  $\pi _ \Omega \mu = \mathbb { P }$  where  $\pi _ \Omega$  is the projection onto Ω.

Detailed introductions to some aspects of stochastic dynamics can be found in [49–51]. As a first step we use the sample path approach [32,52] and point out what it provides in the context of critical transitions. Let z = (x, y) ∈ R 2 and consider the fast–slow SDE dxτ = ϵ 1 f(xτ , yτ )dτ + √ σf ϵ dWτ , dyτ = g(xτ , yτ )dτ + σgdWτ , - - - (16)

Remark. Here we follow Berglund and Gentz [32] but point out that alternative approaches for fast–slow SDEs are considered in [54] using random dynamical systems and in [55] using moment estimates and asymptotics.

<span id="page-6-2"></span>The first goal is an estimate on the concentration of solutions (13) to (16) near the deterministic slow manifold. To identify a neighborhood containing most sample paths we define the process  $\xi _ \tau : = x _ \tau - h _ \epsilon ( y _ \tau ) .$ 

<span id="page-6-7"></span><span id="page-6-6"></span>(17)

Observe that  $\xi _ \tau$  measures the deviation of the fast components from the deterministic slow manifold. Applying Itô’s formula to (17) gives:

$$d \xi _ \tau = d x _ \tau - ( D _ y h _ \epsilon ) ( y _ \tau ) d y + O ( \sigma _ g ^ 2 ) d \tau$$

 $= \frac { 1 } { c } [ f ( h _ e ( y _ \tau ) + \xi _ \tau , y _ \tau ) - \epsilon ( D _ y h _ e ) ( y _ \tau ) g ( h _ \epsilon ( y _ \tau ) + \xi _ \tau , y _ \tau )$  + O(ϵσ 2 g )]dτ + [ √ σf ϵ − σg (Dyhϵ )(yτ ) ] dWτ . (18)

<span id="page-6-3"></span>Considering the linear approximation of (18) in ξτ , neglecting the higher-order Itô term  $O ( \epsilon \sigma _ { g } ^ 2 )$  and replacing  $y _ { \tau }$  by its deterministic version y det τ gives

(14) d dξ τ = det 0 ϵ 1 Aϵ (y (h( det τ det )ξ 0 ) τ dτ + det )d [ √ σf ϵ − σg (Dyhϵ )(y det τ ) ] dWτ , (19)

where  $A _ \epsilon$  is defined as  $A _ \epsilon ( y ) = ( D _ { \mathcal { M } } ) ( h _ \epsilon ( y ) , y ) - \epsilon ( D _ y h _ \epsilon ) ( y ) ( D _ x g ) ( h _ \epsilon ( y ) , y ) .$  Then define  $X _ \tau : = \sigma _ f ^ { - 2 } \text { V a r } ( \xi _ \tau ^ 0 )$  which satisfies a fast-slow ODE [32] given by ϵX˙ = 2Aϵ (y)X + 1,  $\dot { y } = g \left ( h _ { \epsilon } \left ( y \right ) , y \right ) .$  (20)

<span id="page-6-4"></span>(15) The slow manifold of (20) is

<span id="page-6-8"></span> $C _ c ^ 8 = \left \{ ( X , y ) \in \mathbb { R } ^ 2 : x = H _ c ( y ) = - \frac { 1 } { 2 A _ c ( y ) } + O ( \epsilon ) \right \} .$  The neighborhood of Cϵ is then defined as

N(r; Cϵ ) :=  (x, y) ∈ R 2 : (x − hϵ (y))2 Hϵ (y) < r 2  . (21)

Essentially this provides a strip around Cϵ with width depending on the variance and the linearization of the SDE; see Fig. 5 for an illustration. A detailed statement and proof of the next theorem can be found in [32].

<span id="page-6-9"></span><span id="page-6-5"></span>Theorem 4.1. Sample paths starting on Cϵ stay in N(r; Cϵ ) with high probability for times approximately given by O(ϵe r /(2σ f ) ).

Theorem 4.1 is reminiscent of the classical Kramer’s time to escape from a potential well [56]. From the methodology we have just reviewed, we can obtain several important conclusions for critical transitions:

• Normal hyperbolicity provides the separation criterion for sample paths into two major regimes. To develop an earlywarning sign we expect to pass through a normally hyperbolic metastable regime before entering a region near the critical transition.  
• Sample paths are likely to stay inside a neighborhood that scales with the variance. Hence if there is a critical transition due to the loss of normal hyperbolicity of a slow manifold we expect the variance to increase as we approach the transition; see also [35].  
• Regarding the previous point, it is easily seen from the techniques in [32] that this variance increase can be established rigorously for normal forms of bifurcations under suitable boundedness assumptions on the noise. In particular, there is no need to refer to heuristic arguments or autoregressive models as one can directly prove this result pathwise.  
• The noise in the slow variable is of higher-order in the drift term of (18). In the diffusion term we have noise contributions  $\sigma _ { f } / \sqrt { \epsilon }$  and  $\sigma _ { g }$  so that if  $\sigma _ { f }$  and  $\sigma _ { g }$  have the same asymptotic dependence on ϵ we can again neglect the slow variable noise; hence we shall only consider the case  $\sigma _ g = 0$  from now on.

Motivated by the previous discussion and Fenichel’s Normal

Form Theorem 2.2 we are going to model paths away from a critical transition by the system

## dxτ = α ϵ (−x)dτ + √ σ ϵ dWτ ,

## dyτ = 1dτ ,

which decouples with  $y _ { \tau } = y _ { 0 } + \tau$  and where  $0 < \alpha = O ( 1 ) .$  The fast equation of (22) is just the classical Ornstein–Uhlenbeck (OU)

process [44]. The solution starting at  $\tau = 0$  is

$$x _ \tau = x _ 0 e ^ { - \alpha \tau / \epsilon } + \frac { \sigma } { \sqrt { \epsilon } } \int _ 0 ^ T e ^ { - \alpha ( \tau - \rho ) \ell } d W _ \rho . \quad ( 2 3 )$$

Since our initial condition is always assumed to be deterministic we get that xτ is a Gaussian process with mean and variance given by

$$\mathbb { E } [ x _ \tau ] = x _ 0 e ^ { - \alpha \tau / \epsilon } ,$$

Var(xτ ) =  x0 − 2α σ 2  e −2ατ /ϵ + 2α σ 2 .

The correlation is easily computed as

E[xτ xs] =  − 2α σ 2  e −α(τ+s)/ϵ + 2α σ 2 e −α|τ−s|/ϵ .

Observe that on a slow time scale τ of order O(1) the terms involving  $\mathrm { e } ^ { - K \tau / \epsilon }$  are extremely small. In the limit  $\tau \to \infty$  we have the stationary variance given by

## lim Var(xτ ) = σ

It is crucial to note that the variance is constant in the limit τ → ∞ but is already approximately constant up to exponentially small terms after a slow time τ = O(1). Therefore we expect that systems far away from critical transitions are characterized by a variance without a significant trend. The expectation and autocorrelation vanish in the limit τ → ∞ and also all other moments are constants.

<span id="page-7-0"></span>0.04

Furthermore our normal-form approach also suggests a way how to estimate the parameters from a single sample path. First

N

-0.0

Fig. 5. Simulation of (22) with  $\epsilon = 0 . 0 2$ ,  $\sigma = 0 . 1$  and  $\alpha = 1 .$  A sample path is shown (black) that stays inside the neighborhood N(r; Cϵ ) = N with boundaries indicated by ∂N (dashed blue). We also plot a neighborhood defined by the variance σ 2 (dashed red) and the slow/critical manifold Cϵ (gray). (For interpretation of the references to colour in this figure legend, the reader is referred to the web version of this article.)

we detrend the fast variable data in a sufficiently long normally hyperbolic phase. Using the model (22) for the fast dynamics gives

$$d x _ \tau = - \tilde { \alpha } x \, d \tau + \tilde { \sigma } \, d W _ \tau$$

<span id="page-7-3"></span><span id="page-7-2"></span>(25)

where  $\tilde { \alpha } = \alpha / \epsilon$  and  $\tilde { \sigma } = \sigma / \sqrt { \epsilon }$ . Well-known statistical techniques for parameter estimation [57] can then be applied to (25) to find  $\tilde { \alpha }$  and  $\tilde { \sigma }$  from the detrended data; for example, by using a maximum likelihood estimator or many other possible estimators [58]. This provides the correct order of magnitude for ϵ from α˜ since α = O(1) by assumption. Then we can conclude the order of σ from σ˜. This shows that the initial data far away from (22) a critical transition can have crucial value for its prediction. Note however, that we have assumed that detrending transforms the system into Fenichel normal form. The following example shows the problems that can result in this context.

<span id="page-7-4"></span><span id="page-7-1"></span>Example 4.2. We have assumed that the fast–slow SDE (22) is already in Fenichel normal form. In general, we only have the equation for the deterministic critical manifold C = {(x, y) ∈ R 2 :  $f ( x , y ) = 0 \} .$  We can describe  $C$  as a graph  $h : \mathbb { R } \to \mathbb { R }$  so that  $C = \{ ( x , y ) \in \mathbb { R } ^ 2 : x = h ( y ) \}$ 

where  $f ( h ( y ) , y ) = 0$ . Then the coordinate change  $X = x - h ( y )$  gives that in the new coordinates  $C = \{ X = 0 \}$ . Let us consider the following example

 $d x _ t = ( y - x ) d t + \sigma d W _ t ,$   $d y _ t = \epsilon g ( x , y ) d t .$  - (26) We set  $( X _ t , Y _ t ) = ( x _ t - y _ t , y _ t )$  which transforms (26) to  $d X _ t = - x - \epsilon g ( X + Y , Y ) d t + \sigma \, d W _ t ,$   $d Y _ t = \epsilon g ( X + Y , Y ) d t .$  Then the variance of  $x _ t$  and  $X _ t$  are equal since  $\text { V a r } ( X _ t ) = \text { V a r } ( x _ t - y _ t ) = \text { V a r } ( x _ t ) + \text { V a r } ( y _ t ) - 2 \text { C o v } ( x _ t , y _ t )$  = Var(xt)

since yt was assumed to be deterministic. In general, this cannot (24) be assumed so that stochastic slow variables definitely will change the result; see also Eq. (18).

Hence we have identified the problem of coordinate transformation effects on critical transition indicators as a topic for future study. We are not going to consider this problem here but point out it arises immediately as a key problem once a mathematical framework for critical transitions is considered. Even without the parameter estimation problem in a normally hyperbolic regime away from the transition we must consider this problem; indeed, we might want to assume for theoretical analysis that systems are in normal form near the critical transition point.

<span id="page-8-0"></span>

## 5. Stochastic indicators

A natural question for finding indicators of critical transitions for SDEs is to ask what happens to the deterministic fold, Hopf, transcritical and pitchfork bifurcations under the influence of noise. This question already raises a few unanswered mathematical problems of stochastic bifurcation theory [47,59]. We briefly review two viewpoints about what a "stochastic bifurcation" should be. Suppose we are given a family of random dynamical systems (RDS) [\Theta\_{y] for a parameter y\in R associated to the SDE (12) or (13). Assume that (µ\_3} is a family of invariant measures for the RDS which can be viewed as analogues for invariant sets in the deterministic case; for example, if the family of RDS has an equilibrium point at  $z \, = \, 0$  then  $\mu _ { y } \, = \, \delta _ { 0 }$  is a natural example. We say  $y = y _ D$  is a dynamical or D-bifurcation point if in each neighborhood of y\_{0}\$ there is a family of invariant measures  $v_{j}$  such that  $v _ { y } \neq \mu _ { y }$  and  $v _ { y } \rightarrow \mu _ { y }$  as  $y \rightarrow y _ { D }$  in the topology of weak convergence. Basically this notion presented in [47] tries to capture the deterministic viewpoint of bifurcations in a stochastic context. Instead of "qualitative changes" for invariant measures one could also look at "qualitative changes" for densities associated to the SDE (12). Suppose  $p _ s ^ y ( z ) = p _ s ^ y$  is a family of probability densities solving the stationary Fokker-Planck equation

-

$$0 = - \sum _ { i = 1 } ^ M \frac { \partial } { \partial Z } ( A _ j p _ i ^ p ) + \frac { 1 } { 2 } \sum _ { k = 1 } ^ M \frac { \partial ^ 2 } { \partial z _ i \partial z _ k } ( b _ i p _ i ^ p ) .$$

It has been suggested to consider a qualitative change in the family of densities a  $p _ { s } ^ { y }$  a bifurcation point [45]. For example, if the density  $p _ { s } ^ { y }$  is unimodal for  $y < y _ { P }$  and bimodal for  $y > y _ { P }$  then  $y = y _ { P }$  is called a phenomenological or P-bifurcation point; substantial progress has been made to understand D- and P-bifurcations [60, 61] and associated problems of random attractors [62,63] and stochastic normal forms [47] but this theory has not yet been applied to detecting critical transitions.

$$d x _ t = ( y x _ t - x _ t ^ 2 ) d t + \sigma x _ t \circ d W _ t$$

We are going to consider an example by Arnold and Boxler [64, 47] where explicit calculations for D- and P-bifurcations are possible; this will demonstrate that the stochastic bifurcation concepts can complement existing techniques to predict critical transitions. Consider the parametrized family of Stratonovich SDEs (28) representing one possible interpretation of a transcritical bifurcation with noise. Note that we could also make the parameter y slowly varying; since we are working on the fast time scale t this would amount to using the deterministic equation  $d y _ t = \epsilon d t .$ 

However, the parametric analysis is already very complicated and we shall restrict to this situation here. The Itô SDE associated to (28) is

$$d x _ t = \left ( y x _ t - x _ t ^ 2 + \frac { 1 } { 2 } \sigma ^ 2 x _ t \right ) d t + \sigma x _ t d W _ t .$$

Note that we are dealing with multiplicative noise with respect to the trivial solution x\_{t} = 0. An explicit formula [47] for the random dynamical system defined by (28) is

.2 .4 0.8

<span id="page-8-6"></span>

Fig. 6. Bifurcation diagram for the Arnold and Boxler example (28) with  $\sigma = \sqrt { 0 . 8 }$ . There are two P-bifurcations at y\_{p±= ±^{2 /2 = ±0.4 and a D-bifurcation at  $y _ { D } = 0$  The stationary densities are plotted at the values  $y = \pm 0 . 8$  and  $y = \pm 0 . 2$  to show the qualitative change for the P-bifurcation. The deterministic transcritical bifurcation diagram is drawn for orientation purposes.

supported on the random point that makes the denominator in (30) zero as  $t \rightarrow \pm \infty$  :

$$\left ( \int _ { 0 } ^ { \infty } e ^ { y + \sigma | ( \omega ) } d t \right ) ^ { - 1 } \quad \mathrm { f o r } y < 0 .$$

Ergodic invariant measures  $\mu$  for RDS on R are always random Dirac measures i.e. of the form \_xi0 [47]. From formula (30) it follows that there are two families of ergodic invariant measures, one supported at  $0$  given by  $\mu _ { \omega } ^ { y } = \delta _ { 0 }$  and one family  $v _ { \omega } ^ { y } = \delta _ { x \dot { y } ( \omega ) }$ 

\$s\_j}(x)=

It is very important to note that for y = 0 the random dynamical system (30) is only defined for t > 0 on the random domain given by

One idea explored further in Sections 6 and 7 is to analyze the role of this random boundary and how it signals the explosion/critical transition of the process. Having explicit expressions for the ergodic invariant measures one can show the following bifurcation theorem [64].

Theorem 5.1. The SDE (28) modeling a transcritical bifurcation with multiplicative noise has a D-bifurcation at y = 0.

<span id="page-8-1"></span>The D-bifurcation point provides us with an analogue of the deterministic transcritical bifurcation point. We know that a critical transition is induced by a deterministic transcritical bifurcation at y = 0. The stochastic formulation (28) also provides us with additional information. Consider the stationary Fokker-Planck equation associated to (28)–(29)

 $0 = - \frac { d } { d x } \left ( \left ( \left [ y + \frac { \sigma ^ 2 } { 2 } \right ] x - x ^ 2 \right ) p _ y ^ 2 ( s ) \right ) + \frac { d ^ 2 } { d x ^ 2 } \left ( \frac { \sigma ^ 2 x ^ 2 } { 2 } p _ z ^ y ( s ) \right ) ( 3 1 )$  where  $p _ s ' ( x )$  denotes the stationary probability density of  $p ^ y ( x , t )$ . (29) One normalizable solution of (31) for y > 0 is given by

<span id="page-8-3"></span>

## \$p()}-

<span id="page-8-5"></span><span id="page-8-4"></span>\$

<span id="page-8-2"></span>for  $x > 0$  and  $p _ s ^ y ( x ) = 0$  for  $x \leq 0$ ; here  $N _ y$  is a computable normalization constant [47]. From (32) we see that the density (30) has a singularity at  $x = 0$  for  $y \in ( 0 , \sigma ^ 2 / 2 )$  and is unimodal for  $y > \sigma ^ { 2 } / 2$ . Hence there is a P-bifurcation at  $y _ { P } = \sigma ^ { 2 } / 2$  ; see also [65,66] to make the non-equivalence of the two densities precise. We can either use the backward Kolmogorov equation or a symmetry argument to obtain another P-bifurcation at y = -\sigma^2 /2 giving the final bifurcation diagram shown in Fig. 6.

<span id="page-9-2"></span>v

Fig. 7. Parameter-dependent variance v s y for the Arnold and Boxler example (28).

The formula is given in Eq. (33).

It is very interesting to calculate some of the moments of p s (x) y explicitly; we fix  $y > 0$  and consider (32). For the mean  $m ^ { s } ( y )$  we find

$$m _ x ^ p = 4 ^ { - \frac { 1 } { \sigma } } y \left ( \frac { 1 } { \sigma ^ 2 } \right ) ^ { - \frac { 1 } { 2 } } F \left ( \frac { 2 \gamma } { \sigma ^ 2 } \right ) .$$

## The variance v s y is

$$v _ 1 ^ p = y ^ 2 + \frac { y \sigma ^ 2 } { 2 } - 4 ^ { - \frac { 1 } { \sigma } } y \left ( \frac { 1 } { \sigma ^ 2 } \right ) ^ { - \frac { 1 } { 2 } } \sigma ^ 2 F \left ( 1 + \frac { 2 \gamma } { \sigma ^ 2 } \right )$$

+ 2 − σ 4y 2 y 2  σ 1 2 − σ 4y 2 Γ  σ 2y 2 2 .

A direct plot in Fig. 7 shows that the variance is non-monotone for sufficiently small noise σ. In particular, there is a local minimum and a local maximum for y > yP . By symmetry this situation also holds for y < yP . There are several observations that we can conclude from the previous discussion regarding critical transitions:

• There is a P-bifurcation preceding a D-bifurcation for the transcritical bifurcation occurring in (28). In particular, the P-bifurcation point can potentially be used as an estimator/predictor for the critical transition point.  
• The D-bifurcation point could be used to form the ‘‘organizing center’’ for the critical transition in analogy to the bifurcation point in the deterministic case i.e. it provides us with a rigorous definition of a reference point where the jumps occur.  
• The unstable deterministic equilibrium branches naturally appear as boundary points for the stationary Fokker–Planck equation.  
• The variance, and also other moments, can vary rapidly and non-monotonically near a critical transition point; cf. the situation in Section 7.  
• For the non-stationary case, the boundaries for the dynamical system have to be random since there is always a positive probability that a sample path reaches any positive or negative x-value. We shall discuss this problem in Section 6.

We remark that the example by Arnold and Boxler is rather special since we were able to find explicit solutions for all interesting quantities. In many cases we would have to rely more on numerical methods; see, for example, [67,68]. Furthermore, it has been shown that D- and P-bifurcations do not always have to appear together and that the situation for Hopf bifurcation is much more complicated than anticipated [59]. However, examples with multiplicative noise are expected to appear naturally in many control problems since approaching an instability also might want

to reduce the noise level. In this scenario it is easy to understand that for multiplicative noise a rising variance early-warning sign can fail [35]. Therefore we suggest that P-bifurcation indicators should definitely be added to the toolbox of possible early-warning signs.

<span id="page-9-0"></span>

## 6. Noise-induced transitions

The term ‘‘noise-induced transitions’’ groups together a rather wide spectrum of phenomena; other terms that are related to it are stochastic resonance, coherence resonance, self-induced stochastic resonance [69]. The different concepts share a common feature: the noise induces dynamical behavior in a system that cannot be found in the deterministic version. To illustrate the situation consider the following planar fast–slow SDE

$$d x _ \tau = \frac { 1 } { c } ( y - x ^ 2 ) d \tau + \frac { \sigma } { \sqrt { \epsilon } } d W _ \tau , \quad ( 3 4 )
d y _ \tau = g ( x _ \tau , y _ \tau ) d \tau ,$$

modeling the fold critical transition. If we consider (34) on the fast time scale  $t = \tau / \epsilon$  and then consider the singular limit  $\epsilon \rightarrow 0$  we get

$$\mathrm { d } x _ { t } = ( y - x ^ { 2 } ) \mathrm { d } t \, + \sigma \, \mathrm { d } W _ { t } .$$

<span id="page-9-4"></span><span id="page-9-3"></span>(35)

<span id="page-9-1"></span>Fixing some y > 0 a sample path starting for some x ≈ √ y is expected to stay with high probability near the stable equilibrium of the deterministic system at  $x = \sqrt { y }$  if  $\sigma$  is sufficiently small; see Theorem 4.1. The problem is that it can escape from a neighborhood of (35) eventually with some probability i.e. there is a large deviation. Classical theory of large deviations [56] predicts (33) how likely it is to escape from an attracting equilibrium. The deterministic version of (35) is a gradient system with potential  $U ( x ) = - y x + \frac { 1 } { 2 } x ^ { 3 } .$ 

The potential difference to go from the stable equilibrium  $x = \sqrt { y }$  past the unstable equilibrium at  $x = - \sqrt { y }$  is

$$H : = U ( \sqrt { y } ) - U ( - \sqrt { y } ) = \frac { 4 } { 2 } y ^ { 3 / 2 } .$$

Then it is a classical result in large deviations [56,32] that it takes a time t = O(e 2H/σ ) for an excursion past the unstable equilibrium to occur. If  $y ~ = ~ O ( 1 )$  and  $0 ~ < ~ \sigma ~ \ll ~ 1$  then these excursions are extremely rare and one expects that the fast–slow system (34) behaves deterministically and that Theorem Theorem 3.2 applies to analyze the critical transition. The key point for this line of reasoning is that we have assumed that

$$0 < \sigma \ll \sqrt { \epsilon } \ll 1$$

<span id="page-9-5"></span>(36)

for Eq. (35) i.e. that the noise is small with respect to the time scale separation. In fact, one can show that excursions are very likely if the roles in (36) are reversed [32].

<span id="page-9-6"></span>Theorem 6.1. Consider the SDE (34) and suppose g ≡ 1. If σ ≪ √ ϵ then critical transitions before the deterministic fold bifurcation point occur with very small probability. For σ ≫ √ ϵ critical transitions before the deterministic fold bifurcation occur with very high probability.

The detailed estimates and the derivation of the scaling law can be found in [32]. Theorem 6.1 confirms our intuition that noise larger than the time scale separation can make the system jump away from an attracting critical manifold and that a fast–slow system with very small noise should closely resemble the deterministic situation. We also say that

$$\sigma \approx \sqrt { \epsilon }$$

<span id="page-10-2"></span>

Fig. 8. Single sample path (black) for Eq. (38) with parameter values (ϵ, a, σ ) = (0.05, 1.05, 0.1). The critical manifold C (gray) also shown. The path was started at  $( x ( 0 ) , y ( 0 ) ) = ( 2 , 2 / 3 )$  and has been stopped at  $\tau =$  2400.

marks the intermediate regime. Similar results should also hold for transcritical and pitchfork bifurcations but with a different scaling law. The situation is less studied but the results in [32] indicate that  $\sigma \approx \epsilon ^ { 3 / 4 }$ 

is the intermediate regimes for the transcritical and pitchfork bifurcations. An additional problem arises when the slow variables representing the parameters have non-trivial slow dynamics. Consider the following stochastic van der Pol equation (see also [69]):

$$d x _ r = \frac { 1 } { c } \left ( y _ r - \frac { x _ 0 ^ 2 } { 2 } + x _ r \right ) d \tau + \frac { \sigma } { \sqrt { \epsilon } } d M _ r , \quad ( 3 8 )$$

$$d y _ \tau = ( a - x _ \tau ) d \bar { \tau } .$$

For a > 1 the deterministic equation has a unique globally stable equilibrium at x = a. The deterministic critical manifold is

$$C = \left \{ ( x , y ) \in \mathbb { R } ^ 2 : y = \frac { x ^ 2 } { 3 } - x \right \} .$$

It is normally hyperbolic away from the two fold points x = ±1 and naturally splits into three parts

$$C ^ { a , - } = C \cap \{ x < - 1 \} , \qquad C ^ { r } = C \cap \{ - 1 < x < 1 \} ,$$

$$C ^ { a , + } = \{ x > 1 \}$$

where C a,± are attracting and C r is repelling. In Fig. 8 a direct numerical simulation using the Euler–Maruyama method for SDEs [70] is shown.

Observe from Fig. 8 that the sample path is not even close to the deterministic solution which converges to the deterministic equilibrium at x = 1.05. A noise-induced transition has occurred near the deterministic equilibrium point close to the fold point at x = 1. This transition induced a sample path that resembles classical relaxation oscillations; for an asymptotic analysis of scaling laws in the double limit (ϵ, σ ) → (0, 0) we refer to [71,72]. From the discussion in this section we can conclude the following for critical transitions:

• Critical transitions are expected to occur before reaching the neighborhood of a deterministic bifurcation point if the noise level is larger than the time scale separation.  
• If the noise is small compared to the time scale separation (e.g.  $\sigma \ll \sqrt { \epsilon }$  in the fold transition) we expect the deterministic bifurcation point to be a good prediction for the location of the critical transition.  
• Scaling laws between noise and time scale separation will play a crucial role whether critical transitions are predictable at all and what phenomena can occur as we approach a transition [73].  
• A slow variable/parameter with non-trivial dynamics can cause very complicated noise-induced transitions if g is not bounded away from zero near the bifurcation point. The situation is even more complicated once multiple slow variables are considered [35,73].

<span id="page-10-0"></span>

## 7. Variance I: analysis

In this section we calculate the variance before a critical transition for several bifurcations in the singular limit. We consider the fast–slow SDE

<span id="page-10-4"></span> $d x _ t = f ( x _ t , y _ t ) d t + \sigma d W _ t ,$  dyt = ϵdt, (39)

for  $( x , y ) \in \mathbb { R } ^ 2$  and  $\sigma > 0$  is constant. The function  $f ( x , y )$  will be the vector field for the normal forms of the fold, transcritical and pitchfork bifurcations. Since we are only interested in the moments before the transition, we consider the normal forms only for y < 0 as given in Section 2. In the singular limit ϵ → 0, the fast subsystem is one-dimensional with transition probabilities  $p ^ { y } ( x , t ) = p ^ { y } ( x , t | x _ { 0 } , t _ { 0 } )$  satisfying the Fokker-Planck equation

<span id="page-10-7"></span> $\frac { \partial } { \partial t } p ^ y ( x , t ) = - \frac { \partial } { \partial x } ( f ( x , y ) p ^ y ( x , t ) ) + \frac { \sigma ^ 2 } { 2 } \frac { \partial ^ 2 } { \partial x ^ 2 } p ^ y ( x , t ) \quad ( 4 0 )$  ∂t (37) posed on some interval (a, b) ⊂ R with initial condition  $p ^ y ( x , t _ 0 | x _ 0 , t _ 0 ) = \delta ( x - x _ 0 )$ . The probability current  $J$  is defined by

<span id="page-10-3"></span>
$$J ( x , t ) = f ( x , t ) p ^ { y } ( x , t ) - \frac { \sigma ^ { 2 } } { 2 } \frac { \partial } { \partial x } p ^ { y } ( x , t ) .$$

Let us assume that there is a stationary distribution  $p _ s ^ y = p _ s ^ y ( x )$  for

<span id="page-10-1"></span>the process then (40) reduces to

 $\frac { \partial } { \partial x } ( f ( x , y ) p _ x ^ y ( x ) ) - \frac { \sigma ^ 2 } { 2 } \frac { \partial ^ 2 } { \partial x ^ 2 } p _ y ' ( x ) = 0 \quad ( 4 1 )$  which means that  $J = J ( x )$  satisfies  $J ' ( x ) = 0$  and hence  $J ( x ) =$  constant; if we add reflecting boundary conditions then J = 0 and it follows that

$$f ( x , y ) p _ y ^ y ( x ) - \frac { \sigma ^ 2 } { 2 } \frac { \partial } { \partial x } p _ x ^ y ( x ) = 0 . \quad ( 4 2 )$$

The last equation can be integrated directly to give the classical potential solution

p s y (x) = N 1 exp 2 ∫ x a f(w, y) σ 2 dw  -

where N is the normalization constant for the probability distribution  $\mathcal { N } = \int _ a ^ b p _ s ^ y ( x ) d s$ . For each of the normal forms we choose the boundary points as follows:

 $\text { f o l d } f = f _ 1 ( x , y ) = - y - x ^ 2$  transcritical f = f2(x, y) = yx − x ithfk

<span id="page-10-6"></span><span id="page-10-5"></span>(a, b) = (− √ −y,∞),

## 3 (a, b) = (y,∞), b √ √ (43)

The choices are motivated by two factors. In Section 5 we observed that the random dynamical system induced by the SDE (39) is described by limiting its domain to points which do not escape. We eliminate the random boundaries and consider the unstable equilibria (i.e. the repelling parts of the critical manifold) as boundaries. Furthermore, our choice of reflecting boundaries enforces the condition that transitions only occur after the deterministic critical transition. We get the following stationary densities

fold p s,1 y (x) = N1 1 exp σ 2 2 [ −yx − 3 1 x 3 + 2 3 (−y) 3/2 ],

transcritical  $p _ { x , 2 } ^ y ( x ) = \frac { 1 } { \sqrt { 2 } } \exp \left ( \frac { 2 } { \sigma ^ 2 } \left [ \frac { 1 } { 2 } y \kappa ^ 2 - \frac { 1 } { 3 } x ^ 3 - \frac { 1 } { 6 } y ^ 3 \right ] \right )$ , (44) pitchfork  $p _ { x , 3 } ^ y ( x ) = \frac { 1 } { \sqrt { 3 } } \exp \left ( \frac { 2 } { \sigma ^ 2 } \left [ \frac { 1 } { 2 } p \kappa ^ 2 + \frac { 1 } { 4 } x ^ 4 + \frac { 1 } { 4 } y ^ 2 \right ] \right ) .$ 

0.9 0.5 –0.25

<span id="page-11-1"></span>Fig. 9. Variances Var for (44) depending on the parameter y with ϵ = 0; transcritical (green), pitchfork (blue) and fold (red) transitions are considered. Starting from y ≪ −1 the variance is almost constant, then we see that for all three cases there is a clearly visible rapid increase in the variance as the deterministic critical transition is approached. However, due to the reflecting boundary conditions we have chosen for the singular limit Fokker–Planck equation, the variance decreases again near y = 0. (For interpretation of the references to colour in this figure legend, the reader is referred to the web version of this article.) By comparing (44) to the Gaussian density of (23), we observe a transition from symmetric to asymmetric behavior for the fold and transcritical transitions. However, the density for the pitchfork transition is still Z2-symmetric with respect to x → −x. Furthermore there are no P-bifurcations for any p sj y (x) for  $y ~ < ~ 0$  and  $j ~ = ~ 1 , ~ 2 , ~ 3 .$  This shows that symmetry-breaking and P-bifurcations are not necessarily early-warning signs of critical transitions.

Fig. 9 shows the variance of each distribution as a function of the parameter  $y$  for a given fixed noise  $\sigma = 0 . 1$ . Starting the parameter from y ≪ −1 and increasing it, we see that for all critical transitions there is a rapid increase in the variance as the deterministic critical transition is approached. This confirms the observations and predictions from Section 1 for our normal-form SDE models. However, we also observe that there are local maxima for each curve as we increase y further. The local maxima are caused by our modeling approach using the reflecting boundaries; the density becomes more and more confined near the stable critical manifold as we approach y = 0. Note that this does not contradict results using a sample paths approach as for sample paths the scaling of the variance is calculated without boundaries at unstable equilibrium points and for ϵ > 0. Another interesting conjecture from Fig. 9 is that the additional local maxima that we have obtained using reflecting boundaries can be viewed as the locations where a linearized approximation fails. More precisely, when y ≪ −1 then we are in a normally hyperbolic regime and linearization and results about OU-process are applicable. When we get closer to the critical transition, nonlinear effects and noiseinduced phenomena have to be taken into account. Furthermore it is easily calculated from the formulas (44) that the local maxima of the variance move closer to the critical transition if we decrease the noise level. This shows that by choosing boundary conditions for the Fokker–Planck equation we not only guarantee the existence of a normalizable density in the singular limit but also obtain additional information about critical transitions by identifying an easily-to-calculate indicator (‘‘the local maximum’’) beyond which linearized theory definitely fails. This shows that a dynamic sample paths viewpoint (ϵ > 0) and a singular limit (or quasi-static,  $\epsilon = 0 )$  approach to critical transitions can nicely complement each other.

From Fig. 9 we can also conclude that the variance curves for the transcritical/pitchfork transition are substantially different from the fold transition. Since the two cases also have different recovery exponents for slowing down (see Proposition 2.10) it should be possible to distinguish between them using early-warning signs.

<span id="page-11-0"></span>

## 8. Variance II: numerical simulation

To relate our results in Section 7 more directly to techniques used in applications we consider numerical simulation of sample paths [70,68,67]. As a first question we address what happens to the variance for 0 < ϵ ≪ 1 in comparison to the singular limit calculation Fokker–Planck calculation.

Again we consider the fast–slow SDE (39) for the fold, transcritical and pitchfork normal forms given in (43). Fig. 10 shows the variance of the x-variable, for each value of y, calculated from 1000 sample paths. More precisely, if we index the sample paths by j = 1, 2, . . . , 1000 we compute the variance of the fast variable {x j t }j for a fixed time t; since y = ϵt, we expect to re-compute an approximation to the variance for the stationary distributions p s (x) if ϵ is sufficiently small, as long as we are y not too close to y = 0 where noise-induced transitions and reflecting boundary effects are dominant. We have fixed the parameter values to (σ , ϵ) = (0.1, 0.02) which means for the fold bifurcation we rarely expect noise-induced transitions. Due to the different scaling laws for the transcritical and pitchfork bifurcations, we do expect noise-induced transitions in this case; cf. [32] and Eq. (37). The percentage of escaped trajectories is shown in Fig. 10(a2)–(c2). The computed variance of the sample paths is shown in Fig. 10(a1)–(c1) as black curves.

Note that our initial prediction of variance increase from Section 7 is correct but our simple stationary distribution method fails to capture the results correctly very close to the transition point. This is expected as sample paths are counted as escaped path for the numerical simulation once they reach the boundaries defined in (43) (‘‘absorbing boundaries’’, ϵ > 0) whereas the Fokker–Planck calculation in Section 7 assumed reflecting boundary conditions and ϵ = 0. This shows that due to the reflecting boundaries the variance is decreased near the transition point. The interesting conclusion from Fig. 11 is that different modeling techniques can produce different estimates for the moments in critical transition normal forms near the transition point. As long as we are far enough away in our approach the theories match up. This suggests to focus on this initial regime away from the bifurcation; this analysis is carried out in detail for all bifurcations up to codimension two in [35].

However, a major problem arises in a practical context, if we only have a single sample path to predict a critical transition, say γt = (xt, yt) for t ∈ [0, T ]. Usually one computes an earlywarning sign by considering a finite time interval (or window) of length s < T and computes the sample path variance for this time interval [1]. Suppose  $\gamma _ { t }$  is known on a grid of times  $t _ { j }$  with  $t _ { 0 } = 0$  and  $t _ { N - 1 } = T$  so that  $N ^ *$  time points fall into an interval of time length s. Then the sample mean for the fast variable x for some  $t ^ * \in [ s , T ]$  is

µ(t ∗ ) := µ([t ∗ − s, t ∗ ]) = N∗ 1 tj∈[t ∗−s,t − ∗] xtj

and the sample variance is

$$V ( t ^ * ) : = V a r ( [ t ^ * - s , t ^ * ] )$$

<span id="page-11-2"></span>
$$= \frac { 1 } { N ^ n } \sum _ { i = 1 } ^ n \sum _ { i = 1 } ^ n [ \kappa _ { i j } - \mu ( [ t ^ * - s , t ^ * ) ] ^ 2 . \quad ( 4 5 )$$

Fig. 11 shows the sample variance for (σ , ϵ) = (0.1, 0.02). A window of size s ≈ 14.3051 is used which corresponds an interval of length  $\approx 0 . 2 8 6 1$  for  $y = \epsilon t = 0 . 0 2 t$ . For the transcritical and pitchfork bifurcations in Fig. 11(b)–(c) we obtain shifted versions of the stationary variances i.e. the variance increases but local maxima are moved towards the critical transition. This is expected since the sample variance ‘‘lags behind’’ the stationary estimator that is computed at a fixed  $y$  for  $0 \leq \epsilon \ll 1$ .

<span id="page-12-1"></span>0.0 (a1) (b1) 0.025 (c1)

0.5

<span id="page-12-2"></span>

Fig. 10. Variances Var depending on the parameter y; transcritical (green), pitchfork (blue) and fold (red) transitions are taken from Fig. 9 with σ = 0.1. The black curves have been computed from  $1 0 0 0$  sample paths with  $( \sigma , \epsilon ) = ( 0 . 1 , \, 0 . 0 2 ) .$  A path beyond the unstable critical manifold at some  $y = y _ { c }$  (see boundaries in Eq. (43)) is counted as an escaped path and is not considered for the variance with y > yc ; note that the colored curves from Fig. 9 have been computed with reflecting boundaries and ϵ = 0. Figures (a1)–(c1) show the variance and (a2)–(c2) the percentage of escaped trajectories for the fold, transcritical and pitchfork transitions respectively. (For interpretation of the references to colour in this figure legend, the reader is referred to the web version of this article.)

a

Fig. 11. Sample variances Var from (45) depending on the parameter y; (a) fold bifurcation, (b) transcritical bifurcation and (c) pitchfork bifurcation. The black curves have been computed from  $1 0 0 0$  sample paths with  $( \sigma , \epsilon ) = ( 0 . 1 , \, 0 . 0 2 ) . A$  path beyond the unstable critical manifold at some  $y = y _ { c }$  (see boundaries in Eq.(43)) is counted as an escaped path and not considered for the variance with y > yc .

compute two sample variances  $V ( t _ { 1 , 2 } ^ { * } ) = V _ { 1 , 2 }$  where  $\epsilon t _ { 1 } \approx - 0 . 7$  and  $\epsilon t _ { 2 } ^ { * } \, \approx \, - 0 . 0 2$  according to (45). The mean values  $\mu ( t _ { 1 , 2 } ^ { * } ) \, =$   $\mu _ { 1 , 2 }$  are marked with red dots. The variance is indicated by a red vertical lines  $[ \mu _ { j } - V _ { j } , \, \mu _ { j } + V _ { j } ]$  for  $j = 1 , \, 2$  that have been centered

The sample variance indicator for the fold transition in Fig. 11(a) shows a clear monotone increasing deterministic trend and does not seem to lag behind the stationary variance calculation/simulation. This can be explained easily from the fast–slow geometry of the SDE as follows. Consider a single sample path near the fold transition shown in Fig. 12 at parameter values (σ , ϵ) = (0.1, 0.02). In Fig. 12 two subsets of the deterministic critical manifold are marked (dashed red) which correspond to windows of length y ≈ 0.2861. From these two windows we at the mean values and stretched by a factor of 20 to make the variances easier to visualize. It is now obvious why the variance must increase ‘‘deterministically’’ near fold critical transition if measured using (45); the critical manifold is locally parabolic and has much higher curvature near y = 0. Since the window size for the measurement has to be rather large to measure anything meaningful, the sample mean  $\mu _ { 2 }$  is located further away from the critical manifold. Hence the sample variance will be larger due to geometric considerations and without even considering the noise effect. A good way to think about the situation is to project the subsets of the sample path corresponding to the two measurement windows onto the vertical red lines in Fig. 12. The same argument does not hold for the transcritical and pitchfork bifurcations as the stable critical manifold before the transition is given by x = 0. This shows that practical measurement techniques have to be

applied and interpreted very carefully if only a single sample path is available.

<span id="page-12-0"></span>

## 9. Autocorrelation

Increasing autocorrelation has been proposed as an earlywarning sign for a critical transition [74,75,1]. As a first step we calculate the autocorrelation from numerical simulation averaged over 10,000 sample paths for the normals forms of the fold, transcritical and pitchfork transitions; see Eqs. (39) and (43). The lag-k autocorrelation can be estimated from a time series  $( x _ 1 , x _ 2 , \dots , x _ n )$  by the formula

$$R ( k ) : = \frac { 1 } { ( n - k ) v ^ 2 } \sum _ { i = 1 } ^ { n - 1 } ( x _ i - \mu ) ( x _ { i + k } - \mu )$$

where  $\mu$  and  $v$  are the sample mean and variance. We counted a sample path as an escaped path once it leaves the set {(x, y) ∈ R 2 : x > −1} for the fold and transcritical transitions; for the pitchfork transition we consider sample paths only inside the set {(x, y) ∈ R 2 : |x| < 1}. Fig. 13 shows the results for the lag-k autocorrelation with a short lag of k = 0.002 computed from a subsegment of the sample path of length 8k. We do not discuss the different choices regarding the lag k or the choice of time series subsegments but remark that practical applications might have to deal with short time series data. There is a visible increasing trend in the autocorrelation for all three critical transition point. The autocorrelation for the transcritical and pitchfork transitions

<span id="page-13-1"></span>

0.5 y Fig. 12. Sample path near a fold critical transition (black); parameters are (σ , ϵ) = (0.1, 0.02). The deterministic critical manifold C is shown in gray and two subsets are marked (dashed red) which correspond to windows of length y ≈ 0.2861. From these two windows we compute two sample variances  $V ( t _ { 1 , 2 } ^ { * } ) = V _ { 1 , 2 }$  where  $\epsilon t _ 1 \approx - 0 . 7$  and  $\epsilon t _ 2 ^ * \approx - 0 . 0 2$  according to (45). The mean values  $\mu ( t _ { 1 , 2 } ^ * ) =$   $\mu _ { 1 , 2 }$  are marked with red dots. The variances are indicated by red vertical lines  $[ \mu _ { j } - V _ { j } , \mu _ { j } + V _ { j } ]$  for  $j = 1 , 2$  that have been centered at the mean values and stretched by a factor of 20 to make the variances visible. (For interpretation of the references to colour in this figure legend, the reader is referred to the web version of this article.)

<span id="page-13-2"></span>0.67

Fig. 13. Plot of the lag-k autocorrelation with k = 0.002 for 10000 sample paths for each of the three one-dimensional critical transitions: fold (red), transcritical (green) and pitchfork (blue). The solid thin lines are numerical data and the thick dashed lines are approximations (quadratic for the fold and linear for transcritical/pitchfork). Parameter values for the simulation are σ = 0.1 and  $\epsilon \, = \, 0 . 0 2 . \, ( \mathrm { F o r }$  interpretation of the references to colour in this figure legend, the reader is referred to the web version of this article.)

increases linearly and the two cases are virtually indistinguishable by this measure. The fold autocorrelation seems to increase quadratically. This shows that the increase in autocorrelation can be found in our SDE normal forms as an indicator for a critical transition.

As for the variance, it is more problematic to interpret the autocorrelation as an indicator for a single sample path. The problem is demonstrated in Fig. 14 for two sample path approaching the transcritical transition. The autocorrelation fluctuates rapidly as y slowly increases; see Fig. 14(a). As a first approach to check whether it is increasing or decreasing we consider a linear approximation as in Fig. 13. These lines are shown in Fig. 14(b) and one increases (green) while the other decreases (black). We know that on average we expect an increasing autocorrelation but we would make an incorrect prediction from the black sample path. This demonstrates a need for a detailed analysis of the dependence of different indicators on the parameters. For example, for the autocorrelation we have the system parameters (ϵ, σ ) and the measurement parameters (k, n) for the lag-k autocorrelation of a time series of length n.

<span id="page-13-0"></span>

## 10. Discussion

In this paper we have given an overview of the mathematical tools that can be applied to critical transitions. Our main viewpoint is that studying normal-form fast–slow stochastic dynamical

systems should provide an additional route to understand critical transitions beyond studying models arising directly from applications. Standard methods from fast–slow systems have been used to formalize the definition of a critical transition. As the next step, different viewpoints from stochastic dynamics were reviewed and their contributions to the prediction of critical transitions was discussed. For example, we have pointed out that variance increase immediately follows from well-known results of sample paths analysis or that P-bifurcations could act as a novel prediction mechanism. Then we focused on the variance as an indicator in the setup of normal forms and used analytical, numerical and geometric ideas to understand the increasing variance near a critical transition. Throughout our analysis we highlighted several challenges that arise in the modeling process including noise types (additive/multiplicative), problems with single sample paths as well as scaling laws for noise-induced phenomena.

We have not discussed further mechanisms and early-warning signs that have been reported in applications:

(a) The change in spatial structure of a dynamical system can often be used as an indicator for an upcoming transition [76,77]. One could hope that bifurcation theory for pattern formation is applicable in this case [78,79]; in particular, reaction–diffusion PDEs might be the best starting point. The stochastic theory for SPDEs is much less developed [80] but statistical indicators are still expected to exist. (b) We have focused primarily on the one-dimensional critical transitions (fold, transcritical, pitchfork). Although the pitchfork transition immediately gives results for the Hopf transition if the noise is only in the radial component, it does not capture its complete dynamics. The analysis of stochastic Hopf bifurcation is much more complicated than one-dimensional stochastic bifurcations [81,59,82]. We expect that the general analysis can be particularly complicated by noise correlated between the two fast variables. (c) Global bifurcations can induce drastic shifts in dynamical systems [83,84]. In this respect, it becomes evident that we should also address critical transitions for iterated maps since they appear as Poincaré maps for differential equations; for example, it is well known that critical slowing down occurs near a period-doubling bifurcation [85]. (d) Chaotic systems might provide special indicators that could be examined [1]. The generation of many chaotic attractors is preceded by well-analyzed bifurcation sequences [11,86]. Therefore it is conceivable that one might be able to modify or extend existing methods to yield early-warning signs. (e) Fast–slow systems with three or more dimensions have not been discussed here. One example are fold bifurcations with two slow variables and one fast variable [87,88] which occur generically on one-dimensional curves. Small oscillations can occur before a trajectory reaches a fold bifurcation and jumps to a far-away attractor. This behavior could be used as an indicator to predict a critical transition; a detailed review of the deterministic case in the context of mixed-mode oscillation can be found in [89]. Stochastic folded nodes are discussed in [73]. (f) We have also not discussed the effect of noise on delay. The main point in this context is that small noise can reduce the deterministic delay effect discussed in Section 3; we refer the reader to [90,91] and references therein for a more detailed discussion. However, let us note that it be very desirable to find early-warning signs before the delay-region i.e. calculating the precise jump time should be the second step of the mathematical analysis.

<span id="page-14-23"></span><span id="page-14-22"></span><span id="page-14-21"></span><span id="page-14-20"></span><span id="page-14-19"></span><span id="page-14-18"></span><span id="page-14-17"></span><span id="page-14-16"></span><span id="page-14-15"></span><span id="page-14-14"></span>

| .6 | 0.6 | -0.2 |
|----|-----|------|
| Y  | Y   |      |

<span id="page-14-41"></span>Fig. 14. Plot of the lag-k autocorrelation with k = 0.002 for 2 sample paths for the transcritical transition. (a) The thin lines are numerical data. (b) The thick lines are linear approximations of the curves in (a). Parameter values for the simulation are  $\sigma = 0 . 1$  and  $\epsilon = 0 . 0 2$ .

We hope that the framework we reviewed and augmented in this paper also provides a better bridge between critical transitions in applications and the associated open mathematical challenges. It is expected that some new mathematical methods are going to be needed to address (a)–(f). Furthermore, we are fully aware that we have not maximized the results one can obtain from techniques presented here. For further results on normal forms, scaling of the

<span id="page-14-40"></span><span id="page-14-39"></span><span id="page-14-38"></span><span id="page-14-37"></span><span id="page-14-36"></span><span id="page-14-35"></span><span id="page-14-34"></span><span id="page-14-33"></span><span id="page-14-32"></span><span id="page-14-31"></span><span id="page-14-30"></span><span id="page-14-29"></span><span id="page-14-28"></span><span id="page-14-27"></span><span id="page-14-26"></span><span id="page-14-25"></span><span id="page-14-24"></span><span id="page-14-13"></span><span id="page-14-12"></span><span id="page-14-11"></span><span id="page-14-10"></span><span id="page-14-9"></span><span id="page-14-8"></span><span id="page-14-7"></span><span id="page-14-6"></span><span id="page-14-5"></span><span id="page-14-4"></span><span id="page-14-3"></span><span id="page-14-2"></span><span id="page-14-1"></span><span id="page-14-0"></span>The author would like to thank John Guckenheimer for very valuable contributions to this paper. In particular, his ideas helped to significantly improve our definition of a critical transition point for deterministic fast–slow systems. Furthermore, he provided many helpful suggestions for the deterministic part of the paper. The author also thanks the two anonymous referees for their

variance and several applications see [35]. Acknowledgements helpful suggestions. References [1] M. Scheffer, J. Bascompte, W.A. Brock, V. Brovkhin, S.R. Carpenter, V. Dakos, H. Held, E.H. van Nes, M. Rietkerk, G. Sugihara, Early-warning signals for critical transitions, Nature 461 (2009) 53–59. [2] M. Scheffer, S. Carpenter, J.A. Foley, C. Folke, B. Walker, Catastrophic shifts in ecosystems, Nature 413 (2001) 591–596. [3] M. Scheffer, S.R. Carpenter, Catastrophic regime shifts in ecosystems: linking theory to observation, TRENDS Ecol. Evol. 18 (12) (2003) 648–656. [4] J.G. Venegas, T. Winkler, G. Musch, M.F. Vidal Melo, D. Layfield, N. Tgavalekos, A.J. Fischman, R.J. Callahan, G. Bellani, R.S. Harris, Self-organized patchiness in asthma as a prelude to catastrophic shifts, Nature 434 (2005) 777–782. [5] P.E. McSharry, L.A. Smith, L. Tarassenko, Prediction of epileptic seizures, Nature Med. 9 (2003) 241–242. [6] R. May, S.A. Levin, G. Sugihara, Ecology for bankers, Nature 451 (2008) 893–895. [7] J. Bakke, Ø. Lie, E. Heegaard, T. Dokken, G.H. Haug, H.H. Birks, P. Dulski, T. Nilsen, Rapid oceanic and atmospheric changes during the Younger Dryas cold period, Nature Geosci. 2 (2009) 202–205. [8] T.M. Lenton, H. Held, E. Kriegler, J.W. Hall, W. Lucht, S. Rahmstorf, H.J. Schellnhuber, Tipping elements in the earth’s climate system, Proc. Natl. Acad. Sci. USA 105 (6) (2008) 1786–1793. [9] R.B. Alley, J. Marotzke, W.D. Nordhaus, J.T. Overpeck, D.M. Peteet, R.A. Pielke Jr., R.T. Pierrehumbert, P.B. Rhines, T.F. Stocker, L.D. Talley, J.M. Wallace, Abrupt climate change, Science 299 (2003) 2005–2010. [10] M. Scheffer, Critical Transitions in Nature and Society, Princeton University Press, 2009. [11] J. Guckenheimer, P. Holmes, Nonlinear Oscillations, Dynamical Systems, and Bifurcations of Vector Fields, Springer, 1983. [12] Yu.A. Kuznetsov, Elements of Applied Bifurcation Theory, 3rd edition, Springer, 2004. [13] J.M.T. Thompson, J. Sieber, Predicting climate tipping as a noisy bifurcation: a review, Int. J. Bif. Chaos (2010) 28pp.. [14] J.M.T. Thompson, J. Sieber, Predicting climate tipping points, in: B. Launder,  
M. Thompson (Eds.), Geo-Engineering Climate Change: Environmental Necessity or Pandora’s Box, CUP, 2010, pp. 50–83. [15] S.H. Strogatz, Nonlinear Dynamics and Chaos, Westview Press, 2000. [16] N. Berglund, B. Gentz, Stochastic dynamic bifurcations and excitability, in: C. Laing, G. Lord (Eds.), in: Stochastic Methods in Neuroscience, vol. 2, OUP, 2009, pp. 65–93. [17] N. Berglund, B. Gentz, Metastability in simple climate models: Pathwise analysis of slowly driven langevin equations, Stoch. Dyn. 2 (2002) 327–356. [18] V.N. Livina, T.M. Lenton, A modified method for detecing incipient bifurcations in a dynamical system, Geophys. Res. Lett. 34 (2007) L03712. [19] T. Kleinen, H. Held, G. Petschel-Held, The potential role of spectral properties in detecting thresholds in the earth system: application to the thermohaline circulation, Ocean Dyn. 53 (2003) 53–63. [20] C. Kuehn, Multiple Time Scale Dynamics. 2011 (book in preparation). [21] C.K.R.T. Jones, Geometric singular perturbation theory, in: Dynamical Systems (Montecatini Terme, 1994), in: Lecture Notes in Mathematics, vol. 1609, Springer, 1995, pp. 44–118. [22] E.F. Mishchenko, N.Kh. Rozov, Differential Equations with Small Parameters and Relaxation Oscillations, Plenum Press, 1980, (translated from Russian). [23] J. Grasman, Asymptotic Methods for Relaxation Oscillations and Applications, Springer, 1987. [24] N. Fenichel, Geometric singular perturbation theory for ordinary differential equations, J. Differ. Equ. 31 (1979) 53–98. [25] S. Wiggins, Normally Hyperbolic Invariant Manifolds in Dynamical Systems, Springer, 1994. [26] A.N. Tikhonov, Systems of differential equations containing small small parameters in the derivatives, Mat. Sbornik N. S. 31 (1952) 575–586. [27] C.K.R.T. Jones, T.J. Kaper, N. Kopell, Tracking invariant manifolds up tp exponentially small errors, SIAM J. Math. Anal. 27 (2) (1996) 558–577. [28] M. Krupa, P. Szmolyan, Geometric analysis of the singularly perturbed fold, in: Multiple-Time-Scale Dynamical Systems, IMA, vol. 122, 2001, pp. 89–116 [29] E. Benoît, Canards et enlacements, Publ. Math. IHES 72 (1990) 63–91. [30] R. Haiduc, Horseshoes in the forced van der Pol equation, Ph.D. Thesis - Cornell University, 2005. [31] C. Kuehn, Characterizing slow exit points, Electron. J. Differential Equations 2010 (106) (2010) 1–20. [32] N. Berglund, B. Gentz, Noise-Induced Phenomena in Slow-Fast Dynamical Systems, Springer, 2006. [33] E.H. van Nes, M. Scheffer, Slow recovery from perturbations as generic indicator of a nearby catastrophic shift, Am. Nat. 169 (6) (2007) 738–747. [34] J. Carr, Applications of Centre Manifold Theory, Springer, 1981. [35] C. Kuehn, A mathematical framework for critical transitions: normal forms, variance and applications, 2011, pp. 1–55, arXiv: 1101.2908. [36] F. Dumortier, R. Roussarie, Canard cycles and center manifolds, Mem. Amer. Math. Soc. 121 (577) (1996). [37] M. Krupa, P. Szmolyan, Extending geometric singular perturbation theory to nonhyperbolic points — fold and canard points in two dimensions, SIAM J. Math. Anal. 33 (2) (2001) 286–314. [38] A.I. Neishtadt, Persistence of stability loss for dynamical bifurcations. I, Differ. Equ. Trans. 23 (1987) 1385–1391. [39] A.I. Neishtadt, Persistence of stability loss for dynamical bifurcations. II, Differ. Equ. Trans. 24 (1988) 171–176. [40] A.I. Neishtadt, On the stability loss delay for dynamical bifurcations, Discr. Cont. Dyn. Sys. — Series S 2 (4) (2009) 897–909. [41] S.M. Baer, T. Erneux, J. Rinzel, The slow passage through a hopf bifurcation: delay, memory effects, and resonance, SIAM J. Appl. Math. 49 (1) (1989) 55–71. [42] M. Krupa, P. Szmolyan, Extending slow manifolds near transcritical and pitchfork singularities, Nonlinearity 14 (2001) 1473–1491. [43] B. Øksendal, Stochastic Differential Equations, Springer, 2003. [44] C. Gardiner, Stochastic Methods, 4th edition, Springer, 2009. [45] W. Horsthemke, R. Lefever, Noise-Induced Transitions, Springer, 2006. [46] H. Risken, The Fokker–Planck Equation, Springer, 1996. [47] L. Arnold, Random Dynamical Systems, Springer, 2003. [48] L. Arnold, Random dynamical systems, in: Dynamical systems (Montecatini Terme, 1994), Springer, 1995, pp. 1–43. [49] L. Arnold, H. Crauel, Random dynamical systems, in: Lyapunov Exponents (Oberwolfach, 1990), Springer, 1991, pp. 1–22. [50] V. Araújo, Random dynamical systems, in: Encyclopedia of Mathematical Physics, Elsevier, 2006, pp. 330–338. [51] N. Sri Namachchivaya, Stochastic bifurcation, Appl. Math. Comput. 38 (1990) 101–159.

[52] N. Berglund, B. Gentz, Geometric singular perturbation theory for stochastic differential equations, J. Diff. Equ. 191 (2003) 1–54. [53] R. Durrett, Probability: Theory and Examples, 2nd edition, Duxbury, 1996. [54] B. Schmalfuss, K.R. Schneider, Invariant manifolds for random dynamical systems with slow and fast variables, J. Dyn. Diff. Equ. 20 (1) (2008) 133–164. [55] Y. Kabanov, S. Pergamenshchikov, Two-Scale Stochastic Systems, Springer, 2003. [56] M.I. Freidlin, A.D. Wentzell, Random Perturbations of Dynamical Systems, Springer, 1998. [57] G.R. Terrell, Mathematical Statistics: A Unified Introduction, Springer, 1999. [58] Y.A. Kutoyants, Statistical Inference for Ergodic Diffusion Processes, Springer, 2004. [59] L. Arnold, Recent progress in stochastic bifurcation theory, in: IUTAM Symposium on Nonlinearity and Stochastic Structural Dynamics, Springer, 2001, pp. 15–27. [60] P. Baxendale, Invariant measures for nonlinear stochastic differential equations, in: Lyapunov Exponents. Proceedings, Oberwolfach 1990, Springer, 1991, pp. 123–140. [61] P. Baxendale, A stochastic Hopf bifurcation, Probab. Theory Related Fields 99 (4) (1994) 581–616. [62] H. Crauel, F. Flandoli, Attractors for random dynamical systems, Probab. Theory Related Fields 100 (3) (1994) 365–393. [63] K.R. Schenk-Hoppé, Random attractors — general properties, existence and applications to stochastic bifurcation theory, DCDS-A 4 (1) (1998) 99–130. [64] L. Arnold, P. Boxler, Stochastic bifurcation: instructive examples in dimension one, in: Diffusion Processes and Related Problems in Analysis, Volume II: Stochastic Flows, Birkhäuser, 1992, pp. 241–255. [65] E.C. Zeeman, Stability of dynamical systems, Nonlinearity 1 (1988) 115–155. [66] E.C. Zeeman, On the classification of dynamical systems, Bull. London Math. Soc. 20 (1988) 545–557. [67] G.N. Milstein, M.V. Tretyakov, Stochastic Numerics for Mathematical Physics, Springer, 2004. [68] P.E. Kloeden, E. Platen, Numerical Solution of Stochastic Differential Equations, Springer, 2010. [69] B. Lindner, J. Garcia-Ojalvo, A. Neiman, L. Schimansky-Geier, Effects of noise in excitable systems, Phys. Rep. 392 (2004) 321–424. [70] D.J. Highham, An algorithmic introduction to numerical simulation of stochastic differential equations, SIAM Rev. 43 (3) (2001) 525–546. [71] C.B. Muratov, E. Vanden-Eijnden, Noise-induced mixed-mode oscillations in a relaxation oscillator near the onset of a limit cycle, Chaos 18 (2008) 015111. [72] C.B. Muratov, E. Vanden-Eijnden, W.E., Self-induced stochastic resonance in excitable systems, Physica D 210 (2005) 227–240. [73] N. Berglund, B. Gentz, C. Kuehn, Hunting French ducks in a noisy environment, 2010, pp. 1–60, arXiv: 1011.3193 [74] H. Held, T. Kleinen, Detection of climate system bifurcations by degenerate fingerprinting, Geophys. Res. Lett. 31 (2004) L23207. [75] V. Dakos, M. Scheffer, E.H. van Nes, V. Brovkin, V. Petoukhov, H. Held, Slowing down as an early warning signal for abrupt climate change, Proc. Natl. Acad. Sci. USA 105 (38) (2008) 14308–14312. [76] R. Donangelo, H. Fort, V. Dakos, M. Scheffer, E.H. Van Nes, Early warnings for catastrophic shifts in ecosystems: comparison between spatial and temporal indicators, Int. J. Bif. Chaos 20 (2) (2010) 315–321 [77] M. Rietkerk, S.C. Dekker, P. de Ruiter, J. van de Koppel, Self-organized patchiness and catastrophic shifts in ecosystems, Science 305 (2) (2004) 1926–1929. [78] B. Sandstede, A. Scheel, C. Wulff, Bifurcations and dynamics of spiral waves,  
J. Nonlin. Sci. 9 (1999) 439–478. [79] R. Hoyle, Pattern Formation: An Introduction to Methods, Cambridge University Press, 2006. [80] J. Garcia-Ojalvo, J. Sancho, Noise in Spatially Extended Systems, Springer, 1999. [81] H. Keller, G. Ochs, Numerical approximation of random attractors, in: Stochastic Dynamics, Springer, 1999, pp. 93–116. [82] N. Berglund, B. Gentz, On the noise-induced passage through an unstable periodic orbit I: two-level model, J. Statist. Phys. 114 (5) (2004) 1577–1618. [83] A.J. Homburg, B. Sandstede, Homoclinic and heteroclinic bifurcations in vector fields, in: H. Broer, F. Takens, B. Hasselblatt (Eds.), Handbook of Dynamical Systems III, Elsevier, 2010, pp. 379–524. [84] S. Wiggins, Global Bifurcations and Chaos, Springer, 1998. [85] B. Hao, Critical slowing down in one-dimensional maps and beyond, J. Stat. Phys. 121 (5) (2005) 749–757. [86] K.T. Alligood, T.D. Sauer, J.A. Yorke, Chaos: An Introduction to Dynamical Systems, Springer, 1996. [87] J. Guckenheimer, Singular Hopf bifurcation in systems with two slow variables, SIAM J. Appl. Dyn. Syst. 7 (4) (2008) 1355–1377. [88] P. Szmolyan, M. Wechselberger, Canards in R 3 , J. Differ. Equ. 177 (2001) 419–453. [89] M. Desroches, J. Guckenheimer, C. Kuehn, B. Krauskopf, H. Osinga, M. Wechselberger, Mixed-mode oscillations with multiple time scales. SIAM Rev., (2011), http://www.mpipks-dresden.mpg.de/∼ckuehn/PDF\_files/mmo\_ survey\_preprint.pdf (in press). [90] R. Kuske, Probability densities for noisy delay bifurcation, J. Stat. Phys. 96 (3) (1999) 797–816. [91] N. Berglund, B. Gentz, Pathwise description of dynamic pitchfork bifurcations with additive noise, Probab. Theory Related Fields 3 (2002) 341–388.
