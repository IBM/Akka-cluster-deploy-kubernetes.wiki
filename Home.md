## Short Name
 Deploy Akka Clusters on Kubernetes
##  Short Description
 Akka clusters are elastic & decentralized. Kubernetes clusters are also elastic. How to utilize Kubernetes for Akka's benefit?
## Offering Type
Cloud
## Introduction
Akka Cluster is a fault-tolerant peer-to-peer cluster membership service. Kubernetes provides several features that are a great fit for running applications built with Akka Cluster. This code pattern will cover how to take your Akka Cluster application and configure it to run on top of Kubernetes, taking advantage of its many standard features.
## Author
[Andy Shi](https://developer.ibm.com/code/advocates/andyshi/)
## Code: 
[https://github.com/IBM/Akka-cluster-deploy-kubernetes](https://github.com/IBM/Akka-cluster-deploy-kubernetes)
## Demo

## Video

## Overview
In this code pattern, we will take an scala Akka application and deploy it to Kubernetes cluster. We will walk step by step of the process. During which we will also discuss the challenges in deploying Akka to Kubernetes and the solution to that. Also we will show how Kubernetes can manage Akka cluster scale.  

## Flow
![test](https://github.com/IBM/Akka-cluster-deploy-kubernetes/blob/master/Akka.png)

1. Add tools to the the Docker base image   
2. Use sbt to build the sample app into docker image   
3. Push the docker image to a docker repository
4. Deploy the Akka cluster on Kubernetes with `statfulset`
5. Try out the scaling of Akka cluster

## Technologies
* Containers: Virtual software objects that include all the elements that an app needs to run. 
* Container Orchestration: Automating the deployment, scaling and management of containerized applications. 

## Components
* Kubernetes Cluster: Create and manage your own cloud infrastructure and use Kubernetes as your container orchestration engine. 

## Blogs
[Deploy Akka cluster on Kubernetes](http://developer.ibm.com/code/?p=29423&preview=1&_ppp=71e65cf590)
## References
   

