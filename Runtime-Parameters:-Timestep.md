This page describes the timestep constraints.


## Compilation Options

Related options: none


## Runtime Parameters

Parameters described on this page:
[DT__FLUID](#DT__FLUID), &nbsp;
[DT__FLUID_INIT](#DT__FLUID_INIT), &nbsp;
[DT__GRAVITY](#DT__GRAVITY), &nbsp;
[DT__PHASE](#DT__PHASE), &nbsp;
[DT__PARVEL](#DT__PARVEL), &nbsp;
[DT__PARVEL_MAX](#DT__PARVEL_MAX), &nbsp;
[DT__PARACC](#DT__PARACC), &nbsp;
[DT__MAX_DELTA_A](#DT__MAX_DELTA_A), &nbsp;
[DT__SYNC_PARENT_LV](#DT__SYNC_PARENT_LV), &nbsp;
[DT__SYNC_CHILDREN_LV](#DT__SYNC_CHILDREN_LV), &nbsp;
[OPT__DT_USER](#OPT__DT_USER), &nbsp;
[OPT__DT_LEVEL](#OPT__DT_LEVEL), &nbsp;
[OPT__RECORD_DT](#OPT__RECORD_DT), &nbsp;
[AUTO_REDUCE_DT](#AUTO_REDUCE_DT), &nbsp;
[AUTO_REDUCE_DT_FACTOR](#AUTO_REDUCE_DT_FACTOR), &nbsp;
[AUTO_REDUCE_DT_FACTOR_MIN](#AUTO_REDUCE_DT_FACTOR_MIN) &nbsp;


Other related parameters:
[[]] &nbsp;


Parameters below are shown in the format: &ensp; **`Name` &ensp; (Valid Values) &ensp; [Default Value]**

<a name="DT__FLUID"></a>
* #### `DT__FLUID` &ensp; (&#8805;0.0; <0.0 &#8594; set to default) &ensp; [-1.0]
    * **Description:**
Courant–Friedrichs–Lewy (CFL) safety factor for the hydrodynamic solver.
The default value and stable regime depend on the adopted
[[fluid scheme | Installation:-Simulation-Options#FLU_SCHEME]].
See Section 2.6, Eqs. [1-2] in the [GAMER-2 code paper](https://arxiv.org/abs/1712.07070) for details.
    * **Restriction:**

<a name="DT__FLUID_INIT"></a>
* #### `DT__FLUID_INIT` &ensp; (&#8805;0.0; <0.0 &#8594; set to default) &ensp; [[DT__FLUID](#DT__FLUID)]
    * **Description:**
CFL safety factor for the hydrodynamic solver _at the first step_. This could be
useful for the cases where the first step requires a much smaller timestep.
    * **Restriction:**
Useless for restart.

<a name="DT__GRAVITY"></a>
* #### `DT__GRAVITY` &ensp; (&#8805;0.0; <0.0 &#8594; set to default) &ensp; [-1.0]
    * **Description:**
Safety factor when determining timestep from the gravitational acceleration of fluid.
See Section 2.6, Eqs. [3] in the [GAMER-2 code paper](https://arxiv.org/abs/1712.07070) for details.
    * **Restriction:**

<a name="DT__PARVEL"></a>
* #### `DT__PARVEL` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="DT__PARVEL_MAX"></a>
* #### `DT__PARVEL_MAX` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="DT__PARACC"></a>
* #### `DT__PARACC` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="DT__MAX_DELTA_A"></a>
* #### `DT__MAX_DELTA_A` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="DT__SYNC_PARENT_LV"></a>
* #### `DT__SYNC_PARENT_LV` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="DT__SYNC_CHILDREN_LV"></a>
* #### `DT__SYNC_CHILDREN_LV` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__DT_USER"></a>
* #### `OPT__DT_USER` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__DT_LEVEL"></a>
* #### `OPT__DT_LEVEL` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__RECORD_DT"></a>
* #### `OPT__RECORD_DT` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="AUTO_REDUCE_DT"></a>
* #### `AUTO_REDUCE_DT` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="AUTO_REDUCE_DT_FACTOR"></a>
* #### `AUTO_REDUCE_DT_FACTOR` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<a name="AUTO_REDUCE_DT_FACTOR_MIN"></a>
* #### `AUTO_REDUCE_DT_FACTOR_MIN` &ensp; () &ensp; []
    * **Description:**
    * **Restriction:**

<br>

## Links
* [[Main page of Runtime Parameters | Runtime Parameters]]
