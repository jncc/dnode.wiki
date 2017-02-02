#MEO-AP notes#
The primary data for MEO-AP is distribution of Chlorophyll-a (the primary green pigment in marine and terrestrial photosynthetic plants).

##Source of data##
The data source is [https://www.oceancolour.org/](https://www.oceancolour.org/) and the preferred product is the OCCCI v3.0 - this is an integration of several sensors and so is not reliant on a single satellite remaining in service.  This data is produced by PML.

Data available by FTP from [ftp://ftp.rsg.pml.ac.uk/occci-v3.0/geographic/](ftp://ftp.rsg.pml.ac.uk/occci-v3.0/geographic/)  


##Workflow##
A luigi workflow to do the following:

* Determine new data to be downloaded from FTP site
* Create a list of files for processing

A luigi workflow to do the following for each file:

* Download NetCDF file from ftp site
* Convert NetCDF to GeoTIFF in Python or GDAL (?)
* Crop GeoTIFF to UK bounding box
* Upload to S3
* Add metadata to database
