# Kali - Apt Update Not Working (Fix)

## Issue:
While working on this week's lab activities, I noticed that I was unable to update the apt package repositories for my Kali system due to expired GPG Keys:

![image](https://github.com/user-attachments/assets/c701387a-365b-47a2-8e65-2787ff85dee7)

===
## Working Notes/Documentation:

### Apt Update Expired GPG Key Fix/Solution
* In order to get "apt update" working again on my kali VM, I used the following commands:

```bash
# Info to get apt update working on kali linux (ran as sudo)

# Create + Navigate to temp directory
mkdir ~/temp
cd temp

# Download and Import Kali gpg keys
wget -qO - https://archive.kali.org/archive-key.asc > ./kali.key
gpg --no-default-keyring --keyring ./kali_keyring.gpg --import kali.key
gpg --no-default-keyring --keyring ./kali_keyring.gpg --export > ./kali.gpg
sudo mv ./kali.gpg /etc/apt/trusted.gpg.d

### Alternative Command to Run
sudo wget https://archive.kali.org/archive-key.asc -O /etc/apt/trusted.gpg.d/kali-archive-keyring.asc

# Update apt package repositories
sudo apt update

```

### Screenshot of "apt update" working:

![image](https://github.com/user-attachments/assets/3a585a93-d2b7-43b4-b3e7-573d4dc15c76)

### REF Links:
* https://www.reddit.com/r/Kalilinux/comments/ij7trs/unable_to_update_kali_on_pi/ (correct kali keyserver location)
* https://askubuntu.com/a/1300076 (commands used to import GPG keyring)
