# Description

The "test-workflow" is a simple application that demonstrates invoking OODT services running in separate Docker containers. The application consists of the following logical steps"
* The Workflow Manager client submits a request to the Workflow Manager server to execute the "test-workflow". 
* The Workflow Manager executes the "test-workflow", which runs a single tasks which creates a small binary file.
* The OODT Crawler generates metadata for the output file and sends it to the OODT File Manager.
* The OODT File Manager archives the file and stores its metadata in the catalog (aka in the Solr backend).

# Execution

