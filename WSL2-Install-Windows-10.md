https://docs.microsoft.com/en-us/windows/wsl/  
// from powershell running as admin

`wsl --set-default-version 2` (so as not to be wsl 1)    
`wsl --set-version ubuntu-20.04 2` (this is the distro we will use)  
`wsl -l -v` (list versions available * will be currently in use)   
`wsl --install --distribution <Distribution Name>`  
`wsl ~` (change directory to "users" home)  
`wsl --distribution <Distribution Name> --user <User Name>` (run a specific Linux distribution with a specific user)  
`wsl --update`  (update linux kernel)  
`wsl --shutdown`  
now you can run the ubuntu app from your start menu