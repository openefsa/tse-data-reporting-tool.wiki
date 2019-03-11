![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

In order to complete the Aggregated Data (level 1) for BSE, countries need to fill in the following columns and provide aggregated data calculated as specified in the BSE data preparation [page](https://github.com/openefsa/TSE-data-reporting-tool/wiki/BSE-Data).

Please note that there are 3 types of group of columns:
* **Mandatory** (Bold font) columns which are indicated with an asterisk symbol (*) in the column header.
* **Conditional mandatory** (Bold and Italic font) columns are mandatory in certain conditions and which are indicated with a tilde symbol (~) in the column header.
* **Non Mandatory** all the rest of the fields which have not special symbol in the column header.

Here are listed all the columns for the **BSE aggregated data**:
* Data check, this field is not editable and contain error/warning messages which guide the user during the submission of the data
* **Type**, this field is not editable and it is pre-populated with the "monitoring of BSE" option
* **_Species_**, automatically filled with "Cattle (Bos Taurus Bojanus)". This field is editable and can be changed by choosing one of the following species (please contact zoonoses support to require other species to be included in the list):
  * African buffalo (Syncerus caffer Sparrman)
  * American buffalo (Bison bison L.)
  * Buffalo (Bubalus spp. C.H. Smith)
  * Cape buffalo (Syncerus caffer caffer Sparrman)
  * Cattle (Bos Taurus Bojanus)
  * European buffalo (Bison bonasus)
  * Hybrids of genera Bison, Bos, Poëphagus 
  * Water buffalo (Bubalus bubalis)

* **_Husbandry system_**, the field, pre-populated with "Farmed". 
* **_Age class_**, possible values are those according Regulation No. 999/2001:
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
  * Unknown : **it is encouraged not to use unknown** If used, only maximum 5% of the submitted samples in the monthly report may have 'unknown' age class. 

* **_Target group_**, available options are:
  * HS:  healthy slaughtered at abattoir and home killed for human consumption
  * FS:  fallen stock
  * EM:  eradication measures
  * AM:  clinical signs at ante mortem
  * ES:  emergency slaughter
  * SUS: clinical suspect animals

* **Sex**: pre-filled with "Mixed females and males", not applicable for BSE aggregated data
* **_First test type_**, editable and automatically pre-filled with the test type selected during the [Preferences](Preferences) set up
* **_First test_**, editable and automatically pre-filled with the test selected during the [Preferences](Preferences) set up
* **_Herd/Flock status_**, not applicable for BSE aggregated data 
* **_PSUId_**, not applicable for BSE
* **_Negative_**, it refers to the total number of negative tested animals
* **_Positive_**, it refers to the total number of animals considered as positive cases.
* **_Inconclusive_**, it refers to the total number of animals considered as inconclusive cases.
* Tested, automatically updated with the sum of the values entered in the fields "Negative", "Positive" and "Inconclusive"
* **_Unsuitable_**, it refers to the total number of samples submitted for testing but which finally could not be tested (due to the low quality of samples) and hence it is not included into the sum calculation under the "Tested" column
* **_Allele 1_**, not applicable for BSE
* **_Allele 2_**, not applicable for BSE
* **ProgID**, this field (not editable) is automatically generated and identifies a unique combination of previous variables.


<p align="right">
   <a href="Sample-Level-Data-(Level-2)" align="right">Next</a>
</p>
<p align="right">
   <a href="Aggregated-Data-(Level-1)">Previous</a>
</p>