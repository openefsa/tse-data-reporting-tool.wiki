![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

In order to complete Aggregated Data (level 1) for Scrapie (sheep and goats), reporting countries need to populate the following fields with aggregated data calculated as specified in the Scrapie data preparation [page](https://github.com/openefsa/TSE-data-reporting-tool/wiki/Scrapie-Data).

The fields for the monitoring of SCRAPIE in the aggregated data level are:
* **Data check**, not editable and contain error/warning messages which guide the user during the editing
* **Type***, not editable and is pre-populated with "monitoring of scrapie"
* **_Species_***, editable and can be changed by choosing one of the following species:
  * Sheep (_Ovis aries_ L.)
  * Goat (_Capra aegragus hircus_ L. _Capra hircus_ L.)

* **_Husbandry system_***, pre-populated with "Farmed".
* **_Age class~_**, the available options are: 
  * <18 months
  * 18-47 months
  * \>=48 months
  * \>=18 months: this is the requirement according Regulation No. 999/2001;
  * Unknown

**It is encouraged (if possible) to use the classes 18-47 months and > 48 months instead of >18 months and Unknown**

* **_Target group~_**, available options are:
  * EM: eradication measures
  * AM: clinical signs at ante mortem
  * SUS: clinical suspect animals
  * SHC: slaughtered for human consumption at abattoir and home killed for human
  * NSHC: not slaughtered for human consumption

* **Sex***, prepopulated with "Mixed females and males"
* **_First test type~_**, editable but automatically pre-filled "**Screening**"
* **_First test~_**, editable but automatically populated with the test selected during the [Preferences](Preferences) set up as Screening test
* **Herd/Flock status~**, editable but pre-populated with "Not infected". The available options are: 
  * infected
  * not infected

Please note that cases reported in Herd/Flock status 'Not infected' should be reported as index cases (Index case = Yes) and cases reported in Herd/Flock status "infected" should be reported as non-index cases (Index case = No).

* **_PSUId~_**, prepopulated with "not applicable"
* **_Negative~_**, the total number of negative tested animals
* **_Positive~_**, the total number of animals confirmed positive.
* **_Inconclusive~_**, the total number of animals considered as inconclusive cases or for which there are not final results yet. Remember not to submit the report until you have final results for all your cases.
* **Tested**, automatically populated with the sum of the values entered in the fields "Negative", "Positive" and "Inconclusive"
* **_Unsuitable~_**, the total number of samples submitted for testing but which finally could not be tested (due to bad quality of samples) and hence it is not included into the sum calculation under the "Tested" column
* **_Allele 1_**, prepopulated with "not applicable"
* **_Allele 2_**, prepopulated with "not applicable"
* **ProgID**, not editable. It is automatically generated and identifies a unique combination of previous variables.


<p align="right">
   <a href="Sample-Level-Data-(Level-2)" align="right">Next</a>
</p>
<p align="right">
   <a href="Aggregated-Data-(Level-1)">Previous</a>
</p>