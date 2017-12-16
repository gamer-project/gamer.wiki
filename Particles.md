
## Compilation Options

Related options: `PARTICLE`, `STORE_PAR_ACC`, `STAR_FORMATION`, `PAR_NPASSIVE_MAKEFILE`

See [[Installation: Particle Options | Installation: Simulation-Options#particle-options]] for details.


## Runtime Parameters

Parameters described on this page:
[PAR_INIT](#PAR_INIT), &nbsp;

Other related parameters:
[[DT__PARVEL | Timestep#DT__PARVEL]], &nbsp;
[[DT__PARVEL_MAX | Timestep#DT__PARVEL_MAX ]], &nbsp;
[[DT__PARACC | Timestep#DT__PARACC]], &nbsp;

Parameters below are shown in the format: &ensp; **`Name` &ensp; (Valid Values) &ensp; [Default Value]**

 <a name="PAR_INIT"></a>
* #### `PAR_INIT` &ensp; (1=function, 2=restart, 3="PAR_START" file) &ensp; [none]
    * **Description:**
Initialization methods for particles.
`PAR_INIT=1`: use a particle initialization function. Edit `Particle/Par_Init_ByFunction.cpp`
or a problem-specific initialization function.
`PAR_INIT=2`: restart from a simulation snapshot.
`PAR_INIT=3`: load from a binary file named "PAR_START".
For `PAR_INIT=1/3`, see
[[Adding New Simulations: Set Initial Condition | Adding New Simulations#set-initial-condition]]
for details.
    * **Restriction:**

<a name="PAR_NPAR"></a>
* #### `PAR_NPAR` &ensp; (&#8805;0) &ensp; [none]
    * **Description:**
Total number of particles.
    * **Restriction:**
Must be set when [`PAR_INIT`](#PAR_INIT)=1/3;
must be consistent with the number of particles loaded from an initial
condition file (e.g., for [`PAR_INIT`](#PAR_INIT)=3 and test problems
with their own particle initializers);
useless when restarting from a snapshot (i.e., [`PAR_INIT`](#PAR_INIT)=2).





<a name="GFUNC_COEFF0"></a>
* #### `GFUNC_COEFF0` &ensp; (&#8805;0; <0.0 &#8594; set to default) &ensp; [depend]
    * **Description:**
Green's function coefficient for calculating the "self"
gravitational potential of each cell (i.e., the gravitational
potential contribution from the mass within the same cell).
The default value depends on the particle interpolation scheme
(`PAR_INTERP`). Set GFUNC_COEFF0=0.0 to exclude the self-potential.
    * **Restriction:**
Only applicable to the isolated boundary condition.

<a name="NEWTON_G"></a>
* #### `NEWTON_G` &ensp; (>0.0) &ensp; [conform to the unit system set by `OPT__UNIT`]
    * **Description:**
Gravitational constant.
    * **Restriction:**
It will be overwritten by the default value when `OPT__UNIT` is on;
no default when `OPT__UNIT` is off.

<a name="SOR_OMEGA"></a>
* #### `SOR_OMEGA` &ensp; (&#8805;0.0; <0.0 &#8594; set to default) &ensp; [1.69]
    * **Description:**
Parameter of the SOR Poisson solver for optimizing the convergence rate.
    * **Restriction:**
Only applicable when adopting the compilation option `POT_SCHEME=SOR`.

<a name="SOR_MAX_ITER"></a>
* #### `SOR_MAX_ITER` &ensp; (&#8805;0; <0 &#8594; set to default) &ensp; [single precision=60, double precision=110]
    * **Description:**
Maximum number of iterations in the SOR Poisson solver.
The default value depends on the adopted floating-point accuracy (`FLOAT8`).
    * **Restriction:**
Only applicable when adopting the compilation option `POT_SCHEME=SOR`.

<a name="SOR_MIN_ITER"></a>
* #### `SOR_MIN_ITER` &ensp; (&#8805;3; <0 &#8594; set to default) &ensp; [10]
    * **Description:**
Minimum number of iterations in the SOR Poisson solver.
    * **Restriction:**
Only applicable when adopting the compilation option `POT_SCHEME=SOR`.

<a name="MG_MAX_ITER"></a>
* #### `MG_MAX_ITER` &ensp; (&#8805;0; <0 &#8594; set to default) &ensp; [single precision=10, double precision=20]
    * **Description:**
Maximum number of iterations in the multigrid Poisson solver.
The default value depends on the adopted floating-point accuracy (`FLOAT8`).
    * **Restriction:**
Only applicable when adopting the compilation option `POT_SCHEME=MG`.

<a name="MG_NPRE_SMOOTH"></a>
* #### `MG_NPRE_SMOOTH` &ensp; (&#8805;0; <0 &#8594; set to default) &ensp; [3]
    * **Description:**
Number of pre-smoothing steps in the multigrid Poisson solver.
    * **Restriction:**
Only applicable when adopting the compilation option `POT_SCHEME=MG`.

<a name="MG_NPOST_SMOOTH"></a>
* #### `MG_NPOST_SMOOTH` &ensp; (&#8805;0; <0 &#8594; set to default) &ensp; [3]
    * **Description:**
Number of post-smoothing steps in the multigrid Poisson solver.
    * **Restriction:**
Only applicable when adopting the compilation option `POT_SCHEME=MG`.

<a name="MG_TOLERATED_ERROR"></a>
* #### `MG_TOLERATED_ERROR` &ensp; (&#8805;0.0; <0.0 &#8594; set to default) &ensp; [single precision=1e-6, double precision=1e-15]
    * **Description:**
Maximum tolerable error in the multigrid Poisson solver.
    * **Restriction:**
Only applicable when adopting the compilation option `POT_SCHEME=MG`.

<a name="OPT__GRA_P5_GRADIENT"></a>
* #### `OPT__GRA_P5_GRADIENT` &ensp; (0=off, 1=on) &ensp; [0]
    * **Description:**
Use 5-point instead of 3-point gradient for calculating the
gravitational acceleration from potential.
*This functionality is only experimental.*
    * **Restriction:**
Must manually set `#define GRA_GHOST_SIZE 2` (and `#define USG_GHOST_SIZE 2`
as well when adopting the compilation option `UNSPLIT_GRAVITY`) in the
header file `Macro.h`. Unsupported for particle update.

<a name="OPT__GRAVITY_TYPE"></a>
* #### `OPT__GRAVITY_TYPE` &ensp; (1=self gravity, 2=external gravity, 3=both) &ensp; [none]
    * **Description:**
Gravity source. See
[External Acceleration/Potential](#external-accelerationpotential)
for how to specify external acceleration.
    * **Restriction:**
External acceleration (`OPT__GRAVITY_TYPE=2/3`) is only supported
for hydro and MHD (`MODEL=HYDRO/MHD`).

<a name="OPT__EXTERNAL_POT"></a>
* #### `OPT__EXTERNAL_POT` &ensp; (0=off, 1=on) &ensp; [0]
    * **Description:**
Add external potential. See
[External Acceleration/Potential](#external-accelerationpotential)
for how to specify external potential.
    * **Restriction:**
Only applicable to the wave dark matter simulations (`MODEL=ELBDM`).

## Remarks

### Particle Initializer
TBF.
<!---
1. Parallel initializer
2. Test problem initializer
3. PAR_START format
--->

<br>

## Links
* [[Runtime Parameters -- input file format and other details| Runtime Parameters]]