![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

# Main page toolbar
The TSE data reporting tool allows performing several actions on reports, simply by pressing the related buttons placed above the aggregated data table inside the Toolbar box. Buttons are enabled only when the status of the report allows the required action.

## Start editing a monthly report
It is possible to edit a report only if its status is _Draft_. To edit a report which is in a different status, click on ![](https://github.com/openefsa/TSE-data-reporting-tool/blob/master/icons/edit-icon.png) _**Edit**_.

## Sending a monthly report
A monthly report can be sent to DCF directly from the TSE data reporting tool, without using the DCF web interface. This makes the send process much easier and quick. To upload a report, just click on ![](https://github.com/openefsa/TSE-data-reporting-tool/blob/master/icons/send-icon.png) _**Send**_.
Once the report has been sent to DCF, its status becomes 'Uploaded'. This status indicates that the report will be processed by DCF. Note that it is not possible to change the report content until it is completely processed.   

As the DCF finishes to process the report, you will receive an email showing the new dataset status and the list of discovered errors attached (if present). Note that the TSE data reporting tool does not automatically update the status of the report on your local machine, therefore, once received the email you should manually refresh its status.

## Submitting a monthly report
The ![](https://github.com/openefsa/TSE-data-reporting-tool/blob/master/icons/submit-icon.png) _**Submit**_ button allows submitting a report into the EFSA data warehouse. In particular, this can be done only if the report to submit is in status _Valid_ or _Valid with warnings_. Note that the TSE data reporting tool does not automatically update the status of the report on your local machine, therefore, you must manually refresh its status if needed.

A _submitted_ report needs to be checked by the data provider in the validation report that will be made available at this [link](https://dwh.efsa.europa.eu/bi/asp/Main.aspx). Once the report will be further checked and accepted within the validation report, it will be processed and included in the _**EFSA Scientific Data Warehouse**_. The report/dataset will then get the _Accepted DWH_ status.

## Amending a monthly report
The ![](https://github.com/openefsa/TSE-data-reporting-tool/blob/master/icons/amend-icon.png) _**Amend**_ button allows the data provider to correct data which were already submitted to the EFSA Scientific Data Warehouse. Every time a report is amended, the tool creates a new revision and automatically provides into DCF only changed records.

## Rejecting a monthly report
The ![](https://github.com/openefsa/TSE-data-reporting-tool/blob/master/icons/reject-icon.png) _**Reject**_ button allows rejecting a report which was sent to the DCF and successfully processed receiving as status _Valid_ or _Valid with warnings_. Note that the TSE data reporting tool does not automatically update the status of the report on your local machine, therefore, you must manually refresh its status, in order to be able to edit again the data.

## Refreshing a monthly report status
Click on ![](https://github.com/openefsa/TSE-data-reporting-tool/blob/master/icons/refresh-icon.png) _**Refresh status**_ button to update the status of the report opened in the TSE data reporting tool. In particular, this synchronizes the status of the report contained in your local machine with the status of the report in DCF. This action is required since the TSE tool does not automatically check the report status in DCF, therefore it is needed if an action which involves a report status change was previously sent to DCF. 

Namely, these actions are the following:
* sending a report (the DCF checks the data contained in the uploaded report/dataset and at the end of the validation it assigns a new status to the report/dataset);
* rejecting a report (the Reject command is sent to the DCF, but the status change is executed asynchronously);
* submitting a report (the Submit command is sent to the DCF, but the status change is executed asynchronously).

If any of these actions is performed, then it is needed to manually refresh the report status until the new status is retrieved, which is available only if the DCF finished to process the requested action.

## Displaying a monthly report acknowledgement
The ![](https://github.com/openefsa/TSE-data-reporting-tool/blob/master/icons/displayAck-icon.png) _**Display ack**_ button allows to view the report of the validation performed by the DCF without the need to access the DCF user interface.








