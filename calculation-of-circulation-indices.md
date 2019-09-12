### Calculation of circulation indices in a nutshell

***
This intercomparison exercise has been developed in the framework of the [INDECIS project](http://www.indecis.eu/), and partially reproduces the analyses undertaken for Deliverable 5.2.
***

The list of available circulation indices is obtained with `circIndexShow()` and `circIndexGrid` is used to calculate the desired circulation index.

```r
circIndexShow()
```
![](https://github.com/SantanderMetGroup/climate4R.indices/blob/devel/man/example/circIndexShow.png)

#### Example 
In the following example, we use geopotential height at 500hPa from the NCEP1 Reanalysis to obtain the CPC teleconnection indices. All data are remotely retrieved from the University of Cantabria User Data Gateway, after login through the THREDDS Access Portal [UDG-TAP](http://meteo.unican.es/udg-tap/home). Note that other libraries from the [climate4R bundle](http://www.meteo.unican.es/climate4r) are used for reading and postprocessing purposes (`loadeR`, `transformeR`, `convertR`, `visualizeR`). 

This work has been developed in the framework of the [INDECIS project](http://www.indecis.eu/).


```r
library(loadeR)
library(transformeR)
library(visualizeR)
library(climate4R.indices)

# UDG-TAP log in
loginUDG(username = "*****", password = "*****")
```

First, we retrieve monthly mean data of geopotential height at 500hPa from the NCEP Reanalysis 1.

```r
dataset <- "http://meteo.unican.es/tds5/dodsC/ncepReanalysis1/ncepReanalysis1_4xDaily.ncml"
var <- "hgt@500" # as in the inventory (ncml)
lonLim <- c(-180,180)
latLim <- c(20,90)
NCEP_hgt500 <- loadGridData(dataset = dataset, var = var,lonLim = lonLim, latLim =latLim, years = seq(1950,2010), time="DD", aggr.d="mean", aggr.m="mean") 
```

Calculation of NAO, EA and PNA for January (season=1):
```r
cpc.indices <- circIndexGrid(zg=NCEP_hgt500_1981_2010, index.code = c("NAO", "EA","PNA"), season=1)
```
The result is a list of teleconnection indices (NAO, EA and PNA), in which there is a list with `pattern` (spatial distribution) and `index` (temporal evolution) of the index.

As an example, the NAO spatial distribution:
```r
# to be updated to polar stereographic projection
data4plot <- NCEP_hgt500_1981_2010
data4plot$Data <- cpc.indices$NAO[[1]]$pattern # Example for NAO
spatialPlot(data4plot, backdrop.theme = "coastline", rev.colors = TRUE, main="January NAO (1981-2010)") 
```

<img src="https://github.com/SantanderMetGroup/climate4R.indices/blob/devel/man/example/spatialPlot_nao_latlon.png" height="300" />

And the January NAO temporal evolution:

```r
years <- unique(getYearsAsINDEX(NCEP_hgt500_1981_2010))
plot(years, cpc.indices$NAO[[1]]$index, ty = 'l', ylab = "NAO Index", xlab = "year")
pos <- which(cpc.indices$NAO[[1]]$index > 0) ## Index of positive years
neg <- setdiff(1:length(cpc.indices$NAO[[1]]$index), pos) ## Index of negative years
points(years[pos], cpc.indices$NAO[[1]]$index[pos], pch = 19, col = "red")
points(years[neg], cpc.indices$NAO[[1]]$index[neg], pch = 19, col = "blue")
abline(h = 0, lty = 3)
title(main = "January NAO Index ")
```

<img src="https://github.com/SantanderMetGroup/climate4R.indices/blob/devel/man/example/spatialPlot_nao_ts.png" height="250" />


```r
> sessionInfo()
R version 3.6.0 (2019-04-26)
Platform: x86_64-pc-linux-gnu (64-bit)
Running under: Ubuntu 18.04.2 LTS

Matrix products: default
BLAS:   /usr/lib/x86_64-linux-gnu/blas/libblas.so.3.7.1
LAPACK: /usr/lib/x86_64-linux-gnu/lapack/liblapack.so.3.7.1

locale:
 [1] LC_CTYPE=en_US.UTF-8          LC_NUMERIC=C                  LC_TIME=es_ES.UTF-8          
 [4] LC_COLLATE=en_US.UTF-8        LC_MONETARY=es_ES.UTF-8       LC_MESSAGES=en_US.UTF-8      
 [7] LC_PAPER=es_ES.UTF-8          LC_NAME=es_ES.UTF-8           LC_ADDRESS=es_ES.UTF-8       
[10] LC_TELEPHONE=es_ES.UTF-8      LC_MEASUREMENT=es_ES.UTF-8    LC_IDENTIFICATION=es_ES.UTF-8

attached base packages:
[1] stats     graphics  grDevices utils     datasets  methods   base     

other attached packages:
[1] climate4R.indices_0.0.2 convertR_0.1.2          udunits2_0.13          
[4] visualizeR_1.4.0        transformeR_1.5.2       loadeR_1.4.12          
[7] loadeR.java_1.1.1       rJava_0.9-11           

loaded via a namespace (and not attached):
 [1] Rcpp_1.0.2              compiler_3.6.0          RColorBrewer_1.1-2     
 [4] bitops_1.0-6            tools_3.6.0             boot_1.3-22            
 [7] dotCall64_1.0-0         vioplot_0.3.2           lattice_0.20-38        
[10] Matrix_1.2-17           parallel_3.6.0          spam_2.2-2             
[13] akima_0.6-2             padr_0.5.0              raster_2.9-5           
[16] mapplots_1.5.1          fields_9.8-3            maps_3.3.0             
[19] grid_3.6.0              data.table_1.12.2       dtw_1.20-1             
[22] pbapply_1.4-1           tcltk_3.6.0             sm_2.2-5.6             
[25] SpecsVerification_0.5-2 sp_1.3-1                latticeExtra_0.6-28    
[28] magrittr_1.5            scales_1.0.0            codetools_0.2-16       
[31] CircStats_0.2-6         MASS_7.3-51.1           abind_1.4-5            
[34] colorspace_1.4-1        proxy_0.4-23            munsell_0.5.0          
[37] RCurl_1.95-4.12         easyVerification_0.4.4  kohonen_3.0.8          
[40] verification_1.42       RcppEigen_0.3.3.5.0     zoo_1.8-6 
``` 

[<-- Home page of the Wiki](https://github.com/SantanderMetGroup/climate4R.indices/wiki)