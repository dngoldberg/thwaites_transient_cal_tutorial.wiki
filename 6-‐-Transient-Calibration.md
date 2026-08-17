This page instructs how to build a time-dependent adjoint model with Tapenade -- which is the first step in a transient calibration. Below, we go through how to build the executable; the important code files; and the important input and parameter files.

# Building the executable

In the scripts directory, you will again run the `make_tap.sh`. Though this time, pass the command line argument `gentim`. The meaning of this argument is explained below.

The compilation will take about as long as the snapshot compilation. You will find the executable in the `build_gentim_tap` directory.

# What is the difference? (Code)

The only difference in the models, in terms of source code, lies in the source file `CTRL_SIZE.h`. The version in the `build_gentim_tap` directory (which was modified by the build script) is as follows:

```
c     ==================================================================
c     CTRL_SIZE.h
c     ==================================================================

#if (defined (ALLOW_GENARR2D_CONTROL) || defined (ALLOW_GENARR3D_CONTROL) || defined (ALLOW_GENTIM2D_CONTROL))

C     Generic control variable array dimension
C     ----------------------------------------
C
C     maxCtrlArr2D :: number of 2-d generic init. ctrl variables
C     maxCtrlArr3D :: number of 3-d generic init. ctrl variables
C     maxCtrlTim2D :: number of 2-d generic tim-varying ctrl variables
C     maxCtrlProc  :: number of pre-processing options per ctrl variable

      integer     maxCtrlArr2D
      parameter ( maxCtrlArr2D = 0 )

      integer     maxCtrlArr3D
      parameter ( maxCtrlArr3D = 0 )

      integer     maxCtrlTim2D
      parameter ( maxCtrlTim2D = 3 )

      integer     maxCtrlProc
      parameter ( maxCtrlProc = 1 )

#endif

CEH3 ;;; Local Variables: ***
CEH3 ;;; mode:fortran ***
CEH3 ;;; End: ***
```

In the snapshot experiment, `maxCtrlArr2D` is equal to 3, and `maxCtrlTim2D` is zero. *What does this mean?* MITgcm handles control variables through specialised arrays called **control** arrays. They are the ultimate "independent variables" in the automatic differentiation (the cost function is the "dependent variable"). At some point in the code -- through parameters we set -- certain fields (such as $\beta$ for STREAMICE, or perhaps surface heat flux for the ocean model), are "mapped" to these controls, which effectively transforms these physical fields into dependent variables. We specify at compile time how many independent variables we want to use, to save memory. The independent variables can be 2D and time-independent, or 2D and time-dependent, or 3D. In the snapshot optimisation, controls were required to be time-independent, and `maxCtrlTim2D` was zero. In the simulation you will run, the **cost** will be time dependent, but the **controls** will be time-independent -- meaning it still work with `maxCtrlarr2D = 3` and `maxCtrlTim2D = 0`. But *allowing* time-dependent controls means that we can still use them if we want, without recompiling; or we can set our time-dependent controls to be *effectively* time-independent, as is done here.

# What is the difference? (Input and Parameters)

In the scripts directory, call

`bash prepare_tc.sh tap`.

This will create a directory `run_tc_tap`. Examine this directory. The version of `data.streamice` is different (softlinked to `input/data.streamice_gentim`. Firstly, look at the last parameter section of this file:

```
 &STREAMICE_COST
 streamice_wgt_vel = .005
 streamice_wgt_vel_norm = 0.0
 streamice_wgt_tikh_bglen = .2e5
  streamice_wgt_tikh_beta = .2e5
 streamice_wgt_tikh_gen = 0.0e4
 streamice_wgt_surf = 1.000
 streamice_wgt_prior_bglen = .0001
 STREAMICEvelOptimTCBasename = 'velocity_constraints/velobsMoug'
 STREAMICEvelOptimSnapBasename = 'velobsSnap'
 STREAMICEsurfOptimTCBasename = 'surface_constraints/CPOMSmith_surf',
 STREAMICEBglenCostMaskFile = 'BglenPattynMask.bin'
 STREAMICE_do_timedep_cost = .true.
 STREAMICE_do_snapshot_cost = .false.
 streamice_vel_cost_timesteps = 18 30 42 54 66 78 90 102 114 126 138 150 162
 streamice_surf_cost_timesteps = 36 96 156
 /
```
Some parameters are the same, but importantly, `STREAMICE_do_timedep_cost` is `.true.` and `STREAMICE_do_snapshot_cost` is `.false.` This means that rather than find the misfit with `velobsSnap*.bin` at the end of the run, velocity and surface elevation are compared with a number of files at set time steps. 

The velocity and surface files are in the folders `velocity_constraints/` and `surface_constraints/`. Have a look in these directories; compare the file names with the "templates" in `STREAMICEvelOptimTCBasename` and `STREAMICEsurfOptimTCBasename`. The specified time steps are set with `streamice_vel_cost_timesteps` and `streamice_surf_cost_timesteps`. You will run for 96 time steps; no errors will occur if e.g. `streamice_vel_cost_timesteps` contains values larger than this. If, say, `velocity_constraints/velobsMoug0000000018u.bin` is missing, there will be a runtime error.

# Running the code

You cannot run the simulation right away. Firstly, change `optimcycle` in `data.optim` to 0.

There is a more involved change as well. `data.streamice` contains the two lines:
``` 
STREAMICEglenconstfile = 'BglenCoul.bin',
STREAMICEbasaltracFile = 'BetaCoul.bin',
```
These binary files do not exist. You can do one of two things:
- you can create new binary files 'BglenCoul.bin' and 'BetaCoul.bin' from the snapshot experiment. Here, you will add the initial guesses to the "increments" calculated by the optimisation. The initial guess for $\beta$ is stored in the output MDS file `C_basal_fric` which can be found in any of the `runoptiter*` files in the snapshot experiment (it never changes) and the initial $\overline{B}$ in `B_glen_sqrt`. The "increments" can be found in the mds files `gradcontrol/xx_beta.XXXXXXXXXX.*` and `gradcontrol/xx_bglen.XXXXXXXXXX.*` (as with diagnostics files, you just need to specify the root name and iteration step.) The updated fields are generated by adding the initial to the increment, and saving as a binary file (see the `setupExperimentTc.py` file for examples on doing this). 
- you can simply use the initial guesses, by reading `C_basal_fric` and `B_glen_sqrt` without adding increments as above. This may be safer in case the increments make the model solver poorly conditioned.
- Ideally, you could initialise $\beta$ without a binary file, as is done in the Snapshot experiment. *At the moment, initialising beta in this way leads to an error, I am trying to determine why*.

Once all is set up correctly, you can run via `mpirun -n 20 ./mitgcmuv_ad &`. The `&` is to pipe each processor to STDOUT.00XX, as this will take a while. You can query STDOUT.0000 for progress (e.g. `grep -i niter STDOUT.0000`). The entire run should take about 15 minutes. (On ARCHER2, with 100 cores, the time is around 6-7 minutes -- so maybe not as many cores are needed!) It is not recommended to do an inversion on the geoscience computers, but you take a few extra inversion steps.

Once done, visualise the adxx_bglen and adxx_beta fields, and compare with the snapshot results.
