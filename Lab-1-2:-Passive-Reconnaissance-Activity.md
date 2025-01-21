# Passive Reconnaissance Activity

## Purpose:
* In this lab, we learn how to use available passive reconnaissance and OSINT tools in order to find out as much public information as possible on a given organization.

## Materials:
* Class Kali VM
* Kali CLI Tools:
  * theHarvester
  * Metagoofil
  * Exiftool
* Google Dorking
* Site Reports (https://sitereport.netcraft.com)

## Objective:
* For this activity, we worked as a group in order to find out as much information on a given medium-sized organization (in this case, our group conducted a search on the domain `rockspotclimbing.com`)

![image](https://github.com/user-attachments/assets/36e21c08-6e09-4623-9cfc-6ea550baed17)

===
## Working Notes/Documentation:

### theHarvester
> Useful tool for acquiring OSINT information on a given organization (Note: May need to run tool multiple times in order to acquire all information on a given website)
* For this activity, we used [theHarvester](https://www.kali.org/tools/theharvester/), which is an open-source cli tool that can be used to acquire a list of publicly available information on our selected organization. In this case, we were able to obtain information such as: Domain Names, IPs, and Emails. 

```bash
# Runs theHarvester, specifies domain to search, specifies all sources to search --> then outputs results to a txt file
theHarvester -d <domain-name-to-search> -b all > output.txt

```

### Metagoofil/Exiftool
> Useful tools for acquiring and analyzing publicly available files
* Note: We were unable to get this tool to work fully for this activity as it required a http proxy server (which was unavailable at that time)

Steps used to get Metagoofil to search for files on specified domain:
```bash
# Install Metagoofil
sudo apt update
sudo apt install meatagoofil

# Commands used to find pdfs on target domain
mkdir metagoo_out
sudo metagoofil -d <target-domain-name-here> -t pdf -l 10 -f metagoo_out/domainfiles.txt

```

Script used to download pdf files from Metagoofil output:
> Note: Make sure to save/run this as a bash file
* **Script below does not work, needs http proxy
```bash
#!/bin/bash

input="/<path-to-output-dir>/metagoo_out/domainfiles.txt"
counter=0

while read -r line; do
  curl "${line}" -o "/<path-to-output-dir>/metagoo_out/${counter}.pdf" --user-agent "Mozilla/5.0"
  let counter++
done < "${input}"
```

Steps used to analyze file metadata using Exiftool:
```bash
# Install Exiftool
sudo apt update
sudo apt install exiftool

## Nav to output directory of found files from target domain
cd /<path-to-output-dir>/metagoo_out/ 

# Commands used to analyze file metadata using exiftool

## Individual File Search
sudo exiftool <filename.pdf>

## Search All PDF Files
sudo exiftool *.pdf | more

```

### Google Dorking
> Useful tool for quickly navigating the google search engine to query for specific information, text, websites, and files.

* Neat Resource/Reference Sheet of Google Dork Syntax --> [Here](https://www.imperva.com/learn/application-security/google-dorking-hacking/)

### Site Reports
> Useful web tool used to identify the technologies used for a given website/domain
* In order to generate a site report first navigate to `https://sirereport.netcraft.com` and Input a domain to search
* From here, you should be able to obtain a variety of information on your selected website/domain (if it exists)

![image](https://github.com/user-attachments/assets/37530e69-2c26-4793-ab7b-f28ae4a843bb)

