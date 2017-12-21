This page covers the following topics:
* [Running Simulations](running-simulations)
* [Restarting from a Snapshot](#restarting-from-a-snapshot)
* [Terminating Simulations](#terminating-simulations)
* [Taking Notes](#taking-notes)

It is highly recommended that you first follow the demos given in
[[Quick Start | Quick-Start]].


## Running Simulations

To run the code in a serial mode (i.e., no MPI and OpenMP),
turn on the compilation option
[[SERIAL | Installation: Simulation-Options#SERIAL]]
and turn off both
[[LOAD_BALANCE | Installation: Simulation-Options#LOAD_BALANCE]]
and
[[OPENMP | Installation: Simulation-Options#OPENMP]].
Put all input files (e.g., `Input__Parameter`) in the same
directory as the executable `gamer` and launch the code by

```bash
> ./gamer
```

The code will output simulation progress to stdout, simulation
diagnostics to various [[log files | Log Files]] `Record__*`, and
simulation [[snapshots | Snapshots]] to `Data_??????`.

Further readings:
* [[Enable MPI and OpenMP parallelization | MPI and OpenMP]]
* [[Enable GPU acceleration | GPU]]


## Restarting from a Snapshot

To restart a simulation from a snapshot (e.g., `Data_000123`),
do the following steps:
1. Set [[OPT__INIT | Runtime-Parameters:-Initialization#OPT__INIT]]=2
2. Create a soft link named `RESTART` to a targeted snapshot:
`ln -s Data_000123 RESTART`
3. Run the code as usual.

Note that many runtime parameters can be changed during restart
(e.g., number of MPI processes and OpenMP threads, maximum refinement level,
refinement criteria, time-step criteria). The next data dump ID will be
automatically set to the ID of the restart file plus one (unless specified by
[[INIT_DUMPID | Output#INIT_DUMPID]]).


## Terminating Simulations


## Taking Notes


<br>

## Links
* [[Installation]]
* [[Runtime Parameters]]