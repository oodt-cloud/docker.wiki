# Description
The "LabCAS Test Workflow" is a demo application that illustrates how to execute a mock workflow using LabCAS services deployed as separate Docker containers. The test workflow is composed of a single task, which generates and publishes a small file.

# Execution
* Clone this repository, cd to this example directory:
  * git clone https://github.com/oodt-cloud/docker.git
  * cd labcas/labcas-test
* In a first docker terminal, start the LabCAS services in separate containers: the OODT File manager (with Solr back-end), the OODT Workflow Manager, and the OODT Product Server. Follow the services standard output.
  * docker-compose up -d
  * docker-compose logs -f
