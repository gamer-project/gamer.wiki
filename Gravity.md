
## Compilation Options

Related options:
[[GRAVITY | Installation: Simulation-Options#GRAVITY]], &nbsp;
[[POT_SCHEME | Installation: Simulation-Options#POT_SCHEME]], &nbsp;
[[STORE_POT_GHOST | Installation: Simulation-Options#STORE_POT_GHOST]], &nbsp;
[[UNSPLIT_GRAVITY | Installation: Simulation-Options#UNSPLIT_GRAVITY]], &nbsp;
[[COMOVING | Installation: Simulation-Options#COMOVING]] &nbsp;


## Runtime Parameters

Parameters described on this page:
[OPT__BC_POT](#OPT__BC_POT), &nbsp;
[GFUNC_COEFF0](#GFUNC_COEFF0), &nbsp;
[NEWTON_G](#NEWTON_G), &nbsp;
[SOR_OMEGA](#SOR_OMEGA), &nbsp;
[SOR_MAX_ITER](#SOR_MAX_ITER), &nbsp;
[SOR_MIN_ITER](#SOR_MIN_ITER), &nbsp;
[MG_MAX_ITER](#MG_MAX_ITER), &nbsp;
[MG_NPRE_SMOOTH](#MG_NPRE_SMOOTH), &nbsp;
[MG_NPOST_SMOOTH](#MG_NPOST_SMOOTH), &nbsp;
[MG_TOLERATED_ERROR](#MG_TOLERATED_ERROR), &nbsp;
[OPT__GRA_P5_GRADIENT](#OPT__GRA_P5_GRADIENT), &nbsp;
[OPT__GRAVITY_TYPE](#OPT__GRAVITY_TYPE), &nbsp;
[OPT__EXTERNAL_POT](#OPT__EXTERNAL_POT)

Other related parameters:
[[DT__GRAVITY | Runtime Parameters:-Timestep#DT__GRAVITY]], &nbsp;
[[POT_GPU_NPGROUP | GPU#POT_GPU_NPGROUP]] &nbsp;

Parameters below are shown in the format: &ensp; **`Name` &ensp; (Valid Values) &ensp; [Default Value]**

 <a name="OPT__BC_POT"></a>
* #### `OPT__BC_POT` &ensp; (1=periodic, 2=isolated) &ensp; [none]
    * **Description:**
Gravity boundary condition.
    * **Restriction:**
Periodic boundary conditions in gravity cannot be used together with
non-periodic boundary conditions in hydrodynamics. Similarly, isolated
boundary conditions in gravity cannot be used together with periodic
boundary conditions in hydrodynamics. See, e.g.,
[[OPT__BC_FLU_XM | Hydro#OPT__BC_FLU_XM]].

        For `OPT__BC_POT=2`, the outermost root-level patches are
currently NOT allowed to be refined. See
[[Restriction on Isolated Boundaries | Runtime Parameters:-Refinement#restriction-on-isolated-boundaries]]
for details.

<a name="GFUNC_COEFF0"></a>
* #### `GFUNC_COEFF0` &ensp; (&#8805;0.0; <0.0 &#8594; set to default) &ensp; [depend]
    * **Description:**
Green's function coefficient for calculating the "self"
gravitational potential of each cell (i.e., the gravitational
potential contribution from the mass within the same cell).
The default value depends on the particle interpolation scheme
(`PAR_INTERP`). Set GFUNC_COEFF0=0.0 to exclude the self-potential.
    * **Restriction:**
Only applicable to the isolated boundary condition.

<a name="NEWTON_G"></a>
* #### `NEWTON_G` &ensp; (>0.0) &ensp; [conform to the unit system set by [[OPT__UNIT | Runtime Parameters:-Units#OPT__UNIT]]]
    * **Description:**
Gravitational constant.
    * **Restriction:**
It will be overwritten by the default value when [[OPT__UNIT | Runtime Parameters:-Units#OPT__UNIT]]
is on; no default when [[OPT__UNIT | Runtime Parameters:-Units#OPT__UNIT]] is off.

<a name="SOR_OMEGA"></a>
* #### `SOR_OMEGA` &ensp; (&#8805;0.0; <0.0 &#8594; set to default) &ensp; [1.69]
    * **Description:**
Parameter of the SOR Poisson solver for optimizing the convergence rate.
    * **Restriction:**
Only applicable when adopting the compilation option
[[POT_SCHEME | Installation: Simulation-Options#POT_SCHEME]]=SOR.

<a name="SOR_MAX_ITER"></a>
* #### `SOR_MAX_ITER` &ensp; (&#8805;0; <0 &#8594; set to default) &ensp; [single precision=60, double precision=110]
    * **Description:**
Maximum number of iterations in the SOR Poisson solver.
The default value depends on the adopted floating-point accuracy (`FLOAT8`).
    * **Restriction:**
Only applicable when adopting the compilation option
[[POT_SCHEME | Installation: Simulation-Options#POT_SCHEME]]=SOR.

<a name="SOR_MIN_ITER"></a>
* #### `SOR_MIN_ITER` &ensp; (&#8805;3; <0 &#8594; set to default) &ensp; [10]
    * **Description:**
Minimum number of iterations in the SOR Poisson solver.
    * **Restriction:**
Only applicable when adopting the compilation option
[[POT_SCHEME | Installation: Simulation-Options#POT_SCHEME]]=SOR.

<a name="MG_MAX_ITER"></a>
* #### `MG_MAX_ITER` &ensp; (&#8805;0; <0 &#8594; set to default) &ensp; [single precision=10, double precision=20]
    * **Description:**
Maximum number of iterations in the multigrid Poisson solver.
The default value depends on the adopted floating-point accuracy (`FLOAT8`).
    * **Restriction:**
Only applicable when adopting the compilation option
[[POT_SCHEME | Installation: Simulation-Options#POT_SCHEME]]=MG.

<a name="MG_NPRE_SMOOTH"></a>
* #### `MG_NPRE_SMOOTH` &ensp; (&#8805;0; <0 &#8594; set to default) &ensp; [3]
    * **Description:**
Number of pre-smoothing steps in the multigrid Poisson solver.
    * **Restriction:**
Only applicable when adopting the compilation option
[[POT_SCHEME | Installation: Simulation-Options#POT_SCHEME]]=MG.

<a name="MG_NPOST_SMOOTH"></a>
* #### `MG_NPOST_SMOOTH` &ensp; (&#8805;0; <0 &#8594; set to default) &ensp; [3]
    * **Description:**
Number of post-smoothing steps in the multigrid Poisson solver.
    * **Restriction:**
Only applicable when adopting the compilation option
[[POT_SCHEME | Installation: Simulation-Options#POT_SCHEME]]=MG.

<a name="MG_TOLERATED_ERROR"></a>
* #### `MG_TOLERATED_ERROR` &ensp; (&#8805;0.0; <0.0 &#8594; set to default) &ensp; [single precision=1e-6, double precision=1e-15]
    * **Description:**
Maximum tolerable error in the multigrid Poisson solver.
    * **Restriction:**
Only applicable when adopting the compilation option
[[POT_SCHEME | Installation: Simulation-Options#POT_SCHEME]]=MG.

<a name="OPT__GRA_P5_GRADIENT"></a>
* #### `OPT__GRA_P5_GRADIENT` &ensp; (0=off, 1=on) &ensp; [0]
    * **Description:**
Use 5-point instead of 3-point gradient for calculating the
gravitational acceleration from potential.
*This functionality is only experimental.*
    * **Restriction:**
Must manually set `#define GRA_GHOST_SIZE 2` (and `#define USG_GHOST_SIZE 2`
as well when adopting the compilation option
[[UNSPLIT_GRAVITY | Installation: Simulation-Options#UNSPLIT_GRAVITY]])
in the header file `Macro.h`. Unsupported for particle update.

<a name="OPT__GRAVITY_TYPE"></a>
* #### `OPT__GRAVITY_TYPE` &ensp; (1=self gravity, 2=external gravity, 3=both) &ensp; [none]
    * **Description:**
Gravity source. See
[External Acceleration/Potential](#external-accelerationpotential)
for how to specify external acceleration.
    * **Restriction:**
External acceleration (`OPT__GRAVITY_TYPE=2/3`) is only supported
for hydro and MHD.

<a name="OPT__EXTERNAL_POT"></a>
* #### `OPT__EXTERNAL_POT` &ensp; (0=off, 1=on) &ensp; [0]
    * **Description:**
Add external potential. See
[External Acceleration/Potential](#external-accelerationpotential)
for how to specify external potential.
    * **Restriction:**
Only applicable to the wave dark matter simulations
([[MODEL | Installation: Simulation-Options#MODEL]]=ELBDM).

## Remarks

### External Acceleration/Potential
TBF.

<br>

## Links
* [[Main page of Runtime Parameters | Runtime Parameters]]