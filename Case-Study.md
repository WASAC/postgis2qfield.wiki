# Collecting and updating rural water supply network by QGIS/QField for O&M work of water systems in Rwanda
By Rural Water and Sanitation Services Department(RWSS), Water and Sanitation Corporation ([WASAC](https://wasac.rw)), Rwanda

## Goal
To conduct data collection of all rural water supply network in Rwanda, and keep updating the data continuously in order to improve operation & maintenance of waterworks.

## Project preparation
Before starting our data collection, we conducted the following things.
- Develop our own PostGIS database (see our ER diagram [here](https://github.com/WASAC/database_documents))
- Develop QGIS project template with Geopackage. The Geopackage table design should be equal to PostGIS. So we can just copy and paste to PostGIS.

## Data collection
Once we prepared Geopackage and QGIS project template, we conducted training of QGIS/QField in July 2018 and launched our data collection work in 27 districts in the whole country of Rwanda. 27 engineers sent their Geopackage to central office in Kigali, the MIS specialist validated and entered their data from Geopackage to PostGIS database. 

## Data distribution and updating
The most significant thing after data collection is `updating`. We have seen many organization in Africa, they normally failed to keep updating. Several years later, their data will normally become too old, and most of them need to put efforts on data collection again. However, WASAC is continuously updating all of the data until now. We think QField works very well for this purpose.

In order to distribute and updating the data, we developed a python script [postgis2qfield](https://github.com/WASAC/postgis2qfield). This `postgis2qfield` tool can extract the data from PostGIS and create Geopackages for each districts in Rwanda. We upload these 27 geopackage together with QGIS project template to Google Drive storage. After that, those engineers in districts download their geopakage to Android device to continue adding and updating the data. Once they completed updating, send geopackage to central office again, MIS specialist update PostGIS database and regenerate geopackages for QField. 

Why didn't we use `QFieldSync` plugin for this purpose? Although QField has a nice QFieldSync plugin for linking between PostGIS and Geopackage, we didn't select QFieldSync. Because QFieldSync plugin only can create a Geopackage only, so size of data will become so large, it makes QField's performance slow. After separating PostGIS data into 27 geopackages by `postgis2qfield`, the performance of QField is better now.

## Data sharing via vectortiles

## About WASAC
WASAC has 2 main departments for urban water supply and rural water supply. We are using QField for rural water management. The role of RWSS department is to support local government to operate and maintain their owned water supply systems in rural area. The district normally make contract with private operators to operate their system.

![image](https://user-images.githubusercontent.com/2639701/91624847-8fedec00-e9dd-11ea-8c6c-f23ebbe7995f.png)
