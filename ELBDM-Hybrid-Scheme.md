The hybrid scheme in GAMER is designed to simulate the behavior of Extremely Light Bosonic Dark Matter (ELBDM).  ELBDM is characterized by its wave-like properties at small scales due to its extremely light mass, which could potentially solve or alleviate issues such as the cusp-core problem and the missing satellite problem in the Cold Dark Matter (CDM) paradigm. At larger scales, ELBDM exhibits behavior akin to a classical fluid, blending into the standard cosmological model.

# Algorithmic Foundation

The wave-based solver in GAMER uses a finite-difference or spectral method to discretise the Schrödinger equation.  The drawback of solving the wave formulation is the need to resolve the de Broglie wavelength of the matter wave even in regions where the density is low and smooth. The reason is that the velocity is related to the gradient of the phase of the wave function, i.e. a given velocity translates into a phase that varies on the scale of the de Broglie wavelength $\lambda_{dB} = \frac{2\pi}{m v}$.  If the latter is not resolved, the velocity field is not represented correctly. This is in contrast to conventional CDM simulations with AMR that only require higher spatial resolution in regions with higher density. In an FDM simulation with $m = 10^{-22}$ eV and a velocity of $v = 100$ km/s, the de Broglie wavelength $\lambda_{dB} \sim 1.2$ kpc is much smaller than the box size required for a large cosmological simulation. Because of their high computational demands, existing wave simulations are therefore usually limited to small box sizes \footnote{Recently, a number of simulations. 

In contrast to wave simulations, simulations of the fluid formulation do not need to resolve the de Broglie wavelength to correctly capture large-scale dynamics. In fact, they even allow the adoption of a Lagrangian picture via smoothed-particle hydrodynamics methods incorporating the quantum pressure. The possible simulation volumes are much closer to those attainable in traditional $N$-body and smoothed-particle hydrodynamics approaches for CDM. Their biggest drawback, however, is that they fail to correctly resolve regions of interference because the quantum pressure is ill-defined in regions of vanishing density. Therefore, fluid simulations of the SPS are generally not trustworthy.

The ELBDM hybrid scheme solves the fluid formulation of the SPS on a coarse grid on large-scales and the wave formulation on a refined grid on small scales thereby combining the advantages of both approaches: The coarse grid on large scales need not resolve the de Broglie wavelength while the wave formulation on small scales correctly describes interference effects. The goal of a such a hybrid approach is to enable zoom-in simulations on dwarf galaxies with the correct FDM dynamics on all scales. 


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

## Configuring the `Input_Parameter` file

- `ELBDM_FIRST_WAVE_LEVEL` determines on which level the hybrid scheme switches to the wave solver. This level requires careful consideration as it directly impacts the accuracy and performance of your simulation. It must be set based on trial and error. If it is set too low, the hybrid scheme becomes inefficient because a large part of simulation domain will use the wave solver. If it is set too high, simulation regions with destructive interference tend to be overrefined. See the `LSS_Hybrid` test problem for a rough estimate of how to set this parameter. 
- `OPT__FLAG_INTERFERENCE` must be set in conjunction with the `Input__Flag_Interference` file. It refines fluid levels based on the quantum pressure and should generally be used in all hybrid simulations to ensure that regions where the fluid scheme fails are refined. 
- The `DT__HYBRID_*` parameters control the time-step size based on different aspects of the hybrid solver. Set these to negative for automatic determination, which is recommended unless you have specific requirements. The constants were determined empirically. `DT_HYBRID_VELOCITY` with a value of up to `3.5 has never shown any instability in tests, but is set to `1.0` by default. 
- `OPT__LB_EXCHANGE_FATHER` is crucial for proper load balancing in MPI runs with `ELBDM_MATCH_PHASE` and should always be set to 1 for the hybrid scheme. Its purpose is to ensure that all MPI ranks exchange information about the father patches of physical patches. This is required for backward phase matching in the restriction operation. 
- `ELBDM_MATCH_PHASE` ensures that the phase at the fluid-wave-level transitions is unwrapped during the restriction operation. Alternatively, one could unwrap the phase in directly in the fluid solver. The latter approach has the advantage that one could turn off `ELBDM_MATCH_PHASE`  (and `OPT__LB_EXCHANGE_FATHER` in MPI runs), but has the disadvantage that one needs to ensure that the resolution on the fluid solver levels is high enough to resolve 2PI phase jumps.  

## Configuring the `Input_Flag_Interference` file