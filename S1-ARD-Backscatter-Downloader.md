## Workflow 
The workflow can be separated into two parts in this case, a [product list manager](#product-list-manager) (check remote api for available products and remove products that we have already downloaded i.e. stored in the database catalog) and a [product downloader](#product-downloader) (takes the output of the product list manager and iterates over the provided list)

This relationship is loosely described in the diagrams below;

![backscatter_workflow](https://github.com/jncc/dnode/blob/master/docs/s1_ard_backscatter.png?raw=true)

### Product List Manager
This part of the workflow is quite simple, we query the Remote API for all available products, we then query the local catalog (database) for the records of all products that we currently store in our S3 bucket. After we have both of these lists we simply remove any products from the remotely available list that we have already successfully downloaded, giving us a list of products that we want to download.

This wanted products lists can then be picked up by the Product Downloader at any time after it has been generated, we will aim for a daily run of this downloader so the lists will be stored as a file (i.e. list.json) in a date-stamped folder initially on the local filesystem of the luigi server, but eventually as part of an S3 bucket to allow us to scale out or run the Downloader remotely from the server.

### Product Downloader
The Product Downloader takes the most recently created folder containing a (list.json) and no success file (_success.json) [Should probably have a catch to prevent us from downloading a very out of date information] from the Product List Manager step, it will then iterate over the list and download the files from a remote S3 bucket in this case but could easily also  substitute this for a download URL anywhere else.

The dowloader can be broken down into several smaller steps, the first of which is a simple iterative loop over each of the products in the input list;
 1.  Get next product in wanted list;
   - IF there are no more products go to step 14 ELSE continue to step 2
 2.  Attempt to download the product
 3.  Check the remote api checksum against a checksum calculated from the downloaded file
   - IF the checksum does not match, record this product into a _failure.json file and goto step 1
   - IF the checksum matches continue to step 4
 4.  Extract files from the downloaded package
 5.  Extract footprint for data from the first /Footprint folder (create a WGS84 footprint file for entry into the database catalog)
 6.  Extract the metadata from the first level XML metadata file, creating a TopCat standard metadata entry for use in the database catalog i.e. 

  ```javascript
  {
    "ID": "bc24a058-3488-4929-b81a-517ab41bf529", // UUID should match the database ID given to the product,
    "Title": "S1A_IW_GRDH_1SSV_20160817T105358_20160817T105423_012639_013D5D_68E8.SAFE", // Should match the folder in S3
    "Abstract": "Simple Abstract, should be mostly generic across these products",
    "TopicCategory": "A UK Gemini Topic Category"
    "Keywords": [{"Value":"", "Vocab":""}, ...], // A list of keywords with an associated Vocabularly
    "TemporalExtent": {"Begin": "20160817T105358", "End": "20160817T105423"}, // Timestamps for beginning and end of capture
    "DatasetReferenceDate": "20170131T101523", // Timestamp for when this product was created
    "Lineage": "Lineage Description, should be mostly generic across these products",
    "SpatialResoultion": "10", // The spatial resolution of the data, should be the same across these products barring a new process
    "ResourceLocator": "URL to the data on S3",
    "AdditionalInformationSource": "URL to any additional metadata for this product",
    "DataFormat": "GeoTIFF",
    "ResponsibleOrganisation": {"Name":"...", "Role":"...", "Email":"...", "Telephone":"...", "Website":"...", "Address":{"DeliveryPoint":"...", "City":"...", "PostalCode":"...", "Country":"..."}},
    "LimitationsOnPublicAccess": "Any limitations of public access or use",
    "UseConstraints": "Any constraints on the use of this data",
    "Copyright": "Copyright information",
    "SpatialReferenceSystem": "The spatial reference system of this data as a OGC urn identifier",
    "Extent": {"Value": "urn:ogc:def:crs:EPSG::4326", "Vocab": "http://www.epsg-registry.org/"}, //Info about the spatial ref of the bounding box
    "BoundingBox": {"North":"...", "South":"...", "East":"...", "West":"..."}, //Lat/Long bounds of the data
    "MetadataDate": "20170131T101523", // Creation Timestamp for this metadata entry
    "MetadataPointOfContact": {"Name":"...", "Role":"...", "Email":"...", "Telephone":"...", "Website":"...", "Address":{"DeliveryPoint":"...", "City":"...", "PostalCode":"...", "Country":"..."}},
    "ResourceType": "dataset",
    "RawMetadata": "Raw Metadata XML dump"
  }
  ```
 7.  Push extracted data up to S3 bucket
 8.  Create entry in database catalog with this extracted information as shown in [schema](#database-schema)
 9.  Check for the existence of any OSNI formatted data (i.e. look for OSNI1952 folder)
  - IF folder exists continue to step 10
  - If folder does not exist continue to step 1
 10.  Extract OSNI footprint as per step 5
 11.  Extract OSNI metadata as per step 6
 12.  Create OSNI entry in database catalog with this extracted information as shown in [schema](#database-schema)
 13.  Loop back to step 1
 14.  Write out the successfully downloaded product ids into the _success.json and finish

### Database Schema
The schema of a record in our catalog is as follows;

```
id uuid \\ ID of this product
collection_id uuid \\ The collection ID of the collection that this product is part of
metadata jsonb \\ The metadata for this product as a TopCat record representation
product jsonb \\ Product specific metadata for this item i.e. {'product_id': 'remote product id', ...}
representations jsonb \\ Representations of this product and where they are i.e. {"s3": [{"url":"...", "type":"data"}, ...], "wms": {"url":"...", "layername":"..."}}
footprint geometry(wgs84) \\ WGS84 Footprint of this product
```

## Data Structure

### Current Format of files from remote repo

- `S1A<IMAGE ID>.SAFE.data`  (image folder named according to SNAP naming convention)
  - `S1A<IMAGE ID>.tiff` (data file)
  - `S1A<IMAGE ID>_metadata.xml`  (metadata file)
  - `S1A<IMAGE ID>_quicklook.jpeg` (preview file)
  - `/Footprint`  (folder containing footprint shapefile)
    - `S1A<IMAGE ID>_footprint.dbf`
    - `S1A<IMAGE ID>_footprint.shx`
    - `S1A<IMAGE ID>_footprint.shp`
    - `S1A<IMAGE ID>_footprint.prj`
  - `/OSNI1952` (Folder that is present only if Northern Ireland data exists)
    - `S1A<IMAGE ID>_OSNI1952.tiff`  (Northern Ireland data file)
    - `S1A<IMAGE ID>_OSNI1952_metadata.xml`  (Northern Ireland metadata file)
    - `S1A<IMAGE ID>_OSNI1952_quicklook.jpeg` (Northern Ireland preview file)
    - `/Footprint`  (folder containing footprint shapefile)
      - `S1A<IMAGE ID>_OSNI1952_footprint.dbf`
      - `S1A<IMAGE ID>_OSNI1952_footprint.shx`
      - `S1A<IMAGE ID>_OSNI1952_footprint.shp`
      - `S1A<IMAGE ID>_OSNI1952_footprint.prj`

### Target Format of files on S3

Files will be stored on our S3 repository with the following structure, a basic interface to this data will be provided at a later date and an itermidiate access page will be created to allow navigation of the data in the short term

Only real changes are the change of the footprint files to geojson and the addition of a wgs84 footprint, this will be programatically accessible at a later point through a catalog

- `S1A<IMAGE ID>.SAFE.data`  (image folder named according to SNAP naming convention)
  - `S1A<IMAGE ID>.tiff`  (data file)
  - `S1A<IMAGE ID>_metadata.xml`  (metadata file)
  - `S1A<IMAGE ID>_quicklook.jpeg` (preview file)
  - `/Footprint`  (folder containing footprint shapefile)
    - `S1A<IMAGE ID>_footprint.geojson`
    - `S1A<IMAGE ID>_footprint_wgs84.geojson`
  - `/OSNI1952` (Folder that is present only if Northern Ireland data exists)
    - `S1A<IMAGE ID>_OSNI1952.tiff`  (Northern Ireland data file)
    - `S1A<IMAGE ID>_OSNI1952_metadata.xml`  (Northern Ireland metadata file)
    - `S1A<IMAGE ID>_OSNI1952_quicklook.jpeg` (Northern Ireland preview file)
    - `/Footprint`  (folder containing footprint shapefile)
      - `S1A<IMAGE ID>_OSNI1952_footprint.geojson`
      - `S1A<IMAGE ID>_OSNI1952_footprint_wgs84.geojson`

### Code Location

https://github.com/jncc/dnode/tree/master/luigi/sentinel/s1_ard_downloader