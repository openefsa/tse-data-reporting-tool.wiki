![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

In order to complete Aggregated Data (level 1) for BSE (Other species), countries need to fill in the following columns and provide aggregated data calculated similarly as specified in the BSE data preparation [page](https://github.com/openefsa/TSE-data-reporting-tool/wiki/BSE-Data).

Please note that there are 3 types of group of columns:
* **Mandatory** (Bold font) columns which are represented with the asterisk symbol (*) aside each column header in the tool.
* **Conditional mandatory** (Bold and Italic font), these columns are mandatory in certain conditions and are represented with the tilde symbol (~) aside the field name in the tool.
* **Non Mandatory** all the rest of the fields which have not special symbol in the header name.

Here are listed all the columns for the BSE(Other species) aggregated data:
* Data check, this field is not editable and contain error/warning messages which guide the user during the editing
* **Type**, this field is not editable and it is pre-populated with the "monitoring of BSE (other species)" option
* **_Species_**, automatically filled with "Cattle (Bos Taurus Bojanus)". Please note that this field is editable and can be changed by choosing one of the following species (please contact zoonoses support to require other species to be included in the list):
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

* **_Husbandry system_**, the field, pre-populated with "Farmed", is editable only if a record of CWD or BSE (other species) is present
* **_Age class_**, possible values are:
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

* **_Target group_**, available options are:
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

* **Sex**, editable field set by default with the value selected in the [Preferences](Preferences) in case a CWD record has been created otherwise pre-filled with "Mixed females and males"
* **_First test type_**, editable and automatically pre-filled with the test type selected during the [Preferences](Preferences) set up
* **_First test_**, editable and automatically pre-filled with the test selected during the [Preferences](Preferences) set up
* **_Herd/Flock status_**, not applicable for BSE aggregated data 
* **_PSUId_**, not applicable for BSE
* **_Negative_**, it refers to the total number (within the month) of negative animals
* **_Positive_**, it refers to the total number (within the month) of animals considered as positive cases.
* **_Inconclusive_**, it refers to the total number (within the month) of animals considered as inconclusive cases.
* Tested, automatically updated with the sum of the values entered in the fields ‘Negative’, ‘Positive’ and ‘Inconclusive’
* **_Unsuitable_**, the value present in this field it is assumed as the number of samples which haven't been tested and hence it is not included into the sum calculation under the "Tested" column
* **ProgID**, this field is automatically generated and identifies a unique combination of previous variables.


<p align="right">
   <a href="CaseLevel" align="right">Next</a>
</p>
<p align="right">
   <a href="AggregatedLevel">Previous</a>
</p>