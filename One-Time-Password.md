The HTTP Basic authentication setup by the InstallDiysha script has the security weakness that, should your password be compromised, anyone can login as you until your password is changed at the diysha server. And that password-changing process requires someone that knows how to run the <a href='http://httpd.apache.org/docs/2.4/programs/htpasswd.html'>htpasswd</a> application.

There is freely-downloadable software that you can use to upgrade your website security to use one-time-password authentication. The diysha scripts already download, build and install the necessary mod_authn_otp into the turnkeylinux installation. If you prefer to do it yourself, the module is available here: <a href='https://code.google.com/p/mod-authn-otp/'>https://code.google.com/p/mod-authn-otp/</a>.

Rather than document the details of how to generate one-time-passwords, I refer you to this excellent one-page description of how to do so: <a href='https://www.cnysupport.com/index.php/free-stuff/using-google-authenticator-with-apache-mod_authn_otp'>https://www.cnysupport.com/index.php/free-stuff/using-google-authenticator-with-apache-mod_authn_otp</a>. 
<p align='center'><img alt='diysha otp01' src='installScreens/otp01.gif'/></p>
Click the Go! button and you get this.
<p align='center'><img alt='diysha otp02' src='installScreens/otp02.gif'/></p>
The Site Name and User Name do not have to conform to any external rules--just use a URL that makes sense for your diysha installation, and a user name for your user.

<p><a href='Security-Review'>Next</a><p>
<p><a href='Diysha-for-TurnKeyLinux'>Previous</a></p>
