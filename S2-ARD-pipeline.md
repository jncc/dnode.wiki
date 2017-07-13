![workflow](https://raw.githubusercontent.com/jncc/dnode/master/docs/Sentinal%20ARD%20High%20level%20workflow.jpg)

# Overview
Intermittent failures in long running distributed processes should be expected and the architecture must:  
Make these failures visible  
Make the work to recover from these failures minimal  

## Luigi 
Luigi provides a mechanism for executing and monitoring a sequence of tasks that make up a workflow  
It can accommodate long running tasks  
State is maintained in S3   
Tasks cannot run in parallel, however multiple workers can run multiple workflows 

## Work Queue
The work queue needs development. It could be Rabbit MQ which is a message broker that enables a sequence of tasks to be handled in parallel by triggering a separate process for each, and this has been investigated or more likely the Luigi central scheduler can spool up a worker for a set of tasks.
It should handle task failure enabling the failed task to be rerun.  
It should provide visibility of queue length and queue failures.  

## Docker
Enables the containerisation of a processing environment. S2 ARD processing is a set of tools and libraries tied together with script and code. Docker enables the complete environment to be managed as a unit.  
Enables the development of processing chains to be externalised with little input, except that the process is triggered in a specified manner and terminates in a specified way.  

# Workflow manager - EC2 instance
Purpose:
* Runs Luigi central scheduler
* May run other tasks such as a message broker if one is used for work queue management.
## Tasks:
* Create ansible script to generate sever - Low priority

# Publisher - luigi workflow
Purpose:
* Identifies S2 ard products that need creating
* Creates job specification and adds to message queue
## Tasks
* Create task to read in a json file of source  products. - Automatic identification is not possible because no cloud cover algorithm exists.
* Create task to write each job spec out to an S3 location
* Create task to publish messages to a work queue specifying job spec location.
* Create cron job to execute this 

# Docker workflow - generic luigi workflow
Purpose:
* Starts a specified docker instance in EC2
* Passes the job spec (json) to a /job endpoint on the instance
* Preferably remains connected to the instance until it has succeeded / failed at it's task
## Tasks
* Create task to read in job spec
* Pull latest docker image from ECR repo (if not done automatically)
* Determine how to spaw a docker instance using boto. Docker for AWS api appears to be only usable with docker enterprise. Therefore the aws boto libraries will probably have to be used.
* Pass job spec to instance
* Workflow should if possible remain "connnected" to the running docker instance.
* Determine a way for the docker instance to report success / failure.
* Report back to the message queue that the message has been handled successfully / has failed.
## Notes

# S2 ARD Docker instance
Purpose:
* Reads in specified raw S2 data file(s)
* Generates S2 ARD product
* Writes product to s3
* Writes metadata to catalog
## Tasks
* Processing is triggered by a node web sever. Determine best way to trigger a long running shell task. (spawn)
* Instance should terminate on completion.




