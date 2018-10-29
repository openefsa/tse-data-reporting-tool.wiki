![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

## Installation process for external EFSA's users
1. Create a local folder to store the EFSA TSE. For example you can create a _**C:\EFSA**_ folder.


<p align="center">
    <img src="images/install1.png" alt="Image"/>
</p>


2. Download the installer by selecting the appropriate version for your operating system. Check whether your computer is running a 32-bit OS or 64-bit by following the [guide from Microsoft](https://support.microsoft.com/en-us/help/827218/how-to-determine-whether-a-computer-is-running-a-32-bit-version-or-64):
   * [TSE 32bit](https://github.com/openefsa/TSE-data-reporting-tool/releases/download/1.1.1/EFSA-TSE-data-submission-tool-installer-win-32bit.zip)
   * [TSE 64bit](https://github.com/openefsa/TSE-data-reporting-tool/releases/download/1.1.1/EFSA-TSE-data-submission-tool-installer-win-64bit.zip)

3. The download should automatically start. Once the download is completed, extract all the content of the zip file into the previous created _**C:\EFSA**_ folder (using any tool able to handle .zip files such as WinZip, [7-Zip](http://www.7-zip.org/download.html) or WinRAR). The file extraction will create a sub-folder named _**EFSA-TSE-data-submission-tool-installer-win-32bit**_ (or _**EFSA-TSE-data-submission-tool-installer-win-64bit**_ depending the downloaded version).

   **_Pay attention to the name of the folder which must not contain spaces that can cause a general malfunction of the system._**

4. Enter inside the extracted folder which shall contains:

   * 2 folders named _**config**_ and _**jre1.8.0.152**_ (_**jre1.8.0.111**_ if you installed the 64-bit version)
   * 1 executable file _**launcher**_ (or _**launcher.exe**_).


<p align="center">
    <img src="images/install2.png" alt="Image"/>
</p>


5. Double click on the 'launcher.exe' file to start the installation. This will automatically check on GitHub for the latest official release of the EFSA TSE and will download it into your local computer, hence make sure to have an available internet connection before launching the application. Once complete, the program will automatically open (allow up to 5 minutes for this depending on the operating system) the main page together with the 'Preferences' window as shown below: 


<p align="center">
    <img src="images/install3.png" alt="Image"/>
</p>


   If you can see the main page correctly without having received any error, then continue this guide by following the [First Configuration](First-Configuration) section.

6. If the following error message appears after launching the application then you do not have
admin rights to your computer. You can either try to install the software in the D drive as
explained in the following section [Installation process for internal EFSA's users](), or refer to the Information Technology (IT) colleagues in your organisation.


<p align="center">
    <img src="images/install4.png" alt="Image"/>
</p>


**_If a connection error occurs even when you are connected to internet_** (as an example you are able to use an internet browser such as Internet Explorer, Firefox or Chrome, but you get a connection error when you run the launcher), please modify the proxy configuration, as described [here](ProxyConfiguration).

_Note that the application shall always be launched from the **_launcher.exe_** file in order to allow the system to check for updates._

<p align="right">
   <a href="First-Configuration" align="right">Next</a>
</p>
<p align="right">
   <a href="Installation">Previous</a>
</p>