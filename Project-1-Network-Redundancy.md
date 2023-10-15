**VYOS01 CONFIG**
* set high-availability vrrp group langroup0 address 10.0.5.1/24
* set high-availability vrrp group langroup0 interface 'eth1'
* set high-availability vrrp group langroup0 priority '200'
* set high-availability vrrp group langroup0 vrid '10'
* set high-availability vrrp group optgroup0 address 10.0.6.1/24
* set high-availability vrrp group optgroup0 interface 'eth2'
* set high-availability vrrp group optgroup0 priority '200'
* set high-availability vrrp group optgroup0 vrid '20'
* set high-availability vrrp group wangroup17 address 10.0.17.117/24
* set high-availability vrrp group wangroup17 interface 'eth0'
* set high-availability vrrp group wangroup17 priority '200'
* set high-availability vrrp group wangroup17 vrid '167'
* set interfaces ethernet eth0 address '10.0.17.27/24'
* set interfaces ethernet eth0 description 'CYBER'
* set interfaces ethernet eth0 hw-id '00:50:56:a1:c7:10'
* set interfaces ethernet eth1 address '10.0.5.2/24'
* set interfaces ethernet eth1 description 'LAN'
* set interfaces ethernet eth1 hw-id '00:50:56:a1:30:1c'
* set interfaces ethernet eth2 address '10.0.6.2/24'
* set interfaces ethernet eth2 description 'OPT'
* set interfaces ethernet eth2 hw-id '00:50:56:a1:8c:68'
* set interfaces loopback lo
* set nat destination rule 10 description 'Allow HTTP from WAN to web01-02'
* set nat destination rule 10 destination address '10.0.17.117'
* set nat destination rule 10 destination port '80'
* set nat destination rule 10 inbound-interface 'eth0'
* set nat destination rule 10 protocol 'tcp'
* set nat destination rule 10 translation address '10.0.5.100'
* set nat destination rule 10 translation port '80'
* set nat destination rule 20 description 'Allow SSH from WAN to web01-02'
* set nat destination rule 20 destination address '10.0.17.117'
* set nat destination rule 20 destination port '22'
* set nat destination rule 20 inbound-interface 'eth0'
* set nat destination rule 20 protocol 'tcp'
* set nat destination rule 20 translation address '10.0.5.100'
* set nat destination rule 20 translation port '22'
* set nat source rule 10 description 'LAN to CYBER'
* set nat source rule 10 outbound-interface 'eth0'
* set nat source rule 10 source address '10.0.5.0/24'
* set nat source rule 10 translation address 'masquerade'
* set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
* set service dns forwarding allow-from '10.0.5.0/24'
* set service dns forwarding listen-address '10.0.5.1'
* set service dns forwarding system
* set service ssh listen-address '0.0.0.0'   

***

**VYOS2 CONFIG**   
* set high-availability vrrp group langroup0 address 10.0.5.1/24
* set high-availability vrrp group langroup0 interface 'eth1'
* set high-availability vrrp group langroup0 priority '100'
* set high-availability vrrp group langroup0 vrid '10'
* set high-availability vrrp group optgroup0 address 10.0.6.1/24
* set high-availability vrrp group optgroup0 interface 'eth2'
* set high-availability vrrp group optgroup0 priority '100'
* set high-availability vrrp group optgroup0 vrid '20'
* set high-availability vrrp group wangroup17 address 10.0.17.117/24
* set high-availability vrrp group wangroup17 interface 'eth0'
* set high-availability vrrp group wangroup17 priority '100'
* set high-availability vrrp group wangroup17 vrid '167'
* set interfaces ethernet eth0 address '10.0.17.87/24'
* set interfaces ethernet eth0 description 'CYBER'
* set interfaces ethernet eth0 hw-id '00:50:56:a1:94:72'
* set interfaces ethernet eth1 address '10.0.5.3/24'
* set interfaces ethernet eth1 description 'LAN'
* set interfaces ethernet eth1 hw-id '00:50:56:a1:2b:11'
* set interfaces ethernet eth2 address '10.0.6.3/24'
* set interfaces ethernet eth2 description 'OPT'
* set interfaces ethernet eth2 hw-id '00:50:56:a1:a3:ea'
* set interfaces loopback lo
* set nat destination rule 10 description 'Allow HTTP from WAN to web01-02'
* set nat destination rule 10 destination address '10.0.17.117'
* set nat destination rule 10 destination port '80'
* set nat destination rule 10 inbound-interface 'eth0'
* set nat destination rule 10 protocol 'tcp'
* set nat destination rule 10 translation address '10.0.5.100'
* set nat destination rule 10 translation port '80'
* set nat destination rule 20 description 'Allow SSh from WAN to web01-02'
* set nat destination rule 20 destination address '10.0.17.117'
* set nat destination rule 20 destination port '22'
* set nat destination rule 20 inbound-interface 'eth0'
* set nat destination rule 20 protocol 'tcp'
* set nat destination rule 20 translation address '10.0.5.100'
* set nat destination rule 20 translation port '22'
* set nat source rule 10 description 'LAN TO CYBER'
* set nat source rule 10 outbound-interface 'eth0'
* set nat source rule 10 source address '10.0.5.0/24'
* set nat source rule 10 translation address 'masquerade'
* set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
* set service dns forwarding allow-from '10.0.5.0/24'
* set service dns forwarding listen-address '10.0.5.1'
* set service dns forwarding system
* set service ssh listen-address '0.0.0.0'   

***

**Reflection**   
In this assignment the issue I had and may still be having is making sure my wan can resolve/curl 10.0.7.27 address. This may be an error or not since VRRP could be causing some issues. Overall this project was not bad the only issue I really ran into was making sure to remember to turn on the adapters. 