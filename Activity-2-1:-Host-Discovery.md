# Host Discovery

## Purpose:
In this activity, we use tools and commands such as ping, fping, nmap, and Wireshark in order to learn how to conduct active reconnaissance to enumerate live hosts on a given network.

## Materials:
* Class Kali VM
* ping
* fping
* nmap
* Wireshark

## Reflection:
Overall I found this class activity to be helpful as I was able to better understand the differences between network host reconnaissance tools such as ping, fping, and nmap. I thought it was interesting being able to test and observe the differences between each tool (as well as learning how to script out own tools). Lastly, I found Wireshark to be a useful utility for analyzing/monitoring network traffic during my testing between my Kali host and the target systems as it provided me with useful insight into how each command line tool worked.

===
## Working Notes/Documentation:

### Wireshark
> Wireshark is a useful Network Analyzer tool that can be used to view network traffic/packets
* To run Wireshark on our Kali VM, open a terminal and run `sudo wireshark` > then select `eth0` to listen to traffic on your local network (Ethernet LAN) > Click on "Stop Scan" on the top left to end your network scan.
* Additionally filters can be applied to limit what packets you view from the output of your network scan.

![{3A240C6C-F5E1-44F5-A69D-8ECB03819A5C}](https://github.com/user-attachments/assets/3c11a4cb-597b-4b55-9fa5-f483fd7277a7)

### Ping
> The Ping command uses the ICMP Network Protocol in order to determine whether a given host is online/responsive.
* In this lab activity, I created a bash [ping sweeper](https://github.com/ItsMmmike/SEC-335/blob/main/Week2/ping_sweep.bash) script in order to scan for hosts within a given IP range.
* Additional Note: Although this method was successful in locating active hosts within the specified range - it does take some time to complete when compared to cmd utilities such as fping or nmap (especially when there are many hosts to scan)

![{E80D6C28-2161-49E9-B7F2-8A557695437E}](https://github.com/user-attachments/assets/acbfcfef-c8a0-462e-bb10-9c8ad32f3a7e)

![{751DDFE6-9432-489B-9D67-345D3F79D780}](https://github.com/user-attachments/assets/f4d01026-ede7-4cb7-87f6-0ef1c4b4e874)

### Fping
> [Fping](https://linux.die.net/man/8/fping) (or "Fast Ping") is a command line tool similar to Ping, however it is able to complete ping sweep scans much faster due to being able to ping multiple hosts at once.
* For this activity I looked into writing a one-liner script to get fping to run a ping sweep for a specified range of IPs then to send its output to a file (ex. "sweep2.txt")
* The following command below was used to locate hosts within the target range as shown below:

```bash
fping -g 10.0.5.2 10.0.5.50 | tee hosts.txt | fping -a > sweep2.txt
```

![{1CCE90C0-7D9D-4FB7-AFAC-78A1C9F31730}](https://github.com/user-attachments/assets/a75e2a72-1324-45a4-8c81-a3849a9dd827)

### NMAP
> [NMAP](https://nmap.org/book/man.html) (Network Mapper) is an open-source cmd tool commonly used to used to scan network IPs and Ports to discover open hosts and services. This utility is also commonly used to locate potential vulnerabilities within a given network environment.
* In this activity, I used NMAP to scan for open hosts within a given IP Range and then output the result to a file (ex. sweep3.txt)
* The following command below was used to locate hosts within the target range as shown below:

```bash
sudo nmap -n -vv -sn --open 10.0.5.2-50 | grep "Nmap scan report for" | cut -d ' ' -f5 > sweep3.txt
```

![{BB27A91D-E85E-4672-B86C-1F9C89F40F1E}](https://github.com/user-attachments/assets/135b8fe1-4d9c-4dab-8fc4-045387dc2ba7)
