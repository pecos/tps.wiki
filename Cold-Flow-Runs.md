### Cold Flow Validation Run Startups (July 14)

Note: starting tet meshes in Box: `icp-torch/meshes/cold-flow-mod2-outlet` (I uploaded new versions with higher-order elements [order=3] for the 50K and 117K sizes).  Until discrepancy is better understood on the precision differences between cpu/gpu results, recommendation is to start these runs off on Quartz. However, the sizing is chosen such that these can be transitioned to Lassen. Suggest focusing on the following two run configs; make sure to save HDF5 restart files in backup directories periodically.


#### Config A:  50K mesh

* [Run 1] - 40slpm
  * mesh -> `cold-flow-mod2-outlet.order3.50K.msh`
  * pressure-based outlet
  * `CFL=0.5`, `p=1`
  * Run through initial transient, say till `t=0.25secs` (<-- adjust to suite)
  * Example Quartz timing(s), Git Version:  4fde4fa
     * 9 nodes/320 MPI tasks
       * 0.074 secs/iteration (p1), Initial time-step: 1.7903731e-07s (CFL=0.5)
       * 0.152 secs/iteration (p2), Initial time-step: 1.0742239e-07s (CFL=0.3)
       * 0.302 secs/iteration (p3), Initial time-step: 4.2968955e-08s (CFL=0.12)
     * 20 nodes/320 tasks
       * 0.037 secs/iteration (p1) [~3.1 wall clock days/flow thru]
       * 0.072 secs/iteration (p2) [~10.1 wall clock days/flow thru]
       * 0.141 secs/iteration (p3) [~49.4 wall clock days/flow thru]
     * **40 nodes/1440 MPI tasks**  <--- let's start here
       * 0.021 secs/iteration (p1) [~1.76 wall clock days/flow thru]
       * 0.039 secs/iteration (p2) [~5.5 wall clock days/flow thru] 
       * 0.078 secs/iteration (p3) [~27 wall clock days/flow thru]


* [Continuation Run 2]
  * Pick up where Run 1 completed and raise order
  * `CFL=0.3`, `p=2`

* [Continuation Run 3]
  * Also pick up where Run 1 completed and raise order
  * `CFL=0.12`, `p=3`
  * Can try to do at the same time as Continuation Run #2 if you can get the resources, if not, suggest to give priority to `p=2` case

---

#### Config B: 117K mesh

* [Run 1] - 40slpm
  * mesh -> `cold-flow-mod2-outlet.order3.117K.msh`
  * pressure-based outlet
  * `CFL=0.5`, `p=1`
  * Run through initial transient, say till `t=0.25secs` (<-- adjust to suite)
  * MPI Ranks = XX
* [Run 2]
  * Pick up where Run 1 completed and raise order
  * `CFL=0.12`, `p=3`