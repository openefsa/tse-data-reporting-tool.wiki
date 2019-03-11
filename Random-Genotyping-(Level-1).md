![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

When creating a new entry in Aggregated Data (level 1) for the "Random Genotyping" group of disease, all the fields will be automatically pre-filled by the tools (not editable) except for the **Allele 1** and the **Allele 2** fields which are mandatory.

* Data check, in this field are printed different warning messages which guide the user during the record data insertion 
* Type, it is pre-populated with the "random genotyping" option
* Species, pre-populated with "Sheep (Ovis aries L.)"
* Husbandry system, this field is pre-populated with "Farmed"
* Age class, this field is pre-populated with "Not applicable"
* Target, this field is pre-populated with "Not applicable"
* Sex, this field is pre-populated with "Mixed females and males"
* First test type, this field is pre-populated with "Molecular characterisation/Genotyping"
* First test, this field is pre-populated with "Genotyping"
* Herd/Flock status, this field is pre-filled with the "Not applicable"
* PSUId, this field is pre-populated with "Not applicable"
* Negative, this field is pre-populated with "Not applicable"
* Positive, this field is pre-populated with "Not applicable"
* Inconclusive, this field is pre-populated with "Not applicable"
* Tested, this field is editable and indicates the number of tested samples (pre-filled with value equal to zero) 
* Unsuitable, this field is pre-populated with "Not applicable"
* **Allele 1**, this field is editable and mandatory
* **Allele 2**, this field is editable and mandatory
* ProgID, this field is automatically generated.

With the new version of the TSE tool (v.1.2.4 or greater) it is allowed to insert more than one single Random genotyping record. Please note that the tool will accept only RGT records which differs from each other on the Allele 1 and Allele 2 fields. If this is not the case then the tool will notify the Data provider with an error message identifying the duplicate records for RGT.

In TSE tool (version lower then 1.2.3 or lower) if the Data provider tries to add more then one entry for "random genotyping" then the tool will not be able to create it showing the following warning message:

<p align="center">
    <img src="images/randGeno.png" alt="Image"/>
</p>

_That is not the case for the other three types, for which you will need to create a new entry for each different combination of fields of the context._


<p align="right">
   <a href="Sample-Level-Data-(Level-2)" align="right">Next</a>
</p>
<p align="right">
   <a href="Aggregated-Data-(Level-1)">Previous</a>
</p>