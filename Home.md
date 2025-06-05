[General instructions to run UFS-AR: hourly_nest branch of NOAA-EPIC's global-workflow](https://docs.google.com/document/d/1xeFXiSUZ2P1ZuIvSswhVhF-fZiEaRdB3GabKYtmA8vo/edit?tab=t.0)

Please reach out to david.burrows@noaa.gov (Alex Burrows) if you have questions or see issues. Thanks!

**Clone**: 
git clone --recurse-submodules --branch=hourly_nest https://github.com/NOAA-EPIC/global-workflow.git

**Build**: 
cd global-workflow/sorc
./build_all.sh gfs gsi

**Link nest**:
./link_workflow.sh  --nest

**Experiment set up**:
cd ../workflow
source gw_setup.sh

BASEDIR=/gpfs/f6/bil-fire8/scratch/David.Burrows/global-nest/may30

./setup_expt.py gfs cycled --pslot hnest_C384_may29 --idate 2023021918 --edate 2023022018 --start cold --interval 6 --resdetatmos 384 --configdir $PWD/../parm/config/hourly --comroot $BASEDIR/comroot --expdir $BASEDIR/expdir --icsdir /gpfs/f6/bil-fire8/world-shared/David.Burrows/global-nest/ICS/global-nest/C384/ --nens 0

./setup_xml.py /gpfs/f6/bil-fire8/scratch/David.Burrows/global-nest/may30/expdir/hnest_C384_may29

**Run experiment**:
cd /gpfs/f6/bil-fire8/scratch/David.Burrows/global-nest/may30/expdir/hnest_C384_may29
rocotorun -w hnest_C384_may29.xml -d hnest_C384_may29.db

Fix files for globe and nest: /gpfs/f6/bil-fire8/world-shared/David.Burrows/global-nest/fix
ICS: /gpfs/f6/bil-fire8/world-shared/David.Burrows/global-nest/ICS/global-nest/C384
Dump data: /gpfs/f6/bil-fire8/world-shared/David.Burrows/global-nest/dump

<div dir="ltr" style="margin-left:0pt;" align="left" id="docs-internal-guid-87ad1657-7fff-0501-01c0-4c154457a8ad">
10-day of 120 hour forecasts | # Runtimes | CPUTimeRaw | Total CPU Time (seconds) | Total CPU time (days)
-- | -- | -- | -- | --
gfs_fcst_seg0 | 40 | 59433600 | 2377344000 | 27515.55556
gdas_fcst_seg0 | 240 | 3705600 | 889344000 | 10293.33333
gfs_anal | 40 | 3448704 | 137948160 | 1596.622222
gdas_anal | 240 | 2886912 | 692858880 | 8019.2
gdas_verfrad | 240 | 73728 | 17694720 | 204.8
gdas_analdiag | 240 | 48960 | 11750400 | 136
gfs_atmos_prod | 160 | 29568 | 4730880 | 54.75555556

</div>