![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

![](images/5-preparation.svg)

Before allowing the submission of the data within the TSE submission tool, it is important to understand what kind of information need to be collected for BSE, Scrapie or CWD. These data must be collected separately at each level and hence then extracted in order to facilitate the analysis performed by the tool.

## Level 1
Here are listed the information to be collected for each group of disease in the **level 1**:

### BSE (cattle) data
In order to complete level 1 for BSE, countries need to aggregate (by querying their respective databases) the following parameters:  
* Number of negative tested animals
* number of positive tested animals
* number of inconclusive tested animals 
* number of samples not suitable for testing

The sum of the aggregated parameters is the total number of tested animals; then the query needs to be ’group by’ every tested animal: 
* Country
* sampling year
* sampling month
* species
* age class
* target group 
* analytical method.

As an example, the outcome of the query will look like the one bellow.

_Please note that a summary of raw data which looks one the one below would facilitate the data entry at level 1 for BSE._

![](images/level1_BSE.png)

### Scrapie (sheep and goats) data
In order to complete level 1 for Scrapie, countries need to aggregate (by querying their respective databases) the following parameters for sheep and goats:  
* Number of negative tested animals
* number of positive tested animals
* number of inconclusive tested animals
* number of samples not suitable for testing.

The sum of the aggregated parameters is the total number of tested animals; then the query needs to ’group by’ every tested animal according the following variables: 
* Country
* sampling year
* sampling month
* species (sheep or goat)
* age class
* flock status
* target group
* analytical method. 

As an example, the outcome of the query will look like the one bellow.

_Please note that a summary of raw data which looks one the one below would facilitate the data entry at level 1 for Scrapie._

![](images/level1_Scarpie.png)

### CWD (cervids) data
In order to complete level 1 for CWD, countries need to aggregate (by querying their respective databases) the following parameters for sheep and goats:  
* Number of negative tested animals
* number of positive tested animals
* number of tested animals as inconclusive
* number of samples that could not be tested during screening (quality insufficient). 

The sum of the aggregated parameters is the total number of tested animals; then the query needs to ’group by’ every tested animal according the following variables: 
* Country
* sampling year
* sampling month
* species (sheep or goat)
* age class
* husbandry system (semi-domesticated, wild, farmed)
* primary sampling Unit (PSUId)
* sex
* target group 
* analytical method.

As an example, the outcome of the query will look like the one bellow.

_Please note that a summary of raw data which looks one the one below would facilitate the data entry at level 1 for CWD._

![](images/level1_CWD.png)