This page describes feedback from particles to grids and vice versa.
Please enable the compilation option [[FEEDBACK | Installation: Simulation-Options#FEEDBACK]].


## Compilation Options

Related options:
[[PARTICLE | Installation: Simulation-Options#PARTICLE]], &nbsp;
[[FEEDBACK | Installation: Simulation-Options#FEEDBACK]] &nbsp;


## Runtime Parameters

Parameters described on this page:
[FB_LEVEL](#FB_LEVEL), &nbsp;
[FB_RSEED](#FB_RSEED), &nbsp;
[FB_SNE](#FB_SNE), &nbsp;
[FB_USER](#FB_USER) &nbsp;

Other related parameters:

Parameters below are shown in the format: &ensp; **`Name` &ensp; (Valid Values) &ensp; [Default Value]**

<a name="FB_LEVEL"></a>
* #### `FB_LEVEL` &ensp; (0 &#8804; input < [[NLEVEL | Installation: Simulation-Options#NLEVEL]]; <0 &#8594; set to [[MAX_LEVEL | Runtime Parameters:-Refinement#MAX_LEVEL ]]) &ensp; [-1]
    * **Description:**
AMR level to apply feedback.
    * **Restriction:**
Must be [[MAX_LEVEL | Runtime Parameters:-Refinement#MAX_LEVEL ]] for now.

<a name="FB_RSEED"></a>
* #### `FB_RSEED` &ensp; (&#8805;0) &ensp; [456]
    * **Description:**
Random seed used by feedback. 
    * **Restriction:**

<a name="FB_SNE"></a>
* #### `FB_SNE` &ensp; (0=off, 1=on) &ensp; [0]
    * **Description:**
Supernova explosion feedback.
    * **Restriction:**
Not supported yet.

<a name="FB_USER"></a>
* #### `FB_USER` &ensp; (0=off, 1=on) &ensp; [0]
    * **Description:**
User-defined feedback.
See [Add User-defined Feedback](#add-user-defined-feedback) for details.
    * **Restriction:**


## Remarks

### Add User-defined Feedback
Follow the steps below to define your own EoS when
[[adding a new simulation | Adding-New-Simulations]] named `NewProblem`.

1. Go to the new test problem folder and copy the EoS template.
   
    ```bash
    cd src/TestProblem/Hydro/NewProblem
    cp ../../../EoS/User_Template/CPU_EoS_User_Template.cpp CPU_EoS_NewProblem.cpp
    ln -s CPU_EoS_NewProblem.cpp GPU_EoS_NewProblem.cu # CPU/GPU share the same source file
    ```

2. Edit the EoS source file `CPU_EoS_NewProblem.cpp`.
    1. Rename `User_Template` as `NewProblem`. For example, with the `vim` editor
you can do `%s/User_Template/NewProblem/g` in the command line mode.
    
    2. [Optional] Set the auxiliary array `AuxArray[]` in `void EoS_SetAuxArray_NewProblem()`.
This array must be constant across the simulation period and domain and will be passed to
all EoS conversion functions (see below) automatically. The array size is set by `EOS_NAUX_MAX`
in `include/Macro.h` (default is 10).

    3. **Implement the following EoS conversion functions**.
        * `EoS_DensEint2Pres_NewProblem()`: convert gas mass density and internal energy density to gas pressure.
        * `EoS_DensPres2Eint_NewProblem()`: convert gas mass density and pressure to gas internal energy density.
        * `EoS_DensPres2CSqr_NewProblem()`: convert gas mass density and pressure to sound speed squared.
        * `EoS_DensEint2Temp_NewProblem()`: convert gas mass density and internal energy to gas temperature [OPTIONAL].
        * `EoS_DensTemp2Pres_NewProblem()`: convert gas mass density and temperature to gas pressure [OPTIONAL].
        * `EoS_General_NewProblem()`: general conversion between user-specified input and output variables [OPTIONAL].

        **Caution:**
        * All conversion functions must be thread-safe and not use any global variable.
        * When a conversion function fails, it is recommended to return `NAN`
in order to trigger auto-corrections such as [[OPT__1ST_FLUX_CORR | Hydro#OPT__1ST_FLUX_CORR]]
and [[AUTO_REDUCE_DT | Runtime-Parameters:-Timestep#AUTO_REDUCE_DT]].

3. Edit the problem source file `Init_TestProb_Hydro_NewProblem.cpp` to enable this new EoS.

    1.  Put the following function prototype on the top of this file.

        ```C++
        void EoS_Init_NewProblem();
        ```

    2. Set the EoS function pointer in `Init_TestProb_Hydro_NewProblem()`.

    ```C++
    EoS_Init_Ptr = EoS_Init_NewProblem;
    ```

4. Make sure to set`EOS=EOS_USER` in the `Makefile`.


<br>

## Links
* [[Main page of Runtime Parameters | Runtime Parameters]]