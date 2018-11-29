Welcome to the com.castsoftware.com.uc.security.custom.rules wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Introduction
This extension brings custom Quality Rules for JEE security assessments.

# Content

* **0-documentation** : implementation documentation
* **Configuration** : MAv2 metrics
* **InstallScripts** : metric tree, SQL proc for custom rules.             


# CAST AIP compatibility

All AIP versions **AIP 7.3.4 to 8.2.x** are supported.    
Since **AIP 8.3.x**, the extension still work, but 2 quality rules have been included (using Dataflow technology or AST) in the standard JEE quality model. The later will bring more accurate results than the custom quality rules.    
Use the custom extension for the 2 remaining rules, and rely on the standard rules when exist.

| Rule CWE reference   | available in AIP as Product| Comment |
| ---------------------|------------------------------|:------- |
| CWE-798 hardcoded credential | ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png) (since 8.3.0/JEE 1.0.0) | Using Dataflow |
| CWE-326 Inadequate Encryption Strength | ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png) (since JEE 1.0.4)       | Avoid using weak encryption algorithm as DES and triple DES  |
| CWE-326 Inadequate Encryption Strength | ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png) (since JEE Technology Rules 1.0.0-alpha1)       | Avoid using risky cryptographic hash (JEE)  |
| Avoid Improper Restriction of XML External Entity Reference (XXE) vulnerabilities (CWE-611) | ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png) (since JEE Technology Rules 1.1.0-alpha1)       | 4 rules |


# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)    | 

# Installation instructions
Normal process apply : deploy to Extensions folder, and Manage Extension.
Select **Custom rules for JEE Security assessments**, with appropriate version.

# Operation instructions
Proceed with a normal JEE analysis.
Java methods with violations will have a number of properties that can be checked in Enlighten (F12).

# What results can you expect?

## Additional rules related to security

All 4 custom rules are contributing to Technical Criteria, **Secure Coding - API abuses**.

| Quality rule name       | Weight | Critical |
| ------------------------|:------:|:--------:|
| Avoid Improper Restriction of XML External Entity Reference  (XXE) vulnerabilities (CWE-611)| 9| Yes |
| Avoid Use of Hard-coded Credentials (CWE-798)| 9| Yes |
| Avoid Use of Socket, ClassLoader or Thread Classes (CWE-246, CWE-578, CWE-362)| 9| Yes |
| Avoid Use of Weak Encryption Algorithms (CWE-326)| 9| Yes |


# Limitations & evolutions

## Limitations

Potential limitation in violation detection are described in the corresponding implementation documents.   
Avoid Use of Hard-coded Credentials (CWE-798) has a specific implementation, that maybe likely trigger lot of False+ and False- in the results, because search for UserID is defined with specific customer guidelines (more or less: [A-Za-z][A-Za-z0-9][0-9]{5}).

## Evolution - bookmarks

Replacing the MAv2 regexp by an SDK extension, at application level, will help:
- better control the violation
- set bookmarks on the offending line of code, so that the Dashboard user can locate the violation.

## Evolution - addition of other technologies

Other languages like C# and VB.NET could benefit from these quality rules.
A specific adaptation must be made however, including a proper study.   
For CWE-611, see OWASP [XXE Prevention Cheat Sheet](https://www.owasp.org/index.php/XML_External_Entity_(XXE)_Prevention_Cheat_Sheet#.NET)

Some of these evolutions are available in sibling extension **com.castsoftware.uc.cwe/1.0.1**.     
However, the later is packaged with detail procedures for Oracle only (need some work to migrate to pl/pgSQL).     

# Versions

## Version 2.1.0 Release Notes
* Initial package, based on MAv2 metrics.
* removed, due to issue in .pck file (leading to a problem in Servman - Incorrect module configuration: File **/common/diag/set_local.sql does not exist)

## Version 2.1.1 Release Notes
* Fixed above issue in .pck file

## Version 2.2.0 Release Notes
* Rename SQL procedure for detail procedure, to align with metric tree. This will fix QR CWE-611.     
* Move to Master Files instead of Excel workbook !!!XLS2XML_MetricTree_SecurityCustomDiag.xls

## Version 2.2.1 Release Notes
* Add **Languages** subfolder for MAv2 config file. This will fix all QRs when metrics are not computed.    

Upside:     
* Rename rule **Avoid Use of Hard-coded Credentials (CWE-798)** to better cope with inner behavior.     
