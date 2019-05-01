# Copy-DhcpServerOptionValue

## SYNOPSIS
Copies DHCP server option values from one server to another.

## SYNTAX

### ByCredential (Default)
```
Copy-DhcpServerOptionValue [-ToServer] <String> [-FromServer] <String> [[-OptionId] <Int32[]>] [-OverwriteExisting] [-ToCredential <PSCredential>] [-FromCredential <PSCredential>] [<CommonParameters>]
```

### ByCimSession
```
Copy-DhcpServerOptionValue [[-ToCimSession] <CimSession>] [[-FromCimSession] <CimSession>] [[-OptionId] <Int32[]>] [-OverwriteExisting] [<CommonParameters>]
```

## DESCRIPTION
Sets the destination's server option values with the values from the source DHCP server.  An error is thrown if the destination does not contain the OptionId definition.  By default, if the destination has a value for a given OptionId, the incoming value is ignored.  This behavior can be overridden with the '-OverwriteValues' switch.

## EXAMPLES

### EXAMPLE 1
Copies all server option values to the localhost
```powershell
C:\PS> Copy-DhcpServerOptionValue -FromServer 'dhcp1.contoso.com'
```

### EXAMPLE 2
Copies specific OptionId values to a remote DHCP server
```powershell
C:\PS> Copy-DhcpServerOptionValue -FromServer 'dhcp1.contoso.com' -ToServer 'dhcp2.contoso.com' -OptionId 60, 132, 150
```

## PARAMETERS

### ToServer
The source server the DHCP server option values will be copied to.

```yaml
Type: String
Parameter Sets: ByCredential
Aliases: t , to

Required: true
Position: 0
Default Value: 
Pipeline Input: false
```

### FromServer
The source server the DHCP server option definitions will be copied from.

```yaml
Type: String
Parameter Sets: ByCredential
Aliases: f , from

Required: true
Position: 1
Default Value: 
Pipeline Input: false
```

### OptionId
Specifies specific OptionId's to copy over.

```yaml
Type: Int32[]
Parameter Sets: (All)
Aliases: id

Required: false
Position: 2
Default Value: 
Pipeline Input: false
```

### OverwriteExisting
Specifies if the copy process finds that the destination DHCP server has an existing value set for a particular OptionId, it will be overridden with the incoming value.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: 

Required: false
Position: named
Default Value: 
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


## RELATED LINKS

[Get-DhcpServerv4OptionValue](https://docs.microsoft.com/en-us/powershell/module/dhcpserver/get-dhcpserverv4optionvalue)

[Set-DhcpServerv4OptionValue](https://docs.microsoft.com/en-us/powershell/module/dhcpserver/set-dhcpserverv4optionvalue)