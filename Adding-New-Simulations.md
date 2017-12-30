Follow the steps below to add a new simulation.
Mandatory steps are marked by &#x1F4CC;.

1. [Register a New Problem](#1-register-a-new-problem) &#x1F4CC;
2. [Copy the Problem Template](#2-copy-the-problem-template) &#x1F4CC;
3. [Set Initial Conditions](#3-set-initial-conditions) &#x1F4CC;
4. [Add Problem-specific Parameters](#4-add-problem-specific-parameters)
5. [Add Problem-specific Functionalities](#5-add-problem-specific-functionalities)
6. [Add Problem-specific Validators](#6-add-problem-specific-validators)
7. [Add Problem-specific Input Files](#7-add-problem-specific-input-files)


## 1. Register a New Problem

1. Add new problem name and ID to `include/Typedef.h` with the
type `TestProbID_t`. The following example adds
`TESTPROB_HYDRO_YOUR_PROBLEM = 123`:

    ```C++
    typedef int TestProbID_t;
    const TestProbID_t
       ...
       TESTPROB_HYDRO_YOUR_PROBLEM = 123,
       ...
    ```

2. Edit `src/Init/Init_TestProb.cpp` to register a new problem.
The following example assumes that your new problem initialization
function is called `Init_TestProb_Hydro_YourProblem()`:

    1. Add the new function prototype on the top of this file.

        ```C++
        void Init_TestProb_Hydro_YourProblem();
        ```

    2. Invoke the new problem initializer.

        ```C++
        switch ( TESTPROB_ID )
        {
           ...
           case TESTPROB_HYDRO_YOUR_PROBLEM : Init_TestProb_Hydro_YourProblem(); break;
           ...
        }
        ```


## 2. Copy the Problem Template

1. Create the new problem directory and file.

    ```bash
    > cd src/TestProblem/Hydro/
    > cp -r ../Template YourProblem
    > cd YourProblem
    > mv Init_TestProb_Template.cpp Init_TestProb_Hydro_YourProblem.cpp
    ```

2. Edit `Init_TestProb_Hydro_YourProblem.cpp` (hereafter referred to as the
*problem source file*) to replace all strings
`Init_TestProb_Template` by `Init_TestProb_Hydro_YourProblem`.


## 3. Set Initial Conditions
1. Grids IC &#8212; choose one of the following two methods:

    * Specify IC via the function `SetGridIC()` in the problem source file.
For details see
[[Setting IC from Analytical Functions &#8212; Grids | Initial-Conditions#IC-Func-Grids]].

    * Load IC from a uniform-mesh binary file. For details see
[[Setting IC from Files &#8212; Grids | Initial-Conditions#IC-File-Grids]].

2. Particles IC &#8212; choose one of the following two methods
(only necessary when enabling
[[PARTICLE | Installation:-Simulation Options#PARTICLE]]):

    * Specify a particles initialization function.
        1. Define the function `Par_Init_ByFunction_YourProblem()`.
For details see
[[Setting IC from Analytical Functions &#8212; Particles | Initial-Conditions#IC-Func-Particles]].

        2. Put the function prototype on the top of the problem source file.

            ```C++
            #ifdef PARTICLE
            void Par_Init_ByFunction_YourProblem(
                    const long NPar_ThisRank, const long NPar_AllRank,
                    real *ParMass, real *ParPosX, real *ParPosY, real *ParPosZ,
                    real *ParVelX, real *ParVelY, real *ParVelZ, real *ParTime,
                    real *ParPassive[PAR_NPASSIVE] );
            #endif
            ```

        3. Set the function pointer `Par_Init_ByFunction_Ptr` in
`Init_TestProb_Hydro_YourProblem()`.

            ```C++
            #  ifdef PARTICLE
               Par_Init_ByFunction_Ptr = Par_Init_ByFunction_YourProblem;
            #  endif
            ```

    * Load IC from a particle binary file. For details see
[[Setting IC from Files &#8212; Particles | Initial-Conditions#IC-File-Particles]].


## 4. Add Problem-specific Parameters

## 5. Add Problem-specific Functionalities

## 6. Add Problem-specific Validators

## 7. Add Problem-specific Input Files


<!---
1. Refer to any existing test problems in `src/TestProblem` and
their corresponding input files in `example/test_problem`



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


--->