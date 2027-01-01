

$RdpPort = [int](
    Get-ItemProperty `
        'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' `
        -Name PortNumber
).PortNumber

Write-Host "`nConfigured RDP Port: $RdpPort" -ForegroundColor Cyan

$RdpRules = Get-NetFirewallRule `
    -PolicyStore ActiveStore `
    -Direction Inbound `
    -Enabled True `
    -Action Allow |
    Where-Object {
        $_.Name -match 'RemoteDesktop|TerminalServices' -or
        $_.DisplayGroup -match 'Remote Desktop|Terminal Services'
    }

$Report = foreach ($Rule in $RdpRules) {

    $PortFilter = Get-NetFirewallPortFilter `
        -AssociatedNetFirewallRule $Rule

    $AddressFilter = Get-NetFirewallAddressFilter `
        -AssociatedNetFirewallRule $Rule

    [PSCustomObject]@{
        Name                 = $Rule.Name
        DisplayName          = $Rule.DisplayName
        DisplayGroup         = $Rule.DisplayGroup
        Enabled              = $Rule.Enabled
        Action               = $Rule.Action
        Profile              = $Rule.Profile
        PolicyStoreSourceType = $Rule.PolicyStoreSourceType
        Protocol             = ($PortFilter.Protocol -join ', ')
        LocalPort            = ($PortFilter.LocalPort -join ', ')
        RemoteAddress        = ($AddressFilter.RemoteAddress -join ', ')
    }
}

$Report | Format-List
