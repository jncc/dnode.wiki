
Example 1. Acquiring Sentinel satellite data from European Space Agency web hub
-------------------------------------------------------------------------------

###EsaListTask
 
the EsaListTask(2016-09-10) (ie parameterized with today's date, initiated today) depends on (or "requires") two files to run. (1) s3://our-sentinel2-bucket/esa-download-list/2016-09-09/_DONE (this folder contains the list.json from yesterday) and (2) s3://our-sentinel2-bucket/esa-downloaded-files/2016-09-09/_DONE (this folder contains the successfully downloaded files from yesterday). it writes out a new folder for today esa-download-list/2016-10-10 and when the list.json is got, it writes the _DONE file. 

###EsaDownloadTask

the EsaDownloadTask(2016-09-10) depends on the EsaListTask, and writes out a folder esa-downloaded-files/2016-10-10 containing the downloaded files and a properties.json file for each successfully downloaded file.Sent on:Thueach folder is "owned" by one writer, so so chance of race condition / corruption. once written, data is read-only

###EsaCatalogueTask

Writes the properties and other metadata to the catalogue (generates new catalogue records).
Calls the catalogue API with the relevant info. 


Example 2. Creating analysis-ready Sentinel data
------------------------------------------------





