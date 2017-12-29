TBF.


## Snapshots

* [[HDF5 Snapshots | Outputs:-HDF5-Snaptshots]]
* [[Simple Binary Snapshots | Outputs:-Simple-Binary-Snapshots]]


## Log Files

* [[Record__Conservation | Outputs:-Record__Conservation]]

* [[Record__Dump | Outputs:-Record__Dump]]

* [[Record__LoadBalance | Outputs:-Record__LoadBalance]]

* [[Record__MemInfo | Outputs:-Record__MemInfo]]

* [[Record__NCorrUnphy | Outputs:-Record__NCorrUnphy]]

* [[Record__Note | Outputs:-Record__Note]]

* [[Record__PatchCount | Outputs:-Record__PatchCount]]

* [[Record__ParticleCount | Outputs:-Record__ParticleCount]]

* [[Record__Performance | Outputs:-Record__Performance]]

* [[Record__TimeStep | Outputs:-Record__TimeStep]]

* [[Record__Timing | Outputs:-Record__Timing]]

* [[Record__TimingMPI_Rank* | Outputs:-Record__TimingMPI_Rank*]]


## Compilation Options

Related options:
[[SUPPORT_HDF5 | Installation: Simulation-Options#SUPPORT_HDF5]] &nbsp;


## Runtime Parameters

Parameters described on this page:
[](#), &nbsp;

Other related parameters: none

Parameters below are shown in the format: &ensp; **`Name` &ensp; (Valid Values) &ensp; [Default Value]**

<a name="OPT__OUTPUT_TOTAL"></a>
* #### `OPT__OUTPUT_TOTAL` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__OUTPUT_PART"></a>
* #### `OPT__OUTPUT_PART` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__OUTPUT_USER"></a>
* #### `OPT__OUTPUT_USER` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__OUTPUT_PAR_TEXT"></a>
* #### `OPT__OUTPUT_PAR_TEXT` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__OUTPUT_BASEPS"></a>
* #### `OPT__OUTPUT_BASEPS` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__OUTPUT_BASE"></a>
* #### `OPT__OUTPUT_BASE` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__OUTPUT_POT"></a>
* #### `OPT__OUTPUT_POT` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__OUTPUT_PAR_DENS"></a>
* #### `OPT__OUTPUT_PAR_DENS` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__OUTPUT_MODE"></a>
* #### `OPT__OUTPUT_MODE` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OUTPUT_STEP"></a>
* #### `OUTPUT_STEP` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OUTPUT_DT"></a>
* #### `OUTPUT_DT` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OUTPUT_PART_X"></a>
* #### `OUTPUT_PART_X` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OUTPUT_PART_Y"></a>
* #### `OUTPUT_PART_Y` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OUTPUT_PART_Z"></a>
* #### `OUTPUT_PART_Z` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="INIT_DUMPID"></a>
* #### `INIT_DUMPID` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**


## Remarks

### Enforce Output

Typically, the simulation output interval is controlled by
[OUTPUT_STEP](#OUTPUT_STEP),
[OUTPUT_DT](#OUTPUT_DT), or the timetable
[[Input__DumpTable | Runtime Parameters#input__dumptable]]
depending on
[OPT__OUTPUT_MODE](#OPT__OUTPUT_MODE).
One can also enforce output by creating a file named
`DUMP_GAMER_DUMP` (e.g., using `touch DUMP_GAMER_DUMP`) in the same
directory as the executable `gamer`. The program will check the existence
of this file after every root-level update. If it is detected, the
program will output data (assuming at least one of the output options described
on this page is enabled) and delete the file `DUMP_GAMER_DUMP`.
Note that this functionality is supported only when the runtime parameter
[[OPT__MANUAL_CONTROL | Runtime-Parameters:-Miscellaneous#OPT__MANUAL_CONTROL]]
is on.


<br>

## Links
* [[Main page of Runtime Parameters | Runtime Parameters]]