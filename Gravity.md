
## Compilation Options

Related options: `GRAVITY`, `POT_SCHEME`, `STORE_POT_GHOST`, `UNSPLIT_GRAVITY`, `COMOVING`

See [[Installation: Gravity Options | Installation: Simulation-Options#gravity-options]] for details.


## Runtime Parameters

Related parameters:
[`OPT__BC_POT`](#OPT__BC_POT),
[`GFUNC_COEFF0`](#GFUNC_COEFF0),
[`NEWTON_G`](#NEWTON_G)

Parameters below are shown in the format: **`name` (valid values) [default value]**. See also [[Runtime Parameters]].

 <a name="OPT__BC_POT"></a>
* #### `OPT__BC_POT` &ensp; (1=periodic, 2=isolated) &ensp; [none]
    * **Description:**
Gravity boundary condition.
    * **Restriction:**

<a name="GFUNC_COEFF0"></a>
* #### `GFUNC_COEFF0` &ensp; (uncontrained; <0.0 &#8594; set to default) &ensp; [depend]
    * **Description:**
Green's function coefficient for calculating the "self"
gravitational potential of each cell (i.e., the gravitational
potential contribution from the mass within the same cell).
The default value depends on the particle interpolation scheme
(`PAR_INTERP`). Set GFUNC_COEFF0=0.0 to exclude the self-potential.
    * **Restriction:**
Only applicable to the isolated boundary condition.

<a name="NEWTON_G"></a>
* #### `NEWTON_G` &ensp; (>0.0) &ensp; [conform to the unit system set by `OPT__UNIT`]
    * **Description:**
Gravitational constant.
    * **Restriction:**
No default when `OPT__UNIT` is off.


## Notes


<br>

## Links