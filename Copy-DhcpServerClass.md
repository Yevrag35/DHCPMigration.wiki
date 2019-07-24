# Copy-DhcpServerClass

## SYNOPSIS
Copies DHCP user/vendor classes from one server to another.

## SYNTAX

### ByCredential (Default)
```
Copy-DhcpServerClass [-ToServer] <string> [-FromServer] <string> [-ClassName [<string[]>]] [-Type [<string[]>]] [-ToCredential <PSCredential>] [-FromCredential <PSCredential>] [<CommonParameters>]
```

### ByCimSession
```
Copy-DhcpServerClass [[-ToCimSession] <CimSession>] [[-FromCimSession] <CimSession>] [-ClassName [<string[]>]] [-Type [<string[]>]] [<CommonParameters>]
```

## DESCRIPTION
Copies one or multiple user/vendor classes from one DHCP server to another.  Any existing classes on the destination that have matching names will be automatically excluded, and the destination class will NOT be overridden.

## EXAMPLES

### EXAMPLE 1
All Classes
```powershell
C:\PS> Copy-DhcpServerClass -FromServer "dhcp1.contoso.com"
```

### EXAMPLE 2
Specific 'vendor' classes that contain 'Pxe'
```powershell
C:\PS> Copy-DhcpServerClass -ToServer "dhcp2.contoso.com" -FromServer "dhcp1.contoso.com" -ClassName *Pxe* -Type Vendor
```

## PARAMETERS

### FromServer
The DHCP server the classes will be copied from.

```yaml
Type: string
Parameter Sets: ByCredential
Aliases: f , from

Required: true
Position: 1
Default Value: 
Pipeline Input: False
```

### ToServer
The DHCP server the classes will be copied to.

```yaml
Type: string
Parameter Sets: ByCredential
Aliases: t , to

Required: true
Position: 0
Default Value: $env:COMPUTERNAME
Pipeline Input: False
```

### ClassName
One or more user/vendor class names to specified to copy.

```yaml
Type: string[]
Parameter Sets: (All)
Aliases: 

Required: false
Position: named
Default Value: 
Pipeline Input: False
```

### Type
The class type to filter by on the 'From' DHCP server.

```yaml
Type: string[]
Parameter Sets: (All)
Aliases: 

Required: false
Position: named
Default Value: User, Vendor
Accepted Values: User
                 Vendor
Pipeline Input: False
```

### ToCredential
Specifies credentials to use when contacting the destination DHCP server.

```yaml
Type: PSCredential
Parameter Sets: ByCredential
Aliases: toc

Required: false
Position: named
Default Value: 
Pipeline Input: false
```

### FromCredential
Specifies credentials to use when contacting the source DHCP server.

```yaml
Type: PSCredential
Parameter Sets: ByCredential
Aliases: froc

Required: false
Position: named
Default Value: 
Pipeline Input: false
```

### ToCimSession
Specifies an already established CimSession to the destination DHCP server.

```yaml
Type: CimSession
Parameter Sets: ByCimSession
Aliases: tcim

Required: false
Position: 0
Default Value: 
Pipeline Input: false
```

### FromCimSession
Specifies an already established CimSession to the source DHCP server.

```yaml
Type: CimSession
Parameter Sets: ByCimSession
Aliases: fcim

Required: false
Position: 1
Default Value: 
Pipeline Input: false
```

### \<CommonParameters\>
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### None


## OUTPUTS

### None


## NOTES

## RELATED LINKS

[Online Version:](https://github.com/Yevrag35/DHCPMigration/wiki/Copy-DhcpServerClass)