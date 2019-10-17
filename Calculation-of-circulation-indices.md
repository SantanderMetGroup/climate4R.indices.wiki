### Calculation of circulation indices in a nutshell

***
This intercomparison exercise has been developed in the framework of the [INDECIS project](http://www.indecis.eu/), and partially reproduces the analyses undertaken for Deliverable 5.2.
***

The list of available circulation indices is obtained with `circIndexShow()` and `circIndexGrid` is used to calculate the desired circulation index.

```r
circIndexShow()
```
![](https://github.com/SantanderMetGroup/climate4R.indices/blob/devel/man/example/circIndexShow.png)

#### Example 1
In the following example, we use geopotential height at 500hPa from the NCEP1 Reanalysis in order to obtain the CPC teleconnection indices. All data are remotely retrieved from the University of Cantabria User Data Gateway, after login through the THREDDS Access Portal [UDG-TAP](http://meteo.unican.es/udg-tap/home). Note that other libraries from the [climate4R bundle](http://www.meteo.unican.es/climate4r) are used for reading and postprocessing purposes (`loadeR`, `transformeR`, `convertR`, `visualizeR`). 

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
var <- "hgt@500" 
lonLim <- c(-180,180)
latLim <- c(20,90)
NCEP_hgt500 <- loadGridData(dataset = dataset, var = var,lonLim = lonLim, latLim =latLim, years = seq(1950,2010), time="DD", aggr.d="mean", aggr.m="mean") 
```

We calculate NAO, EA and PNA for January (season=1):
```r
cpc.indices <- circIndexGrid(zg=NCEP_hgt500, index.code = c("NAO", "EA","PNA"), season=1)
```
The result is a list of teleconnection indices (NAO, EA and PNA in this example), including results for ensemble members (list of same length as number of members or 1 for reanalysis data) and for each month (argument `season`). For each teleconnection index (and member and season) there is a `pattern` (spatial distribution) and `index` (temporal evolution). Some additional arguments provide spatial or temporal correlation with the CPC original indices (see argument `match`).

Plot the spatial distribution of the three calculated indices:
```r
nao <- pattern2grid(pattern, index.code="NAO", coords=NCEP_hgt500$xyCoords, dates=NCEP_hgt500$Dates)
ea <- pattern2grid(pattern, index.code="EA", coords=NCEP_hgt500$xyCoords, dates=NCEP_hgt500$Dates)
pna <- pattern2grid(pattern, index.code="PNA", coords=NCEP_hgt500$xyCoords, dates=NCEP_hgt500$Dates)

spatialPlot(makeMultiGrid(nao, ea, pna), backdrop.theme = "coastline", rev.colors = TRUE, as.table=TRUE)
```

<img src="https://github.com/SantanderMetGroup/climate4R.indices/blob/devel/man/example/spatialPlot_3tele.png" height="400" />

Plot the January NAO temporal evolution:

```r
years <- unique(getYearsAsINDEX(NCEP_hgt500))
plot(years, cpc.indices$NAO[[1]]$Month_1$index, ty = 'l', ylab = "NAO Index", xlab = "year", ylim=c(-2.5,2))
pos <- which(cpc.indices$NAO[[1]]$Month_1$index > 0) ## Index of positive years
neg <- setdiff(1:length(cpc.indices$NAO[[1]]$Month_1$index), pos) ## Index of negative years
points(years[pos], cpc.indices$NAO[[1]]$Month_1$index[pos], pch = 19, col = "red")
points(years[neg], cpc.indices$NAO[[1]]$Month_1$index[neg], pch = 19, col = "blue")
abline(h = 0, lty = 3)
legend("bottomright", legend = c("PC-based", "CPC"), col = c("black", "grey"), 
       lty = c(1,2), cex = 0.7, bty="n")
title(main = "January NAO Index ")
```

<img src="https://github.com/SantanderMetGroup/climate4R.indices/blob/devel/man/example/ts_NAO_PCs.png" height="250" />


We can compare results with the NAO index obtained from the [CPC](https://www.cpc.ncep.noaa.gov/data/teledoc/telecontents.shtml):

```r
cpc.tele <- read.tele()
ind.years <- which(cpc.tele$Month==1 & cpc.tele$Year <=2010)
nao.cpc <- cpc.tele$NAO[ind.years]
# add CPC-NAO to plot
par(new=T)
plot(years, nao.cpc, ty="l", lty=2, col="grey", ylim=c(-2.5,2), ylab=NA, xlab=NA)
```

<img src="https://github.com/SantanderMetGroup/climate4R.indices/blob/devel/man/example/ts_nao_Jan.png" height="250" />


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

***

#### Example 2: Lamb Weather Types

Weather types (WTs) form one of the basic methods of classifying atmospheric circulation patterns in synoptic
climatology, and one of the best known and most analysed WTs is the Lamb Weather Types (LWTs) developed for the British Isles by Lamb (1972)[1]. It is applied to daily sea level pressure and it is classed into one of 27 types. 

In the following example, we use daily sea level pressure from the NCEP1 Reanalysis on 2001-2010 period, which is included on this package, in order to obtain the LWTs using `circIndexGrid`. 


```r
data(NCEP_slp_2001_2010)
lamb.wt <- circIndexGrid(psl = NCEP_slp_2001_2010, index.code = "WT.LAMB")
  # Performing clustering for variable slp
  # Calculating weather types from seasons: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 
```


The result is a list with LWTs index including results for ensemble members (list of same length as number of members or 1 for reanalysis data). There is a `pattern` (spatial distribution for all the 27 WTs) and `index` (temporal allocation to one of the 27 WTs).


Plot the spatial distribution of the LWTs:


```r
lamb2plot <- pattern2grid(lamb.wt, index.code = "lamb", coords = NCEP_slp_2001_2010$xyCoords, dates = NCEP_slp_2001_2010$Dates)
  # Warning message:
  # Argument 'members' was ignored: Input grid is not a multimember grid object
spatialPlot(lamb2plot, backdrop.theme = "coastline", rev.colors = T, as.table= TRUE, main = "Lamb Weather Types")
```


<img src="https://github.com/SantanderMetGroup/climate4R.indices/blob/juan-devel/man/example/lambWT.png" height="600" />



> [1] Jones, P. D., Harpham, C., & Briffa, K. R. (2013). Lamb weather types derived from reanalysis products. International Journal of Climatology, 33(5), 1129-1139.

[<-- Home page of the Wiki](https://github.com/SantanderMetGroup/climate4R.indices/wiki)