Various home automation devices can be purchased that use your local network to communicate. Examples in my own network are webcams of various manufacture, and a wifi thermostat controlling my furnace. It is my intent that they communicate only with my always-on home automation computer. Here is your typical network configuration.
<img src='OneNetwork.gif' alt='network' />
Notice that your devices are connected, either wired or through wifi, to your home router, which is itself connected to the global internet. These devices can, and, (I found out accidentally) do, "phone home" silently and without any configuration on their owner's part. I was browsing the features on a newly purchased DSL router and saw that it had a firewall blocking feature. It could prevent devices in a range of IP addresses from communicating on the internet (as opposed to the intranet within my local automation network.) In addition, it had a logging feature that recorded when a device attempted to violate the firewall.

The result was eye-opening. My thermostat and one of my webcams attempted to phone home every few minutes. The thermostat attempted to connect, using a DNS lookup, to its manufacturer's website. The webcam dispensed with DNS and instead attempted connecting directly to a numeric IP listed as an address in China. I did not instrument my network any further to determine what they were going to phone home and talk about. But I did determine to isolate them more thoroughly than could be done using the router firewall.

I set up an isolated wifi network that can communicate only within itself, and to the always-on PC
<img src='Hostapd.gif' alt='network' />
The Wifi card in AP mode is specialized in the sense that not all wifi cards can be set to AP (Access Point) mode. And software to run the card in AP mode might or might not be available on Windows and/or Linux. My own web searching focused on Linux because my always-on PC is running ubuntu. The single most useful page for Linux AP mode information is <a href='http://wireless.wiki.kernel.org/en/users/Documentation/hostapd'> hostapd website</a>.
I found both of these devices to work in AP mode: <ul>
    <li>Intel Dual Band Wireless-AC 7260
    <li> TP-LINK TL-WDN3800 Dual Band Wireless N600 PCI Express Adapter
</ul>
Its not obvious from the documentation that "dual band" means "either/or" 2.4G/5G host mode and not both at the same time. The hostapd setup takes a single channel number and channel 36 and above are 5G channels. For my own set of webcams and thermostats, the 5G support is of academic interest only as all of them are limited to the 2.4G channels. My thermostat is additionally limited to 802.11g (as opposed to the newer 802.11n protocol), which means hostapd must not be set in its "green field" mode, which excludes 802.11g backwards compatibility.

<h3>network and net mask</h3>
This page is not intended to be a tutorial on TCP/IP v4 routing. But we have the always-on PC set up with two network cards running concurrently. Making that work properly requires more than basic knowledge of TCP/IP routing. The TCP/IP standard has sufficient flexibility to make this work in many different ways, but, unfortunately, also sufficient flexibility that its easy to configure the always-on PC such that no network operates at all.
<p><a href='Always-Available-Server'>Previous</a></p>
