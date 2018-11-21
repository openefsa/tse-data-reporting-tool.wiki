![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

The TSE data reporting tool allows performing several actions on reports, simply by pressing the related buttons placed above the aggregated data table inside the Toolbar box (shown below). Buttons are enabled only when the status of the report allows the required action.

<p align="center">
    <img src="images/Toolbar.png" alt="Image"/>
</p>

### Edit Local Report
It is possible to edit a report only if its status is in _Draft_. In case it is needed to edit a report which is in a different status, click on ![](images/edit-icon.png) _**Edit**_ button; note that this action will generate a new warning pop-up as the one below:


<p align="center">
    <img src="images/CONF905_new.png" alt="Image"/>
</p>

_Please note that editing a report already checked will allow you to modify its information by overwriting those already existing locally._

### Validate Local Report
The next step after creating a report is to validate it. In particular, it is not possible to send the report to DCF if it is not locally validated (i.e. within the TSE data submission tool).
You can validate a report by clicking the ![](images/checkReport-icon.png) _**Check**_ button while the report status is _Draft_. This performs several data checks on the report and, in case of errors, it shows the following warning:


<p align="center">
    <img src="images/CheckReport1.png" alt="Image"/>
</p>


In this case, your default internet browser will be opened, in order to show the list of detected issues, as shown in the following picture:


<p align="center">
    <img src="images/CheckReportErrors.png" alt="Image"/>
</p>


If instead the validation is passed, then the following pop up will appear and the report status will be changed to _Locally validated_.


<p align="center">
    <img src="images/CheckReportOk.png" alt="Image"/>
</p>


A _Locally validated_ report can then be sent to DCF (see 'Sending a monthly report section'). Please note that the validation of the TSE data reporting tool is NOT a replacement of the DCF one. For this reason, it is possible that a locally validated report could still get errors by DCF.

If you need to make further editing after the validation, press the ![](images/edit-icon.png) _**Edit**_ button (see 'Start editing a monthly report' section).

_Please note that this action will disable the ![](images/send-icon.png) _**Send**_ button until the report will be validated again._

_Please note that the validation of the TSE data submission tool is **not a replacement** of the DCF one. For this reason, it is possible that a locally validated report could still get errors from DCF._

### Send Local Report
A monthly report can be sent to DCF directly from the TSE data reporting tool, without using the DCF web interface. This makes the send process much easier and quick. To upload a report, just click on ![](images/send-icon.png) _**Send**_ button. This action will generate a new pop-up warning message as the one below:


<p align="center">
    <img src="images/CONF904.png" alt="Image"/>
</p>


If continuing the action than another warning message appear which warn you about the data set in which your report will be sent, as shown below:


<p align="center">
    <img src="images/CONF903.png" alt="Image"/>
</p>


Once the report has been sent to DCF, its status becomes 'Uploaded'. This status indicates that the report will be processed by DCF. 

_Please note that it is not possible to change the report content until it is completely processed._

As the DCF finishes to process the report, you will receive an email showing the new dataset status and the list of discovered errors attached (if present). Note that the TSE data reporting tool does not automatically update the status of the report on your local machine, therefore, once received the email you should manually refresh its status by clicking the ![](images/refresh-icon.png) _**Refresh status**_ button.

### Submit Local Report
The ![](images/submit-icon.png) _**Submit**_ button allows submitting a report into the EFSA data warehouse. In particular, this can be done only if the report to submit is in status _Valid_ or _Valid with warnings_. Note that the TSE data reporting tool does not automatically update the status of the report on your local machine, therefore, you must manually refresh its status if needed.

A _submitted_ report needs to be checked by the data provider in the validation report that will be made available at this [link](https://dwh.efsa.europa.eu/bi/asp/Main.aspx). Once the report will be further checked and accepted within the validation report, it will be processed and included in the _**EFSA Scientific Data Warehouse**_. The report/dataset will then get the _Accepted DWH_ status.

### Amend Report
The ![](images/amend-icon.png) _**Amend**_ button allows the data provider to correct data which were already submitted to the EFSA Scientific Data Warehouse. Every time a report is amended, the tool creates a new revision and automatically provides into DCF only changed records.

### Reject Report
The ![](images/reject-icon.png) _**Reject**_ button allows rejecting a report which was sent to the DCF and successfully processed receiving as status _Valid_ or _Valid with warnings_. Note that the TSE data reporting tool does not automatically update the status of the report on your local machine, therefore, you must manually refresh its status, in order to be able to edit again the data.

## Refresh Report Status
Click on ![](images/refresh-icon.png) _**Refresh status**_ button to update the status of the report opened in the TSE data reporting tool. In particular, this synchronizes the status of the report contained in your local machine with the status of the report in DCF. This action is required since the TSE tool does not automatically check the report status in DCF, therefore it is needed if an action which involves a report status change was previously sent to DCF. 

Namely, these actions are the following:
* sending a report (the DCF checks the data contained in the uploaded report/dataset and at the end of the validation it assigns a new status to the report/dataset);
* rejecting a report (the Reject command is sent to the DCF, but the status change is executed asynchronously);
* submitting a report (the Submit command is sent to the DCF, but the status change is executed asynchronously).

If any of these actions is performed, then it is needed to manually refresh the report status until the new status is retrieved, which is available only if the DCF finished to process the requested action.

### Display DCF Acknowledgement
The ![](images/displayAck-icon.png) _**Display ack**_ button allows mainly to check if the on-line dataset  is at the same version with the local one.
Here are the list of warning messages that may appear after pressing the specific button into the [Toolbar](Toolbar):
* **_"Please be aware that your local dataset is out of date since it has been modified with message _lastModifyingMessageId_"_**:  this case happens when the version of the local dataset is higher than the one retrieved from the DCF. Please check if there are other users working on the same dataset and, in that case, try to work separately. In case you are the only one working on the dataset and you received the message explained above then contact the [zoonoses_support](mailto:zoonoses_support@efsa.europa.eu?subject=Request%20of%20DCF%20organisation%20code&body=Dear%20Zoonoses%20Support,%0D%0Acould%20you%20please%20let%20me%20know%20which%20is%20the%20DCF%20organisation%20code%20assigned%20to%20my%20organisation?%0D%0AName:%0D%0ASurname:%0D%0AEmail:%0D%0AOrganization:%0D%0AOrganization%20country:%0D%0AOrganization%20website:%0D%0A%0D%0ABest%20regards,)

* **_"The ack displayed is the last available one. Please REFRESH the STATUS of the dataset"_**: this happens when the message Id received from the DCF has an higher version in compare with the local one, refresh the report status in this case

* **_"Dataset still in processing"_**: if this message appears than wait until the Dataset has been analysed. This can be checked by refreshing its status.

* **_"The local dataset has not been uploaded yet"_**: in this case the tool found that both the dataset id and the message id retrieved from the DCF are not found into the local database.


<p align="right">
   <a href="PasswordRecovery">Next</a>
</p>
<p align="right">
   <a href="Toolbar">Previous</a>
</p>