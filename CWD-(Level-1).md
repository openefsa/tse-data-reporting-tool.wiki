![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

In order to complete Aggregated Data (level 1) for CWD (cervids), countries need to fill in the following columns and provide aggregated data calculated as specified in the Scrapie data preparation [page](https://github.com/openefsa/TSE-data-reporting-tool/wiki/CWD-Data).

Please note that there are 3 types of group of columns:
* **Mandatory (Bold font)** columns which are indicated with an asterisk symbol (*) in the column header.
* **Conditional mandatory** (Bold and Italic font), columns are mandatory in certain conditions and which are indicated with a tilde symbol (~) in the column header.
* **Non Mandatory** all the rest of the fields which have not special symbol in the column header.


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

* **_Husbandry system_**, possible values are:
  * farmed/captive
  * semi-domesticated
  * wild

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
* **Sex**, available options are:
  * female
  * male  
* **_First test type_**, editable and automatically pre-filled with the test type selected during the [Preferences](Preferences) set up
* **_First test_**, editable and automatically pre-filled with the test selected during the [Preferences](Preferences) set up
* **_Herd/Flock status_**, not applicable for CWD aggregated data
* **_PSUId_**, mandatory or not depending on the value defined in the the [Preferences](Preferences) set up. 
* **_Negative_**, it refers to the total number of negative tested animals
* **_Positive_**, it refers to the total number of animals considered as positive cases.
* **_Inconclusive_**, it refers to the total number of animals considered as inconclusive cases.
* Tested, automatically updated with the sum of the values entered in the fields "Negative", "Positive" and "Inconclusive"
* **_Unsuitable_**, it refers to the total number of samples submitted for testing but which finally could not be tested (due to bad quality of samples) and hence it is not included into the sum calculation under the "Tested" column
* **_Allele 1_**, not applicable for CWD
* **_Allele 2_**, not applicable for CWD
* **ProgID**, this field (not editable) is automatically generated and identifies a unique combination of previous variables.



<p align="right">
   <a href="Sample-Level-Data-(Level-2)" align="right">Next</a>
</p>
<p align="right">
   <a href="Aggregated-Data-(Level-1)">Previous</a>
</p>