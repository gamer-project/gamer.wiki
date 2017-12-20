This page summarizes how to run GAMER in different configurations:
* [Serial Mode](#serial-mode)
* [Parallel Mode](#parallel-mode)
* [Enabling GPU](#gpu)

It also covers the following topics:
* [Restarting Simulations](#restarting-simulations)
* [Terminating Simulations](#terminating-simulations)
* [Taking Simulation Notes](#taking-simulation-notes)

It is highly recommended that you first follow the demos given in
[[Quick Start | Quick-Start]].


## Serial Mode
Compile the code with
[[SERIAL | Installation: Simulation-Options#SERIAL]]
on and
[[LOAD_BALANCE | Installation: Simulation-Options#LOAD_BALANCE]]
off. Put all input files (e.g., `Input__Parameter`) in the same
directory as the executable `gamer` and launch the code by

```bash
> ./gamer
```

The code will output simulation progress to stdout, simulation
diagnostics to various [[log files | Log Files]] `Record__*`, and
simulation [[snapshots | Snapshots]] to `Data_??????`.

One can still enable OpenMP parallelization in the serial mode.
Turn on the compilation option
[[OPENMP | Installation: Simulation-Options#OPENMP]]
and set the number of threads through the runtime parameter
[[OMP_NTHREAD | MPI-and-OpenMP#OMP_NTHREAD]].

**Caution: when enabling OpenMP, see
[[MPI Binding and Thread Affinity | MPI-and-OpenMP#mpi-binding-and-thread-affinity]]
to validate thread binding.**


## Parallel Mode
Compile the code with
[[SERIAL | Installation: Simulation-Options#SERIAL]]
off and
[[LOAD_BALANCE=HILBERT | Installation: Simulation-Options#LOAD_BALANCE]].
Use the runtime parameters
([[MPI_NRANK | MPI-and-OpenMP#MPI_NRANK]],
 [[MPI_NRANK_X | MPI-and-OpenMP#MPI_NRANK_X]],
 [[MPI_NRANK_Y | MPI-and-OpenMP#MPI_NRANK_Y]],
 [[MPI_NRANK_Z | MPI-and-OpenMP#MPI_NRANK_Z]])
in the input file `Input__Parameter` to set the total number of MPI
processes. Launch the code with MPI (e.g., `mpirun`, `mpiexec`, `aprun`;
please consult your system documentation),
for instance, 
```bash
> mpirun -np 10 ./gamer
```

**Caution: check
[[Constraints on the Number of MPI Processes | MPI and OpenMP#constraints-on-the-number-of-mpi-processes]]
about how to set the runtime parameters
([[MPI_NRANK | MPI-and-OpenMP#MPI_NRANK]],
 [[MPI_NRANK_X | MPI-and-OpenMP#MPI_NRANK_X]],
 [[MPI_NRANK_Y | MPI-and-OpenMP#MPI_NRANK_Y]],
 [[MPI_NRANK_Z | MPI-and-OpenMP#MPI_NRANK_Z]])
properly.**

To run the code with hybrid MPI/OpenMP, turn on both
[[LOAD_BALANCE=HILBERT | Installation: Simulation-Options#LOAD_BALANCE]]
and
[[OPENMP | Installation: Simulation-Options#OPENMP]]
and disable
[[SERIAL | Installation: Simulation-Options#SERIAL]].

**Caution: please consult your system documentation about how to
compile and launch hybrid MPI/OpenMP jobs. See also
[[MPI Binding and Thread Affinity | MPI-and-OpenMP#mpi-binding-and-thread-affinity]]
to validate thread binding.**


## Enabling GPU


## Restarting Simulations


## Terminating Simulations


## Taking Simulation Notes


<!---
Command to run the code
* Serial
* Parallel
* Restart

Add Input__NoteScript

Terminate the program manually: STOP_GAMER_STOP

Caution:
Different OpenMP threads bind to different cores
==> See system documentation

Different MPI ranks use different GPUs (unless by purpose ==> CUDA MPS)

Some quick demos are given in [[Quick Start | Quick-Start]].
--->



<br>

## Links
* [[Installation]]
* [[Runtime Parameters]]

