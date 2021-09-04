Assuming you are starting with a default login environment using Intel compilers, this example builds the CPU version of TPS.


#### Enable additional modules

```
$ export MODULEPATH=/work/00161/karl/frontera/sw/modules/:$MODULEPATH
```

#### Load s/w dependencies

```
$ ml load hypre metis
$ ml load bats mfem grvy
```

#### expose Hypre settings
```
export HYPRE_INC=$TACC_HYPRE_INC
export HYPRE_LIB=$TACC_HYPRE_LIB
```