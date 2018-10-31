![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

In order to complete level 1 for Monitoring of BSE (other species), countries need to aggregate (by querying their respective databases) the following parameters (text in bold refers to mandatory fields):

* **Data check**, in this field are printed different warning messages which guide the user during the record data insertion 
* **Type**, this field is not editable and it is pre-populated with "monitoring of BSE (other species)"
* **Species**, this field is editable and can be filled with one of the following options:
The field is editable and can be changed if the species is different from the one that appears pre-populated. The available options are:
  * Squirrels (as animal) Sciuridae(family)
  * Cat (as animal) Felis catus
  * Cheetahs (as animal) Acinonyx jubatus
  * Foxes (as animal) Vulpes spp
  * Leopard (as animal) Panthera pardus
  * Lion (as animal) Panthera leo
  * Lynx (as animal) Lynx spp
  * American Mink (as animal) Neovison vison
  * Tiger (as animal) Panthera tigris
  * Raccoons (as animal) Procyon lotor
  * Antelopes (as animal) Bovidae (onlypart)
  * Oryx antelopes (as animal) Oryx spp
  * Eland (as animal) Taurotragus oryx

* **Farmed/Wild**, field not editable and "Farmed" option selected by default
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
  * Unknown

* _Target_, the surveillance stream for each of the sample. The available options are:
  * HS:  healthy slaughtered at abattoir and home killed for human consumption
  * FS:  fallen stock
  * EM:  eradication measures
  * AM:  clinical signs at ante mortem
  * ES:  emergency slaughter
  * SUS: clinical suspect animals
  * SHC: slaughtered for human consumption at abattoir and home kills for human
  * NSHC: not slaughtered for human consumption
  * RK: road/predator killed – only applicable for wild animals 
  * FC: fallen/culled  
  * HSNHC: hunted/slaughtered not fit for human consumption 
  * HSHC: hunted/slaughtered fit for human consumption

* **Sex**, pre-populated with ‘mixed females and males’
* _First test type_, automatically filled with the test type selected during the set up of [Preferences](Preferences)
* _First test_, automatically filled with the test type selected during the set up of [Preferences](Preferences)
* _Herd status_, this field is pre-filled with the "Non infected" option and it is not editable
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