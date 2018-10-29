![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

Once you create a new report or open and existing one (as shown in the previous chapter), the first form that appears on the screen is always the ‘TSEs monitoring data (Aggregated Data Level)’. In order to be able to edit a report, please ensure it is in **Draft** status as shown in the figure below:

![](images/AggregatedLevel.png)

_Please check the [Toolbar]() section if you want to change the status of the specific currently opened report._

In order to create a new record into the Aggregated Data level, select from the drop down menu situated aside the **Add data related to** label one of the five group of disease:

* monitoring of BSE
* monitoring of SCRAPIE;
* monitoring of CWD
* random genotyping result data
* monitoring of BSE (other species) 

![](images/AggregatedLevel2.png)

Then click on **+ New row** button; this will generate new entry row with some of the fields pre-populated as follows (including the field ‘Type’ which replicates the choice of the point above). 

Here are listed the information to be collected for each group of disease selected into the the **Aggregated Data (Level 1)**:

## BSE (cattle)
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

## Scrapie (sheep and goats)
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

## CWD (cervids)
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