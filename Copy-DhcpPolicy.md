# Copy-DhcpPolicy

## SYNOPSIS
Copies a new policy either at the server or scope level.

## SYNTAX

### ServerPoliciesByCredential (Default)
```
Copy-DhcpPolicy [-ToServer] <String> [-FromServer] <String> [[-PolicyName] <String[]>] [-ToCredential <PSCredential>] [-FromCredential <PSCredential>] [<CommonParameters>]
```

### ScopePoliciesByCredential
```
Copy-DhcpPolicy [-ToServer] <String> [-FromServer] <String> [[-PolicyName] <String[]>] -ToScopeId <IPAddress> -FromScopeId <IPAddress> [-ToCredential <PSCredential>] [-FromCredential <PSCredential>] [<CommonParameters>]
```

### ScopePoliciesByCimSession
```
Copy-DhcpPolicy [[-ToCimSession] <CimSession>] [[-FromCimSession] <CimSession>] [[-PolicyName] <String[]>] -ToScopeId <IPAddress> -FromScopeId <IPAddress> [<CommonParameters>]
```

### ServerPoliciesByCimSession
```
Copy-DhcpPolicy [[-ToCimSession] <CimSession>] [[-FromCimSession] <CimSession>] [[-PolicyName] <String[]>] [<CommonParameters>]
```

## DESCRIPTION
Either all server, all scope, or specific policies by name will be copied from the source DHCP server to its destination.

## EXAMPLES

### EXAMPLE 1
Copies all policies from a source DHCP server to the localhost
```powershell
C:\PS> Copy-DhcpPolicy -FromServer 'dhcp1.contoso.com'
```

### EXAMPLE 2
Copies specific policies from a source DHCP server to the localhost
```powershell
C:\PS> Copy-DhcpPolicy -FromServer 'dhcp1.contoso.com' -PolicyName 'All HQ Clients', 'All Warehouse Devices'
```

### EXAMPLE 3
Copies the specified source scope's policies to a different scope on the localhost
```powershell
C:\PS> Copy-DhcpPolicy -FromServer 'dhcp1.contoso.com' -FromScopeId '10.1.1.0' -ToScopeId '172.16.35.0'
```

## PARAMETERS

### ToServer
The DHCP server the policies will be copied to.

```yaml
Type: String
Parameter Sets: ServerPoliciesByCredential, ScopePoliciesByCredential
Aliases: t , to

Required: true
Position: 0
Default Value: 
Pipeline Input: False
```

### FromServer
The DHCP server the policies will be copied from.

```yaml
Type: String
Parameter Sets: ServerPoliciesByCredential, ScopePoliciesByCredential
Aliases: f , from

Required: true
Position: 1
Default Value: 
Pipeline Input: False
```

### PolicyName
Specifies specific policy names to copy to the destination server.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases: name

Required: false
Position: 2
Default Value: 
Pipeline Input: False
```

### ToCredential
Specifies credentials to use when contacting the destination DHCP server.

```yaml
Type: PSCredential
Parameter Sets: ServerPoliciesByCredential, ScopePoliciesByCredential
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
Parameter Sets: ServerPoliciesByCredential, ScopePoliciesByCredential
Aliases: froc

Required: false
Position: named
Default Value: 
Pipeline Input: False
```

### ToScopeId
Specifies an IP Address of the destination scope to copy the policies to.

```yaml
Type: IPAddress
Parameter Sets: ScopePoliciesByCredential, ScopePoliciesByCimSession
Aliases: 

Required: true
Position: named
Default Value: 
Pipeline Input: False
```

### FromScopeId
Specifies an IP Address of the source server scope to copy the policies from.

```yaml
Type: IPAddress
Parameter Sets: ScopePoliciesByCredential, ScopePoliciesByCimSession
Aliases: 

Required: true
Position: named
Default Value: 
Pipeline Input: False
```

### ToCimSession
Specifies an already established CimSession to the destination DHCP server.

```yaml
Type: CimSession
Parameter Sets: ScopePoliciesByCimSession, ServerPoliciesByCimSession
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
Parameter Sets: ScopePoliciesByCimSession, ServerPoliciesByCimSession
Aliases: fcim

Required: false
Position: 0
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

[Add-DhcpServerv4Policy](https://docs.microsoft.com/en-us/powershell/module/dhcpserver/add-dhcpserverv4policy)

[Add-DhcpServerv4PolicyIPRange](https://docs.microsoft.com/en-us/powershell/module/dhcpserver/add-dhcpserverv4policyiprange)

[Set-DhcpServerv4Policy](https://docs.microsoft.com/en-us/powershell/module/dhcpserver/set-dhcpserverv4policy)

[Get-DhcpServerv4Policy](https://docs.microsoft.com/en-us/powershell/module/dhcpserver/get-dhcpserverv4policy)

[Get-DhcpServerv4PolicyIPRange](https://docs.microsoft.com/en-us/powershell/module/dhcpserver/get-dhcpserverv4policyiprange)