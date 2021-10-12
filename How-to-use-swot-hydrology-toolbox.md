## Select_orbit
```
usage : python $SWOT_HYDROLOGY_TOOLBOX/select_orbit_cnes/select_orbit_cnes.py rdf/parameter_orbit.rdf output_directory
```
This step generates the different orbits passes which see a given area determined by lat,lon coordinates for each corner. This step only needs to be run only one time for each scene.

* Mission name and Mission start time doesn't need to be changed by the user
* Orbit repository is the repository where the science orbit is stored. If you changed it, you have to be sure that your orbit files are the the correct format.
* The studied area bounding box is used to defined the corner of the scene. You have to be sure that your input shapefile used in the next step of the simulation is inclued inside this bounding box.
* Azimuth spacing, Swath width, NR cross track  are specific to the SWOT mission. Be aware that if you change them, you can change the working point of the mission.
* passplan option is used to produce a txt file which can be used by the simulation to produce multitemporal simulation. It will generate a file with the difference dates/passes that observe a scene during the selected time, between simulation_start_time  and simulation_stop_time. 

A passplan output file is described below:

run         cycle orbit MissionTime year DayOfYear       date     time

c007_t320      7  320    11801616   2022 227.59278 2022-08-15 14:13:36

c007_t014      7   14    10857047   2022 216.66027 2022-08-04 15:50:47

c007_t085      7   85    11077808   2022 219.21537 2022-08-07 05:10:08

c007_t292      7  292    11715175   2022 226.59230 2022-08-14 14:12:55

c007_t391      7  391    12022377   2022 230.14788 2022-08-18 03:32:57

c007_t363      7  363    11935936   2022 229.14741 2022-08-17 03:32:16

c008_t014      8   14    12659744   2022 237.52481 2022-08-25 12:35:44

c008_t085      8   85    12880505   2022 240.07992 2022-08-28 01:55:05




**RDF template :**
```
!== Mission specific parameters ==
Mission name = SWOT
Mission start time = 2022-04-01                                                  


!== Orbit parameters ==

!Directory of theoretical orbit files
Orbit repository = $SWOT_HYDROLOGY_TOOLBOX/select_orbit_cnes/swot_science_orbit_june_2015

!Studied area bounding box
DEM south latitude (deg) = 45.1
DEM north latitude (deg) = 45.4
DEM west longitude (deg) = 1.9
DEM east longitude (deg) = 2.1

!PixC mapping parameters
Azimuth spacing (m) = 21.875000 
Swath width (m) = 120000.000000
NR cross track (m) = 10000.000


!== Pass plan parameters ==
passplan = yes
simulation_start_time = 2022-08-01
simulation_stop_time = 2022-09-01


!== Output parameters ==
GDEM Orbit prefix = test.gdem_orbit 
```

## Large Scale Simulator (sisimp)
```
usage : python $SWOT_HYDROLOGY_TOOLBOX/sisimp/proc_sisimp.py parameter_sisimp.rdf
```
This step produces pixel cloud product using a direct simulation. Product format is respected, some of fields can be empty.
This step uses as input a shapefile representing the different water bodies. For each orbit number selected, a pixel cloud representing the different water bodies are created, respecting the SWOT geometry and noise error. 
Different options are usable to handle the height level of water bodies (constant height, 2D model, heights from an external file, etc.

The different assumption and approximations are : 
- geometric distorsions (as layover) are not simulated.
- dark water is not applied (a model is under development)
- processing error from pixel cloud processor are not introduced (unwrapping errors, detection errors, etc.)

**RDF template :**
```
Run directory for orbits = $SWOT_HYDROLOGY_TOOLBOX/test/river_and_lake/output/orbit
Shapefile path = $SWOT_HYDROLOGY_TOOLBOX/test/river_and_lake/data/river_and_lake
Output directory = $SWOT_HYDROLOGY_TOOLBOX/test/river_and_lake/output/simu

!### Noise and error files 
Noise file path = $SWOT_HYDROLOGY_TOOLBOX/sisimp/data/height_noise_presum2.txt
roll_file_name = /work/ALT/swot/swotpub/SWOT_Simulator_data/input_data/large_scale_sim_scene/data_sim_roll_v1.nc

!### Orbit parameters
!3 options =
!Multiple orbit = yes (default) => all orbit files in Orbit directory will be processed
!Multiple orbit = no => set the Orbit to a correct number found in the Orbit directory; only this orbit file will be processed
!Multiple orbit = passplan => orbit files will be processed according to passplan.txt file (generated if passplan = yes in select_orbit.rdf)
Multiple orbit = passplan !=no/yes/passplan
Orbit = 267

!### Simulation parameters
Swath width = 120000.
NR cross track = 10000.
Sensor wavelength = 0.0084
Range sampling = 0.75 !by default
Number of pixels in range = 3117 !3117 (10-60km) or 3500 (extended swath 5-65km)
Orbit jitter = 1000
Water flag = 4

!### Dark water
Dark water = yes
Scale factor dw = 0.1
Dark water percentage = 5
Dark water flag = 24
!Dark water seed = 12345678
Scale factor non detected dw = 2
Dark water detected percentage = 90
Dark water detected noise factor = 4


!### Error parameters
Height bias std = 0.1
Noise multiplier factor = 0.5 !1/sqrt(Nl) where Nl is 4
Geolocalisation improvement = no !yes (no cross-track noise applied) or no

!### Files in output
Create shapefile = yes !Produce output files also as shapefiles
Create dummy pixc vec river file = yes !Produce L2_HR_PIXCVecRiver product associated to PixC files

!== Height ==

!### Option 1 - Constant height model, uniform over each water body; height varies sinusoidally with time
!Specific option: [Height model A = 0.] & [!Height model] => no height applied, height in output onlyt contains errors
!### Constant height model parameters (same height for each water body) 
Constant height model A = 0.  !=0 to disable
Constant height model t0 = 47076
Constant height model period (days) = 365.25
!### Complex 2D height model parameters (2D variations added for lakes > [Height model min area]) 
!Height model = gaussian    !=polynomial or gaussian; if disabled, only constant height model
!Height 2d model min area = 100.     !(ha) min area of water bodies on which to add complex 2D height model (default=100.)
!Height 2d model stdv = 0.2        !stdv for gaussian model (ie Height model = gaussian)

!### Option 2 - Height is given from a specific attribute in the shapefile of water bodies
!Height model = reference_height
!Height shp attribute name = ref_height     !Name of the attribute (default=HEIGHT)

!### Option 3 - Height is given in a NetCDF file
!Height model = reference_file
!True height file = $SWOT_HYDROLOGY_TOOLBOX/test/river_and_lake/data/true_height_model_river_and_lake.nc

```

## River Processing
```
usage : python $SWOT_HYDROLOGY_TOOLBOX/scripts/l2pixc_to_rivertile.py path_to_output_simu/pixc_annotation_xxx.rdf output_river --parameter_riverobs rdf/parameter_river.rdf
```
This step generates the river product (reaches, nodes and pixvec products). This step contains two main parts : 
- RiverObs, which produces the reaches and nodes produces by aggregating pixel along the centerline
- Improved geoloction, which creates a constrained geolocation of the pixel cloud, using heights estimated from RiverObs. These new geolocation are produced in the pixvec product.

**RDF template :**

Be careful here. The only change which needs to be done is shape_file_root. The other fields 'REPLACE_ME' are automaticly changed by the code, using pixel cloud attributes.

```
width_db_file             (-) = None
shape_file_root           (-) = TO_BE_CHANGED_BY_USER (on cluster, here : /work/ALT/swot/swotpub/BD/BD_rivers/prior_db_reaches/ADT_priordatabase_reaches_polylines_v2/EU_reaches_data_discharge_depth_chn_grdc_below60N_revised_v2_GCS)
l2_file                   (-) = 'REPLACE_ME'
fout_reach                (-) = 'REPLACE_ME'
fout_node                 (-) = 'REPLACE_ME'
fout_index                (-) = 'REPLACE_ME'
lonmin                    (-) = 'REPLACE_ME'
lonmax                    (-) = 'REPLACE_ME'
latmin                    (-) = 'REPLACE_ME'
latmax                    (-) = 'REPLACE_ME'
bounding_box              (-) = 'lonmin, latmin, lonmax, latmax'
lat_kwd                   (-) = 'latitude'
lon_kwd                   (-) = 'longitude'
class_kwd                 (-) = 'classification'
height_kwd                (-) = 'height'
xtrack_kwd                (-) = 'cross_track'
class_list                (-) = [2, 3, 4, 22, 23, 24]
fractional_inundation_kwd (-) = 'continuous_classification'
use_fractional_inundation (-) = [True, True, False, False, False, False]
use_segmentation          (-) = [False, True, True, False, True, True]
use_heights               (-) = [False, False, True, False, False, False]
min_points                (-) = 100
clip_buffer               (-) = 20.0
use_width_db              (-) = False
ds                        (-) = 300.0
refine_centerline         (-) = False
smooth                    (-) = 0.01
alpha                     (-) = 1
max_iter                  (-) = 1
scalar_max_width          (-) = 600.0
minobs                    (-) = 10
trim_ends                 (-) = False
fit_types                 (-) = ['OLS', 'WLS', 'RLM']
min_fit_points            (-) = 3
do_improved_geolocation   (-) = True
geolocation_method        (-) = taylor
```

## Lake Processing

```
usage : python $SWOT_HYDROLOGY_TOOLBOX/scripts/rivertile_to_laketile.py path_to_output_river/river-annotation.rdf output_lake -f --parameter_laketile rdf/parameter_laketile.cfg
```

This step generates the lake product (pixvec product and polygon products). This step is divided in different steps :
- Identify each water body (which are not processed by River Processing)
- Produce an estimation of the heights of each water body (using different models)
- Create the constrained geolocation using these heights (pixvec product)
- Create the polygon product
- Link the different polygons to the database

**RDF template :**

Be careful here. You don't need to replace the REPLACE_ME, it is automaticly done by the code. Some of fields are mandatory (PATHS, OPTIONS) and other are optional and can be overwritted (CONFIG_OVERWRITE)

```
[PATHS]
PIXC file = REPLACE_ME
PIXCVecRiver file = REPLACE_ME
Output directory = REPLACE_ME

[OPTIONS]
# To also produce LakeTile_edge and LakeTile_pixcvec as shapefiles (=True); else=False (default)
Produce shp = True
# Verbose level; =DEBUG or =INFO
Verbose level = DEBUG
# Generate log file in the output directory (=True) or print on screen (=False; default)
Log file = False

[CONFIG_OVERWRITE]

# Lake a priori database
LAKE_DB = TO_BE_CHANGED_BY_USER (on cluster, here: /work/ALT/swot/swotpub/BD/BD_lakes/20170905_Franc/priordb_lakes_france.shp)
# Lake identifier attribute name in the database
LAKE_DB_ID = lake_id
# Shapefile with polygons of continents
CONTINENT_FILE = TO_BE_CHANGED_BY_USER (on cluster, here: /work/ALT/swot/swotpub/BD/major_basins/FAO/major_hydrobasins.shp)
# List of classification flags to keep for processing (ex: 3;4)
CLASSIF_FLAGS = 3;4

# Min size for a lake to generate a lake product (=polygone + attributes) for it
MIN_SIZE = 1.0  # In ha

# To improve PixC golocation (=True) or not (=False)
IMP_GEOLOC = True

# Method to compute lake boundary or polygon hull
# 0=convex hull 1=concav hull 2=concav hull radar vectorisation
HULL_METHOD = 2

# Maximal standard deviation of height inside a lake
STD_HEIGHT_MAX = 10

# Big lakes parameters for improved geoloc; used only if imp geoloc=1
BIGLAKE_MODEL = polynomial
BIGLAKE_MIN_SIZE = 5000
BIGLAKE_GRID_SPACING = 4000
BIGLAKE_GRID_RES = 8000

# Nb digits for lake counter
NB_DIGITS = 4
```
