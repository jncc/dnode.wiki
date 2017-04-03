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

## Rabbit MQ
Rabbit MQ is a message broker that enables a sequence of tasks to be handled in parallel by triggering a separate process for each.  
It handles task failure by preserving messages that fail to be processed correctly.  
It enables tasks to be re run and provides visibility of queue length and queue failures.  

## Docker
Enables the containerisation of a processing environment. S2 ARD processing is a set of tools and libraries tied together with script and code. Docker enables the complete environment to be managed as a unit.  
Enables the development of processing chains to be externalised with little input, except that the process is triggered in a specified manner and terminates in a specified way.  

# Workflow manager - EC2 instance
Purpose:
* Runs Luigi central scheduler
* Runs RabbitMQ server (message broker
## Tasks:
* Create ansible script to generate sever - Low priority

# Publisher - luigi workflow
Purpose:
* Identifies S2 ard products that need creating
* Creates job specification and adds to message queue
## Tasks
* Create task to read in a json file of source  products. - Automatic identification is not possible because no cloud cover algorithm exists.
* Create task to write each job spec out to an S3 location
* Create task to publish messages to a rabbitMq Queue specifying job spec location.
* Create cron job to execute this 

# Listener
Purpose:
* Reads job spec from the message queue
* Initiates docker workflow and passes job spec to it.
## Tasks
* Pick up messages from the rabbitMq queue and sequentially instantiates the Docker workflow using the shell commandline and with the following parameters.  
** Docker image name  
** job spec location  
* Determine a way to control the number of instances or messages that are processed in parallel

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

What we have
* Existing luigi workflow that launches a docker instance


Tasks outstanding
* make docker for AWS work
* finish off docker processor web service
* work with Gwawr to polish off the ARD process (paramterise)
* make the docker component the dev environment for ARD with Gwawr
* create a RabbitMQ queue
* write some code to add things to the queue
* write a Luigi workflow to run a docker processor
* determine how to make RabbitMQ start Luigi workflow for each task 

figure out around this
* whats still running
* what do we need to run
* what is still to run