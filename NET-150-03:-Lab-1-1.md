# Lab 1-1: Network Connectivity Testing

## Lab Overview

**Objectives:** Test simple network connectivity using common command-line tools like ping, tracert, and nslookup. Introduce concepts of IP addresses and host names.

**Summary:** Learned about the _ping_, _tracert_, _ipconfig_, and _nslookup_ commands on Windows OS.

**Problems & Troubleshooting:** N/A

***

# Lab Work

## Part 1:

### ipconfig:

#### Ethernet Adapter

**IPv4 Address:** 172.16.250.139
**Subnet Mask:** 255.255.255.0 (/24)
**Default Gateway:** 172.16.250.250

### ipconfig /all

**Physcial Address (MAC Address):** 04-D4-C4-02-F4-FD
**DNS Server(s):** 216.93.145.253, 216.93.145.247

### ping

Ping of default gateway IPv4.

![image](https://github.com/user-attachments/assets/09c53dee-9f05-4a88-b43a-b810b24be38a)

Ping of www.google.com

![image](https://github.com/user-attachments/assets/c7712e30-778c-4bda-b5a2-778c83f50877)

Ping of neighboring machine.

![image](https://github.com/user-attachments/assets/83c96ba8-a16a-4dc5-9f59-546f26e992f4)

## Part 2:

### tracert

**Hop Number:** 13

** Names of Routers:**

1. 172.16.250.254
2. 112-0-0-10.champlain.edu [10.0.0.112]
3. 10.0.2.2
4. 204.13.40.101
5. 65-183-130-25-static.burlingtontelecom.net [65.183.130.25]
6. 15169-dc10.equinix.com [206.126.237.242]
7. 108.170.246.67
8. 142.251.49.187
9. 142.251.69.20
10. 142.251.69.0
11. 108.170.248.97
12. 142.251.53.151
13. lga34s40-in-f4.1e100.net [142.251.41.4]

### nslookup

**IP Addresses Assigned to bing.com:** 3

![image](https://github.com/user-attachments/assets/d3438ccf-19b5-4029-9c29-f943bda74da5)

**IP Addresses Assigned to champlain.edu:** 1

![image](https://github.com/user-attachments/assets/fa5a9596-e13d-41de-b92f-ecdc025b8ce2)