## 1.6.5 R 

> plot & summary
<img width="1792" alt="Screen Shot 2565-09-21 at 9 28 05" src="https://user-images.githubusercontent.com/112912532/191388081-3e19ea92-4d63-4024-aeef-b4aff0acd389.png">

<img width="1792" alt="Screen Shot 2565-09-21 at 9 31 21" src="https://user-images.githubusercontent.com/112912532/191388269-c59f45ba-0a5b-4313-9d18-45991e41a0af.png">

> mycsv
<img width="1792" alt="Screen Shot 2565-09-21 at 9 39 17" src="https://user-images.githubusercontent.com/112912532/191389053-647d34e8-97be-458e-a6c5-5c5eb11bb869.png">

> join data
<img width="1792" alt="Screen Shot 2565-09-21 at 9 41 01" src="https://user-images.githubusercontent.com/112912532/191389207-779848ed-9836-45fb-95ed-1acf60f8fa0f.png">

<img width="1792" alt="Screen Shot 2565-09-21 at 10 21 07" src="https://user-images.githubusercontent.com/112912532/191393179-6694eea0-4fef-446f-aa13-e37a6d4dec2c.png">

> exported data
<img width="1792" alt="Screen Shot 2565-09-21 at 10 26 02" src="https://user-images.githubusercontent.com/112912532/191393788-85dbd22a-5806-43af-bfe3-4e617641d297.png">

<img width="377" alt="Screen Shot 2565-09-21 at 10 25 00" src="https://user-images.githubusercontent.com/112912532/191393822-166186e1-7917-4d88-957d-09c0eb74a956.png">

<img width="1792" alt="Screen Shot 2565-09-21 at 10 29 25" src="https://user-images.githubusercontent.com/112912532/191394046-7edc3ed1-8e12-482c-8a72-294dfde634f6.png">


<img width="1792" alt="Screen Shot 2565-09-21 at 10 30 26" src="https://user-images.githubusercontent.com/112912532/191394148-fe758cb9-3d5f-4aa1-a360-bf2328f35ec2.png">


***

> script


install.packages("rgdal")
library(rgdal)

install.packages(c("sf", "tmap", "tmaptools", "RSQLite", "tidyverse"), 
                 repos = "https://www.stats.bris.ac.uk/R/")

###############################################################################

library(sf)

shape <- st_read("/Users/jaun/Desktop/wk1/ESRI/London_Borough_Excluding_MHW.shp")

summary(shape)

plot(shape)

library(sf)
shape %>% 
  st_geometry() %>%
  plot()

library(tidyverse)

mycsv <- read_csv("/Users/jaun/Desktop/fly-tipping-borough.csv", skip = 1)

mycsv

shape <- shape%>%
  merge(.,
        mycsv,
        by.x="GSS_CODE", 
        by.y="Row Labels")

shape%>%
  head(., n=10)

library(tmap)
tmap_mode("plot")

shape %>%
  qtm(.,fill = "2012-13")

shape %>%
  st_write(.,"/Users/jaun/Desktop/wk03.gpkg",
           delete_layer=TRUE)

library(readr)
library(RSQLite)

con <- dbConnect(RSQLite::SQLite(),dbname="/Users/jaun/Desktop/wk03.gpkg")

con %>%
  dbListTables()

con %>%
  dbWriteTable(.,
               "wk03_csv",
               mycsv,
               overwrite=TRUE)

con %>% 
  dbDisconnect()





