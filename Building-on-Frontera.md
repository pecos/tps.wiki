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

# make sure you have git-lfs initialized after loading the module since it is not part of default get setup on Frontera

```
$ git lfs install
```


#### Expose Hypre settings
```
export HYPRE_INC=$TACC_HYPRE_INC
export HYPRE_LIB=$TACC_HYPRE_LIB
```

#### Build and test
```
$ ./configure
$ make check
```
