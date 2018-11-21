![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

It is mandatory to report the Sample Level Data (Level 2) only if there were positive or inconclusive cases present at aggregated/monthly testing data (level 1). Additional data are required for each case which varies according to the surveillance type: BSE, Scrapie, CWD.

If the ‘Positive’ and ‘Inconclusive’ fields are not zero, the **Data check** field will show the message _“Check positive/inconclusive cases”_. This means there is the need to provide data about positive or inconclusive samples. In order to enter data in the case detail level, right click on the Data check field and select the **Open sample form** option; this will make appear the following message:


<p align="center">
    <img src="images/AutoInitCases.png" alt="Image"/>
</p>


After pressing the **"Ok"** button the tool will immediately create a new window named "Samples". In the Samples form the TSE tool auto-generates row for each positive, inconclusive and random genotype sample.

_Please note that it is needed to repeat this operation for each row containing at least 1 positive or inconclusive case. The tool automatically fill the "Samples" form in order to streamline the completion of the report._

_Please note that it is possible to change the number of positive or inconclusive samples but, the tool will not automatically add or remove the already created records on the Sample form. Add the necessary information if needed otherwise just remove and recreate the initial record into the Aggregated data level._

For CWD (cervids) the tool automatically creates 2 rows for each positive or inconclusive sample, based on the assumption that for cervids at least 2 samples are taken for the same animal (one of the two being taken from the obex).

In random genotyping, instead, a new entry is automatically generated when creating a new sample. In this case it is needed to add a new row by clicking on the **"Add sample"** option for each genotype result.

_Please note that it is possible to check the information related to the record selected into the Aggregated Data (Level 1) on the top-left corner of the window, as shown in the figure below:_


<p align="center">
    <img src="images/sampleLevel.PNG" alt="Image"/>
</p>


The **Data check** column in this stage shows the _"Missing mandatory fields"_ message in red, please fill all the required fields for each group of disease.

The user can delete records by selecting them and then right clicking and choosing the _**Delete records**_ option.
To add new records click on the _**New row**_ button.

It is possible also to add rows for samples which have been assessed as _Negative_.

Please fill in all the required information (elements in bold are mandatory and represented in the tool with the asterisk symbol (*) just aside the header name, conditionally mandatory fields instead are written using the Italic font and represented with the tilde symbol (~) aside the header name).

_Please note that if it is not possible to find the desired specific value/s in the drop-down lists contact zoonoses_support@efsa.europa.eu._

Here are listed all the fields present into the Sample Level Data (Level 2) form:

* _Sample/case assessment_, it is the final evaluation of the case after discriminatory testing. In case the discriminatory testing has not been performed (as an example because the MS referred the sample to the NRL of a different country or to the EURL) or, according to the [testing schemes](TSETestingSchemes) a precise typing is pending further analyses from EURL, the evaluation might be _**Inconclusive**_.
Please note that once received the final results, the country shall update the related monthly report. For this reason, a monthly report cannot be considered in its final version until it contains one or more inconclusive cases. It is the responsibility of the reporting country to update the final assessment in the corresponding report during the reporting period (until 30 March of following year) so as to avoid mismatch in the number of cases between years. Nevertheless, EFSA will periodically ask reporting countries to update reports containing inconclusive status. _Please note that this field cannot be specified for random genotyping data._

* **Sample ID**, it is the unique Id assigned to the sample at country level. If the Sample ID is considered to be confidential, an alternative ID can be provided by the country, stated that the data provider owns a mapping table of these alternative IDs respect to the original Sample IDs (i.e., it is responsibility of the MS to provide information which can be traced).

* **Part**, it is the sampled part of the animal.

* _National case ID_, it is the unique Id assigned to the case at country level. If the National case ID is considered to be confidential, an alternative ID can be provided by the country, stated that the data provider owns a mapping table of these alternative IDs respect to the original National case IDs (i.e., it is responsibility of the MS to provide information which can be traced). The National case ID is mandatory for all _Positive_ and _Inconclusive_ cases.
This field cannot be specified for random genotyping data. The National case ID is mandatory for all _Positive_ and _Inconclusive_ cases.

* _Animal ID_, it is the unique Id assigned to the animal at country level. If the Animal ID is considered to be confidential, an alternative ID can be provided by the country, stated that the data provider owns a mapping table of these alternative IDs respect to the original Animal IDs (i.e., it is responsibility of the MS to provide information which can be traced). The Animal ID is mandatory for all _Positive_ and _Inconclusive_ cases.

* Herd ID, it is the unique Id assigned to the flock/herd at country level. If the Herd ID is considered to be confidential, an alternative ID can be provided by the country, stated that the data provider owns a mapping table of these alternative IDs respect to the original Herd IDs (i.e., it is responsibility of the MS to provide information which can be traced).

* Holding ID, it is the unique Id assigned to the holding at country level.
If the Holding ID is considered to be confidential, an alternative ID can be provided by the country, stated that the data provider owns a mapping table of these alternative IDs respect to the original Holding IDs (i.e., it is responsibility of the MS to provide information which can be traced).

* Sampling Day, it is the day of sampling. The month/year of the sampling are assumed to be the same as the one of the monthly report.

* _Sampling area_, it represents the area of sampling, expressed as NUTS level 2 code. It is mandatory for all _Positive_ and _Inconclusive_ cases.

* _Index case_, in this field select _Yes_ if the case is considered an index case. It is mandatory for all _Positive_ and _Inconclusive_ cases.

* _Country of birth_, it is mandatory for all _Positive_ and _Inconclusive_ cases.

* _Year of birth_, it is mandatory for all _Positive_ and _Inconclusive_ cases, in case the animal was farmed (it is not required for wild animals). 

* _Month of birth_, it is mandatory for all _Positive_ and _Inconclusive_ cases, in case the animal was farmed (it is not required for wild animals). 

* Born in the flock, in this field select _Yes_ if the animal was born in the sampled flock.

* Breed, this field can be used to provide details about the breed.

* Comment, use this field in order to comment about evaluation of the case (to be filled only if strictly needed).


<p align="right">
   <a href="Aggregated-Data-(Level-1)">Previous</a>
</p>