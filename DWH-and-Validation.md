![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

# Under development

<p align="center">
    <img src="images/8-warehousing.svg" alt="Image"/>
</p>

The next step after creating a report is to validate it. In particular, it is not possible to send the report to DCF if it is not locally validated (i.e. within the TSE data reporting tool). It is possible to  validate a report by clicking the on the **Check** button ![](images/checkReport-icon.png) while the report is status **Draft**. This performs several data checks on the report and, in case of errors, it shows the following warning:



* When clicking OK, the default internet browser will be opened showing the report of errors:

 
•	If the validation has been successful, the following pop up will appear, and the report status will be changed to ‘Locally validated’.

 

•	A Locally validated report can then be sent to DCF (see 'Sending a monthly report section').
•	If you need to make further editing after the validation, press the   Edit button. However, note that this action will disable the   Send button until the report will be validated again.
•	Note that the validation of the TSE data submission tool is NOT a replacement of the DCF one. For this reason, it is possible that a locally validated report could still get errors by DCF.
•	A monthly report can be sent to DCF directly from the TSE data reporting tool, without using the DCF web interface. This makes the send process much easier and quick. To upload a report, just click on    Send. Once the report has been sent to DCF, the report status changes to 'Uploaded'. This status indicates that the report will be processed by DCF. Note that it is not possible to change the report content until it is completely processed.
•	As the DCF finishes processing the report, an email will be created automatically addressed to zoonoses_support@efsa.europa.eu showing the new dataset status and the list of discovered errors attached (if present), like the following one:

Dear Zoonoses Support, 
I encountered an issue while using the EFSA TSE data submission tool. You can find below additional information. 
Best Regards, 

Username: ortiang 
Other user data: {orgCode=EFSA} 
Application version: 1.2.1 
Db version: 1.2.1 
Minimum required db version: 1.2.1 
Involved reports/datasets: 
Sender dataset id=HR1807 
Message id= 
Last message id= 
Last modifying message id= 
Dataset id= 
Status=UPLOAD_FAILED 
Status step=null 
Application log: 
2018-09-04 11:36:01,145 WARN t.TableRow [main] Cannot pick the value NNULL from list sustatLists. Either the list or the element do not exist. Empty element returned instead.
2018-09-04 11:36:01,160 WARN t.TableRow [main] Cannot pick the value NNULL from list sustatLists. Either the list or the element do not exist. Empty element returned instead.
2018-09-04 14:39:27,697 ERROR r.ReportExportAndSendThread [Thread-4] Cannot send report=HR1807 
message.SendMessageException: No valid Account found for user with id = ortiang 
        at providers.ReportService.exportAndSend(ReportService.java:329) ~[tse-tool.jar:?] 
        at providers.ReportService.send(ReportService.java:289) ~[tse-tool.jar:?] 
        at report.ReportExportAndSendThread.run(ReportExportAndSendThread.java:46) [tse-tool.jar:?] 

•	If the profile of the data provider is incomplete, the report cannot reach DCF and you will get also an error message asking to contact 

 

•	Note that the TSE data reporting tool does not automatically update the status of the report on your local machine, therefore, once received the email you should manually refresh its status.
5.2.	Submission of a report
•	The   Submit button allows submitting a report into the EFSA data warehouse. In particular, this can be done only if the report to submit is in status Valid or Valid with warnings. Note that the TSE data reporting tool does not automatically update the status of the report on your local machine, therefore, you must manually refresh its status if needed.
•	A submitted report needs to be checked by the data provider in the validation report that will be made available at this link. Once the report will be further checked and accepted within the validation report, it will be processed and included in the EFSA Scientific Data Warehouse. The report/dataset will then get the Accepted DWH status.
5.3.	Amending, rejecting and refreshing a monthly report
•	The   Amend button allows the data provider to correct data which were already submitted to the EFSA Scientific Data Warehouse. Every time a report is amended, the tool creates a new revision and automatically provides into DCF only changed records.
•	The    Reject button allows rejecting a report which was sent to the DCF and successfully processed receiving as status Valid or Valid with warnings. Note that the TSE data reporting tool does not automatically update the status of the report on your local machine, therefore, you must manually refresh its status, in order to be able to edit again the data.
•	The    Refresh status button allows the update of the status of the report opened in the TSE data reporting tool. In particular, this synchronizes the status of the report contained in your local machine with the status of the report in DCF. This action is required since the TSE data reporting tool does not automatically check the report status in DCF. The refresh must be clicked if an action which involves a report status change was previously sent to DCF. The actions that need to refresh the status are:
o	sending a report: the DCF checks the data contained in the uploaded report/dataset and at the end of the validation it assigns a new status to the report/dataset;
o	rejecting a report: the Reject command is sent to the DCF, but the status change is executed asynchronously (they do not occur simultaneously);
o	submitting a report: the Submit command is sent to the DCF, but the status change is executed asynchronously (they do not occur simultaneously).
•	If any of these actions is performed, then it is needed to manually refresh the report status until the new status is retrieved, which will be only available when the DCF finishes to process the requested action.
•	The    Display ack button allows the view of the report of the validation performed by the DCF without the need to access the DCF user interface.


<p align="right">
   <a href="Data-Amendment">Next</a>
</p>
<p align="right">
   <a href="Report-Submission">Previous</a>
</p>