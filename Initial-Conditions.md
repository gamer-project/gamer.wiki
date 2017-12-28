GAMER supports two methods to specify an initial condition (IC):
* [Setting IC from Analytical Functions](#setting-ic-from-analytical-functions)
* [Setting IC from Files](#setting-ic-from-files)


## Setting IC from Analytical Functions

### Grids
Set [OPT__INIT](#OPT__INIT)=1 and edit the following IC function:

* [[TESTPROB_ID | Runtime Parameters:-General#TESTPROB_ID]]=0:
edit the function `Init_Function_User()` in
`src/Model_Hydro/Hydro_Init_ByFunction_AssignData.cpp`.

* [[TESTPROB_ID | Runtime Parameters:-General#TESTPROB_ID]]&#8800;0:
edit a problem-specific initialization function
(usually named `SetGridIC()`). See [[Adding New Simulations]] for details.

The IC function (either `Init_Function_User()` or `SetGridIC()`)
should set the variable `fluid[]` at a given location `x/y/z`
and time `Time`, where `fluid[]` is a 1D array to store different
fluid fields accessible by the keys `DENS`, `MOMX`, `MOMY`, `MOMZ`,
`ENGY` corresponding to gas mass density, momentum density along x/y/z,
and gas energy density (excluding potential energy), respectively.
The following example shows `SetGridIC()` of the blast wave test
(`src/TestProblem/Hydro/BlastWave/Init_TestProb_Hydro_BlastWave.cpp`):

```C++
//-------------------------------------------------------------------------------------------------------
// Function    :  SetGridIC
// Description :  Set the problem-specific initial condition on grids
//
// Note        :  1. This function may also be used to estimate the numerical errors when OPT__OUTPUT_USER is enabled
//                   --> In this case, it should provide the analytical solution at the given "Time"
//                2. This function will be invoked by multiple OpenMP threads when OPENMP is enabled
//                   --> Please ensure that everything here is thread-safe
//                3. Even when DUAL_ENERGY is adopted for HYDRO, one does NOT need to set the dual-energy variable here
//                   --> It will be calculated automatically
//
// Parameter   :  fluid    : Fluid fields to be initialized
//                x/y/z    : Physical coordinates
//                Time     : Physical time
//                lv       : Target refinement level
//                AuxArray : Auxiliary array
//
// Return      :  fluid
//-------------------------------------------------------------------------------------------------------
void SetGridIC( real fluid[], const double x, const double y, const double z, const double Time,
                const int lv, double AuxArray[] )
{

   const double Blast_Engy_Exp_Density = Blast_Engy_Exp/(4.0*M_PI/3.0*Blast_Radius*Blast_Radius*Blast_Radius);
   const double r = SQRT( SQR(x-Blast_Center[0]) + SQR(y-Blast_Center[1]) + SQR(z-Blast_Center[2]) );

   fluid[DENS] = Blast_Dens_Bg;
   fluid[MOMX] = 0.0;
   fluid[MOMY] = 0.0;
   fluid[MOMZ] = 0.0;

   if ( r <= Blast_Radius )   fluid[ENGY] = Blast_Engy_Exp_Density;
   else                       fluid[ENGY] = Blast_Engy_Bg;

} // FUNCTION : SetGridIC
```

If the IC does not have an analytical form and relies on table
interpolation, one can use the helper functions
`Aux_LoadTable()` to load text tables from the disk and
`Mis_InterpolateFromTable()` to conduct linear interpolation.
See `src/TestProblem/Hydro/ClusterMerger_vs_Flash/Init_TestProb_ClusterMerger_vs_Flash.cpp`
for an example.

### Particles

Set [OPT__INIT](#OPT__INIT)=1 and edit the following IC function:

* [[TESTPROB_ID | Runtime Parameters:-General#TESTPROB_ID]]=0:
edit the function `Init_Function_User()` in
`src/Model_Hydro/Hydro_Init_ByFunction_AssignData.cpp`.

* [[TESTPROB_ID | Runtime Parameters:-General#TESTPROB_ID]]&#8800;0:
edit a problem-specific initialization function
(usually named `SetGridIC()`). See [[Adding New Simulations]] for details.

The IC function (either `Init_Function_User()` or `SetGridIC()`)
should set the variable `fluid[]` at a given location `x/y/z`
and time `Time`, where `fluid[]` is a 1D array to store different
fluid fields accessible by the keys `DENS`, `MOMX`, `MOMY`, `MOMZ`,
`ENGY` corresponding to gas mass density, momentum density along x/y/z,
and gas energy density (excluding potential energy), respectively.
The following example shows `SetGridIC()` of the blast wave test
(`src/TestProblem/Hydro/BlastWave/Init_TestProb_Hydro_BlastWave.cpp`):


Edit `Particle/Par_Init_ByFunction.cpp`
when [[TESTPROB_ID | Runtime Parameters:-General#TESTPROB_ID]]=0
or a problem-specific initialization function
when [[TESTPROB_ID | Runtime Parameters:-General#TESTPROB_ID]]&#8800;0.


## Setting IC from Files


## Compilation Options

Related options: none


## Runtime Parameters

Parameters described on this page:
[OPT__INIT](#OPT__INIT), &nbsp;

Other related parameters:
[[PAR_INIT | Particles#PAR_INIT]], &nbsp;
[[OPT__INIT_GRID_WITH_OMP | MPI and OpenMP#OPT__INIT_GRID_WITH_OMP]] &nbsp;

Parameters below are shown in the format: &ensp; **`Name` &ensp; (Valid Values) &ensp; [Default Value]**

<a name="OPT__INIT"></a>
* #### `OPT__INIT` &ensp; (1=function, 2=restart, 3="UM_IC" file) &ensp; [none]
    * **Description:**
Grid initialization method. `OPT__INIT=1`: user-specified function. Edit
`src/Model_Hydro/Hydro_Init_ByFunction_AssignData.cpp:Init_Function_User()`
See PAR_INIT
    * **Restriction:**

<a name="RESTART_LOAD_NRANK"></a>
* #### `RESTART_LOAD_NRANK` &ensp; (>0) &ensp; [1]
    * **Description:**
Number of parallel I/O for restart. In other words, `RESTART_LOAD_NRANK`
MPI processes will load the restart file in parallel.
    * **Restriction:**

<a name="OPT__RESTART_RESET"></a>
* #### `OPT__RESTART_RESET` &ensp; (0=off, 1=on) &ensp; [0]
    * **Description:**
During restart, reset some of the simulation status parameters
(e.g., step, time, snapshot ID) to their initial values as if the
simulation starts over again.
    * **Restriction:**

<a name="OPT__UM_IC_LEVEL"></a>
* #### `OPT__UM_IC_LEVEL` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__UM_IC_NVAR"></a>
* #### `OPT__UM_IC_NVAR` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__UM_IC_DOWNGRADE"></a>
* #### `OPT__UM_IC_DOWNGRADE` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__UM_IC_REFINE"></a>
* #### `OPT__UM_IC_REFINE` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__INIT_RESTRICT"></a>
* #### `OPT__INIT_RESTRICT` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="INIT_SUBSAMPLING_NCELL"></a>
* #### `INIT_SUBSAMPLING_NCELL` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**


## Remarks

### Quick test without choosing a test problem


### How to initialize particles?



<br>

## Links
* [[Runtime Parameters -- input file format and other details | Runtime Parameters]]