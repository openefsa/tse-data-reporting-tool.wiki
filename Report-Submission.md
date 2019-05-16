![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

<p align="center">
    <img src="images/7-submission.svg" alt="Image"/>
</p>

Once the data in [Analytical Test Results](Analytical-Test-Results-(Level-3)) (Level 3) form have been filled, the entry can be considered as completed and saved.
By closing the forms of [Analytical Test Results](Analytical-Test-Results-(Level-3)) and [Sample Level Data](Sample-Level-Data-(Level-2)), you go back to [Aggregated Data](Aggregated-Data-(Level-1)) (Level 1) where you can to enter additional data by adding new rows or proceed with next steps.

Once all the entries are correct ("OK" green message appears in the "Data check" column), you can proceed with the validation and submission of the report.

There is always the possibility to delete one or more entries (in case of errors)) by right-clicking on the record/s and then select the **Delete records** option. You will be asked for confirmation with a warning message CONF906. Click **Yes** in order to delete definitely the entries with all the related data.

It is possible to modify or add new content to the report _Draft_. If the report is in a different status **(Rejected editable, Locally validated, Valid)**, in order to modify it, it is necessary to click on the **Edit** button ![](images/edit-icon.png) which is situated in the [Toolbar](Toolbar) (check [Report Editing](Report-Editing) section for further information.

Please note that this action will disable the **Send** button until the report will be locally validated again.

### Validate a Local Report
The first step after completing a report is to locally validate it. It is only possible to send the report to DCF if the Status is 'locally validated'. In order to do so, click the ![](images/checkReport-icon.png) _**Check**_ button while the report status is _Draft_.

By clicking on the **Check** button an automatic data check is performed on the report content. This allows the user to see if the data contained in the report are correct or not and confirm whether your monthly report is ready to be sent to DCF.  
If the validation is not correct, the following pop-up message will appear:
  <p align="center">
      <img src="images/CheckReport1.png" alt="Image"/>
  </p>
When clicking OK, the default internet browser will be opened showing the errors found in the report. An example is shown in the figure below:
  <p align="center">
      <img src="images/CheckReportErrors.png" alt="Image"/>
  </p>

* If the validation has been successful, the following pop-up message will appear, and the report status will be changed to _"Locally validated"_. Once the report has the status “Locally validated”, the buttons **“Edit”** and **“Send”** become active.

  <p align="center">
      <img src="images/CheckReportOk.png" alt="Image"/>
  </p>

**Please note that the validation of the TSE data reporting tool is NOT a replacement of validation that DCF will conduct by applying certain business rules. For this reason, it is possible that a locally-validated report still can contain errors detected by EFSA's DCF.** 

### Send Local Report
A monthly report can be sent to DCF directly from the TSE data reporting tool, without using the DCF web interface. Nevertheless, reporting countries can have direct access to DCF or to visualize the data submitted to DWH via Microstrategy.
To upload a report, just click on ![](images/send-icon.png) _**Send**_ button. This action will generate a new pop-up warning message like the one below:

<p align="center">
    <img src="images/CONF904.png" alt="Image"/>
</p>


If you click on 'Yes', then another warning message will appear asking you for confirmation that you want to send the dataset to TSE.2018 collection:  

<p align="center">
    <img src="images/CONF903.png" alt="Image"/>
</p>


Once the report has been sent to DCF, after clicking on the “Refresh”  button, its status becomes _"Uploaded"_. This status indicates that the report will be processed by DCF. 

Every time an action (upload, edit, submit…) has been done with a report, please remember to click on the **“Refresh”** button to update the status of the report locally.

_Please note that, at this point, it is not possible to change the report content until it is completely processed by DCF._

As the DCF finishes processing the report, an email will be delivered to the data provider showing the new report status. Please carefully check the dataset status reported in the email.

If there are errors, an email addressed to zoonoses_support@efsa.europa.eu will be created automatically, showing the new dataset report status and the list of errors attached. 

If by any reason, the profile of the data provider is incomplete, the report will not be uploaded to DCF and an error message asking to contact the zoonoses_support@efsa.europa.eu will pop up.

_Please note that the TSE data reporting tool does not automatically update the status of the report on your local machine, therefore, once received the email **you should manually refresh its status._** 
Furthermore, by clicking on the button **Display DCF report** it will be possible to visualize the acknowledgment message from DCF. 

### Submit Local Report
Once the report has been sent and validated by DCF, the report can be submitted to the EFSA data warehouse (DWH) if its status is **‘Valid’** or **‘Valid with warnings’**. The ![](images/submit-icon.png) _**Submit**_ button allows you to submit a report to DWH. Note that the TSE data reporting tool does not automatically update the status of the report on your local machine, therefore, you must manually refresh its status if needed.

### Refresh Report Status
Click on ![](images/refresh-icon.png) _**Refresh status**_ button to update the status of the report opened in the TSE data reporting tool and to synchronize the status of the report contained in your local machine with the status of the report in DCF. 

**This action is required since the TSE tool does not automatically check the report status in DCF. Thus it is needed if an action which involves a change in the report status was previously sent to DCF, like the following ones.**

* **Sending a report:** the DCF checks the data contained in the uploaded report and at the end of the validation it assigns a new status to the report
* **Submitting a report:** the Submit command is sent to the DCF, but the status change is executed asynchronously.

If any of these actions are performed, then it is needed to manually refresh the report status until the new status is consolidated by the confirmation of DCF that the requested action has been finalized.

<p align="right">
   <a href="DWH-and-Validation">Next</a>
</p>
<p align="right">
   <a href="Report-Editing">Previous</a>
</p>