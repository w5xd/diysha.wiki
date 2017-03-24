There is no dedicated webcam support in diysha. But apache can be configured to securely forward webcam connections.  The two apache directives of special interest are <a href='http://httpd.apache.org/docs/2.2/mod/mod_alias.html'>Alias</a> and <a href='http://httpd.apache.org/docs/2.2/mod/mod_proxy.html'>ProxyPass</a>. Both of these directives open up security holes! If you used them, they must be accompanied by authorization directives that limit their access to connections that have supplied a username and password. Read about the authorization directives <a href='http://httpd.apache.org/docs/2.2/mod/core.html'>here</a>. 
<p/>I have successfully used <a href='http://www.lavrsen.dk/foswiki/bin/view/Motion/WebHome'>Motion</a>. However, it only works on Linux. And I have been unable to successfully configure VirtualBox USB support such that motion running in a virtual machine successfully accesses a webcam. (It says something about "memory mapped USB i/o is required".) So I won't try to explain a step-by-step for getting webcam support. 
<p>Motion creates some picture and movie files on disk. If you install Motion on the host system, you can arrange for the turnkeylinux machine to have access to the host system disk using the VirtualBox Guest Additions. I won't attempt to explain that in detail, but here is how you get started. You configure your VirtualBox to have Guest Additions support, get a console logged in on the turnkeylinux machine as root, and do this one time to install the file sharing support in the virtual machine:
<pre>mkdir /cdrom #where the virtual CDROM will be accessed
mkdir /root/vboxShare #where the virtual machine will find host files
mount -t iso9660 /dev/dvd /cdrom
/cdrom/VBoxLinuxAdditions.run 
</pre>
You must configure VirtualBox on the host to share some directory with the virtual machine. And then, inside the virutal machine, every time it boots, it needs to do this:
<pre>mount -t vboxsf vboxShare /root/vboxShare #the first "vboxShare" is a name that matches what the host setup</pre>
At this point, the virtual machine can access files on the host. Recognize that this is another security hole.
</p>
<p><a href='Always-Available-Server'>Next</a><br/></p>
<p><a href='Router-Setup'>Previous</a></p>
