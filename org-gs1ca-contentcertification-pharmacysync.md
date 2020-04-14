### Overview

GS1 Canada Product Certification (PC) PharmacySync is a batch job to migrate pharmaceutical data from "GTIN DIN Sync" Storge to "Bundle Creation" Storge. Through this process, PC subscribers are able to see pharmaceutical attributes, which are captured in "ProSync" or "Rx DIN", on Product Certification UI. Figure1 shows the data flow from ProSync or Rx DIN to PC user interface.

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/pharmasync1.jpg)

### Business Cases

* Add/Delete/Change attributes/code list for pharmaceutical data on ECCNet

### Application Impact

(1) Add/Delete/Change the mapping configuration of "ProcessConfig.xml" in org-gs1ca-contentcertification-pharmacysync

### Test Steps

(1) Add/Delete/Change attributes or code list on ProSync

* Check if it shows the successful message after changing attributes on ProSync

(2) Run migration inbound manually

* Go to the "QA" VM server (ibm-dbeccnet01)
* Check if vendor who owns GTIN is available before compile time in the D:\NextGen\ItemCentre\Migration-Inbound\resources\

```
ex)
# Chocolate Factory
35551
```

* Run "migration inbound" service manually

* Check if 146 business process ran and attributes are migrated properly

``` sql
select s.DateUpdated, * from eev1_nextgen.dbo.tradeitemkey tk inner join  eev1_nextgen.dbo.TradeItemInBusinessProcess tbp on 
tk.itemid = tbp.itemid   and tbp.BusinessProcessID in ( 146, 176, 32)
inner join eev1_nextgen.dbo.TradeItemDataSnapshot s on tbp.id = s.id
where tk.itemid = 247988
order by s.dateupdated desc 
```

(3) Run GTIN DIN Sync manually

(4) Run PharmaSync

(5) Run BundleCreation

* The batch job will run every 5 minutes.

(6) Request API of Product Certification






