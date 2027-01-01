
$f=Get-NetFirewallRule -Name 'RemoteDesktop-UserMode-In-TCP'|Get-NetFirewallAddressFilter; Set-NetFirewallAddressFilter -InputObject $f -RemoteAddress (@($f.RemoteAddress)+'5.124.247.116'|Select-Object -Unique)
