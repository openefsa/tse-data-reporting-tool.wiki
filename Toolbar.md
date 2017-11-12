![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

# Main page toolbar
The TSE data reporting tool allows performing several actions on reports, which are easily usable by pressing the related buttons placed above the aggregated data table inside the Toolbar box.

## ![](https://github.com/openefsa/TSE-data-reporting-tool/blob/master/icons/edit-icon.png) Start editing a monthly report
<!--You can edit a report only if its status is 'Draft'.-->
## ![](https://github.com/openefsa/TSE-data-reporting-tool/blob/master/icons/send-icon.png) Sending a monthly report
A monthly report can be sent to DCF directly from the TSE data reporting tool, without using the DCF web interface. This makes the send process much easier and less error prone.
Once the report is successfully sent to DCF, its status becomes 'Uploaded'. This status indicates that the report will be processed by DCF. Note that it is not possible to change the report contents until it is completely processed.   

As the DCF finishes to process the report, you will receive an email showing the new dataset status and the list of discovered errors attached (if they are present). Note that the TSE data reporting tool does not automatically update the status of the report on your local machine, therefore, you must manually refresh its status inside the TSE tool (see 'Refreshing a monthly report status' Section), in order to finalize the send procedure.

## ![](https://github.com/openefsa/TSE-data-reporting-tool/blob/master/icons/refresh-icon.png) Refreshing a monthly report status
The refresh status button allows updating the status of the report opened in the TSE data reporting tool. In particular, this synchronizes the status of the report contained in your local machine with the status of the report in DCF. This action is required since the TSE tool does not automatically check the report status in DCF, therefore it is needed if an action which involves a report status change was previously sent to DCF. Namely, these actions are the following:
* sending a report, the DCF will check the report and a new status will be assigned accordingly
* rejecting a report, the DCF will assign the status 'Rejected' to the report
* submitting a report, the DCF will assign the status 'Submitted' to the report

If any of these actions is performed, then it is needed to manually refresh the report status until the new status is retrieved, which is available only if the DCF finished to process the requested action.

## ![](https://github.com/openefsa/TSE-data-reporting-tool/blob/master/icons/displayAck-icon.png) Displaying a monthly report acknowledgement

## ![](https://github.com/openefsa/TSE-data-reporting-tool/blob/master/icons/submit-icon.png) Submitting a monthly report
The submit button allows submitting a report into the EFSA data warehouse. In particular, this can be done only if the report to submit is in status 'Valid' or 'Valid with warnings'. Note that the TSE data reporting tool does not automatically update the status of the report on your local machine, therefore, you must manually refresh its status inside the TSE tool (see 'Refreshing a monthly report status' Section), in order to finalize the submission procedure.

At the end of the submission procedure, the report will get the 'Accepted DWH' status, meaning that it was successfully inserted into the EFSA data warehouse.

## ![](https://github.com/openefsa/TSE-data-reporting-tool/blob/master/icons/reject-icon.png) Rejecting a monthly report
The reject button allows rejecting a report which was sent to the DCF and successfully processed receiving as status 'Valid' or 'Valid with warnings'. Note that the TSE data reporting tool does not automatically update the status of the report on your local machine, therefore, you must manually refresh its status inside the TSE tool (see 'Refreshing a monthly report status' Section), in order to finalize the rejection procedure.

## ![](https://github.com/openefsa/TSE-data-reporting-tool/blob/master/icons/amend-icon.png) Amending a monthly report

