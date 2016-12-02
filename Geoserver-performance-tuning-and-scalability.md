Within JNCC we have basic to intermediate knowledge of Geoserver and have created instances hosting WMS services in our cloud environment.

We now need some additional expertise and support to take our understanding and practice to a more advanced level. 

This would be, initially, three one hour sessions over a screenshare with our three in-house developers. There is potential for more significant work helping us to build and deploy a production facility.

Our goals are
- to understand practical best practices for hosting Geoserver instances
- how to scale for a given number of potential users
- how to scale out geoserver instances (for example, we have some limited experience creating multi geoserver clusters, but need some help to understand the practicalities of managing these clusters and best practices when scaling)
 - how to maintain reasonable performance in the face of spikes in demand (potentially scaling out as above or by improving our data to increase performance)
 - what the practical limits are with data of varying complexity, before measures have to be taken to mitigate them
- use of geowebcache in a potential cluster
- how to ensure the server(s) remain(s) responsive when an individual user places it under heavy load 


Specific tasks might involve:

- examining the geospatial data we are serving
- looking at our AWS setup
- understanding the service we want to provide
- load testing and benchmarking WMS
- setting up this module http://docs.geoserver.org/stable/en/user/extensions/controlflow/

