**Note: This content has not yet been completed or fully arranged and formatted!**

## Introduction

A virtual HPC cluster can be created on a cloud platform by creating some instances
(one manager and several worker nodes), then configuring them to provide
job control functionality with [SLURM](https://slurm.schedmd.com/).
Amazon Web Services (AWS) provides some assistance with this task through their
[ParallelCluster](https://aws.amazon.com/hpc/parallelcluster/) management tool.
This page describes how to:
* Prepare an instance for using ParallelCluster.
* Configure and create a virtual cluster using ParallelCluster.
* Test the virtual cluster.

## Prepare the AWS Instance

These instructions assume you have created and logged in to an AWS instance.
The easiest way to do this if [through the AWS Console's CloudShell feature](https://github.com/CornellCAC/iwrf-cloud/wiki/Login-to-an-AWS-Instance-with-CloudShell).
The steps in this section need only been performed once, after which any number of ParallelClusters can be created.
The two preparation tasks are:
* Create and import an SSH key
* Install the AWS ParallelCluster software

### Create and import an SSH key

An SSH key pair must be stored with your AWS account and included in the ParallelCluster configuration
in order for you to log in to the cluster's head node.
Initial login with a password is not allowed.
The steps below will create a new key pair in AWS EC2 through the web console,
but alternative creation methods will also work.
For information about AWS EC2 key pairs, see [their documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html).

* Visit the console's [EC2 dashboard](https://us-east-1.console.aws.amazon.com/ec2/home) and
click on "Key pairs" in the Resources panel at the top or under Network & Security in the panel on the left.
* Click the "Create key pair" button in the upper right (note that existing key pairs can be imported in the Actions dropdown).
* When the "Create key pair" view appears, enter a suitable name for the key (avoiding spaces in the name),
select ".pem" as the download format, and click "Create key pair".
* The private key will automatically be downloaded to your browser's default download location
in a file having the name you provided.

The key file must now be imported into your CloudShell and prepared for use:
* In CloudShell, open the Actions menu (upper right) and select "Upload file", then browse to your private key file.
The uploaded file will be placed in the home directory.
* For OpenSSH to accept the file when logging in to the head node, you must restrict its permissions
so that only the owner can read or write it.  In the CloudShell, issue a command like:
`chmod 600 keyfile.pem`

### Install AWS ParallelCluster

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

