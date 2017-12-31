Follow the steps below to add a new simulation.
Mandatory steps are marked by &#x1F4CC;.

&#x1F4CC; 1. [Register a New Problem](#1-register-a-new-problem) <br>
&#x1F4CC; 2. [Copy the Problem Template](#2-copy-the-problem-template) <br>
&#x1F4CC; 3. [Set Initial Conditions](#3-set-initial-conditions) <br>
&ensp; &ensp; 4. [Add Problem-specific Parameters](#4-add-problem-specific-parameters) <br>
&ensp; &ensp; 5. [Add Problem-specific Functionalities](#5-add-problem-specific-functionalities) <br>
&ensp; &ensp; 6. [Add Problem-specific Validators](#6-add-problem-specific-validators) <br>
&ensp; &ensp; 7. [Store Problem-specific Input Files](#7-store-problem-specific-input-files)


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

1. Create new problem directory and file.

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

    * Specify IC by editing the function `SetGridIC()` in the problem source file.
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

The following example will load 4 problem-specific runtime parameters
`var_bool`, `var_double`, `var_int` and `var_str` from the input file
`Input__TestProb`.

1. Declare problem-specific global variables on the top of the
problem source file.

    ```C++
    static bool   var_bool;
    static double var_double;
    static int    var_int;
    static char   var_str[MAX_STRING];
    ```

2. Edit the function `SetParameter()` to load these parameters.

    ```C++
       const char FileName[] = "Input__TestProb";
       ReadPara_t *ReadPara  = new ReadPara_t;

    // add parameters in the following format:
    // *************************************************************************************************
    // ReadPara->Add( "KEY_IN_THE_FILE",   &VARIABLE,     DEFAULT,       MIN,            MAX          );
    // *************************************************************************************************
       ReadPara->Add( "var_bool",          &var_bool,     true,          Useless_bool,   Useless_bool );
       ReadPara->Add( "var_double",        &var_double,   1.0,           Eps_double,     NoMax_double );
       ReadPara->Add( "var_int",           &var_int,      2,             0,              5            );
       ReadPara->Add( "var_str",            var_str,      Useless_str,   Useless_str,    Useless_str  );

       ReadPara->Read( FileName );

       delete ReadPara;
    ```

    **Caution: VARIABLE, DEFAULT, MIN, and MAX must have the same
data type.** Some handy constants (e.g., Useless_bool, Eps_double, NoMin_int, ...)
are defined in `include/ReadPara.h`. See [[Adding Parameters]] for details.

3. [Optional] Edit `SetParameter()` to make a note of the values adopted
during the runtime.

    ```C++
    if ( MPI_Rank == 0 )
    {
       Aux_Message( stdout, "=============================================================================\n" );
       Aux_Message( stdout, "  test problem ID = %d\n",     TESTPROB_ID );
       Aux_Message( stdout, "  var_bool        = %d\n",     var_bool );
       Aux_Message( stdout, "  var_double      = %13.7e\n", var_double );
       Aux_Message( stdout, "  var_int         = %d\n",     var_int );
       Aux_Message( stdout, "  var_str         = %s\n",     var_str );
       Aux_Message( stdout, "=============================================================================\n" );
    }
    ```

4. Add these parameters to the input file `Input__TestProb`
(see [[Input__TestProb | Runtime Parameters#input__testprob]]
for the file format).
This file must be put in the same directory as the executable `gamer`
when running the code.

    ```
    # problem-specific runtime parameters
    var_bool       0             # boolean variable [1]
    var_double     123.0         # double precision variable (>0.0) [1.0]
    var_int        456           # integer variable (0-5) [2]
    var_str        my_string     # string variable
    ```

## 5. Add Problem-specific Functionalities

The following example illustrates the procedure to add a problem-specific
(i.e., user-specified) data output routine.

1. Define a new data output function called, for example, `Output_YourProblem()`.

    ```C++
    void Output_YourProblem()
    {
       ...
    }
    ```

2. Put its function prototype on the top of the problem source file.

    ```C++
    void Output_YourProblem();
    ```

3. Set the corresponding function pointer in the problem initialization function
`Init_TestProb_Hydro_YourProblem()`.

    ```C++
    Output_User_Ptr = Output_YourProblem;
    ```

4. Turn on the corresponding runtime option in
[[Input__Parameter | Runtime Parameters#input__parameter]]
when running the code.

    ```
    OPT__OUTPUT_USER     1
    ```

Other user-specified functionalities such as refinement criteria and
timestep constraints can be added in a similar way and are outlined below.

### Problem-specific Refinement Criteria
* **Description:**
Add user-specified refinement criteria. See
[[OPT__FLAG_USER | Runtime Parameters:-Refinement#OPT__FLAG_USER]]
for details.

* **Prototype:**
`bool Flag_YourProblem( const int, const int, const int, const int, const int, const double );`

* **Function Pointer:**
`Flag_User_Ptr`

* **Runtime Option:**
[[OPT__FLAG_USER | Runtime Parameters:-Refinement#OPT__FLAG_USER]]

* **Example:**
`src/Refine/Flag_User.cpp`



## 6. Add Problem-specific Validators

Validate the compilation flags and runtime parameters in the function
`Validate()` of the problem source file. This function will be invoked
during initialization to ensure that the adopted simulation configuration
is compatible with the test problem. For example,


```C++
void Validate()
{
   if ( MPI_Rank == 0 )    Aux_Message( stdout, "   Validating test problem %d ...\n", TESTPROB_ID );

// errors
#  ifndef GRAVITY
   Aux_Error( ERROR_INFO, "GRAVITY must be enabled !!\n" );
#  endif

#  ifdef PARTICLE
   Aux_Error( ERROR_INFO, "PARTICLE must be disabled !!\n" );
#  endif

// warnings
   if ( MPI_Rank == 0 )
   {
#     ifndef DUAL_ENERGY
         Aux_Message( stderr, "WARNING : it's recommended to enable DUAL_ENERGY for this test\n" );
#     endif

      if ( amr->BoxSize[0] != amr->BoxSize[1]  ||  amr->BoxSize[0] != amr->BoxSize[2] )
         Aux_Message( stderr, "WARNING : simulation domain is not cubic ??\n" );
   }

   if ( MPI_Rank == 0 )    Aux_Message( stdout, "   Validating test problem %d ... done\n", TESTPROB_ID );

} // FUNCTION : Validate

```


## 7. Store Problem-specific Input Files

This step is necessary only if you want to add the new simulation
as one of the test problems in GAMER.

1. Create a directory to store problem-specific input files `Input__*`
and other relevant files such as README and analysis scripts.

    ```bash
    > cd example/test_problem/Hydro
    > cp -rL ../Template YourProblem
    ```

 2. Add and properly set all relevant input files `Input__*`.

3. Edit `README` to help conduct this test problem.

4. Add analysis scripts (if any).


<!---
1. Refer to any existing test problems in `src/TestProblem` and
their corresponding input files in `example/test_problem`

To have a quick test, jump to step X (setting IC directly)
--->