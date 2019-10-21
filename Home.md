This wiki is for so-called `PhaseChangePHASTA`. It was forked from PHASTA and aimed to solve discontinuous interface problems involving phase change. 

`PhaseChangePHASTA` is a fully parallel software that uses MPI library to perform parallel communication. 

Geometry related features in `PhaseChangePHASTA`, such as querying parametric coordinates of a vertex, need to use SimModSuite libraries provided by Simmetrix Inc.

The pre-processor of `PhaseChangePHASTA` is so-called `chef`, which is a library from `SCOREC/core` code. One can refer the following link for more details:
https://github.com/SCOREC/core/wiki

As a higher level, there is a so-called code `phastaChef` which loops over `chef`, `PhaseChangePHASTA` and `model and mesh update`. One can refer the following link for more details:
https://github.com/yangf4/phastaChef

`PhaseChangePHASTA` has many branches for different usages. One can refer the following wiki page for more details:
https://github.com/SCOREC/phasta/wiki/Branch-Documentation

