Various home automation devices can be purchased that use your local network to communicate. Examples in my own network are webcams of various manufacture, and a wifi thermostat controlling my furnace. It is my intent that they communicate only with my always-on home automation computer. Here is your typical network configuration.
<img src='OneNetwork.gif' alt='network' />
Notice that your devices are connected, either wired or through wifi, to your home router, which is itself connected to the global internet. These devices can, and, (I found out accidentally) do, "phone home" silently and without any configuration on their owner's part. I was browsing the features on a newly purchased DSL router and saw that it had a firewall blocking feature. It could prevent devices in a range of IP addresses from communicating on the internet (as opposed to the intranet within my local automation network.) In addition, it had a logging feature that recorded when a device attempted to violate the firewall.

The result was eye-opening. My thermostat and one of my webcams attempted to phone home every few minutes. The thermostat attempted to connect, using a DNS lookup, to its manufacturer's website. The webcam dispensed with DNS and instead attempted connecting directly to a numeric IP listed as an address in China. I did not instrument my network any further to determine what they were going to phone home and talk about. But I did determine to isolate them more thoroughly than could be done using the router firewall. If it doesn't bother you that your webcam has the capacity to connect anywhere on the internet and pass along your IP address, your wifi password, and maybe your ftp server username and password, then you need not read any further down this page.
I set up an isolated wifi network that can communicate only within itself, and to the always-on PC
<img src='Hostapd.gif' alt='network' />
The Wifi card in AP mode is specialized in the sense that not all wifi cards can be set to AP (Access Point) mode. And software to run the card in AP mode might or might not be available on Windows and/or Linux. My own web searching focused on Linux because my always-on PC is running ubuntu. The single most useful page for Linux AP mode information is <a href='http://wireless.wiki.kernel.org/en/users/Documentation/hostapd'> hostapd website</a>.
I found both of these devices to work in AP mode: <ul>
    <li>Intel Dual Band Wireless-AC 7260
    <li> TP-LINK TL-WDN3800 Dual Band Wireless N600 PCI Express Adapter
</ul>
Its not obvious from the documentation that "dual band" means "either/or" 2.4G/5G host mode and not both at the same time. The hostapd setup takes a single channel number and channel 36 and above are 5G channels. For my own set of webcams and thermostats, the 5G support is of academic interest only as all of them are limited to the 2.4G channels. My thermostat is additionally limited to 802.11g (as opposed to the newer 802.11n protocol), which means hostapd must not be set in its "green field" mode, which excludes 802.11g backwards compatibility.

<h3>IP and netmask assignment</h3>
This page is not intended to be a tutorial on TCP/IP v4 routing. But we have the always-on PC set up with two network cards running concurrently. Making that work properly requires more than basic knowledge of TCP/IP routing. The TCP/IP standard has sufficient flexibility to make this work in many different ways, but, unfortunately, also sufficient flexibility that its easy to configure the always-on PC such that no network operates at all. The rest of this section is the tutorial this page is intended not to be.
<p>While it is possible to use automatically assigned IP addresses (DHCP) there are several reasons not to do so. You likely want the apache server on your always-on PC to put the same webcam in the same frame on downloaded web pages. To accomplish that, it needs a way to know which webcam is which, and one easy way to accomplish that is to assign static IPs to each of your webcams. A second reason to use static IPs on your hostapd network is that dynamic assignment means you have to figure out how to configure your always-on IP to run a DHCP server for that hostapd network.</p>
<p>Using static IPs means the network administrator (and that would be us--the author and readers of this page) has to know what IP address, and what netmask, and what gateway to assign to each device on the network. The key concept is that of distinct subnets: the always-on PC has two network interfaces and each must be on a distinct subnet. That is, each interface must have both a unique IP address, and the combination of IP address plus netmask on those two interfaces must be in distinct subnets. <i>The default settings for these for a one-interface PC are very possibly incompatible with this need for distinct subnets</i></p>
<p>Your router is certainly set up to use NAT, and that means your always-on PC has a "non-routing" IP address. (There are address numbers defined in the TCP/IP standard that are simply not routed across the global internet.) Your router almost certainly uses one of these two non-routing subnets:<br/>
<code>10.x.x.x with netmask 255.0.0.0</code> or<br/>
<code>192.168.x.x with netmask 255.255.0.0 </code><br/>
Its that netmask that can be wrong for the case of two interfaces on a PC. If you want to know why, fire up google and research netmask, but what follows is a cookbook answer that will work. For the hostapd wifi device, use the netmask descibed here, and for the "x+1" position, make the wifi interface IP differ from your other IP by adding one.<br/>
<code>10.x+1.x.x with netmask 255.255.0.0</code> or<br/>
<code>192.168.x+1.x with netmask 255.255.255.0 </code><br/>
That is, if your main IP interface IP address is 10.0.0.5 then use 10.1.0.5 for your wifi/hostapd interface, and use 255.255.0.0 for both netmasks. Or, if your main IP interface IP is 192.168.0.5, then use 255.255.255.0 for both netmasks, and use 192.168.1.5 for your wifi/hostapd interface.
</p>
<p> The devices on your hostapd network, then, must be in the same subnet as your wifi/hostapd interface. The numbers to use in the examples above would be 10.1.x.x or 192.168.1.x where "x" is anything you want, as long as no two devices share the same values for x. What to use for "gateway" and "dnsserver" on those foreign devices on your wifi/hostapd network? Give all of them your wifi/hostapd IP address, which is 10.1.0.5 or 192.168.1.5 in my examples here. For webcams that do motion detection and use ftp to upload movies or pictures, the ftp address, again, is this one belong to the wifi/hostapd interface.
</p>
<h3>A problem with webcam NTP</h3>
<p>
Webcams put nice time-stamps on their recorded video, but they have to know what time it is. You can run an NTP (network time protocol) server on your always-on PC and, on the webcam setup, again use that same wifi/hostapd IP address for the webcam NTP IP. But I had one webcam that does not accept a numeric IP address on its NTP setup. It insisted on a selection from among a few well-known NTP servers like time.windows.com and time.nist.gov, etc. My wifi/hostapd network is setup for the specific reason to prevent the webcam from communicating beyond the always-on PC. While it is possible to setup a firewall that routes specific requests using all kinds of selection criteria (e.g. see the linux firewall program <a href='http://github.com/ktsaou/firehol'>firehol</a>) a safer solution is to setup a dns server on the always-on PC that accepts a DNS lookup for, say, time.nist.gov, and, instead of returning that site's global IP address, just return the wifi/hostapd device IP. I used <a href='http://www.thekelleys.org.uk/dnsmasq/doc.html'>dnsmasq</a> for this purpose. Install it on ubuntu using </p><code>sudo apt-get install dnsmasq-base</code>. 
<p>The setup for dnsmasq is so simple I present it verbatim here from my /etc/dnsmasq.conf:</p>
<code><pre>
# dnsmasq configuration
# This is for home automation dns only on one interface
no-hosts
# only provide DNS on the wifi/hostapd network--nowhere else
listen-address=10.1.0.5
bogus-priv
no-resolv
no-poll
# lie about time.nist.gov: tell callers we are 
address=/time.nist.gov/10.1.0.5
no-dhcp-interface=wlan0
log-queries
log-facility=/var/log/dnsmasq.log
</pre>
</code>
<p>I added a reboot command using crontab -e: <code>@reboot /usr/sbin/dnsmasq</code> and that is enough to make my wlan0 interface look enough like time.nist.gov that my webcams will set their time without actually having any internet access.
</p>
<p><a href='Always-Available-Server'>Previous</a></p>

