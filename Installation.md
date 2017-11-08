![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

# Installation Guide

## Downloading the installer
1. Create a local folder to store the TSE data submission tool. For example you can create a _**C:\EFSA**_ folder.
2. Download the installer by selecting the appropriate version for your operating system (if your system is running Windows 10 use the 64-bit version, if not, to check whether your computer is runninga 32-bit OS or 64-bit, please read this [guide from Microsoft](https://support.microsoft.com/en-us/help/827218/how-to-determine-whether-a-computer-is-running-a-32-bit-version-or-64) - the tool is currently available only for Windows platforms.):
* [64-bit version](https://github.com/openefsa/TSE-data-reporting-tool/releases/download/1.0.2/EFSA-TSE-data-submission-tool-installer-win-64bit.zip)
* [32-bit version](https://github.com/openefsa/TSE-data-reporting-tool/releases/download/1.0.2/EFSA-TSE-data-submission-tool-installer-win-32bit.zip)

3. The download should automatically start. Save the zip file in the target folder.

The installer will allow you to check, at every run, if a new release of the tool is available and, in case, you will be prompted for automatic updates.

### _Notes for EFSA internal users only:_
* create a folder _**D:\PortableApps**_ and install the tool in there;
* to avoid issues with the anti virus, open the config/proxyConfig.xml file contained in the application folder, and set as _Proxy.HostName_ the value _**tmgproxy.efsa.eu.int**_ and as _Proxy.Port_ the value _**8080**_. The configuration contents should appear as the following:

     \<entry key="Proxy.HostName"\>tmgproxy.efsa.eu.int\</entry\>  
     \<entry key="Proxy.Port"\>8080\</entry\>

## Extracting the installer
Unzip the downloaded file (you can use any tool handling .zip files such as WinZip, [7-Zip](http://www.7-zip.org/download.html) or WinRAR) and extract the files in the target folder.

The file extraction will create a sub-folder named _**EFSA-TSE-data-submission-tool-installer-win-64**_ (or _**EFSA-TSE-data-submission-tool-installer-win-32**_ depending the downloaded version). The folder contain also the launcher executable file.

## Launching the application
Double click the _**launcher**_ file to start the installation. This will automatically check on GitHub the latest available release of the TSE data submission tool and will download it into your local machine, hence make sure to have an available internet connection before launching the application. If a connection error occurs with an available internet connection, please check the application proxy configuration [here](ProxyConfiguration).

You will see a progress bar showing the installation progress. At the end of the process the tool will be automatically started. Moreover, the home page of this wiki will be opened in your default browser to guide you in using the application.

You will be required, at first run, to fill in the [preferences](Preferences) and [settings](Settings) forms.
For more information, check the related help pages.

Note that the application shall always be launched from the _**launcher**_ file in order to allow the system to check for updates.