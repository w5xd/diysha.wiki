The HTTP Basic authentication setup by the InstallDiysha script has the security weakness that, should your password be compromised, anyone can login as you until your password is changed at the diysha server. And that password-changing process requires someone that knows how to run the <a href='http://httpd.apache.org/docs/2.4/programs/htpasswd.html'>htpasswd</a> application.

There is freely-downloadable software that you can use to upgrade your website security to use one-time-password authentication. The diysha scripts already download, build and install the necessary mod_authn_otp into the turnkeylinux installation. If you prefer to do it yourself, the module is available here: <a href='https://code.google.com/p/mod-authn-otp/'>https://code.google.com/p/mod-authn-otp/</a>.

Rather than document the details of how to generate one-time-passwords, I refer you to this excellent one-page description of how to do so: <a href='https://www.cnysupport.com/index.php/free-stuff/using-google-authenticator-with-apache-mod_authn_otp'>https://www.cnysupport.com/index.php/free-stuff/using-google-authenticator-with-apache-mod_authn_otp</a>. 
<p align='center'><img alt='diysha otp01' src='installScreens/otp01.gif'/></p>
The Site Name and User Name do not have to conform to any external rules--just use a URL that makes sense for your diysha installation, and a user name for your user. Click the Go! button and you get this.
<p align='center'><img alt='diysha otp02' src='installScreens/otp02.gif'/></p>
I use <a href='https://play.google.com/store/apps/details?id=org.fedorahosted.freeotp'>FreeOTP</a> on Android for installing this key and then for generating one time passwords. All you need, however, is a password generated (per the <a href='https://code.google.com/p/mod-authn-otp/'>mod_authn_otp</a> documentation) via the <a href='http://en.wikipedia.org/wiki/HOTP'>HOTP/OATH</a> algorithm defined in <a href='http://www.ietf.org/rfc/rfc4226.txt'>RFC 4226</a>. There are various apps available on various platforms that conform.

To support this one time password on your diysha apache installation, you'll need to login to the Web shell on your turnkeylinux install. On my system, it is here: https://192.168.1.102:12320. I login as "root" and with the username I choose when I first booted the turnkeylinux core install. Then type in these commands:
<pre>apachectl -k stop
ln -s /etc/apache2/mods-available/authn_otp.load /etc/apache2/mods-enabled/</pre>
which stops the running apache web server, and then enables loading of the OTP apache module.
Now append the string you got from your username to the file htotpusers this way:
<pre>echo "<b>HOTP/T30 Rumplestiltskin - 6E6372F58581B5A5FE84</b>" >> /var/HomeAutomation/httpd/conf/htotpusers </pre>
The <b>echo</b> command with the <b>&gt;&gt;</b> redirection appends the line to the htotpusers file that the diysha installation uses. There are more options you can put in the htotpusers file. See the mod_authn_otp module for how include both a PIN and an one-time-password.
<p>Now restart the apache web server.</p>
<pre>apachectl -k start</pre>
Here is what the screen looks like:
<p align='center'><img alt='diysha otp01' src='installScreens/otp03.gif'/></p>
Now when you browse to your web page, you'll have to run your OTP generator on your smartphone (FreeOTP in my case) and type that password.
<p><a href='Security-Review'>Next</a><p>
<p><a href='Diysha-for-TurnKeyLinux'>Previous</a></p>
