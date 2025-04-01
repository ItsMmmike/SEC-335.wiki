# Linux Permission Vulnerabilities

## Purpose:
* In this lab, we explore file permissions as well as vulnerabilities associated with the Linux Operating System. Additionally, we learn how to locate files with potentially vulnerable SUID and World Writeable permissions.

## Materials:
* Class Kali VM
* gcc (C Compiler)

===
## Working Notes/Documentation:

### Compiling effective_user.c Program using gcc
> In order to use the "effective_user.c" C program for this lab, we must first compile the program using gcc

```bash
# Command used to compile C Program on Linux
gcc effective_user.c -o effective-user
```

### Viewing File Permissions for Linux Files

In order to list the file permissions for a given file on a Linux system, you can use the following command below:
* `ls -l <file-here>`
* `stat <file-here` --> Alternative command to use - Displays the file permissions in octet form)

Here, we should see that the output permission settings in a format similar to below:

- rwx (file-owner-perms) rwx (group-perms) rwx (everyone/other-perms)

This can be converted into octet form by adding the values of each permission setting:
* `r` = Read    - 4
* `w` = Write   - 2
* `x` = Execute - 1

### Setting the SUID bit for the "effective_user" file

In order to set the SUID bit for a given executable file on Linux, you can run the following commands:

```bash
# Change file ownership to root
sudo chown root:root <file-here>

# Add SUID bit to file
sudo chmod u+s <file-here>
```

### Finding SUID programs on Linux

To locate all SUID programs on a given Linux system, you can use the following command below:

```bash
# Command use to retrieve all SUID programs found on the local Linux system
find / -perm -u=s -type f 2>/dev/null
```

### Making a "World Writeable" file on Linux

In order configure a file as "World Writeable" on a Linux system, you can run the following command:

```bash
# Command use to set a file as "World Writeable" on Linux
sudo chmod o+w <file-here>
```

### Finding World Writeable file on Linux

To locate all World Writeable files on a given Linux system, you can use the following command below:

```bash
# Command use to retrieve all SUID programs found on the local Linux system
find / -perm -o+w -type f 2>/dev/null
```

===
## Deliverables:

### Deliverable 1:
![image](https://github.com/user-attachments/assets/679e69be-1e1c-43da-b652-86fa391b4868)

Figure 1: Screenshot of me compiling the "effective_user.c" program on my Class Kali VM and the program being run as both the standard user and root accounts.

### Deliverable 2:
![image](https://github.com/user-attachments/assets/88eb9ed9-6c17-4275-afaa-95d473a3fa7b)

Figure 2.1: Screenshot of me using the `ls -l` command to find the permissions for the "effective_user" file.
  * Here I found the effective permissions to be `0775`

![image](https://github.com/user-attachments/assets/cff8d1d2-d735-4886-9161-16af5e20f258)

Figure 2.2: Screenshot of me using the `ls -l` and `stat` commands to find the permissions for the "/user/bin/passwd" file.
  * Here I found the effective permissions to be `4775` (this is different since the SUID bit has been set --> meaning that the program runs with the owner's permissions, which is root in this case)


### Deliverable 3:
![image](https://github.com/user-attachments/assets/59642c14-f6c7-4bd2-a9ac-137b99b0fb78)

Figure 3: Screenshot of me successfully setting the SUID bit for the "effective_user" file and the program being run as root from my standard user account.

### Deliverable 4:
![image](https://github.com/user-attachments/assets/bfc3afef-e343-4363-b7db-4bdb9ff53fe3)

Figure 4: Screenshot of me using the find command to locate my "effictive_user" SUID program on my Class Kali VM.

### Deliverable 5:
![image](https://github.com/user-attachments/assets/486b55a3-9aa6-4be7-85ef-aeba0bed8aec)

Figure 5: Screenshot of me using a find command to locate the "/usr/bin/booger" hidden SUID program on the (10.0.17.200) Rocky Target System.

### Deliverable 6:
![image](https://github.com/user-attachments/assets/481fe2d9-b4c5-4709-92d8-b34a6385d8e2)

Figure 6: Screenshot of me using the find command to locate the "test.txt" world writable file on my Class Kali VM.


### Deliverable 7:
![image](https://github.com/user-attachments/assets/c8980d04-90aa-4a78-a5c9-36fb8796471b)

![image](https://github.com/user-attachments/assets/7ef32055-4a2d-4ce4-8caf-2f7c23c70dd8)

Figure 7: Screenshots of me using a similar command to Deliverable 6, being used to find the world writable file "/usr/share/games/solitaire" on the (10.0.17.200) Rocky Target System.



