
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
* #### `MPI_NRANK` &ensp; (&#8805;1) &ensp; [none]
    * **Description:**
Total number of MPI processes.
    * **Restriction:**
Currently there are several restrictions on the combination of
([MPI_NRANK](#MPI_NRANK), [MPI_NRANK_X](#MPI_NRANK_X),
[MPI_NRANK_Y](#MPI_NRANK_Y), [MPI_NRANK_Z](#MPI_NRANK_Z)).
See [Constraints on the Number of MPI Processes](#constraints-on-the-number-of-mpi-processes)
for details. 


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


## Remarks

### Constraints on the Number of MPI Processes
One must ensure
* **`MPI_NRANK == MPI_NRANK_X*MPI_NRANK_Y*MPI_NRANK_Z`**
* **`(NX0_TOT_? / MPI_NRANK_?) % 16 == 0`, where `?` represents `X/Y/Z`
and `%` is the integer modulus operator.**

For example, for
```
NX0_TOT_X        32      # number of root-level cells along x
NX0_TOT_Y        32      # number of root-level cells along y
NX0_TOT_Z        32      # number of root-level cells along z
```

one must set `NX0_TOT_?` to 1 or 2. These restrictions will
be removed in the near future.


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