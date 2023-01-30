# pwsh-scripting

## Overview

### What is powershell ?

- **Powershell** is a task automation and configuration management scripting environment from Microsoft on Windows OS, and Linux.
	- For Windows OS - Windows Powershell 5.1
		- On the .NET Framework
	- For Linux, etc - Powershell 7
		- On the .NET Core
- Powershell environment gives **cmdlets** , which are specialized .NET classes implementing a particular operation.

### Features
- Powershell provides us Object-Oriented Scripting runtime environment on .NET . 
	- すべての変数は、.NET Frameworkが提供するデータ型である。.NETでは、様々なプログラム環境で共通で使える**Common Type System** (CTS) を定義しており、VBA.NET, C# でのデータ型クラスの知識をそのままScriptingに適用できる。
- [[powrshell-overviews-on-others]]

## Download
- Powershell Core
	- [Installing PowerShell on Windows - PowerShell | Microsoft Learn](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.3#msi)
		- https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.3#msi
- Powershell ISE
		- Push `Win` key (smart button) and  "Start Menu" is displayed. Then input `powershell` in search field.
			- Windows Powershell : Windows OSに標準的にInstalled
			- Powershell 7 : 上記でdownloadしてInstall

[![Image from Gyazo](https://i.gyazo.com/c0fedf985f744b7d4dd88e21bedb1186.png)](https://gyazo.com/c0fedf985f744b7d4dd88e21bedb1186)
- Download  Windows Terminal installer
	- Windows 11では、標準
	- [Windows Terminal installation | Microsoft Learn](https://learn.microsoft.com/en-us/windows/terminal/install)
		- https://learn.microsoft.com/en-us/windows/terminal/install

## Installation
- https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows

### Confirm a version of .NET
- https://www.windowscentral.com/how-quickly-check-net-framework-version-windows-10

```powershell
PS C:\Users\sakai> Get-ChildItem 'HKLM:\SOFTWARE\Microsoft\NET Framework Setup\NDP' -Recurse | Get-ItemProperty -Name version -EA 0 | Where { $_.PSChildName -Match '^(?!S)\p{L}'} | Select PSChildName, version

PSChildName                      Version
-----------                      -------
v2.0.50727                       2.0.50727.4927
v3.0                             3.0.30729.4926
Windows Communication Foundation 3.0.4506.4926
Windows Presentation Foundation  3.0.6920.4902
v3.5                             3.5.30729.4926
Client                           4.8.09032
Full                             4.8.09032
Client                           4.0.0.0

```

### Confirm a version of powershell 
```powershell
PowerShell 7.3.1
PS C:\Users\sakai> $PSVersionTable

Name                           Value
----                           -----
PSVersion                      7.3.1
PSEdition                      Core
GitCommitId                    7.3.1
OS                             Microsoft Windows 10.0.22621
Platform                       Win32NT
PSCompatibleVersions           {1.0, 2.0, 3.0, 4.0…}
PSRemotingProtocolVersion      2.3
SerializationVersion           1.1.0.1
WSManStackVersion              3.0
```

## Exploring Powershell commands
### `update-help`
```powershell
PS C:\Users\sakai> Update-Help -UICulture en-US
Update-Help: Failed to update Help for the module(s) 'ConfigDefenderPerformance, DefenderPerformance, Dism, Get-NetView, Kds, NetQos, PcsvDevice, Pester, PKI, Whea, WindowsUpdate' with UI culture(s) {en-US} : One or more errors occurred. (Response status code does not indicate success: 404 (The specified blob does not exist.).).
English-US help content is available and can be installed using: Update-Help -UICulture en-US.
```

### `Get-Help`

- [[Get-Help]]

```powershell
PS C:\Users\sakai> Get-Help Get-Help

NAME
    Get-Help

SYNOPSIS
    Displays information about PowerShell commands and concepts.


SYNTAX
    Get-Help [[-Name] <System.String>] [-Category {Alias | Cmdlet | Provider | General | FAQ | Glossary | HelpFile |
    ScriptCommand | Function | Filter | ExternalScript | All | DefaultHelp | Workflow | DscResource | Class |
    Configuration}] [-Component <System.String[]>] -Detailed [-Functionality <System.String[]>] [-Path
    <System.String>] [-Role <System.String[]>] [<CommonParameters>]
```

### `Get-Command`

```powershell
PS C:\Users\sakai> Get-Help Get-Command

NAME
    Get-Command

SYNOPSIS
    Gets all commands.


SYNTAX
    Get-Command [[-Name] <System.String[]>] [[-ArgumentList] <System.Object[]>] [-All] [-CommandType {Alias | Function
    | Filter | Cmdlet | ExternalScript | Application | Script | Workflow | Configuration | All}]
    [-FullyQualifiedModule <Microsoft.PowerShell.Commands.ModuleSpecification[]>] [-ListImported] [-Module
    <System.String[]>] [-ParameterName <System.String[]>] [-ParameterType <System.Management.Automation.PSTypeName[]>]
    [-ShowCommandInfo] [-Syntax] [-TotalCount <System.Int32>] [-UseAbbreviationExpansion] [-UseFuzzyMatching]
```

### `Show-Command`

```powershell
PS C:\Users\sakai> Show-Command Get-Command

```

[![Image from Gyazo](https://i.gyazo.com/cc0334907fddc0e9b754ce6f58a0a34a.png)](https://gyazo.com/cc0334907fddc0e9b754ce6f58a0a34a)

### `Get-Member`
```powershell
PS C:\Users\sakai> "Hello" | Get-Member

   TypeName: System.String

Name                 MemberType            Definition
----                 ----------            ----------
Clone                Method                System.Object Clone(), System.Object ICloneable.Clone()
CompareTo            Method                int CompareTo(System.Object value), int CompareTo(string strB), int ICompar…
Contains             Method                bool Contains(string value), bool Contains(string value, System.StringCompa…
CopyTo               Method                void CopyTo(int sourceIndex, char[] destination, int destinationIndex, int …
EndsWith             Method                bool EndsWith(string value), bool EndsWith(string value, System.StringCompa…
 :
 :
 :
```

## Data types

### [[List of data types]]

### Type

- [[System.String]]
```powershell
$str = "Hello, world!!"
```

- [[System.Double]]
	- System.Float
	- 
```powershell
$dbl = 1.0
```

- [[System.Long]]
```powershell
$num = 1
```

- [[System.Datetime]]
```powershell
$dtm = Get-Date
```
