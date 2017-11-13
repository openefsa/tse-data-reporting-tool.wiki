![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

# Aggregated data form

## Opening a report
To create/open a report follow instructions provided [here](https://github.com/openefsa/TSE-data-reporting-tool/wiki/Report).

## Editing a report
![AggregatedData](https://github.com/openefsa/TSE-data-reporting-tool/blob/master/icons/AggregatedLevel.png)
To be able to edit a report, please ensure it is in _**Draft**_ status. To change the status of a report, please refer to the [toolbar guide](https://github.com/openefsa/TSE-data-reporting-tool/wiki/Toolbar).

The form contains all the summarized information, aggregated for the sampling month (to which the monthly report refers) and for  the different contexts. A **_context _** is defined as the combination of Animal species, Type of production, Age class, Target group, Type of the first executed test, First test executed.

To create a new record, click on the _**New row**_ button after selecting the type of disease under investigation/monitoring (_**BSE**_ for bovines, _**Scrapie**_ for small ruminants and _**CWD**_ for cervids).

![New Record](https://github.com/openefsa/TSE-data-reporting-tool/blob/master/icons/AggregatedLevel2.png)

Please fill in all the required information (elements in _**bold and italic**_ are mandatory).
If it is not possible to find desired values in the selectable dropdown lists, please contact zoonoses_support@efsa.europa.eu.

* Type

The _Type of record_ field is automatically filled in when a new row is created. The type cannot be changed. If the type is wrong, delete the row (as explained below) and create a new one after selecting the correct type.

* _**Species**_

Select the _Animal species_ from the dropdown. 

* _**Farmed/Wild**_

Select the _Type of production_ from the dropdown.

* _**Age**_

Select the _Age class_ from the dropdown.
* _**Target**_

Select the _Target group_ from the dropdown.
* _**First test type**_

Select the _Type of the first executed test_ from the dropdown.
* _**First test**_

Select the _First test executed_ from the dropdown. The assumption is that within the same country, the first executed test is always the same for a given species. If this is not the case, please create different rows for each combination, and aggregate data accordingly. Please refer also to the [testing schemes](https://github.com/openefsa/TSE-data-reporting-tool/wiki/TSETestingSchemes).
* _**Negative**_

Insert the _Number of Negative Animals_ that have been sampled in the month the report refers to. The number of negative animals correspond in most of the cases to the number of _negative samples_ with the exception of the analyses related to cervids for which it is required to sample both _obex_ and _medial retropharyngeal lymph nodes_.
* _**Positive**_

Insert the _Number of Positive Cases_ that have been detected analyzing samples taken in the month the report refers to.
* _**Inconclusive**_

Insert the _Number of Inconclusive Cases_ that have been detected analyzing samples taken in the month the report refers to.
* Tested

The field _Total number of Tested Samples/Animals_ is automatically calculated. 
* Unsuitable

It is the _Number of Samples not suitable for testing_. This number is not included in the _Total number of Tested Samples/Animals_ (beacuse it is assumed these samples have not been tested).
* Context ID

This ID automatically created, identifies univocally the context.
## Save the data
Data are automatically saved every time the user click on the empty rows in the bottom of the table. 
## How to delete a row
* Select one or more rows.
* Right click the selection and choose _**Delete records**_.
