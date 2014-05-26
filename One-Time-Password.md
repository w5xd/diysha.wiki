The HTTP Basic authentication setup by the InstallDiysha script has the security weakness that, should your password be compromised, anyone can login as you until your password is changed at the diysha server. And that password-changing process requires someone that knows how to run the <a href='http://httpd.apache.org/docs/2.4/programs/htpasswd.html'>htpasswd</a> application.

There is freely-downloadable software that you can use to upgrade your website security to use one-time-password authentication. The diysha scripts already download, build and install the necessary mod_authn_otp into the turnkeylinux installation. If you prefer to do it yourself, the module is available here: <a href='https://code.google.com/p/mod-authn-otp/'>https://code.google.com/p/mod-authn-otp/</a>.

<p><a href='Security-Review'>Next</a><p>
<p><a href='Diysha-for-TurnKeyLinux'>Previous</a></p>
