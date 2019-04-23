![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

The TSE data reporting tool allows performing several actions on the monthly reports, simply by pressing the related buttons placed above the aggregated data table inside the Toolbar box (shown below). Buttons are enabled only when the status of the report allows the required action.

<p align="center">
    <img src="images/Toolbar.png" alt="Image"/>
</p>

### Edit Local Report
It is possible to modify or add new content to the report only if its status is in _Draft_. In case it is needed to edit a report, which is in a different status, click on ![](images/edit-icon.png) _**Edit**_ button; note that this action will generate a new warning pop-up as the one below:


<p align="center">
    <img src="images/CONF905_new.png" alt="Image"/>
</p>

_Please note that editing a report already checked will allow you to modify its information by overwriting those already existing locally._

### Validate Local Report
The first step after completing a report is to locally validate it. It is only possible to send the report to DCF if the Status is **‘Locally validated’.** In order to do so, click on the ![](images/checkReport-icon.png) _**Check**_ button while the report status is _Draft_. 

By clicking on the “Check” button an automatic data check is performed on the report content. This allows the user to see if the data contained in the report are correct or not and confirm whether your monthly report is ready to be sent to DCF.  

<p align="center">
    <img src="images/CheckReport1.png" alt="Image"/>
</p>


When clicking OK, the default internet browser will be opened showing the errors found in the report. An example is  shown in the figure below:


<p align="center">
    <img src="images/CheckReportErrors.png" alt="Image"/>
</p>


if the validation has been successful, the following pop-up message will appear, and the report status will be changed to "Locally validated". Once the report has the status “Locally validated”, the buttons “Edit” and “Send” become active.

<p align="center">
    <img src="images/CheckReportOk.png" alt="Image"/>
</p>

Please note that the validation of the TSE data reporting tool is NOT a replacement of the validation that DCF will conduct by applying certain business rules. For this reason, it is possible that a locally-validated report still can contain errors detected by EFSA's DCF. 

### Send Local Report
A monthly report can be sent to DCF directly from the TSE data reporting tool, without using the DCF web interface. Nevertheless, reporting countries can have direct access to DCF or to visualize the data submitted to DWH via Microstrategy. 

To upload a report, just click on ![](images/send-icon.png) _**Send**_ button. This action will generate a new pop-up warning message as the one below:


<p align="center">
    <img src="images/CONF904.png" alt="Image"/>
</p>


If you click on 'Yes', then another warning message will appear asking you for confirmation that you want to send the dataset to TSE.2018 collection:


<p align="center">
    <img src="images/CONF903.png" alt="Image"/>
</p>

Once the report has been sent to DCF, after clicking on the “**Refresh**”  button, its status becomes "**Uploaded**". This status indicates that the report will be processed by DCF.

Every time an action (upload, edit, submit…) has been done with a report, please do not remember to click on the “**Refresh**” button to update the status of the report locally.

**_Please note that, at this point, it is not possible to change the report content until it is completely processed by DCF._**

As the DCF finishes processing the report, an email will be delivered to the data provider showing the new report status. Please carefully check the dataset status reported in the email.

If there are errors, an email addressed to zoonoses_support@efsa.europa.eu will be created automatically, showing the new report status and the list of errors attached. 

If by any reason, the profile of the data provider is incomplete, the report will not be uploaded to DCF and an error message asking to contact the zoonoses_support@efsa.europa.eu will pop-up.

_Please note that the TSE data reporting tool does not automatically update the status of the report on your local machine, therefore, once received the email **_you should manually refresh its status_**._ 
Furthermore, by clicking on the button **“Display DCF report”** it will be possible to visualize the acknowledgment message from DCF. This button will only be active when the report has been sent to DCF.

### Submit Local Report
Once the report has been sent and validated by DCF, the report can be submitted to the EFSA data warehouse (DWH) if its status is** ‘Valid’** or **‘Valid with warnings’**. The ![](images/submit-icon.png) _**Submit**_ button allows you submitting a report to DWH. Note that the TSE data reporting tool does not automatically update the status of the report on your local machine, therefore, you must manually refresh its status if needed.

### Amend Report
The ![](images/amend-icon.png) _**Amend**_ button allows the data provider to correct data which were already submitted to the EFSA Scientific Data Warehouse. Every time a report is amended, the tool creates a new revision and automatically inserts in DCF the amended records only.

## Refresh Report Status
Click on ![](images/refresh-icon.png) _**Refresh status**_ button to update the status of the report opened in the TSE data reporting tool.  and to synchronize the status of the report contained in your local machine with the status of the report in DCF.
This action is required since the TSE tool does not automatically check the report status in DCF. Thus it is needed if an action which involves a change in the report status was previously sent to DCF, like the following ones
* **sending a report**: the DCF checks the data contained in the uploaded report and at the end of the validation it assigns a new status to the report
* **submitting a report**: the Submit command is sent to the DCF, but the status change is executed asynchronously.
If any of these actions are performed, then it is needed to manually refresh the report status until the new status is consolidated by the confirmation of DCF that the requested action has been finalised.

### Display DCF Report
The ![](images/displayAck-icon.png) _**Display DCF Report**_ button allows you to check if the online report is the same version as the one stored locally. There is a number of  warning messages that may appear after clicking on this button:
* **_"Please be aware that your local dataset is out of date since it has been modified with message _lastModifyingMessageId_"_**:  this case happens when the version of the local dataset is higher than the one retrieved from the DCF. Please check if there are other users working on the same dataset and, in that case, try to work separately. In case you are the only one working on the dataset and you received the message explained above then contact the [zoonoses_support](mailto:zoonoses_support@efsa.europa.eu?subject=Request%20of%20DCF%20organisation%20code&body=Dear%20Zoonoses%20Support,%0D%0Acould%20you%20please%20let%20me%20know%20which%20is%20the%20DCF%20organisation%20code%20assigned%20to%20my%20organisation?%0D%0AName:%0D%0ASurname:%0D%0AEmail:%0D%0AOrganization:%0D%0AOrganization%20country:%0D%0AOrganization%20website:%0D%0A%0D%0ABest%20regards,)

* **_"The ack displayed is the last available one. Please REFRESH the STATUS of the dataset"_**: this happens when the message ID received from the DCF has a higher version compared to the local one. In this case, please, refresh the report status.

* **_"Dataset still in processing"_**: if this message appears than wait until the Dataset has been analysed. This can be checked by refreshing its status.

* **_"The local dataset has not been uploaded yet"_**: in this case, the tool found that both the dataset ID and the message ID retrieved from the DCF are not found into the local database.


<p align="right">
   <a href="PasswordRecovery">Next</a>
</p>
<p align="right">
   <a href="Toolbar">Previous</a>
</p>