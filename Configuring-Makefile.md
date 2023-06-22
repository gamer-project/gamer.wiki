This page shows how to use the Python script `configure.py` to tailor the `Makefile`
for your simulation and machine. The script supports both Python2 and Python3.
- [User Guide](#user-guide)
- [Developer Guide](#developer-guide)

# User Guide
## Help
Short help message:
```bash
python configure.py -h
```
Detailed help message:
```bash
python configure.py -lh
```

## Library paths and compilation flags
Edit the configuration file in `gamer/configs` to specify the library paths and compilation flags.
To set up your own configuration file, make a copy of `template.config` and modify it.

## Running the script
Run the following command to generate a new `Makefile`.
```bash
python configure.py --machine=your_configuration_file [--your_arguments]
```

For example, the following command will set the compiler, flags, and library paths
based on `../configs/pleiades.config`, use `FFTW2`, and enable both gravity and GPU.

``` bash
python configure.py --machine=pleiades --fftw=FFTW2 --gravity=true --gpu=true
```

***

# Developer Guide
This code consists of five parts: Packages, Global variables, Classes, Functions, and Main execution.

## I. Adding a new source file
Edit `Makefile_base` to add new source files.

## II. Adding a new simulation option of GAMER
Here is a simple example of the argument reader:
```python
parser.add_argument( "--new_argument", type=int, metavar="INTEGER", gamer_name="NAME_IN_GAMER",
                     default=0,
                     help="Your help message.\n"
                   )
```
1. Add a python argument reader for the new simulation option under `load_arguments()`.
2. For arguments whose default value depends on other arguments, please set the default value to None, and assign the value under `set_conditional_defaults()`.
```python
def set_conditional_defaults( args ):
    ...
    if args["new_argument"] == None:
        args["new_argument"] = default_value_of_true if args["other_argument"] else default_value_of_false
    ...
    return args
```

3. [Optional] If the argument depends on other options, please add `depend={"depend_arg1":depend_value1, "depend_arg2":depend_value2}` in `parser.add_argument()` so the argument will be loaded (or checked) only if `depend_arg1==depend_value1` and `depend_arg2==depend_value2`.
```python
parser.add_argument( "--new_argument", type=int, metavar="INTEGER", gamer_name="NEW_SIMUALTION_OPTION",
                     default=0,
                     depend={"depend_arg1":depend_value1, "depend_arg2":depend_value2},
                     help="Your help message.\n"
                   )
```

4. [Optional] If the argument must work with other arguments, please add `constrain={con1:[con_val1, con_val2], con2:con_val3}` in the `parser.add_argument()`, which will check if the `con1` is `con_val1` or `con_val2` and if `con2` is `con_val3`. If any of the constrains is not satisified, an error will be raised.
```python
parser.add_argument( "--new_argument", type=int, metavar="INTEGER", gamer_name="NEW_SIMUALTION_OPTION",
                     default=0,
                     constrain={con1:[con_val1, con_val2], con2:con_val3},
                     help="Your help message.\n"
                   )
```

5. [Optional] Add error and warning messages in `validation()` and `warning()`, respectively, under Functions.
* Validation
```python
def validation( paths, depends, constrains, **kwargs ):
    success = True
    ...

    if kwargs["new_argument"] < -1:
        color_print("ERROR: Your error message.", BCOLOR.FAIL)
        success = False
    ...

    if not success: raise BaseException(BCOLOR.FAIL+"The above validation failed."+BCOLOR.ENDC)
    return
```
* Warning
```python
def warning( paths, **kwargs ):
    ...
    if kwargs["new_argument"] == 0:
        color_print("Warning: Your warning message.", BCOLOR.WARNING
    ...
    return
```


## III. Adding a new path
1. Add a new line `NEW_PATH := @@@NEW_PATH@@@` in the `Makefile_base` under "# library paths".
* `Makefile_base`
```makefile
...
# library paths
#######################################################################################################
... other paths ...
NEW_PATH     := @@@NEW_PATH@@@
...
```
2. Add a new line `NEW_PATH /path/of/new` in the config file.
* `../configs/your.config`
```
# 1. Paths
... other paths ...
NEW_PATH        /path/of/new
...
```

## IV. Adding a new compiler flag type
1. Add a new line `NEW_FLAG := @@@NEW_FLAG@@@` in the `Makefile_base` under "# compilers and flags".
* `Makefile_base`
```makefile
# compilers and flags
#######################################################################################################
... other flags ...
NEW_FLAG := @@@NEW_FLAG@@@
...
```

2. Add a new flag key `["NEW_FLAG":""]` in `flags` of `load_config()`.
* `configure.py`
```python
def load_config( config ):
    print("Using %s as the config."%(config))
    paths, compilers, flags = {}, {"CXX":"", "CXX_MPI":""}, {"CXXFLAG":"", "OPENMPFLAG":"", "LIBFLAG":"", "CUDAFLAG":"", "NEW_FLAG":""}
    ...
    return paths, compilers, flags
```

3. Add a new line `NEW_FLAG -new_flag` in the config file.
* `../configs/your.config`
```
# 2. Compiler flags
... other flags ...
NEW_FLAG    -new_flag
...
```

## V. Rules of Makefile_base
* The strings to be replaced by this script need to be sandwitched by `@@@`.

## VI. Modifying the help message
We have overwritten the original `print_help()` since GAMER has too many options. Please follw these guideline:

1. `print_help()`: Show only the essential message. The default option should be marked with '*'.

2. `print_help_detail()`: Make it as clear as possible.