Bayesian spatial interpolation has been used to establish type 2 datasets.

The [Figure](https://github.com/metno/NGCD/blob/master/figs/NGCD_Bspat_scheme.png) below shows the processes that build the NGCD datasets.
* The input data is the [CASE](https://github.com/metno/NGCD/wiki/CASE) archive of text files, which includes the station observations used.
* each variable has its own dedicated procedure implementing the spatial interpolation (Bspat_...). The dedicated procedures return the gridded analysis fields as a netCDF file, moreover diagnostics at station points is returned as text files. 
* The daily gridded fields are stored in production archives. One file for each day so that it would be easier to rerun short time intervals, if needed
* nc_wrapper is the program that wraps the daily fields into one single netCDF file for each variable that includes all the gridded fields. 
* The big netCDF file is made available to the users via [thredds.met.no](http://thredds.met.no/thredds/catalog.html)


![Fig01](https://github.com/metno/NGCD/blob/master/figs/NGCD_Bspat_scheme.png)

[Bspat](https://github.com/metno/NGCD/tree/master/Bspat) Directory Tree
-----------------------------------------------------------------------

* _R_ directory contains the two main programs implementing the statistical interpolation
  * _Bspat_RR.R_ spatial interpolation of daily total precipitation (R-code)
  * _Bspat_T.R_ spatial interpolation of daily aggregated temperature: mean, minimum and maximum (R-code)
* _src_ functions used by the main program that are not written in R. Note that in order to use this function within the R codes, they must be compiled with the command "R CMD SHLIB _function_name_" so to create the shared object code (_function_name.so_)
  * _RR_ C functions called by _Bspat_RR.R_
    * _oi_first.c_ Optimal Interpolation, preliminary elaboration 
    * _oi_fast.c_ Optimal Interpolation 
  * _T_ C functions called by _Bspat_T.R_
    * _oi_first.c_ Optimal Interpolation, preliminary elaboration 
    * _oi_fast.c_ Optimal Interpolation 
    * _oi_xb_fast.c_ Optimal Interpolation used in the construction of the pseudo-background field