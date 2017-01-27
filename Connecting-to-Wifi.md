# Getting started

Connect to your BBB using ethernet or the USB-ethernet bridge, then run the `nmtui` command.
It should be pretty straightforward to add wifi using the interface. Remember to use TAB to jump from one item to the next. (Shift-TAB goes backwards).

#If you want to set parameters by hand. Otherwise ignore the instructions below.

## List available access points:

    nmcli dev wifi list

## Temporary connections(not saved)
### Connect to non-password network:

    nmcli dev wifi con "myssid"

### Connect to password network:

    nmcli dev wifi con "myssid" password "myssidpassword"
