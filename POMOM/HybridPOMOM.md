

## Problem Statement and Motivation

* Full wave methods are accurate, but slow
    - Direct discretization of Maxwell's equations
    - N ~ 1/\lambda^2 mesh elements
    - Runtime O(N^1.5 log N)
    - Imperfectly parallelizable
* Asymptotic methods are approximate, but fast
    - Work for "large" and "smooth" scatterers
    - N ~ 1/\lambda^2 rays
    - Runtime O(N)
    - Perfectly parallelizable
* Want to handle large & smooth regions with asymptotics and others with full wave e.g.
    - A ray-tracing method with accuracy enhanced by full wave
    - A MOM method with speed enhanced by asymptotics
        - This is the chosen method
* Need consistent mathematical framework to join the methods
    - Asymptotics historically "intuitive" or "hand-wavy"


## MOM, PO, IPO

* MFIE, PO-SBR (and IPO) compute the same currents
    - More or less approximately
    - Assumptions and approximations are formalized in this presentation
* High frequency physics effects are
    - Surface currents' sphere of influence is sparsified
    - Surfaces become impenetrable
* IPO exists halfway between MOM and PO-SBR
    - Tweaking/building on IPO produces a hybrid can be easily adapted from a MOM code


## Intro to MOM

* L(J) = B
* L(f_j)a_j = B
* `<f_i,L(f_j)>a_j = <f_i,B>`
* define 'source' and 'field'

## Intro to POSBR

* Initial shoot
* Compute hit currents
* Compute scattered polarization and direction
* Repeat


## Derivation of PO-SBR from MFIE

* MFIE is 2n\times H = J - 2n\times \int_\Omega J\times\nabla G
    - note sphere of influence
    - note penetrability
* Break into regions: 2n\times H = J - \sum_n 2n\times \int_\Omega_n J\times\nabla G
* Approximate integrals
    * Assume regions are flat: n\times( J\times R ) = 0 => 2n\times H = J
* Assume currents are plane waves J(x) = Jexp( -jkv\cdot x )
* Apply stationary phase approximation (and far field)
    - \int_\Omega_n J\times \nabla G \approx ...
* Apply visibility based on ray paths
    - [sparsified equation]
    - flat neighborhood property: m \notin V_m
    - Incident and transmitted rays cancel
* Solve iteratively
* Include diagrams x 3


### More digestable presentation

* MFIE problem is 2n\times H = J - 2n\times L(J)
* Can be broken up as 2n\times H + \sum_j 2n\times L(J_j) = J_i - 2n\times L(J_i)
* Assuming each subdomain is flat: 2n\times H + \sum_j 2n\times L(J_j) = J_i
* Assuming the current is a high-frequency plane wave over the subdomain: Radiates in a single direction according to Snell's law
    - via Stationary Phase approximation
* Suggests the following algorithm
    1. Compute initial currents
    2. Radiate those only to visible subdomains
    3. Compute new currents
    4. Repeat


## Hybrid methods

* Break domain into asymptotic and full wave subdomains
* Asymptotic subdomains reflect all radiation outward
* Can be expressed with the same MFIE-MOM matrix, only sparsified
* Solve iteratively or directly
* Diagram TODO




## Old slides

```
\begin{frame}{Derivation of PO-SBR from MFIE}
    \begin{itemize}
        \item Start with the Magnetic Field Integral Equation (MFIE):
        \begin{equation*}
            2\hat{n}\times\mathbf{H}_i(x) = \mathbf{J}(x) - 2\hat{n}\times\int_\Omega \mathbf{J}(x') \times \nabla G(x,x') \,dS'
        \end{equation*}
        \item Apply stationary phase approximation on flat subdomains.
        \item Yields Snell's law consistency and cancellation of transmitted fields.
    \end{itemize}
\end{frame}
```

