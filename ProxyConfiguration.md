![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

# Custom Proxy Configuration
The proxy configuration allows setting a customized proxy address which will be used by the TSE application to open internet connections. Note that by default the TSE tool tries to configure the proxy address automatically, therefore the proxy configuration may be not required to launch properly the application.
If the application is not able to detect your proxy, you will receive a connection error, even if your machine is correctly connected to internet. In this case a manual proxy configuration is needed.

## Manual Configuration
The proxy host name and port can be set in the _**config\proxyConfig.xml**_ file, which is contained in the directory where the application was installed.  
This file contains the two entries in .xml format. In particular:
* put inside the _**Proxy.HostName**_ property the host name or the IP of your proxy
* put inside the _**Proxy.Port**_ property the port which is listened by your proxy

The final configuration should appear as the following:    
    \<entry key="Proxy.HostName"\>_**your.proxy.hostname**_\</entry\>     
    \<entry key="Proxy.Port"\>_**yourport**_\</entry\>     

Now the proxy is configured. Try to launch the application (see [Installation](Installation), Launching the application Section) to check if the connection works.
