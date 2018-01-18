## Used datasets

The following datasets were used during the development of the tool.

* OSM_2016_Rotterdam_POIs
  * extracted: Locations of schools, hospitals, nursing homes
  * filetype: shapefile
  * source: brightspace/GEO1005 course 

* CBS_2015_Rotterdam_buurt 
  * extracted: Information about Neighborhoods, neighborhood outlines: 
  * filetype: shapefile
  * source: brightspace/GEO1005 course, CBS

* Pollution levels dataset: result_rotterdam_g599_mt2017_j2016_rpgw.csv
   * extracted: Data points with yearly average for PM10, PM2,5 and NO2 in μg/m3
   * filetype: .csv
   * source: www.nsl-monitoring.nl

* ligging_industrie_co2
   * extracted: Industry locations 
   * filetype: shapefile
   * source: Dr. Jorge Lopes Gil

* TOP10NL_2015_Rotterdam_37W and TOP10NL_2015_Rotterdam_37O
   * extracted: Primary Roads
   * filetype: converted from .gml to .shp
   * source: brightspace/GEO1005 course, Top10NL

Neighborhood population dataset: Population neighborhoods Rotterdam.xlsx
filetype: .xlsx
source: "https://rotterdam.buurtmonitor.nl/jive":https://rotterdam.buurtmonitor.nl/jive

Zoning plan (Bestemmingsplan): Was considered during development but not possible to download files without paying
http://www.gis.rotterdam.nl/gisweb2/default.aspx
http://www.ruimtelijkeplannen.nl/web-roo/roo/bestemmingsplannen_p?tabFilter=VISIE
https://www.planviewer.nl/bestemmingsplannen/Rotterdam

Info on industry + companies location + pollution: couldn't find

other stats, might be useful later on: 
https://rotterdam.buurtmonitor.nl/
rotterdamopendata.nl
www.luchtmeetnet.nl
http://www.clo.nl/onderwerpen/luchtkwaliteit

## UML Model
![](https://i.imgur.com/OaLZ2Qx.png?1)
**Figure:** UML Diagram Air Quality Rotterdam