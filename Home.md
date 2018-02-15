Bayesian Spatial interpolation
-----------------------------

The NGCD type 2 datasets are created using Bayesian spatial interpolation methods

![Fig01](https://github.com/metno/NGCD/blob/master/figs/NGCD_Bspat_scheme.png)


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
Tveito,O.E., Bjørdal,I., Skjelvåg,A.O., Aune,B. (2005) A GIS.based agro-ecoglogical decision system based on gridded climatology, Metoeorl.Appl., 12, 57-68, doi:10.1017/S1350482705001490

Tveito, O.E., E.J.Førland, R.Heino, I.Hanssen-Bauer, H.Alexandersson, B.Dahlström, A.Drebs, C.Kern-Hansen, T.Jónsson, E.Vaarby-Laursen and Y.Westman. (2000), Nordic Temperature Maps, DNMI Klima 9/00 KLIMA, Norwegian Meteorological Institute (<a href="https://www.met.no/publikasjoner/met-report/met-report-2000/_/attachment/download/fd5c813f-c990-4701-b32d-1cd5739366b4:3c546bbb335949d58fdeb1e043bb335a9ee3a6fa/MET-report-09-2000.pdf"> Test </a>)

