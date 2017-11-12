![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

# User settings form

## Fill in the form
![Settings](https://github.com/openefsa/TSE-data-reporting-tool/blob/master/icons/settings.png)

Please fill in all the required information (all elements are mandatory):
* **_Username_**

Insert the username of your EFSA account.
* **_Password_**

Insert the password of your EFSA account. If you forgot your password please follow this [link](https://sciencenet.efsa.europa.eu/sumt/pages/lostPassword.jsp) to obtain a new one.
* **_Organisation Code_**

Insert the DCF organisation code assigned to your organisation. If you do not know the DCF organisation code, write an email to [Zoonoses Support](mailto:zoonoses_support@efsa.europa.eu?subject=Request%20of%20DCF%20organisation%20code&body=Dear%20Zoonoses%20Support,%0D%0Acould%20you%20please%20let%20me%20know%20which%20is%20the%20DCF%20organisation%20code%20assigned%20to%20my%20organisation?%0D%0AName:%0D%0ASurname:%0D%0AEmail:%0D%0AOrganization:%0D%0AOrganization%20country:%0D%0AOrganization%20website:%0D%0A%0D%0ABest%20regards,).

## Test the connection to DCF
![Settings](https://github.com/openefsa/TSE-data-reporting-tool/blob/master/icons/settings2.png)
* Once completed the input, the _**Data check**_ field changes to _**Locally validated**_.
* Right click on _**Locally validated**_ and select _**Test connection**_.

![Settings](https://github.com/openefsa/TSE-data-reporting-tool/blob/master/icons/settings3.png)

* If the inserted credentials are correct you will get the message **_Test succesfully completed_** 

![Settings](https://github.com/openefsa/TSE-data-reporting-tool/blob/master/icons/settingsOk.png)

* After few minutes, you will receive a notification in your inbox like the one below.

![Settings](https://github.com/openefsa/TSE-data-reporting-tool/blob/master/icons/settingsOk2.png)

* If the inserted credentials are not correct you will get an error message. In this case please check and retry.

![Settings](https://github.com/openefsa/TSE-data-reporting-tool/blob/master/icons/settingsErr.png)

* If you get Error 600 but you are able to correctly log into the EFSA Data Collection Framework ([DCF](https://dcf.efsa.europa.eu/dcf-war/dc)) please check the proxy configuration also for the application. 

The proxy host name and port for the application can be set in the _EFSA-TSE-data-submission-tool-installer-win-64_ \ _**app**_ _\config\proxyConfig.xml_ file ( _EFSA-TSE-data-submission-tool-installer-win-32_ \ _**app**_ _\config\proxyConfig.xml_ for 32-bit versions).  For details about possible settings see [this page](https://github.com/openefsa/TSE-data-reporting-tool/wiki/ProxyConfiguration).

* Click _**Save**_ to save the user settings.
