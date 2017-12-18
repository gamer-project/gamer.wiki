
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
See [Constraints on the Number of MPI Processes](#constraints-on-the-number-of-mpi-processes)
for details.
This parameter will be automatically reset to 1 when enabling the compilation option
[[SERIAL | Installation: Simulation-Options#SERIAL]].


<a name="MPI_NRANK_X"></a>
* #### `MPI_NRANK_X` &ensp; (&#8805;1) &ensp; [none]
    * **Description:**
Number of MPI processes along the x-direction for the rectangular
domain decomposition adopted when constructing the initial condition.
    * **Restriction:**
See [Constraints on the Number of MPI Processes](#constraints-on-the-number-of-mpi-processes)
for details. This parameter is useless during restart (i.e.,
[[OPT__INIT | Runtime Parameters:-Initialization#OPT__INIT]]=2)
and will be automatically reset to 1 when enabling the compilation option
[[SERIAL | Installation: Simulation-Options#SERIAL]].

<a name="MPI_NRANK_Y"></a>
* #### `MPI_NRANK_Y` &ensp; (&#8805;1) &ensp; [none]
    * **Description:**
Similar to [MPI_NRANK_X](#MPI_NRANK_X), but along the y-direction.
    * **Restriction:**
Same as the restriction on [MPI_NRANK_X](#MPI_NRANK_X).

<a name="MPI_NRANK_Z"></a>
* #### `MPI_NRANK_Z` &ensp; (&#8805;1) &ensp; [none]
    * **Description:**
Similar to [MPI_NRANK_X](#MPI_NRANK_X), but along the z-direction.
    * **Restriction:**
Same as the restriction on [MPI_NRANK_X](#MPI_NRANK_X).

<a name="OMP_NTHREAD"></a>
* #### `OMP_NTHREAD` &ensp; (&#8805;1; <1 &#8594; set to default ) &ensp; [max]
    * **Description:**
Number of OpenMP threads associated with each MPI process. The default
is set to the maximum number of threads available, which can be controlled
by the environment variable `OMP_NUM_THREADS`.
Having `OMP_NTHREAD=1` is equivalent to disabling the OpenMP parallelization.
See also [Hybrid MPI/OpenMP/GPU](#hybrid-mpiopenmpgpu) and
[MPI Binding and Thread Affinity](#mpi-binding-and-thread-affinity).
    * **Restriction:**
Only applicable when enabling the compilation option
[[OPENMP | Installation: Simulation-Options#OPENMP]].

<a name="OPT__INIT_GRID_WITH_OMP"></a>
* #### `OPT__INIT_GRID_WITH_OMP` &ensp; (0=off, 1=on) &ensp; [1]
    * **Description:**
Whether or not to enable OpenMP when assigning the initial condition
of different grid patches. In can be enabled in most cases unless,
for example, the initial condition setup involves random numbers.
    * **Restriction:**
Only applicable when enabling the compilation option
[[OPENMP | Installation: Simulation-Options#OPENMP]].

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

There are currently several restrictions on the adopted combination of
([MPI_NRANK](#MPI_NRANK), [MPI_NRANK_X](#MPI_NRANK_X),
[MPI_NRANK_Y](#MPI_NRANK_Y), [MPI_NRANK_Z](#MPI_NRANK_Z)) and
([[NX0_TOT_X | Runtime Parameters:-General#NX0_TOT_X]],
 [[NX0_TOT_Y | Runtime Parameters:-General#NX0_TOT_Y]],
 [[NX0_TOT_Z | Runtime Parameters:-General#NX0_TOT_Z]]).
One must ensure
* **`MPI_NRANK == MPI_NRANK_X*MPI_NRANK_Y*MPI_NRANK_Z`**
* **`(NX0_TOT_? / MPI_NRANK_?) % 16 == 0`, where `?` represents `X/Y/Z`
and `%` is the integer modulus operator**
* **`MPI_NRANK` must be the same as the number of MPI processes specified by `mpirun` (or other similar commands)**

For example, for
```
NX0_TOT_X        96      # number of root-level cells along x
NX0_TOT_Y        64      # number of root-level cells along y
NX0_TOT_Z        16      # number of root-level cells along z
```
one can only set `MPI_NRANK_X=1/2/3`, `MPI_NRANK_Y=1/2/4`, and `MPI_NRANK_Z=1`.
If adopting `MPI_NRANK_X=3`, `MPI_NRANK_Y=2`, and `MPI_NRANK_Z=1`, one must set
`MPI_NRANK=3*2*1=6` and run the program with `mpirun -np 6` (or other similar commands).

These restrictions will be removed in the near future.


### Hybrid MPI/OpenMP/GPU

The code does not pose any restrictions on the ratio between the number
of MPI processes per node and the number of OpenMP threads associated
with each MPI process. When using GPUs, the most straightforward way is
to set the total number of MPI processes ([MPI_NRANK](#MPI_NRANK)) equal
to the total number of GPUs you want to use, and then set the number of
OpenMP threads per process ([OMP_NTHREAD](#OMP_NTHREAD)) equal to the
ratio between the number of CPU cores per node and the number of GPUs per
node.

For example, to run a job using 8 nodes, each of which is composed of 2
10-core CPUs and 2 GPUs, you could consider adopting `MPI_NRANK=16` and
`OMP_NTHREAD=10`. This will allow different MPI processes to use different
10-core CPUs and GPUs, and different OpenMP threads of the same MPI process
to use different CPU cores of the same CPU.

Depending on the system specifications, it might be beneficial to allow
multiple MPI processes to access the same GPU. For instance, for the example
above, you could adopt `MPI_NRANK=32` and `OMP_NTHREAD=5`. This will allow
two MPI processes to share the same GPUs while still allow different OpenMP
threads of the same MPI process to use different CPU cores of the same CPU.
See also [[Set and Validate GPU IDs | GPU#set-and-validate-gpu-ids]].

Please also check
[MPI Binding and Thread Affinity](#mpi-binding-and-thread-affinity)
carefully.


### MPI Binding and Thread Affinity

It is important to ensure that different MPI processes and OpenMP
threads access different CPU cores. The recommended setup can vary
from system to system. So please check your system documentation.
One straightforward way to validate it is to use the Linux command
`top` and type `1` to check whether the CPU usage of ALL cores is
close to 100%.

One can also validate the MPI and OpenMP binding by searching for the
keyword "OpenMP" in the log file `Record__Note`. The following example
adopts `MPI_NRANK=8` and `OMP_NTHREAD=10` to run a job on 4 nodes
named golub121-124, each of which is composed of 2 10-core CPUs and 2 GPUs:
```
OpenMP Diagnosis
***********************************************************************************
OMP__SCHEDULE                   DYNAMIC
OMP__SCHEDULE_CHUNK_SIZE        1
OMP__NESTED                     OFF

CPU core IDs of all OpenMP threads (tid == thread ID):
------------------------------------------------------------------------
 Rank        Host  NThread  tid-00  tid-01  tid-02  tid-03  tid-04  tid-05  tid-06  tid-07  tid-08  tid-09
    0    golub121       10       0       2       4       6       8      10      12      14      16      18
    1    golub121       10       1       3       5       7       9      11      13      15      17      19
    2    golub122       10       0       2       4       6       8      10      12      14      16      18
    3    golub122       10       1       3       5       7       9      11      13      15      17      19
    4    golub123       10       0       2       4       6       8      10      12      14      16      18
    5    golub123       10       1       3       5       7       9      11      13      15      17      19
    6    golub124       10       0       2       4       6       8      10      12      14      16      18
    7    golub124       10       1       3       5       7       9      11      13      15      17      19
***********************************************************************************
```
Check the following things:
* **The number under `NThread` is the same as the runtime parameter
[OMP_NTHREAD](#OMP_NTHREAD)**
* **Different OpenMP threads use different CPU cores**

To achieve an optimal performance, it is also important to take into
account thread affinity and non-uniform memory access (NUMA).
Generally, it is recommended to have OpenMP threads running in the
same NUMA domain to improve memory affinity. But one still needs
to experiment with different congurations to fine-tune the performance.
The Linux command `lscpu` can be used to display information about
your CPU architecture. For example, on a node with 2 10-core CPUs
(as the example given above), it shows
```
...
CPU(s):                20
On-line CPU(s) list:   0-19
Thread(s) per core:    1
Core(s) per socket:    10
Socket(s):             2
NUMA node(s):          2
...
NUMA node0 CPU(s):     0,2,4,6,8,10,12,14,16,18
NUMA node1 CPU(s):     1,3,5,7,9,11,13,15,17,19
```
By comparing it with the thread binding information recorded in
the log file `Record__Note` (as described above), it confirms that
in this example different threads in the same MPI process do run
in the same NUM domain.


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
--->