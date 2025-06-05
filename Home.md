[General instructions to run UFS-AR: hourly_nest branch of NOAA-EPIC's global-workflow](https://docs.google.com/document/d/1xeFXiSUZ2P1ZuIvSswhVhF-fZiEaRdB3GabKYtmA8vo/edit?tab=t.0)

Please reach out to david.burrows@noaa.gov (Alex Burrows) if you have questions or see issues. Thanks!

**Clone**: 
```
git clone --recurse-submodules --branch=hourly_nest https://github.com/NOAA-EPIC/global-workflow.git
```

**Build**: 
```
cd global-workflow/sorc
./build_all.sh gfs gsi
```

**Link nest**:
```
./link_workflow.sh  --nest
```

**Experiment set up**:
```
cd ../workflow
source gw_setup.sh

BASEDIR=/gpfs/f6/bil-fire8/scratch/David.Burrows/global-nest/may30

./setup_expt.py gfs cycled --pslot hnest_C384_may29 --idate 2023021918 --edate 2023022018 --start cold --interval 6 --resdetatmos 384 --configdir $PWD/../parm/config/hourly --comroot $BASEDIR/comroot --expdir $BASEDIR/expdir --icsdir /gpfs/f6/bil-fire8/world-shared/David.Burrows/global-nest/ICS/global-nest/C384/ --nens 0

./setup_xml.py /gpfs/f6/bil-fire8/scratch/David.Burrows/global-nest/may30/expdir/hnest_C384_may29
```

**Run experiment**:
```
cd /gpfs/f6/bil-fire8/scratch/David.Burrows/global-nest/may30/expdir/hnest_C384_may29
rocotorun -w hnest_C384_may29.xml -d hnest_C384_may29.db
```

- Fix files for globe and nest: `/gpfs/f6/bil-fire8/world-shared/David.Burrows/global-nest/fix`
- ICS: `/gpfs/f6/bil-fire8/world-shared/David.Burrows/global-nest/ICS/global-nest/C384`
- Dump data: `/gpfs/f6/bil-fire8/world-shared/David.Burrows/global-nest/dump`

Estimated CPU time for highest-grossing CPU jobs for 10 days of forecasts at 120 hours.
* gfs_fcst_seg0 27515.5 days
* gdas_fcst_seg0 10293.3 days
* gfs_anal 1596.6 days
* gdas_anal 8019.2 days
* gdas_verfrad 204.8 days
* gdas_analdiag 136 days
* gfs_atmos_prod 54.7 days