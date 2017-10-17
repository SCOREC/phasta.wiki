## Create model and mesh

NX can be used to make the model. Simmodeler can be used to specify the boundary conditions and mesh the model. 
After these steps, you should have at least these three files (filename may be different):
`model_nat.x_t`
`model.smd`
`mesh.sms`

## Pre-process (using Chef)

An example can be found here:

```
/fasttmp/yangf4/testcase_2017/stefan/simmetrix_based_mesh_example/setup
```

The process is:
```
#!/bin/bash
NPROCS=4
exe_dir=/fasttmp/yangf4/codes/SCOREC/core/core/sim_build/test/
$exe_dir/cut_interface model_nat.x_t model.smd mesh.sms mesh_cut.sms
mpirun -np $NPROCS $exe_dir/sim_part model_nat.x_t model.smd mesh_cut.sms $NPROCS
ln -sf adapt-$NPROCS\.inp adapt.inp
mpirun -np $NPROCS $exe_dir/chef
```

Note that for Simmetrix-based mesh, one interface (macro) element will always be in one partition. Thus, there is no need to run `migrate_interface`.

## Run PHASTA

An example can be found here:
```
/fasttmp/yangf4/testcase_2017/stefan/simmetrix_based_mesh_example/run
```

The process is:
```
#!/bin/bash
NPROCS=4
exe_dir=/fasttmp/yangf4/codes/SCOREC/phasta/phasta/build/bin/
cp -r ../setup/4-procs_case .
mpirun -np $NPROCS $exe_dir/phastaC.exe
```
