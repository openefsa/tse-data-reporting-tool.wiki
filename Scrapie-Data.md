![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

In order to prepare Scrapie data, countries need to produce (by querying their respective databases) the following aggregated figures:  
* the number of _**negative tested animals**_;
* the number of positive tested animals for which the scrapie case type has been completely discriminated (_**positive cases**_);
* the number of positive tested animals for which the scrapie case type has not been completely discriminated (_**inconclusive cases**_);
* the _**total number of tested animals**_ (which is the sum of previous figures); 
* the number of _**unsuitable samples**_ (i.e. samples which were considered not suitable for testing, and for this reason not concurring in defining the total number of tested animals).

The query needs to ’group by’ tested animals according the following variables (see also the [context definition](https://github.com/openefsa/TSE-data-reporting-tool/wiki/Data-Preparation)): Country, Sampling year, Sampling month, Species, Age class, Target group, First test type, First test, Herd/Flock status.

The possible options for species are:
* Sheep (_Ovis aries_ L.)
* Goat (_Capra aegragus hircus_ L., _Capra hircus_ L.)

The husbandry system is always supposed to be "farmed".

The possible age classes are: 
* <18 months
* 18-47 months
* \>=48 months
* \>=18 months
* Unknown (not recommended)

The possible target groups are: 
* EM (eradication measures)
* AM (clinical signs at ante mortem)
* SUS (clinical suspect animals)
* SHC (slaughtered for human consumption at abattoir and home kills for human consumption)
* NSHC (not slaughtered for human consumption).

The options for the Herd/Flock status are:
  * infected
  * not infected

As an example, the outcome of the query could look like the figure below:


<p align="center">
    <img src="images/SCRAPIE.png" alt="Image"/>
</p>

This is an example of data set for Italy for the year 2018 to be prepared for submission of the Aggregated data (level 1) for scrapie in sheep in the TSE submission tool. The record shaded in grey contain positive animals (in total 14 animals detected in February (2), March (4), June (5) and May (3)). At least for these animals, additional variables need to be completed during the entry of the Sample level data (level 2) and during the entry of the Analytical test results (level 3) data.

Having the summary of your raw data as shown would facilitate the data entry in the Aggregated data level for Scrapie.


<p align="right">
   <a href="CWD-Data" align="right">Next</a>
</p>
<p align="right">
   <a href="BSE-Data">Previous</a>
</p>