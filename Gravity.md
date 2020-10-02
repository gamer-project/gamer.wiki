## Compilation Options

Related options:
[[GRAVITY | Installation:-Simulation-Options#GRAVITY]], &nbsp;
[[POT_SCHEME | Installation:-Simulation-Options#POT_SCHEME]], &nbsp;
[[STORE_POT_GHOST | Installation:-Simulation-Options#STORE_POT_GHOST]], &nbsp;
[[UNSPLIT_GRAVITY | Installation:-Simulation-Options#UNSPLIT_GRAVITY]], &nbsp;
[[COMOVING | Installation:-Simulation-Options#COMOVING]] &nbsp;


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
[OPT__SELF_GRAVITY](#OPT__SELF_GRAVITY), &nbsp;
[OPT__EXT_ACC](#OPT__EXT_ACC), &nbsp;
[OPT__EXT_POT](#OPT__EXT_POT)

Other related parameters:
[[DT__GRAVITY | Runtime-Parameters:-Timestep#DT__GRAVITY]], &nbsp;
[[POT_GPU_NPGROUP | GPU#POT_GPU_NPGROUP]] &nbsp;

Parameters below are shown in the format: &ensp; **`Name` &ensp; (Valid Values) &ensp; [Default Value]**

 <a name="OPT__BC_POT"></a>
* #### `OPT__BC_POT` &ensp; (1=periodic, 2=isolated) &ensp; [none]
    * **Description:**
Gravity boundary condition. See also
[[Potential Outside the Isolated Boundaries | Runtime-Parameters:-Refinement#potential-outside-the-isolated-boundaries]].
    * **Restriction:**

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
* #### `NEWTON_G` &ensp; (>0.0) &ensp; [conform to the unit system set by [[OPT__UNIT | Runtime-Parameters:-Units#OPT__UNIT]]]
    * **Description:**
Gravitational constant.
    * **Restriction:**
It will be overwritten by the default value when [[OPT__UNIT | Runtime-Parameters:-Units#OPT__UNIT]]
is on; no default when [[OPT__UNIT | Runtime-Parameters:-Units#OPT__UNIT]] is off.

<a name="SOR_OMEGA"></a>
* #### `SOR_OMEGA` &ensp; (&#8805;0.0; <0.0 &#8594; set to default) &ensp; [1.69]
    * **Description:**
Parameter of the SOR Poisson solver for optimizing the convergence rate.
    * **Restriction:**
Only applicable when adopting the compilation option
[[POT_SCHEME | Installation:-Simulation-Options#POT_SCHEME]]=SOR.

<a name="SOR_MAX_ITER"></a>
* #### `SOR_MAX_ITER` &ensp; (&#8805;0; <0 &#8594; set to default) &ensp; [single precision=60, double precision=110]
    * **Description:**
Maximum number of iterations in the SOR Poisson solver.
The default value depends on the adopted floating-point accuracy (`FLOAT8`).
    * **Restriction:**
Only applicable when adopting the compilation option
[[POT_SCHEME | Installation:-Simulation-Options#POT_SCHEME]]=SOR.

<a name="SOR_MIN_ITER"></a>
* #### `SOR_MIN_ITER` &ensp; (&#8805;3; <0 &#8594; set to default) &ensp; [10]
    * **Description:**
Minimum number of iterations in the SOR Poisson solver.
    * **Restriction:**
Only applicable when adopting the compilation option
[[POT_SCHEME | Installation:-Simulation-Options#POT_SCHEME]]=SOR.

<a name="MG_MAX_ITER"></a>
* #### `MG_MAX_ITER` &ensp; (&#8805;0; <0 &#8594; set to default) &ensp; [single precision=10, double precision=20]
    * **Description:**
Maximum number of iterations in the multigrid Poisson solver.
The default value depends on the adopted floating-point accuracy (`FLOAT8`).
    * **Restriction:**
Only applicable when adopting the compilation option
[[POT_SCHEME | Installation:-Simulation-Options#POT_SCHEME]]=MG.

<a name="MG_NPRE_SMOOTH"></a>
* #### `MG_NPRE_SMOOTH` &ensp; (&#8805;0; <0 &#8594; set to default) &ensp; [3]
    * **Description:**
Number of pre-smoothing steps in the multigrid Poisson solver.
    * **Restriction:**
Only applicable when adopting the compilation option
[[POT_SCHEME | Installation:-Simulation-Options#POT_SCHEME]]=MG.

<a name="MG_NPOST_SMOOTH"></a>
* #### `MG_NPOST_SMOOTH` &ensp; (&#8805;0; <0 &#8594; set to default) &ensp; [3]
    * **Description:**
Number of post-smoothing steps in the multigrid Poisson solver.
    * **Restriction:**
Only applicable when adopting the compilation option
[[POT_SCHEME | Installation:-Simulation-Options#POT_SCHEME]]=MG.

<a name="MG_TOLERATED_ERROR"></a>
* #### `MG_TOLERATED_ERROR` &ensp; (&#8805;0.0; <0.0 &#8594; set to default) &ensp; [single precision=1e-6, double precision=1e-15]
    * **Description:**
Maximum tolerable error in the multigrid Poisson solver.
    * **Restriction:**
Only applicable when adopting the compilation option
[[POT_SCHEME | Installation:-Simulation-Options#POT_SCHEME]]=MG.

<a name="OPT__GRA_P5_GRADIENT"></a>
* #### `OPT__GRA_P5_GRADIENT` &ensp; (0=off, 1=on) &ensp; [0]
    * **Description:**
Use 5-point instead of 3-point gradient for calculating the
gravitational acceleration from potential.
*This functionality is only experimental.*
    * **Restriction:**
Must manually set `#define GRA_GHOST_SIZE 2` (and `#define USG_GHOST_SIZE 2`
as well when adopting the compilation option
[[UNSPLIT_GRAVITY | Installation:-Simulation-Options#UNSPLIT_GRAVITY]])
in the header file `Macro.h`. Unsupported for particle update.

<a name="OPT__SELF_GRAVITY"></a>
* #### `OPT__SELF_GRAVITY` &ensp; (0=off, 1=on) &ensp; [1]
    * **Description:**
Enable self-gravity.
    * **Restriction:**

<a name="OPT__EXT_ACC"></a>
* #### `OPT__EXT_ACC` &ensp; (0=off, 1=on) &ensp; [0]
    * **Description:**
Add external acceleration. See
[External Acceleration/Potential](#external-accelerationpotential)
for how to specify external acceleration.
    * **Restriction:**
Not applicable to the wave dark matter simulations
([[MODEL | Installation:-Simulation-Options#MODEL]]=ELBDM).

<a name="OPT__EXT_POT"></a>
* #### `OPT__EXT_POT` &ensp; (0=off, 1=on) &ensp; [0]
    * **Description:**
Add external potential. See
[External Acceleration/Potential](#external-accelerationpotential)
for how to specify external potential.
    * **Restriction:**


## Remarks

### External Acceleration/Potential
Follow the steps below to add external acceleration. Get familiar with the
general procedure of
[[Adding Problem-specific Functionalities | Adding-New-Simulations#vi-add-problem-specific-functionalities]]
first and be aware that adding external acceleration/potential takes a few extra steps
in order to utilize GPUs.

1. Set [OPT__GRAVITY_TYPE](#OPT__GRAVITY_TYPE)=2/3.
2. Go to your new test problem folder and copy the built-in point-mass acceleration
routine as a template:
   ```
   cp ../../../SelfGravity/CPU_Gravity/CPU_ExtAcc_PointMass.cpp ExtAcc_NewProblem.cpp
   ```
3. Edit `ExtAcc_NewProblem.cpp` to
   * Replace the keyword `PointMass` by `NewProblem` (or whatever appropriate).
   * Edit the routine `ExtAcc_NewProblem()`, which should return the external
     acceleration `Acc[]` at `(x, y, z, Time)`.
4. Link `ExtAcc_NewProblem.cpp` to a corresponding CUDA source file:
   ```
   ln -s ExtAcc_NewProblem.cpp ExtAcc_NewProblem.cu
   ```
   This avoids writing redundant codes for CPU and GPU runs separately.
5. Edit your problem source file (e.g., `Init_TestProb_Hydro_NewProblem.cpp`) to
   * Add a function `Init_ExtAccAuxArray_NewProblem()` for setting up the
     auxiliary array `ExtAcc_AuxArray[]`, which will be automatically
     passed to `ExtAcc_NewProblem()` as the input array `UserArray[]`. For example,
     see `src/SelfGravity/Init_ExtAccAuxArray_PointMass.cpp`. The array size is
     set by `EXT_ACC_NAUX_MAX` in `include/Macro.h` (default is 10).
   * Declare function prototypes on top of the file:
      ```C++
      void SetCPUExtAcc_NewProblem( ExtAcc_t &CPUExtAcc_Ptr );
      # ifdef GPU
      void SetGPUExtAcc_NewProblem( ExtAcc_t &GPUExtAcc_Ptr );
      # endif
      ```
   * Set up the following function pointers in your problem initialization
   function (e.g., `Init_TestProb_Hydro_NewProblem`):
      ```C++
      # ifdef GRAVITY
         Init_ExtAccAuxArray_Ptr = Init_ExtAccAuxArray_NewProblem;
         SetCPUExtAcc_Ptr        = SetCPUExtAcc_NewProblem;
      #  ifdef GPU
         SetGPUExtAcc_Ptr        = SetGPUExtAcc_NewProblem;
      #  endif // #ifdef GPU
      # endif // #ifdef GRAVITY
      ```

Adding external potential can be done in a very similar way.
Enable [OPT__EXTERNAL_POT](#OPT__EXTERNAL_POT) and then follw the procedure
above except for replacing the keyword `Acc` by `Pot`.


**Caution: Hydrodynamic simulations
(i.e., [[MODEL | Installation:-Simulation-Options#MODEL]]=HYDRO)
only supports external acceleration while wave dark matter simulations
(i.e., [[MODEL | Installation:-Simulation-Options#MODEL]]=ELBDM)
only supports external potential.**


<br>

## Links
* [[Main page of Runtime Parameters | Runtime-Parameters]]