
## Compilation Options

Related options:
[[PARTICLE | Installation: Simulation-Options#PARTICLE]], &nbsp;
[[FEEDBACK | Installation: Simulation-Options#FEEDBACK]] &nbsp;


## Runtime Parameters

Parameters described on this page:
[FB_LEVEL](#FB_LEVEL), &nbsp;
[FB_RSEED](#FB_RSEED), &nbsp;
[FB_SNE](#FB_SNE), &nbsp;
[FB_USER](#FB_USER) &nbsp;

Other related parameters:

Parameters below are shown in the format: &ensp; **`Name` &ensp; (Valid Values) &ensp; [Default Value]**

<a name="FB_LEVEL"></a>
* #### `FB_LEVEL` &ensp; (0 &#8804; input < [[NLEVEL | Installation: Simulation-Options#NLEVEL]]; <0 &#8594; set to [[MAX_LEVEL | Runtime Parameters:-Refinement#MAX_LEVEL ]]) &ensp; [-1]
    * **Description:**
AMR level to apply feedback.
    * **Restriction:**
Must be [[MAX_LEVEL | Runtime Parameters:-Refinement#MAX_LEVEL ]] for now.

<a name="PAR_NPAR"></a>
* #### `PAR_NPAR` &ensp; (&#8805;0) &ensp; [none]
    * **Description:**
Total number of particles.
    * **Restriction:**
Must be set when [PAR_INIT](#PAR_INIT)=1/3;
must be consistent with the number of particles loaded from an initial
condition file (e.g., for [PAR_INIT](#PAR_INIT)=3 and test problems
with their own particle initializers);
useless when restarting from a snapshot (i.e., [PAR_INIT](#PAR_INIT)=2);
**must be an integer**.

<a name="PAR_IC_FORMAT"></a>
* #### `PAR_IC_FORMAT` &ensp; (1=[attribute][id], 2=[id][attribute]; row-major) &ensp; [1]
    * **Description:**
Data format of the particle initial condition file `PAR_IC` used by
[PAR_INIT](#PAR_INIT)=3. See
[[Setting IC from Files &#8212; Particles | Initial Conditions#IC-File-Particles]]
for details.
    * **Restriction:**

<a name="PAR_IC_MASS"></a>
* #### `PAR_IC_MASS` &ensp; (&#8805;0.0; <0.0 &#8594; off) &ensp; [-1.0]
    * **Description:**
Assigning this particle mass to all particles when adopting
[PAR_INIT](#PAR_INIT)=3. Note that when enabling this functionality (by setting `PAR_IC_MASS`&#8805;0.0),
the particle initial condition file `PAR_IC` should not include the particle mass data.
See also
[[Setting IC from Files &#8212; Particles | Initial Conditions#IC-File-Particles]].
    * **Restriction:**

<a name="PAR_IC_TYPE"></a>
* #### `PAR_IC_TYPE` &ensp; (&#8805;0; <0 &#8594; off) &ensp; [-1]
    * **Description:**
Assigning this particle type to all particles when adopting
[PAR_INIT](#PAR_INIT)=3. Note that when enabling this functionality (by setting `PAR_IC_TYPE`&#8805;0),
the particle initial condition file `PAR_IC` should not include the particle type data.
See also
[[Setting IC from Files &#8212; Particles | Initial Conditions#IC-File-Particles]].
    * **Restriction:**

<a name="PAR_INTERP"></a>
* #### `PAR_INTERP` &ensp; (1=NGP, 2=CIC, 3=TSC) &ensp; [2]
    * **Description:**
Massive particle interpolation schemes:
NGP=nearest-grid-point, CIC=cloud-in-cell, TSC=triangular-shape cloud.
Accuracy: TSC > CIC > NGP. Performance: NGP > CIC > TSC. In general,
NGP is not recommended.
    * **Restriction:**

<a name="PAR_INTEG"></a>
* #### `PAR_INTEG` &ensp; (1=Euler, 2=KDK) &ensp; [2]
    * **Description:**
Massive particle integration scheme. Euler integration is only first-order accurate
and is generally not recommended.
    * **Restriction:**

<a name="PAR_TR_INTERP"></a>
* #### `PAR_TR_INTERP` &ensp; (1=NGP, 2=CIC, 3=TSC) &ensp; [3]
    * **Description:**
Tracer particle interpolation schemes. See [PAR_INTERP](#PAR_INTERP) for details.
    * **Restriction:**

<a name="PAR_TR_INTEG"></a>
* #### `PAR_TR_INTEG` &ensp; (1=Euler, 2=RK2) &ensp; [2]
    * **Description:**
Tracer particle integration scheme. Euler integration is only first-order accurate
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

<a name="OPT__FREEZE_PAR"></a>
* #### `OPT__FREEZE_PAR` &ensp; (0=off, 1=on) &ensp; [0]
    * **Description:**
Do not update particle position and velocity (except for tracer particles).
It can be useful for evolving fluid in a static gravitational potential of particles.
    * **Restriction:**


## Remarks


<br>

## Links
* [[Main page of Runtime Parameters | Runtime Parameters]]
