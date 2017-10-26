<!DOCTYPE html>
<html>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<link rel="stylesheet" href="https://www.w3schools.com/w3css/4/w3.css">
<link rel="stylesheet" href="https://fonts.googleapis.com/css?family=Montserrat"> 
<body>
<img src="http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png"/><!--style="width:10%"-->
 
<!-- Page Content -->
<div class="w3-main w3-padding-large" style="margin-left:10%">

   <p>Go to <a href="Main">help main page.</a></p>
    
   <!-- Header -->
   <header class="w3-container w3-center" style="padding:12px 16px" id="home">
       <h1 class="w3-jumbo"><b>TSEs monitoring data (aggregated level)</b></h1>    
   </header>
  
   <h4>Aggregated level data should be specified prior detailing the different cases.</h4>
   <p>It is mandatory to fill in this information prior to be able to use the tool. The information can anyway be further edited and changed.</p>
    
    
   <div id="reportCreate">
       <h2>Creation of a monthly report</h2> 
       <p>A new report can be created within the tool by clicking the <b>File > New report</b> button. This will open a new window, which allows selecting the needed report information, 
	   that are, the report year and month. Note that the report country is automatically filled with the one selected in the tool preferences (see <a href="preferencesHelp.html">TSEs preferences</a> for further details).</p>
       <p>Once the report information are filled in, the <b>Create</b> button of the window will be enabled. Press this button to create the new required report into your local machine. 
	   Note that the tool will now automatically check if the report already exists in DCF, therefore an internet connection is required to perform this step. In case of already existing report, 
	   the application will raise a warning, suggesting which actions are needed to solve the encountered issue.</p>
       <p>At the end of this process, the new report is now created and can be opened (see <a href="#reportOpen">Opening a monthly report</a> for further details). In particular, 
	   a new report is stored in status  <b>Draft</b>, meaning that you can edit the report contents.</p>
   </div>
   
   <div>
		<h2 id="reportOpen">Opening a monthly report</h2>
		<p>A report needs to be opened in order to edit or see its contents with the tool. In particular, this can be done by clicking the <b>File > Open report</b> button, which allows opening a report by selecting it from the list of all the local reports present in your machine. More precisely, once the desired report is selected, just press the <b>Open</b> button placed below the reports list to effectively open the report in the tool. Opening a report will display its aggregated data (if present) into the main table, and it will enable the user interface and its related buttons based on the report status.</p>
		<h2 id="reportClose">Closing a monthly report</h2>
		<p>An opened report can be closed by clicking the <b>File > Close report</b> button, which is enabled only if a report is currently opened. 
			This action will remove all the report information from the user interface.</p>
   </div>
   
   <div id="reportEdit">
       <h2>Editing a monthly report</h2>
       <p></p>
       <h3>Adding a new aggregated row</h3>
       <h3>Deleting an aggregated row</h3>
       <h3>Specifying cases</h3>
   </div>
</body>
</html>
