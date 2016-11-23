The $janus/run_all.py file is the entry point for the distributed tests. Before this script can be used a configuration file describing the nodes in the cluster must be created. As a convienence we have already defined such files for common testing cases on localhost; an example of this is the 3c3s3r.yml in the config directory.

There should be two sections defined in the yaml configration: site and host. The purpose of each each section is below:
* host: maps a logical node name to a network address (ip or hostname)
* site: defines the shard/replica layout and client placement

The example below includes 2 shards with 3 replicas and 3 clients running on three hosts. The first replica serves as the leader where appropiate, and for multi datacenter experiments each column is assumed to reside in the same datacenter (i.e. s101, s102, and c01 are in the same datacenter).

    site:
      server: # each line is a partition, the first is the master site_name:port
        - ["s101:8000", "s201:8001", "s301:8002"]
        - ["s102:8003", "s202:8004", "s302:8005"]
      client: 
        - ["c01", "c02", "c03"]

    host:
      host1: 1.2.3.4
      host2: 5.6.7.8
      host3: 9.10.11.12

The ./run_all.py program accepts this configuratation filename with the required -hh paramater. With this information, the run_all.py will generate a configuration to map each logical process (s101, s102, etc.) to a physical host machine in a round robin manner.  

Two files in the scripts directory give examples of how to run the experiments in the paper: scripts/aws/run_single.sh and scripts/aws/run_multi.sh. These are for single and multiple datacenter scenarios respectively. They encode the set of paramaters that are ultimately delivered to ./run_all.py. To produce the zipf graph, a utility script, scripts/aws/zipf_graph.py, is used which calls run_all.py. To run in your environment you will need a host config as outlined above, or include the host config at the default location of 'config/aws_hosts.yml'.

The scripts to build an aws environment, scripts/deploy_single.sh and scripts/deploy_multi.sh, will automatically generate the hosts file for the created ec2 instances.