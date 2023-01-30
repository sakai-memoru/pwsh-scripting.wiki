## reference
- https://stackoverflow.com/questions/38717490/convert-a-string-to-datetime-in-powershell
- https://stackoverflow.com/questions/2249619/how-to-format-a-datetime-in-powershell

## cmdlet

### `get-command -Noun date`
```
PS G:\workspace> get-command -Noun date

CommandType     Name                                               Version    Source
-----------     ----                                               -------    ------
Cmdlet          Get-Date                                           3.1.0.0    Microsoft.PowerShell.Utility
Cmdlet          Set-Date                                           3.1.0.0    Microsoft.PowerShell.Utility
```

### `Get-Date`
- `help get-date`

```
PS G:\workspace> help get-date

NAME
    Get-Date

SYNTAX
    Get-Date [[-Date] <datetime>] [-Year <int>] [-Month <int>] [-Day <int>] [-Hour <int>] [-Minute
    <int>] [-Second <int>] [-Millisecond <int>] [-DisplayHint {Date | Time | DateTime}] [-Format
    <string>]  [<CommonParameters>]
```

- `Get-Date -format "yy-MM-dd HH:mm"`

```
PS G:\workspace> get-date -f "yy-MM-dd HH:mm"
23-01-29 20:47
```

## define a variable: `$dtm`

```pwsh
PS G:\workspace> $dtm = get-date
PS G:\workspace> (get-date).GetType().Fullname
System.DateTime
PS G:\workspace> $dtm.ToString("yy-MM-dd HH:mm")
23-01-29 20:36
PS G:\workspace> '{0:yy-MM-dd HH:mm}' -f $dtm
23-01-29 20:36
PS G:\workspace> (get-date -f "yy-MM-dd HH:mm").GetType().Name
String
```

##  Class methods: `[datetime]` 

- class methods
	- type `[datetime]::` and ctrl+space
```pwsh
PS G:\workspace> [datetime]::
MaxValue         UtcNow           FromBinary       IsLeapYear       ReferenceEquals
MinValue         Compare          FromFileTime     new              SpecifyKind
Now              DaysInMonth      FromFileTimeUtc  Parse            TryParse
Today            Equals           FromOADate       ParseExact       TryParseExact
```

- `[datetime]::Now`

```
PS G:\workspace> [datetime]::Now

Sunday, 29 January 2023 8:31:09 PM   
```
- System.DateTime Members

```
PS G:\workspace> [datetime]::Now | gm


   TypeName: System.DateTime

Name                 MemberType     Definition
----                 ----------     ----------
Add                  Method         datetime Add(timespan value)
AddDays              Method         datetime AddDays(double value)
AddHours             Method         datetime AddHours(double value)
AddMilliseconds      Method         datetime AddMilliseconds(double value)
AddMinutes           Method         datetime AddMinutes(double value)
AddMonths            Method         datetime AddMonths(int months)
AddSeconds           Method         datetime AddSeconds(double value)
AddTicks             Method         datetime AddTicks(long value)
AddYears             Method         datetime AddYears(int value)
CompareTo            Method         int CompareTo(System.Object value), int CompareTo(datetime val...
Equals               Method         bool Equals(System.Object value), bool Equals(datetime value),...
GetDateTimeFormats   Method         string[] GetDateTimeFormats(), string[] GetDateTimeFormats(Sys...
GetHashCode          Method         int GetHashCode()
GetObjectData        Method         void ISerializable.GetObjectData(System.Runtime.Serialization....
GetType              Method         type GetType()
GetTypeCode          Method         System.TypeCode GetTypeCode(), System.TypeCode IConvertible.Ge...
IsDaylightSavingTime Method         bool IsDaylightSavingTime()
Subtract             Method         timespan Subtract(datetime value), datetime Subtract(timespan ...
ToBinary             Method         long ToBinary()
ToBoolean            Method         bool IConvertible.ToBoolean(System.IFormatProvider provider)
ToByte               Method         byte IConvertible.ToByte(System.IFormatProvider provider)
ToChar               Method         char IConvertible.ToChar(System.IFormatProvider provider)
ToDateTime           Method         datetime IConvertible.ToDateTime(System.IFormatProvider provider)
ToDecimal            Method         decimal IConvertible.ToDecimal(System.IFormatProvider provider)
ToDouble             Method         double IConvertible.ToDouble(System.IFormatProvider provider)
ToFileTime           Method         long ToFileTime()
ToFileTimeUtc        Method         long ToFileTimeUtc()
ToInt16              Method         int16 IConvertible.ToInt16(System.IFormatProvider provider)
ToInt32              Method         int IConvertible.ToInt32(System.IFormatProvider provider)
ToInt64              Method         long IConvertible.ToInt64(System.IFormatProvider provider)
ToLocalTime          Method         datetime ToLocalTime()
ToLongDateString     Method         string ToLongDateString()
ToLongTimeString     Method         string ToLongTimeString()
ToOADate             Method         double ToOADate()
ToSByte              Method         sbyte IConvertible.ToSByte(System.IFormatProvider provider)
ToShortDateString    Method         string ToShortDateString()
ToShortTimeString    Method         string ToShortTimeString()
ToSingle             Method         float IConvertible.ToSingle(System.IFormatProvider provider)
ToString             Method         string ToString(), string ToString(string format), string ToSt...
ToType               Method         System.Object IConvertible.ToType(type conversionType, System....
ToUInt16             Method         uint16 IConvertible.ToUInt16(System.IFormatProvider provider)
ToUInt32             Method         uint32 IConvertible.ToUInt32(System.IFormatProvider provider)
ToUInt64             Method         uint64 IConvertible.ToUInt64(System.IFormatProvider provider)
ToUniversalTime      Method         datetime ToUniversalTime()
Date                 Property       datetime Date {get;}
Day                  Property       int Day {get;}
DayOfWeek            Property       System.DayOfWeek DayOfWeek {get;}
DayOfYear            Property       int DayOfYear {get;}
Hour                 Property       int Hour {get;}
Kind                 Property       System.DateTimeKind Kind {get;}
Millisecond          Property       int Millisecond {get;}
Minute               Property       int Minute {get;}
Month                Property       int Month {get;}
Second               Property       int Second {get;}
Ticks                Property       long Ticks {get;}
TimeOfDay            Property       timespan TimeOfDay {get;}
Year                 Property       int Year {get;}
DateTime             ScriptProperty System.Object DateTime {get=if ((& { Set-StrictMode -Version 1...

```