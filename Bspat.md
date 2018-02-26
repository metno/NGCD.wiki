Bayesian spatial interpolation has been used to establish type 2 datasets.

The [Figure](https://github.com/metno/NGCD/blob/master/figs/NGCD_Bspat_scheme.png) below shows the processes that build the NGCD datasets.
* The input data is the [CASE](https://github.com/metno/NGCD/wiki/CASE) archive of text files, which includes the station observations used.
* each variable has its own dedicated procedure implementing the spatial interpolation (Bspat_...). The dedicated procedures return the gridded analysis fields as a netCDF file, moreover diagnostics at station points is returned as text files. 
* The daily gridded fields are stored in production archives. One file for each day so that it would be easier to rerun short time intervals, if needed
* nc_wrapper is the program that wraps the daily fields into one single netCDF file for each variable that includes all the gridded fields. 
* The big netCDF file is made available to the users via [thredds.met.no](http://thredds.met.no/thredds/catalog.html)


![Fig01](https://github.com/metno/NGCD/blob/master/figs/NGCD_Bspat_scheme.png)