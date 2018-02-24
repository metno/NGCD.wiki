NGCD includes 4 variables and each variable has been obtained using two different methods, such that for each variable the user can find a _type 1_ dataset and a _type 2_

Variables (see also the [CASE wiki](https://github.com/metno/CASE/wiki)):
* **RR** (precip 06-06 UTC)
* **TG** (daily T 06-06 UTC)
* **TN** (daily Tmin 18-18 UTC)
* **TX** (daily Tmax 18-18 UTC)

Time stamp indicates the end of the aggregation period.

[NGCD type 1 datasets](https://github.com/metno/NGCD/wiki/type1)
----------------------------------------------------------------
The temperature datasets are established by a residual kriging approach.

The gridded precipitation is achieved by a Triangular Irregular Network (TIN) approach, also known as Delaunay triangulation.

[References](https://github.com/metno/NGCD/wiki/references)

[NGCD type 2 datasets](https://github.com/metno/NGCD/wiki/Bspat)
----------------------------------------------------------------
The NGCD type 2 datasets are created using Bayesian spatial interpolation methods (abbreviated as _Bspat_ in the code names).

The temperature datasets are based on a two-step scale separation approach where Optimal Interpolation (OI) is used for the statistical interpolation.

The precipitation dataset is based on a multi-scale OI over a cascade of spatial scales (decreasing sequence of length scales).

[References](https://github.com/metno/NGCD/wiki/references)