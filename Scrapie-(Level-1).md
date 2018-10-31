![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

In order to complete level 1 for Scrapie (sheep and goats), countries need to aggregate (by querying their respective databases) the following parameters (text in bold refers to mandatory fields):

* **Data check**, in this field are printed different warning messages which guide the user during the record data insertion 
* **Type**, this field is not editable and it is pre-populated with ‘monitoring of SCRAPIE’
* **Species**, in this field it is possible to select one of the following options:
  * Sheep (Ovis aries L.)
  * Goat (Capra aegragus hircus L.$ Capra hircus L.)

* **Farmed/Wild**, field not editable and pre-populated with ‘Farmed’
* _Age_, here it is possible to select the age in months from the following list:
  * <18 months
  * 18-47 months
  * \>=48 months
  * Unknown

* _Target_, the surveillance stream for each of the sample. The available options are:
  * EM: eradication measures
  * AM: clinical signs at ante mortem
  * SUS: clinical suspect animals
  * SHC: slaughtered for human consumption at abattoir and home kills for human
  * NSHC: not slaughtered for human consumption

* **Sex**, pre-populated with ‘mixed females and males’
* _First test type_, automatically filled with the test type selected during the set up of [Preferences](Preferences)
* _First test_, automatically filled with the test type selected during the set up of [Preferences](Preferences)
* _Herd status_, this field is pre-filled with the "Non infected" and it is editable 
* _PSUId_, this field is not editable and it is pre-populated with the "Not applicable" option
* _Negative_, it refers to the final status of the sample/s
* _Positive_, it refers to the final status of the sample/s. Please note that if the entered number is not zero, the data check field will show the option "Check positive case number"
* _Inconclusive_: this field refers to the final status of the sample/s. Please note that if the entered number is not zero, the data check field will show the option ‘Check inconclusive case number’
* _Tested_, automatically updated with the sum of the values entered in the fields ‘Negative’, ‘Positive’ and ‘Inconclusive’
* _Unsuitable_, the value present in this field it is assumed as the number of samples which haven't been tested and hence it is not included into the sum calculation under the "Tested" column
* **ProgID**, this field is automatically generated and identifies univocally the context.


<p align="right">
   <a href="CaseLevel" align="right">Next</a>
</p>
<p align="right">
   <a href="AggregatedLevel">Previous</a>
</p>