This page describes various equation of states (EoS) supported by the
compilation option [[EOS | Installation: Simulation-Options#EOS]].

* [Constant-Gamma EoS](#constant-gamma-eos)
* [User-Specified EoS](#user-specified-eos)


## Constant-Gamma EoS
This EoS models an ideal gas with a constant adiabatic index [[gamma | Hydro#gamma]].


## User-Specified EoS
Follow the steps below to define your own EoS when
[[adding a new simulation | Adding-New-Simulations]] (let's call it `NewProblem`).
1. Go to the new test problem folder.
   
    ```C++
    cd src/TestProblem/Hydro/NewProblem
    ```

2. Copy the EoS template.

    ```C++
    cp ../../../EoS/User_Template/CPU_EoS_User_Template.cpp CPU_EoS_NewProblem.cpp
    ln -s CPU_EoS_NewProblem.cpp GPU_EoS_NewProblem.cu # CPU and GPU codes share the same EoS source file
    ```

3. Edit the EoS source file `CPU_EoS_NewProblem.cpp`.
    1. Rename `User_Template` as `NewProblem`. For example, with the `vim` editor
you can do `%s/User_Template/NewProblem/g` in the command line mode.
    
    2. [Optional] Set the auxiliary array `AuxArray[]` in `void EoS_SetAuxArray_User_NewProblem()`.
This array must be constant across the simulation period and domain and will be passed to
all EoS conversion functions automatically (see below). The array size is set by `EOS_NAUX_MAX`
in `include/Macro.h` (which is 10 by default).

    3. **Implement the following EoS conversion functions**.
        * `EoS_DensEint2Pres_NewProblem()`: convert gas mass density and internal energy density to gas pressure
        * `EoS_DensPres2Eint_NewProblem()`: convert gas mass density and pressure to gas internal energy density
        * `EoS_DensPres2CSqr_NewProblem()`: convert gas mass density and pressure to sound speed squared

        **Caution:**
        * All conversion functions must be thread-safe and not use any global variable.
        * When an EoS conversion function fails, it is recommended to return `NAN`
in order to trigger auto-correction such as [[OPT__1ST_FLUX_CORR | Hydro#OPT__1ST_FLUX_CORR]]
and [[AUTO_REDUCE_DT | Runtime-Parameters:-Timestep#AUTO_REDUCE_DT]].


<br>

## Links
* [[Main page of Runtime Parameters | Runtime Parameters]]
* [[Hydro |hydro]]
