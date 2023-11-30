## Introduction

This page discusses the steps to log in to an automatically created Amazon Web Services (AWS) instance
through the AWS web console using its [CloudShell](https://aws.amazon.com/cloudshell/) functionality.
After logging in to a CloudShell, you can Create a [ParallelCluster](https://aws.amazon.com/hpc/parallelcluster) virtual HPC cluster.
This description assumes that you have an AWS account and user login.

## Logging in to the AWS Console

Begin by logging in to the [AWS web console](https://console.aws.amazon.com/) with your AWS account and username information.
The AWS Console is a vast interface to the many facets of the AWS cloud platform,
and this page only discusses those parts that are relevant to using CloudShell.

It is important that you select the region in which you would like to create your instances before starting a CloudShell.
The CloudShell will be created in the selected region, and the ParallelCluster created from the CloudShell
will also be in that region.
Make your selection using the dropdown in the upper right corner of the Console.

## Open an AWS CloudShell

A CloudShell can be opened from many places in the AWS Console, but the most consistently available location
is an icon on the right side of the taskbar that looks like a prompt `>_`.
This same icon may appear in your "Recently visited" list.

After clicking CloudShell, a resizable and closeable terminal display will overlay your console.
It will take a minute for your CloudShell to be provisioned in the selected region,
after which a prompt will appear in the terminal display.
If you attempt to open a CloudShell in this same region in another web browser tab or window,
the first CloudShell terminal will be disconnected and you will be reconnected to the same shell in the new browser location.

A distinct CloudShell instance will be provisioned for each user in an account.
The disk contents of your CloudShell will persist between sessions.
CloudShells created in different regions are distinct from each other and do not share disk contents.
To learn more about the features of CloudShell,
visit [Getting started with AWS CloudShell](https://docs.aws.amazon.com/cloudshell/latest/userguide/getting-started.html).

_TBD: What IAM permissions are required to run CloudShell?_

