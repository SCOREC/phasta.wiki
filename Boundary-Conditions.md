## Time dependent boundary conditions

As far as now, we cannot fully set up a time dependent boundary condition in the GUI (simmodeler). A boundary condition can be treated as two parts:

1. One bit (either 0 or 1) to switch off and on of a boundary condition, which is "iBC" array in PHASTA scope; 

2. One or a set of double numbers to indicate the value of a boundary condition, which is "BC" array in PHASTA scope. 

To set up time dependent boundary condition for PHASTA, what we can do is setting up "iBC" by using the GUI and "BC" by hacking the code. 

For the GUI part, the process should be the same as defining a constant boundary condition. The only difference is that the value of the boundary condition is meaningless, because in the code, it will be replaced by a new value. 

For the hacking part, suggestions:

1. Make a flag which can be controlled by file solver.inp.  
2. When the flag is on, call a subroutine or something similar to replace the boundary condition value. 

For example, in the file “common/input_fform.cc" (line 348), a flag for a ramped inflow boundary condition is set as "iramp": 

    if((string)inp.GetValue("Ramp Inflow") == "True") turbvari.iramp=1;

Then, in the file "compressible/itrdrv.f" (line 308, line 329), 

        if(iramp.eq.1) then
                call initBCprofileScale(vbc_prof,BC,yold,x)
    ! fix the yold values to the reset BC
                call itrBC (yold,  ac,  iBC,  BC,  iper, ilwork)
                isclr=1 ! fix scalar
                call itrBCsclr(yold,ac,iBC,BC,iper,ilwork)
        endif   
    ...
        if(iramp.eq.1) 
     &        call BCprofileScale(vbc_prof,BC,yold)

where it calls several subroutines to implement replacing the boundary condition value. Notice that the code finds the boundary by its geometry coordinates, which is hardcoded. 