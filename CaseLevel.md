![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

The Individual Level Data (Level 2) must be reported only if there were positive or inconclusive cases present at aggregated/monthly testing data (level 1). Additional data are required for each case which varies according to the surveillance type: BSE, scrapie and/or CWD.

If the ‘Positive’ and ‘Inconclusive’ fields are not zero, the **Data check** field will show the message _“Check positive/inconclusive cases number”_. That means there is a need to submit data about the positive or inconclusive. The report can be still validated and submitted without adding the data about cases, but it will be incomplete. In order to enter data in the case detail level, right click on the Data check field and select the **Open sample form** option; this will make appear the following message:


<p align="center">
    <img src="images/AutoInitCases.png" alt="Image"/>
</p>


After pressing the **"Ok"** button the tool will immediately create a new window named "Samples". In the Samples form the TSE tool auto-generates row for each positive, inconclusive and random genotype sample.

_Please note that if there are positive cases in more than one entry then it is needed to enter case data each of them. One "Samples" form will be generated for each entry in which positive or inconclusive results are reported._

In case of creating a sample for the CWD (cervids) then two rows are created automatically for each positive or inconclusive sample, based on the assumption that both obex and medial retropharyngeal lymph nodes have been tested. In random genotyping, instead, a new entry is automatically generated when creating a new sample. In this case it is needed to add a new row by clicking on the **"Add sample"** option for each genotype result.

_Please note that it is possible to check the information related to the record selected into the Aggregated Data (Level 1) on the top-left corner of the window, as shown in the figure below:_


<p align="center">
    <img src="images/ContextInfo.png" alt="Image"/>
</p>


The **Data check** column in this stage shows the _"Missing mandatory fields"_ message in red, please fill all the required fields for each group of disease as explained in the following sections related to the **Individual Level Data (Level 2)**:
* [BSE (Cattle)](BSE-(Level-2))
* [SCRAPIE (sheep and goats)](Scrapie-(Level-2))
* [CWD (cervids)](CWD-(Level-2))
* [Random Genotyping](Random-Genotyping-(Level-2))
* [Monitoring of BSE (other species)](BSE-Other-Species-(Level-2))

## Editing cases/samples information

The user can delete records by selecting them and by right clicking on the selection choosing _**Delete records**_.
To add new records click on the _**New row**_ button.

It is possible also to add rows for samples which have been assessed as _Negative_.

Please fill in all the required information (elements in _**bold and italic**_ are mandatory or mandatory under certain conditions).
If it is not possible to find desired values in the selectable drop down lists, please contact zoonoses_support@efsa.europa.eu.

* _**Case assessment**_

It is the final evaluation of the case after discriminatory testing. In case the discriminatory testing has not been performed (as an example because the MS referred the sample to the NRL of a different country or to the EURL) or, according to the [testing schemes](TSETestingSchemes) a precise typing is pending further analyses from EURL, the evaluation might be _**Inconclusive**_.

Please note that once received the final results, the country shall update the related monthly report. For this reason, a monthly report cannot be considered in its final version until it contains one or more inconclusive cases. EFSA will periodically ask Member States to update reports containing inconclusive cases.

This field cannot be specified for random genotyping data.

* _**Sample ID**_

It is the Id univocally assigned to the sample at country level. If the Sample ID is considered to be confidential, an alternative ID can be provided by the country, stated that the data provider owns a mapping table of these alternative IDs respect to the original Sample IDs (i.e., it is responsibility of the MS to provide information which can be traced).

* _**Part**_

It is the sampled part of the animal.

* _**National case ID**_

It is the Id univocally assigned to the case at country level. If the National case ID is considered to be confidential, an alternative ID can be provided by the country, stated that the data provider owns a mapping table of these alternative IDs respect to the original National case IDs (i.e., it is responsibility of the MS to provide information which can be traced). The National case ID is mandatory for all _Positive_ and _Inconclusive_ cases.
This field cannot be specified for random genotyping data.

* _**Animal ID**_

It is the Id univocally assigned to the animal at country level. If the Animal ID is considered to be confidential, an alternative ID can be provided by the country, 
stated that the data provider owns a mapping table of these alternative IDs respect to the original Animal IDs (i.e., it is responsibility of the MS to provide information which can be traced). 
The Animal ID is mandatory for all _Positive_ and _Inconclusive_ cases.

* Herd ID

It is the Id univocally assigned to the flock/herd at country level. If the Herd ID is considered to be confidential, an alternative ID can be provided by the country, stated that the data provider owns a mapping table of these alternative IDs respect to the original Herd IDs (i.e., it is responsibility of the MS to provide information which can be traced).

* _**Herd status**_

Status of the herd (_infected / not infected_). It is mandatory for small ruminants (cannot be provided for other animals).
	
* Holding ID

It is the Id univocally assigned to the holding at country level.
If the Holding ID is considered to be confidential, an alternative ID can be provided by the country, stated that the data provider owns a mapping table 
of these alternative IDs respect to the original Holding IDs (i.e., it is responsibility of the MS to provide information which can be traced).

* Sampling Day	

It is the day of sampling. The month/year of the sampling are assumed to be the same as the one of the monthly report.

* _**Sampling area**_

The area of sampling, expressed as NUTS level 2 code. It is mandatory for all _Positive_ and _Inconclusive_ cases.

* _**Index case**_

Select _Yes_ if the case is considered an index case. It is mandatory for all _Positive_ and _Inconclusive_ cases.

* _**Country of birth**_

It is mandatory for all _Positive_ and _Inconclusive_ cases.

* _**Year of birth**_

It is mandatory for all _Positive_ and _Inconclusive_ cases, in case the animal was farmed (it is not required for wild animals). 

* _**Month of birth**_

It is mandatory for all _Positive_ and _Inconclusive_ cases, in case the animal was farmed (it is not required for wild animals). 

* Born in the flock	

Select _Yes_ if the animal was born in the sampled flock.

* Breed	

It can be used to provide details about the breed.

* Comment

Comment about evaluation of the case (to be filled in only if strictly needed).


<p align="right">
   <a href="BSE-(Level-2)" align="right">Next</a>
</p>
<p align="right">
   <a href="AggregatedLevel">Previous</a>
</p>