![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

<p align="center">
    <img src="images/5-preparation.svg" alt="Image"/>
</p>

The tool aims to minimize the need to re-type the same information more than once and the user is guided through the different levels, which are: Aggregated Data (Level 1), Sample Level Data (Level 2) and Analytical Test Results (Level 3).

_Please note that if data are available in electronic format in a centralized database within the MS, we suggest you to implement, in collaboration with your IT department, an automatic procedure for the creation of XML files and their upload to DCF. The source code of the TSE data reporting tool is made available in GitHub and can be freely re-used and modified as needed._ 

Before starting to edit a report in the TSE data reporting tool, it is important to understand what kind of information need to be reported for BSE, Scrapie and CWD.

_**Please carefully go through the following sections that explain which type of aggregation, for the different animal species, are required to produce aggregated data according to the TSE data collection requirements**_

Aggregated figures shall be calculated by grouping individual results based on a set of variables. This set is called _**context**_, as also referred in the [technical report](https://www.efsa.europa.eu/en/supporting/pub/en-1153) produced by EFSA in 2016. The variables of the context are the following ones (the first 3 also identify the report):
* _**Reporting/Sampling country**_ (this is set in [Preferences](https://github.com/openefsa/TSE-data-reporting-tool/wiki/Preferences) in the tool);
* _**Reporting/Sampling year**_; 
* _**Reporting/Sampling month**_;
* _**Target group**_;
* Animal _**Species**_;
* _**Husbandry system**_ (e.g. farmed/captive,semi-domesticated or wild);
* _**Age class**_;
* _**First test type**_ (i.e. the analytical method type of the first test used, in general _screening_);
* _**First test**_ (i.e. the first test used).

For Scrapie in sheep and goats also the following variable is considered part of the context:
* _**Herd/Flock status**_ (the status of the herd/flock can be _infected_ or _not infected_).

For CWD in cervids, also the following variable can be considered part of the context (_according Regulation No 999/2001, it is mandatory for Estonia, Finland, Latvia, Lithuania, Poland and Sweden to report aggregated data distinguishing the sex of the tested cervids. Also other countries can provide the information if data are available_):
* _**Sex**_ of the animal;
* _**PSU Id**_ (i.e. the identifier of the Primary Sampling Unit.

_The tool allows to configure in [preferences](https://github.com/openefsa/TSE-data-reporting-tool/wiki/Preferences) if the context for CWD should take into account or not these additional (see variable _**CWD Extended context**_)_.

<p align="right">
   <a href="BSE-Data" align="right">Next</a>
</p>
<p align="right">
   <a href="Report">Previous</a>
</p>