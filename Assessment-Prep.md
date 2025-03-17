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

## New VMs

### DHCP-02

` hostnamectl set-hostname dhcp02-lily `