# Copy-DhcpLease

## SYNOPSIS
Copies DHCP leases from one server to another.

## SYNTAX

### ByCredential (Default)
```
Copy-DhcpLease [-FromServer] <String> [[-ToServer] <String>] [[-ScopeId] <IPAddress[]>] [-ExcludeReservations] [-ToCredential <PSCredential>] [-FromCredential <PSCredential>] [<CommonParameters>]
```

### ByCimSession
```
Copy-DhcpLease [[-ToCimSession] <CimSession>] [[-FromCimSession] <CimSession>] [[-ScopeId] <IPAddress[]>] [-ExcludeReservations] [<CommonParameters>]
```

## DESCRIPTION
Copies DHCP leases from scopes or an entire DHCP server to the specified destination.  Individual scopes can be specified as well.  The leases are recreated exactly as they were on the source DHCP instance.

## EXAMPLES

### EXAMPLE 1
Copy all leases from a source DHCP server to the localhost
```powershell
C:\PS> Copy-DhcpLease -FromServer 'dhcp1.contoso.com'
```

### EXAMPLE 2
Copy all leases from the specified scopes and exclude any reservations to a remote DHCP server
```powershell
C:\PS> Copy-DhcpLease -FromServer 'dhcp1.contoso.com' -ToServer 'dhcp2.contoso.com' -ScopeId "10.1.1.0", "10.1.2.0" -ExcludeReservations
```

## PARAMETERS

### ToServer
The DHCP server the leases will be copied to.

```yaml
Type: String
Parameter Sets: ByCredential
Aliases: t , to

Required: false
Position: 1
Default Value: $env:COMPUTERNAME
Pipeline Input: False
```

### FromServer
The DHCP server the leases will be copied from.

```yaml
Type: String
Parameter Sets: ByCredential
Aliases: f , from

Required: true
Position: 0
Default Value: 
Pipeline Input: False
```

### ScopeId
Specifies the IP Addresses of the scopes to pull from and copy the leases to.  If this is left $null then all leases from all scopes on the source DHCP server will be copied over to the new one.

```yaml
Type: IPAddress[]
Parameter Sets: (All)
Aliases: sid

Required: false
Position: 2
Default Value: 
Pipeline Input: False
```

### ExcludeReservations
Specifies to not create any scope reservations that may be found on the source DHCP server.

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

[Add-DhcpServerv4Lease](https://docs.microsoft.com/en-us/powershell/module/dhcpserver/add-dhcpserverv4lease)

[Add-DhcpServerv4Reservation](https://docs.microsoft.com/en-us/powershell/module/dhcpserver/add-dhcpserverv4reservation)

[Get-DhcpServerv4Lease](https://docs.microsoft.com/en-us/powershell/module/dhcpserver/get-dhcpserverv4lease)

[Get-DhcpServerv4Reservation](https://docs.microsoft.com/en-us/powershell/module/dhcpserver/get-dhcpserverv4reservation)