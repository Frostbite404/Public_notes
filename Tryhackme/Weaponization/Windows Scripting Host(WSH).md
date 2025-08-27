  

# Using WSH to get access

- Windows scripting host is a built-in Windows administration tool that runs batch files to automate and manage tasks within the operating system.
- It is a Windows native engine, cscript.exe (for command-line scripts)
- wscript.exe (for UI scripts), which are responsible for executing various Microsoft Visual Basic Scripts (VBScript), including vbs and vbe

- It is important to note that the VBScript engine on a Windows operating system runs and executes applications with the same level of access and permission as a regular user

  

```Visual
Set shell = WScript.CreateObject("Wscript.Shell")
shell.Run("C:\Windows\System32\calc.exe " & WScript.ScriptFullName),0,True
```

This command will execute calculator.exe