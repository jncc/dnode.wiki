#MEO-AP notes#
The primary data for MEO-AP is distribution of Chlorophyll-a (the primary green pigment in marine and terrestrial photosynthetic plants).

##Source of data##
The data source is [https://www.oceancolour.org/](https://www.oceancolour.org/) and the preferred product is the OCCCI v3.0 - this is an integration of several sensors and so is not reliant on a single satellite remaining in service.  This data is produced by PML.

Data available by FTP from [ftp://ftp.rsg.pml.ac.uk/occci-v3.0/geographic/](ftp://ftp.rsg.pml.ac.uk/occci-v3.0/geographic/)  

### Secondary source of data ###
Sea Surface Temperature [ http://mur.jpl.nasa.gov/DownloadDataText.php]( http://mur.jpl.nasa.gov/DownloadDataText.php)

## Workflow ##
A luigi workflow to do the following:

* Determine new data to be downloaded from FTP site
* Create a list of files for processing

A luigi workflow to do the following for each file:

* Download NetCDF file from ftp site
* Convert and crop NetCDF to GeoTIFF in GDAL
* * Command is gdal_translate NETCDF:input.nc:chlor_a -projwin -24 63 6 48 out.tif
* Upload to S3
* Add metadata to database

## SST ##
* Needs unstable version of gdal-bin
* gdal_translate NetCDF:input.nc:analysed_sst -a_srs EPSG:4326 -projwin -24 63 6 48 out.tif
