# 5.5 Data

## 5.5.1 OSM 

[GEOFABRIC](http://download.geofabrik.de)

## 5.5.2 London boroughs

[the London store data](https://data.london.gov.uk/)

## 5.5.3 World cities

[ArcGIS HUB](https://hub.arcgis.com/datasets/6996f03a1b364dbab4008d99380370ed_0)

## 5.5.4 AirBnB

[listings.csv](https://github.com/Jaun-Kim/SURVEYING-II/files/9892735/listings.csv)

# 5.6 QGIS

## 5.6.1 Load Data

1. Load QGIS, Open and Save a new project (Project > New)

1. Right click on `GeoPackage` and create a new database to store our data in `.gpkg`

1. Load our data layers: London boroughs and OSM data (OSM data should be the `gis_osm_pois_a_free_1 polygon layer`).

<img width="1792" alt="Screen Shot 2565-10-29 at 12 33 57" src="https://user-images.githubusercontent.com/112912532/198809453-fd7f454f-a4a9-4a79-912f-0934a6ba7b20.png">

## 5.6.2 Manipulate data

1. Reproject the OSM data. If you scroll right in the dialogue box you’ll be able to save it into your GeoPackage. You might need to refresh the browers to see the layer.

<img width="1097" alt="Screen Shot 2565-10-29 at 12 55 00" src="https://user-images.githubusercontent.com/112912532/198812799-3732f565-c930-49f8-8e61-84a34ae3552d.png">

<img width="1792" alt="Screen Shot 2565-10-29 at 12 57 55" src="https://user-images.githubusercontent.com/112912532/198812802-ee66a4a6-241a-4f92-97fd-870b58cbcd84.png">

2. For completness also drag and drop your London boroughs .shp from the Layers window (bottom left) into your GeoPacakge. Remove the old one from the Layers window. Double click on the new London boroughs layer in the GeoPackage and it will open

3. To get only the hotels out of our OSM data we can use `extract by attrbitue`…this is my tool dialogue box. You can find extract by attribute by clicking the toolbox cog, then searching for extract by attribute.

<img width="800" alt="Screen Shot 2565-10-29 at 13 06 45" src="https://user-images.githubusercontent.com/112912532/198813166-70f46da8-5bad-4432-9b5d-307f69ab1493.png">

<img width="1792" alt="Screen Shot 2565-10-29 at 13 09 17" src="https://user-images.githubusercontent.com/112912532/198813181-988709ae-fea1-4721-9356-b8049149593f.png">

4. Now extract by location using the file you just created and the London boroughs (so hotels within the London boroughs). Note that i selected that the hotels are within the Lonon boroughs

<img width="800" alt="Screen Shot 2565-10-29 at 13 13 24" src="https://user-images.githubusercontent.com/112912532/198813321-412c4603-fc64-4734-8e22-63c878b2fb8b.png">

5. Let’s now count our hotels per London borough using Join Attributes by Location (Summary). Note i selected the osm_id field to summarise using count in summaries to calcualte….

<img width="993" alt="Screen Shot 2565-10-29 at 20 51 23" src="https://user-images.githubusercontent.com/112912532/198829912-43f7ccbc-5674-4b92-849f-06c0a31b66a9.png">

6. To load the data click Data Source Manager > Delimited Text:

<img width="1431" alt="Screen Shot 2565-10-29 at 20 55 21" src="https://user-images.githubusercontent.com/112912532/198830043-56f4e6f6-8ae8-4e8d-a096-edf2ca65fe3b.png">


## 5.6.3 Map data

<img width="937" alt="Screen Shot 2565-10-31 at 10 40 29" src="https://user-images.githubusercontent.com/112912532/198914396-d590d668-67e7-4695-b28a-4ea358e04cad.png">

<img width="1792" alt="Screen Shot 2565-10-31 at 10 36 19" src="https://user-images.githubusercontent.com/112912532/198914282-f5aad8f4-936b-4ee7-9f02-b739a79f4dd4.png">

<img width="937" alt="Screen Shot 2565-10-31 at 10 45 33" src="https://user-images.githubusercontent.com/112912532/198914777-c1164dde-6f8d-4ac9-acbf-277da69d879f.png">

<img width="1792" alt="Screen Shot 2565-10-31 at 10 39 57" src="https://user-images.githubusercontent.com/112912532/198914335-be2f5b12-30e8-414f-8c21-2090a21e00df.png">

## 5.6.4 Export map

<img width="1456" alt="Screen Shot 2565-10-30 at 23 38 00" src="https://user-images.githubusercontent.com/112912532/198914492-7d6f835e-f402-4103-a1fd-87ac729f08e8.png">



