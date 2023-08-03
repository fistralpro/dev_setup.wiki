### Recommended Extensions
#### Ubuntu
* Docker
* Git Graph
* Git History

### Python Setup
_to run virtualenvironments in powershell we need to amend powershell settings_
`Ctrl + ,`
ensure you are in the "User" settings.json and not the "Workspace" and then open settings.json as a file (top right)  
you should see a json file a bit like the below  
```
{
    "redhat.telemetry.enabled": false,
    "workbench.colorTheme": "Visual Studio Dark",
    "editor.renderControlCharacters": true,
    "git.confirmSync": false,
    "files.exclude": {
        "**/.classpath": true,
        "**/.project": true,
        "**/.settings": true,
        "**/.factorypath": true
    ... <snip> ...
}
```

add the following to update the shell execution policy
```
    "terminal.integrated.profiles.windows": {
        "PowerShell": {
            "source": "PowerShell",
            "icon": "terminal-powershell",
            "args": ["-ExecutionPolicy", "Bypass"]
        }
    },
    "terminal.integrated.defaultProfile.windows": "PowerShell",
```

mine looked like the below:
```
{
    "terminal.integrated.profiles.windows": {
        "PowerShell": {
            "source": "PowerShell",
            "icon": "terminal-powershell",
            "args": ["-ExecutionPolicy", "Bypass"]
        }
    },
    "terminal.integrated.defaultProfile.windows": "PowerShell",
    "redhat.telemetry.enabled": false,
    "workbench.colorTheme": "Visual Studio Dark",
    "editor.renderControlCharacters": true,
    "git.confirmSync": false,
    "files.exclude": {
        "**/.classpath": true,
        "**/.project": true,
        "**/.settings": true,
        "**/.factorypath": true
    },
    "editor.suggestSelection": "first",
    "vsintellicode.modify.editor.suggestSelection": "automaticallyOverrodeDefaultValue",
    "vs-kubernetes": {
        "vscode-kubernetes.minikube-path.windows": "C:\\Users\\fistr\\.vs-kubernetes\\tools\\minikube\\windows-amd64\\minikube.exe"
    },
    "window.zoomLevel": 1,
    "boot-java.change-detection.on": true,
    "workbench.enableExperiments": false,
    "workbench.startupEditor": "none",
    "editor.formatOnPaste": true,
    "editor.defaultFormatter": "ms-python.python",
    "editor.formatOnSave": true 
}
```

You may then need to restart to pick up the new settings (i did)