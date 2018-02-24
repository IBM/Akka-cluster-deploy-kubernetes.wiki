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
Recently, more and more developers are trying out Akka. Before using any frameworks like Play and Lagom, most people normally start with the built-in Actor system. Due to different design perspectives, it is not that straightforward to deploy an Akka cluster on Kubernetes.   
In this code pattern, we will walk through the steps to deploy an Akka cluster on Kubernetes. During which we will also discuss the challenges in deploying Akka to Kubernetes and the solution to that. In the end we will showcase how Kubernetes can seamlessly manage Akka cluster scaling with built in Akka functionalities.

## Flow
![flow](https://media.github.ibm.com/user/1650/files/3ad7cfd0-161b-11e8-9f5e-3324668e4739)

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
## Links
[IBM Container Service](https://www.ibm.com/cloud/container-service)  
[Akka](https://akka.io/)   
[Lightbend](https://www.lightbend.com/)   
[Kubernetes](https://kubernetes.io/) 
   

