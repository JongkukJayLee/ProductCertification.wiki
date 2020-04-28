# DinGtinSync


## Overview

GS1 Canada Product Certification (PC) PharmacySync is a ETL (Extract, Transform, Load) batch job to flow pharmaceutical RX (Prescription) DIN (Drug Identification Number) data that has been captured to "Pharma Sync" Input Bucket.

Figure1 shows the Rx DIN data-flow captured to PharmaSync.

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/dingtinsync/d1.jpg)

## Source Code

DinGtinSync source codes exist in Git repository in Azure DevOps.
(https://tfs.gs1ca.org/Products/Product%20Certification/_git/DinGtinSync)

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/dingtinsync/d2.jpg)

00_config.yaml: defines the elements of configuration properties

01_cronjob.yaml: defines Kubernetes "Cron Job" Object

azure-pipelines.yml: defines the building and releasing processes for this application

Dockerfile: defines the containerization process

pom.xml: maven file

GS1 Canada DIN GTIN Sync has been implemented in Spring Batch. In the computer area, batch processing is the running of "jobs that can run without end-user interaction or can be scheduled to run as resources permit."

Below figure shows the "Activity Diagram" of this application, which is generated from dinsync-etl.xml. 

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/dingtinsync/d7.jpg)

## Environment Variables

When we define variable group in Library, we can use it over the application.

In DinGtinSync application, we define "DinGtinSync" variable group library.

Below figure shows the "DinGtinSync" variable group library.

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/dingtinsync/d3.jpg)

Also, this application uses other library group for each staging (QA/UAT/Prod).

Below figure shows each staging libraries: 

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/dingtinsync/d4.jpg)

### Variables

These variables in library is consumed in several configuration files over application such as config.yaml, cronjob.yaml, azure-pipeline.yml, and Dockerfile and so on.

This figure shows the how to use the library variables in the configuration files.

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/dingtinsync/d5.jpg)

### Properties

In the 00_config.yaml, we can define Kubernetes ConfigMap object, which includes the application environment properties. In the traditional way, we defined it in properties files or configuration Java files.

Usually, library variables are replaced in building and deploying time to provide the building and deploying environment.
Config map properties are replaced in running application to provide the environmental values to application.

This figure shows the example of how to use Config Map.

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/dingtinsync/d6.jpg)

## Deployment Configration













