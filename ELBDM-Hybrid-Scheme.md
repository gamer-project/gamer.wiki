The hybrid scheme in GAMER is designed to simulate the behavior of Extremely Light Bosonic Dark Matter (ELBDM).  ELBDM is characterized by its wave-like properties at small scales due to its extremely light mass, which could potentially solve or alleviate issues such as the cusp-core problem and the missing satellite problem in the Cold Dark Matter (CDM) paradigm. At larger scales, ELBDM exhibits behavior akin to a classical fluid, blending into the standard cosmological model.

# Algorithmic Foundation

To accurately capture the dual behavior of ELBDM, the hybrid scheme in GAMER employs a two-pronged computational approach:

## Wavefunction Dynamics: For small-scale simulations where quantum mechanical effects like interference are prominent, the hybrid scheme uses a wave-based solver to solve the Schrödinger-Poisson equation set. This approach is essential for modeling phenomena like wave interference and the formation of solitonic cores in dark matter halos.

## Madelung Fluid Dynamics: On larger scales where quantum effects are smaller or negligible, the scheme switches to a fluid solver that treats dark matter as a collisionless fluid, governed by the Euler equations with an additional quantum pressure term.

## Adaptive Mesh Refinement (AMR)

Central to the efficiency of the hybrid scheme is the use of AMR, which adapts the resolution of the simulation grid based on physical criteria. In areas where fine details like wave interference patterns are detected, the grid is refined, and the spectral solver is employed. Conversely, in regions without such features, the grid is coarsened, and the fluid solver is utilized.

A seamless transition between the wave and fluid solvers is crucial for maintaining the physical accuracy of the simulation. The hybrid scheme carefully manages this transition to avoid artificial reflections or loss of information at the interface between regions handled by different solvers. It also ensures that the the wave-based solver is always used in regions with destructive interference where the Madelung fluid equations fail. 

# Computational Advantages

The hybrid approach offers significant computational advantages over using a single solver throughout the simulation: By only using the computationally intensive wave-based solver where necessary, the hybrid scheme is much more efficient than a full wavefunction-based simulation.

## Use cases 
The hybrid scheme is particularly suited for cosmological simulations where a significant part of the simulation domain features a smooth density field and high infall velocities. 

- Simulating the formation and evolution of cosmic structures under the influence of ELBDM physics.
- Investigating the core-halo structure of dark matter-dominated galaxies.
- Exploring the role of quantum pressure and interference in dark matter dynamics.

# Setup of the Hybrid Scheme for ELBDM in GAMER

## Configuring the configure.py

The configure.py script is the starting point for setting up a simulation. For the hybrid scheme, ensure the following flags are set:

### --elbdm_scheme

Determines the scheme type for ELBDM simulations. There are two options:

    ELBDM_WAVE: Wave-only scheme.
    ELBDM_HYBRID: Fluid-wave hybrid scheme.

For simulations that require capturing both fluid-like and wave-like behaviors of ELBDM, use:
--elbdm_scheme ELBDM_HYBRID

### --hybrid_scheme

This option is specific to the ELBDM_HYBRID scheme, defining the fluid dynamics treatment:

    HYBRID_UPWIND: First-order upwind scheme. It's diffusive but stable.
    HYBRID_FROMM: Second-order Fromm scheme. It has no limiter but can be unstable.
    HYBRID_MUSCL: Second-order MUSCL scheme. It includes a limiter, balancing accuracy and stability.

For zoom-in simulations, use `--hybrid_scheme HYBRID_MUSCL` since unrefined regions may become unstable otherwise. For fully refined simulations use `--hybrid_scheme HYBRID_FROMM` since it is slightly faster and more accurate than `HYBRID_MUSCL`. In case you encounter instabilities, test the more diffusive, first-order scheme `--hybrid_scheme HYBRID_UPWIND`. 

