### Calculation of climate impact indices in a nutshell

The list of available climate impact indices is obtained with `indexShow()` and `indexGrid` is used to calculate the desired climate index.

```r
indexShow()
```
![](https://github.com/SantanderMetGroup/climate4R.indices/blob/devel/man/example/indexShow.png)

#### Example 
In the following example, we retrieve observational data for the recently developed Iberia01 dataset and modelled data from one exemplary EURO-CORDEX Regional Climate Model (RCM) in order to calculate the **number of summer days** and compare both datasets. All data are remotely retrieved from the University of Cantabria User Data Getaway - Thredds Access Portal [UDG-TAP](http://meteo.unican.es/udg-tap/home). Note that other libraries from the [climate4R bundle](http://www.meteo.unican.es/climate4r) are used for reading and postprocessing purposes (`loadeR`, `transformeR`, `convertR`, `visualizeR`). 

This intercomparison exercise has been developed in the framework of the [INDECIS project](http://www.indecis.eu/).


```r
library(loadeR)
library(transformeR)
library(visualizeR)
library(convertR)
library(climate4R.indices)

# UDG-TAP log in
loginUDG(username = your_user, password = your_password)
```

First, read observational data and plot the mean of daily maximum temperature :

```r
iberiaNcml <- "http://meteo.unican.es/tds5/dodsC/Iberia01/Iberia01_v1.0_010reg_aa_3d.ncml" 
ib.data <- loadGridData(dataset = iberiaNcml, var = "tasmax", years = seq(1989,2008)) 
spatialPlot(climatology(ib.data), backdrop.theme = "coastline", rev.colors = TRUE)
```
![](https://github.com/SantanderMetGroup/climate4R.indices/blob/devel/man/example/spatialPlot_tasmax_obs.png)


Second, RCM data for RACMO22E (ERA-Interim-driven run) are loaded:
```r
rcmNcml <-  "http://www.meteo.unican.es/tds5/dodsC/cordex/EUR-11/KNMI/ECMWF-ERAINT_evaluation_r1i1p1_RACMO22E_v1_day.ncml"
rcm.data <- loadGridData(dataset = rcmNcml, var = "tasmax", lonLim = c(-9.5, 4.3), latLim = c(36.0, 43.8), years = seq(1989,2008))
spatialPlot(climatology(rcm.data), rev.colors = TRUE)
```

![](https://github.com/SantanderMetGroup/climate4R.indices/blob/devel/man/example/spatialPlot_tasmax_rcm.png)


For consistency with the observations, unit transformation and interpolation into the observed grid are performed:

```r
rcm.data <- udConvertGrid(rcm.data, new.units = "celsius")
rcm.interp <- interpGrid(rcm.data, new.coordinates = getGrid(ib.data))
```

The calculation of threshold-based indices requires some sort of bias correction of model systematic biases. In this case, we simply correct for the monthly mean biases towards the observations:

```r
rcm.bc <- scaleGrid(rcm.interp, ref=ib.data, time.frame = "monthly", type="center")
```

Calculate the **number of summer days (su)** (number of days with tasmax > 25ºC). By default, the annual value of the index is calculated (see argument `time.resolution`):
```r
ib.su <- indexGrid(index.code="TXth", tx=ib.data, th=25)
rcm.su <- indexGrid(index.code="TXth", tx=rcm.bc, th=25)
``` 

Consider only land gridboxes (mask sea gridboxes derived from observations):
```r
mask <- suppressMessages(climatology(ib.data))
mask$Data[!is.na(mask$Data)] <- 1
time <- getRefDates(ib.su)
nt <- length(time)
ls1 <-lapply(1:nt, function(i){
  timei <-subsetDimension(ib.su, dimension = "time", indices=i)  
  gridArithmetics(timei, mask, operator = "*")
})
ib.su.land <- bindGrid(ls1, dimension = "time")
ls2 <-lapply(1:nt, function(i){
  timei <-subsetDimension(rcm.su, dimension = "time", indices=i)  
  gridArithmetics(timei, mask, operator = "*")
})
rcm.su.land <- bindGrid(ls2, dimension = "time")
```

Plot multi-year mean values of **summer days**:
```r
spatialPlot(climatology(makeMultiGrid(ib.su.land,rcm.su.land, spatial.tolerance = 0.1)), 
            backdrop.theme = "coastline", color.theme= "YlOrRd", at= seq(0,150,5), 
            set.min=0, set.max = 150, names.attr=c("OBS", "RCM"), as.table=TRUE)
```
![](https://github.com/SantanderMetGroup/climate4R.indices/blob/devel/man/example/spatialPlot_clim_su.png)

Calculate and plot mean biases: 
```r
bias <- gridArithmetics(climatology(rcm.su.land), climatology(ib.su.land), operator="-")
spatialPlot(bias, backdrop.theme="coastline", set.min=-15, set.max=15, at=seq(-15,15), rev.colors = TRUE)
```

![](https://github.com/SantanderMetGroup/climate4R.indices/blob/devel/man/example/spatialPlot_bias.png)