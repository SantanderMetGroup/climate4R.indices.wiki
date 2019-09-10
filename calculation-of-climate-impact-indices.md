### Calculation of climate impact indices

The list of available climate impact indices is obtained with `indexShow()` and `indexGrid`is used to calculate the desired climate index.

```r
indexShow()
```
![](https://github.com/SantanderMetGroup/climate4R.indices/blob/ana-devel/man/indexShow.png)

In the following example, we retrieve observational data for the recently developed Iberia01 dataset and modelled data from one exemplary EURO-CORDEX Regional Climate Model (RCM) in order to calculate the number of **summer days** and compare both datasets. This intercomparison exercise has been developed in the framework of the [INDECIS project](http://www.indecis.eu/).

First, observational data are retrieved from the UDG-TAP:

```r
iberiaNcml <- "http://meteo.unican.es/tds5/dodsC/Iberia01/Iberia01_v1.0_010reg_aa_3d.ncml" 
ib.data <- loadGridData(dataset = iberiaNcml, var = "tasmax", years = seq(1989,2008)) 
```

Second, RCM data for RACMO22E (ERA-Interim-driven run) are loaded:
```r
rcmNcml <-  "http://www.meteo.unican.es/tds5/dodsC/cordex/EUR-11/KNMI/ECMWF-ERAINT_evaluation_r1i1p1_RACMO22E_v1_day.ncml"
rcm.data <- loadGridData(dataset = rcmNcml, var = "tasmax", lonLim = c(-9.5, 4.3), latLim = c(36.0, 43.8), years = seq(1989,2008), dictionary=dic.path)
```

