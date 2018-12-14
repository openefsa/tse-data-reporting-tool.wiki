![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

In order to prepare CWD data, countries need to produce (by querying their respective databases) the following aggregated figures:  
* the number of _**negative tested animals**_;
* the number of positive tested animals for which the type of TSE has been completely discriminated (_**positive cases**_);
* the number of positive tested animals for which the type of TSE has not been completely discriminated (_**inconclusive cases**_);
* the _**total number of tested animals**_ (which is the sum of previous figures); 
* the number of _**unsuitable samples**_ (i.e. samples which were considered not suitable for testing, and for this reason not concurring in defining the total number of tested animals).

In order to aggregate the data as such, the MSs needs to "group by" tested animals according the following variables (see also the [context definition](https://github.com/openefsa/TSE-data-reporting-tool/wiki/Data-Preparation)): Country, Sampling year, Sampling month, Species, Age class, Target group, First test type, First test, Husbandry system (farmed, wild or semi-domesticated) and, if applicable, also Sex and Primary Sampling Unit (PSUId).

_Please note that the "Sex" and "PSUId" variables are mandatory, as specified in the [context definition](https://github.com/openefsa/TSE-data-reporting-tool/wiki/Data-Preparation), for the following MSs: Estonia, Finland, Latvia, Lithuania, Poland and Sweden._

The husbandry system options provided in the tool for CWD: 
* Farmed;
* Semi-domesticated;
* Wild.

As an example, the outcome of the query could look like Figure below:


<p align="center">
    <img src="images/CWD.png" alt="Image"/>
</p>

This is an example of data set for Sweden for the year 2018 to be prepared for submission of Aggregated data (level 1) for CWD in the TSE submission tool. The record shaded in grey contains a positive animal (one Reindeer tested in June from road kill). At least for these animals, additional variables need to be completed during the entry of Sample level data (level 2) and during the entry of the Analytical test results (level 3) data.

Having the summary of your raw data as shown would facilitate the data entry in the Aggregated data level for CWD.


<p align="right">
   <a href="Report-Editing" align="right">Next</a>
</p>
<p align="right">
   <a href="Scrapie-Data">Previous</a>
</p>