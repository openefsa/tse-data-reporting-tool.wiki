![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

In order to complete Aggregated Data (level 1) for CWD (cervids), countries need to fill in the following columns and provide aggregated data calculated as specified in the Scrapie data preparation [page](https://github.com/openefsa/TSE-data-reporting-tool/wiki/CWD-Data).

Please note that there are 3 types of group of columns:
* **Mandatory** (Bold font) columns which are represented with the asterisk symbol (*) aside each column header in the tool.
* **Conditional mandatory** (Bold and Italic font), these columns are mandatory in certain conditions and are represented with the tilde symbol (~) aside the field name in the tool.
* **Non Mandatory** all the rest of the fields which have not special symbol in the header name.

Here are listed all the columns for the CWD aggregated data:
* Data check, this field is not editable and contain error/warning messages which guide the user during the editing
* **Type**, this field is not editable and it is pre-populated with the "monitoring of CWD" option
* **_Species_**, in this field it is possible to select one of the following options (please contact zoonoses support to require other species to be included in the list):
  * European moose (Alces alces)
  * Fallow deer (Dama dama L.)
  * Mule deer (Odocoileus hemionus)
  * Musk ox (Ovibos moschatus)
  * Red Deer (Cervus elaphus)
  * Reeve’s Muntjac (Muntiacus reevesi)
  * Reindeer (Rangifer tarandus L.)
  * Roe deer (Capreolus capreolus L.)
  * Sika deer (Cervus Nippon)
  * White-tailed deer (Odocoileus virginianus)
  * Wild forest reindeer (Rangifer tarandus fennicus)

* **_Husbandry system_**, the field, pre-populated with "Farmed", is editable only if a record of CWD or BSE (other species) is present
* **_Age class_**, possible values are:
  * <12 months
  * \>=12 months
  * Unknown

* **_Target group_**, available options are:
  * SUS: clinical suspect animals
  * RK: road/predator killed – only applicable for wild animals 
  * FC: fallen/culled  
  * HSNHC: hunted/slaughtered not fit for human consumption 
  * NSHC: not slaughtered for human consumption


* **Sex**, editable field set by default with the value selected in the [Preferences](Preferences) in case a CWD record has been created otherwise pre-filled with "Mixed females and males" 
* **_First test type_**, editable and automatically pre-filled with the test type selected during the [Preferences](Preferences) set up
* **_First test_**, editable and automatically pre-filled with the test selected during the [Preferences](Preferences) set up
* **_Herd/Flock status_**, not applicable for CWD aggregated data
* **_PSUId_**, mandatory or not depending on the value set for the voice _CWD Extended Context_ in the [Preferences](Preferences)
* **_Negative_**, it refers to the total number (within the month) of negative animals
* **_Positive_**, it refers to the total number (within the month) of animals considered as positive cases.
* **_Inconclusive_**, it refers to the total number (within the month) of animals considered as inconclusive cases.
* Tested, automatically updated with the sum of the values entered in the fields "Negative", "Positive" and "Inconclusive"
* **_Unsuitable_**, the value present in this field it is assumed as the number of samples which haven't been tested and hence it is not included into the sum calculation under the "Tested" column
* **ProgID**, this field (not editable) is automatically generated and identifies a unique combination of previous variables.


<p align="right">
   <a href="Sample-Level-Data-(Level-2)" align="right">Next</a>
</p>
<p align="right">
   <a href="Aggregated-Data-(Level-1)">Previous</a>
</p>