**Note: This content has not yet been completed or fully arranged and formatted!**

## Introduction

A virtual HPC cluster can be created on a cloud platform by creating some instances
(one manager and several worker nodes), then configuring them to provide
job control functionality with [SLURM](https://slurm.schedmd.com/).
Amazon Web Services (AWS) provides some assistance with this task through their
[ParallelCluster](https://aws.amazon.com/hpc/parallelcluster/) management tool.
This page describes how to:
* Open a shell in AWS using their web-based [CloudShell](https://aws.amazon.com/cloudshell) feature.
* Configure that shell for using ParallelCluster.
* Configure and create a virtual cluster using ParallelCluster.
* Test the virtual cluster.

## Open an AWS Shell in the Web Dashboard

* Log in to the [AWS Dashboard](https://signin.aws.amazon.com/)
* Do you need to explicitly select a region, or is "Global" good enough?
  * Need to use the same region each time, so safest to choose it explicitly
* In the upper right of the dashboard, click the icon for [CloudShell](https://docs.aws.amazon.com/cloudshell/latest/userguide/getting-started.html) to open a shell in an instance
  * Each user in an account will be running their own CloudShell - files aren't shared.
  * There can only be one view open to the CloudShell at a time.  Opening another disconnects the existing one
  * What IAM permissions are required to run CloudShell?

## Configure the AWS Shell

only need to do these once
* [Need to have an SSH key pair in the AWS account for initial SSH access to the cluster's head node](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html?icmpid=docs_ec2_console)
  * In dashboard's [Network & Security section](https://nam12.safelinks.protection.outlook.com/?url=https%3A%2F%2Fus-east-1.console.aws.amazon.com%2Fec2%2Fhome%3Fregion%3Dus-east-1%23KeyPairs&data=05%7C01%7Cwbt3%40cornell.edu%7C79e41128afef419a085c08dbd0ba05a1%7C5d7e43661b9b45cf8e79b14b27df46e1%7C0%7C0%7C638333269602758717%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=S2SmgDRNEHCPl9XUKekWYKInP4jYXFPEB4EBIWhk2kM%3D&reserved=0), can either [create a pair](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/create-key-pairs.html) and download private key, or upload public key
    * If creating, private key will automatically be downloaded to your browser's default download location
  * In CloudShell, upload the private key file through Actions menu - Upload file.  Will be placed in home directory.
  * Must restrict its permissions for it to be accepted when logging in to head node:
    * chmod 600 keyfile.pem
* [Install AWS ParallelCluster](https://docs.aws.amazon.com/parallelcluster/latest/ug/install-v3-virtual-environment.html) in a virtual environment to isolate this work's Python requirements (command summary):
  * Create and activate a new environment named "test" in the home directory (or choose a different name and/or location):
    * python3 -m virtualenv test
    * source test/bin/activate
  * Install ParallelCluster:
    * pip3 install aws-parallelcluster
  * Install the Node Version Manager and use it to install a version of Node.js that is known to work in this environment:
    * Note that as of this writing, using the latest version of NVM (as described in the link above) will produce an error and you instead need to specify the most recent working version, 16.8.0.  (Ben had a problem with the original choice 18.8.2ls  remaining around and we might want to include some links to managing Node versions)
    * curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash
    * chmod ug+x ~/.nvm/nvm.sh
    * source ~/.nvm/nvm.sh
    * nvm install 16.8.0

## Configure and Create a Virtual Cluster

* Create a hello-world.yaml file to define the cluster configuration:
  * Run the configuration generator and supply the necessary values:
    * pcluster configure --config hello-world.yaml
    * Enter the number of the desired region or Enter to accept the default
    * Choose the number of the SSH private key that you will use (do not include the file name extension)
    * Choose slurm (#1) for the scheduler
    * Use alinux2 (#1) for the OS (is this right?)
    * Use t2.micro for the head node type
    * Select one queue with a default name
    * Select 1 for the compute resources for the queue (this is the number of resource types)
    * Accept t2.micro as the type of resource for the queue
    * Pick some number of instances (4)
    * Choose the default answers for the remaining options
    * Bennett recommends a head and worker node root volume size of 50 Gb to hold the OS and docker image plus Singularity sandbox
      * Can this be set somewhere in here, or do we have to edit the file after it is created by the configure command?
  * Wait while some cluster components are created, after which the command prompt returns (how long does this take?)

## Test the Virtual Cluster
[running a Hello World application](https://www.hpcworkshops.com/05-create-cluster/04-run-1stjob.html):

* Create and start the cluster using the configuration file and giving the cluster a name:
  * pcluster create-cluster --cluster-name hello-world --cluster-configuration hello-world.yaml
  * When the cluster creation is complete, JSON describing the cluster will be printed.  This is the output of pcluster list-clusters
  * Repeatedly issue the list-clusters command until the status changes to CREATE_COMPLETE before using the cluster
  * My cluster took longer to create than Bennett's, or so we think.  How long did it take?  Was it because of min 2 workers?  Other reasons?
  * When Bennett tried to start a cluster while Ben's was still starting, it terminated Ben's.  Not clear why - are there limitations, or bugs?
