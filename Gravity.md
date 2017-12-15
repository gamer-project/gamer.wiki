
## Compilation Options

Related options: `GRAVITY`, `POT_SCHEME`, `STORE_POT_GHOST`, `UNSPLIT_GRAVITY`, `COMOVING`

See [[Installation: Gravity Options | Installation: Simulation-Options#gravity-options]] for details.


## Runtime Parameters

Related parameters:
[`OPT__BC_POT`](#OPT__BC_POT),
[`GFUNC_COEFF0`](#GFUNC_COEFF0),
[`NEWTON_G`](#NEWTON_G),
[`SOR_OMEGA`](#SOR_OMEGA),
[`SOR_MAX_ITER`](#SOR_MAX_ITER),
[`SOR_MIN_ITER`](#SOR_MIN_ITER),
[`MG_MAX_ITER`](#MG_MAX_ITER),
[`MG_NPRE_SMOOTH`](#MG_NPRE_SMOOTH),
[`MG_NPOST_SMOOTH`](#MG_NPOST_SMOOTH),
[`MG_TOLERATED_ERROR`](#MG_TOLERATED_ERROR),


Parameters below are shown in the format: **`name` (valid values) [default value]**. See also [[Runtime Parameters]] for the input file format and other details.

 <a name="OPT__BC_POT"></a>
* #### `OPT__BC_POT` &ensp; (1=periodic, 2=isolated) &ensp; [none]
    * **Description:**
Gravity boundary condition.
    * **Restriction:**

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





## Notes


<br>

## Links