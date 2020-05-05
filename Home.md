_**Revision History**_


| Date     |  Comment  |  Writer | Version |
|----------|:---------:|--------:|--------:|
| 2020-04  |  Initial  | JongkukL|    1.0  |

_**1. Overview**_

GS1 Canada Product Certification (PC) is an application to verify and certify subscriber's products so that data providers can provide the trusted data to the market and data recipients can receive the reliable product information.

_**2. Business Cases**_

GS1 Canada Product Certification has three working streams.




* Working with Brandbank: providers of digital product content including images (https://www.brandbank.com/)

* Working with Pirel: provider of data management solution to help make Canadian companies’ marketing efforts (http://www.pirel.com/en/who-we-are/documents/Pirel-press-release-GS1-en.pdf)

* Working with GDSN: accurate, real-time data sharing and trade item updates among your subscribed trading partners (https://www.gs1.org/services/gdsn)
The pre-condition for Product Certification is to loading data to the GS1 Canada system called “I&V (ECCnet Image and Validation)”( https://www.gs1ca.org/page.asp?intPageID=899).

I&V creates four types of information according to the purposes: planogram, marketing, e-com, nutritional.
Planogram images are low quality images to plan to display on shelf.

Marketing images are high quality images for marketing.

E-Comm images are full plat images including 6 dimensions images.

Nutritional images are front images with NFT (Nutrition Facts Table) and Ingredients.

Product Certification system relates to E-Comm and Nutritional Contents.

Below diagram shows Product Certification’s business cases.

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/prodcert1.jpg)

There are three business cases: 

* GDSN: Register Product Information to Global Data Synchronized Network (GDSN)
* Physical Products Submission: Send Real Products to I&V Montreal Office 
* E-Submission: Send Digital Images to I&V system

**2.1	Registering to GDSN**

Brand Owners can register product data including images to Global Data Synchronized Network (GDSN). GS1 global office provides the register web pages to Member Organization like GS1 Canada. GS1 Canada can provide the access to the register pages to Brand Owners.

Figure2-1 shows the whole workflows. In this session, we will see the first workflow, Register-To-GDSN. Below shows the flow for Register-To-GDSN case.

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/prodcert2.jpg)

① Users can be Brand Owner or GS1 Canada.

② Users register product information including images to Global Data Synchronised Network (GDSN).

③ Data is now in GDSN system. 

④ GDSN system runs scheduler and exports data to E-COM system. 

⑤ Data is now in E-COM system.

⑥ E-COM system loads products data onto PCM in Brandbank.

⑦ Data is now in Brandbank.

⑧ GS1 Canada checks the quality of product information and flows data to Product Certification system.

⑨ Data is now in Product Certification system.

⑩ Users validate/certify product data and changes status.

⑪ World E-COM extracts product data in status ‘activate’.

⑫ World E-COM shows the product data certified in Product Certification system.

⑬ Users can see product information in World E-COM in Brandbank system.


**2.2	Sending Physical Products**

Brand Owners can send real products to I&V team, which is run in GS1 Canada Montreal office. GS1 Canada Montreal office will take pictures of the products and manages the products images and information. They will use the images 4 parts: Planogram, Marketing, E-COM, and Nutritional. E-COM and Nutritional relates to Product Certification system. So, there are two workflows: when product data flows to E-COM system and when product data flows to Nutritional system.
In the figure2-1, blue line shows the flow with the E-COM. In this session, we will see the case of when users send physical products and the information flows to E-COM system.

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/prodcert3.jpg)

① Users can be Brand Owner or GS1 Canada.

② Users send physical E-commerce product to GS1 Canada I&V team.

③ Physical E-commerce Products are now in I&V team in Montreal. 

④ I&V team will take pictures of the products and send the digital product images/attributes to E-COM system. 

⑤ Data is now in E-COM system.

⑥ E-COM system loads products data onto PCM in Brandbank.

⑦ Data is now in Brandbank.

⑧ GS1 Canada checks the quality of product information and flows data to Product Certification system.

⑨ Data is now in Product Certification system.

⑩ Users validate/certify product data and changes status.

⑪ World E-COM extracts product data in status ‘activate’.

⑫ World E-COM shows the product data certified in Product Certification system.

⑬ Users can see product information in World E-COM in Brandbank system.

Another workflow of when physical products are sent to I&V team, is to flow data to Nutritional system.
Figure2-3 shows how to flow nutritional data when users send physical products to I&V team.

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/prodcert4.jpg)

① Users can be Brand Owner or GS1 Canada.

② Users send physical Nutritional product to GS1 Canada I&V team.

③ Physical Nutritional Products are now in I&V team in Montreal. 

④ I&V team will take pictures of the products. 

⑤ I&V checks if the product information is in CRM.

⑥ If not existing in CRM, data flows to Pirel system.

⑦ If existing in CRM, data flows to DAR system

⑧ Data is now in Pirel system.

⑨ Data is now in DAR system.

⑩ Pirel and DAR flow Data to Product Certification.
 
⑪ Data is now in Product Certification system.

⑫ Users validate/certify product data and changes status.

⑬ Users can see product information in World E-COM in Brandbank system.

### _**3. System Architecture**_

GS1 Canada Product Certification’s core technical solution is Spring Batch. The goal of Spring Batch is to provide an open-source batch-oriented framework that effectively addresses the most common needs of batch applications.
 
Figure1-1. Spring Batch Architecture Main Concept

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/prodcert5.jpg)

**3-1. Core Modules**

* Alert Notification: org-gs1ca-contentcertification-alert-notification

* API: org-gs1ca-contentcertification-api

* Bundle Creation: org-gs1ca-contentcertification-bundlecreation

* Business Rules: org-gs1ca-contentcertification-businessrules

* Content Package Model: org-gs1ca-contentcertification-contentpackage-model

* Content Package3: org-gs1ca-contentcertification-contentpackage3

* CP2 ASYNC: org-gs1ca-contentcertification-cp2async

* Extract Product data: org-gs1ca-contentcertification-dataextract-productdata

* Extract Product Summary: org-gs1ca-contentcertification-dataextract-productsummary

* Extract Service Summary: org-gs1ca-contentcertification-dataextract-servicesummary

* Distributable: org-gs1ca-contentcertification-distributable

* Domain: org-gs1ca-contentcertification-domain

* Ecom Sync: org-gs1ca-contentcertification-ecomsync


org-gs1ca-contentcertification-email


































