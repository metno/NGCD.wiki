[Bspat](https://github.com/metno/NGCD/tree/master/Bspat) Directory Tree
-----------------------------------------------------------------------

* **R** directory contains the two main programs implementing the statistical interpolation
  * _Bspat_RR.R_ spatial interpolation of daily total precipitation (R-code)
  * _Bspat_T.R_ spatial interpolation of daily aggregated temperature: mean, minimum and maximum (R-code)
* **src** functions used by the main programs that are not written in R. Note that in order to use this function within the R codes, the user must build the shared object for dynamic loading with the command "R CMD SHLIB _function_name_" so to create the shared object (_function_name.so_)
  * _oi_rr_first.c_ Optimal Interpolation, preliminary elaboration 
  * _oi_rr_fast.c_ Optimal Interpolation 
  * _oi_t_first.c_ Optimal Interpolation, preliminary elaboration 
  * _oi_t_fast.c_ Optimal Interpolation 
  * _oi_t_xb_fast.c_ Optimal Interpolation used in the construction of the pseudo-background field
* **utilities** external R-functions called by the main programs
   * _OI_RR_fast.R_ Optimal Interpolation of precipitation. R-header for the external C-function.
   * _OI_T_fast.R_ Optimal Interpolation of temperature. R-header for the external C-function.
   * _OI_T_xb_fast.R_ Optimal Interpolation used in the construction of the pseudo-background field.  R-header for the external C-function.
    * _Bspat_PseudoBackground.R_ Construction of the pseudo-background field at station locations.
    * _RR_dqc_isolatedDry.R_ Spatial data quality control of precipitation observations based on triangulation
    * _RR_dqc_isolatedWet.R_ Spatial data quality control of precipitation observations based on triangulation
    * _nc4out.R_ write netCDF output file
    * _Bspat_PseudoBackground.R_