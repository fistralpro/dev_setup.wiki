## Errors and fixes
On installation you will need to select your rsa key (rather than username and password) or you'll receive errors like the below:
```
The server's host key is not cached. You have no guarantee
that the server is the computer you think it is.
The server's rsa2 key fingerprint is:
ssh-rsa 2048 SHA256:[removed - but this will show your rsa key]
If you trust this host, enter "y" to add the key to
PuTTY's cache and carry on connecting.
If you want to carry on connecting just once, without
adding the key to the cache, enter "n".
If you do not trust this host, press Return to abandon the
connection.
Store key in cache? (y/n, Return cancels connection, i for more info)
```
As we are using wsl; we use openSSH __(Tools > Options > General)__
![image](https://github.com/fistralpro/dev_setup/assets/80547781/a2373c42-15be-4386-a645-660985217dce)
