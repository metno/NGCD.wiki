Command line
------------

Run the program.
```
$>./Bspat_T.R date var [options]
```
where **date** specifies the analysis date (format _year.month.day_) and **var** specifies the variable, which in this case is _TX_.

For the complete list of options, type:
```
$>./Bspat_T.R
```

Output
------
The program create five output files. Their formats are briefly described in this page.

* **NGCD_TX_grid_**_yyyymmdd_**.nc** The netCDF file contains three variables:
  * _tg_ daily maximum air temperature for the day _yyyy/mm/dd_ (i.e., from 0600 UTC of the previous day to 0600 UTC of _yyyy/mm/dd_)
  * _lat_ latitude (decimal degrees N)
  * _lon_ longitude (decimal degrees W)
* **NGCD_TX_station_**_yyyymmdd_**.txt** Text file (separator ";") with the results at station locations. The columns are:
  * _yyyy_ Year
  * _mm_ Month
  * _dd_ Day
  * _stid_ [CASE](https://github.com/metno/CASE) Station Identifier
  * _x_ Easting Coordinate in the LAEA coordinate reference system (km)
  * _y_ Northing Coordinate in the LAEA coordinate reference system (km)
  * _z_ Elevation a.m.s.l. (m)
  * _yo_ Observed value (Celsius degree)
  * _yb_ Pseuso-background value (Celsius degree)
  * _ya_ Analysis (i.e., predicted) value (Celsius degree)
  * _yav_ Leave-one-out cross-validation analysis value (Celsius degree)
  * _yidi_ Integral Data Influence (IDI) (-)
  * _yidiv_ Leave-one-out cross-validation IDI (-)
  * _dqc_ Data quality control flag
* **NGCD_TX_veran_**_yyyymmdd_**.txt** Text file with the results: _analyses versus observations_, at station locations for the day _yyyymmdd_ in the format required by the [Weather forecast verification software](https://github.com/WFRT/verif). 
* **NGCD_TX_verbg_**_yyyymmdd_**.txt** Text file with the results: _pseudo-background versus observations_, at station locations for the day _yyyymmdd_ in the format required by the [Weather forecast verification software](https://github.com/WFRT/verif)
* **NGCD_TX_vercv_**_yyyymmdd_**.txt** Text file with the results: _leave-one-out cross-validation analyses versus observations_, at station locations for the day _yyyymmdd_ in the format required by the [Weather forecast verification software](https://github.com/WFRT/verif)