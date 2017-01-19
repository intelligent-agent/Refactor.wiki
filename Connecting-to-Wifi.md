# Getting started
## List available access points:

    nmcli dev wifi list

# Temporary connections(not saved)
## Connect to non-password network:

    nmcli dev wifi con "myssid"

## Connect to password network:

    nmcli dev wifi con "myssid" password "myssidpassword"

## Pull DHCP with resolvers:

    dhclient wlan0

# Permanent connections(saved, reconnect at startup if found)
WIP