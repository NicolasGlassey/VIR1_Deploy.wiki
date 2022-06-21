## Introduction

## About
This project was realized with Visual Studio Code, no particular extension is required.

### Library
In this project we based our work on the [@aws-sdk/client-ec2](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/clients/client-ec2/index.html#aws-sdkclient-ec2) library.

## Historic

### Sprint 1
The goal of this sprint was to achieve: 
- IgwHelper:  Create, Delete
- VpcHelper:  Create, Delete
- Attach and Detach VPC and IGW to each other.

### Sprint 2
The goal of this sprint was to achieve :
- RouteTableHelper: Create, Delete, Exists, Associate, Disassociate => Manage exception (not find, already exists)
- SubnetHelper    : Create, Delete, => Manage exception (not find, already exists)

## Decisions

### Not using AWS id
It is a conscious choice to not explicitly use AWS identifiers. We don't have any instance classes for our objects but Helpers. That's why we only used object's name as parameters. No matter if it makes us perform multiple findId. 

### Create methods 
We deliberated and decided to not return any id (see the previous point). 

### Library 
We initially relied on an earlier version of [EC2 Client (2016 version)](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/EC2.html). During the project we had to make the necessary changes.

## Diagrams

## Class diagram
![class_diagram](https://github.com/CyrilGoldenschue/VIR1_Deploy/blob/develop/doc/class_digram.png)

## Sequence diagram
![sequence_diagram](https://github.com/CyrilGoldenschue/VIR1_Deploy/blob/develop/doc/sequence_diagram.png)

## Generate documentation

The project was commented with [jsdoc](https://jsdoc.app/) standard.

Execute this following command to generate the documentation from `/src` directory
> This command will generate documentation at `src/documentation` directory.

```
npm run doc
```