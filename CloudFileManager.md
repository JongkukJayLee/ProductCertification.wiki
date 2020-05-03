Overview:
---------

>GS1 Canada Product Certificatin CloudFileManager is a microserice applicaton, which upload and download files requested by subscribers. The CloudFileManger provides Rest API services. That means that applications, which have to do the file upload and download operations, can use this CloudFileManager through the APIs.
>
>With the CloudFileManager, GS1 Canada has the single end-point service, which can handle and monitor all requests and responses related files in GS1 Canada IBM Cloud Kubernetes envrionment.

This service is written with Java SpringBoot and is deployed on GS1 Canada IBM Cloud Kubernetes as a HTTP server. 

This figure shows the system diagram of CloudFileManager.

![cfm1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/cloudfilemanager/cfm1.jpg)

Definition of the working files
-------------------------------

__src/main/resources/application.properties__

* A configration file where we can set the maximum upload file size, request size, and a file upload/download directory

__org.gs1ca.cloudfilemanagerapi.service.FileStorageProperties.java__

* With @ConfigurationProperties annotation, we can automatically bind the properties defined in the application.properties file to a POJO class

__org.gs1ca.cloudfilemanagerapi.CloudfilemanagerApiApplication__

* With @EnableConfigurationProperties annotation, application can load and use the property values where are in application.properties

__org.gs1ca.cloudfilemanagerapi.controller.FileManagerController__

* This class is a controller, which is written the REST APIs for uploading and downloading files, uses FileStorageService for storing files in the file system and retrieving them. It returns a payload of type UploadFileResponse after the upload is completed. 

* This has 3 essential methods:

  * uploadFile: upload a sigle file requested
  
  * uploadMultipleFiles: upload mutiple files requested
  
  * downloadFile: download a sigle file request




