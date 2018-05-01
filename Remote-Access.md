We have a secure way of accessing the lab network from outside the hospital. Everyone can request remote access - and you should do so if you're planning to work remotely, want to access data at conferences, or check on jobs in the evening/weekend!

First, you will need a 'soft VPN token' from IMG. To get this, fill out the form at `/projects/admin/documents/remote-access/vpn-account-request-form.doc` and get it back to staff (it needs to be signed by Dr. Voineskos and ultimately sent to Research IT/IMG). You should made an explicit note on the form that you want access to MobaXTerm (which allows for the opening of external displays via the terminal) as opposed to puTTy, which is the default, and does not. 

Then, someone from IMG will send you a link and credentials to configure the MobilePASS app on your smartphone, which is used for two-factor authentication. Your username will be set for you by IMG, and should be identical to your CAMH username (usally firstname_lastname). You will need to set up your own 4-digit password. 

If you don't already have [Citrix Receiver](https://www.citrix.com/products/receiver/), you will need to install it. You simply need to download and agree to the license agreement (i.e., install), and can stop before entering the server and domain information it requests at latter stages).

After you have both Citrix and the MobilePASS app, navigate to [remote.camh.ca](remote.camh.ca). Select `VPN Access - CAMH Laptops Only`, enter your CAMH username and password, and the 8-digit code you generate with the MobilePASS app. 

If everything works, you should now see an `Administration` folder, in addition to the regular 'Clinical' and 'Non-Clinical' folders. Click `Administration`, and then `Remote Connections` and then `MobaXTerm`. This will launch a new window. Click `New session`. You can now shell into your favorite computer, by entering either its name or IP address in the `Remote host` dialogue box, and your lab username in the `Specify username` box. Once you enter your lab password, a terminal window will open. 

And, you're in!