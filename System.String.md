## Reference
    
## cmdlet
    
### `Get-Command -Noun String`

```powershell
PS G:\workspace> get-command -Noun string

CommandType     Name                                               Version    Source
-----------     ----                                               -------    ------
Cmdlet          ConvertFrom-String                                 3.1.0.0    Microsoft.PowerShell.Utility
Cmdlet          Convert-String                                     3.1.0.0    Microsoft.PowerShell.Utility
Cmdlet          Out-String                                         3.1.0.0    Microsoft.PowerShell.Utility
Cmdlet          Select-String                                      3.1.0.0    Microsoft.PowerShell.Utility
```
        
### `Out-String`
- `Get-Help Out-String -detail`
```powershell
PS G:\workspace> get-help out-string -detail

NAME
    Out-String

SYNTAX
    Out-String [-Stream] [-Width <int>] [-InputObject <psobject>]  [<CommonParameters>]


PARAMETERS
    -InputObject <psobject>

    -Stream

    -Width <int>
```

- function: `oss`
	- `Output-String -Stream` をFunctionにしたもの
- Usage
	- Aliasで短縮定義されているcmdletを、短縮名で確認する
```powershell
PS G:\workspace> get-alias | oss | sls sls

Alias           sls -> Select-String

```

### `Select-String`

- `Get-Help Select-String -detail`
```powershell
PS G:\workspace> help select-string

NAME
    Select-String

SYNTAX
    Select-String [-Pattern] <string[]> [-Path] <string[]> [-SimpleMatch] [-CaseSensitive] [-Quiet] [-List] [-Include
    <string[]>] [-Exclude <string[]>] [-NotMatch] [-AllMatches] [-Encoding {unicode | utf7 | utf8 | utf32 | ascii |
    bigendianunicode | default | oem}] [-Context <int[]>]  [<CommonParameters>]

    Select-String [-Pattern] <string[]> -InputObject <psobject> [-SimpleMatch] [-CaseSensitive] [-Quiet] [-List]
    [-Include <string[]>] [-Exclude <string[]>] [-NotMatch] [-AllMatches] [-Encoding {unicode | utf7 | utf8 | utf32 |
    ascii | bigendianunicode | default | oem}] [-Context <int[]>]  [<CommonParameters>]

    Select-String [-Pattern] <string[]> -LiteralPath <string[]> [-SimpleMatch] [-CaseSensitive] [-Quiet] [-List]
    [-Include <string[]>] [-Exclude <string[]>] [-NotMatch] [-AllMatches] [-Encoding {unicode | utf7 | utf8 | utf32 |
    ascii | bigendianunicode | default | oem}] [-Context <int[]>]  [<CommonParameters>]


ALIASES
    sls
```

### `Join-String`
```powershell
PowerShell 7.3.2
PS C:\Users\sakai> help join-string

NAME
    Join-String

SYNOPSIS
    Combines objects from the pipeline into a single string.

SYNTAX
    Join-String [[-Property] <Microsoft.PowerShell.Commands.PSPropertyExpression>] [[-Separator] <System.String>]
    [-DoubleQuote] [-InputObject <System.Management.Automation.PSObject[]>] [-OutputPrefix <System.String>]
    [-OutputSuffix <System.String>] [-UseCulture] [<CommonParameters>]
    
```
- Example
```powershell
$obj = [pscustomobject] @{Name = "Joe"; Age = 42}
$parms = @{
  Property = "Name"
  FormatString = '  ${0}'
  OutputPrefix = "class {`n"
  OutputSuffix = "`n}`n"
  Separator = "`n"
}

$obj.PSObject.Properties | Join-String @parms
```kkgg

## Define a variable: `$str`

```powershell
PS G:\workspace> $str = "Hello, world!!"
PS G:\workspace> $str
Hello, world!!
PS G:\workspace> $str.GetType().Fullname
System.String
PS G:\workspace> $str.Length
14
```

## Class methods : `[string]`
    
-  class methods
	-   type `[string]::` and ctrl+space
```powershell
PS G:\workspace> [string]::Empty
Empty               Concat              Format              IsNullOrEmpty       new
Compare             Copy                Intern              IsNullOrWhiteSpace  ReferenceEquals
CompareOrdinal      Equals              IsInterned          Join

PS G:\workspace> [string]::Concat("Hello", "World", "!!")
HelloWorld!!
```

## Members of  `string` object
