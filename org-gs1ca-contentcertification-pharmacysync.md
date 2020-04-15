### Overview

GS1 Canada Product Certification (PC) PharmacySync is a batch job to migrate pharmaceutical data from "GTIN DIN Sync" Storge to "Bundle Creation" Storge. Through this process, PC subscribers are able to see pharmaceutical attributes, which are captured in "ProSync" or "Rx DIN", on Product Certification UI. Figure1 shows the data flow from ProSync or Rx DIN to PC user interface.

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/pharmasync1.jpg)

### Business Cases

* Add/Delete/Change attributes/code list for pharmaceutical data on ECCNet

### Application Impact

(1) Add/Delete/Change the mapping configuration of "ProcessConfig.xml" in org-gs1ca-contentcertification-pharmacysync

* Find Attributes in attribute guide

**Product Certification 3.0 Attribute Guide(v4)**:
https://gs1ca.sharepoint.com/:x:/r/sites/SET2-CertificationandValidation/_layouts/15/Doc.aspx?sourcedoc=%7B637E9D31-F938-42EE-8D41-1E09ABE17662%7D&file=Product%20Certification%203.0%20Attribute%20Guide(v4)%20-%20Editable.xlsx&action=default&mobileredirect=true

**Pharama_Product Certification 3.0 Attribute Guide_9.0**:
https://gs1ca.sharepoint.com/:x:/s/SET2-CertificationandValidation/EUM8hXLpvnZOp9my6aiBp6oB_XrBBlgiHFCdslCcxEeQtw?e=HPlUpX

Check Metadata: 

``` sql
select * from M_Attribute where englishName like '%WHMIS%'

select * from M_Attribute where englishName like '%Packaging Form%’

select * from businessProcessField where fid in ( '2210', 'ECC_IandV_PackagingForm' ) and BusinessProcessId in (146, 174) 

select * from businessProcessField where fid in ( '6590', '6595' ) and BusinessProcessId in (146, 174)
```

* Add attribute codes in ProcessConfig.xml

```
Packaging Form	ECC_IandV_PackagingFormForm	2210
WHMIS	6595	                                6590

```

* Check/Add Codes in M_Attribute and BusinessProcessField Table in NextGen DB

```
insert into businessProcessField (BusinessProcessID, FID) values (174, '6595');

insert into businessProcessField (BusinessProcessID, FID) values (174, 'ECC_IandV_PackagingForm');
```


### Test Steps

Pre-Condition: 

- Prepare Pharma GTIN: 987643276422

(1) Add/Delete/Change attributes or code list on ProSync

* Check if it shows the successful message after changing attributes on ProSync (https://prosyncqa.gs1ca.org/eev3/ss/servlet/Home/)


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

(3) Run GTIN DIN Sync manually

(4) Run PharmaSync

(5) Run BundleCreation

* The batch job will run every 5 minutes.

``` sql
select s.DateUpdated, * from eev1_nextgen.dbo.tradeitemkey tk inner join  eev1_nextgen.dbo.TradeItemInBusinessProcess tbp on 
tk.itemid = tbp.itemid   and tbp.BusinessProcessID in ( 146, 180, 174, 32)
inner join eev1_nextgen.dbo.TradeItemDataSnapshot s on tbp.id = s.id
where tk.itemid = 247988
order by s.dateupdated desc 
```

(6) Request API of Product Certification






