# Copy-DhcpScope

## SYNOPSIS
Copies DHCP scopes from one server to another.

## SYNTAX

### ByCredential (Default)
```
Copy-DhcpScope [-ToServer] <String> [-FromServer] <String> [[-ScopeId] <IPAddress[]>] [-ToCredential <PSCredential>] [-FromCredential <PSCredential>] [<CommonParameters>]
```

### ByCimSession
```
Copy-DhcpScope [[-ToCimSession] <CimSession>] [[-FromCimSession] <CimSession>] [[-ScopeId] <IPAddress[]>] [<CommonParameters>]
```

## DESCRIPTION
Copies an IPv4 scope from a source DHCP server to a destination DHCP server.  Individual scope id's can be specified, but if left $null, it will copy over all scopes.

## EXAMPLES

### EXAMPLE 1
Copies all scopes from a remote DHCP server to the localhost
```powershell
C:\PS> Copy-DhcpScope -FromServer 'dhcp1.contoso.com'
```

### EXAMPLE 2
Copies only specific scopes from a source server to a remote destination server
```powershell
C:\PS> Copy-DhcpScope -FromServer 'dhcp1.contoso.com' -ToServer 'dhcp2.contoso.com' -ScopeId "10.1.1.0", "10.1.2.0"
```

## PARAMETERS

### ToServer
The DHCP server the scopes will be copied to.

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
The DHCP server the scopes will be copied from.

```yaml
Type: String
Parameter Sets: ByCredential
Aliases: f , from

Required: true
Position: 1
Default Value: 
Pipeline Input: False
```

### ScopeId
Specifies the IP Addresses of the scopes to copy.  If this is left $null then all scopes on the source DHCP server will be copied over to the new one.

```yaml
Type: IPAddress[]
Parameter Sets: (All)
Aliases: sid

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

[Add-DhcpServerv4Scope](https://docs.microsoft.com/en-us/powershell/module/dhcpserver/add-dhcpserverv4scope)

[Get-DhcpServerv4Scope](https://docs.microsoft.com/en-us/powershell/module/dhcpserver/get-dhcpserverv4scope)

[Set-DhcpServerv4Scope](https://docs.microsoft.com/en-us/powershell/module/dhcpserver/set-dhcpserverv4scope)