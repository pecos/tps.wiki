Assuming you are starting with a default login environment using Intel compilers, this example builds the CPU version of TPS.


#### Enable additional modules

```
$ export MODULEPATH=/work/00161/karl/frontera/sw/modules/:$MODULEPATH
```

#### Load s/w dependencies

```
$ ml load hypre metis
$ ml load bats mfem grvy git-lfs
```

Note: make sure you have git-lfs initialized after loading the module since it is not part of default get setup on Frontera

```
$ git lfs install
```

You may also need to `git lfs pull` in your repo if you had cloned it prior to setting up git-lfs.


#### Expose Hypre settings
```
export HYPRE_INC=$TACC_HYPRE_INC
export HYPRE_LIB=$TACC_HYPRE_LIB
```

Summary of current env:

```
$ ml list

Currently Loaded Modules:
  1) intel/19.1.1   4) autotools/1.2   7) pmix/3.1.4     10) TACC         13) bats/1.4.1   16) git-lfs/2.13.3
  2) impi/19.0.9    5) python3/3.7.0   8) hwloc/1.11.12  11) hypre/2.19   14) grvy/0.35.0
  3) git/2.24.1     6) cmake/3.20.3    9) xalt/2.10.27   12) metis/5.1.0  15) mfem/4.2
```

#### Build and test

The valgrind check does not fail as expected with icc, so disabling that:

```
$ ./configure --disable-valgrind
$ make check
```
