# Description
This application allows to execute the LabCAS RNA-Sequencing Workflow on a set of LabCAS services running as interacting Docker containers. The workflow is composed of 3 tasks:
* tophat
* samtools
* htseq

The workflow main output (gene.counts) and all the intermediate and input files are published to the OODT File Manager, for later inspection and retrieval.

# Execution
* Clone this repository, cd to this example directory:
  * git clone https://github.com/oodt-cloud/docker.git
  * cd labcas/labcas-rnaseq
* In a first docker terminal, start the LabCAS services in separate containers: the OODT File manager (with Solr back-end), the OODT Workflow Manager, and the OODT Product Server. Follow the services standard output.
  * docker-compose up -d
  * docker ps
  * docker-compose logs -f
* In a second docker terminal, connect to the Workflow Manager container and submit an rnaseq workflow:
  * docker exec -it oodt_wmgr /bin/bash
  * cd $OODT_HOME/cas-workflow/bin
  * ./wmgr-client --url http://localhost:9001 --operation --sendEvent --eventName rnaseq --metaData --key DatasetId ERR164552 --key Title LC_C1 --key AgeAtDiagnosis 45 --key Gender male --key SmokingStatus true --key Stage 1A --key ReferenceId geo:GSM993606 --key ReferenceUrl 'http://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM993606' --key OrganSite Lung --key OwnerPrincipal RnaResearchGroup --key GenomeIndex genome
* Follow the workflow output in the first docker terminal
* Still in the second terminal, verify that the output file has been published to the Solr catalog, and that it is downloadable from the OODT Product Server:
  * wget 'http://oodt.filemgr.host:8983/solr/oodt-fm/select?q=*%3A*&wt=json&indent=true'
  * wget 'http://oodt.fmprod.host:8080/fmprod/data?productID=ERR164552.1.genes.counts'
* In the first Docker window, shut down the LabCAS services and remove the Docker containers (the session in the second Docker terminal will be disconnected as well):
  * ctrl-C
  * docker-compose down