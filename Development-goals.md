
## D-Node Deli

*A web app for GIS users to visualise, select and consume a "custom set" of Sentinel-2 analysis-ready data.*

This web application is a "deli counter" for generalist GIS users, allowing them to consume Sentinal-2 data as standard GIS data. The app provides a practical way to work with a *usable subset* of data layers, accessed via WMS, obviating the need for a GIS client plugin.  By filtering on bounding box, date, cloud cover and dataset the user is given a custom URL which can be easily pasted into their GIS client tool of choice. We explicitly support Arc and QGIS desktop clients, and the service will be based on open OGC standards. 

### Schedule
- 16 December - custom GetCapabilities working as planned
  - with static test (demo) data, working in QGIS and Arc GIS
- 4 January - a work-in-progress publicly-viewable app with a map
  - automated deployment and AWS production environment
  - accessing static test data
- 20 January - Map working interactively
  - filtering working
- 3 February - working alpha :-)
  - using the real data from the node

## D-Node Pipeline

*A managed pipeline of data-processing tasks.*

