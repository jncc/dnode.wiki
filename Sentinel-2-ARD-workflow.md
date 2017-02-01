#Creating analysis-ready Sentinel 2 data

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

