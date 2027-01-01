(Get-NetFirewallRule -Name 'RemoteDesktop-UserMode-In-TCP'|Get-NetFirewallAddressFilter).RemoteAddress
