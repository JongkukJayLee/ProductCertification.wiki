## Overview: 

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/productdataextract/pde1.jpg)

>GS1 Canada Product Certification Product Data Extract is an application to extract a report file of product data when subscribers request product data on the MyGS1 website. The extracted report is stored in the IBM Cloud persistent storage named “contentcertification”, and the application sent the subscribers an email with the link of the report file in the storage. Finally, the subscribers can download the report file by clicking the link in the email.

When the subscribers downloads the report file, the endpoint of the link points “CloudFileManager” application, which has roles to receive the client’s requests and upload/download files.

## Source Code

__This__ diagram shows the process-flow of extracting/downloading reports.

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/productdataextract/pde2.jpg)

We can start this application by issuing : "Java -jar <jar filename> start" in command line.

```java
ProductDataExtractProcess.java

call main()
call process.start() 
call ProductDataExtractor.executeExtraction()
```

① Subscribers request the product data report in MyGS1 Website after loggin on. The request information will be stored with "IN_PROGRESS" status in ProductDataReportRequest table in EEV1_ContentCertification DB.

② ProductDataExtract application will loop and search the "IN_PROGRESS" status rows every 5 seconds.

``` java
ProductDataExtractor.java

call productDataService.findByStatus(RequestStatus.NEW)

for(ProductDataRequest request: requests){
    
    call initConfiguration(request.getCertificationType());
    
    call executeExtractRequest(request);
}

call buildDataExtractContext(request)

    DataExtractContext extractContext = buildDataExtractContext(request);
    ExtractProgress progress = new ExtractProgress(request, extractContext);
    
    // extract data
    call executeExtraction(request,extractContext, progress); -->
    
    progress.end(completed);

```

③ If there are the "IN_PROGRESS" status rows, it will do the nested loop. If there is no next row, then it escapes the loop.
``` java

totalCandidates = getCandidateCount()

pageSize = (int) (totalCandidates>MAX_ROWS?MAX_ROWS:totalCandidates);

while(totalCandidates > nextRow) {

    candidateList = getCandidates ();

    call processCandidates(candidateList, 
             request.getContents(), 
             extractContext,
             certificationType, 
             includeMultipleNutritionSetsNComponents);
    page++;
    nextRow = page * pageSize;
}
```
④ It extracts product data for a request row.
``` java

if(type.equals(CertificationType.Pharmaceutical)){
    productDataMap = pharmaceuticalService.processCandidates();
else
    productDataMap =  nutritionService.processCandidates()

call writer.write(productDataMap);
```
⑤ It generates an excel with the extracted product data.

ProductDataWorkBookWriter.java

```java
setProductDataMap(productDataMap);
call write();

// write Data to excel sheet and compress it to zip file
// English and French
write() {

    this.wb.write(this.outputStream);

}
```
⑥ It creates the zip file with the excel file.

⑦ It changes the request Status to "COMPLETED", and the transition will go to ③.

Maintenance Process:

See user story: 


![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/productdataextract/pde3.jpg)

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/productdataextract/pde4.jpg)

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/productdataextract/pde5.jpg)

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/productdataextract/pde6.jpg)

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/productdataextract/pde7.jpg)

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/productdataextract/pde8.jpg)

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/productdataextract/pde9.jpg)

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/productdataextract/pde10.jpg)

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/productdataextract/pde11.jpg)

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/productdataextract/pde12.jpg)

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/productdataextract/pde13.jpg)

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/productdataextract/pde14.jpg)

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/productdataextract/pde15.jpg)

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/productdataextract/pde16.jpg)

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/productdataextract/pde17.jpg)

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/productdataextract/pde18.jpg)

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/productdataextract/pde19.jpg)

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/productdataextract/pde20.jpg)

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/productdataextract/pde21.jpg)

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/productdataextract/pde22.jpg)













