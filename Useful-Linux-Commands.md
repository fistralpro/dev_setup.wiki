## system information
Uname command is used to display basic information about the operating system and hardware. With options, Uname prints kernel details, and system architecture. Uname is the short name for ‘UNIX name’. Uname command works on all Linux and Unix like operating systems.  
Example usage:  
```
$uname -s  
Linux  
$uname -m  
x86_64  
```
Can be used in urls to select the right version from an appropriately named url:  
`
$sudo curl -L "https://github.com/docker/compose/releases/download/v2.1.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
`

The /etc/profile contains Linux system wide environment and other startup scripts.  

`lsb_release -a`  
  
![image](https://github.com/fistralpro/dev_setup/assets/80547781/58fef777-d41e-45d7-aafd-2b43517c373b)

## datetime drift  
Windows hibernate can knock out the datetime of wsl.  The easiest way to fix is to install ntpdate and then update  
```
sudo apt install ntpdate
```
Then update using windows time  
```
sudo ntpdate time.windows.com
```
