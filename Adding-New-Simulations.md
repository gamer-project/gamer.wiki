TBF. For now,
1. Refer to any existing test problems in `src/TestProblem` and
their corresponding input files in `example/test_problem`

2. Add a new problem ID to `include/Typedef.h` with the variable
type `TestProbID_t`

3. Invoke the new problem in `Init/Init_TestProb.cpp`


<!---
To have a quick test, jump to step X (setting IC directly)

* [[Setting Initial Conditions | Initial Conditions]]
  * [[From Analytical Functions]]
  * [[From IC Files]]

## Register New Problem

## Add New Parameters

## Set Initial Condition
### From Analytical Function
#### Grids
#### Particles
### From IC File
#### Grids
#### Particles

## Set Problem-specific Functions
### Refinement Criteria
### Timestep Criteria
### Boundary Conditions
### Sources and Sinks
### External Force
### Analysis

## Validation

### Particle Initializer
1. Parallel initializer
2. Test problem initializer
3. PAR_START format
--->