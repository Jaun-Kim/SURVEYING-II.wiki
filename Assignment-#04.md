## **3.5.1 Changing projections**

> 3.5.1.1 Vector

* need to source and load a vector of Australia. Go to: _https://gadm.org/download_country_v3.html_ and download the GeoPackage
* see what is inside it with `st_layers()`

<img width="1792" alt="Screen Shot 2565-10-01 at 12 43 51" src="https://user-images.githubusercontent.com/112912532/193386352-f74b2fe7-c44e-47bc-91da-1f8c718ac4ed.png">

* read in the GeoPackage layer for the whole of Australia (layer ending in 0)

<img width="1792" alt="Screen Shot 2565-10-01 at 12 49 44" src="https://user-images.githubusercontent.com/112912532/193386446-add9a132-32c9-491f-a559-59f34af30ec2.png">

> 3.5.1.2 Proj 4 

* A proj4 string is meant to be a compact way of identifying a coordinate reference system. 

<img width="1792" alt="Screen Shot 2565-10-01 at 12 54 38" src="https://user-images.githubusercontent.com/112912532/193386587-85da8515-325d-4806-83ed-6abf3fe5b150.png">

> 3.5.1.3 EPSG

* The EPSG code for the WGS84 World Geodetic System (usually the default CRS for most spatial data) is 4326 — _http://epsg.io/4326_
* we could have just set it using `st_set_crs()`
* **Normally if a layer has a missing CRS, it’s WGS84. But check for any metadata that might list it.**
<img width="1792" alt="Screen Shot 2565-10-01 at 12 58 31" src="https://user-images.githubusercontent.com/112912532/193386667-67b9e887-2728-48cd-a123-4a0abd88b7c7.png">

> 3.5.1.4 Reprojecting your spatial data

* Reprojecting your data is something that you might have to (or want to) do, on occasion. This can be done far more easily in a projected coordinate system (where the units are measured in metres) than it can a geographic coordinate system such as WGS84 (where the units are degrees).
* **However for generating maps in packages like leaflet, your maps will need to be in WGS84, rather than a projected (flat) reference system .**
* So once your data has a coordinates system to work with, we can re-project or transform to anything we like. For SF objects, like our outline of Australia it’s carried out using st_transform. 
* In the SF object, you can compare the values in the geometry column with those in the original file to look at how they have changed

<img width="1792" alt="Screen Shot 2565-10-01 at 13 01 19" src="https://user-images.githubusercontent.com/112912532/193386752-53091a66-54dd-4b03-ad30-ac71460983ce.png">

<img width="1792" alt="Screen Shot 2565-10-01 at 13 02 58" src="https://user-images.githubusercontent.com/112912532/193386805-6e31f52a-2a75-4d74-ae97-254cc5d4508b.png">

> 3.5.2 WorldClim data

* We are going to use WorldClim data — this is a dataset of free global climate layers (rasters) with a spatial resolution of between 1 
k
m
2
  and 240 
k
m
2
 .
* Download the data from: _https://www.worldclim.org/data/worldclim21.html_
* Unzip and move the data to your project folder. Now load the data. We could do this individually
* Then have a quick look at the data, we can see it’s again in the geographic projection of WGS84.
<img width="1792" alt="Screen Shot 2565-10-01 at 13 06 36" src="https://user-images.githubusercontent.com/112912532/193388426-6831a08a-bd0c-46cc-aeaf-1e6730b1feaa.png">

> 3.5.3 Data Loading

* A better and more efficient way is to firstly list all the files stored within our directory with `dir_info()` from the fs pacakge, then use dplyr in conjunction with `str_detect() `from stringr to search for filenames containing tif. Finally just select the paths.
* firstly explore what `dir_info()` does
<img width="1792" alt="Screen Shot 2565-10-01 at 21 37 52" src="https://user-images.githubusercontent.com/112912532/193410073-2a9d1ef8-430a-4753-8d8a-8c2d85998023.png">

* the function `select()` exists both within the dplyr and raster package so to make sure you use the right one dplyr::select forces select from dplyr.
* using `pull()` from dplyr which is the same as the $ often used to extract columns as in the next stage the input must be filenames as characters
<img width="1792" alt="Screen Shot 2565-10-01 at 21 45 59" src="https://user-images.githubusercontent.com/112912532/193410299-68dee1d6-2dbd-44be-8bcd-289f47053331.png">

*  load all of the data straight into a raster stack. A raster stack is a collection of raster layers with the same spatial extent and resolution.
<img width="1792" alt="Screen Shot 2565-10-01 at 21 47 34" src="https://user-images.githubusercontent.com/112912532/193410346-00cc8781-84f9-4385-b283-54105187012b.png">

* To access single layers within the stack:
<img width="1792" alt="Screen Shot 2565-10-01 at 21 48 25" src="https://user-images.githubusercontent.com/112912532/193410367-67961493-6389-4ac4-bedf-c244186bbc6a.png">

* rename our layers within the stack:
<img width="1792" alt="Screen Shot 2565-10-01 at 21 50 07" src="https://user-images.githubusercontent.com/112912532/193410411-1e67c021-14a9-4ed5-b6c3-7f196e9571d8.png">

> 3.5.4 Raster location

* Using a raster stack we can extract data with a single command
* Add the city names to the rows of AUcitytemp
<img width="1792" alt="Screen Shot 2565-10-01 at 21 53 08" src="https://user-images.githubusercontent.com/112912532/193410504-375ae453-8324-41e7-89e2-36711333acf5.png">

## **3.6 Part 2 descriptive statistics**

> 3.6.1 Data preparation

* take Perth as an example. We can subset our data either using the row name:
<img width="1792" alt="Screen Shot 2565-10-01 at 21 56 00" src="https://user-images.githubusercontent.com/112912532/193410596-506f2c63-7eb7-4d6a-acba-92a7b89c5456.png">

> 3.6.2 Histogram

* The x axis is the temperature and the y is the frequency of occurrence.
<img width="1792" alt="Screen Shot 2565-10-01 at 21 57 00" src="https://user-images.githubusercontent.com/112912532/193410626-3b3bc47c-7f02-4144-9b28-d3df98d4fcf0.png">

* improve the aesthetics a bit.
<img width="1792" alt="Screen Shot 2565-10-01 at 21 58 39" src="https://user-images.githubusercontent.com/112912532/193410689-c8f7f107-15a6-4108-a448-dd1858d6f744.png">

<img width="1792" alt="Screen Shot 2565-10-01 at 22 00 38" src="https://user-images.githubusercontent.com/112912532/193410756-a8b42ed5-e336-4c13-b073-e176885d25c6.png">

> 3.6.3 Using more data

* Check the layer by plotting the geometry
<img width="1792" alt="Screen Shot 2565-10-04 at 15 50 23" src="https://user-images.githubusercontent.com/112912532/193753082-e9e72ac1-7c18-4a8f-b8cf-3e373f940c66.png">
<img width="1792" alt="Screen Shot 2565-10-04 at 15 02 02" src="https://user-images.githubusercontent.com/112912532/193759118-c76aec10-812f-4192-84ac-289155a17890.png">



* set our map extent (where we want to clip the data to) to the outline of Australia then crop our WorldClim dataset to it.
<img width="1792" alt="Screen Shot 2565-10-04 at 15 52 36" src="https://user-images.githubusercontent.com/112912532/193753601-9949def5-f4b9-4d2d-969c-fbe22879ff46.png">

* re-compute our histogram for Australia in March. We could just use hist like we have done before. We can either subset using the location
<img width="1792" alt="Screen Shot 2565-10-04 at 15 54 08" src="https://user-images.githubusercontent.com/112912532/193753958-57939347-a142-47fb-b90c-e06d5667f4bc.png">


***



## Extra...

> 3.6.4 Histogram with ggplo

* raster into a data.frame to be compatible with ggplot2, using a dataframe or tibble
<img width="1792" alt="Screen Shot 2565-10-04 at 15 58 24" src="https://user-images.githubusercontent.com/112912532/193754936-1f98914a-f2b3-466e-a22a-47bdb52123a9.png">

*  need to put our variable (months) into a one column using pivot_longer(). Here, we are saying select columns 1-12 (all the months) and place them in a new column called Month and their values in another called Temp
* subset the data, selecting two months using `filter()` from dplyr
* elect the colour and fill based on the variable (which is our month). The intercept is the mean we just calculated, with the lines also based on the coloumn variable
<img width="1792" alt="Screen Shot 2565-10-04 at 16 09 52" src="https://user-images.githubusercontent.com/112912532/193756840-b4b86161-ccf8-4f54-a6c3-1546bda3ba2c.png">

<img width="1792" alt="Screen Shot 2565-10-05 at 17 29 28" src="https://user-images.githubusercontent.com/112912532/194086900-889323da-f300-400a-97c2-5866fe37ed02.png">

<img width="1792" alt="Screen Shot 2565-10-05 at 23 15 47" src="https://user-images.githubusercontent.com/112912532/194086967-9134c9eb-2d28-43cb-b97e-8d1a95f9d86a.png">

***


`library(rgdal)
library(tmap)
library(tmaptools)
library(RSQLite)
library(spatial)
library(sp)
library(raster)
library(dplyr)
library(tidyr)
library(rmapshaper)
library(ggplot2)
library(here)
library(later)
library(plotly)`