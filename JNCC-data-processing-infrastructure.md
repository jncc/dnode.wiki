JNCC data-processing infrastructure
===================================
**A managed pipeline of data-processing tasks**

In order to (1) automatically and (2) reliably
 
- acquire raw data products
- create standard analysis ready data (ARD)
- create derived data products from ARD

we need a **backend data processing infrastructure**.

Acquiring and creating data products, in a way which is both automated and reliable, is a hard problem. We believe we can make a significant advance towards a solution to this problem within the EO proof of concept work by creating a simple system to underpin this processing.

Example 1. Acquiring Sentinel satellite data from European Space Agency web hub
---------------------------------------------------------------------------------
The ESA web hub makes Sentinel data available for public download via HTTP. However, the service is unreliable and individual downloads of these relatively large data resources often fail. In practice, end users have found it necessary to repeatedly retry over the course of several days.

We have built an experimental process, with failure and retry capabilities using Python, to download Sentinel-2 data ready for processing. This now needs a robust workflow system to manage a refined and more resilient, fully automated version of the process. 

Example 2. Creating "analysis-ready" (ARD) Sentinel-2 data
----------------------------------------------------
JNCC's Earth Observation specialist has developed a novel processing chain to generate 'Analysis Ready Data' (ARD) from raw Sentinel-2 scenes, compensating in part for the short-comings of the ESA SNAP Toolbox for Sentinel-2 data.  This is a specialised, custom process, built on an individual workstation using a variety of software libraries and Python scripts. The process has been put together by a domain specialist who is not primarily a programmer. A current external contract will result in an updated library to improve cloud masking further which will be incorporated into the processing chain. 

This now needs to be moved to the cloud as well as refinement, further automation and a work flow system to manage the process robustly and reliably.  

Example 3. Creating wetness and vegetation indexes from Sentinel-2 satellite data
---------------------------------------------------------------------------------
JNCC has created some example "intermediate products" - Normalized Difference Vegetation Index (NDVI) and a specific Normalized Difference Wetness Index (NDWI) - based on Sentinel-2 ARD, and is refining the process further to produce products integrated over specific temporal ranges. 

The work required here is to produce an integrated product across a time period using a cloud based processing chain.

The "task" abstraction
----------------------
All three examples are kinds of processing **tasks** that need to run. Moreover, the second and third examples are each **dependent** on the successful completion of the previous step. This structure can also be conceived as a **pipeline** in which (1) the raw Sentinel data is acquired, (2) the raw data is processed to ARD and (3) particular derived products are created using the ARD. The frequency and latency requirements for all three kinds of processing are slow and long-form; in other words, these are offline batch jobs (this is background processing).

Technologies to help us
-----------------------

**Luigi** (https://github.com/spotify/luigi) is a tool for building complex pipelines of batch jobs. It handles dependency resolution, workflow management, failure and visualization. It also comes with Hadoop support built in.

**Amazon S3** (https://aws.amazon.com/s3) Simple Storage Service is elastic cloud storage for the Internet. It is designed to make web-scale computing easier for developers. 

**Docker** (https://www.docker.com) is the world’s leading software containerization platform. Containers are a solution to the problem of how to get software to run reliably when moved from one computing environment to another.

We propose to use Luigi, Amazon S3 storage and Docker to create a general-purpose offline task processing system. The tasks will be any kind of processing that can be packaged in a Docker container. The inputs and outputs to the tasks will be files on Amazon S3. Luigi will manage the dependencies between the tasks and input and outputs. This approach has been used in a number of big-data domains recently and should be feasible for us to implement and support within JNCC. 

Features of the proposed system
-------------------------------

- File storage-based. Amazon S3 files are the only unit of abstraction. Tasks accept S3 files as **inputs** (dependencies) and create new S3 files as **outputs**. 
- Tasks must be **idempotent** (repeatable without side-effects). It must not matter if a task fails midway through or is run repeatedly. 
- There is **no state** stored in addition to the S3 files and no state-management, such as a database. This architecture is fundamentally simple and **easy to understand and reason about**. It also leaves an auditable / debug-friendly trail of data.
- Tasks are **heterogeneous** and can otherwise do almost anything. Data products are made by different people (researcher, data scientists, developers) with different skillsets in different teams. If the task can be packaged in a Docker image, the task can be run. This allows different people with different backgrounds to use whichever software environment is appropriate (Bash scripts, Python, R, Hadoop, etc.). In particular we can package existing custom processing tasks which would be unfeasible to rewrite. 
- **Open source** with as little lock-in as possible.
- **Cost-optimizable** by potentially using Amazon spot instances. Thanks to idempotency, it doesn’t matter if tasks fail and have to be re-run.
- **High latency** (not time-sensitive). Fundamentally an offline, batch-processing system.


