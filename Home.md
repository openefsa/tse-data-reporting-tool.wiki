![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

# TSE data reporting tool

The TSE data reporting tool is a Java client running on Windows and allowing:
* To report the surveillance data on TSEs: Bovine Spongiform Encephalopathy (BSE) in bovine animals, Scrapie in small ruminants (sheep and goats), genotyping in sheep and Chronic Wasting Disease (CWD) in cervids.</h4>
* The automatized submission of these surveillance data into the EFSA Data Collection Framework ([DCF](https://dcf.efsa.europa.eu/dcf-war/dc)). In order to be able to submit your data into DCF you need to be registered as a data provider for the TSE data collection. If you are not registered as a data provider for the TSE data collection please send an email to [Zoonoses Support](mailto:zoonoses_support@efsa.europa.eu?subject=Request%20to%20access%20to%20DCF%20for%20TSE%20data%20collection&body=Dear%20Zoonoses%20Support,%0D%0Acould%20you%20please%20give%20me%20access%20as%20data%20provider%20to%20the%20TSE%20data%20collection?%0D%0AName:%0D%0ASurname:%0D%0AEmail:%0D%0AOrganization:%0D%0AOrganization%20country:%0D%0AOrganization%20website:%0D%0A%0D%0ABest%20regards,). If you are already registered and you forgot your password please follow this [link](https://sciencenet.efsa.europa.eu/sumt/pages/lostPassword.jsp) to obtain a new one.


## Tool installation and configuration

For the installation of the tool it is not required to own system administration rights.
Please follow the [installation guide](Installation) to install the tool.

At the first run you will be asked to fill in two forms:
* [Preferences](Preferences): Predefined default values to be used during the report editing. Predefined values are meant to ease the manual input of data (for recurrent information). The predefined values can be changed directly in the single records during the report editing (with the only exception of the "country" which should be fixed in a same report and for the same data provider).
* [User settings](Settings): The form contains the information related to the user and used to perform the data submission to EFSA DCF. If you do not own a valid DCF account please send an email to [Zoonoses Support](mailto:zoonoses_support@efsa.europa.eu?subject=Request%20to%20access%20to%20DCF%20for%20TSE%20data%20collection&body=Dear%20Zoonoses%20Support,%0D%0Acould%20you%20please%20give%20me%20access%20as%20data%20provider%20to%20the%20TSE%20data%20collection?%0D%0AName:%0D%0ASurname:%0D%0AEmail:%0D%0AOrganization:%0D%0AOrganization%20country:%0D%0AOrganization%20website:%0D%0A%0D%0ABest%20regards,).

## Help

![Help logo](https://github.com/openefsa/TSE-data-reporting-tool/blob/master/icons/help.png)

In each form of the tool, clicking on the icon it is possible to display an help explaining how to fill in needed data. The different pages of the help are also available in this wiki.

## Content of a monthly report

Data shall be included in the report related to the month in which the samples are collected/sampled even if the samples are tested later. To avoid double reporting it is recommended to report only final results. 
As an example: if a country has at the end of April 2016 all results available for the samples collected in February 2016 then these data need to be included in the February monthly report.

If a case is referred to the EURL and the related sample (samples) is (are) sent to the EURL for further discriminatory testing, the case can already be included in the monthly report to EFSA without konwing the final result of the analyses performed by the EURL. In this case, the data provider is required to send to EFSA the evaluation performed at country level and, if it is not possible to assess the type of TSE, the case should be tagged as _**inconclusive**_. Once received the final results from the EURL, the country shall update the related monthly report. 
For this reason, a monthly report cannot be considered in its final version until it contains one or more inconclusive cases. EFSA will periodically ask Member States to update reports containing inconclusive cases.

Each monthly report shall contain all the data related to samples taken within a certain month:
* [aggregated level data](AggregatedLevel);
* [individual level data](IndividualData);
* [genotyping data](GenotypingData).


