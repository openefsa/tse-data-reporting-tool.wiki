![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

## For EFSA Users Using Windows 10
Please note that if you are an internal EFSA user who has received the Windows 10 update then the following steps should be followed in order to correctly install the TSE data reporting tool:

1. Click on the "Start" button (bottom left corner of the screen), search for "Software Center" and open it, as shown below:

   ![Start](images/start.PNG)

2. Now that the Software Centre is open, search for the "TSE data reporting tool" and select it

   ![Software Center](images/tse.PNG)

3. Click on the "Install" button located at the bottom right corner of the Software Centre screen

   ![Install](images/install.PNG)

_Please note that the Software Center will automatically create a shortcut of the TSE data reporting tool in the Desktop once the installation is complete._

In addition, note that the root folder that contains the files used by the tool are located in the following path: **C:\Users\your_username\AppData\Local\EFSA_TSE_x64**. 


If the AppData folder is not visible then follow the instructions described in this [link](https://support.microsoft.com/en-za/help/4028316/windows-view-hidden-files-and-folders-in-windows-10).

## For EFSA Users Using Windows 7 (or lower)
1. Create a local folder to store the TSE data reporting tool into the _D:\PortableApps_ folder so to avoid issues with the antivirus. For example, you can create a _**D:\PortableApps\EFSA_TSE_tool**_ folder.


<p align="center">
    <img src="images/install5.png" alt="Image"/>
</p>


2. Download the installer:
  * [TSE 32bit](https://github.com/openefsa/TSE-data-reporting-tool/releases/download/1.2.7/EFSA-TSE-data-submission-tool-installer-win-32bit.zip)
   * [TSE 64bit](https://github.com/openefsa/TSE-data-reporting-tool/releases/download/1.2.7/EFSA-TSE-data-submission-tool-installer-win-64bit.zip)

3. The download should automatically start. Once the download is completed, extract all the content of the zip file into the previously created _**D:\PortableApps\EFSA_TSE_tool**_ folder (using any tool able to handle .zip files such as WinZip, [7-Zip](http://www.7-zip.org/download.html) or WinRAR). The file extraction will create a sub-folder named _**EFSA-TSE-data-submission-tool-installer-win-64bit**_ .

   **_Pay attention to the name of the folder which must not contain spaces that can cause a general malfunction of the system._**

4. The extracted folder shall contain:

   * 2 folders named _**config**_ and _**jre1.8.0.111**_ 
   * 1 executable file _**launcher**_ (or _**launcher.exe**_).


<p align="center">
    <img src="images/install6.png" alt="Image"/>
</p>


5. Double click on the 'launcher.exe' file to start the installation. The launcher will automatically check on GitHub for the latest official release of the TSE data reporting tool and will install it into your local folder, hence make sure to have an available internet connection before launching the application. The time needed for the installation can vary from less than a minute to around 5 minutes, depending on the operating system and the internet connection. The program will automatically open at the end of the installation showing the 'Preferences' window as shown below: 


<p align="center">
    <img src="images/install3.png" alt="Image"/>
</p>

If no errors are shown, then continue to the [First Configuration](First-Configuration) section.

**_If a connection error occurs even when you are connected to internet_** (as an example you are able to use an internet browser such as Internet Explorer, Firefox or Chrome, but you get a connection error when you run the launcher), please modify the proxy configuration, as described [here](ProxyConfiguration).

_Note that the application shall always be launched from the **_launcher.exe_** file in order to allow the system to check for updates._

<p align="right">
   <a href="First-Configuration" align="right">Next</a>
</p>
<p align="right">
   <a href="Tool-Installation">Previous</a>
</p>