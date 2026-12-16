# README

This is the repository for the paper "Meteorological drivers of extreme renewable energy shortage events in Germany and their sensitivity under climate change"

Summary:

Periods of extremely low renewable energy production and high energy demand are critical for grid stability in energy systems that depend increasingly on renewable energy sources. 
However, rare but plausible extreme occurrences in intensity or persistence of so-called variable renewable energy shortages (VRES) may exceed the range of events that occurred in the historical record.
Here, we apply a simple energy model over Germany to 3760 years of climate data from different Earth System Models (ESMs) under current climate and with +2~°C global warming conditions.
The most extreme physically plausible VRES derived from ESM data are up to 7.14~\% (1-day events), 8.81~\% (7-day), and 11.63~\% (14-day) more severe than those observed in the same climate period.
The energy production only changes marginally under warming conditions, while the demand is decreasing due to higher winter temperatures. This reduces VRES event numbers on average. Importantly, however, the magnitude of potential worst-case extreme events remains similar in future simulations.

Link to the [preprint](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7346411)

## Info

0. Download data

    - Use dl_CMIP6.ipynb - CMIP6 data is available publicly from the ESGF https://pcmdi.llnl.gov/CMIP6/
    - dl_CESM_LE_{var}.py - CESM2 Large Ensemble data is available publicly from the GDEX https://gdex.ucar.edu/datasets/d651056/
    - dl_ERA5_{var}.py - ERA5 data is available publicly from the CDS https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels?tab=overview
    - German capacity data is available publicly from the MaStR https://www.marktstammdatenregister.de/MaStR/Datendownload under the dl-de/by-2-0 license (http://www.govdata.de/dl-de/by-2-0).
    - ENTSO-E data for Germany is available publicly from the SMARD data portal https://www.smard.de/home/downloadcenter/download-marktdaten/
    - Postcode data (used for spatial aggregation) is available publicly from ESRI ArcGIS Hub https://hub.arcgis.com/datasets/esri-de-content::postleitzahlengebiete-in-deutschland/explore?location=51.164397\%2C10.454123\%2C7
    - Population data (used for temperature weighting) is available publicly from Earth Data https://www.earthdata.nasa.gov/data/catalog/sedac-ciesin-sedac-gpwv4-popdens-r11-4.11
    - Global temperature data is available publicly from Berkeley Earth https://berkeleyearth.org/data/; GISTEMP https://data.giss.nasa.gov/gistemp/; Hadcrut https://www.metoffice.gov.uk/hadobs/

1. Calculate warming periods for the ESMs (01_Annual_Temperatures)
2. Preprocess, bias-correct and analyse variables (02_Var_Preprocessing_and_analysis)
3. Prepare simple energy model (preprocess capacity data etc.) (03_SEM_Preparation)
4. Calibrate the SEM and run it for different datasets (04_SEM_application)
5. Combine the different results for analysis (05_Post_processing)
6. Analyse the model outputs (06_RL_Analysis)
7. Detect VRES events and analyse the results (07_VRES_Detection_and_Analysis)
8. Perform a psl clustering and analyse the results (08_PSL_clustering)



## Authors:

Onno Nennecke, Dr. Peter Pfleiderer and Prof. Dr. Sebastian Sippel  
Institute for Meteorology
Faculty of Physics and Earth System Sciences  
Leipzig University

## Contact

Onno Nennecke: [onno.nennecke@uni-leipzig.de](onno.nennecke@uni-leipzig.de)

# License
[MIT](https://github.com/O-Nennecke/Nennecke_et_al_2026/blob/main/LICENSE)
