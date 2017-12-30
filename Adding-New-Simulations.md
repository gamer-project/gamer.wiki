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

2. Edit `Init_TestProb_Hydro_YourProblem.cpp` to replace all strings
`Init_TestProb_Template` by `Init_TestProb_Hydro_YourProblem`.


## 3. Set Initial Conditions
1. Grids IC &#8212; choose one of the following methods:
    * [[Setting IC from Analytical Functions &#8212; Grids | Initial-Conditions#IC-Func-Grids]]
    * [[Setting IC from Files &#8212; Grids | Initial-Conditions#IC-File-Grids]]
2. Particles IC &#8212; choose one of the following methods
(only necessary when enabling
[[PARTICLE | Installation:-Simulation Options#PARTICLE]]):
    * [[Setting IC from Analytical Functions &#8212; Particles | Initial-Conditions#IC-Func-Particles]]
    * [[Setting IC from Files &#8212; Particles | Initial-Conditions#IC-File-Particles]]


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