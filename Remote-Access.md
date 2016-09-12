Setting up your Virtual Private Network (VPN)
---------------------------------------------

To get into the CAMH network from outside, you will need a 'soft VPN token' from IMG. To get this, fill out this form:

    /projects/admin/documents/remote-access/vpn-account-request-form.doc

and get it back to one of the admins. Someone from IMG will get in touch to configure an app on your phone that is linked to your identity.

Next, you will need to install [shrewsoft VPN client](https://www.shrew.net/software) on your personal computer. When it is installed, import the 'camh crypto card' file found here (you might need to change the 'file type' filter to include all files, or `.pcf`, in the bottom right hand corner):

    /projects/admin/documents/remote-access/vpn-camh-cryptocard.pcf

Next, click 'connect' while highlighting your new CAMH connection in shrewsoft. You will be asked for your username and password. This will be your CAMH official username (i.e., joseph_viviano) and the **8-digit one-time password given to you by the app on your phone (e.g., 12345678).** You cannot log into the VPN using your normal CAMH password.

If the VPN client shows 'tunnel enabled' or similar, you are now connected to the CAMH network. To test this, you can shell into your favorite computer like so:

    ssh -X jviviano@nissl.camhres.ca 

Mac (OSX) users
---------------

There isn't a graceful Cisco VPN solution for OSX at the moment. Also, the steps required to set up Shrewsoft VPN is different for each version of OSX.

**For all (known) Macs**

1. Before you install Shrew Soft, install dependency [LGPL Qt]( http://files.linux-addicted.net/qtproject/archive/qt/4.7/qt-mac-opensource-4.7.1.dmg) and [TAP](https://sourceforge.net/projects/tuntaposx/files/tuntap/20150118/tuntap_20150118.tar.gz/download?use_mirror=pilotfiber)
2. Install Shrew Soft from [here](http://www.shrew.net/download/vpn/vpn-client-install.dmghttp://www.shrew.net/download/vpn/vpn-client-install.dmg)
3. Instead of sshing to your computer name `ssh -X yourname@computername.camhres.ca`, you may need to identify your computer by IP `ssh -X yourname@XXX.XX.XXX.XX`.

**For OSX 10.11**

http://nubisnovem.com/el-capitan-solution-mac-os-x-10-11-and-shrew-soft-vpn-client/
