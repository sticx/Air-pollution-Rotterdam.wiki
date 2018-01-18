## Used datasets
The Air Quality Rotterdam plugin utilizes multiple datasets, most these datasets were very large and we had to extract the parts that were needed to our plugin. Most of the files had to be manipulated further before they were useful. This is especially true for the no2_concentration, pm10_concentration and pm25_concentration layers. 

To create these layers a dataset containing measurement points throughout the city of Rotterdam was used. This data includes the yearly average concentration levels of no2, pm10 and pm2.5. We used triangulation to convert these points to elevation models for each of the previous pollution sources.

In the overview below the datasets and the parts that we extracted during the development of the plugin can be found.
* OSM_2016_Rotterdam_POIs
  * extracted: Information about schools, hospitals, nursing homes (names, location)
  * layers: Schools, Hospitals, Nursing_homes
  * filetype: shapefile
  * source: brightspace/GEO1005 course 

* CBS_2015_Rotterdam_buurt 
  * extracted: Information about Neighborhoods (names, population statistics), neighborhood outlines: 
  * layers: Rotterdam_neighbourhoods_cleaned
  * filetype: shapefile
  * source: brightspace/GEO1005 course, CBS

* Pollution levels dataset: result_rotterdam_g599_mt2017_j2016_rpgw.csv
   * extracted: Data points with yearly average for PM10, PM2.5 and NO2 in μg/m3
   * layers: no2_concentration, pm10_concentration, pm25_concentration
   * filetype: .csv
   * source: www.nsl-monitoring.nl

* ligging_industrie_co2
   * extracted: Industry locations, names
   * layer: Industry
   * filetype: shapefile
   * source: Dr. Jorge Lopes Gil

* TOP10NL_2015_Rotterdam_37W and TOP10NL_2015_Rotterdam_37O
   * extracted: Primary Roads
   * filetype: converted from .gml to .shp
   * source: brightspace/GEO1005 course, Top10NL

* Google maps street & satellite view
   * extracted: background maps
   * layers: Google Satellite, Google Streets, GmapBackground, SatelliteBackground
   * filetype: .tiff & online with OpenLayers
   * source: OpenLayers Plugin

## UML Model
The UML diagram of the Air Quality Rotterdam plugin is shown below, and gives a general impression of our data model. 
![](https://i.imgur.com/OaLZ2Qx.png?1)
**Figure:** UML Diagram Air Quality Rotterdam