Parameters described on this page:
[OPT__VERBOSE](#OPT__VERBOSE), &nbsp;
[OPT__TIMING_BARRIER](#OPT__TIMING_BARRIER), &nbsp;
[OPT__TIMING_BALANCE](#OPT__TIMING_BALANCE), &nbsp;
[OPT__TIMING_MPI](#OPT__TIMING_MPI), &nbsp;
[OPT__RECORD_MEMORY](#OPT__RECORD_MEMORY), &nbsp;
[OPT__RECORD_PERFORMANCE](#OPT__RECORD_PERFORMANCE), &nbsp;
[OPT__MANUAL_CONTROL](#OPT__MANUAL_CONTROL), &nbsp;
[OPT__RECORD_USER](#OPT__RECORD_USER), &nbsp;
[OPT__OPTIMIZE_AGGRESSIVE](#OPT__OPTIMIZE_AGGRESSIVE), &nbsp;
[OPT__CK_REFINE](#OPT__CK_REFINE), &nbsp;
[OPT__CK_PROPER_NESTING](#OPT__CK_PROPER_NESTING), &nbsp;
[OPT__CK_CONSERVATION](#OPT__CK_CONSERVATION), &nbsp;
[OPT__CK_NORMALIZE_PASSIVE](#OPT__CK_NORMALIZE_PASSIVE), &nbsp;
[OPT__CK_RESTRICT](#OPT__CK_RESTRICT), &nbsp;
[OPT__CK_FINITE](#OPT__CK_FINITE), &nbsp;
[OPT__CK_PATCH_ALLOCATE](#OPT__CK_PATCH_ALLOCATE), &nbsp;
[OPT__CK_FLUX_ALLOCATE](#OPT__CK_FLUX_ALLOCATE), &nbsp;
[OPT__CK_NEGATIVE](#OPT__CK_NEGATIVE), &nbsp;
[OPT__CK_MEMFREE](#OPT__CK_MEMFREE), &nbsp;
[OPT__CK_PARTICLE](#OPT__CK_PARTICLE), &nbsp;


Parameters below are shown in the format: &ensp; **`Name` &ensp; (Valid Values) &ensp; [Default Value]**

<a name="OPT__VERBOSE"></a>
* #### `OPT__VERBOSE` &ensp; (0=off, 1=on) &ensp; [0]
    * **Description:**
Show details of the simulation progress.
    * **Restriction:**

<a name="OPT__TIMING_BARRIER"></a>
* #### `OPT__TIMING_BARRIER` &ensp; (0=off, 1=on; <0 &#8594; set to default) &ensp; [-1]
    * **Description:**
Synchronize all MPI processes (by invoking `MPI_Barrier()`) before timing. It will lead to
more accurate timing results but may also deteriorate the performance.
    * **Restriction:**
Only applicable when enabling the compilation option
[[TIMING | Installation: Simulation-Options#TIMING]].

<a name="OPT__TIMING_BALANCE"></a>
* #### `OPT__TIMING_BALANCE` &ensp; (0=off, 1=on) &ensp; [0]
    * **Description:**
Record the maximum and minimum times consumed by various major routines among
all MPI processes to check load balancing. The results will be recorded in the file
[[Record__Timing | Simulation-Logs:-Record__Timing]].
    * **Restriction:**
Only applicable when enabling the compilation option
[[TIMING | Installation: Simulation-Options#TIMING]].

<a name="OPT__TIMING_MPI"></a>
* #### `OPT__TIMING_MPI` &ensp; (0=off, 1=on) &ensp; [0]
    * **Description:**
Record the MPI bandwidth achieved by various MPI calls in the file
[[Record__TimingMPI_Rank* | Simulation-Logs:-Record__TimingMPI_Rank*]].
    * **Restriction:**
Only applicable when enabling both the compilation options
[[TIMING | Installation: Simulation-Options#TIMING]]
and
[[LOAD_BALANCE | Installation: Simulation-Options#LOAD_BALANCE]].

<a name="OPT__RECORD_MEMORY"></a>
* #### `OPT__RECORD_MEMORY` &ensp; (0=off, 1=on) &ensp; [1]
    * **Description:**
Record the total memory consumption of each MPI process in the file
[[Record__MemInfo | Simulation-Logs:-Record__MemInfo]].
    * **Restriction:**

<a name="OPT__RECORD_PERFORMANCE"></a>
* #### `OPT__RECORD_PERFORMANCE` &ensp; (0=off, 1=on) &ensp; [1]
    * **Description:**
Record the code performance in the file
[[Record__Performance | Simulation-Logs:-Record__Performance]].
    * **Restriction:**
Only applicable when enabling the compilation option
[[TIMING | Installation: Simulation-Options#TIMING]].

<a name="OPT__MANUAL_CONTROL"></a>
* #### `OPT__MANUAL_CONTROL` &ensp; (0=off, 1=on) &ensp; [1]
    * **Description:**
Support enforcing data dump and/or terminating simulations during the runtime. See
[[ Enforcing Outputs | Outputs#enforcing-outputs]] and
[[Terminating Simulations | Running-the-Code#terminating-simulations]]
for details.
    * **Restriction:**

<a name="OPT__RECORD_USER"></a>
* #### `OPT__RECORD_USER` &ensp; (0=off, 1=on) &ensp; [0]
    * **Description:**
Perform user-specified simulation diagnostics. See
[[Problem Specific Diagnostics | Adding-New-Simulations#problem-specific-diagnostics]]
for details.
    * **Restriction:**

<a name="OPT__OPTIMIZE_AGGRESSIVE"></a>
* #### `OPT__OPTIMIZE_AGGRESSIVE` &ensp; (0=off, 1=on) &ensp; [0]
    * **Description:**
Apply aggressive performance optimizations. This feature is experimental.
    * **Restriction:**

<a name="OPT__CK_REFINE"></a>
* #### `OPT__CK_REFINE` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__CK_PROPER_NESTING"></a>
* #### `OPT__CK_PROPER_NESTING` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__CK_CONSERVATION"></a>
* #### `OPT__CK_CONSERVATION` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__CK_NORMALIZE_PASSIVE"></a>
* #### `OPT__CK_NORMALIZE_PASSIVE` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__CK_RESTRICT"></a>
* #### `OPT__CK_RESTRICT` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__CK_FINITE"></a>
* #### `OPT__CK_FINITE` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__CK_PATCH_ALLOCATE"></a>
* #### `OPT__CK_PATCH_ALLOCATE` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__CK_FLUX_ALLOCATE"></a>
* #### `OPT__CK_FLUX_ALLOCATE` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__CK_NEGATIVE"></a>
* #### `OPT__CK_NEGATIVE` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__CK_MEMFREE"></a>
* #### `OPT__CK_MEMFREE` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__CK_PARTICLE"></a>
* #### `OPT__CK_PARTICLE` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**


## Remarks


<br>

## Links
* [[Main page of Runtime Parameters | Runtime Parameters]]