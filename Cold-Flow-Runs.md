### Cold Flow Validation Run Startups (July 14)

Note: starting tet meshes in Box: `icp-torch/meshes/cold-flow-mod2-outlet`.  Until discrepancy is better understood on the precision differences between cpu/gpu results, recommendation is to start these runs off on Quartz. The sizing is chosen such that these can be transitioned to Lassen however. Suggest focusing on the following two run configs; make sure to save HDF5 restart files in backup directories periodically.


#### Config A:  50K mesh

* [Run 1] - 40slpm
  * mesh -> `cold-flow-mod2-outlet.order3.50K.msh`
  * pressure-based outlet
  * `CFL=0.5`, `p=1`
  * Run through initial transient, say till `t=0.25secs` (<-- adjust to suite)
  * MPI Ranks = 320  (maps to eventually using 80 nodes on Lassen)
  * Example Quartz timing(s), Git Version:  4fde4fa
     * 0.074 secs/iteration (p1), Initial time-step: 1.7903731e-07s
     * 0.302 secs/iteration (p3), Initial time-step: 4.2968955e-08s
     * 


* [Run 2]
  * Pick up where Run 1 completed and raise order
  * `CFL=0.12`, `p=3`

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