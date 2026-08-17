We have run a single iteration of the snapshot optimisation. But we can automate the rest by the use of a few scripts from the `scripts` folder.

# Setting up the optimisation

Firstly, create softlinks to two scripts in the `run_snap` directory:

```
ln -s ../scripts/add0upto3c .
ln -s ../scripts/clear_optim.sh .
```

The third script, `scripts/opt_script.sh`, i would recommend copying rather than softlinking so that you can make nonpermanent changes to it.

## OPTIM_M1QN3

You will need to download an additional code for the next step. In the top level directory of this repo (or anywhere), clone from [this repository](https://github.com/mjlosch/optim_m1qn3). [M1QN3](https://who.rocq.inria.fr/Jean-Charles.Gilbert/modulopt/optimization-routines/m1qn3/m1qn3.html) is a very widely used quasi-newton large-scale optimiser, and Martin Losch has adapted it to be used with the MITgcm. 

Once cloned, you will need to build it. An appropriated makefile can be generated as follows. From the top level of `optim_m1qn3`, do the following:
```
cd src
./prep_make ../../build_snap_tap/
```
Here, i have assumed the location of the MITgcm build directory -- optim_M1QN3 needs the information here to build the correct makefile.

Once it is created, open Makefile in an editor, and modify the line beginning with `TOOLSDIR`: the variable must point to the `/tools` directory of your MITgcm code tree, e.g. 
```
TOOLSDIR   = /scratch/dgoldber/MITgcm/tools
```
Then, uncomment the line:
```
MAKEDEPEND=$(TOOLSDIR)/xmakedepend
```
Alternatively, you can make these changes to `src/make_templ` so you don't need to do it again.

Now, build the optimisation executable with
```
make depend
make
```
Again, if any issues, try firstly deactivating conda. If it works, you now have an executable `optim.x`, which you will need to copy or softlink as directed below.

## The OPTIM directory

In your `run_snap` directory, create a folder OPTIM. change to this directory and soft-link `data.optim` and `data.ctrl`. **Do not `cp` them**.
```
mkdir OPTIM
cd OPTIM
ln -s ../data.optim .
ln -s ../data.ctrl .
```
Also, copy `optim.x` from `optim_m1qn3/src` to the `OPTIM` folder. the contents of `OPTIM` should be
```
data.ctrl  data.optim  optim.x
```

Now, change back to the run directory and call `./clear_optim.sh`. This removes a number of model outputs, and importantly sets the `optimcycle` parameter of `data.optim` to -1, which is expected by the `opt_script.sh` script. This should also be done at the beginning of each optimisation, unless you are sure the previous one finished cleanly.

**NOTE**: the steps above are automated in the script `prepare_snap.sh` -- but it is useful to go through these steps manually to start.

# Running the optimisation

Now you are ready. Select how many iterations you would like to do by setting `itermax`. (I would suggest a small number to start, 5 or 10.) ALso make sure the variable `procsonnode` -- the number of cpus -- is set correctly. Then call it via `bash opt_script.sh`. 

With 10 optimisation cycles (`itermax=10`) i see the following output:
```
Beginning of script
Beginning of script
Beginning of iteration 000
cp: cannot stat 'OPTIM/ecco_ctrl_MIT_CE_000.opt0000': No such file or directory
Running mitcgm_ad: iteration 000
(PID.TID 0000.0001)  global fc =   2.81451778091579E+04
Cleaning
mv: cannot stat 'runoptiter000/wunit*.*data': No such file or directory
Line-search: iteration 000
 optimcycle=0,
Beginning of iteration 001
Running mitcgm_ad: iteration 001
(PID.TID 0000.0001)  global fc =   2.79739211342432E+04
Cleaning
mv: cannot stat 'runoptiter001/wunit*.*data': No such file or directory
Line-search: iteration 001
 optimcycle=1,
Beginning of iteration 002
Running mitcgm_ad: iteration 002
(PID.TID 0000.0001)  global fc =   1.78284371950621E+04
Cleaning
mv: cannot stat 'runoptiter002/wunit*.*data': No such file or directory
Line-search: iteration 002
 optimcycle=2,
Beginning of iteration 003
Running mitcgm_ad: iteration 003
(PID.TID 0000.0001)  global fc =   1.36898316977687E+04
Cleaning
mv: cannot stat 'runoptiter003/wunit*.*data': No such file or directory
Line-search: iteration 003
 optimcycle=3,
Beginning of iteration 004
Running mitcgm_ad: iteration 004
(PID.TID 0000.0001)  global fc =   4.49738772978787E+03
Cleaning
mv: cannot stat 'runoptiter004/wunit*.*data': No such file or directory
Line-search: iteration 004
 optimcycle=4,
Beginning of iteration 005
Running mitcgm_ad: iteration 005
(PID.TID 0000.0001)  global fc =   3.74667699295663E+03
Cleaning
mv: cannot stat 'runoptiter005/wunit*.*data': No such file or directory
Line-search: iteration 005
 optimcycle=5,
Beginning of iteration 006
Running mitcgm_ad: iteration 006
(PID.TID 0000.0001)  global fc =   1.94963276096035E+03
Cleaning
mv: cannot stat 'runoptiter006/wunit*.*data': No such file or directory
Line-search: iteration 006
 optimcycle=6,
Beginning of iteration 007
Running mitcgm_ad: iteration 007
(PID.TID 0000.0001)  global fc =   1.28125466827245E+03
Cleaning
mv: cannot stat 'runoptiter007/wunit*.*data': No such file or directory
Line-search: iteration 007
 optimcycle=7,
Beginning of iteration 008
Running mitcgm_ad: iteration 008
(PID.TID 0000.0001)  global fc =   7.31564882078895E+02
Cleaning
mv: cannot stat 'runoptiter008/wunit*.*data': No such file or directory
Line-search: iteration 008
 optimcycle=8,
Beginning of iteration 009
Running mitcgm_ad: iteration 009
(PID.TID 0000.0001)  global fc =   6.79577472141030E+02
Cleaning
mv: cannot stat 'runoptiter009/wunit*.*data': No such file or directory
Line-search: iteration 009
 optimcycle=9,
Beginning of iteration 010
Running mitcgm_ad: iteration 010
(PID.TID 0000.0001)  global fc =   6.66554469895814E+02
Cleaning
mv: cannot stat 'runoptiter010/wunit*.*data': No such file or directory
Line-search: iteration 010
 optimcycle=10,
```
I am not given much detail, but I see the cost function (`global fc`) is decreasing. If i wanted to, i could increase `itermax` in `opt_script.sh` and start the optimisation again from this point. 

In the `run_snap` folder, a number of `runoptiterXXX` directories contain the output of each run of MITgcm (these can take up a lot of storage if you are not careful), and the `STDOUT.0000` of each run is saved as `outputopiterXXX` so you can track the values of cost terms. All control fields, and adjoint control fields, are stored in `gradcontrol`. The documentation of [optim_m1qn3](https://github.com/mjlosch/optim_m1qn3) might provide other helpful details about what is going on in the optimisation.

### Results of inversion

When I run the optimisation for 50 iterations, I see the following changes to the $\beta$ and $\overline{B}$ fields (or rather, the $\sqrt{\overline{B}}$ field):

<img width="700" height="300" alt="bglen_beta" src="https://github.com/user-attachments/assets/13ea627d-c601-4527-8a93-9e246bed610d" />

Note that this is the **change** in the fields, not their final values. The changes to $\overline{B}$ on grounded ice are minimal, most changes are in the ice shelf where $\beta$ does not play a role. This could be because of the "prior" cost term which penalises change over grounded ice in this field, though the parameter which controls this, `streamice_wgt_prior_bglen`, is quite small (0.0001).

The observed, initial and final velocities are shown here:

<img width="1100" height="300" alt="vels" src="https://github.com/user-attachments/assets/c59e3ae8-7396-40a3-9302-2245cff47ac2" />

On the left is the observed speed from MEaSUREs. The centre is the speed at the initial iteration of the optimisation/inversion. The right is the speed at the final iteration, when the cost is no longer increasing appreciably. On grounded ice, the match is reasonable, but on Thwaites ice shelf it is poor. It is not completely clear why; when an inversion is run for the Amundsen as a whole with BedMachine and MEaSUREs, the fit on the ice shelves is much better. It is possible that the temporal mismatch in geometry and observed velocities causes this to happen.
