![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

It is mandatory to report the Sample Level Data (Level 2) only if there were positive or inconclusive cases present at aggregated/monthly testing data (level 1). Additional data are required for each case which varies according to the surveillance type: BSE, Scrapie, CWD.

If the ‘Positive’ and ‘Inconclusive’ fields are not zero, the **Data check** field will show the message _“Check positive/inconclusive cases”_. This means there is the need to provide data about positive or inconclusive samples. In order to enter data in the case detail level, right click on the Data check field and select the **Open sample form** option; this will make appear the following message:


<p align="center">
    <img src="images/AutoInitCases.png" alt="Image"/>
</p>

_**Please note that with the version 1.2.4 of the TSE tool it is possible to simple double click on a record for jumping on the Sample case level form.**_

After pressing the **"Ok"** button the tool will immediately create a new window named "Samples". In the Samples form the TSE tool auto-generates row for each positive, inconclusive and random genotype sample.

_Please note that it is needed to repeat this operation for each row containing at least 1 positive or inconclusive case. The tool automatically fill the "Samples" form in order to streamline the completion of the report._

_Please note that it is possible to change the number of positive or inconclusive samples but, the tool will not automatically add or remove the already created records on the Sample form. Add the necessary information if needed otherwise just remove and recreate the initial record into the Aggregated data level._

For CWD (cervids) the tool automatically creates 2 rows for each positive or inconclusive sample, based on the assumption that for cervids at least 2 samples are taken for the same animal (one of the two being taken from the obex).

In random genotyping, instead, a new entry is automatically generated when creating a new sample. In this case it is needed to add a new row by clicking on the **"Add sample"** option for each genotype result.

_**Please note that with the version 1.2.4 of the TSE tool the Data provider will not be able to access to the Sample level since all the information required for random genotyping records are available in the Aggregated data level.**_

_Please note that it is possible to check the information related to the record selected into the Aggregated Data (Level 1) on the top-left corner of the window, as shown in the figure below:_


<p align="center">
    <img src="images/sampleLevel.PNG" alt="Image"/>
</p>


The **Data check** column in this stage shows the _"Missing mandatory fields"_ message in red, please fill all the required fields for each group of disease.

The user can delete records by selecting them and then right clicking and choosing the _**Delete records**_ option.
To add new records click on the _**New row**_ button.

It is possible also to add rows for samples which have been assessed as _Negative_.

Please fill in all the required information for:
* [BSE (Cattle)](BSE-(Level-2))
* [SCRAPIE (sheep and goats)](SCRAPIE-(Level-2))
* [CWD (cervids)](CWD-(Level-2))
* [Random Genotyping (sheep)](Random-Genotyping-(Level-2))
* [Monitoring of TSEs (other species)](TSE-Other-Species-(Level-2))


<p align="right">
   <a href="Aggregated-Data-(Level-1)">Previous</a>
</p>