Acquiring Sentinel satellite data from European Space Agency web hub
-------------------------------------------------------------------------------

![Work flow chart](https://github.com/jncc/dnode/blob/master/docs/Sentinel%20Download%20Task.jpg)

[Download (GraphML)](https://github.com/jncc/dnode/blob/master/docs/Sentinel%20Download%20Task.graphml)

This runs in a parameterised docker instance.

### Workflow

CreateAvailableProductsList Task
On success -->
DownloadAvailableProducts Task


### SentinelListTask
Composes a json list of new products that should be downloaded by collecting data on newly available products and evaluation which previously identified products haven't already been downloaded.

Depends on 2 files

s3://our-sentinel2-bucket/esa-download-workflow/[last run date]/availabelProducts.json - List of available products from last run

s3://our-sentinel2-bucket/esa-download-workflow/[last run date]/downloadedProducts.json - List of downloaded products

 - Reads in list of Products from prevoius run from s3 folder - availableProductsList
 - Takes latest ESA ingestion date from previous run - lastIngestionDate
 - Reads in list of downloaded products from s3 folder - downloadedProductsList
 - Subtracts list of completed downloads from availableProducts
 - Requests data for products ingested from from ESA hub
 - Appends data to avaialbeProductsList
 - Writes availableProductList to json file on s3
 
Outputs 

s3://our-sentinel2-bucket/esa-download-workflow/[current date]/avaialabelProducts.json - List of available products from last run

### SentinelDownloadTask
Downloads each available product to the s3 sentinel product bucket.

Depeds on EsaDownloadListTask

Depends on 1 file

s3://our-sentinel2-bucket/esa-download-workflow/[last run date]/avaialabelProducts.json - List of available products from last run

 - Reads in available products file (available.json)
 - Attempts to download each available product from the ESA hub
 - Moves successfully downloaded products to the s3 sentinel repo
 - Writes the metadata and location for each successfully downloaded product to the catalog
 - Creates _success.json on completion
Outputs

s3://our-sentinel2-bucket/esa-download-workflow/[current date]/_success.json - Contains count of downloaded products

# Original workflow

The workflow for the original (non luigi) esa downloader
![Original downloader workflow](https://github.com/jncc/dnode/blob/master/docs/Sentinel%20Download%20Task%20(original).jpg)

[Download (GraphML)](https://github.com/jncc/dnode/blob/master/docs/Sentinel%20Download%20Task%20(original).graphml)

