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
    DataExtractContext **extractContext **= buildDataExtractContext(request);
    ExtractProgress **progress **= new ExtractProgress(request, extractContext);
    boolean completed = executeExtraction(**request,extractContext, progress**);
    progress.end(completed);
```

