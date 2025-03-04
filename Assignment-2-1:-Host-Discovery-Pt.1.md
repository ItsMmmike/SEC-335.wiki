# Host Discovery Pt.1

## Purpose:
In this lab, we learn about different methods of implementing and running port scans using our Class Kali Linux VM. 

## Materials:
* Class Kali VM
* Wireshark
* Bash
* Nmap

===
## Deliverables:

### Deliverable 1:

![{6E257799-4F5A-47B9-BF25-97FA51C05399}](https://github.com/user-attachments/assets/68741ef6-04c0-4034-832f-9e9559b5fc5c)

Figure 1: Screenshot of me using Wireshark on my Kali Class VM [10.0.17.35] to capture a TCP Handshake on port 80/tcp to the remote host [10.0.5.21].

### Deliverable 2:

![{46B5D871-CD33-4175-B492-BA7F5BB1CA70}](https://github.com/user-attachments/assets/4ce2ad00-d15b-436f-a42f-3db0124cc77e)

![{73A1836D-C158-44E2-8B4D-DBC1DCF95826}](https://github.com/user-attachments/assets/a45f6efd-3931-40fa-8346-c080360eaee1)

![{6C92009C-04C5-4DD4-84C1-63DABC9C5666}](https://github.com/user-attachments/assets/3ffd8c21-3f15-475e-a6d0-192ed346135d)

![{70E3D7DD-11C7-493C-B7F9-F6D613CE0CD9}](https://github.com/user-attachments/assets/1ac24154-38ba-41a0-934c-bc6b089d8be7)

Figures 2.1 + 2.2 + 2.3 + 2.4: Screenshots of me executing my “[portscanner.sh](https://github.com/ItsMmmike/SEC-335/blob/main/Week2/Assmt2-1/portscanner.sh)” script as well as demoing my added enhancements (CSV/Standard Output Options, Output to File, Input Validation for Target Host and Port Lists).

### Deliverable 3:
**Q.) What is the file “/dev/tcp/<host_IP>/<TCP_Port>” used for?**

* Based on my brief search online, “/dev/tcp” is a special file used to establish TCP network connections to the specified remote hosts (IP) and port (number). This file is useful as it can be used in bash to create a customized port scanning tool.


### Deliverable 4:

Figure 3: Screenshot of the Wireshark output on my Kali VM [10.0.17.35] after running a default nmap scan against [10.0.5.31] (“sudo nmap 10.0.5.31”).

### Deliverable 5:

![{1207025C-F406-47DA-A842-26C9EA050F44}](https://github.com/user-attachments/assets/855681d1-b097-4dd1-aeca-264025430b42)

Figure 4: Screenshot of the Wireshark output showing NMAP finding tcp port 3389 open on the [10.0.5.31] host.


### Deliverable 6:

![{D3345BD0-344A-4D37-8213-11126C9EB34A}](https://github.com/user-attachments/assets/60b17c7e-ea20-4804-92e1-3fb805fddcdb)

Figure 5: Screenshot of me using Wireshark to capture the output of the “sudo nmap 10.0.5.31 -p 3389” command.

### Deliverable 7:

![{ABD966FF-D3AE-4C6A-8AA0-77F8A66DFE1C}](https://github.com/user-attachments/assets/faa9b5f5-59b3-4a8c-b186-083603df90e4)

Figure 6: Screenshot of me using Wireshark to capture the output of the “sudo nmap -Pn 10.0.5.31 -p 3389” command.