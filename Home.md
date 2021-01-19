Welcome to the com.castsoftware.uc.webspheretx wiki!

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. <br/>Please consider all necessary steps to validate and to test the Extension in your environment before using it in production. The extension is published under GNU LGPL v3 open source license.

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [AIP compatibility](#Console)
- [Supported DBMS servers](#SupportedDBMS)
- [Use Cases](#Use)
- [Configuration instructions](#Configuration)
- [Dependency](#Dependency)
- [Operation instructions](#Operation)  
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RN)

## **Introduction**

This extension provides support for WTX(WebSphere Transformation Extender) Technology. This extension will create links between MTT files, Maps, Output Files, MCD files & Database objects.

<a name="situation"></a>
##  In what situation should you install this extension?
If application contains WTX (you have MTT, MMS,MCD & MDQ Files in source code)  and want to view these object types and their links. Use this extension with IBM conversion utility.

<a name="Console"></a>
## AIP Console compatibility
This extension has been tested with CAST AIP 8.3.16


<a name="SupportedDBMS"></a>
## Supported DBMS servers
This extension is compatible with the following DBMS servers (hosting the triplet):

| CAST AIP release       | CSS 2.0 or 3.0 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  | ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)

<a name="Use"></a>
## Use cases
This extension provides the following support:
* Knowledge Discovery : a green tick indicates that Impact Analysis within Enlighten is supported, as far as links accuracy permits
* Function Points (transactions): a green tick indicates that OMG Function Point counting and Transaction Risk Index are supported
* Sizing: a green tick indicates that the quality model can measure technical sizes
* Quality: a green tick indicates that a minimum set of Quality Rules exists

| Knowledge Discovery      | FP count | Sizing | Quality |
| -----------------------|:----:|:------:|:--------: |
| ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  | ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)


<a name="Configuration"></a>
## Download, installation and configuration instructions
Follow the instructions available at
https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP to download and install the extension. No configuration is required. The analysis automatically executes the extension.

<a name="Dependency"></a>
## Dependency
## IBM WebSphere TX versions compatibility
Following IBM binary to xml conversion utility required

* IBM WebSphere Transformation Extender 8.4.1 mexport utility

* IBM WebSphere Transformation Extender 8.4.1 texport utility

<table class="wrapped">
      <tbody>
        <tr>
          <th>WTX Version</th>
          <th>Supported</th>
        </tr>
        <tr>
          <td colspan="1">
            8.4.1
          </td>
          <td colspan="1">Yes</td>
        </tr>
       <tr>
          <td colspan="1">
            9.0.0
          </td>
          <td colspan="1">Not Encountered</td>
        </tr>
       <tr>
          <td colspan="1">
            10.0.0
          </td>
          <td colspan="1">Not Encountered</td>
        </tr>
      <tr>
          <td colspan="1">
            10.0.1
          </td>
          <td colspan="1">Not Encountered</td>
        </tr>
  </tbody>
    </table>
<a name="Operation"></a>
## Operation instructions
This extension requires a license key allowing the function points counting to be entered and registered in the CAST Analysis and Dashboard services.  

Configuration is possible thanks to `wtxpath.cfg` file is also available in the same folder in which path has been set for example WTX installer path, target path, log path and application name variable. We can update the value according to the environment. Please do not delete this it will impact or raise an error during snapshot.
    
<a name="expect"></a>
## What results can you expect?
Once the analysis/snapshot generation has completed, The following objects and links between them will be displayed in CAST Enlighten.

<table class="wrapped">
      <tbody>
        <tr>
          <th>SNo</th>
          <th>Description</th>
        </tr>
        <tr>
          <td colspan="1">
            1
          </td>
          <td colspan="1">WTX_ITEM</td>
        </tr>
        <tr>
          <td>
            2
          </td>
          <td colspan="1"> WTX_MTTFile
          </td>
        </tr>
        <tr>
          <td colspan="1">
            3
          </td>
          <td colspan="1">WTX_MMSFile</td>
        </tr>
        <tr>
          <td colspan="1">
            4
          </td>
          <td colspan="1">WTX_Group</td>
        </tr>
        <tr>
          <td colspan="1">5 </td>
          <td colspan="1">WTX_MAP</td>
        </tr>
		<tr>
          <td colspan="1"> 6</td>
          <td colspan="1">WTX_InputFileSource</td>
        </tr>
		<tr>
          <td colspan="1">7 </td>
          <td colspan="1">WTX_InputDBSource</td>
        </tr>
		<tr>
          <td colspan="1">8 </td>
          <td colspan="1">WTX_MMS_MDQ</td>
        </tr>
	<tr>
          <td colspan="1">9 </td>
          <td colspan="1">WTX_OutPut_FileTarget</td>
        </tr>
         <tr>
          <td colspan="1">10 </td>
          <td colspan="1">WTX_ShellComand</td>
        </tr>
        <tr>
          <td colspan="1">11 </td>
          <td colspan="1">WTX_MDQDatabase</td>
        </tr>
         <tr>
          <td colspan="1">12 </td>
          <td colspan="1">WTX_InputFIle</td>
        </tr>
         <tr>
          <td colspan="1">13 </td>
          <td colspan="1">WTX_OutFIle</td>
        </tr>
         <tr>
          <td colspan="1">14 </td>
          <td colspan="1">WTX_TypeTree</td>
         </tr>
          <tr>
          <td colspan="1">15 </td>
          <td colspan="1">WTX_MCDFile</td>
        </tr>
          <tr>
          <td colspan="1">16 </td>
          <td colspan="1">WTX_MCD_MMS</td>
        </tr>
         <tr>
          <td colspan="1">17 </td>
          <td colspan="1">WTX_MMSTable</td>
        </tr>
         <tr>
          <td colspan="1">18 </td>
          <td colspan="1">WTX_MDQFile</td>
        </tr>
        <tr>
          <td colspan="1">19 </td>
          <td colspan="1">WTX_MDQ_Table</td>
        </tr>
         <tr>
          <td colspan="1">20 </td>
          <td colspan="1">WTX_MDQ_Proc</td>
        </tr>
        <tr>
          <td colspan="1">21 </td>
          <td colspan="1">WTX_MDQ_QUERY</td>
        </tr>
        <tr>
          <td colspan="1">22 </td>
          <td colspan="1">WTX_BATFIle</td>
        </tr>
         <tr>
          <td colspan="1">23 </td>
          <td colspan="1"> WTX_OutputBAT_Target</td>
        </tr>
      </tbody>
    </table>





Links:

![Link1](https://user-images.githubusercontent.com/29142794/102070774-96399400-3e25-11eb-8a42-425ff92f3d0c.JPG)


![Link2](https://user-images.githubusercontent.com/29142794/102071041-f29cb380-3e25-11eb-9aaa-4d6c09c9f42f.JPG)



<a name="KnownIssues"></a>
## Known issues
- None

<a name="Limitations"></a>
## This extension is based on client specific requirement and following files are out of scope
 *.MDE, .MME, .MTR and .MDG
 No quality rules associated with this extension

<a name="RN"></a>
##  Release Notes
#### Version 2.0.2
* Fixed duplicate GUID issue and warnings and performance
#### Version 2.0.0
- Initial publication