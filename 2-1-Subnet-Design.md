## Cisco Switch Interface Modes Via CLI
We can go into a config mode using config.

We can modify an interface by using config interface.

From there, it's prudent to interface into an ethernet port. We can go from typing interface FastEthernet (or whichever port type you have) 0/(port number) OR we can configure an entire range with interface range FastEthernet 0/(first port)-(last port), which can be useful for mass vlan assignment.

No matter what, you'll know which mode you're in, thanks to the parenthesized text next to the hostname.

## Create VLANs via CLI
To create VLANs with commands, we can set one to switchport (access or trunk) VLAN (VLAN number) on the port or range we want to add a VLAN to.

## Set Access or Trunk Settings

We can set the port type by typing switchport mode access or trunk in the config interface level of any switch.