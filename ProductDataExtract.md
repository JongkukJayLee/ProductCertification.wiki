## Overview: 

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/productdataextract/pde1.jpg)

>GS1 Canada Product Certification Product Data Extract is an application to extract a report file of product data when subscribers request product data on the MyGS1 website. The extracted report is stored in the IBM Cloud persistent storage named “contentcertification”, and the application sent the subscribers an email with the link of the report file in the storage. Finally, the subscribers can download the report file by clicking the link in the email.

When the subscribers downloads the report file, the endpoint of the link points “CloudFileManager” application, which has roles to receive the client’s requests and upload/download files.

This diagram shows the process-flow of extracting/downloading reports.

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/productdataextract/pde2.jpg)


① 
② 
③ 
④ 
⑤ 
⑥ 
⑦ 

Process transition:

ProductDataExtractProcess.java

Java -jar <jar filename> start

call main() --> 

call process.start() --> 

call ProductDataExtractor.executeExtraction()

ProductDataExtractor.java

call productDataService.**findByStatus**(RequestStatus.NEW)

``` java

for(ProductDataRequest request: requests){
    
    call initConfiguration(request.getCertificationType());
    
    call executeExtractRequest(request);
}

```

call buildDataExtractContext(request)

``` java
    DataExtractContext extractContext = buildDataExtractContext(request);
    ExtractProgress progress = new ExtractProgress(request, extractContext);
    
    // extract data
    call executeExtraction(request,extractContext, progress); -->
    
    progress.end(completed);
```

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

``` java

if(type.equals(CertificationType.Pharmaceutical)){
    productDataMap = pharmaceuticalService.processCandidates();
else
    productDataMap =  nutritionService.processCandidates()

call writer.write(productDataMap);
```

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







