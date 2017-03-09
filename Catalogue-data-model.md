The catalogue describes data **products** and **collections** of data products.

## product
- `id` (UUID)
- `collection_id` (UUID) The id of the product's associated collection. 
- `metadata` (JSONB) The simple Topcat-compatible Gemini metadata document for the product.
- `properties` (JSONB) The product-specific properties. For example, for a Sentinel-2 product the properties would be the data returned by the ESA portal at the time the product is downloaded.
- `data` (JSONB) The collection of locations of different representations of the data, e.g. S3 path, WMS url.
- `footprint` (Geometry) The most detailed geometry available that is covered by the product, for searching.

## collection
- `id` (UUID)
- `name` (String) The name of the collection. For example, 'Sentinel-2 Raw', 'GB National Forest Inventory'
- `footprint` (Geometry) The area covered by the collection. For example, for some collections it may be appropriate to specify a UK bounding box. This doesn't imply that there is necessarily data for the entire UK.
- `metadata` (JSONB) The simple Topcat-compatible Gemini metadata document for the collection.
- `data` (JSONB) The collection of locations of different representations of the data at the collection level, e.g. a WMS layer covering all products in the collection.

## product_lineage

## product_process_log
