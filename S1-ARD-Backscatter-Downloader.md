## Workflow 
The workflow can be separated into two parts in this case, a product list manager (check remote api for available products and remove products that we have already downloaded i.e. stored in the database catalog) and a product downloader (takes the output of the product list manager and iterates over the provided list)

This relationship is loosely described in the diagrams below;

![backscatter_workflow](https://github.com/jncc/dnode/blob/master/docs/s1_ard_backscatter.png?raw=true)

### Product List Manager
This part of the workflow is quite simple, we query the Remote API for all available products, we then query the local catalog (database) for the records of all products that we currently store in our S3 bucket. After we have both of these lists we simply remove any products from the remotely available list that we have already successfully downloaded, giving us a list of products that we want to download.

This wanted products lists can then be picked up by the Product Downloader at any time after it has been generated, we will aim for a daily run of this downloader so the lists will be stored as a file (i.e. list.json) in a date-stamped folder initially on the local filesystem of the luigi server, but eventually as part of an S3 bucket to allow us to scale out or run the Downloader remotely from the server.

### Product Downloader
The Product Downloader takes the most recently created folder containing a (list.json) and no success file (_success.json) [Should probably have a catch to prevent us from downloading a very out of date information] from the Product List Manager step, it will then iterate over the list and download the files from a remote S3 bucket in this case but could easily also  substitute this for a download URL anywhere else.