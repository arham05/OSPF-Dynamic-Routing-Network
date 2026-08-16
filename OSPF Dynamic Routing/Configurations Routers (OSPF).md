**Configurations Routers (OSpf)**



**LAN INTERFACE CONFIGURATIONS**



R0-SW0

enable

conf t

int gig0/0

ip address 192.168.10.1 255.255.255.0

no shutdown

exit



R1-SW1

enable

conf t

int gig0/0

ip address 192.168.20.1 255.255.255.0

no shutdown

exit



R2-SW2

enable

conf t

int gig0/0

ip address 192.168.30.1 255.255.255.0

no shutdown

exit



**Router to Router Link/interface Configuration**



R0 configs



int gig 0/1

ip address 10.0.12.1 255.255.255.252

no shutdown

exit



int gig 0/2

ip address 10.0.13.1 255.255.255.252

no shutdown

exit



R1 configs



int gig 0/1

ip address 10.0.12.2 255.255.255.252

no shutdown

exit



int gig 0/2

ip address 10.0.23.1 255.255.255.252

no shutdown

exit



R2 configs



int gig 0/1

ip address 10.0.13.2 255.255.255.252

no shutdown

exit



int gig 0/2

ip address 10.0.23.2 255.255.255.252

no shutdown

exit





OSPF (open shortest path first) configuration 



**Router 0**



router ospf 1

router-id 1.1.1.1



network 192.168.10.0 0.0.0.255 area 0

network 10.0.12.0 0.0.0.3 area 0

network 10.0.13.0 0.0.0.3 area 0



exit



**Router 1**



router ospf 1

router-id 2.2.2.2



network 192.168.20.0 0.0.0.255 area 0

network 10.0.12.0 0.0.0.3 area 0

network 10.0.23.0 0.0.0.3 area 0



exit





**Router 2**



router ospf 1

router-id 3.3.3.3



network 192.168.30.0 0.0.0.255 area 0

network 10.0.13.0 0.0.0.3 area 0

network 10.0.23.0 0.0.0.3 area 0



exit



