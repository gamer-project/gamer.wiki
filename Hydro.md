
## Compilation Options

Related options: `MODEL`, `FLU_SCHEME`, `LR_SCHEME`, `RSOLVER`, `DUAL_ENERGY`, `NCOMP_PASSIVE_MAKEFILE`

See [[Installation: Hydro Options | Installation: Simulation-Options#hydro-options]] for details.


## Runtime Parameters

Related parameters described on this page:
[GAMMA](#GAMMA), &nbsp;
[MOLECULAR_WEIGHT](#MOLECULAR_WEIGHT), &nbsp;
[OPT__LR_LIMITER](#OPT__LR_LIMITER), &nbsp;
[MINMOD_COEFF](#MINMOD_COEFF), &nbsp;


Related parameters described on other pages:
[[FLU_GPU_NPGROUP | GPU#FLU_GPU_NPGROUP]] &nbsp;

Parameters below are shown in the format: **`Name` (Valid Values) [Default Value]**. See also [[Runtime Parameters]] for the input file format and other details.

<a name="GAMMA"></a>
* #### `GAMMA` &ensp; (>1.0) &ensp; [none]
    * **Description:**
Ideal gas ratio of specific heats (i.e., adiabatic index).
    * **Restriction:**
Isothermal equation of state (i.e., `GAMMA=1.0`) is not supported.

<a name="MOLECULAR_WEIGHT"></a>
* #### `MOLECULAR_WEIGHT` &ensp; (>0.0) &ensp; [0.6]
    * **Description:**
Mean molecular weight. It is currently only used for post-processing
(e.g., when using [[yt | Data analysis: yt]] for calculating the
gas temperature).
    * **Restriction:**

<a name="OPT__LR_LIMITER"></a>
* #### `OPT__LR_LIMITER` &ensp; (0=none, 1=van Leer, 2=generalized minmod, 3=van Albada, 4=van Leer+generalized minmod) &ensp; [4]
    * **Description:**
Slope limiter for data reconstruction.
    * **Restriction:** Applicable only for `FLU_SCHEME=MHM/MHM_RP/CTU`.

<a name="MINMOD_COEFF"></a>
* #### `MINMOD_COEFF` &ensp; (1.0 &#8804; input &#8804; 2.0) &ensp; [1.5]
    * **Description:**
Coefficient of the generalized minmod limiter for data reconstruction
(`OPT__LR_LIMITER=2/4`).
Smaller values lead to more diffusive but also more stable
solutions.
    * **Restriction:**


## Remarks
TBF.

<br>

## Links
* [[Main page of Runtime Parameters | Runtime Parameters]]
