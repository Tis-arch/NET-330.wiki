```enable #enables interface
configure terminal
interface g0/0 #moves to interface
ip ospf message-digest-key 1 md5 pass #sets ospf authentication type and password
router ospf 1 #switches interfaces to router
area 0 authentication message-digest #enables authentication on area 0
interface g0/1
ip ospf message-digest-key 1 md5 pass
router ospf 1
area 0 authentication message-digest
interface g0/2
ip ospf message-digest-key 1 md5 pass
router ospf 1
area 0 authentication message-digest```

