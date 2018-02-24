NGCD includes 4 variables and each variable has been obtained using two different methods, such that for each variable the user can find a _type 1_ dataset and a _type 2_

Variables:
* **RR** (precip 06-06 UTC), corresponds to ECA&D element RR (RR3, RR5, RR6, RR7, RR8, RR9, RR10) and MET Norway RR
* **TG** (daily T 06-06 UTC), ECA&D element TG (TG3, TG5 , TG6 ,TG7 ,TG8, TG10, TG12 , TG13 , TG14, TG15), MET Norway TAMRR
* **TN** (daily Tmin 18-18 UTC), ECA&D element TN (TN2), MET Norway TAN
* **TX** (daily Tmax 18-18 UTC), ECA&D element TX (TX2), MET Norway TAX 

CASE time stamp indicates the end of the aggregation period (same as MET Norway, sometimes different from ECA)


NGCD variables
--------------

NGCD type 1 datasets
--------------------


NGCD type 2 datasets
--------------------
The NGCD type 2 datasets are created using [Bayesian spatial interpolation methods](https://github.com/metno/NGCD/wiki/Bspat)

References:

* Lussana, C., Tveito, O. E. and Uboldi, F. (2018), Three-dimensional spatial interpolation of 2 m temperature over Norway. Q.J.R. Meteorol. Soc.. doi:10.1002/qj.3208 [link](http://onlinelibrary.wiley.com/doi/10.1002/qj.3208/full)
* Lussana, C., Saloranta, T., Skaugen, T., Magnusson, J., Tveito, O. E., and Andersen, J.: seNorge2 daily precipitation, an observational gridded dataset over Norway from 1957 to the present day, Earth Syst. Sci. Data, 10, 235-249, https://doi.org/10.5194/essd-10-235-2018, 2018. [link](https://www.earth-syst-sci-data.net/10/235/2018/essd-10-235-2018.html)


Residual kriging of temperature
-------------------------------

NGCD type 1 temperatures are established by a residual kriging approach, applying five external predictors to describe the large scale trend (background) field:
* Elevation
* Mean elevation within a 20 km circle
* Lowest elevation within a 20 km circle
* Longitude
* Latitude

The trend is estimated by multiple linear regression against long term monthly average temperatures (1961-1990) from a large number of stations in the Nordic countries (Tveito et al., 2000). The resulting regression coefficients are used to establish monthly background fields. The observed daily temperatures are reduced by applying these monthly regression coefficients before interpolating the residual field using ordinary kriging with fixed monthly semivariograms. The background field is then added back to the interpolated residual field. More details are provided in Tveito et al.(2000) and Tveito et al. (2005).

Triangulation of precipitation
------------------------------
NGCD type 1 gridded precipitation is achieved by a Triangular Irregular Network (TIN) approach, also known as Delaunay triangulation. The method is based on triangulation of both observed precipitation and the elevation at the observing stations. The difference between the triangulated elevation surface and the 1x1 km elevation model is used to adjust the triangulated precipitation surface to the correct elevation level. The method is described more in detail in Tveito et al. (2005).     

References
----------
Tveito,O.E., Bjørdal,I., Skjelvåg,A.O., Aune,B. (2005) A GIS-based agro-ecoglogical decision system based on gridded climatology, Metoeorl.Appl., 12, 57-68, doi:10.1017/S1350482705001490

Tveito, O.E., E.J.Førland, R.Heino, I.Hanssen-Bauer, H.Alexandersson, B.Dahlström, A.Drebs, C.Kern-Hansen, T.Jónsson, E.Vaarby-Laursen and Y.Westman. (2000), <a href="https://www.met.no/publikasjoner/met-report/met-report-2000/_/attachment/download/fd5c813f-c990-4701-b32d-1cd5739366b4:3c546bbb335949d58fdeb1e043bb335a9ee3a6fa/MET-report-09-2000.pdf">Nordic Temperature Maps</a>, DNMI Klima 9/00 KLIMA, Norwegian Meteorological Institute

