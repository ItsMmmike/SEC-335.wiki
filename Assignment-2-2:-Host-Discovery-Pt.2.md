# Host Discovery Pt.2

## Purpose:
In this assignment, we use Wireshark and NMAP in order to learn how to conduct port scanning and host discovery of systems using our Class Kali and Win10 VMs.

## Materials:
* Class Win10 VM
* Class Kali VM
* Nmap
* Wireshark

## Reflection:
Overall, I found nmap to be a useful tool for enumerating devices on the network as well as locating open ports/services on said systems.
In terms of ethical hacking, I find this to be an especially useful tool as nmap can be used to help provide insight on potentially vulnerable systems and services (which could then potentially be exploited to gain access into a target environment). I also appreciate the customizability of the nmap command as you can use a variety of different flags and options to best suit the needs of your network test and or reconnaissance. 

===
## Working Notes/Documentation:

### Nmap Flag Notes
* `-sV` - Retrieves information on Services running on the system (if found).
* `-p <ports/port-range-here>` - Flag used to specify what ports nmap should be used to scan.
* `-A` - Agressive Scan, used to locate information such as OS Detection, Version Detection, Script Scanning, and traceroute.

===
## Deliverables:

### Deliverable 1:

![image](https://github.com/user-attachments/assets/6d4e93a8-65c1-4572-b719-fbf528c67b35)

Figure 1: Screenshot of Wireshark being used to capture a ping between my Class Kali VM (10.0.17.35) and my Win10 VM (10.0.17.31). Additionally, an nmap scan is run against my Win10 VM on port 9999.

### Deliverable 2:

![image](https://github.com/user-attachments/assets/e7e98805-3680-41b6-b0d6-d7f6c7714e88)

Figure 2: Screenshot of me using Nmap on my Kali VM to run a scan of the RDP port (tcp/3389) on my Win10 VM.

### Deliverable 3:

![image](https://github.com/user-attachments/assets/17708807-18a5-4683-a653-5fbb69dbd314)

Figure 3: Screenshot of me using FreeRDP on my Kali VM to remotely access my Win10 VM’s desktop via RDP.

### Deliverable 4:

![image](https://github.com/user-attachments/assets/b724e4b6-d357-423f-beb5-bf616e026aa5)

Figure 4: Screenshot of me running an nmap scan against my Win10 VM using the “sV” flag to retrieve version information on services running on the target system.

### Deliverable 5:

![image](https://github.com/user-attachments/assets/5c26c919-b0f1-4963-a564-dff0dfd8701c)

Figure 5: Screenshot of me running a similar nmap scan against my Win10 VM, using the “sV” and “A” flags in order to retrieve additional information on services running as well as OS detection (which was not able to accurately determine the OS of the target system).

### Deliverable 6:

![image](https://github.com/user-attachments/assets/56cb3372-6bea-4d7e-beb9-e6ccb19b6b4b)

Figure 6: Screenshot of me running a nmap scan against my Win10 VM, here I used the “p” option to specify a scan of only tcp ports 1-6000.

### Deliverable 7:

![image](https://github.com/user-attachments/assets/4360c946-a302-49da-a0ec-5c8b0fe9a8ba)

Figure 7: Screenshot of me re-running the scan from Deliverable 6 after enabling network discovery and file & print sharing on my Win10 VM. (Here, we can see additional tcp ports 135, 139, and 445 open on nmap scan).

### Deliverable 8:

![image](https://github.com/user-attachments/assets/d4d39d0d-2134-43cc-aa17-26ac33a6c19d)

Figure 8: Screenshot of me using nmap to run a scan of my Win10 VM, here I use the “sV” and “p” flags to run a version scan on port services as well as specify the scanned ports (tcp ports 135, 139, 445, and 3389).


### Deliverable 9:

![image](https://github.com/user-attachments/assets/23342af1-582c-4414-9d60-6253a4763a28)

Figure 9: Screenshot of me using nmap to run an Aggressive Scan against my Win10 VM (OS Detection, Version Detection, Script Scanning, and traceroute) on the specified tcp ports (135, 139, 445, and 3389).