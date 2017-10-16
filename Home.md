# Welcome to the Emissions_Ecacor wiki!

An important part of the air pollution modeling is the emissions inventories, here a set of fortran codes are used to convert the annual emissions inventory to a WRF-chem model input.

## Sistem Description

* Spatial allocation Area sources by using: population (01_pob directory), agricultura, forest, airport, bus central, maritime ports, railroads, paved and unpaved roads (02_emis dir).
* Spatial allocation Mobile sources: road and highways (03_movilspatial and 05_semisM)
* Temporal distribution Area sources by using SCC codes (04_temis).
* Temporal distribution Mobile (06_temisM)
* Temporal distribution Fixed sources (07_puntual)
* Chemical distribution of gas emission for area, mobile and fixed sources and aggregation in chemical mechanisms (08_spec)
* Chemical distribution of PM2.5 emission for area, mobile and fixed sources (09_pm25spec)
* Storage in netcdf file

The data used are