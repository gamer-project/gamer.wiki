This page describes the supported interpolation schemes for grid refinement
and preparing ghost zones around coarse-fine boundaries.


## Compilation Options

Related options: None


## Runtime Parameters

Parameters described on this page:
[OPT__INT_TIME](#OPT__INT_TIME), &nbsp;
[OPT__FLU_INT_SCHEME](#OPT__FLU_INT_SCHEME), &nbsp;
[OPT__REF_FLU_INT_SCHEME](#OPT__REF_FLU_INT_SCHEME), &nbsp;
[OPT__POT_INT_SCHEME](#OPT__POT_INT_SCHEME), &nbsp;
[OPT__RHO_INT_SCHEME](#OPT__RHO_INT_SCHEME), &nbsp;
[OPT__GRA_INT_SCHEME](#OPT__GRA_INT_SCHEME), &nbsp;
[OPT__REF_POT_INT_SCHEME](#OPT__REF_POT_INT_SCHEME), &nbsp;
[INT_MONO_COEFF](#INT_MONO_COEFF), &nbsp;

Other related parameters: None

<a name="INT_TABLE"></a>
Supported interpolation schemes:

| ID | Interpolation Scheme|
|---:|:---|
|-1 | Set to default|
|1 | 3D MinMod limiter|
|2 | 1D MinMod limiter|
|3 | vanLeer limiter|
|4 | Conservative quadratic|
|5 | Non-conservative quadratic|
|6 | Conservative quartic|
|7 | Non-conservative quartic|


Parameters below are shown in the format: &ensp; **`Name` &ensp; (Valid Values) &ensp; [Default Value]**


<a name="OPT__INT_TIME"></a>
* #### `OPT__INT_TIME` &ensp; (0=off, 1=on) &ensp; [1]
    * **Description:**
Enable temporal interpolation when preparing ghost zones.
    * **Restriction:**
Only applicable when adopting the adaptive timestep
(i.e., [[OPT__DT_LEVEL | Runtime-Parameters:-Timestep#OPT__DT_LEVEL]]=2/3).

<a name="OPT__FLU_INT_SCHEME"></a>
* #### `OPT__FLU_INT_SCHEME` &ensp; (see [Supported interpolation schemes](#INT_TABLE)) &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__REF_FLU_INT_SCHEME"></a>
* #### `OPT__REF_FLU_INT_SCHEME` &ensp; (see [Supported interpolation schemes](#INT_TABLE)) &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__POT_INT_SCHEME"></a>
* #### `OPT__POT_INT_SCHEME` &ensp; (only 4 & 5 in [Supported interpolation schemes](#INT_TABLE)) &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__RHO_INT_SCHEME"></a>
* #### `OPT__RHO_INT_SCHEME` &ensp; (see [Supported interpolation schemes](#INT_TABLE)) &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__GRA_INT_SCHEME"></a>
* #### `OPT__GRA_INT_SCHEME` &ensp; (see [Supported interpolation schemes](#INT_TABLE)) &ensp; []
    * **Description:**
    * **Restriction:**

<a name="OPT__REF_POT_INT_SCHEME"></a>
* #### `OPT__REF_POT_INT_SCHEME` &ensp; (see [Supported interpolation schemes](#INT_TABLE)) &ensp; []
    * **Description:**
    * **Restriction:**

<a name="INT_MONO_COEFF"></a>
* #### `INT_MONO_COEFF` &ensp; (1.0 &#8804; input &#8804; 4.0) &ensp; [2.0]
    * **Description:**
    * **Restriction:**


## Remarks


<br>

## Links
* [[Main page of Runtime Parameters | Runtime Parameters]]