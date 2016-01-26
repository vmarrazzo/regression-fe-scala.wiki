#### Welcome to the regression-fe-scala wiki!

In these pages will be described information about this application grouping them for topic :

* Usage scenarios
* Requirements
* Developing

The application is a tool for web test automation based mainly on :

* Selenium for web testing
* Apache POI for documentation handling
* Akka for concurrent execution

#### Goals
The application has the goals :
* simplify regression test on front-end 
* reading input test case from MS Excel 2007 workbook (IN) 
* writing output test result into MS Excel 2007 workbook (OUT)
* launching more browser instances to parallel verification

Tests executed into regression are quite simple and they wait complete page loading before :
* verify presence of [XPath](http://toolsqa.com/selenium-webdriver/choosing-effective-xpath/) described component
* verify that page source contains a piece of text

#### IN
The IN document contains the regression set to be launched many times and in general its content is slowly variable in time. One row contains one test described by testing url and testing rule.

#### OUT
The OUT document will contains the regression outcome based on single scheduled iteration. One row contains if expected component/text was discovered into related testing url. This document is frequently changing so application save it tracking execution time to improve tracking.

#### Local/Remote execution
The application is based on Selenium and can execute test cases both local machine browser and via Selenium Grid (enabling via command line option). The SG is a service on which leans execution so its configuration is out-of-scope.