Get-NetAdapterBinding | Where-Object ComponentID -EQ 'ms_tcpip6'

Disable-NetAdapterBinding -Name 'Ethernet' -ComponentID 'ms_tcpip6'