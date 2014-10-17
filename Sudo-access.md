Want sudo access on a workstation. It's super easy!

1. Obtain sudo access. 
2. Run: `sudo gpasswd --add username sudo`
3. If you're already logged in, run `newgrp sudo` to recognize your new group, otherwise the addition will be noticed upon logging.