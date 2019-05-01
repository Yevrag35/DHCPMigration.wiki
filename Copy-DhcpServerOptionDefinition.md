# Copy-DhcpServerOptionDefinition

## SYNOPSIS
Copies DHCP server option definitions from one server to another.

## SYNTAX

### ByCredential (Default)
```
Copy-DhcpServerOptionDefinition [-ToServer] <String> [-FromServer] <String> [[-OptionId] <Int32[]>] [-ToCredential <PSCredential>] [-FromCredential <PSCredential>] [<CommonParameters>]
```

### ByCimSession
```
Copy-DhcpServerOptionDefinition [[-ToCimSession] <CimSession>] [[-FromCimSession] <CimSession>] [[-OptionId] <Int32[]>] [<CommonParameters>]
```

## DESCRIPTION
Recreates all or specific DHCP server option definitions on the target DHCP server.  If the OptionId on the destination already exists, then no action is taken.

## EXAMPLES

### EXAMPLE 1
Copies all source server options to the localhost
```powershell
C:\PS> Copy-DhcpServerOptionDefinition -FromServer 'dhcp1.contoso.com'
```

### EXAMPLE 2
Copies only specific OptionId's to the destination server.
```powershell
C:\PS> Copy-DhcpServerOptionDefinition -FromServer 'dhcp1.contoso.com' -ToServer 'dhcp2.contoso.com' -OptionId 60, 132, 150
```

## PARAMETERS

### ToServer
The source server the DHCP server option definitions will be copied to.

```yaml
Type: String
Parameter Sets: ByCredential
Aliases: t , to

Required: true
Position: 0
Default Value: 
Pipeline Input: False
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
Pipeline Input: False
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
Pipeline Input: False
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
Pipeline Input: False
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
Pipeline Input: False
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
Pipeline Input: False
```

### \<CommonParameters\>
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### None


## OUTPUTS

### None


## RELATED LINKS

[Add-DhcpServerv4OptionDefinition](https://docs.microsoft.com/en-us/powershell/module/dhcpserver/add-dhcpserverv4optiondefinition)

[Get-DhcpServerv4OptionDefinition](https://docs.microsoft.com/en-us/powershell/module/dhcpserver/get-dhcpserverv4optiondefinition)

[Set-DhcpServerv4OptionDefinition](https://docs.microsoft.com/en-us/powershell/module/dhcpserver/set-dhcpserverv4optiondefinition)