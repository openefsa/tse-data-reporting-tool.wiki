![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

After having inserted all the required fields for the TSE preferences, as shown in the previous section ([Preferences]()), a new window will be shown in which are required the user's information.


<p align="center">
    <img src="images/settings.png" alt="Image"/>
</p>


Please note that in this window all the fields are mandatory:
* **_Username_** insert the username of your EFSA account
* **_Password_**, insert the password of your EFSA account. If you forgot the password and you want to obtain a new one please follow this [link](https://sciencenet.efsa.europa.eu/sumt/pages/lostPassword.jsp)
* **_Organization Code_**, insert the DCF organisation code assigned to your organisation. If you do not know the DCF organisation code, write an email to [Zoonoses Support](mailto:zoonoses_support@efsa.europa.eu?subject=Request%20of%20DCF%20organisation%20code&body=Dear%20Zoonoses%20Support,%0D%0Acould%20you%20please%20let%20me%20know%20which%20is%20the%20DCF%20organisation%20code%20assigned%20to%20my%20organisation?%0D%0AName:%0D%0ASurname:%0D%0AEmail:%0D%0AOrganization:%0D%0AOrganization%20country:%0D%0AOrganization%20website:%0D%0A%0D%0ABest%20regards,).

_Please note that it is possible to check if the password was typed correctly by keeping pressed the _**Show password**_ button as shown below._


<p align="center">
    <img src="images/settings4.png" alt="Image"/>
</p>


Once completed the input, the _**Data check**_ field changes to _**OK**_.


<p align="center">
    <img src="images/settings2.png" alt="Image"/>
</p>


_Please note that for being sure that the connection has been properly configured by the tool it is suggested to click on the _**Test connection**_ button._

<p align="center">
    <img src="images/settings3.png" alt="Image"/>
</p>

If the inserted credentials are correct you will get the following message:


<p align="center">
    <img src="images/settingsOk.png" alt="Image"/>
</p>


After few minutes, you will receive a notification in your inbox like the one below:


<p align="center">
    <img src="images/settingsOk2.png" alt="Image"/>
</p>


The e-mail has an acknowledgement attached to it. Open it with your default internet browser in order to check if everything went right. A correct test must have the following statement in the Operation result log:


<p align="center">
    <img src="images/testConnectionOk.png" alt="Image"/>
</p>


A different message means that the test connection failed. In that case, please contact [Zoonoses Support](mailto:zoonoses_support@efsa.europa.eu?subject=Request%20to%20access%20to%20DCF%20for%20TSE%20data%20collection&body=Dear%20Zoonoses%20Support,%0D%0Acould%20you%20please%20give%20me%20access%20as%20data%20provider%20to%20the%20TSE%20data%20collection?%0D%0AName:%0D%0ASurname:%0D%0AEmail:%0D%0AOrganization:%0D%0AOrganization%20country:%0D%0AOrganization%20website:%0D%0A%0D%0ABest%20regards,) attaching the acknowledgement file received with the notification e-mail.

If you do not manage to see the acknowledgment, make sure you are using the internet explorer browser. If the problem persists, then open the acknowledgment .xml file with a text editor application (i.e. [Notepad++](https://notepad-plus-plus.org/download/v7.5.4.html)), and search inside it for the .xml node named _**opResLog**_. If the text content of this node is _**"The ‘Insert’ opType requires to provide a not empty dataset element. The system cannot perform the operation on the data collection TSE.TEST."**_ then the test connection was successfully completed.


<p align="center">
    <img src="images/ack.png" alt="Image"/>
</p>


If a different message is shown, please contact [Zoonoses Support](mailto:zoonoses_support@efsa.europa.eu?subject=Request%20to%20access%20to%20DCF%20for%20TSE%20data%20collection&body=Dear%20Zoonoses%20Support,%0D%0Acould%20you%20please%20give%20me%20access%20as%20data%20provider%20to%20the%20TSE%20data%20collection?%0D%0AName:%0D%0ASurname:%0D%0AEmail:%0D%0AOrganization:%0D%0AOrganization%20country:%0D%0AOrganization%20website:%0D%0A%0D%0ABest%20regards,) attaching the acknowledgement file received with the notification e-mail.

If the inserted credentials are not correct you will get one of the following error messages. In this case please check and retry.

<p align="center">
    <img src="images/settingsWrongUsername.png" alt="Image" width="350" height="250"/>
    <img src="images/settingsWrongPassword.png" alt="Image" width="350" height="250"/>
</p>


If you get the "Error 600" but you are able to correctly log into the EFSA Data Collection Framework ([DCF](https://dcf.efsa.europa.eu/dcf-war/dc)) please check the proxy configuration also for the application. 

The proxy host name and port for the application can be set in the _EFSA-TSE-data-submission-tool-installer-win-64_ \ _**app**_ _\config\proxyConfig.xml_ file ( _EFSA-TSE-data-submission-tool-installer-win-32_ \ _**app**_ _\config\proxyConfig.xml_ for 32-bit versions).  For details about possible settings see [this page](ProxyConfiguration).

Click the _**Save**_ button in order to save the user settings.

<p align="right">
   <a href="ProxyConfiguration" align="right">Next</a>
</p>
<p align="right">
   <a href="Preferences">Previous</a>
</p>