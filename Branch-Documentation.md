* master: 

The main branch. It tracks the stable version of code. All stable features should be merged into this branch.

* error_estimation: 

The error estimation related features go into this branch. 

* meshCFL: 

(Depressed) it was used to store the feature that measures the CFL number as post-processing. It had been merged into error_estimation.

* dc_lag_pre_hack_change_rate: 

For strand burner case only, including the modifications to control the phase change velocity on certain inferface surfaces.

* timing_GMRES: 

Measuring the timing of the GMRES solver.

* dc_lagging_preprocessing_mid_combustion: 

DC lagging as preprocessing feature. The heat of combustion has been changed from 0 to 2e6.

* JCP-sphere: 

For the sphere problem with the geometric conservation data.

* dc_lagging: 

(Depressed) the initial wrong implementation of the DC lagging feature.

* print_interface_error: 

Printing out the error of the interface conditions.