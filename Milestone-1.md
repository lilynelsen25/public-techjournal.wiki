# Milestone 1

## Lab

### Installing Hypervisor

* Using ESXi ISO, use Rufus to put the ESXi Installer on a USB stick. Settings are as follows.

![image](https://github.com/user-attachments/assets/64e80cd8-a97d-45d9-b0df-90d76c1772d7)

* Make sure ethernet is plugged into eth0 & IPMI port. 
* Plug USB into server.
* Log in to IPMI.

![image](https://github.com/user-attachments/assets/ac061ff7-0cf3-48e8-aab9-d0d57407fe2f)

* Boot up using iKVM.
* Restart and spam F11 to get to boot menu.
* Follow setup process, make sure to install to the largest of the two disks.
* Make sure the Network Interface is on the right ethernet port.
* Log in to ESXi with root creds.

![image](https://github.com/user-attachments/assets/6129653b-7e2d-49d1-b18d-07481d75816c)

* Create both a Virtual Switch and a Port Group called 480-WAN.

![image](https://github.com/user-attachments/assets/53029e3f-fb10-4288-9ab1-4790d3bedd98)

![image](https://github.com/user-attachments/assets/f0a69c44-7c67-4d10-9fe3-2f2e30801148)

* Create a firewall using a vyOS ISO and set up accordingly. (Documentation coming soon)

* Create a new VM called xubuntu-wan, set up internet connection using the connection settings below.

![image](https://github.com/user-attachments/assets/85062a94-254f-4160-8e33-33046cb197ca)
