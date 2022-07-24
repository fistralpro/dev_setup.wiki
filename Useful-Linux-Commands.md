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