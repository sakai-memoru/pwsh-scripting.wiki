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

```powershell
PS C:\Users\sakai> "" | gm

   TypeName: System.String

Name                 MemberType            Definition
----                 ----------            ----------
Clone                Method                System.Object Clone(), System.Object ICloneable.Clone()
CompareTo            Method                int CompareTo(System.Object value), int CompareTo(string strB), int ICompar…
Contains             Method                bool Contains(string value), bool Contains(string value, System.StringCompa…
CopyTo               Method                void CopyTo(int sourceIndex, char[] destination, int destinationIndex, int …
EndsWith             Method                bool EndsWith(string value), bool EndsWith(string value, System.StringCompa…
EnumerateRunes       Method                System.Text.StringRuneEnumerator EnumerateRunes()
Equals               Method                bool Equals(System.Object obj), bool Equals(string value), bool Equals(stri…
GetEnumerator        Method                System.CharEnumerator GetEnumerator(), System.Collections.IEnumerator IEnum…
GetHashCode          Method                int GetHashCode(), int GetHashCode(System.StringComparison comparisonType)
GetPinnableReference Method                System.Char&, System.Private.CoreLib, Version=7.0.0.0, Culture=neutral, Pub…
GetType              Method                type GetType()
GetTypeCode          Method                System.TypeCode GetTypeCode(), System.TypeCode IConvertible.GetTypeCode()
IndexOf              Method                int IndexOf(char value), int IndexOf(char value, int startIndex), int Index…
IndexOfAny           Method                int IndexOfAny(char[] anyOf), int IndexOfAny(char[] anyOf, int startIndex),…
Insert               Method                string Insert(int startIndex, string value)
IsNormalized         Method                bool IsNormalized(), bool IsNormalized(System.Text.NormalizationForm normal…
LastIndexOf          Method                int LastIndexOf(char value), int LastIndexOf(char value, int startIndex), i…
LastIndexOfAny       Method                int LastIndexOfAny(char[] anyOf), int LastIndexOfAny(char[] anyOf, int star…
Normalize            Method                string Normalize(), string Normalize(System.Text.NormalizationForm normaliz…
PadLeft              Method                string PadLeft(int totalWidth), string PadLeft(int totalWidth, char padding…
PadRight             Method                string PadRight(int totalWidth), string PadRight(int totalWidth, char paddi…
Remove               Method                string Remove(int startIndex, int count), string Remove(int startIndex)
Replace              Method                string Replace(string oldValue, string newValue, bool ignoreCase, culturein…
ReplaceLineEndings   Method                string ReplaceLineEndings(), string ReplaceLineEndings(string replacementTe…
Split                Method                string[] Split(char separator, System.StringSplitOptions options = System.S…
StartsWith           Method                bool StartsWith(string value), bool StartsWith(string value, System.StringC…
Substring            Method                string Substring(int startIndex), string Substring(int startIndex, int leng…
ToBoolean            Method                bool IConvertible.ToBoolean(System.IFormatProvider provider)
ToByte               Method                byte IConvertible.ToByte(System.IFormatProvider provider)
ToChar               Method                char IConvertible.ToChar(System.IFormatProvider provider)
ToCharArray          Method                char[] ToCharArray(), char[] ToCharArray(int startIndex, int length)
ToDateTime           Method                datetime IConvertible.ToDateTime(System.IFormatProvider provider)
ToDecimal            Method                decimal IConvertible.ToDecimal(System.IFormatProvider provider)
ToDouble             Method                double IConvertible.ToDouble(System.IFormatProvider provider)
ToInt16              Method                short IConvertible.ToInt16(System.IFormatProvider provider)
ToInt32              Method                int IConvertible.ToInt32(System.IFormatProvider provider)
ToInt64              Method                long IConvertible.ToInt64(System.IFormatProvider provider)
ToLower              Method                string ToLower(), string ToLower(cultureinfo culture)
ToLowerInvariant     Method                string ToLowerInvariant()
ToSByte              Method                sbyte IConvertible.ToSByte(System.IFormatProvider provider)
ToSingle             Method                float IConvertible.ToSingle(System.IFormatProvider provider)
ToString             Method                string ToString(), string ToString(System.IFormatProvider provider), string…
ToType               Method                System.Object IConvertible.ToType(type conversionType, System.IFormatProvid…
ToUInt16             Method                ushort IConvertible.ToUInt16(System.IFormatProvider provider)
ToUInt32             Method                uint IConvertible.ToUInt32(System.IFormatProvider provider)
ToUInt64             Method                ulong IConvertible.ToUInt64(System.IFormatProvider provider)
ToUpper              Method                string ToUpper(), string ToUpper(cultureinfo culture)
ToUpperInvariant     Method                string ToUpperInvariant()
Trim                 Method                string Trim(), string Trim(char trimChar), string Trim(Params char[] trimCh…
TrimEnd              Method                string TrimEnd(), string TrimEnd(char trimChar), string TrimEnd(Params char…
TrimStart            Method                string TrimStart(), string TrimStart(char trimChar), string TrimStart(Param…
TryCopyTo            Method                bool TryCopyTo(System.Span[char] destination)
Chars                ParameterizedProperty char Chars(int index) {get;}
Length               Property              int Length {get;}
```

[EOF]
