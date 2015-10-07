## Changing your password
Due to a bug in our password management system (see [#139](https://github.com/TIGRLab/admin/issues/139)), changing your password is currently a bit annoying. The process is this: 

1. Ask Joseph, Erin, Francisco, or Jon for help doing this. 
2. They will ssh to `mrsdti` and help you set your password via `sudo passwd username`
3. They will then run `cd /var/yp; sudo make` to propagate your new password to the workstations.

## Changing your group membership
Should you need to change your group membership, follow the instructions above, except use the following command to alter membership on `mrsdti`: `sudo gpasswd --add <username> <groupname>`