![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

In order to complete level 1 for Scrapie (sheep and goats), countries need to fill in the following columns (text in bold refers to mandatory fields which are represented with the asterisk symbol (*) aside the field name in the tool) and provide aggregated data calculated as specified in the Scrapie data preparation [page](https://github.com/openefsa/TSE-data-reporting-tool/wiki/Scrapie-Data):

* Data check, this field is not editable and contain error/warning messages which guide the user during the editing
* **Type**, this field is not editable and it is pre-populated with the "monitoring of SCRAPIE" option
* **Species**, in this field it is possible to select one of the following options:
  * Sheep (Ovis aries L.)
  * Goat (Capra aegragus hircus L.$ Capra hircus L.)

* Husbandry system, the field is not editable and pre-populated with ‘Farmed’
* **Age class**, possible values are:
  * <18 months
  * 18-47 months
  * \>=48 months
  * \>=18 months
  * Unknown

* **Target group**, available options are:
  * EM: eradication measures
  * AM: clinical signs at ante mortem
  * SUS: clinical suspect animals
  * SHC: slaughtered for human consumption at abattoir and home kills for human
  * NSHC: not slaughtered for human consumption

* **Sex**, editable field set by default with the value selected in the [Preferences](Preferences) in case a CWD record has been created otherwise pre-filled with "Mixed females and males"
* **First test type**, editable and automatically pre-filled with the test type selected during the [Preferences](Preferences) set up
* **First test**, editable and automatically pre-filled with the test selected during the [Preferences](Preferences) set up
* **Herd/Flock status**, editable (pre filled with ‘not infected’). Available options are:
  * infected
  * not infected
* PSUId, not applicable for Scrapie
* **Negative**, it refers to the total number (within the month) of negative animals
* **Positive**, it refers to the total number (within the month) of animals considered as positive cases.
* **Inconclusive**, it refers to the total number (within the month) of animals considered as inconclusive cases.
* **Tested**, automatically updated with the sum of the values entered in the fields ‘Negative’, ‘Positive’ and ‘Inconclusive’
* **Unsuitable**, the value present in this field it is assumed as the number of samples which haven't been tested and hence it is not included into the sum calculation under the "Tested" column
* ProgID, this field is automatically generated and identifies a unique combination of previous variables.
