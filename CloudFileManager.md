Overview:
---------

>GS1 Canada Product Certificatin CloudFileManager is a microserice applicaton, which upload and download files requested by subscribers. The CloudFileManger provides Rest API services. That means that applications, which have to do the file upload and download operations, can use this CloudFileManager through the APIs.
>
>With the CloudFileManager, GS1 Canada has the single end-point service, which can handle and monitor all requests and responses related files in GS1 Canada IBM Cloud Kubernetes envrionment.

This service is written with Java SpringBoot and is deployed on GS1 Canada IBM Cloud Kubernetes as a HTTP server. 

This figure shows the system diagram of CloudFileManager.

![cfm1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/cloudfilemanager/cfm1.jpg)

Class and Method Definition
---------------------------

__src/main/resources/application.properties__

* This class is a configuration file where we can set the maximum upload file size, request size, and a file upload/download working directory

__org.gs1ca.cloudfilemanagerapi.CloudfilemanagerApiApplication__

* This is a start application, which with @EnableConfigurationProperties annotation, loads and uses the property values where are in application.properties.

__org.gs1ca.cloudfilemanagerapi.controller.FileManagerController__

* This class is a controller, which is written the REST APIs for uploading and downloading files, uses FileStorageService for storing files in the file system and retrieving them. It returns a payload of type UploadFileResponse after the upload is completed. 

* This has essential methods:

  * uploadFile: this method uploads a single file requested
  
  * uploadMultipleFiles: this method uploads multiple files requested
  
  * getDownloadFile: this method downloads a single file requested for product report.

  * productDataReports: this method is to download a single file requested for product report. (it will be deprecated)

  * productDataReportSummary: this method is to download a single file requested for product report. (it will be deprecated)

__org.gs1ca.cloudfilemanagerapi.service.FileStorageProperties.java__

* This class is a property binder, which with @ConfigurationProperties annotation, automatically binds the properties defined in the application.properties file to a POJO class. In this application, it is used to get work directory (getWorkingDir(): work directory + parent directory, which is defined in the properties file).

__org.gs1ca.cloudfilemanagerapi.service.UploadFileResponse__

* This class is a model class that returns the response from the /uploadFile and /uploadMultipleFiles in FileManagerController.

__org.gs1ca.cloudfilemanagerapi.service.UploadFileResponse.FileStorageService__

* This class is a service for storing files in the file system and retrieving them. 

__org.gs1ca.cloudfilemanagerapi.exception.FileStorageException__

* This class throws an exception when an unexpected situation occurs while storing a file in the file system.

__org.gs1ca.cloudfilemanagerapi.exception.CFMFileNotFoundException__

* This class throws an exception when a file that the user is trying to download is not found.

Operation Definition (Restful API)
------------------------------

The purpose of this section is to provide the testing examples to help client implement this APIs.

__Post file__

This endpoint is to upload a local file requested by subscribers to a specific persistent storage in IBM Cloud.

@param	workDir	String	work directory like product_data_reports 

@param	file	MultipartFile	uploading file

![cfm1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/cloudfilemanager/cfm2.jpg)

__Get file__

This endpoint is to download a single file requested by subscribers from a specific persistent storage in IBM Cloud.

@param	workDir		String	work directory like product_data_reports 

@param	fileName	String	working file name

![cfm1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/cloudfilemanager/cfm3.jpg)

__Get product_data_reports__

This endpoint is to download a product data report file requested by subscribers from a specific persistent storage in IBM Cloud. (It will be deprecated)

@param	requestId	String	request id in ProductDataReportRequest table

@param	fileName	String	working file name

![cfm1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/cloudfilemanager/cfm4.jpg)

__Get product_summary_reports__

This endpoint is to download a product data report file requested by subscribers from a specific persistent storage in IBM Cloud. (It will be deprecated)

@param	requestId	String	request id in ProductDataReportRequest table

@param	fileName	String	working file name

![cfm1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/cloudfilemanager/cfm5.jpg)

Restful API Test
----------------

In this section, we will see how to test above APIs from client sides using Postman software.

__Pre-Condition__: The repository must be create in IBM Cloud as a persistent storage. CloudFileManager mounts the persistent directory in Kubernetes deployment yaml.

__Put file__: Client points the directory (product_data_reports or product_summary_reports) where is stored the request file in IBM Cloud and attaches the test file (test.txt). After clicking the "Send" button and getting the response object, we can see the file in the physical directory that client points when uploading.

![cfm1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/cloudfilemanager/cfm6.jpg)

In the same way, we can upload a file in "product_summary_reports" by pointing the directory as a path variable in URL.

![cfm1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/cloudfilemanager/cfm7.jpg)

__Get file__: Client points the directory (product_data_reports or product_summary_reports) where stores files that client want to download in IBM Cloud and adds the test file (test.txt or test-summary.txt). After clicking the "Send" button.  we can see the file downloaded.

![cfm1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/cloudfilemanager/cfm8.jpg)

__Get product_data_reports__ and __product_summary_reports__: these endpoints provide the way to download files from product_data_reports and product_summary_reports directories in IBM Cloud. However, those are implemented for following the legacy URI pattern as a backup preparation. So, those will be replaced with 'file' endpoint and will be deprecated.

![cfm1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/cloudfilemanager/cfm9.jpg)





























