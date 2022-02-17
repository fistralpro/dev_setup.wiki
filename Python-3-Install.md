# Python 3.x on windows
### Install Python

Download latest from [here](https://www.python.org/downloads/)  
<br/>
Enable long paths (do as part of install)  
<br />
Add python version (Python310) to environment variables path:  
`%USERPROFILE%\some_stuff;%USERPROFILE%\AppData\Local\Programs\Python\Python310\;`  
<br/>
Open command prompt and test install:  
`py --version` <--- you should see python version listed
<br />

### Install PIP
Now Install PIP for windows
download the get-pip.py  
`curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py`  
<br />
install  
`py get-pip.py`
<br />

*Script execution in terminal issues*
in settings.json you need to let the terminal know it can bypass the execution policy.  
My user settings.json has the following entry to get around that  
```
{
    "terminal.integrated.profiles.windows": {
        "PowerShell": {
            "source": "PowerShell",
            "icon": "terminal-powershell",
            "args": ["-ExecutionPolicy", "Bypass"]
        }
    }
}
```  
It has a further entry to ensure the terminal  imports the pythonpath (this is so complicated)  
```
    "terminal.integrated.env.windows": {"PYTHONPATH": "${workspaceFolder}/src"},
```



### VirtualEnv (from powershell or vscode terminal)
For safety lets create a VirtualEnvironment to locally run Python (_sample will be the name of our virtualenv_)  
**(Warning powershell settings in vscode must be set or this wont work and won't error)**  
(we user virtualenv because it is backwards compatible and faster than venv)    
`pip install virtualenv`  
`python -m virtualenv -p="$env:USERPROFILE\AppData\Local\Programs\Python\Python310\python.exe" sample`  
`virtualenv sample`  
<br/>
Activate  
`sample\Scripts\activate`  
<br/>
We can upgrade pip
`py -m pip install --upgrade pip`  

### in vscode  
To select the appropriate debugger
ctrl+shift+p    `Python: Select interpreter`  



# Python 3.x on WSL2 Ubuntu (20.04)
### Already Installed, Test Version  
Python 3.8 on is on already installed on wsl2 so go open up Ubuntu and type:  
`python3 --version`
<br/>

### Install PIP  
Need to install PIP so first update packages  
`sudo apt update`  
`sudo apt install python3-pip`  

we can see the version with  
`pip -V`  
### Virtualenv
For safety lets create a VirtualEnvironment to locally run Python (_sample will be the name of our venv_)    
`sudo apt install python3.8-venv`  
`python3 -m venv sample`  
<br/>
now let's activate the environment  
`source sample/bin/activate`  
<br/>
We can upgrade pip
`python -m pip install --upgrade pip`

