# Introduction

These pages discuss the tasks one must complete to create and use a virtual compute cluster on a cloud platform.
They do not discuss running a particular application (like I-WRF) in the cluster.
Any examples of performing these tasks on a specific cloud platform will include the cloud provider in the page name.
For some tasks, parallel examples may be shown for different providers.
However, for some tasks the reader may need to translate examples for one cloud provider so that they work with a different provider.

# Overview

The work of creating and using a virtual compute cluster on a cloud platform is broken down here into four parts:
* Provisioning (creating) the virtual cluster
* Configuring the nodes in the virtual cluster
* Running a job on the virtual cluster
* Cleaning up after running a job on the virtual cluster

## Provisioning a virtual cluster

This task involves specifying the characteristics of the virtual cluster you would like to have
and then executing commands that cause the cluster to be created on the cloud platform.
If the cluster is going exist through multiple computing sessions, you may only need to perform some parts of this task once.
However, since costs may accrue for any cluster that exists, even if it is not currently running,
it may be preferable to destroy a cluster after you are done using it.
A new copy of the cluster could then be recreated later from the same specification.

[Provisioning a Cluster on AWS](https://github.com/CornellCAC/iwrf-cloud/wiki/Provisioning-a-Cluster-on-AWS)

## Configuring the virtual cluster nodes

[Configuring a Cluster on AWS](https://github.com/CornellCAC/iwrf-cloud/wiki/Configuring-a-Cluster-on-AWS)

## Running a job on the virtual cluster

[Running a Job on a Cluster](https://github.com/CornellCAC/iwrf-cloud/wiki/Running-a-Job-on-a-Cluster)

## Cleaning up afterwards

[Cleaning Ip a Cluster on AWS](https://github.com/CornellCAC/iwrf-cloud/wiki/Cleaning-Up-a-Cluster-on-AWS)


