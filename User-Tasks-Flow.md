## Installation guide
The released plugin file can be uploaded as a QGIS plugin instantaneously. To be able to use the plugin, follow these steps:

Unzip the zip file and copy its contents to the QGIS plugins' folder ("C:\Users[USER_NAME]\.qgis2\python\plugins").
The next step is to start QGIS and make sure the plugin is enabled in the Plugin Manager table (Plugins->Manage and install plugins..->Installed-> check "Plugin for Air Quality in Rotterdam").
After the plugin is activated, you can look for the plugin "AirQ". 

## WorkFlow
1. The user can select the type of air pollution he wants to see on the map, he can choose from the pollution levels of PM2.5, PM10 or NO2. This will show the yearly averages of the selected pollution type on the map.

2. The user can set the maximum value of the selected air pollution type, every value above the set maximum value will show up as red on the map. Notice that these values are **yearly averages** and can therefore seem deceptively low!<br>
![](https://i.imgur.com/nwfhDTU.png)

3. The user can then select any combination of the critical points he is interested in, in this case hospitals, schools or nursing homes. This will show the location of these critical points on the map. 

4. When the user has found a less than desirable situation that needs to be improved. He can zoom in to view the situation in more detail and look for possible air pollution sources. Both primary roads and heavy industry locations are enabled by default, but can be disabled if required. The user can also choose to temporarily disable the air pollution overlay in the _select air pollution type_ dropdown menu by selecting "None". Combined with the _Google Maps background_ found at the map options this can give better insights in the precise location. However it is recommended to use the OpenLayers version of the Google Maps background. 

5. Next he can select the neighbourhood in question with the _select neighbourhood_ button in the _Information and Reporting tab_ to get more information about the area. This will produce relevant information about the neighbourhood and display it in the _neighbourhood information_ text box below the button. <br>
 ![](https://i.imgur.com/e8lpbCX.png)

6. Lastly the user can add notes about his findings regarding the points he was interested in and save it to a text file, all the information of the selected neighbourhood will be stored in the file as well. 

# Graphical User Interface Design

![GUI sketch](https://github.com/sticx/Air-pollution-Rotterdam/blob/master/GUI%20sketch.jpeg)