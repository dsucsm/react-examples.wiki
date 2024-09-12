# React examples  
[**Example 01 :** _Manage simple tasks_](https://github.com/dsucsm/react-examples/wiki/example%E2%80%9001-:-manage-simple-tasks)

# Network settings  
[**Windows Firewall :** _Configuration through windows defender_](https://support.microsoft.com/en-gb/windows/risks-of-allowing-apps-through-windows-defender-firewall-654559af-3f54-3dcf-349f-71ccd90bcc5c#:~:text=There%20are%20two%20ways%20to%20allow%20an%20app,though%20you%20drilled%20a%20hole%20in%20the%20firewall.)  

# vscode default terminal settings  

1. Edit the user settings.json file located at : C:\Users\\{user}\AppData\Roaming\Code\User  
2. Configure the integrated windows profiles  
<pre>
  "terminal.integrated.profiles.windows": {
        "pwsh": {
            "path": "pwsh",
            "icon": "terminal-powershell"
        },
        "cmd": {
            "path": "< replace it with the cmd terminal path >",
            "icon": "terminal-cmd"
        },
        "bash": {
            "path": "< replace it with the bash terminal path >",
            "icon": "terminal-bash"
        },
    },
</pre>  
   

3. Set the default profile e.g. cmd, bash, pwsh etc  
<pre>
"terminal.integrated.defaultProfile.windows": "bash",
</pre>