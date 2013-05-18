The final step is to expose the apache server running diysha to the internet via your home router. You'll have to read and understand your router instructions to make this happen. It is possible that your router does not even support this feature. In the one whose screens are pictured here, the setup page was named "Port Forwarding". This router has a set of "built in" forwarding rules, but none had ports 443 and 22 like I wanted, so I had to create my own rule.

<p align='center'><img alt='diysha router2' src='InstallScreens/router2.gif'/></p>

This is what the rule looks like. Note that port 22 is not required by diysha. It allows remote secure share login, and is useful only if you want to remotely login and make configuration changes to diysha itself. Only port 443 is required for diysha. 

<p align='center'><img alt='diysha router' src='InstallScreens/router.gif'/></p>


<p><a href='wiki/Configuration-Details'>Previous</a></p>
