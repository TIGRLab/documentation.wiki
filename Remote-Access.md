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
