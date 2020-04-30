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







