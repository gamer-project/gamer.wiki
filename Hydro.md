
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
(e.g., when analyzing gas temperature with yt).
    * **Restriction:**

<a name="OPT__LR_LIMITER"></a>
* #### `OPT__LR_LIMITER` &ensp; (1=van Leer, 2=generalized minmod, 3=van Albada, 4=van Leer+generalized minmod) &ensp; [4]
    * **Description:**
Slope limiter for data reconstruction. The coefficient of the
generalized minmod limiter can be set by `MINMOD_COEFF`.
    * **Restriction:**
Only applicable when adopting the compilation option `FLU_SCHEME=MHM/MHM_RP/CTU`.

<a name="MINMOD_COEFF"></a>
* #### `MINMOD_COEFF` &ensp; (1.0 &#8804; input &#8804; 2.0) &ensp; [1.5]
    * **Description:**
Coefficient of the generalized minmod limiter for data reconstruction
(`OPT__LR_LIMITER=2/4`).
Smaller values lead to more diffusive but also more stable
solutions.
    * **Restriction:**

<a name="OPT__1ST_FLUX_CORR"></a>
* #### `OPT__1ST_FLUX_CORR` &ensp; (0=off, 1=3D, 2=3D+1D) &ensp; [2]
    * **Description:**
Correct unphysical results (e.g., negative density or pressure) by
recalculating the solutions of failed cells with only first-order
accuracy in space and time.
3D: only use dimensionally unsplit update.
3D+1D: use dimensionally unsplit update first; and if it fails, switch to
dimensionally split update.

    * **Restriction:**
Only applicable when adopting the compilation option `FLU_SCHEME=MHM/MHM_RP/CTU`.

<a name="OPT__1ST_FLUX_CORR_SCHEME"></a>
* #### `OPT__1ST_FLUX_CORR_SCHEME` &ensp; (1=Roe, 2=HLLC, 3=HLLE) &ensp; [1]
    * **Description:**
Riemann solver for `OPT__1ST_FLUX_CORR`.
    * **Restriction:**

<a name="DUAL_ENERGY_SWITCH"></a>
* #### `DUAL_ENERGY_SWITCH` &ensp; (&#8805; 0.0) &ensp; [2e-2]
    * **Description:**
Switch threshold of the dual energy formalism. Specifically, we enable
the dual energy formalism for cells with
<var>E</var><sub><var>int<var><var></sub>/<var>E</var><sub><var>kin<var><var></sub>
&#8287;&lt;&#8287; <var>&xi;</var>, where
<var>E</var><sub><var>int<var></sub> is gas internal energy,
<var>E</var><sub><var>kin<var></sub> is gas kinematic energy,
and <var>&xi;</var> is the switch threshold.
    * **Restriction:**
Only applicable when enabling the compilation option `DUAL_ENERGY`.

## Remarks
TBF.

<br>

## Links
* [[Main page of Runtime Parameters | Runtime Parameters]]
