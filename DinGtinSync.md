# DinGtinSync


## Overview

GS1 Canada Product Certification (PC) PharmacySync is a ETL (Extract, Transform, Load) batch job to flow pharmaceutical RX (Prescription) DIN (Drug Identification Number) data that has been captured to "Pharma Sync" Input Bucket.

Figure1 shows the Rx DIN data-flow captured to PharmaSync.

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/dingtinsync/d1.jpg)

## Source Code

DinGtinSync source codes exist in https://tfs.gs1ca.org/Products/Product%20Certification/_git/DinGtinSync.

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/dingtinsync/d2.jpg)

00_config.yaml: defines the elements of configuration properties

01_cronjob.yaml: defines Kubernetes "Cron Job" Object

azure-pipelines.yml: defines the building and releasing processes for this application

Dockerfile: defines the containerization process

pom.xml: maven file








 


 

 

## Deployment Configration


## Environment Variables

### Variables

### Properties



