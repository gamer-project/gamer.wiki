To compile GAMER, go to the source directory:

    > cd src

Edit the `Makefile` and set the following configurations properly:
1. [[Simulation Options|Installation: Simulation Options]]
2. [[Compiler and Flags|Installation: Compiler and Flags]]
3. [[External Libraries|Installation: External Libraries]]

**Update**: We recommend using the new Python configuration script `configure.py`
to tailor the `Makefile` for your simulation and machine. For example, the following
command will set the compiler, flags, and library paths based on `../configs/pleiades.config`,
enable gravity, use `FFTW2`, and enable GPU. See `python configure.py -lh` and the header
of `configure.py` for more information.

``` bash
python configure.py --machine=pleiades --gravity=true --fftw=FFTW2 --gpu=true
```
 

**Caution**: on macOS, we recommend using the GNU compiler and set
[[RANDOM_NUMBER | Installation:-Simulation-Options#RANDOM_NUMBER]] to `RNG_CPP11`
in the `Makefile`.

Compile the code by

    > make clean
    > make

To reduce the compilation time, you can perform a parallel
compilation by `make -j N`, where N is the number of compilation
jobs to run in parallel. For example, the following command will
invoke 4 compilation jobs simultaneously:

    > make -j 4

However, please consult the documentation of your system to avoid
violating the usage policy.

If the compilation succeeds, you will see the following message

    > Compiling GAMER --> Successful!

and get an executable `gamer`, which will be automatically copied
to `../bin/gamer`.

**Caution**: the Makefile structure will likely be changed in the
near future to become more extensible and maintainable.