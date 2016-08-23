# Description

This example shows how to scale an OODT-based application by launching an arbitrary number of Docker containers, running on a Swarm cluster. The Swarm is composed of the following servers:

* "swarm-keystore": host running a Consul discovery service, needed to manage the Swarm
* "swarm-master": the host running the swarm agent in "master" mode. It instructs the other swarm nodes to instantiate containers when needed.
* "swarm-node-01,-02,-03": hosts running the swarm agent in "node" mode. They create and run containers on demand. "swarm-node-01" is labeled with "oodt_type==filemgr" and is used to run a shared OODT File Manager instance. "swarm-node-02,03" are labeled with "oodt_type==wmgr" and are used to run multiple instances of the OODT Workflow Manager.

Also, a private "swarm-network" is used that spans all nodes in the Swarm, to allow all containers deployed in the Swarm to easily look up each other by name (or alias).

For now, all servers are run as Virtual Machines using VirtualBox deployed on a single physical host.

# Execution

* Create the Swarm by running the included setup script:
  * git clone https://github.com/oodt-cloud/docker.git
  * cd docker/examples/example-swarm
  * ./setup_swarm.sh
* Start the OODT services. Note how the OODT File Manager and Workflow Manager are deployed onto the Swarm nodes.
  * docker-compose up -d
  * docker ps
* Scale the number of nodes running the test-workflow application. Again, note how the new containers are only deployed on "swarm-node-02" and "swarm-node-03".
  * docker-compose scale oodt_example_app=4
* Use a new OODT container connected to the swarm network to run the Workflow Manager client, submitting a request for executing the "test-workflow". Repeat multiple times. The swarm master will submit the request to all containers that share the same alias "oodt.wmgr.host" in a round-robin pattern.
  * docker run --network swarm-network -it --rm oodthub/oodt-wmgr sh -c 'cd $OODT_HOME/cas-workflow/bin; ./wmgr-client --url http://oodt.wmgr.host:9001 --operation --sendEvent --eventName test-workflow --metaData --key Dataset abc --key Project 123'
* Look up the output files in the Solr instance deployed on the OODT File Manager. Note that the jobs have been executed on different "ProcessingNode" instances.
  * http://SWARM_NODE_01_IP/solr/#/oodt-fm/query
* Stop all containers, optionally delete the Swarm:
  * docker-compose down
  * docker-machine stop swarm-node-03 swarm-node-02 swarm-node-01 swarm-master swarm-keystore
  * docker-machine rm -f swarm-node-03 swarm-node-02 swarm-node-01 swarm-master swarm-keystore