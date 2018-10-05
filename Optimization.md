# Time-stepping changes

Changing nsplit=10 and rsplit=3 to nsplit 4 and rsplit=6: changes the CSLAM time-step from 180s to 225s and remapping time-step from 180s to 450s (FV uses 450s).

* Remapping goes from 16s to 13s.
* prim_advec_tracers_fvm goes from 730s to 590s which is a 24% speed-up (which pretty much matches the 25% increase in CSLAM time-step!). 

Please note that this configuration is not stable unless nu_top is increased from 2.5e5 to 1e6.

# Code optimization

Baseline is based on CISL optmizations and use namelist:

* nsplit=4
* rsplit=6
* qsplit=1
* fvm_supercycling = 3
* fvm_supercycling = 3
* largeCourant_incr = .false.

### Remove time dimension in fvm variables speeds-up dycore by almost 9%

