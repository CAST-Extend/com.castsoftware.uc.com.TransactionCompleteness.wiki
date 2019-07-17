Welcome to the com.castsoftware.uc.com.TransactionCompleteness wiki!

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)  
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
- [How to use Bat File](#Bat)   
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Bug Fix List](#Bug)
- [Release Notes](#RN)
- [Version](#VR)

## **Introduction**

CAST AIP is a complete solution for measuring an application. It becomes very critical to ensure that the application is configured right, and the analysis results are complete. Validation of Transactions with utmost care is very important for Structural Quality and the Function Point analysis. This kit is an effort to ensure that all the configurations done with respect to transactions are right. This helps in validation of transactions, confirming that the results are complete. Or raises a alarm for more work that needs to be done to ensure tha the Transactions are complete. This is focused on doing the maximum validation in the minimum time as it comes up as a package of results rather than individual doing the individual checks


<a name="situation"></a>
##  In what situation should you install this extension?
This extension should be used compulsorily for every application which will be scanned through CAST AIP. It become more critical when the scope is Function Point. 


<a name="AIPcompatibility"></a>
## CAST AIP compatibility

This extension is tested on 8.3.5

<a name="SupportedDBMS"></a>
## Supported DBMS servers
This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |   

 
<a name="Configuration"></a>
## Configuration instructions
Extension should be downloaded and installed as per standard documentation mentioned here :
https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP

<a name="Operation"></a>
## Operation instructions
Source preparation and analysis configuration instructions
FP supported license key to be used

<a name="Analysis"></a>
### Analysis processing
The extension will work after snapshot level (after all analyzers)

<a name="Checks"></a>
###  Checks to be performed upon analysis
The output will be shown in "Execute" tab of CMS in "Reports and Logs" section with  a link to open the report directly along with the path information.

<a name="expect"></a>
## What results can you expect?

This extension contains a set of queries which will be run against the Schema of an application and the output will be delivered in the form of Excel Workbook. Result of each schema will be delegated to each sheet.

**Focus of this Extension is:**
* Boundary definitions – Entry-End Points
* Configurations
* Smell Test
    * Artifact Coverage Ratio
    * Empty Transaction 
    * TFP/DFP Ratio
* Excluded Data Entities
* Deleted or ignored Transactional Functions
* Deleted or ignored Data Functions
* List of Data Functions
* List of Transactional Functions
* List of Transaction Entry Points that have been merged
* List of Transaction Functions that have been adjusted
* List of empty transaction Functions not ignored or deleted
* List of Data Entity candidates
* List of Data Functions that have been merged
* List of Data Functions that have been adjusted
* List of ignored or deleted Data Functions
* List Transactions reaching Data functions

<a name="Bat"></a>
## How to use Bat File
If we forgot to use the extension during analysis/snapshot time, in that situation we can use the bat tool to get the same output.
Points to check before using bat tool.
1. Bat tool will be available in the same extension which has been downloaded from the CASTEXTEND/Extension Downloader with the name of "castsoftware.uc.TransactionCompleteness".
2. In this folder "onboarding.bat" file available. 
3. Right click and open in notepad++.
4. Provide the required details and then execute it.


<a name="KnownIssues"></a>
## Known issues
* none reported. Please report the issues to tooling team

<a name="Bug"></a>
## Bug Fix List


<a name="Limitations"></a>
## Limitations and potential enhancements
add any if known enhancement

<a name="VR"></a>
## Versions
Version 1.0.2 Added Bat tool file 

<a name="RN"></a>
##  Release Notes
Version 1.0.3 Updated Report name