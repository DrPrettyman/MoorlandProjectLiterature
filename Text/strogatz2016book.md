---
key: strogatz2016book
title: "Bifurcations"
file_version: "Chapter from the ProQuest Ebook Central edition (Taylor & Francis, 2016)"
original_file: "strogatz_ch3_bifurcations.pdf"
extracted_with: "marker-pdf, version 2.2.1 (--mode fast), 30s"
extracted: 2026-12-14
---
## BIFURCATIONS

## 3.0 Introduction

As we’ve seen in Chapter 2, the dynamics of vector fields on the line is very limited: all solutions either settle down to equilibrium or head out to od. Given the triviality of the dynamics, what’s interesting about one-dimensional systems? Answer: Dependence on parameters. The qualitative structure of the flow can change as parameters are varied. In particular, fixed points can be created or destroyed, or their stability can change. These qualitative changes in the dynamics are called bifurcations, and the parameter values at which they occur are called bifurcation points.

Bifurcations are important scientifically—they provide models of transitions and instabilities as some control parameter is varied. For example, consider the buckling of a beam. If a small weight is placed on top of the beam in Figure 3.0.1, the beam can support the load and remain vertical. But if the load is too heavy, the vertical position becomes unstable, and the beam may buckle.

Copyright © 2016. Taylor & Francis Group. All rights reserved.

beam ''buckles'

Figure 3.0.1

One of the main goals of this book is to help you develop a solid and practical understanding of bifurcations. This chapter introduces the simplest examples: bifurcations of fixed points for flows on the line. We’ll use these bifurcations to model such dramatic phenomena as the onset of coherent radiation in a laser and the outbreak of an insect population. (In later chapters, when we step up to twoand three-dimensional phase spaces, we’ll explore additional types of bifurcations and their scientific applications.)

We begin with the most fundamental bifurcation of all.

## 3.1

## Saddle-Node Bifurcation

The saddle-node bifurcation is the basic mechanism by which fixed points are created and destroyed. As a parameter is varied, two fixed points move toward each other, collide, and mutually annihilate.

The prototypical example of a saddle-node bifurcation is given by the first-order system

| xrx  =+ 2 | (1) |
|------------|-----|
|------------|-----|

where r is a parameter, which may be positive, negative, or zero. When r is negative, there are two fixed points, one stable and one unstable (Figure 3.1.1a).

(b) r=0

(a) r<0 (c) r>0

Figure 3.1.1

Copyright © 2016. Taylor & Francis Group. All rights reserved.

As r approaches 0 from below, the parabola moves up and the two fixed points move toward each other. When r = 0, the fixed points coalesce into a half-stable fixed point at x\* = 0 (Figure 3.1.1b). This type of fixed point is extremely delicate—it vanishes as soon as r 0, and now there are no fixed points at all (Figure 3.1.1c).

In this example, we say that a  $b i f u r c a t i o n$  occurred at  $r = 0 , \, \mathrm { s i n c e }$  the vector fields for r 0 and r 0 are qualitatively different.

## Graphical Conventions

r>0 r=0 r<0

Figure 3.1.2

This representation emphasizes the dependence of the fixed points on r. In the limit of a continuous stack of vector fields, we have a picture like Figure 3.1.3. The curve shown is  $r = - x ^ 2$  , i.e.,  $\dot { x } = 0$ , which gives the fixed points for different r. To distinguish between stable and unstable fixed points, we use a solid line for stable points and a broken line for unstable ones.

However, the most common way to depict the bifurcation is to invert the axes of Figure 3.1.3. The rationale is that r plays the role of an independent variable,

ab ab

Figure 3.1.3

Copyright © 2016. Taylor & Francis Group. All rights reserved.

and so should be plotted horizontally (Figure 3.1.4). The drawback is that now the x-axis has to be plotted vertically, which looks strange at first. Arrows are sometimes included in the picture, but not always. This picture is called the bifurx cation diagram for the saddle-node bifurcation.

stable

Figure 3.1.4

## Terminology

r Bifurcation theory is rife with conflicting terminology. The subject really hasn’t settled down yet, and different people use different words for the same thing. For example, the saddle-node bifurcation is sometimes called a fold bifurcation (because the curve in Figure 3.1.4

has a fold in it) or a turning-point bifurcation (because the point ( x,r) = (0,0) is a “turning point.”) Admittedly, the term saddle-node doesn’t make much sense for vector fields on the line. The name derives from a completely analogous bifurcation seen in a higher-dimensional context, such as vector fields on the plane, where fixed points known as saddles and nodes can collide and annihilate (see Section 8.1).

The prize for most inventive terminology must go to Abraham and Shaw (1988), who write of a blue sky bifurcation. This term comes from viewing a saddle-node bifurcation in the other direction: a pair of fixed points appears “out of the clear blue sky” as a parameter is varied. For example, the vector field

 $\dot { x } = r - x ^ 2$  (2)

has no fixed points for r < 0, but then one materializes when r = 0 and splits into two when r > 0 (Figure 3.1.5). Incidentally, this example also explains why we use the word “bifurcation”: it means "splitting into two branches.”

 $r < 0$  r = 0  $r > 0$ 

Figure 3.1.5

## EXAMPLE 3.1.1:

Give a linear stability analysis of the fixed points in Figure 3.1.5.

Solution: The fixed points for  $\dot { x } = f ( x ) = r - x ^ 2$  are given by  $x ^ * = \pm \sqrt { r }$  . There are two fixed points for \$r > 0, and none for \$r < 0. To determine linear stability, we compute  $f ^ { \prime } ( x ^ { * } ) = - 2 x ^ { * }$ . Thus  $\ x ^ { * } = + \sqrt { r }$  is stable, since  $f ^ { \prime } ( x ^ { * } ) < 0$ . Similarly  $x ^ { * } = - \sqrt { r }$  is unstable. At the bifurcation point  $r = 0 ,$  we find  $f ^ { \star } ( x ^ { * } ) = 0$  ; the linearization vanishes when the fixed points coalesce. ■

## EXAMPLE 3.1.2:

Show that the first-order system  $\dot { x } = r - x - e ^ { - x }$  undergoes a saddle-node bifurcation as r is varied, and find the value of r at the bifurcation point.

Solution: The fixed points satisfy  $f ( x ) = r - x - e ^ { - x } = 0$ . But now we run into a difficulty—in contrast to Example 3.1.1, we can’t find the fixed points explicitly as a function of r. Instead we adopt a geometric approach. One method would be to graph the function  $f ( x ) = r - x - e ^ { - x }$  for different values of  $r ,$  look for its roots  $x ^ { * } ,$  and then sketch the vector field on the x-axis. This method is fine, but there’s an easier way. The point is that the two functions  $r - x$  and  $e ^ { - x }$  have much more familiar graphs than their difference  $r - x - e ^ { - x } .$  So we plot  $r - x$  and  $e ^ { - x }$  on the same

picture (Figure 3.1.6a). Where the line  $r - x$  intersects the curve  $e ^ { - x }$  , we have r - x = e -\*} and so f (x) = 0. Thus, intersections of the line and the curve correspond to fixed points for the system. This picture also allows us to read off the direction of flow on the x-axis: the flow is to the right where the line lies above the curve, since  $r - x > e ^ { - x }$  and therefore  $\dot { x } > 0$  . Hence, the fixed point on the right is stable, and the one on the left is unstable.

Now imagine we start decreasing the parameter r. The line r - x slides down and the fixed points approach each other. At some critical value  $r = r _ c$  , the line becomes tangent to the curve and the fixed points coalesce in a saddle-node bifurcation (Figure 3.1.6b). For r below this critical value, the line lies below the curve and there are no fixed points (Figure 3.1.6c).

(a) (b) (c)

Figure 3.1.6

To find the bifurcation point  $r _ c$  , we impose the condition that the graphs of  $r - x$  and  $e ^ { - x }$  intersect tangentially. Thus we demand equality of the functions  $a n d$  their derivatives:

$$e ^ { - x } = r - x$$

and

$$\frac { d } { d x } e ^ { - x } = \frac { d } { d x } ( r - x ) .$$

The second equation implies  $- e ^ { - x } = - 1$  , so  $x = 0$ . Then the first equation yields  $r = 1$ . Hence the bifurcation point is  $r _ c = 1$ , and the bifurcation occurs at  $x = 0 . \mathbf { \Delta }$ 

## Normal Forms

In a certain sense, the examples  $\dot { x } = r - x ^ 2$  or  $\dot { x } = r + x ^ 2$  are representative of all saddle-node bifurcations; that's why we called them "prototypical.” The idea is that, closeto a saddle-node bifurcation, the dynamics typically looklike  $\dot { x } = r - x ^ 2$  or  $\dot { x } = r + x ^ 2$ .

$$\dot { x } = r - x - e ^ { - }$$

$$= r - x - \left [ 1 - x + \frac { x ^ 2 } { 2 ! } + \dots \right ]$$

⎥ ⎥

$$= ( r - 1 ) - \frac { x ^ 2 } { 2 } + \dots$$

to leading order in  $x .$  This has the same algebraic form as  $\dot { x } = r - x ^ { 2 } , \,$  and can be made to agree exactly by appropriate rescalings of x and r.

It’s easy to understand why saddle-node bifurcations typically have this algebraic form. We just ask ourselves: how can two fixed points of  $\dot { x } = f ( x )$  collide and disappear as a parameter r is varied? Graphically, fixed points occur where the graph of f ( x ) intersects the x-axis. For a saddle-node bifurcation to be possible, we need two nearby roots of f ( x ); this means f ( x ) must look locally “bowlshaped” or parabolic (Figure 3.1.7).

f(x) looks parabolic in here

Figure 3.1.7

Copyright © 2016. Taylor & Francis Group. All rights reserved.

Now we use a microscope to zoom in on the behavior near the bifurcation. As r varies, we see a parabola intersecting the x-axis, then becoming tangent to it, and then failing to intersect. This is exactly the scenario in the prototypical Figure 3.1.1.

Here’s a more algebraic version of the same argument. We regard f as a function of both  $x$  and  $r ,$  and examine the behavior of  $\dot { x } = f ( x , r )$  near the bifurcation at  $x = x ^ { * }$  and  $r = r _ { c } .$  Taylor’s expansion yields

$$\dot { x } = f ( x , r )$$

+− fx r x x f ( \*, ) ( \*) ) ( r c ∂ + ∂ x ( ( \*, ) x \*, ) r xr c ( c r − r c f ∂ ∂ + 1 2 xx f − ∂ ∂ \*) +... 2 2 x xr 2 ( \*)

where we have neglected quadratic terms in  $( r - r _ { c } )$  and cubic terms in  $( x - x ^ { * } )$ . Two of the terms in this equation vanish:  $f ( x ^ { * } , r _ { c } ) = 0$  since  $x ^ { * }$  is a fixed point, and  $\partial f / \partial x | _ { ( x ^ { * } , r ) } = 0$  by the tangency condition of a saddle-node bifurcation. Thus

 $\dot { x } = a ( r - r _ c ) + b ( x - x ^ * ) ^ 2 + \cdots$  - - (3)

where  $a = \partial f / \partial x | _ { ( x ^ * , r ) }$  and  $b = \frac { 1 } { 2 } \partial ^ 2 f / \partial x ^ 2 \Big | _ { ( x ^ * , r ) }$  Equation (3) agrees with the form

of our prototypical examples. (We are assuming that a, b v 0, which is the typical case; for instance, it would be a very special situation if the second derivative s s 2 2 f x also happened to vanish at the fixed point.)

What we have been calling prototypical examples are more conventionally known as normal forms for the saddle-node bifurcation. There is much, much more to normal forms than we have indicated here. We will be seeing their importance throughout this book. For a more detailed and precise discussion, see Guckenheimer and Holmes (1983) or Wiggins (1990).

## 3.2 Transcritical Bifurcation

There are certain scientific situations where a fixed point must exist for all values of a parameter and can never be destroyed. For example, in the logistic equation and other simple models for the growth of a single species, there is a fixed point at zero population, regardless of the value of the growth rate. However, such a fixed point may change its stability as the parameter is varied. The transcritical bifurcation is the standard mechanism for such changes in stability.

The normal form for a transcritical bifurcation is

x rx  =−x2 . (1)

This looks like the logistic equation of Section 2.3, but now we allow x and r to be either positive or negative.

Figure 3.2.1 shows the vector field as r varies. Note that there is a fixed point at  $x ^ * = 0$  for all values of  $r$ .

Copyright © 2016. Taylor & Francis Group. All rights reserved.

(a) r<0 Figure 3.2.1 (b) r=0 (c) r>0

For  $r < 0$  , thereis an unstable fixed point at  $x ^ { * } = r$  and a stablefixed point at  $x ^ { * } = 0$ . As r increases, the unstable fixed point approaches the origin, and coalesces with it when  $r = 0 .$  Finally, when  $r > 0 ,$  the origin has become unstable, and  $x ^ { * } = r$  is now stable. Some people say that an exchange of stabilities has taken place between the two fixed points.

Please note the important difference between the saddle-node and transcritical bifurcations: in the transcritical case, the two fixed points don’t disappear after the bifurcation—instead they just switch their stability.

Figure 3.2.2 shows the bifurcation diagram for the transcritical bifurcation. As in Figure 3.1.4, the parameter r is regarded as the independent variable, and the fixed points  $x ^ { * } = 0$  and  $x ^ { * } = r$  are shown as dependent variables.

stable

unstable Figure 3.2.2

## EXAMPLE 3.2.1:

Show that the first-order system  $\dot { x } = x ( 1 - x ^ 2 ) - a ( 1 - e ^ { - b x } )$  undergoes a transcritical bifurcation at x = 0 when the parameters a, b satisfy a certain equation, to be determined. (This equation defines a bifurcation curve in the ( a, b ) parameter space.) Then find an approximate formula for the fixed point that bifurcates from x = 0, assuming that the parameters are close to the bifurcation curve.

Copyright © 2016. Taylor & Francis Group. All rights reserved.

Solution: Note that x = 0 is a fixed point for all ( a, b ). This makes it plausible that the fixed point will bifurcate transcritically, if it bifurcates at all. For small x, we find

$$1 - e ^ { - b x } = 1 - \left [ 1 - b x + \frac { 1 } { 2 } b ^ 2 x ^ 2 + O ( x ^ 3 ) \right ]
= b x - \frac { 1 } { 2 } b ^ 2 x ^ 2 + O ( x ^ 3 )$$

and so

$$\dot { x } = x - a ( b x - \frac { 1 } { 2 } b ^ 2 x ^ 2 ) + O ( x ^ 3 )
= ( 1 - a b ) x + ( \frac { 1 } { 2 } a b ^ 2 ) x ^ 2 + O ( x ^ 3 ) .$$

Hence a transcritical bifurcation occurs when ab = 1; this is the equation for the bifurcation curve. The nonzero fixed point is given by the solution of  $1 - a b + ( \frac { 1 } { 2 } a b ^ { 2 } ) x \approx 0 , \text { i . e . } ,$ 

$$x ^ * \approx \frac { 2 ( a b - 1 ) } { b ^ 2 } .$$

This formula is approximately correct only if x^\* is small, since our series expansions are based on the assumption of small x. Thus the formula holds only when ab is close to 1, which means that the parameters must be close to the bifurcation curve. •

## EXAMPLE 3.2.2:

Analyze the dynamics  $o f \ \dot { x } = r \ln x + x - 1$  near  $x = 1 ,$  and show that the system undergoes a transcritical bifurcation at a certain value of r. Then find new variables X and R such that the system reduces to the approximate normal form  $\dot { X } \approx R X - X ^ { 2 }$  near the bifurcation.

Solution: First note that x = 1 is a fixed point for all values of r. Since we are interested in the dynamics near this fixed point, we introduce a new variable u = x - 1, where u is small. Then

$$\dot { u } = \dot { x }
= r \ln ( 1 + u ) + u
= r \left [ u - \frac { 1 } { 2 } u ^ 2 + O ( u ^ 3 ) \right ] + u
\approx ( r + 1 ) u - \frac { 1 } { 2 } r u ^ 2 + O ( u ^ 3 ) .$$

Hence a transcritical bifurcation occurs at  $r _ c = - 1$ .

To put this equation into normal form, we first need to get rid of the coefficient of  $u ^ 2$ . Let  $u = a v$ , where a will be chosen later. Then the equation for  $v$  is

$$\dot { v } = ( r + 1 ) v - ( \frac { 1 } { 2 } r a ) v ^ 2 + O ( v ^ 3 ) .$$

So if we choose a = 2 / r, the equation becomes

$$\dot { v } = ( r + 1 ) v - v ^ 2 + O ( v ^ 3 ) .$$

Now if we let R = r + 1 and X = v, we have achieved the approximate normal form  $\dot { X } \approx R X - X ^ { 2 }$  , where cubic terms of order  $O ( X ^ { 3 } )$  have been neglected. In terms of the original variables,  $X = v = u / a = \frac { 1 } { 2 } r ( x - 1 ) .$ 

To be a bit more accurate, the theory of normal forms assures us that we can find a change of variables such that the system becomes  $\dot { X } = R X - X ^ { 2 } \, ,$  with

strict, rather than approximate, equality. Our solution above gives an approximation to the necessary change of variables. For careful treatments of normal form theory, see the books of Guckenheimer and Holmes (1983), Wiggins (1990), or Manneville (1990).

## 3.3 Laser Threshold

Now it’s time to apply our mathematics to a scientific example. We analyze an extremely simplified model for a laser, following the treatment given by Haken (1983).

## Physical Background

We are going to consider a particular type of laser known as a solid-state laser, which consists of a collection of special “laser-active” atoms embedded in a solid-state matrix, bounded by partially reflecting mirrors at either end. An external energy source is used to excite or “pump” the atoms out of their ground states (Figure 3.3.1).

pump

active material laser light

mirror

Figure 3.3.1

Each atom can be thought of as a little antenna radiating energy. When the pumping is relatively weak, the laser acts just like an ordinary lamp: the excited atoms oscillate independently of one another and emit randomly phased light waves.

Copyright © 2016. Taylor & Francis Group. All rights reserved.

Now suppose we increase the strength of the pumping. At first nothing different happens, but then suddenly, when the pump strength exceeds a certain threshold, the atoms begin to oscillate in phase—the lamp has turned into a laser. Now the trillions of little antennas act like one giant antenna and produce a beam of radiation that is much more coherent and intense than that produced below the laser threshold.

This sudden onset of coherence is amazing, considering that the atoms are being excited completely at random by the pump! Hence the process is self-organizing: the coherence develops because of a cooperative interaction among the atoms themselves.

A proper explanation of the laser phenomenon would require us to delve into quantum mechanics. See Milonni and Eberly (1988) for an intuitive discussion.

Instead we consider a simplified model of the essential physics (Haken 1983, p. 127). The dynamical variable is the number of photons n ( t ) in the laser field. Its rate of change is given by

$$\dot { n } = \text { g a i n } - \log s$$

$$= G n N - k n .$$

The gain term comes from the process of stimulated emission, in which photons stimulate excited atoms to emit additional photons. Because this process occurs via random encounters between photons and excited atoms, it occurs at a rate proportional to n and to the number of excited atoms, denoted by N ( t ). The parameter G 0 is known as the gain coefficient. The loss term models the escape of photons through the endfaces of the laser. The parameter k 0 is a rate constant; its reciprocal  $\tau = 1 / k$  represents the typical lifetime of a photon in the laser.

Now comes the key physical idea: after an excited atom emits a photon, it drops down to a lower energy level and is no longer excited. Thus N decreases by the emission of photons. To capture this effect, we need to write an equation relating N to n. Suppose that in the absence of laser action, the pump keeps the number of excited atoms fixed at  $N _ { 0 }$ . Then the  $a c t u a l$  number of excited atoms will be reduced by the laser process. Specifically, we assume

$$N ( t ) = N _ 0 - \alpha \, n ,$$

where  $\alpha > 0$  is the rate at which atoms drop back to their ground states. Then

$$\dot { n } = G n ( N _ 0 - \alpha n ) - k n
= ( G N _ 0 - k ) n - ( \alpha G ) n ^ 2 .$$

We’re finally on familiar ground—this is a first-order system for n ( t ). Figure 3.3.2 shows the corresponding vector field for different values of the pump strength  $N _ 0$ . Note that only positive values of  $n$  are physically meaningful.

Copyright © 2016. Taylor & Francis Group. All rights reserved.

$$\dot { n }
\dot { n }$$

$$N _ 0 \! < \! k / G
N _ 0 = k / G
N _ 0 > k / G$$

When  $N _ { 0 } < k / G ,$  the fixed point at  $n ^ { * } = 0$  is stable. This means that there is no stimulated emission and the laser acts like a lamp. As the pump strength  $N _ { 0 }$  is increased, the system undergoes a transcritical bifurcation when  $N _ { 0 } = k / G$ . For N0 k / G, the origin loses stability and a stable fixed point appears at  $n ^ { * } = ( G N _ 0 - k ) / \alpha G > 0 \, ,$  corresponding to spontaneous laser action. Thus  $N _ { 0 } = k / G$  can be interpreted as the  $\boldsymbol { l a s e r }$  threshold in this model. Figure 3.3.3 summarizes our results.

n

Figure 3.3.3

Although this model correctly predicts the existence of a threshold, it ignores the dynamics of the excited atoms, the existence of spontaneous emission, and several other complications. See Exercises 3.3.1 and 3.3.2 for improved models.

## 3.4 Pitchfork Bifurcation

We turn now to a third kind of bifurcation, the so-called pitchfork bifurcation. This bifurcation is common in physical problems that have a symmetry. For example, many problems have a spatial symmetry between left and right. In such cases, fixed points tend to appear and disappear in symmetrical pairs. In the buckling example of Figure 3.0.1, the beam is stable in the vertical position if the load is small. In this case there is a stable fixed point corresponding to zero deflection. But if the load exceeds the buckling threshold, the beam may buckle to either the left or the right. The vertical position has gone unstable, and two new symmetrical fixed points, corresponding to left- and right-buckled configurations, have been born.

There are two very different types of pitchfork bifurcation. The simpler type is called supercritical, and will be discussed first.

Supercritical Pitchfork Bifurcation

The normal form of the supercritical pitchfork bifurcation is

xr  =−x x3 . (1)

Note that this equation is invariant under the change of variables x l x. That is, if we replace x by x and then cancel the resulting minus signs on both sides of the equation, we get (1) back again. This invariance is the mathematical expression of the left-right symmetry mentioned earlier. (More technically, one says that the vector field is equivariant, but we’ll use the more familiar language.) Figure 3.4.1 shows the vector field for different values of r.

(a) r<0

(b) r=0

(c) r>0

Figure 3.4.1

When r 0, the origin is the only fixed point, and it is stable. When r = 0, the origin is still stable, but much more weakly so, since the linearization vanishes. Now solutions no longer decay exponentially fast—instead the decay is a much slower algebraic function of time (recall Exercise 2.4.9). This lethargic decay is called critical slowing down in the physics literature. Finally, when r 0, the origin has become unstable. Two new stable fixed points appear on either side of the origin, symmetrically located at  $x ^ { * } = \pm \sqrt { r }$  .

The reason for the term “pitchfork” becomes clear when we plot the bifurcation diagram (Figure 3.4.2). Actually, pitchfork trifurcation might be a better word!

Copyright © 2016. Taylor & Francis Group. All rights reserved.

stable

stable

Figure 3.4.2

Equations similar to  $\dot { x } = - x + \beta$  tanh  $x$  arise in statistical mechanical models of magnets and neural networks (see Exercise 3.6.7 and Palmer 1989). Show that this equation undergoes a supercritical pitchfork bifurcation as C is varied. Then give a numerically accurate plot of the fixed points for each C.

Solution: We use the strategy of Example 3.1.2 to find the fixed points. The graphs of  $y = x$  and  $y = \beta$  tanh  $x$  are shown in Figure 3.4.3; their intersections correspond to fixed points. The key thing to realize is that as  $\beta$  increases, the tanh curve becomes steeper at the origin (its slope there is  $\beta$ ). Hence for  $\beta \! < \! 1$  the origin is the only fixed point. A pitchfork bifurcation occurs at  $\beta \! = \! 1 , \, x ^ { * } = 0 ,$  when the tanh curve develops a slope of  $1$  at the origin. Finally, when  $\beta > 1$  , two new stable fixed points appear, and the origin becomes unstable.

$$\beta < 1$$

$$\beta = 1$$

$$\beta > 1$$

Figure 3.4.3

Now we want to compute the fixed points x \* for each C. Of course, one fixed point always occurs at x \* = 0; we are looking for the other, nontrivial fixed points. One approach is to solve the equation  $x ^ { * } = \beta$  tanh  $x ^ { * }$  numerically, using the Newton–Raphson method or some other root-finding scheme. (See Press et al. (2007) for a friendly and informative discussion of numerical methods.) But

Copyright © 2016. Taylor & Francis Group. All rights reserved.

β

Figure 3.4.4

there’s an easier way, which comes from changing our point of view. Instead of studying the dependence of  $x ^ { * }$  on  $\beta$ , we think of  $x ^ { * }$  as the independent variable, and then compute  $\beta = x ^ * /$  tanh  $x ^ *$ . This gives us a table of pairs ( x \*, C). For each pair, we plot  $\beta$  horizontally and  $x ^ { * }$  vertically. This yields the bifurcation diagram (Figure 3.4.4).

The shortcut used here exploits the fact that  $f ( x , \beta ) = - x + \beta$  tanh  $x$  depends more simply on  $\beta$  than on  $x$ .

This is frequently the case in bifurcation problems—the dependence on the control parameter is usually simpler than the dependence on x.■

## EXAMPLE 3.4.2:

Plot the potential  $V ( x )$  for the system  $\dot { x } = r x - x ^ 3$  , for the cases  $r < 0$ ,  $r = 0$ , and r > 0.

Solution: Recall from Section 2.7 that the potential for  $\dot { x } = f ( x )$  is defined by  $f ( x ) = - d V / d x$ . Hence we need to solve  $- d V / d x = r x - x ^ { 3 }$ . Integration yields  $V ( x ) = - \frac { 1 } { 2 } r x ^ { 2 } + \frac { 1 } { 4 } x ^ { 4 } \, ,$  where we neglect the arbitrary constant of integration. The corresponding graphs are shown in Figure 3.4.5.

r < 0

r = 0\$

$$r > 0$$

## Figure 3.4.5

When \$r < 0, there is a quadratic minimum at the origin. At the bifurcation value  $r = 0 ,$  the minimum becomes a much flatter quartic. For  $r > 0 ,$  a local  $m a x i m u m$  appears at the origin, and a symmetric pair of minima occur to either side of it. ■

## Subcritical Pitchfork Bifurcation

In the supercritical case \dot x} = rx - x^{3} discussed above, the cubic term is stabiliz-  $i n g :$  it acts as a restoring force that pulls  $x ( t )$  back toward  $x = 0 .$  If instead the cubic term were destabilizing, as in

 $\dot { x } = r x + x ^ 3 ,$  (2)

then we’d have a subcritical pitchfork bifurcation. Figure 3.4.6 shows the bifurcation diagram.

unstable

stable

unstable

unstable

Figure 3.4.6

Compared to Figure 3.4.2, the pitchfork is inverted. The nonzero fixed points  $x ^ { * } = \pm \sqrt { - r }$  are unstable, and exist only below the bifurcation  $( r < 0 )$  , which motivates the term “subcritical.” More importantly, the origin is stable for r 0 and unstable for r 0, as in the supercritical case, but now the instability for r 0 is not opposed by the cubic term—in fact the cubic term lends a helping hand in driving the trajectories out to infinity! This effect leads to blow-up: one can show that  $\ x ( t ) \rightarrow \pm \infty$  in finite time, starting from any initial condition  $x _ 0 \neq 0$  (Exercise 2.5.3).

In real physical systems, such an explosive instability is usually opposed by the stabilizing influence of higher-order terms. Assuming that the system is still symmetric under x l x, the first stabilizing term must be x 5 . Thus the canonical example of a system with a subcritical pitchfork bifurcation is

$$\dot { x } = r x + x ^ 3 - x ^ 5 .$$

(3)

There’s no loss in generality in assuming that the coefficients of  $x ^ { 3 }$  and  $x ^ { 5 }$  are 1 (Exercise 3.5.8).

Copyright © 2016. Taylor & Francis Group. All rights reserved.

x The detailed analysis of (3) is left to you (Exercises 3.4.14 and 3.4.15). But we will summarize the main results here. Figure 3.4.7 shows the bifurcation diagram for (3). For small x, the picture looks just like Figure 3.4.6: the origin is locally stable for r 0, and two backward-bending branches of unstable fixed points bifurcate from the origin when r = 0. The new feature, due to the  $x ^ { 5 }$  term, is that the unstable

Figure 3.4.7

branches turn around and become stable at  $r = r _ s$  , where  $r _ s < 0$ . These stable large-amplitude branches exist for all r rs .

There are several things to note about Figure 3.4.7:

1. In the range  $r _ s < r < 0$  , two qualitatively different stable states coexist, namely the origin and the large-amplitude fixed points. The initial condition  $x _ { 0 }$  determines which fixed point is approached as  $t \rightarrow \infty$ . One consequence is that the origin is stable to small perturbations, but not to large ones—in this sense the origin is locally stable, but not globally stable.  
2. The existence of different stable states allows for the possibility of jumps and hysteresis as r is varied. Suppose we start the system in the state  $x ^ * = 0$ , and then slowly increase the parameter  $r$  (indicated by an arrow along the r-axis of Figure 3.4.8).

Figure 3.4.8

Then the state remains at the origin until r = 0, when the origin loses stability. Now the slightest nudge will cause the state to jump to one of the large-amplitude branches. With further increases of r, the state moves out along the large-amplitude branch. If r is now decreased, the state remains on the large-amplitude branch, even when r is decreased below 0! We have to lower  $r$  even further (down past  $r _ s$ ) to get the state to jump back to the origin. This lack of reversibility as a parameter is varied is called hysteresis.

Copyright © 2016. Taylor & Francis Group. All rights reserved.

3. The bifurcation at  $r _ { s }$  is a saddle-node bifurcation, in which stable and unstable fixed points are born “out of the clear blue sky” as r is increased (see Section 3.1).

## Terminology

As usual in bifurcation theory, there are several other names for the bifurcations discussed here. The supercritical pitchfork is sometimes called a forward bifurcation, and is closely related to a continuous or second-order phase transition

in statistical mechanics. The subcritical bifurcation is sometimes called an inverted or backward bifurcation, and is related to discontinuous or first-order phase transitions. In the engineering literature, the supercritical bifurcation is sometimes called soft or safe, because the nonzero fixed points are born at small amplitude; in contrast, the subcritical bifurcation is hard or dangerous, because of the jump from zero to large amplitude.

## 3.5 Overdamped Bead on a Rotating Hoop

In this section we analyze a classic problem from first-year physics, the bead on a rotating hoop. This problem provides an example of a bifurcation in a mechanical system. It also illustrates the subtleties involved in replacing Newton’s law, which is a second-order equation, by a simpler first-order equation.

The mechanical system is shown in Figure 3.5.1. A bead of mass m slides along a wire hoop of radius r. The hoop is constrained to rotate at a constant angular velocity X about its vertical axis. The problem is to analyze the motion of the bead, given that it is acted on by both gravitational and centrifugal forces. This is the  $\omega$  m usual statement of the problem, but now we want to add a new twist: suppose that there’s also a frictional force on the bead that opposes its motion. To be specific, imagine that the whole system is immersed in a vat of molasses or some other very viscous fluid, and that the friction is due to viscous damping. - Let  $\phi$  be the angle between the bead and the downward vertical direction. By convention, we restrict  $\phi$  to the range  $- \pi < \phi \leq \pi ,$  so there’s only one angle for each point on the hoop. Also, let  $\rho = r \sin \phi$  denote the distance of the bead from the vertical axis. Then the coordinates are as shown in Figure 3.5.2.

Figure 3.5.1

Copyright © 2016. Taylor & Francis Group. All rights reserved.

Now we write Newton’s law for the bead. There’s a downward gravitational force mg, a sideways centrifugal force  $m \rho \omega ^ { 2 } ,$  and a tangential damping force  $b \phi .$  (The constants  $g$  and b are taken to be positive; negative signs will be added later as needed.) The hoop is assumed to be rigid, so we only have to resolve the forces along the tangential direction, as shown in Figure 3.5.3. After substituting  $\rho = r \sin \phi$  in the centrifugal term, and recalling that the tangential acceleration is

Figure 3.5.2 rG, we obtain the governing equation

| mr  φφ =− b  − mg sin | φ + mr ω 2 sin φφ cos | - | (1) |
|--------------------------|-----------------------|---|-----|
|--------------------------|-----------------------|---|-----|

<span id="page-18-0"></span>mow a cos mp

Figure 3.5.3

This is a second-order differential equation, since the second derivative  $\phi$  is the highest one that appears. We are not yet equipped to analyze second-order equations, so we would like to find some conditions under which we can safely neglect the mrøterm. Then (1) reduces to a first-order equation, and we can apply our machinery to it.

Of course, this is a dicey business: we can’t just neglect terms because we feel like it! But we will for now, and then at the end of this section we’ll try to find a regime where our approximation is valid.

Analysis of the First-Order System

Our concern now is with the first-order system

$$b \dot { \phi } = - m g \sin \phi + m r \omega ^ 2 \sin \phi \cos \phi$$

## - maine -

The fixed points of (2) correspond to equilibrium positions for the bead. What’s your intuition about where such equilibria can occur? We would expect the bead to remain at rest if placed at the top or the bottom of the hoop. Can other fixed points occur? And what about stability? Is the bottom always stable?

Equation (2) shows that there are always fixed points where sin  $\phi = 0$  , namely  $\phi ^ { * } = 0$  (the bottom of the hoop) and  $\phi ^ { * } = \pi$  (the top). The more interesting result is that there are two additional fixed points if

$$\frac { r \omega ^ 2 } { \omega } > 1 ,$$

that is, if the hoop is spinning fast enough. These fixed points satisfy \phi^\* = ±cos-1(g/r\omega^{2). To visualize them, we introduce a parameter

$$\gamma = \frac { r \omega ^ 2 } { \omega }$$

and solve cos  $\phi ^ * = 1 / \gamma$  graphically. We plot  $\cot \phi$  vs.  $\phi$  , and look for intersections with the constant function 1/\gamma, shown as a horizontal line in Figure 3.5.4. For \gamma< 1 there are no intersections, whereas for  $\gamma > 1$  there is a symmetrical pair of intersections to either side of  $\phi ^ * = 0$ .

$$\gamma = 1$$

$$\gamma > 1$$

Figure 3.5.4

As  $\gamma \rightarrow \infty$  , these intersections approach  $\pm \pi / 2 .$  Figure  $3 . 5 . 5$  plots the fixed points on the hoop for the cases  $\gamma < 1$  and  $\gamma > 1$ .

op

bottom  $\gamma < 1$ 

bottom  $\gamma > 1$ 

Figure 3.5.5

To summarize our results so far, let’s plot all the fixed points as a function of the parameter H (Figure 3.5.6). As usual, solid lines denote stable fixed points and broken lines denote unstable fixed points.

Copyright © 2016. Taylor & Francis Group. All rights reserved.

π --

0 Figure 3.5.6

We now see that a supercritical pitchfork bifurcation occurs at H = 1. It’s left to you to check the stability of the fixed points, using linear stability analysis or graphical methods (Exercise 3.5.2).

Here’s the physical interpretation of the results: When  $\gamma < 1$  , the hoop is rotating slowly and the centrifugal force is too weak to balance the force of gravity. Thus the bead slides down to the bottom and stays there. But if  $\gamma > 1$  , the hoop is spinning fast enough that the bottom becomes unstable. Since the centrifugal force grows as the bead moves farther from the bottom, any slight displacement of the bead will be amplified. The bead is therefore pushed up the hoop until gravity balances the centrifugal force; this balance occurs at  $\phi ^ { * } = \pm \cos ^ { - 1 } ( g / r \omega ^ { 2 } ) .$  Which of these two fixed points is actually selected depends on the initial disturbance. Even though the two fixed points are entirely symmetrical, an asymmetry in the initial conditions will lead to one of them being chosen—physicists sometimes refer to these as symmetry-broken solutions. In other words, the solution has less symmetry than the governing equation.

What is the symmetry of the governing equation? Clearly the left and right halves of the hoop are physically equivalent—this is reflected by the invariance of (1) and (2) under the change of variables  $\phi \rightarrow - \phi .$  As we mentioned in Section 3.4, pitchfork bifurcations are to be expected in situations where such a symmetry exists.

## Dimensional Analysis and Scaling

Now we need to address the question: When is it valid to neglect the inertia term  $\ m r \phi \ \mathrm { i n }$  (1)? At first sight the limit  $m \rightarrow 0$  looks promising, but then we notice that we’re throwing out the baby with the bathwater: the centrifugal and gravitational terms vanish in this limit too! So we have to be more careful.

In problems like this, it is helpful to express the equation in dimensionless form (at present, all the terms in (1) have the dimensions of force.) The advantage of a dimensionless formulation is that we know how to define small—it means “much less than 1.” Furthermore, nondimensionalizing the equation reduces the number of parameters by lumping them together into dimensionless groups. This reduction always simplifies the analysis. For an excellent introduction to dimensional analysis, see Lin and Segel (1988).

There are often several ways to nondimensionalize an equation, and the best choice might not be clear at first. Therefore we proceed in a flexible fashion. We define a dimensionless time  $\tau$  by

$$\tau = \frac { t } { T }$$

where T is a characteristic time scale to be chosen later. When T is chosen correctly, the new derivatives  $d \phi / d \tau$  and  $d ^ 2 \phi / d \tau ^ 2$  should be  $O ( 1 ) , i . e . ,$  of order unity. To express these new derivatives in terms of the old ones, we use the chain rule:

$$\dot { \phi } = \frac { d \phi } { d t } = \frac { d \phi } { d \tau } \frac { d \tau } { d t } = \frac { 1 } { T } \frac { d \phi } { d \tau }$$

## and similarly

$$\dot { \phi } = \frac { 1 } { T ^ 2 } \frac { d ^ 2 \phi } { d \tau ^ 2 } .$$

(The easy way to remember these formulas is to formally substitute  $T \tau$  for  $t$ ) Hence (1) becomes

$$\frac { m r } { T ^ 2 } \frac { d ^ 2 \phi } { d \tau ^ 2 } = - \frac { b } { T } \frac { d \phi } { d \tau } - m g \sin \phi + m r \omega ^ 2 \sin \phi \cos \phi .$$

Now since this equation is a balance of forces, we nondimensionalize it by dividing by a force mg. This yields the dimensionless equation

$$\left ( \frac { r } { g T ^ 2 } \right ) \frac { d ^ 2 \phi } { d \tau ^ 2 } = - \left ( \frac { b } { m _ 0 T } \right ) \frac { d \phi } { d \tau } - \sin \phi + \left ( \frac { n v ^ 2 } { s } \right ) \sin \phi \cos \phi .$$

Each of the terms in parentheses is a dimensionless group. We recognize the group  $r \omega ^ { 2 } / g$  in the last term—that’s our old friend  $\gamma$  from earlier in the section.

We are interested in the regime where the left-hand side of (3) is negligible compared to all the other terms, and where all the terms on the right-hand side are of comparable size. Since the derivatives are  $O ( 1 )$  by assumption, and sin  $\phi \approx O ( 1 ) ,$  we see that we need

$$\frac { b } { m g T } \approx O ( 1 ) , \text { a n d } \frac { r } { g T ^ 2 } < < 1 .$$

Copyright © 2016. Taylor & Francis Group. All rights reserved.

The first of these requirements sets the time scale T : a natural choice is

$$T = \frac { b } { m g } .$$

Then the condition  $r / g T ^ { 2 } < < 1$  becomes

 $\frac { r } { g } \left ( \frac { m g } { b } \right ) ^ 2 < 1 .$  (4)

or equivalently,

$$b ^ 2 > > m ^ 2 g r .$$

The condition (4) motivates us to introduce a dimensionless group

$$\varepsilon = \frac { m ^ 2 g r } { b ^ 2 } .$$

- - (5)

## Then (3) becomes

$$\varepsilon \frac { d ^ 2 \phi } { d \tau ^ 2 } = - \frac { d \phi } { d \tau } - \sin \phi + \gamma \sin \phi \cos \phi .$$

As advertised, the dimensionless Equation (6) is simpler than (1): the five parameters  $m , g , r , \omega ,$  and  $b$  have been replaced by two dimensionless groups  $\gamma$  and  $\varepsilon .$  In summary, our dimensional analysis suggests that in the overdamped limit F l 0, (6) should be well approximated by the first-order system

| d d τ φ f () φ | - - - | - - - - | - | (7) |
|----------------|-------|---------|---|-----|
|----------------|-------|---------|---|-----|

where

 $f ( \phi ) = - \sin \phi + \gamma \sin \phi \cos \phi$  −1 sin ( cos ). φγ φ

## A Paradox

Unfortunately, there issomething fundamentally wrong with ouridea ofreplacing a second-order equation by a first-order equation. The trouble is that a second-order equation requires two initial conditions, whereas a first-order equation has only one. In our case, the bead’s motion is determined by its initial position and velocity. These two quantities can be chosen completely independent of each other. But that’s not true for the first-order system: given the initial position, the initial velocity is dictated by the equation  $d \phi / d \tau = f ( \phi )$ . Thus the solution to the first-order system will not, in general, be able to satisfy both initial conditions.

Copyright © 2016. Taylor & Francis Group. All rights reserved.

We seem to have run into a paradox. Is (7) valid in the overdamped limit or not? If it is valid, how can we satisfy the two arbitrary initial conditions demanded by (6)?

The resolution of the paradox requires us to analyze the second-order system (6). We haven’t dealt with second-order systems before—that’s the subject of Chapter 5. But read on if you’re curious; some simple ideas are all we need to finish the problem.

Throughout Chapters 2 and 3, we have exploited the idea that a first-order system xf  () x can be regarded as a vector field on a line. By analogy, the second-order system (6) can be regarded as a vector field on a plane, the so-called phase plane.

The plane is spanned by two axes, one for the angle  $\phi$  and one for the angular velocity dG / dU. To simplify the notation, let

## Ω= ≡ φ φτ ′ dd/

where prime denotes differentiation with respect to U. Then an initial condition for (6) corresponds to a point ( G0 , 80 ) in the phase plane (Figure 3.5.7). As time evolves, the phase point  $( \phi ( t ) , \Omega ( t ) )$  moves around in the phase plane along a  $\boldsymbol { t r a - }$  jectory determined by the solution to (6).

## Ω

( (0), Ω(0 ))

6

Figure 3.5.7

Our goal now is to see what those trajectories actually look like. As before, the key idea is that the differential equation can be interpreted as a vector field on the phase space. To convert (6) into a vector field, we first rewrite it as

Copyright © 2016. Taylor & Francis Group. All rights reserved.

ε φ Ω Ω ′ =− f () .

Along with the definition  $\phi ^ { \prime } = \Omega$  , this yields the  $v e c t o r \boldsymbol { f i e l d }$ 

 $\phi ' = \Omega$  Ω Ω ′ =− 1 ( ( ) ). f φ - (8a) - (8b) -

We interpret the vector (, G′ ′) 8 at the point ( G, 8) as the local velocity of a phase fluid flowing steadily on the plane. Note that the velocity vector now has two components, one in the G-direction and one in the 8-direction. To visualize the trajectories, we just imagine how the phase point would move as it is carried along by the phase fluid.

In general, the pattern of trajectories would be difficult to picture, but the present case is simple because we are only interested in the limit  $\varepsilon \rightarrow 0$ . In this limit,  $a l l$  trajectories slam straight up or down onto the curve C defined by f (\phi) = \Omega, and then slowly ooze along this curve until they reach a fixed point (Figure 3.5.8).

## Q

$$C : f ( \phi ) - \Omega = 0$$

Figure 3.5.8

To arrive at this striking conclusion, let’s do an order-of-magnitude calculation. Suppose that the phase point lies off the curve C. For instance, suppose (\phi,\Omega) lies an  $O ( 1 )$  distance below the curve  $C ,$  i.e.,  $\Omega < f ( \phi )$  and  $f ( \phi ) - \Omega \approx O ( 1 )$ . Then (8b) shows that  $\Omega '$  is enormously positive:  $\Omega ' \approx O ( 1 / \varepsilon ) > > 1$ . Thus the phase point zaps like lightning up to the region where  $f ( \phi ) - \Omega \approx O ( \varepsilon ) .$  In the limit  $\varepsilon \rightarrow 0$  , this region is indistinguishable from C. Once the phase point is on C, it evolves according to \Omega\approx f(\phi); that is, it approximately satisfies the first-order equation  $\phi ^ \prime = f ( \phi ) .$ 

Our conclusion is that a typical trajectory is made of two parts: a rapid initial  $t r a n s i e n t ,$  during which the phase point zaps onto the curve where  $\phi ^ { \prime } = f ( \phi ) ,$  followed by a much slower drift along this curve.

Now we see how the paradox is resolved: The second-order system (6) does behave like the first-order system (7), but only after a rapid initial transient. During this transient, it is  $n o t$  correct to neglect the term  $\varepsilon d ^ { 2 } \phi / d \tau ^ { 2 }$ . The problem with our earlier approach is that we used only a single time scale T = blmg; this time scale is characteristic of the slow drift process, but not of the rapid transient (Exercise 3.5.5).

The difficulty we have encountered here occurs throughout science and engineering. In some limit of interest (here, the limit of strong damping), the term containing the highest order derivative drops out of the governing equation. Then the initial conditions or boundary conditions can’t be satisfied. Such a limit is often called singular. For example, in fluid mechanics, the limit of high Reynolds number is a singular limit; it accounts for the presence of extremely thin “boundary layers” in the flow over airplane wings. In our problem, the rapid transient played the role of a boundary layer—it is a thin layer of time that occurs near the boundary t = 0.

The branch of mathematics that deals with singular limits is called singular perturbation theory. See Jordan and Smith (1987) or Lin and Segel (1988) for an introduction. Another problem with a singular limit will be discussed briefly in Section 7.5.

## 3.6 Imperfect Bifurcations and Catastrophes

As we mentioned earlier, pitchfork bifurcations are common in problems that have a symmetry. For example, in the problem of the bead on a rotating hoop (Section 3.5), there was a perfect symmetry between the left and right sides of the hoop. But in many real-world circumstances, the symmetry is only approximate—an imperfection leads to a slight difference between left and right. We now want to see what happens when such imperfections are present.

For example, consider the system

xh  =+ − rx x3 . (1)

If h = 0, we have the normal form for a supercritical pitchfork bifurcation, and there’s a perfect symmetry between x and x. But this symmetry is broken when h v 0; for this reason we refer to h as an imperfection parameter.

Copyright © 2016. Taylor & Francis Group. All rights reserved.

Equation (1) is a bit harder to analyze than other bifurcation problems we’ve considered previously, because we have two independent parameters to worry about ( h and r ). To keep things straight, we’ll think of r as fixed, and then examine the effects of varying h. The first step is to analyze the fixed points of (1). These can be found explicitly, but we’d have to invoke the messy formula for the roots of a cubic equation. It’s clearer to use a graphical approach, as in Example 3.1.2. We plot the graphs of  $y = r x - x ^ { 3 }$  and  $y = - h$  on the same axes, and look for intersections (Figure 3.6.1). These intersections occur at the fixed points of (1). When r b 0, the cubic is monotonically decreasing, and so it intersects the horizontal line y = h in exactly one point (Figure 3.6.1a). The more interesting case is r 0; then one, two, or three intersections are possible, depending on the value of h (Figure 3.6.1b).

$$y = r x - x ^ 3$$

- y = − h

## |h| > hc(r) |h| = hc(r) |h| < hc(r)

(a) r ≤ 0

(b) r > 0

Figure 3.6.1

The critical case occurs when the horizontal line is just tangent to either the local minimum or maximum of the cubic; then we have a saddle-node bifurcation. To find the values of h at which this bifurcation occurs, note that the cubic has a local maximum when  $\frac { d } { d x } ( r x - x ^ { 3 } ) = r - 3 x ^ { 2 } = 0$ . Hence

$$x _ { \max } = \sqrt { \frac { r } { 3 } } ,$$

and the value of the cubic at the local maximum is

$$r x _ { \max } - ( x _ { \max } ) ^ 3 = \frac { 2 r } { 3 } \sqrt { \frac { r } { 3 } } ,$$

Similarly, the value at the minimum is the negative of this quantity. Hence saddle-node bifurcations occur when  $h = \pm h _ c ( r )$  , where

$$h _ c ( r ) = \frac { 2 r } { 2 } \sqrt { \frac { r } { 3 } } .$$

Copyright © 2016. Taylor & Francis Group. All rights reserved.

Equation (1) has three fixed points for  $| h | < h _ { c } ( r )$  and one fixed point for  $| h | > h _ { c } ( r )$ . To summarize the results so far, we plot the  $\boldsymbol { b i f u r c a t i o n }$  curves  $h = \pm h _ c ( r )$  in the ( r, h ) plane (Figure 3.6.2). Note that the two bifurcation curves meet tangentially at ( r, h ) = (0,0); such a point is called a cusp point. We also label the regions that correspond to different numbers of fixed points. Saddle-node bifurcations occur all along the boundary of the regions, except at the cusp point, where we have a codimension-2 bifurcation. (This fancy terminology essentially means that we have had to tune two parameters, h and r, to achieve this type of bifurcation. Until now, all our bifurcations could be achieved by tuning a single parameter, and were therefore codimension-1 bifurcations.)

1 fixed point

h

 $h _ c ( r )$  3 fixed points

$$- h _ c ( r )$$

0

Figure 3.6.2

Pictures like Figure 3.6.2 will prove very useful in our future work. We will refer to such pictures as stability diagrams. They show the different types of behavior that occur as we move around in parameter space (here, the ( r, h ) plane).

Now let’s present our results in a more familiar way by showing the bifurcation diagram of  $x ^ { * }$  vs.  $r ,$  for fixed  $h$  (Figure 3.6.3).

(a) h = 0

(b) h ≠ 0

Figure 3.6.3

Copyright © 2016. Taylor & Francis Group. All rights reserved.

When h = 0 we have the usual pitchfork diagram (Figure 3.6.3a) but when h v 0, the pitchfork disconnects into two pieces (Figure 3.6.3b). The upper piece consists entirely of stable fixed points, whereas the lower piece has both stable and unstable branches. As we increase r from negative values, there’s no longer a sharp transition at r = 0; the fixed point simply glides smoothly along the upper branch. Furthermore, the lower branch of stable points is not accessible unless we make a fairly large disturbance.

Alternatively, we could plot  $x ^ { * }$  vs.  $h ,$  for fixed  $r$  (Figure 3.6.4).

<span id="page-28-0"></span>

(a) r ≤ 0

(b) r > 0

Figure 3.6.4

When r b 0 there’s one stable fixed point for each h (Figure 3.6.4a). However, when  $r > 0$  there are threefixed points when  $| h | < h _ c ( r ) ,$  and one otherwise (Figure 3.6.4b). In the triple-valued region, the middle branch is unstable and the upper and lower branches are stable. Note that these graphs look like Figure 3.6.1 rotated by 90°.

Figure 3.6.5

Figure 3.6.6

There is one last way to plot the results, which may appeal to you if you like to picture things in three dimensions. This method of presentation contains all of the others as cross sections or projections. If we plot the fixed points  $x ^ *$  above the  $( r , h )$  plane, we get the cusp catastrophe surface shown in Figure 3.6.5. The surface folds over on itself in certain places. The projection of these folds onto the ( r, h ) plane yields the bifurcation curves shown in Figure 3.6.2. A cross section at fixed h yields Figure 3.6.3, and a cross section at fixed r yields Figure 3.6.4.

Copyright © 2016. Taylor & Francis Group. All rights reserved.

The term catastrophe is motivated by the fact that as parameters change, the state of the system can be carried over the edge of the upper surface, after which it drops discontinuously to the lower surface (Figure 3.6.6). This jump could be truly catastrophic for the equilibrium of a bridge or a building. We will see scientific examples of catastrophes in the context of insect outbreaks (Section 3.7) and in the following example from mechanics.

For more about catastrophe theory, see Zeeman (1977) or Poston and Stewart (1978). Incidentally, there was a violent controversy about this subject in the late 1970s. If you like watching fights, have a look at Zahler and Sussman (1977) and Kolata (1977).

<span id="page-29-0"></span>As a simple example of imperfect bifurcation and catastrophe, consider the following mechanical system (Figure 3.6.7).

Figure 3.6.7

A bead of mass m is constrained to slide along a straight wire inclined at an angle  $\theta$  with respect to the horizontal. The mass is attached to a spring of stiffness  $k$  and relaxed length L0 , and is also acted on by gravity. We choose coordinates along the wire so that x = 0 occurs at the point closest to the support point of the spring; let a be the distance between this support point and the wire.

In Exercises 3.5.4 and 3.6.5, you are asked to analyze the equilibrium positions of the bead. But first let’s get some physical intuition. When the wire is horizontal  $( \theta = 0 )$  , there is perfect symmetry between the left and right sides of the wire, and x = 0 is always an equilibrium position. The stability of this equilibrium depends on the relative sizes of  $L _ { 0 }$  and  $a :$  if  $L _ { 0 } < a ,$  the spring is in tension and so the equilibrium should be stable. But if  $L _ { 0 } > a ,$  the spring is compressed and so we expect an unstable equilibrium at x = 0 and a pair of stable equilibria to either side of it. Exercise 3.5.4 deals with this simple case.

The problem becomes more interesting when we tilt the wire  $( \theta \neq 0 ) .$  For small tilting, we expect that there are still three equilibria if  $L _ { 0 } > a$ . However if the tilt becomes too steep, perhaps you can see intuitively that the uphill equilibrium might suddenly disappear, causing the bead to jump catastrophically to the downhill equilibrium. You might even want to build this mechanical system and try it. Exercise 3.6.5 asks you to work through the mathematical details.

Copyright © 2016. Taylor & Francis Group. All rights reserved.

## 3.7 Insect Outbreak

For a biological example of bifurcation and catastrophe, we turn now to a model for the sudden outbreak of an insect called the spruce budworm. This insect is a serious pest in eastern Canada, where it attacks the leaves of the balsam fir tree. When an outbreak occurs, the budworms can defoliate and kill most of the fir trees in the forest in about four years.

Ludwig et al. (1978) proposed and analyzed an elegant model of the interaction between budworms and the forest. They simplified the problem by exploiting a separation of time scales: the budworm population evolves on a fast time scale (they can increase their density fivefold in a year, so they have a characteristic time scale of months), whereas the trees grow and die on a slow time scale (they can completely replace their foliage in about 7–10 years, and their life span in the absence of budworms is 100–150 years.) Thus, as far as the budworm dynamics are concerned, the forest variables may be treated as constants. At the end of the analysis, we will allow the forest variables to drift very slowly—this drift ultimately triggers an outbreak.

## Model

## The proposed model for the budworm population dynamics is

$$\dot { N } = R N \left [ 1 - \frac { N } { K } \right ] - p ( N ) .$$

In the absence of predators, the budworm population N ( t ) is assumed to grow logistically with growth rate R and carrying capacity K. The carrying capacity depends on the amount of foliage left on the trees, and so it is a slowly drifting parameter; at this stage we treat it as fixed.

A p(N ) N The term p ( N ) represents the death rate due to predation, chiefly by birds, and is assumed to have the shape shown in Figure 3.7.1. There is almost no predation when budworms are scarce; the birds seek food elsewhere. However, once the population exceeds a certain critical level N = A, the predation turns on sharply and then

Figure 3.7.1 saturates (the birds are eating as fast as they can). Ludwig et al. (1978) assumed the specific form

$$p ( N ) = \frac { B N ^ 2 } { A ^ 2 + N ^ 2 }$$

## where A, B 0. Thus the full model is

Copyright © 2016. Taylor & Francis Group. All rights reserved.

$$N = R N \left ( 1 - \frac { N } { K } \right ) - \frac { B N ^ 2 } { A ^ 2 + N ^ 2 } .$$

We now have several questions to answer. What do we mean by an “outbreak” in the context of this model? The idea must be that, as parameters drift, the budworm population suddenly jumps from a low to a high level. But what do we

mean by “low” and “high,” and are there solutions with this character? To answer these questions, it is convenient to recast the model into a dimensionless form, as in Section 3.5.

## Dimensionless Formulation

The model (1) has four parameters: R, K, A, and B. As usual, there are various ways to nondimensionalize the system. For example, both A and K have the same dimension as N, and so either N / A or N / K could serve as a dimensionless population level. It often takes some trial and error to find the best choice. In this case, our heuristic will be to scale the equation so that all the dimensionless groups are pushed into the logistic part of the dynamics, with none in the predation part. This turns out to ease the graphical analysis of the fixed points.

To get rid of the parameters in the predation term, we divide (1) by B and then let

x = N / A,

which yields

$$\frac { d } { B } \frac { d x } { d t } = \frac { R } { B } A x \left ( 1 - \frac { A x } { K } \right ) - \frac { x ^ 2 } { 1 + x ^ 2 } .$$

Equation (2) suggests that we should introduce a dimensionless time U and dimensionless groups r and k, as follows:

| U Bt A , r | , RA B | k | A K |
|------------|--------|---|-----|
|------------|--------|---|-----|

Then (2) becomes

$$\frac { d x } { d \tau } = r x \left ( 1 - \frac { x } { k } \right ) - \frac { x ^ 2 } { 1 + x ^ 2 } , \quad ( 3 )$$

Copyright © 2016. Taylor & Francis Group. All rights reserved.

which is our final dimensionless form. Here r and k are the dimensionless growth rate and carrying capacity, respectively.

## Analysis of Fixed Points

Equation (3) has a fixed point at  $x ^ { * } = 0$  ; it is always  $u n s t a b l e$  (Exercise 3.7.1). The intuitive explanation is that the predation is extremely weak for small x, and so the budworm population grows exponentially for x near zero.

The other fixed points of (3) are given by the solutions of

| r ⎜ ⎜ ⎜ ⎛ ⎝ 1 − k x ⎞ ⎠ ⎟ ⎟ ⎟= 1 + x x 2 | - | - (4) |
|------------------------------------------|---|-------|
|------------------------------------------|---|-------|

This equation is easy to analyze graphically—we simply graph the right- and left-hand sides of (4), and look for intersections (Figure 3.7.2). The left-hand side of (4) represents a straight line with x-intercept equal to k and a y-intercept k Figure 3.7.2 x - equal to r, and the right-hand side represents a curve that is independent of the parameters! Hence, as we vary the parameters r and k, the line moves but the curve doesn’t—this convenient property is what motivated our choice of nondimensionalization.

Figure 3.7.2 shows that if k is sufficiently small, there is exactly one intersection for any r 0. However, for large k, we can have one, two, or three intersections, depending on the value of r (Figure 3.7.3). Let’s suppose that there are three intersections a, b, and c. As we decrease r with k fixed, the line rotates counterclockwise about k. Then the fixed points b and c approach each other and eventually coalesce in a saddle-node bifurcation when the line intersects the curve tangentially (dashed line in Figure 3.7.3). After the bifurcation, the only remaining fixed point is  $a$  (in addition to  $x ^ { * } = 0 ,$  of course). Similarly, a and b can collide and annihilate as r is increased. Figure 3.7.3

To determine the stability of the fixed points, we recall that x \* = 0 is unstable, and also observe that the stability type must alternate as we move along the x-axis.

Copyright © 2016. Taylor & Francis Group. All rights reserved.

dx dτ

Hence a is stable, b is unstable, and c is stable. Thus, for r and k in the range corresponding to three positive fixed points, the vector field is qualitatively like that shown in Figure 3.7.4. The smaller stable fixed point a is called the refuge level of the budworm population, while the larger stable point c is the out-

Figure 3.7.4 break level. From the point of view of pest control, one would like to keep the population at a and away from c. The fate of the system is determined by the initial

condition  $x _ 0$  ; an outbreak occurs if and only if  $x _ 0 > b$ . In this sense the unstable equilibrium b plays the role of a threshold.

An outbreak can also be triggered by a saddle-node bifurcation. If the parameters r and k drift in such a way that the fixed point a disappears, then the population will jump suddenly to the outbreak level c. The situation is made worse by the hysteresis effect—even if the parameters are restored to their values before the outbreak, the population will not drop back to the refuge level.

## Calculating the Bifurcation Curves

Now we compute the curves in ( k, r ) space where the system undergoes saddle-node bifurcations. The calculation is somewhat harder than that in Section 3.6: we will not be able to write r explicitly as a function of k, for example. Instead, the bifurcation curves will be written in the parametric form ( k ( x ), r ( x )), where x runs through all positive values. (Please don’t be confused by this traditional terminology—one would call x the “parameter” in these parametric equations, even though r and k are themselves parameters in a different sense.)

As discussed earlier, the condition for a saddle-node bifurcation is that the line  $r ( 1 \, - x / k )$  intersects the curve  $x / ( 1 + x ^ { 2 } )$  tangentially. Thus we require  $b o t h$ 

|     | r ⎜ ⎜ ⎜ ⎛ ⎝ 1 − k x ⎞ ⎠ ⎟ ⎟ ⎟= 1 + x x 2 - |                                                                                                                                                         | - - - | (5) |
|-----|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|-------|-----|
| and |                                            |                                                                                                                                                         |       |     |
|     |                                            | \$\frac { d } { d x } \left [ r \left [ 1 - \frac { x } { k } \right ] = \frac { d } { d x } \left [ \frac { x } { 1 + x ^ 2 } \right ] , \quad ( 6 )\$ | -     |     |

After differentiation, (6) reduces to

 $- \frac { r } { k } = \frac { 1 - x ^ 2 } { ( 1 + x ^ 2 ) ^ 2 } .$  (7) Copyright © 2016. Taylor & Francis Group. All rights reserved.

We substitute this expression for r / k into (5), which allows us to express r solely in terms of x. The result is

Then inserting (8) into (7) yields

| r = () 1 + 2 x x 3 22 | - | (8) |
|-----------------------|---|-----|
|-----------------------|---|-----|

| k = x 2 2 x − 3 1 | - | (9) |
|-------------------|---|-----|
|-------------------|---|-----|

Together (8) and (9) define the bifurcation curves. For each x 1, we plot the corresponding point  $( k ( x ) , r ( x ) )$  in the  $( k , r )$  plane. The resulting curves are shown in Figure 3.7.5. (Exercise 3.7.2 deals with some of the analytical properties of these curves.)

0.8 0. 0 0.3 0.2 0. 0 outbreak ge 10 bistable 20 k 30 40

Figure 3.7.5

The different regions in Figure 3.7.5 are labeled according to the stable fixed points that exist. The refuge level a is the only stable state for low r, and the outbreak level  $c$  is the only stable state for large  $r .$  In the  $\boldsymbol { b i s t a b l e }$  region, both stable states exist.

The stability diagram is very similar to Figure 3.6.2. It too can be regarded as the projection of a cusp catastrophe surface, as schematically illustrated in Figure 3.7.6. You are hereby challenged to graph the surface accurately!

Copyright © 2016. Taylor & Francis Group. All rights reserved.

refuge

Figure 3.7.6

## Comparison with Observations

Now we need to decide on biologically plausible values of the dimensionless groups r = RA / B and k = K / A. A complication is that these parameters may drift

slowly as the condition of the forest changes. According to Ludwig et al. (1978), r increases as the forest grows, while k remains fixed.

They reason as follows: let S denote the average size of the trees, interpreted as the total surface area of the branches in a stand. Then the carrying capacity K should be proportional to the available foliage, so K KS = ′ . Similarly, the half-saturation parameter A in the predation term should be proportional to S; predators such as birds search units of foliage, not acres of forest, and so the relevant quantity Aa must have the dimensions of budworms per unit of branch area. Hence A = AaS and therefore

$$r = \frac { R d ' } { B } S , \quad k = \frac { K ' } { A ' } . \quad ( 1 9 )$$

The experimental observations suggest that for a young forest, typically k x 300 and r 1 / 2 so the parameters lie in the bistable region. The budworm population is kept down by the birds, which find it easy to search the small number of branches per acre. However, as the forest grows, S increases and therefore the point ( k, r ) drifts upward in parameter space toward the outbreak region of Figure 3.7.5. Ludwig et al. (1978) estimate that r x 1 for a fully mature forest, which lies dangerously in the outbreak region. After an outbreak occurs, the fir trees die and the forest is taken over by birch trees. But they are less efficient at using nutrients and eventually the fir trees come back—this recovery takes about 50–100 years (Murray 2002).

We conclude by mentioning some of the approximations in the model presented here. The tree dynamics have been neglected; see Ludwig et al. (1978) for a discussion of this longer time-scale behavior. We’ve also neglected the spatial distribution of budworms and their possible dispersal—see Ludwig et al. (1979) and Murray (2002) for treatments of this aspect of the problem.

## EXERCISES FOR CHAPTER 3

## 3.1 Saddle-Node Bifurcation

Copyright © 2016. Taylor & Francis Group. All rights reserved.

For each of the following exercises, sketch all the qualitatively different vector fields that occur as r is varied. Show that a saddle-node bifurcation occurs at a critical value of r, to be determined. Finally, sketch the bifurcation diagram of fixed points x\* versus r.

3.1.1 xr  =+1 x +x2 3.1.3  $\dot { x } = r + x - \ln ( 1 + x )$ 

3.1.2 xr  =−cosh x 3.1.4  $\dot { x } = r + \frac { 1 } { 2 } x - x / ( 1 + x )$ 

3.1.5 (Unusual bifurcations) In discussing the normal form of the saddle-node bifurcation, we mentioned the assumption that  $a = \partial f / \partial r \Big | _ { ( x ^ * , r ) } = 0$  . To see what

can happen if  $a = \partial f / \partial r \mid _ { ( x ^ * , x ) } \neq 0$  , sketch the vector fields for the following examples, and then plot the fixed points as a function of r.

(a)  $\dot { x } = r ^ 2 - x ^ 2$  (b)  $\dot { x } = r ^ 2 + x ^ 2$ 

## 3.2 Transcritical Bifurcation

For each of the following exercises, sketch all the qualitatively different vector fields that occur as r is varied. Show that a transcritical bifurcation occurs at a critical value of r, to be determined. Finally, sketch the bifurcation diagram of fixed points  $x ^ *$  vs.  $r$ .

3.2.1  $\dot { x } = r x + x ^ 2$ 

3.2.2  $\dot { x } = r x - \ln ( 1 + x )$ 

3.2.3 x x rx  =− −( ) 1 x

3.2.4  $\dot { x } = x ( r - e ^ x )$ 

3.2.5 (Chemical kinetics) Consider the chemical reaction system

| AX + ← ⎯ ⎯ k − 1 k →⎯⎯ 1 2 X | B X + | k ⎯→⎯ C 2 |
|------------------------------|-------|-----------|
|------------------------------|-------|-----------|

This is a generalization of Exercise 2.3.2; the new feature is that X is used up in the production of C .

a) Assuming that both A and B are kept at constant concentrations a and b, show that the law of mass action leads to an equation of the form  $\dot { x } = c _ 1 x - c _ 2 x ^ 2$  , where x is the concentration of X, and c1 and c2 are constants to be determined.  
b) Show that  $x ^ { * } = 0$  is stable when  $k _ { , } b > k _ { 1 } a ,$  and explain why this makes sense chemically.

## 3.3 Laser Threshold

3.3.1 (An improved model of a laser) In the simple laser model considered in Section 3.3, we wrote an algebraic equation relating N, the number of excited atoms, to n, the number of laser photons. In more realistic models, this would be replaced by a differential equation. For instance, Milonni and Eberly (1988) show that after certain reasonable approximations, quantum mechanics leads to the system

$$\dot { n } = G n N - k n$$

$$\dot { N } = - G n N - f N + p .$$

Copyright © 2016. Taylor & Francis Group. All rights reserved.

Here G is the gain coefficient for stimulated emission, k is the decay rate due to loss of photons by mirror transmission, scattering, etc., f is the decay rate for spontaneous emission, and p is the pump strength. All parameters are positive, except p, which can have either sign.

This two-dimensional system will be analyzed in Exercise 8.1.13. For now, let’s convert it to a one-dimensional system, as follows.

a) Suppose that N relaxes much more rapidly than n. Then we may make the quasi-static approximation  $\dot { N } \approx 0$ . Given this approximation, express  $N ( t )$  in terms of n ( t ) and derive a first-order system for n. (This procedure is often called adiabatic elimination, and one says that the evolution of N ( t ) is slaved to that of n ( t ). See Haken (1983).)  
b) Show that  $n ^ { * } = 0$  becomes unstable for  $p > p _ { c } ,$  where  $p _ { c }$  is to be determined.  
c) What type of bifurcation occurs at the laser threshold  $p _ { c }$  ?  
d) (Hard question) For what range of parameters is it valid to make the approximation used in (a)?

3.3.2 (Maxwell-Bloch equations) The Maxwell-Bloch equations provide an even more sophisticated model for a laser. These equations describe the dynamics of the electric field E, the mean polarization P of the atoms, and the population inversion D:

$$\dot { E } = \kappa ( P - E )
\dot { P } = \gamma _ 1 ( E D - P )
\dot { D } = \gamma _ 2 ( \lambda + 1 - D - \lambda E P )$$

where  $\kappa$  is the decay rate in the laser cavity due to beam transmission,  $\gamma _ { 1 }$  and  $\gamma _ { 2 }$  are decay rates of the atomic polarization and population inversion, respectively, and l is a pumping energy parameter. The parameter l may be positive, negative, or zero; all the other parameters are positive.

These equations are similar to the Lorenz equations and can exhibit chaotic behavior (Haken 1983, Weiss and Vilaseca 1991). However, many practical lasers do not operate in the chaotic regime. In the simplest case  $\gamma _ { 1 } , \gamma _ { 2 } > > \kappa$  ; then  $P$  and D relax rapidly to steady values, and hence may be adiabatically eliminated, as follows.

Copyright © 2016. Taylor & Francis Group. All rights reserved.

a) Assuming  $\dot { P } \approx 0 , ~ ~ D \approx 0 , ~ \mathrm { e x p r e s s } P$  and  $D$  in terms of  $E ,$  and thereby derive a first-order equation for the evolution of E.  
b) Find all the fixed points of the equation for E .  
c) Draw the bifurcation diagram of  $E ^ { * }$  vs.  $\lambda .$  (Be sure to distinguish between stable and unstable branches.)

## 3.4 Pitchfork Bifurcation

In the following exercises, sketch all the qualitatively different vector fields that occur as r is varied. Show that a pitchfork bifurcation occurs at a critical value of r (to be determined) and classify the bifurcation as supercritical or subcritical. Finally, sketch the bifurcation diagram of x \* vs. r.

3.4.3 x = rx-4x3

3.4.4  $\dot { x } = x + \frac { r x } { 1 + x x ^ 2 }$ 

The next exercises are designed to test your ability to distinguish among the various types of bifurcations—it’s easy to confuse them! In each case, find the values of r at which bifurcations occur, and classify those as saddle-node, transcritical, supercritical pitchfork, or subcritical pitchfork. Finally, sketch the bifurcation diagram of fixed points  $x ^ { * }$  vs.  $r .$ 

3.4.5 x=r-3x^2\$

346X

3.4.7  $\dot { x } = 5 - r e ^ { - x ^ 2 }$ 

3.4.8  $\dot { x } = r x - \frac { x } { 1 + x ^ 2 }$ 

3.4.9  $\dot { x } = x + \tan ( r x )$  \$34.x \$

3.4.11 (An interesting bifurcation diagram) Consider the system \$\dot{x = rx – sin x.  
a) For the case r = 0, find and classify all the fixed points, and sketch the vector field.  
b) Show that when \$r > 1, there is only one fixed point. What kind of fixed point is it?  
c) As  $r$  decreases from  $\infty$  to 0, classify  $a l l$  the bifurcations that occur.  
d) For 0 < r << 1, find an approximate formula for values of r at which bifurcations occur.  
e) Now classify all the bifurcations that occur as r decreases from 0 to -\infty.  
f) Plot the bifurcation diagram for  $- \infty < r < \infty$  , and indicate the stability of the various branches of fixed points.

3.4.12 (“Quadfurcation”) With tongue in cheek, we pointed out that the pitchfork bifurcation could be called a “trifurcation,” since three branches of fixed points appear for r > 0. Can you construct an example of a “quadfurcation,” in which  $\dot { x } = f ( x , r )$  has no fixed points for  $r < 0$  and four branches of fixed points for \$r > 0? Extend your results to the case of an arbitrary number of branches, if possible.

3.4.13 (Computer work on bifurcation diagrams) For the vector fields below, use a computer to obtain a quantitatively accurate plot of the values of x^\* vs. r, where 0\leq r\leq3. In each case, there’s an easy way to do this, and a harder way using the Newton-Raphson method.

a)  $\dot { x } = r - x - e ^ { - x }$ 

b) b)  $\dot { x } = 1 - x - e ^ { - r x }$ 

3.4.14 (Subcritical pitchfork) Consider the system {x} = rx +x^{3 -x^{3 , which exhibits a subcritical pitchfork bifurcation.

a) Find algebraic expressions for all the fixed points as r varies.  
b) Sketch the vector fields as r varies. Be sure to indicate all the fixed points and their stability.  
c) Calculate rs , the parameter value at which the nonzero fixed points are born in a saddle-node bifurcation.

3.4.15 (First-order phase transition) Consider the potential V ( x ) for the system  $\dot { x } = r x + x ^ { 3 } - x ^ { 5 } .$  Calculate  $r _ { c } ,$  where  $r _ { c }$  is defined by the condition that  $V$  has three equally deep wells, i.e., the values of V at the three local minima are equal.

(Note: In equilibrium statistical mechanics, one says that a first-order phase transition occurs at  $r = r _ c$ . For this value of r, there is equal probability of finding the system in the state corresponding to any of the three minima. The freezing of water into ice is the most familiar example of a first-order phase transition.) 3.4.16 (Potentials) In parts (a)(c), let V ( x ) be the potential, in the sense that x dV dx  =− . Sketch the potential as a function of r. Be sure to show all the qualitatively different cases, including bifurcation values of r.

a) (Saddle-node)  $\dot { x } = r - x ^ { 2 }$ 

b) (Transcritical)  $\dot { x } = r x - x ^ 2$ 

c) (Subcritical pitchfork)  $\dot { x } = r x + x ^ { 3 } - x ^ { 5 }$ 

## 3.5 Overdamped Bead on a Rotating Hoop

3.5.1 Consider the bead on the rotating hoop discussed in Section 3.5. Explain in physical terms why the bead cannot have an equilibrium position with  $\phi > \pi / 2$ . 3.5.2 Do the linear stability analysis for all the fixed points for Equation (3.5.7), and confirm that Figure 3.5.6 is correct.

3.5.3 Show that Equation (3.5.7) reduces to  $\frac { d \phi } { d \tau } = A \phi - B \phi ^ 3 + O ( \phi ^ 5 )$  near  $\phi = 0$ . Find  $A$  and  $B$ .

3.5.4 (Bead on a horizontal wire) A bead of mass m is constrained to slide along a straight horizontal wire. A spring of relaxed length  $L _ { 0 }$  and spring constant  $k$  is attached to the mass and to a support point a distance h from the wire (Figure 1).

Copyright © 2016. Taylor & Francis Group. All rights reserved.

a) Write Newton’s law for the motion of the bead.  
b) Find all possible equilibria, i.e., fixed points, as functions of k, h, m, b, and L0 .  
c) Suppose m = 0. Classify the stability of all the fixed points, and draw a bifurcation diagram.  
d) If m v 0, how small does m have to be to be considered negligible? In what sense is it negligible?

3.5.5 (Time scale for the rapid transient) While considering the bead on the rotating hoop, we used phase plane analysis to show that the equation

$$\varepsilon \frac { d ^ 2 \phi } { d \tau ^ 2 } + \frac { d \phi } { d \tau ^ 2 } = f ( \phi )$$

has solutions that rapidly relax to the curve where  $\frac { d \phi } { d \tau } = f ( \phi )$ .  
a) Estimate the time scale  $T _ { \text { f a s t } }$  for this rapid transient in terms of  $\varepsilon$ , and then express  $T _ { \text { f a s t } }$  in terms of the original dimensional quantities  $m , g , r , \omega$  , and  $b$ .  
b) Rescale the original differential equation, using  $T _ { \mathrm { f a s t } }$  as the characteristic time scale, instead of  $T _ { \text { s l o w } } = b / m g$ . Which terms in the equation are negligible on this time scale?  
c) Show that  $T _ { \mathrm { f a s t } } < < T _ { \mathrm { s l o w } }$  if  $\varepsilon < < 1$ . (In this sense, the time scales  $T _ { \mathrm { f a s t } }$  and  $T _ { \mathrm { s o w } }$  are widely separated.)

## 3.5.6 (A model problem about singular limits) Consider the linear differential equation

$$\varepsilon \dot { x } + \dot { x } + x = 0 ,$$

subject to the initial conditions x (0) = 1, x() 00 .  
a) Solve the problem analytically for all  $\varepsilon > 0$ .  
b) Now suppose F 1. Show that there are two widely separated time scales in the problem, and estimate them in terms of F.  
c) Graph the solution  $x ( t )$  for  $\varepsilon < < 1$  , and indicate the two time scales on the graph.  
d) What do you conclude about the validity of replacing  $\varepsilon \ddot { x } + \dot { x } + x = 0$  with its singular limit  $\dot { x } + x = 0$  ?  
e) Give two physical analogs of this problem, one involving a mechanical system, and another involving an electrical circuit. In each case, find the dimensionless combination of parameters corresponding to F, and state the physical meaning of the limit  $\varepsilon < <$  1.

3.5.7 (Nondimensionalizing the logistic equation) Consider the logistic equation  $\dot { N } = r N ( 1 - N$  /  $K )$  , with initial condition  $N ( 0 ) = N _ { 0 }$ .

a) This system has three dimensional parameters  $r , K ,$  and  $N _ { 0 }$ . Find the dimensions of each of these parameters.  
b) Show that the system can be rewritten in the dimensionless form

$$\frac { d x } { d \tau } = x ( 1 - x ) , \quad x ( 0 ) = x _ 0$$

for appropriate choices of the dimensionless variables  $x , x _ 0$ , and  $\tau$ .  
c) Find a different nondimensionalization in terms of variables  $u$  and  $\tau ,$  where  $u$  is chosen such that the initial condition is always  $u _ 0 = 1$ .  
d) Can you think of any advantage of one nondimensionalization over the other? 3.5.8 (Nondimensionalizing the subcritical pitchfork) The first-order system  $\dot { u } = a u + b u ^ 3 - c u ^ 5$  , where  $b , \, c > 0$  , has a subcritical pitchfork bifurcation at a = 0. Show that this equation can be rewritten as

$$\frac { d x } { d x } = r x + x ^ 3 - x ^ 5$$

where  $x = u / U , \tau = t / T ,$  and  $U , T ,$  and  $r$  are to be determined in terms of  $a , b ,$  and  $c .$ 

## 3.6 Imperfect Bifurcations and Catastrophes

3.6.1 (Warm-up question about imperfect bifurcation) Does Figure 3.6.3b correspond to h 0 or to h 0?

 $\mathbf { 3 . 6 . 2 } \qquad$  (Imperfect transcritical bifurcation) Consider the system  $\dot { x } = h + r x - x ^ 2$ . When h = 0, this system undergoes a transcritical bifurcation at r = 0. Our goal is to see how the bifurcation diagram of  $x ^ { * }$  vs.  $r$  is affected by the imperfection parameter h.

a) Plot the bifurcation diagram for  $\dot { x } = h + r x - x ^ 2$  , for  $h < 0 , h = 0$ , and  $h > 0$ .  
b) Sketch the regions in the ( r, h ) plane that correspond to qualitatively different vector fields, and identify the bifurcations that occur on the boundaries of those regions.  
c) Plot the potential V ( x ) corresponding to all the different regions in the ( r, h ) plane.

3.6.3 (A perturbation to the supercritical pitchfork) Consider the system  $\dot { x } = r x + a x ^ 2 - x ^ 3$  , where  $- \infty < a < \infty$ . When  $a = 0$  , we have the normal form for the supercritical pitchfork. The goal of this exercise is to study the effects of the new parameter a.

a) For each  $a ,$  there is a bifurcation diagram of  $x ^ { * }$  vs.  $r .$  As  $a$  varies, these bifurcation diagrams can undergo qualitative changes. Sketch all the qualitatively different bifurcation diagrams that can be obtained by varying a.

b) Summarize your results by plotting the regions in the ( r, a ) plane that correspond to qualitatively different classes of vector fields. Bifurcations occur on the boundaries of these regions; identify the types of bifurcations that occur. 3.6.4 (Imperfect saddle-node) What happens if you add a small imperfection to a system that has a saddle-node bifurcation?

3.6.5 (Mechanical example of imperfect bifurcation and catastrophe) Consider the bead on a tilted wire discussed at the end of Section 3.6.  
a) Show that the equilibrium positions of the bead satisfy

$$m g \sin \theta = k x \left [ 1 - \frac { L _ 0 } { \sqrt { x ^ 2 + a ^ 2 } } \right ] .$$

b) Show that this equilibrium equation can be written in dimensionless form as

$$1 - \frac { h } { u } = \frac { R } { \sqrt { 1 + u ^ 2 } }$$

for appropriate choices of R, h, and u.  
c) Give a graphical analysis of the dimensionless equation for the cases R 1 and R  
1. How many equilibria can exist in each case?  
d) Let  $r = R - 1$ . Show that the equilibrium equation reduces to  $h + r u - \frac 1 2 u ^ 3 \approx 0$  for small r, h, and u.  
e) Find an approximate formula for the saddle-node bifurcation curves in the limit of small r, h, and u.  
f) Show that the exact equations for the bifurcation curves can be written in parametric form as

$$h ( u ) = - u ^ 3 , \qquad R ( u ) = ( 1 + u ^ 2 ) ^ { 3 / 2 } ,$$

where  $- \infty < u < \infty .$  (Hint: You may want to look at Section 3.7.) Check that this result reduces to the approximate result in part (d). g) Give a numerically accurate plot of the bifurcation curves in the ( r, h ) plane. h) Interpret your results physically, in terms of the original dimensional variables. 3.6.6 (Patterns in fluids) Ahlers (1989) gives a fascinating review of experiments on one-dimensional patterns in fluid systems. In many cases, the patterns first emerge via supercritical or subcritical pitchfork bifurcations from a spatially uniform state. Near the bifurcation, the dynamics of the amplitude of the patterns are given approximately by  $\ \tau A = \varepsilon A - g A ^ { 3 } \,$  in the supercritical case, or  $\tau \dot { A } = \varepsilon A - g A ^ { 3 } - k A ^ { 5 } \,$  in the subcritical case. Here  $A ( t )$  is the amplitude,  $\tau$  is a typical time scale, and F is a small dimensionless parameter that measures the distance from the bifurcation. The parameter g 0 in the supercritical case,

whereas g 0 and k 0 in the subcritical case. (In this context, the equation τε A A gA =− 3 is often called the Landau equation.)  
a) Dubois and Bergé (1978) studied the supercritical bifurcation that arises in Rayleigh-Bénard convection, and showed experimentally that the steadystate amplitude depended on  $\varepsilon$  according to the power law  $A ^ { * } \propto \varepsilon ^ { \beta }$  , where  $\beta = 0 . 5 0 \pm 0 . 0 1 .$  What does the Landau equation predict?  
b) The equation  $\tau A = \varepsilon A - g A ^ 3 - k A ^ 5$  is said to undergo a tricritical bifurcation when g = 0; this case is the borderline between supercritical and subcritical bifurcations. Find the relation between  $A ^ { * }$  and  $\varepsilon$  when  $g = 0 .$   
c) In experiments on Taylor–Couette vortex flow, Aitta et al. (1985) were able to change the parameter g continuously from positive to negative by varying the aspect ratio of their experimental set-up. Assuming that the equation is modified to  $\, \tau \dot { A } = h + \varepsilon A - g A ^ { 3 } - k A ^ { 5 } \, , \,$  where  $h > 0$  is a slight imperfection, sketch the bifurcation diagram of  $A ^ { * }$  vs.  $\varepsilon$  in the three cases  $g > 0 , \, g = 0 ,$  and  $g < 0$  . Then look up the actual data in Aitta et al. (1985, Figure 2) or see Ahlers (1989, Figure 15).  
d) In the experiments of part (c), the amplitude A ( t) was found to evolve toward a steady state in the manner shown in Figure 2 (redrawn from Ahlers (1989), Figure 18). The results are for the imperfect subcritical case g 0, h v 0. In the experiments, the parameter  $\varepsilon$  was switched at  $t = 0$  from a negative value to a positive value  $\varepsilon _ { f } .$  In Figure 2,  $\varepsilon _ { f }$  increases from the bottom to the top.

large f ε

small  $\varepsilon _ f$ 

Figure 2

Copyright © 2016. Taylor & Francis Group. All rights reserved.

Explain intuitively why the curves have this strange shape. Why do the curves for large  $\varepsilon _ { f }$  go almost straight up to their steady state, whereas the curves for small  $\varepsilon _ { f }$  rise to a plateau before increasing sharply to their final level? (Hint: Graph Avs.  $A$  for different  $\varepsilon _ { f }$ .)

3.6.7 (Simple model of a magnet) A magnet can be modeled as an enormous collection of electronic spins. In the simplest model, known as the Ising model, the spins can point only up or down, and are assigned the values  $S _ i = \pm \mathrm { l }$  , for i = 1, … , N 1. For quantum mechanical reasons, the spins like to point in the

## An important macroscopic property of the magnet is its average spin or magnetization

$$m = \left | \frac { 1 } { N } \sum _ { i = 1 } ^ N S \right | .$$

At high temperature the spins point in random directions and so m x 0; the material is in the  $p a r a m a g n e t i c$  state. As the temperature is lowered,  $m$  remains near zero until a critical temperature Tc is reached. Then a phase transition occurs and the material spontaneously magnetizes. Now m 0; we have a ferromagnet.

But the symmetry between up and down spins means that there are two possible ferromagnetic states. This symmetry can be broken by applying an external magnetic field h, which favors either the up or down direction. Then, in an approximation called mean-field theory, the equation governing the equilibrium value of m is

$$h = T \operatorname { t a n h } ^ { - 1 } m - J n m$$

where J and n are constants; J 0 is the ferromagnetic coupling strength and n is the number of neighbors of each spin (Ma 1985, p. 459).  
a) Analyze the solutions  $m ^ { * }$  of  $h = T$  tanh  $^ { - 1 } m - J n m$ , using a graphical approach.  
b) For the special case  $h = 0 ,$  find the critical temperature  $T _ { i }$  at which a phase transition occurs.

## 3.7 Insect Outbreak

3.7.1 (Warm-up question about insect outbreak model) Show that the fixed point x \* = 0 is always unstable for Equation (3.7.3).

3.7.2 (Bifurcation curves for insect outbreak model)  
a) Using Equations (3.7.8) and (3.7.9), sketch r ( x ) and k ( x ) vs. x. Determine the limiting behavior of  $r ( x )$  and  $k ( x )$  as  $x \rightarrow 1$  and  $x \rightarrow \infty$ .  
b) Find the exact values of r, k, and x at the cusp point shown in Figure 3.7.5.

Copyright © 2016. Taylor & Francis Group. All rights reserved.

3.7.3 (A model of a fishery) The equation  $\dot { N } = r N \left ( 1 - \frac { N } { K } \right ) - H$  provides an extremely simple model of a fishery. In the absence of fishing, the population is assumed to grow logistically. The effects of fishing are modeled by the term H, which says that fish are caught or “harvested” at a constant rate H 0, independent of their population N. (This assumes that the fishermen aren’t worried about fishing the population dry—they simply catch the same number of fish every day.) a) Show that the system can be rewritten in dimensionless form as

$$\frac { d x } { d x } = x ( 1 - x ) - h ,$$

for suitably defined dimensionless quantities x, U, and h.  
b) Plot the vector field for different values of h.  
c) Show that a bifurcation occurs at a certain value hc , and classify this bifurcation.  
d) Discuss the long-term behavior of the fish population for  $h < h _ { c }$  and  $h > h _ { c }$  , and give the biological interpretation in each case.

There’s something silly about this model—the population can become negative! A better model would have a fixed point at zero population for all values of H. See the next exercise for such an improvement.

3.7.4 (Improved model of a fishery) A refinement of the model in the last exercise is

$$\dot { N } = r N \left ( 1 - \frac { N } { K } \right ) - H \frac { N } { A + N }$$

where H 0 and A 0. This model is more realistic in two respects: it has a fixed point at N = 0 for all values of the parameters, and the rate at which fish are caught decreases with N. This is plausible—when fewer fish are available, it is harder to find them and so the daily catch drops.

a) Give a biological interpretation of the parameter A; what does it measure?  
b) Show that the system can be rewritten in dimensionless form as

$$\frac { d x } { d \tau } = x ( 1 - x ) - h \frac { x } { a + x } ,$$

for suitably defined dimensionless quantities x, U, a, and h.  
c) Show that the system can have one, two, or three fixed points, depending on the values of a and h. Classify the stability of the fixed points in each case.  
d) Analyze the dynamics near x = 0 and show that a bifurcation occurs when h = a. What type of bifurcation is it?  
e) Show that another bifurcation occurs when  $h = { \frac { 1 } { 4 } } ( a + 1 ) ^ 2$  , for  $a < a _ c$  , where  $a _ c$  is to be determined. Classify this bifurcation.  
f) Plot the stability diagram of the system in ( a, h ) parameter space. Can hysteresis occur in any of the stability regions?

3.7.5 (A biochemical switch) Zebra stripes and butterfly wing patterns are two of the most spectacular examples of biological pattern formation. Explaining the development of these patterns is one of the outstanding problems of biology; see Murray (2003) for an excellent review.

Copyright © 2016. Taylor & Francis Group. All rights reserved.

As one ingredient in a model of pattern formation, Lewis et al. (1977) considered a simple example of a biochemical switch, in which a gene G is activated by a biochemical signal substance S. For example, the gene may normally be inactive but can be “switched on” to produce a pigment or other gene product when the

concentration of S exceeds a certain threshold. Let g ( t ) denote the concentration of the gene product, and assume that the concentration  $s _ { 0 }$  of  $S$  is fixed. The model is

## g ks k g  kg kg = −+ + 10 2 4 22 3 2

where the  $k$  s are positive constants. The production of  $g$  is stimulated by  $s _ { 0 }$  at a rate k1 , and by an autocatalytic or positive feedback process (the nonlinear term). There is also a linear degradation of g at a rate k2 .

a) Show that the system can be put in the dimensionless form

$$\frac { d x } { d \tau } = s - r x + \frac { x ^ 2 } { 1 + x ^ 2 }$$

where r 0 and s p 0 are dimensionless groups.

b) Show that if  $s = 0 ,$  there are two positive fixed points  $x ^ { * }$  if  $r < r _ { c }$  , where  $r _ { c }$  is to be determined.  
c) Assume that initially there is no gene product, i.e., g (0) = 0, and suppose s is slowly increased from zero (the activating signal is turned on); what happens to g ( t ) ? What happens if s then goes back to zero? Does the gene turn off again?  
d) Find parametric equations for the bifurcation curves in ( r, s ) space, and classify the bifurcations that occur.  
e) Use the computer to give a quantitatively accurate plot of the stability diagram in ( r, s ) space.

For further discussion of this model, see Lewis et al. (1977); Edelstein–Keshet (1988), Section 7.5; or Murray (2002), Chapter 6.

3.7.6 (Model of an epidemic) In pioneering work in epidemiology, Kermack and McKendrick (1927) proposed the following simple model for the evolution of an epidemic. Suppose that the population can be divided into three classes:  $x ( t ) =$  number of healthy people;  $y ( t ) =$  number of sick people;  $z ( t ) =$  number of dead people. Assume that the total population remains constant in size, except for deaths due to the epidemic. (That is, the epidemic evolves so rapidly that we can ignore the slower changes in the populations due to births, emigration, or deaths by other causes.)

Copyright © 2016. Taylor & Francis Group. All rights reserved.

Then the model is

$$\dot { x } = - k x y
\dot { y } = k x y - l y
\dot { z } = l y$$

(i) Healthy people get sick at a rate proportional to the product of x and y. This would be true if healthy and sick people encounter each other at a rate proportional to their numbers, and if there were a constant probability that each such encounter would lead to transmission of the disease. (ii) Sick people die at a constant rate l.

The goal of this exercise is to reduce the model, which is a third-order system, to a first-order system that can analyzed by our methods. (In Chapter 6 we will see a simpler analysis.)

a) Show that x y z = N, where N is constant.

b) Use the  $\dot { x }$  and  $\dot { z }$  equation to show that  $\ x ( t ) = x _ 0 \exp ( - k z ( t ) / l )$  , where  $x _ 0 = x ( 0 ) .$   
c) Show that  $z$  satisfies the first-order equation  $\dot { z } = l [ N - z - x _ { 0 } \exp ( - k z / l ) ]$ .  
d) Show that this equation can be nondimensionalized to

$$\frac { d u } { d x } = a - b u - e ^ { - a }$$

by an appropriate rescaling.

e) Show that a p 1 and b 0.

f) Determine the number of fixed points  $u ^ { * }$  and classify their stability.  
g) Show that the maximum of  $\dot { u } ( t )$  occurs at the same time as the maximum of both  $\dot { z } ( t )$  and  $y ( t ) .$  (This time is called the  $\boldsymbol { p e a k }$  of the epidemic, denoted  $t _ { \mathrm { { p e a k } } } .$  At this time, there are more sick people and a higher daily death rate than at any other time.)  
h) Show that if  $b < 1 ,$  then  $\dot { u } ( t )$  is increasing at  $t = 0$  and reaches its maximum at some time  $t _ { \mathrm { p e a k } } > 0$ . Thus things get worse before they get better. (The term epidemic is reserved for this case.) Show that ut () eventually decreases to 0.  
i) On the other hand, show that  $t _ { \mathrm { p e a k } } = 0$  if  $b > 1 .$  (Hence no epidemic occurs if b 1.)  
j) The condition b = 1 is the threshold condition for an epidemic to occur. Can you give a biological interpretation of this condition?  
k) Kermack and McKendrick showed that their model gave a good fit to data from the Bombay plague of 1906. How would you improve the model to make it more appropriate for AIDS? Which assumptions need revising?

For an introduction to models of epidemics, see Murray (2002), Chapter 10, or Edelstein–Keshet (1988). Models of AIDS are discussed by Murray (2002) and May and Anderson (1987). An excellent review and commentary on the Kermack– McKendrick papers is given by Anderson (1991).

3.7.7 (Hysteretic activation) Consider a protein that activates its own transcription in a positive feedback loop, while its promoter has a certain level of basal expression:

$$\dot { p } = \alpha + \frac { \beta p ^ 2 } { K ^ 2 + p ^ 2 } - \delta p .$$

Here  $\alpha$  is the basal transcription rate,  $\beta$  is the maximal transcription rate,  $K$  is the activation coefficient, and  $\delta$  is the decay rate of the protein. To ease the analysis, assume that n is large ( n 1).

What simple shape does it approach as  $n \rightarrow \infty$  ?

a) Sketch the graph of the nonlinear function  $g ( p ) = \beta p ^ n / ( K ^ n + p ^ n )$  for  $n > > 1$ .  
b) The right hand side of the equation for  $\dot { p }$  can be rewritten as  $\textit { g } ( p ) - h ( p ) \, ,$  where  $h ( p ) = \delta p - \alpha \, .$  Use this decomposition to plot the phase portrait for the system for the following three cases: (i)  $\delta K - \alpha > \beta$  , (ii)  $\delta K - \alpha = \beta / 2$  , and (iii)  $\delta K - \alpha < 0$  .  
c) From now on, assume  $\delta K > \beta$  . Plot the bifurcation diagram for the system. Be sure to indicate clearly how the location and stability of the fixed points  $p ^ { * }$  vary with respect to B .  
d) Discuss how the level of protein  $p$  behaves if  $\alpha$  is very slowly increased from  $\alpha = 0$  to  $\alpha > \delta K$  , and then very slowly decreased back to  $\alpha = 0$  . Show that such a pulsed stimulation leads to hysteresis.

3.7.8 (Irreversible response to a transient stimulus) Many types of molecules within cells can be turned on and off by adding phosphate groups to them, a process known as phosphorylation. The addition of the phosphate group changes the conformation of the molecule to which it is bound, in effect flipping a switch and thereby altering the molecule’s activity. This is one of the most common ways that cells control a diverse array of important processes, ranging from enzyme activity to cellular reproduction, movement, signaling, and metabolism. The reverse reaction, in which a phosphate group is removed, is called dephosphorylation. For further information, see Hardie (1999) and Alon (2006).

To illustrate how a cell’s fate can be determined irreversibly by a transient stimulus, Xiong and Ferrell (2003) considered a model of a phosphorylation/dephosphorylation cycle in which phosphorylation is induced in two different ways: by a stimulus signal S, and by the phosphorylated protein itself via a positive feedback loop. Assuming that the latter process is cooperative, the dynamics of the phosphorylated protein are governed by

## A k SA  A KA pp kA p = + n dp + C − . n n

Here A is the concentration of the unphosphorylated protein and Ap is the concentration of the phosphorylated protein. We’ll assume that the total protein concentration,  $A _ T = A + A _ p$  , is constant. In the model,  $k _ p$  is the activation (phosphorylation) rate and  $k _ { d }$  is the inactivation (dephosphorylation) rate. For simplicity, we’ll consider the convenient special case  $\ n > > 1 , \ K = A _ { T } / 2$  , and  $\beta = k _ { d } A _ { T } \, .$ 

a) Nondimensionalize the system by rewriting it in terms of the dimensionless quantities  $x = A _ p / K$  ,  $\tau = k _ d t$  ,  $s = k _ p S / k _ d$  , and  $b = \beta / ( k _ d K )$ .  
b) Assume first that there is no stimulus so s 0 . Plot the phase portrait of the system.  
c) Plot all the qualitatively different phase portraits that can occur for a constant stimulus s 0 .  
d) Taking into account the behavior of the fixed points that you calculated in part (b), plot the bifurcation diagram of the system for increasing stimulus s.  
e) Show that the system is irreversible in the following sense: if the cell starts with no phosphorylated proteins and no stimulus, then the protein activates if a sufficiently large stimulus is applied—but it does not deactivate if s is later decreased back to 0.  
f) Repeat the analysis above, but this time for a value of  $\beta < < k _ d A _ T$  . What happens with the reversibility in this case?
