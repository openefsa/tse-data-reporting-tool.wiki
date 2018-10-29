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
In order to complete level 1 for BSE, countries need to aggregate (by querying their respective databases) the following parameters (text in bold refers to mandatory fields):  

* **Type**, pre-populated with ‘monitoring of BSE’
* **Species**, automatically filled with ‘Cattle (Bos Taurus Bojanus)’; please note that this field is editable and can be changed if a selection of a different species is needed with the following:
  * African buffalo (Syncerus caffer Sparrman)
  * American buffalo (Bison bison L.)
  * Buffalo (Bubalus spp. C.H. Smith)
  * Cape buffalo (Syncerus caffer caffer) Sparrman)
  * Cattle (Bos Taurus Bojanus)
  * European buffalo (Bison bonasus)
  * Hybrids of genera Bison, Bos, Poëphagus 
  * Water buffalo (Bubalus bubalis)

* **Farmed/Wild**, pre-populated with ‘Farmed’
* _Age_, here it is possible to select the age in months from the following list:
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

* _Target_, the surveillance stream for each of the sample. The available options are:
  * HS:  healthy slaughtered at abattoir and home killed for human consumption
  * FS:  fallen stock
  * EM:  eradication measures
  * AM:  clinical signs at ante mortem
  * ES:  emergency slaughter
  * SUS: clinical suspect animals

* **Sex**, pre-populated with ‘mixed females and males’
* _PSUId_, pre-populated with ‘Not applicable’. The field is not editable
* _Negative_, it refers to the final status of the sample/s
* _Positive_, it refers to the final status of the sample/s. Please note that if the entered number is not zero, the data check field will show the option ‘Check positive case number’
* _Inconclusive_: this field refers to the final status of the sample/s. Please note that if the entered number is not zero, the data check field will show the option ‘Check inconclusive case number’
* _Tested_, automatically updated with the sum of the values entered in the fields ‘Negative’, ‘Positive’ and ‘Inconclusive’
* _Unsuitable_, The value of this is not included in the total calculated in the field ‘Tested’ because it is assumed these samples have not been tested
* **ProgID**, this field is automatically generated and identifies univocally the context.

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