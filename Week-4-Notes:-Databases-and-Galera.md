## Configuring Standard Replication
This can be done in the MySQL Configuration files. 

### Master Servers: 
* Set the server-id to a unique value. 
* Create Replication User Account on Master. 

### Backup Servers: 
* Set server-id to unique value 
* Add read-only to prevent writes
* Restart mysqld. 

## Load Balancing the Galera Cluster
We can use load balancers to direct Read and Writes to the Galera cluster. To avoid conflicts, Galera has transaction logs that will commit to all servers in the cluster at the same time. If anything goes wrong, it will roll back to the current state and have you try again, versus corrupting data.

## Galera Cluster Basics
* Doesn't belong to a node
* Data is synchronized among multiple nodes
* Galera Nodes are anonymous
* Galera Cluster is a distributed Master.

## Node Provisioning Tool
We will use rsync as a physical state transfer

## Configuring Galera
* Set Bind Address (NOT LOCAL HOST)
* Set Default Storage Ending to InnoDB
* Set Binary Log Format to Row
* Enable Error Logging

When you install MariaDB in Ubuntu 22.04, It will create a Galera config template in the directory.

Bind to 0.0.0.0 to play it safe. 

ss command to see listening ports.

`wsrep_node_name` and `wsrep_node_address` will be unique to the servers for the configuration files. the `wsrep_cluster_name` needs to be the same across the board. 

Point to Galera Library!!! `wsrep_provider` 

### Galera Ports

MySQL - TCP 3306

Galera Cluster - TCP & UDP 4567

## Caveats of Starting a Cluster
A cluster is multiple nodes. Look for Primary Component. Tell First Node it's the Primary Component.

## Starting Nodes
Bootstrap Database & Galera on Seed Node
MySQL - mysqld_bootstrap
MariaDB - galera_new_cluster

## Resources
[Codership Library](galeracluster.com/library)