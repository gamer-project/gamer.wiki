GAMER supports two methods to specify an initial condition (IC):
* [Setting IC from Analytical Functions](#setting-ic-from-analytical-functions)
* [Setting IC from Files](#setting-ic-from-files)


## Setting IC from Analytical Functions

Set [OPT__INIT](#OPT__INIT)=1. Edit the function 
`src/Model_Hydro/Hydro_Init_ByFunction_AssignData.cpp`:`Init_Function_User()`

To specify an initial condition from an analytical function


Edit `Particle/Par_Init_ByFunction.cpp`
when [[TESTPROB_ID | Runtime Parameters:-General#TESTPROB_ID]]=0
or a problem-specific initialization function
when [[TESTPROB_ID | Runtime Parameters:-General#TESTPROB_ID]]&#8800;0.

Aux_LoadTable
Mis_InterpolateFromTable
See "ClusterMerger_vs_Flash/Init_TestProb_ClusterMerger_vs_Flash.cpp"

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
* #### `RESTART_LOAD_NRANK` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__RESTART_HEADER"></a>
* #### `OPT__RESTART_HEADER` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__RESTART_RESET"></a>
* #### `OPT__RESTART_RESET` &ensp; () &ensp; []
    * **Description:**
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