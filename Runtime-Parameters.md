TBF.

## Input File Format


## Parameter List
* [[All]]
-- List all parameters in alphabetical order.

* [[General | Runtime Parameters:-General]]
-- Parameters applicable to all simulations, such as simulation domain, root-level grid, simulation end time...

* [[MPI and OpenMP]]

* [[GPU]]

* [[Units]]

* [[Initialization | Runtime Parameters:-Initialization]]

* [[Hydro]]

* [[Gravity]]

* [[Particles]]

* [[Chemistry and Radiation]]

* [[Star Formation]]

* [[Timestep]]

* [[Refinement]]

* [[Interpolation Schemes]]

* [[Output]]

* [[Miscellaneous | Runtime Parameters:-Miscellaneous]]
-- Miscellaneous parameters such as timing, log file, and self-checking options...


<!---
# 1. Comment symbol: #
# 2. [*]: defaults
# 3. Parameters set to "auto" (usually by setting to a negative value) do not have deterministic default values
#    and will be set according to the adopted compilation options and/or other runtime parameters
# 4. To add new parameters, please edit "Init/Init_Load_Parameter.cpp"
# 5. All dimensional variables should be set consistently with the code units (set by UNIT_L/M/T/V/D) unless
#    otherwise specified (e.g., SF_CREATE_STAR_MIN_GAS_DENS & SF_CREATE_STAR_MIN_STAR_MASS)
# 6. For boolean options: 0/1 -> off/on
--->