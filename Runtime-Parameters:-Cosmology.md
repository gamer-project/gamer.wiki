
## Compilation Options

Related options:
[[COMOVING | Installation: Simulation-Options#COMOVING]] &nbsp;

## Runtime Parameters

Parameters described on this page:
[A_INIT](#A_INIT), &nbsp;

Other related parameters: 
[[NEWTON_G| GRAVITY#NEWTON_G]], &nbsp;

Parameters below are shown in the format: &ensp; **`Name` &ensp; (Valid Values) &ensp; [Default Value]**

<a name="A_INIT"></a>
* #### `A_INIT` &ensp; (0=off, 1=on) &ensp; [0]
    * **Description:**

    * **Restriction:**




## Remarks

### Units in Cosmological Simulations
When enabling [[COMOVING | Installation: Simulation-Options#COMOVING]],
the unit system is currently fixed as follows.
- [UNIT_L](#UNIT_L) = <var>h</var><sup>-1</sup> <var>Mpc</var>, where <var>h</var> is the dimensionless Hubble constant.
- [UNIT_T](#UNIT_T) = <var>H</var><sub>0</sub><sup>-1</sup>, where
<var>H</var><sub>0</sub> = <var>100 h km s</var><sup>-1</sup> <var>Mpc</var><sup>-1</sup> is the Hubble constant.
- [UNIT_D](#UNIT_D) = <var>&rho;</var><sub>m0</sub> =
<var>3&Omega;</var><sub>m0</sub><var>H</var><sub>0</sub><sup>2</sup> / <var>8&pi;G</var>,
where <var>&rho;</var><sub>m0</sub> is the present matter density,
<var>&Omega;</var><sub>m0</sub> is the present matter density parameter, and
<var>G</var> is the gravitational constant.


<br>

## Links
* [[Main page of Runtime Parameters | Runtime Parameters]]