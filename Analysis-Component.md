## 1. Input parameters
AirQ uses the following layers to be able to analyze the situation, more background information about these layers is found in the Data chapter:

- Rotterdam_neighbourhoods_cleaned: a neighborhood shape file including date, retrieved from CBS, clipped to show only Rotterdam area.
- no2_concentration (level of yearly no2 concentration in μg/m3)
- pm10_concentration (level of yearly pm10 concentration in μg/m3)
- pm25_concentration (level of yearly pm2.5 concentration in μg/m3)
- Schools (location of schools)
- Hospitals (location of hospitals)
- Nursing_homes (location of nursing homes)
- Industry (possible source of air pollution)
- Roads (possible source of air pollution)
- Various background options, (Background layers give a sense of spatial awareness, the user knows where is on the map.)
such as:
   * Google Maps: a base layer image of Google Street Maps, provided by Open Layers Plugin
   * Google Satellite: a base layer image of Google Satellite Maps, provided by Open Layers Plugin
   * Google Maps: Offline version
   * Google Satellite: Offline version

## 2. Data analysis 
This plugin provides an easy way to point out the areas with higher air pollution than other parts of the city of Rotterdam. It does this with the help of several databases, which contain three kinds of air pollution. These levels are then compared to the set maximum value of air particles that the user is able to set. After this initial setup the user is able to determine,  with the help of the sdss, which areas have air quality problems, what their possible cause could be and if this needs to be resolved.

## 3. Output parameters
The user can report about their findings with the report tool. He automatically gets extensive information about the neighborhood he wants to report about. And the user can add write down their findings in a note, which gets added to the report. 
