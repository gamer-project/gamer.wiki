
## Compilation Options

Related options:
[[PARTICLE | Installation: Simulation-Options#PARTICLE]], &nbsp;
[[STORE_PAR_ACC | Installation: Simulation-Options#STORE_PAR_ACC]], &nbsp;
[[STAR_FORMATION | Installation: Simulation-Options#STAR_FORMATION]], &nbsp;
[[PAR_NPASSIVE_MAKEFILE | Installation: Simulation-Options#PAR_NPASSIVE_MAKEFILE]] &nbsp;


## Runtime Parameters

Parameters described on this page:
[PAR_INIT](#PAR_INIT), &nbsp;

Other related parameters:
[[DT__PARVEL | Timestep#DT__PARVEL]], &nbsp;
[[DT__PARVEL_MAX | Timestep#DT__PARVEL_MAX ]], &nbsp;
[[DT__PARACC | Timestep#DT__PARACC]], &nbsp;
[[OPT__FLAG_NPAR_PATCH | Refinement#OPT__FLAG_NPAR_PATCH]], &nbsp;
[[OPT__FLAG_NPAR_CELL | Refinement#OPT__FLAG_NPAR_CELL]], &nbsp;
[[OPT__FLAG_PAR_MASS_CELL | Refinement#OPT__FLAG_PAR_MASS_CELL]], &nbsp;
[[OPT__PARTICLE_COUNT | Refinement#OPT__PARTICLE_COUNT]] &nbsp;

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
It will be automatically reset to `PAR_INIT=2` when adopting
[[OPT__INIT | Runtime Parameters: Initialization#OPT__INIT ]]=2.

<a name="PAR_NPAR"></a>
* #### `PAR_NPAR` &ensp; (&#8805;0) &ensp; [none]
    * **Description:**
Total number of particles.
    * **Restriction:**
Must be set when [PAR_INIT](#PAR_INIT)=1/3;
must be consistent with the number of particles loaded from an initial
condition file (e.g., for [PAR_INIT](#PAR_INIT)=3 and test problems
with their own particle initializers);
useless when restarting from a snapshot (i.e., [PAR_INIT](#PAR_INIT)=2).

<a name="PAR_INTERP"></a>
* #### `PAR_INTERP` &ensp; (1=NGP, 2=CIC, 3=TSC) &ensp; [2]
    * **Description:**
Particle interpolation schemes:
NGP=nearest-grid-point, CIC=cloud-in-cell, TSC=triangular-shape cloud.
Accuracy: TSC > CIC > NGP. Performance: NGP > CIC > TSC. In general,
NGP is not recommended.
    * **Restriction:**

<a name="PAR_INTEG"></a>
* #### `PAR_INTEG` &ensp; (1=Euler, 2=KDK) &ensp; [2]
    * **Description:**
Particle integration scheme. Euler integration is only first-order accurate
and is generally not recommended.
    * **Restriction:**

<a name="PAR_IMPROVE_ACC"></a>
* #### `PAR_IMPROVE_ACC` &ensp; (0=off, 1=on) &ensp; [1]
    * **Description:**
Improve the force accuracy for particles close to the patch boundaries.
    * **Restriction:**
Only applicable when adopting [PAR_INTERP](#PAR_INTERP)=2/3 and
enabling the compilation option [[STORE_POT_GHOST | Installation: Simulation-Options#STORE_POT_GHOST]].

<a name=""></a>
* #### `` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name=""></a>
* #### `` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**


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
* [[Runtime Parameters -- input file format and other details | Runtime Parameters]]