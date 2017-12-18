TBF.

For now, please refer to the existing test problems in
`src/TestProblem` and their corresponding input files in
`example/test_problem`. Add the new problem ID with the variable
type `TestProbID_t` in `include/Typedef.h`, and invoke the new
problem in `Init/Init_TestProb.cpp`.


<!---
To have a quick test, jump to step X (setting IC directly)

* [[Setting Initial Conditions]]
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
--->