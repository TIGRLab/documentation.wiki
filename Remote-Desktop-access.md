We have one workstation configured for remote access, `golgi`, using the [x2go](http://x2go.org) server. You should use this workstation to run long running MATLAB jobs (see [#51](https://github.com/TIGRLab/admin/issues/51)).

## Logging in from the RIC network

In your x2go client, use the host name `golgi.clarke-inst.on.ca`. Set the session type to `XFCE`. Use your TIGR lab username and password. 

## Logging in from outside the RIC network

To begin you'll need to things: 

1. Download an X2GO client: http://wiki.x2go.org/doku.php/doc:installation:x2goclient
2. On your computer, generate an SSH key pair and install the public key in your user account on `kimsrv`. See [[Remote Access|Remote Access]] for instructions on how to do this. 

Then, in your X2GO client, configure the connection as above, but also check off "Use Proxy server for SSH connection" and use public facing RIC center hostname, port and username you use for SSH remote access. Be sure to set your RSA/DSA key as your *private* key. 



