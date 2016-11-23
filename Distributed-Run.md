The $janus/run_all.py file is the entry point for the distributed tests. Before this script can be used a configuration file describing the nodes in the cluster must be created. As a convienence we have already defined such files for common testing cases on localhost; an example of this is the 3c3s3r.yml in the config directory.

To use run_all.py, a yaml file containing the nodes in the cluster should be provided. An example is below:

    host:
      host1: 1.2.3.4
      host2: 5.6.7.8
      host3: 9.10.11.12

The ./run_all.py program accepts this configuratation filename with the required -hh paramater. Additionally, values for the number of servers (-s), clients (-c), and replicas (-r) should be provided. With this information, the run_all.py will generate a configuration to map each server to a physical host machine in a round robin manner.

Two files in the scripts directory give examples of how to run the experiments in the paper: scripts/aws/run_single.sh and scripts/aws/run_multi.sh. These are for single and multiple datacenter scenarios respectively. They encode the set of parameters that are ultimately delivered to ./run_all.py. To run in your environment you will need a host config as outlined above, it can be located at the default place of 'config/hosts.yml' or a custom location may be provided with the -hh paramater.

The scripts to build an aws environment, scripts/deploy_single.sh and scripts/deploy_multi.sh, will automatically generate the hosts file for the created ec2 instances.