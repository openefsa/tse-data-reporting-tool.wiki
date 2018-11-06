![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

In order to complete level 1 for BSE, countries need to fill in the following columns (text in bold refers to mandatory fields which are represented with the asterisk symbol (*) aside the field name in the tool) and provide aggregated data calculated as specified in the BSE data preparation [page](https://github.com/openefsa/TSE-data-reporting-tool/wiki/BSE-Data):

* Data check, this field is not editable and contain error/warning messages which guide the user during the editing
* **Type**, this field is not editable and it is pre-populated with the "monitoring of BSE" option
* **Species**, automatically filled with ‘Cattle (Bos Taurus Bojanus)’. Please note that this field is editable and can be changed by choosing one of the following species (please contact zoonoses support to require other species to be included in the list):
  * African buffalo (Syncerus caffer Sparrman)
  * American buffalo (Bison bison L.)
  * Buffalo (Bubalus spp. C.H. Smith)
  * Cape buffalo (Syncerus caffer caffer) Sparrman)
  * Cattle (Bos Taurus Bojanus)
  * European buffalo (Bison bonasus)
  * Hybrids of genera Bison, Bos, Poëphagus 
  * Water buffalo (Bubalus bubalis)

* Husbandry system, the field is not editable and pre-populated with ‘Farmed’
* **Age class**, possible values are:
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

* **Target group**, available options are:
  * HS:  healthy slaughtered at abattoir and home killed for human consumption
  * FS:  fallen stock
  * EM:  eradication measures
  * AM:  clinical signs at ante mortem
  * ES:  emergency slaughter
  * SUS: clinical suspect animals

* **Sex**, editable field set by default with the value selected in the [Preferences](Preferences) in case a CWD record has been created otherwise pre-filled with "Mixed females and males"
* **First test type**, editable and automatically pre-filled with the test type selected during the [Preferences](Preferences) set up
* **First test**, editable and automatically pre-filled with the test selected during the [Preferences](Preferences) set up
* Herd/Flock status, not applicable for BSE aggregated data 
* PSUId, not applicable for BSE
* **Negative**, it refers to the total number (within the month) of negative animals
* **Positive**, it refers to the total number (within the month) of animals considered as positive cases.
* **Inconclusive**, it refers to the total number (within the month) of animals considered as inconclusive cases.
* Tested, automatically updated with the sum of the values entered in the fields ‘Negative’, ‘Positive’ and ‘Inconclusive’
* **Unsuitable**, the value present in this field it is assumed as the number of samples which haven't been tested and hence it is not included into the sum calculation under the "Tested" column
* ProgID, this field is automatically generated and identifies a unique combination of previous variables.
