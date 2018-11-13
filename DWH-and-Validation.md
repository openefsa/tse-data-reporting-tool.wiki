![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

<p align="center">
    <img src="images/8-warehousing.svg" alt="Image"/>
</p>

The TSE data reporting tool allows performing several actions on reports, simply by pressing the related buttons placed above the aggregated data table (situated in TSE's main page) inside the Toolbar box. Buttons are enabled only when the status of the report allows the required action.

### Report Editing
It is possible to edit a report only if its status is in _Draft_. In case it is needed to edit a report which is in a different status, click on ![](images/edit-icon.png) _**Edit**_ button; note that this action will generate a new warning pop-up as the one below:


<p align="center">
    <img src="images/CONF905.png" alt="Image"/>
</p>

_Please note that editing a report already checked will allow you to modify its information by overwriting those already existing locally._ 

### Report Validation
The next step after creating a report is to validate it. In particular, it is not possible to send the report to DCF if it is not locally validated (i.e. within the TSE data submission tool).
It is possible to validate a report by clicking the ![](images/checkReport-icon.png) _**Check**_ button while the report status is _Draft_.

By clicking the **Check** button an automatic data check is performed on the report's information. This allows the user to see if the report is correct or not. In the following are listed the possible messages:

* If the validation its not correct, the following pop-up appears:
  <p align="center">
      <img src="images/CheckReport1.png" alt="Image"/>
  </p>
  When clicking OK, the default internet browser will be opened showing the errors found in the report as shown in the following picture:
  <p align="center">
      <img src="images/CheckReportErrors.png" alt="Image"/>
  </p>

* Otherwise, if the validation has been successful, the following pop up will appear, and the report status will be changed to _"Locally validated"_.
  <p align="center">
      <img src="images/CheckReportOk.png" alt="Image"/>
  </p>

Please note that the validation of the TSE data reporting tool is NOT a replacement of the DCF one. For this reason, it is possible that a locally validated report could still get errors by DCF. If you need to make further editing after the validation, press the ![](images/edit-icon.png) _**Edit**_ button (see the "Report Editing" sub-section above).

_Please note that this action will disable the ![](images/send-icon.png) _**Send**_ button until the report will be validated again._

_Please note that the validation of the TSE data submission tool is **not a replacement** of the DCF one. For this reason, it is possible that a locally validated report could still get errors from DCF._


### Sending a report
A monthly report can be sent to DCF directly from the TSE data reporting tool, without using the DCF web interface. This makes the send process much easier and quick. To upload a report, just click on ![](images/send-icon.png) _**Send**_ button. This action will generate a new pop-up warning message as the one below:


<p align="center">
    <img src="images/CONF904.png" alt="Image"/>
</p>


If continuing the action than another warning message appear which warn you about the data set in which your report will be sent, as shown below:


<p align="center">
    <img src="images/CONF903.png" alt="Image"/>
</p>


Once the report has been sent to DCF, its status becomes _"Uploaded"_. This status indicates that the report will be processed by DCF. 

_Please note that it is not possible to change the report content until it is completely processed._

As the DCF finishes processing the report, an email will be created automatically addressed to zoonoses_support@efsa.europa.eu showing the new dataset status and the list of discovered errors attached (if present), like the following one:

> Dear Zoonoses Support,<br/>
> I encountered an issue while using the EFSA TSE data submission tool. You can find below additional information. 
> Best Regards, 
> 
> 
> Username: ortiang<br/>
> Other user data: {orgCode=EFSA}<br/>
> Application version: 1.2.1 <br/>
> Db version: 1.2.1 <br/>
> Minimum required db version: 1.2.1 <br/>
> Involved reports/datasets: <br/>
> Sender dataset id=HR1807 <br/>
> Message id= <br/>
> Last message id= <br/>
> Last modifying message id= <br/>
> Dataset id= <br/>
> Status=UPLOAD_FAILED <br/>
> Status step=null <br/>
> Application log: <br/>
> 
> 2018-09-04 11:36:01,145 WARN t.TableRow [main] Cannot pick the value NNULL from list sustatLists. Either the list or the element do not exist. Empty element returned instead.<br/>
> 
> 2018-09-04 11:36:01,160 WARN t.TableRow [main] Cannot pick the value NNULL from list sustatLists. Either the list or the element do not exist. Empty element returned instead.<br/>
> 
> 2018-09-04 14:39:27,697 ERROR r.ReportExportAndSendThread [Thread-4] Cannot send report=HR1807 <br/>
> 
> message.SendMessageException: No valid Account found for user with id = ortiang <br/>
>   at providers.ReportService.exportAndSend(ReportService.java:329) ~[tse-tool.jar:?] <br/>
>   at providers.ReportService.send(ReportService.java:289) ~[tse-tool.jar:?] <br/>
>   at report.ReportExportAndSendThread.run(ReportExportAndSendThread.java:46) [tse-tool.jar:?] <br/>
> 

If the profile of the data provider is incomplete, the report cannot reach DCF and you will get also an error message asking to contact the zoonoses_support@efsa.europa.eu.

_Please note that the TSE data reporting tool does not automatically update the status of the report on your local machine, therefore, once received the email you should manually refresh its status._

### Report Submission
The ![](images/submit-icon.png) _**Submit**_ button allows submitting a report into the EFSA data warehouse. In particular, this can be done only if the report to submit is in status _Valid_ or _Valid with warnings_. Note that the TSE data reporting tool does not automatically update the status of the report on your local machine, therefore, you must manually refresh its status if needed.

A _submitted_ report needs to be checked by the data provider in the validation report that will be made available at this [link](https://dwh.efsa.europa.eu/bi/asp/Main.aspx). Once the report will be further checked and accepted within the validation report, it will be processed and included in the _**EFSA Scientific Data Warehouse**_. The report/dataset will then get the _Accepted DWH_ status.


<p align="right">
   <a href="Data-Amendment">Next</a>
</p>
<p align="right">
   <a href="Report-Submission">Previous</a>
</p>