![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

In order to complete the Aggregated Data (level 1) for BSE, reporting countries need to populate the following fields with aggregated data as specified in the BSE data preparation [page](https://github.com/openefsa/TSE-data-reporting-tool/wiki/BSE-Data).

The fields for the monitoring of BSE in the aggregated data level are:

* **Data check**, not editable and contain error/warning messages which guide the user during the submission of the data
* **Type***: not editable and is pre-populated with "monitoring of BSE"
* **_Species_***, automatically filled with "Cattle (_Bos taurus _Bojanus)". This field is editable and can be changed by choosing one of the following species (please contact zoonoses_support@efsa.europa.eu to require other species to be included in the list):
  * African buffalo (_Syncerus caffer_ Sparrman)
  * American buffalo (_Bison bison_ L.)
  * Buffalo (_Bubalus_ spp. C.H. Smith)
  * Cape buffalo (_Syncerus caffer caffer_ Sparrman)
  * Cattle (_Bos taurus_ Bojanus)
  * European buffalo (_Bison bonasus_)
  * Hybrids of genera Bison, Bos, Bubalus and Poëphagus 
  * Water buffalo (_Bubalus bubalis_)

* **_Husbandry system_***, pre-populated with "Farmed". 
* **_Age class_~**, the available options are those specified in Regulation (EU) 999/2001:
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

 It is encouraged not to use 'Unknown'. If used, only maximum 5% of the submitted samples in the monthly report may have 'unknown' age class. 

* **_Target group~_**, available options are:
  * HS:  healthy slaughtered at abattoir and home killed for human consumption
  * FS:  fallen stock
  * EM:  eradication measures
  * AM:  clinical signs at ante mortem
  * ES:  emergency slaughter
  * SUS: clinical suspect animals

* **Sex**: pre-populated with "Mixed females and males"
* **_First test type~_**, editable but automatically populated with "**Screening**"
* **_First test~_**, editable but automatically populated with the test selected during the [Preferences](Preferences) set up as Screening test
* **_Herd/Flock status~_**, prepopulated with "**Not applicable**"
* **_PSUId~_**, prepopulated with "**Not applicable**"
* **_Negative~_**, the total number of negative tested animals
* **_Positive~_**, the total number of animals confirmed positive
* **_Inconclusive~_**, the total number of animals considered as inconclusive cases or for which there are not final results yet. Remember not to submit the report until you have final results for all your cases.
* **_Unsuitable_**, it refers to the total number of samples submitted for testing but which finally could not be tested (due to the low quality of samples) and hence it is not included into the sum calculation under the "Tested" column
* **Tested**, automatically populated with the sum of the values entered in the fields "Negative~", "Positive~" and "Inconclusive~".
* **Unsuitable **, the total number of samples submitted for testing but which finally could not be tested (due to the low quality of samples) and hence it is not included in the "Tested" field.
* **_Allele 1_**, prepopulated with "**Not applicable**"
* **_Allele 2_**, prepopulated with "**Not applicable**"
* **ProgID**, not editable. It is automatically generated and identifies a unique combination of previous variables.


<p align="right">
   <a href="Sample-Level-Data-(Level-2)" align="right">Next</a>
</p>
<p align="right">
   <a href="Aggregated-Data-(Level-1)">Previous</a>
</p>