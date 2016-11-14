Each task is configured and instantiated in a docker container. Inputs and outputs are written to an s3 workflow bucket. The steps outlined run inside docker containers and are not visible to the workflow managment system. Only identified outputs and inputs are written to s3 all other data is written to temporary storage within the docker container.

Example 1. Acquiring Sentinel satellite data from European Space Agency web hub
-------------------------------------------------------------------------------

![Work flow chart](https://github.com/jncc/dnode/blob/master/docs/Sentinel%20Download%20Task.jpg)

[Download (GraphML)](https://github.com/jncc/dnode/blob/master/docs/Sentinel%20Download%20Task.graphml)

### Workflow

SentinelListTask
On success -->
SentinelDownloadTask
On success -->
SentinelCatalogueTask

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

 - Reads in avaialable products file
 - Attempts to download each available product from the ESA hub or determine if it is available in other repositories
 - Moves successfully downloded products to the s3 sentinel repo
 - Writes the metadata and location for each successfully downloaded product to downloadedProducts.json

Outputs

s3://our-sentinel2-bucket/esa-download-workflow/[current date]/downloadedProducts.json - List of downloaded products

May need to accomodate partially downloaded files between runs
 
### SentinelCatalogueTask

Depends on EsaDownloadTask

Writes the properties and other metadata to the catalogue (generates new catalogue records).
Calls the catalogue API with the relevant info. 

Depends on 1 file

s3://our-sentinel2-bucket/esa-download-workflow/[last run date]/downloadedProducts.json - List of downloaded products

- Reads in downloadedProducts
- Calls the catalogue service api generating a new record from the json data in downloaded products.



Example 2. Creating analysis-ready Sentinel data
------------------------------------------------

![Workflow chart](https://github.com/jncc/dnode/blob/master/docs/Sentinel%20ARD%20task.jpg)

[Download chart (GraphML)](https://github.com/jncc/dnode/blob/master/docs/Sentinel%20ARD%20task.graphml)

S2ArdListTask
On Success -->
S2ArdCreateTask
On Success -->
S2ArdCatalogueTask


### S2ArdListTask

Generates ARD source list of s2 raw products from catalogue

The logic of this process is yet to be defined 

Outputs

s3://our-sentinel2-bucket/s2-ard-workflow/[current date]/ardSources.json - List of s2 raw products for processing into ard products

### S2ArdCreateTask 

Depends on 1 file

s3://our-sentinel2-bucket/s2-ard-workflow/[current date]/ardSources.json - List of s2 raw products for processing into ard products

- Read in Ard Sorce List
- Download each s2 product in the list from the s2 repository to the local workspace
- Extract file for processing
- Test data for usefulness
- Process and generate ouput product
- Move output product to s3 sentinel ard repository
- Write metadata (including lineage) to generatedProducts.json

Outputs

s3://our-sentinel2-bucket/s2-ard-workflow/[current date]/generatedProducts.json

### S2ArdCatalogTask

Depends on 1 file

s3://our-sentinel2-bucket/s2-ard-workflow/[current date]/generatedProducts.json

- Read in generated products
- Calls the catalogue service api generating a new record from the json data in generatedProducts.


