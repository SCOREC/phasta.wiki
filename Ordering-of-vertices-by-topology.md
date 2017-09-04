<img src="https://github.com/SCOREC/phasta/wiki/images/topology_wiki_interior.png" width="450">
  
<img src="https://github.com/SCOREC/phasta/wiki/images/topology_wiki_boundary.png" width="450">

The ordering of different types of elements is shown in the above picture. The ordering of same type interior and boundary/interface element is the same. The first vertex is always on the boundary/interface if it is a boundary/interface element. 

The orientation of boundary/interface element is defined as the curl of the vertices on the boundary/interface. Shown in the above picture, the orientation of tet, wedge_quad and pyramid_tri is outward and that of hex, wedge_tri and pyramid_quad is inward. 

The first n (number of boundary/interface vertices) vertices in an element are always on the boundary/interface except for wedge_quad and pyramid_tri. Note that, the vertices on the boundary/interface of a wedge_quad are v1, v2, v5, v4 in order of curl. Those of a pyramid_tri are v1, v2, v5. 

In PHASTA, when looping over boundary vertices, `lnode` should be used to indicate the corresponding node in different types of elements. A usage example of `lnode` can be found in `phSolver/compressible/e3b.f`. `lnode` is obtained by call `getbnodes` (`phSolver/common/hierarchic.f`): 
https://github.com/SCOREC/phasta/blob/master/phSolver/common/hierarchic.f#L90 

The ordering fashion is checked in SCOREC/core chef (function name "checkBoundaryVertex").

Note that, for interface element, PHASTA only supports tet and wedge_tri for now. 