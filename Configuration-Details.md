The diysha webserver is configured to access the particular hardware in your home using the HouseConfiguration.ini file.
Here is how you edit the diysha configuration for your own installation. Browse to the webmin URL as you have before.
<pre>https://192.168.1.104:12321</pre>
Use the Tools menu and select File Manager. 
<p align='center'><img alt='diysha Configure01' src='InstallScreens/Configure01.gif'/></p>
Browse to /var/HomeAutomation/HouseConfiguration.ini file. Highlight it, and then click the "Edit" icon to bring up an editor.
<p align='center'><img alt='diysha Configure01' src='InstallScreens/Configure02.gif'/></p>
Here are the as-shipped settings of HouseConfiguration.ini
<p align='center'><img alt='diysha Configure01' src='InstallScreens/Configure03.gif'/></p>
After making changes click the Save button, but the changes do not take effect until the next time apache starts. You can restart apache easily be rebooting the entire virtual machine this way. Use the System Menu/ Bootup and Shutdown.
<p align='center'><img alt='diysha webmin6' src='InstallScreens/webmin6.gif'/></p>
Scroll to the bottom of the view and click the Reboot button.
<p align='center'><img alt='diysha webmin7' src='InstallScreens/webmin7.gif'/></p>

<p><a href='Router-Setup'>Next</a></p>
<p><a href='Security-Review'>Previous</a></p>