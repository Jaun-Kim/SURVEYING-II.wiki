.csv stands for comma-separated values (CSV) — it uses a comma to separate each value

GIS defaults to the Coordinate Reference System (CRS) WGS 84, or known by its European Petroleum Survey Group (EPSG) code 4326

> sf

simple features, standard way to encode spatial vector data
Load the sf package so we can read our shapefile in.

by default in R, the file path should be defined with / , but on a windows file system it is defined with \ . Using \\ instead allows R to read the path correctly – alternatively, just use /

> `install.packages("sf")`

> `library(sf)`

> `shape <- st_read(/Users/jaun/Midterm/wk1/ESRI/OA_2011_London_gen_MHW.shp)`


Ellipsoid (or spheroid) = size of shape of the Earth (3d)

Datum = contains the point relationship (where the origin (0,0) of the map is) between a Cartesian coordinates (flat surface) and Earth’s surface. They can be local or geocentric. They set the origin, the scale and orientation of the Coordiante Reference System (CRS).

Local datum = changes the Ellispoid to align with a certain location on the surface (e.g. BNG that uses the OSGB36 datum). A local datum is anything that isn’t the centre of the Earth.

Geocentric datum = the centre is equal to the Earth’s centre of gravity (e.g. WGS84).

Coordinate reference system (CRS) = Formula that defines how the 2D map (e.g. on your screen or a paper map) relates to the 3D Earth. Also sometimes called a spatial Reference System (SRS). It also stores the datum information.

