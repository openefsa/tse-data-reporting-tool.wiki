![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

# Sample/Case data form

## Opening the sample/case form

![AggregatedData3](https://github.com/openefsa/TSE-data-reporting-tool/blob/master/icons/AggregatedLevel3.png)

After completing a row in the [Aggregated data](https://github.com/openefsa/TSE-data-reporting-tool/wiki/AggregatedLevel) form, by filling in all the mandatory fields, the _Data check_ column shows _**Add cases details**_.
Right click on that cell and select _**Open case/sample form**_.

![AutoInitCases](https://github.com/openefsa/TSE-data-reporting-tool/blob/master/icons/AutoInitCases.png)

The tool will automatically creates a row for each _Positive_ case and one row for each _Inconclusive_ case.
For cervids 2 rows are created for each case, based on the assumption that both obex and medial retropharyngeal lymph nodes have been tested. 

On the top of the form, the tool shows the information related to the context.

![ContextInfo](https://github.com/openefsa/TSE-data-reporting-tool/blob/master/icons/ContextInfo.png)

## Editing cases/samples information

The user can delete records by selecting them and by right clicking on the selection choosing _**Delete records**_.
To add new records click on the _**New row**_ button.

It is possible also to add rows for samples which have been assessed as _Negative_.

Please fill in all the required information (elements in _**bold and italic**_ are mandatory or mandatory under ceratin conditions).
If it is not possible to find desired values in the selectable dropdown lists, please contact zoonoses_support@efsa.europa.eu.

* _**Case assessment**_	

It is the final evaluation of the case after discriminatory testing. In case the discriminatory testing has not been performed (as an example because the MS referred the sample to the NRL of a different country or to the EURL) or, according to the [testing schemes](https://github.com/openefsa/TSE-data-reporting-tool/wiki/TSETestingSchemes) a precise typing is pending further analyses from EURL, the evaluation might be _**Inconclusive**_.

Please note that once received the final results, the country shall update the related monthly report. For this reason, a monthly report cannot be considered in its final version until it contains one or more inconclusive cases. EFSA will periodically ask Member States to update reports containing inconclusive cases.


* _**Sample ID**_	

It is the Id univocally assigned to the sample at country level. If the Sample ID is considered to be confidential, an alternative ID can be provided by the country, stated that the data provider owns a mapping table of these alternative IDs respect to the original Sample IDs (i.e., it is responsibility of the MS to provide information which can be traced).

* _**Part**_	

It is the sampled part of the animal.

* _**National case ID**_	

It is the Id univocally assigned to the case at country level. If the National case ID is considered to be confidential, an alternative ID can be provided by the country, stated that the data provider owns a mapping table of these alternative IDs respect to the original National case IDs (i.e., it is responsibility of the MS to provide information which can be traced). The National case ID is mandatory for all _Positive_ and _Inconclusive_ cases.

* _**Animal ID**_	

It is the Id univocally assigned to the animal at country level. If the Animal ID is considered to be confidential, an alternative ID can be provided by the country, stated that the data provider owns a mapping table of these alternative IDs respect to the original Animal IDs (i.e., it is responsibility of the MS to provide information which can be traced). The Animal ID is mandatory for all _Positive_ and _Inconclusive_ cases.

* Herd ID	

It is the Id univocally assigned to the flock/herd at country level. If the Herd ID is considered to be confidential, an alternative ID can be provided by the country, stated that the data provider owns a mapping table of these alternative IDs respect to the original Herd IDs (i.e., it is responsibility of the MS to provide information which can be traced).

* _**Herd status**_

Status of the herd (_infected / not infected_). It is mandatory for small ruminants (cannot be provided for other animals).

	
* Holding ID	

It is the Id univocally assigned to the holding at country level. If the Holding ID is considered to be confidential, an alternative ID can be provided by the country, stated that the data provider owns a mapping table of these alternative IDs respect to the original Holding IDs (i.e., it is responsibility of the MS to provide information which can be traced).

* Sampling Day	

It is the day of sampling. The month/year of the sampling are assumed to be teh same as the one of teh monthly report.

* _**Sampling area**_

The area of sampling, expressed as NUTS level 2 code. It is mandatory for all _Positive_ and _Inconclusive_ cases.

* _**Index case**_

Select _Yes_ if the case is considered an index case. It is mandatory for all _Positive_ and _Inconclusive_ cases.

* _**Country of birth**_

It is mandatory for all _Positive_ and _Inconclusive_ cases. 

* _**Year of birth**_

It is mandatory for all _Positive_ and _Inconclusive_ cases, in case the animal was farmed (it is not required for semi-domesticated or wild animals). 

* _**Month of birth**_

It is mandatory for all _Positive_ and _Inconclusive_ cases, in case the animal was farmed (it is not required for semi-domesticated or wild animals). 

* Born in the flock	

Select _Yes_ if the animal was born in the sampled flock.

* Breed	

It can be used to provide details about the breed.

* Comment

Comment about evaluation of the case (to be filled in only if strictly needed).
