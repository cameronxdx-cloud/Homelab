*Disabled on OPNSense WAN temporarily*
*The Internal static IP for OPNSense s 192.168.50.217*
## Order of operations for Layer 2
1. Set Cisco AP 
	1. Console in first
	2. Hold mode button as soon as it powers on 
	3. Make sure it pulls DHCP - wifi might be good test with phone
2. Set all ports on Upswitch, except for 3 ports to VLAN 10 only
	1. 3 Ports not setting from first step 
	2. Set 1 port(downstairsSwitch) to VLAN 10, and 20
	3. Set 2 port to proxmox to VLAN 10
	4. Set 3rd port to proxmox's 2nd port to VLAN 20
3. Downstairs switch set all ports except 1,2 to VLAN 10
4. Downstairs place ATT port to VLAN 20
5. Downstairs place upstairs port to VLAN 10, 20
6. Assig ATT Router IP to .249
7. Turn off DHCP on ATT Router
8. Enable Passthrough on ATT
9. Remove ATT port from VLAN 10 
10. Enable DHCP on OPNSense
11. Enable