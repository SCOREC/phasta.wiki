To get the classification info, the very first step should be adding the following line in the input file (`adapt.inp`) for `chef`:
```
mesh2geom 1
```

In PHASTA, the mesh2geom info is read as a module named `m2gfields` by `readnblk`. It consists of two components:

* `m2gClsfcn`: three integers for each mesh vertex, which indicate the dimension (0 vertex; 1 edge; 2 face; 3 region), tag and isDiscrete (boolean), respectively, of the model on which it is classified.
* `m2gParCoord`: two floating numbers for each mesh vertex, which indicate the parametric coordinates of this mesh vertex if it is classified on a parametric model.

Note that, to use it, the following line is needed:
```
use m2gfields
```
An example usage of the mesh2geom info can be found in this subroutine:
https://github.com/SCOREC/phasta/blob/master/phSolver/compressible/snap_mesh.f#L1