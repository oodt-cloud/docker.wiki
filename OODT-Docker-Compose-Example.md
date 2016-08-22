# Description

The "OODT Docker Compose Example" is a simple application that demonstrates invoking OODT services running in separate Docker containers, started with docker-compose. The "oodthub/oodt-example-compose" image does not contain any OODT services per-se, rather it makes available custom configuration for test workflow and test products at the standard locations looked up by the "oodthub/oodt-filemgr" and "oodthub/oodt-wmgr" images, as well as the location of the products archive.

The application consists of the following logical steps:
* The Workflow Manager client submits a request to the Workflow Manager server to execute the "test-workflow". 
* The Workflow Manager executes the "test-workflow", which runs a single tasks which creates a small binary file.
* The OODT Crawler generates metadata for the output file and sends it to the OODT File Manager.
* The OODT File Manager archives the file and stores its metadata in the catalog (aka in the Solr backend).
* The file is then downloadable from the OODT Product Server.

# Execution

* Clone this repository, cd to this example directory:
  * git clone https://github.com/oodt-cloud/docker.git
  * cd docker/examples/example-compose
* In a first Docker terminal, start all services:
  * docker-compose up
* In a second Docker terminal, connect to the workflow manager container and submit a workflow request:
  * docker exec -it oodt_wmgr /bin/bash
  * cd $OODT_HOME/cas-workflow/bin
  * ./wmgr-client --url http://localhost:9001 --operation --sendEvent --eventName test-workflow --metaData --key Dataset abc --key Project 123
* Follow the workflow execution on stdout in the first Docker window
* Verify that the output file has been published by using a browser to access the Solr URL, select the 'oodt-fm' core, then execute a query (replace DOCKER_MACHINE_IP with the result of running the command `docker-machine ip`:
  * http://<DOCKER_MACHINE_IP>:8983/solr/
* Download the file by using the following URL exposed by the OODT Product Server:
  * http://<DOCKER_MACHINE_IP>:8080/fmprod/data?productID=<FILE_ID> where <FILE_ID> can be obtained from the previous Solr response
* In the first Docker window, shut down the OODT services and remove Docker containers (the session in the second Docker terminal will be disconnected as well):
   * ctrl-C
   * docker-compose down