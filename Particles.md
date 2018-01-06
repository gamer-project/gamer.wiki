
## Compilation Options

Related options:
[[PARTICLE | Installation: Simulation-Options#PARTICLE]], &nbsp;
[[STORE_PAR_ACC | Installation: Simulation-Options#STORE_PAR_ACC]], &nbsp;
[[STAR_FORMATION | Installation: Simulation-Options#STAR_FORMATION]], &nbsp;
[[PAR_NPASSIVE_USER | Installation: Simulation-Options#PAR_NPASSIVE_USER]] &nbsp;


## Runtime Parameters

Parameters described on this page:
[PAR_INIT](#PAR_INIT), &nbsp;
[PAR_NPAR](#PAR_NPAR), &nbsp;
[PAR_INTERP](#PAR_INTERP), &nbsp;
[PAR_INTEG](#PAR_INTEG), &nbsp;
[PAR_IMPROVE_ACC](#PAR_IMPROVE_ACC), &nbsp;
[PAR_PREDICT_POS](#PAR_PREDICT_POS), &nbsp;
[PAR_REMOVE_CELL](#PAR_REMOVE_CELL) &nbsp;

Other related parameters:
[[DT__PARVEL | Runtime Parameters:-Timestep#DT__PARVEL]], &nbsp;
[[DT__PARVEL_MAX | Runtime Parameters:-Timestep#DT__PARVEL_MAX ]], &nbsp;
[[DT__PARACC | Runtime Parameters:-Timestep#DT__PARACC]], &nbsp;
[[OPT__FLAG_NPAR_PATCH | Runtime Parameters:-Refinement#OPT__FLAG_NPAR_PATCH]], &nbsp;
[[OPT__FLAG_NPAR_CELL | Runtime Parameters:-Refinement#OPT__FLAG_NPAR_CELL]], &nbsp;
[[OPT__FLAG_PAR_MASS_CELL | Runtime Parameters:-Refinement#OPT__FLAG_PAR_MASS_CELL]], &nbsp;
[[OPT__PARTICLE_COUNT | Runtime Parameters:-Refinement#OPT__PARTICLE_COUNT]], &nbsp;
[[LB_INPUT__PAR_WEIGHT | MPI and OpenMP#LB_INPUT__PAR_WEIGHT]], &nbsp;
[[OPT__CK_PARTICLE | Runtime Parameters:-Miscellaneous#OPT__CK_PARTICLE]] &nbsp;

Parameters below are shown in the format: &ensp; **`Name` &ensp; (Valid Values) &ensp; [Default Value]**

<a name="PAR_INIT"></a>
* #### `PAR_INIT` &ensp; (1=function, 2=restart, 3="PAR_START" file) &ensp; [none]
    * **Description:**
Initialization methods for particles.
`PAR_INIT=1`: using a particle initialization function &#8212; see
[[Setting IC from Analytical Functions -- Particles | Initial Conditions#IC-Func-Particles]].
`PAR_INIT=2`:
[[restarting from a simulation snapshot | Running the Code#restarting-from-a-snapshot]].
`PAR_INIT=3`: loading a binary file named "PAR_IC" &#8212; see
[[Setting IC from Files -- Particles | Initial Conditions#IC-File-Particles]].
    * **Restriction:**
It will be automatically reset to `PAR_INIT=2` when adopting
[[OPT__INIT | Initial Conditions#OPT__INIT ]]=2.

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

<a name="PAR_PREDICT_POS"></a>
* #### `PAR_PREDICT_POS` &ensp; (0=off, 1=on) &ensp; [1]
    * **Description:**
Predict particle position during mass assignment to
synchronize particles and grids.
    * **Restriction:**

<a name="PAR_REMOVE_CELL"></a>
* #### `PAR_REMOVE_CELL` &ensp; (&#8805;0.0; <0.0 &#8594; set to default) &ensp; [depend]
    * **Description:**
Remove particles too close to the simulation boundaries when adopting
non-periodic boundary conditions. It is necessary because the force
accuracy around the simulation boundaries may be deteriorated due
to the potential extrapolation. Specifically, we remove particles
located in the outermost `PAR_REMOVE_CELL` root cells in the simulation
box. The default value is 1.0 ~ 2.0 depending on the adopted particle
interpolation scheme ([PAR_INTERP](#PAR_INTERP)).
    * **Restriction:**
Only applicable when adopting the isolated gravity boundary condition
(i.e., [[OPT__BC_POT | Gravity#OPT__BC_POT]]=2).


## Remarks


<br>

## Links
* [[Main page of Runtime Parameters | Runtime Parameters]]
