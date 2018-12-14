![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

In order to prepare BSE data, countries need to produce (by querying their respective databases) aggregated data for the following metrics:  
* the number of _**negative tested animals**_;
* the number of positive tested animals for which the type of TSE has been completely discriminated (_**positive cases**_);
* the number of positive tested animals for which the type of TSE has not been completely discriminated (_**inconclusive cases**_);
* the _**total number of tested animals**_ (which is the sum of previous figures); 
* the number of _**unsuitable samples**_ (i.e. samples which were considered not suitable for testing, and for this reason not concurring in defining the total number of tested animals).

The query needs to ’group by’ tested animals according the following variables (see also the [context definition](https://github.com/openefsa/TSE-data-reporting-tool/wiki/Data-Preparation)): Country, Sampling year, Sampling month, Species, Age class, Target group, First test type, First test.

The possible target groups are: 
* HS (healthy slaughtered at abattoir and home killed for human consumption)
* FS (fallen stock)
* EM (eradication measures)
* AM (clinical signs at ante mortem)
* ES (emergency slaughter)
* SUS (clinical suspect animals).

The possible age classes are: 
* <24 months
* 24-35 months
* 36-47 months
* 48-59 months
* 60-71 months
* 72-83 months
* 84-95 months
* 96-107 months
* 108-119 months
* 120-131 months
* 132-143 months
* 144-155 months
* \>=156 months
* Unknown (not recommended)

The husbandry system is always supposed to be "farmed".

As an example, the outcome of the query could look like Figure below:


<p align="center">
    <img src="images/BSE.png" alt="Image"/>
</p>


This is an example of data set for Belgium for the year 2018 to be prepared for submission of Aggregated data (level 1)  for BSE in the TSE data reporting tool. The records shaded in grey contain positive and/or inconclusive animals (in total 2 (April and November)). At least for these animals, additional variables need to be completed during the entry of the Sample level data (level 2) data and during the entry of the Analytical test results (level 3) data.

Having the summary of your raw data as shown would facilitate the data entry in the Aggregated data level for BSE.


<p align="right">
   <a href="Scrapie-Data" align="right">Next</a>
</p>
<p align="right">
   <a href="Data-Preparation">Previous</a>
</p>