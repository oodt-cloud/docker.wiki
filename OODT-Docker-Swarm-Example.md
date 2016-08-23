# Description
This example shows how to scale an OODT-based application by launching an arbitrary number of Docker containers, running on a Swarm cluster. The Swarm is composed of the following servers:

* "swarm-keystore": host running a Consul discovery service, needed to manage the Swarm
* "swarm-master": the host running the swarm agent in "master" mode. It instructs the other swarm nodes to instantiate containers when needed.
* "swarm-node-01,-02,-03": hosts running the swarm agent in "node" mode. They create and run containers on demand. "swarm-node-01" is labeled with "oodt_type==filemgr" and is used to run a shared OODT File Manager instance. "swarm-node-02,03" are labeled with "oodt_type==wmgr" and are used to run multiple instances of the OODT Workflow Manager.

For now, all servers are run as Virtual Machines using VirtualBox deployed on a single physical host.

# Execution