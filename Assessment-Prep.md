# Assessment Prep

## FW01

### Set Descriptions:

` configure `

` set interfaces ethernet eth0 description SEC350-WAN `

` commit `

` save `

` exit `

### Set Interface Addresses

set interfaces ethernet ethX address IPADDRESS/MASK

### Set Protocol & Name Server:

` set protocols static route 0.0.0.0/0 next-hop 10.0.17.2 `

` set system name-server 10.0.17.2 `

### Set NAT Rules

` configure `

` set nat source rule 10 description "NAT FROM DMZ to WAN" `

` set nat source rule 10 outbound-interface eth0 `

` set nat source rule 10 source address 172.16.50.0/29 `

` set nat source rule 10 translation address masquerade `

` commit `

` save `

### DNS Forwarding

![image](https://github.com/user-attachments/assets/1c04656d-ca51-4c47-8536-583760f08574)

## New VMs

### DHCP-02

` hostnamectl set-hostname dhcp02-lily `

#### Netplan

![image](https://github.com/user-attachments/assets/710700d0-7799-41c8-b205-39093bd1debc)

