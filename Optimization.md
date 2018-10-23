# Time-stepping changes

Changing nsplit=10 and rsplit=3 to nsplit 5 and rsplit=6 (using large Courant number increment) changes dyn_run from 
 122.430s to 78.498s (a 0.6x speed-up). 

(please note that this configuration is not stable unless nu_top is increased from 2.5e5 to 1e6).

# Code optimization


### CONFIG1: Remove time dimension in fvm variables 

Speeds-up dycore by almost 9%

### CONFIG2: level dependent fvm_supercycling

In jet (level 33>k>0) run fvm_supercycling_jet=3 and elsewhere increase Courant number fvm_supercycling=6

Speeds dycore up by 21% compared to CONFIG1.

### CONFIG3: fvm_supercycling=fvm_supercycling_jet=6 and use large Courant number increment in all layers

This configuration needs to be tested for accuracy since the large Courant number increment is 1st order; so any tracer mass getting advected beyond Courant number one is only 1st order accuracte.

Dynamical core total is 50% faster than CONFIG1 adn 24% faster than CONFIG2 

# TODO

check with test tracers (mass-conservation etc.)

# user_nl_cam

user_nl_cam used for performance studies:

se_hypervis_subcycle = 1

se_statefreq       = 244

empty_htapes       = .true.

inithist           = 'YEARLY'

se_nu_top              =  1e6

se_nsplit           = 4

se_rsplit           = 6

se_fvm_supercycling = 6

se_fvm_supercycling_jet = 3

se_large_courant_incr          = .false.

se_kmax_jet = 32

se_kmin_jet = 1

ncdata = '/glade/p/cgd/amp/pel/inic/waccm.i.spinup.nc'

fincl1 = 'PS'

fincl2 = 'PS'

fincl3 = 'PS'

fincl4 = 'PS'

fincl5 = 'PS'

fincl6 = 'PS'

fincl7 = 'PS'

fincl8 = 'PS'
