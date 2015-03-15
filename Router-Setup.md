<p><b><i>Defeating your router firewall is necessary, but potentially dangerous! </i></b></p>Routers are very good at keeping out unauthorized access, but, for the apache server to be visible to the internet outside, you must "punch a hole" in the firewall. Read and understand your router instructions before proceeding!
<p>
The final step is to expose the apache server running diysha to the internet via your home router. You'll have to read and understand your router instructions to make this happen. It is possible that your router does not even support this feature. In the one whose screens are pictured here, the setup page was named "Port Forwarding". This router has a set of "built in" forwarding rules, but none had ports 443 and 22 like I wanted, so I had to create my own rule.</p>

<p>You can see in this screen shot that my router has 192.168.1.104 available as a "PC Name" for accepting rules. In my particular installation, this is a VirtualBox virtual machine using the networkig "Bridged Adapter" setting. There is no actual PC at that address in my home network, but the way VirtualBox implements Bridged Adapter makes it appear to my router as if it were separate.</p>

<p align='center'><img alt='diysha router2' src='installScreens/router2.gif'/></p>

This is what the rule looks like. Note that port 22 is not required by diysha. It allows remote secure shell login, and is useful only if you want to remotely login and make configuration changes to diysha itself. Only port 443 is required for diysha. 

<p align='center'><img alt='diysha router' src='installScreens/router.gif'/></p>


<p><a href='Configuration-Details'>Previous</a></p>
<p><a href='Webcam-Support'>Next</a></p>
