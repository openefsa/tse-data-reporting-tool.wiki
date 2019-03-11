![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

In order to complete Aggregated Data (level 1) for Scrapie (sheep and goats), countries need to fill in the following columns and provide aggregated data calculated as specified in the Scrapie data preparation [page](https://github.com/openefsa/TSE-data-reporting-tool/wiki/Scrapie-Data).

Please note that there are 3 types of group of columns:
* **Mandatory** (Bold font) columns which are represented with the asterisk symbol (*) aside each column header in the tool.
* **Conditional mandatory** (Bold and Italic font), these columns are mandatory in certain conditions and are represented with the tilde symbol (~) next to the field name in the tool.
* **Non Mandatory** all the rest of the fields which have not special symbol in the header name.

Here are listed all the columns for the SCRAPIE aggregated data:
* Data check, this field is not editable and contain error/warning messages which guide the user during the editing
* **Type**, this field is not editable and it is pre-populated with the "monitoring of SCRAPIE" option
* **_Species_**, in this field, it is possible to select one of the following options:
  * Sheep (Ovis aries L.)
  * Goat (Capra aegragus hircus L. Capra hircus L.)

* **_Husbandry system_**, the field, pre-populated with "Farmed", is editable only if a record of CWD or BSE (other species) is present
* **_Age class_**, possible values are: 
  * <18 months
  * 18-47 months
  * \>=48 months
  * \>=18 months: this is the requirement according Regulation No. 999/2001;
  * Unknown

**It is encouraged (if possible) to use the classes 18-47 months and > 48 months instead of >18 months and Unknown**

* **_Target group_**, available options are:
  * EM: eradication measures
  * AM: clinical signs at ante mortem
  * SUS: clinical suspect animals
  * SHC: slaughtered for human consumption at abattoir and home killed for human
  * NSHC: not slaughtered for human consumption

* **Sex**, pre-filled with "Mixed females and males"
* **_First test type_**, editable and automatically pre-filled with the test type selected during the [Preferences](Preferences) set up
* **_First test_**, editable and automatically pre-filled with the test selected during the [Preferences](Preferences) set up
* **Herd/Flock status**, editable (pre-filled with "not infected"). Available options are:
  * infected
  * not infected

Please note that for Herd/Flock status 'not infected', each positive case must have the **index case** field set to 'Yes' into the sample cases (Level 2). The opposite situation is valid for Herd/Flock status "infected" (Index case = No). 

* **_PSUId_**, not applicable for Scrapie
* **_Negative_**, it refers to the total number of negative tested animals
* **_Positive_**, it refers to the total number of animals considered as positive cases.
* **_Inconclusive_**, it refers to the total number of animals considered as inconclusive cases.
* Tested, automatically updated with the sum of the values entered in the fields "Negative", "Positive" and "Inconclusive"
* **_Unsuitable_**, it refers to the total number of samples submitted for testing but which finally could not be tested (due to bad quality of samples) and hence it is not included into the sum calculation under the "Tested" column
* **_Allele 1_**, not applicable for Scrapie
* **_Allele 2_**, not applicable for Scrapie
* **ProgID**, this field (not editable) is automatically generated and identifies a unique combination of previous variables.


<p align="right">
   <a href="Sample-Level-Data-(Level-2)" align="right">Next</a>
</p>
<p align="right">
   <a href="Aggregated-Data-(Level-1)">Previous</a>
</p>