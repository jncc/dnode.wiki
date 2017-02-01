#Creating analysis-ready Sentinel 2 data

![Workflow chart](https://github.com/jncc/dnode/blob/master/docs/Sentinel%20ARD%20task.jpg)

[Download chart (GraphML)](https://github.com/jncc/dnode/blob/master/docs/Sentinel%20ARD%20task.graphml)

S2ArdListTask
On Success -->
S2ArdProcessTask


## S2ArdListTask

Depends on 1 file

s3://our-sentinel2-bucket/s2-ard-workflow/[previous date]/process.json - List of s2 ARD processes that were initiated.

-Get previous list of ARD processes that were initiated in the last run, if any. (process.json)
-Check catalog to see if ARD products have been catalogued.
-For any ARD products that have not been catalogued add the source S2 products for those ARD products to the list for reprocessing
-Check the catalog for new S2 Raw products that should be processed into ARD products and add to list.

Outputs

s3://our-sentinel2-bucket/s2-ard-workflow/[current date]/sources.json - List of s2 raw products for processing into ard products

## S2ArdCreateTask 

Depends on 1 file

s3://our-sentinel2-bucket/s2-ard-workflow/[current date]/sources.json - List of s2 raw products for processing into ard products

- Read in ARD Sorce List
- Initiate an ARD processor for each source
- Record details to process.json 

process.json record:
-source S2 product id
-target ARD product name
-target ARD product metadata
-processor identifier (for any cleanup required - ie long running processes)
-attempts (the number of times this product has been carried forward)


Outputs

s3://our-sentinel2-bucket/s2-ard-workflow/[current date]/generatedProducts.json

## S2 ARD processor
-Takes in one record from process.json
-Reads in S2 Raw file from S3 bucket
-Processes raw data to S2 ARD product
-Moves ARD product to S3 bucket
-Catalogs ARD product
-terminates

