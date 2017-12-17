
## Compilation Options

Related options:
[[SERIAL | Installation: Simulation-Options#SERIAL]], &nbsp;
[[LOAD_BALANCE | Installation: Simulation-Options#LOAD_BALANCE]], &nbsp;
[[OPENMP | Installation: Simulation-Options#OPENMP]] &nbsp;

## Runtime Parameters

Parameters described on this page:
[](#), &nbsp;


Other related parameters:
[[ | #]], &nbsp;

Parameters below are shown in the format: &ensp; **`Name` &ensp; (Valid Values) &ensp; [Default Value]**

<a name="MPI_NRANK"></a>
* #### `MPI_NRANK` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="MPI_NRANK_X"></a>
* #### `MPI_NRANK_X` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="MPI_NRANK_Y"></a>
* #### `MPI_NRANK_Y` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="MPI_NRANK_Z"></a>
* #### `MPI_NRANK_Z` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OMP_NTHREAD"></a>
* #### `OMP_NTHREAD` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="LB_INPUT__WLI_MAX"></a>
* #### `LB_INPUT__WLI_MAX` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="LB_INPUT__PAR_WEIGHT"></a>
* #### `LB_INPUT__PAR_WEIGHT` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__RECORD_LOAD_BALANCE"></a>
* #### `OPT__RECORD_LOAD_BALANCE` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__MINIMIZE_MPI_BARRIER"></a>
* #### `OPT__MINIMIZE_MPI_BARRIER` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name=""></a>
* #### `` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**


## Remarks

### External Library Configurations
Make sure that both the external libraries FFTW2
(required by the compile-time option [[GRAVITY | Installation: Simulation-Options#GRAVITY]])
and GRACKLE
(required by the compile-time option [[SUPPORT_GRACKLE| Installation: Simulation-Options#SUPPORT_GRACKLE]])
are configured consistently with GAMER. See
[[Library Configurations | Installation:-External-Libraries#library-configurations]]
for details.



<br>

## Links
* [[How to run the code | Running the code]]
* [[Main page of Runtime Parameters | Runtime Parameters]]



<!---
How to set the number of threads
1) OMP_NUM_THREADS environment variable
2) OMP_NTHREAD runtime variable

Grackle must be compiled with OpenMP as well

See optimization

Validate different threads are bound to different CPU cores

Related parameter: OPT__INIT_GRID_WITH_OMP
--->