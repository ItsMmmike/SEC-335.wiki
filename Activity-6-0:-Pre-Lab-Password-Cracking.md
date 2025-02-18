# Pre-Lab Password Cracking

## Purpose:
* In this Pre-Lab Activity, we learn how to generate simple password hashes using MD5 and SHA256 algorithms on our Class Kali VMs.
* Additionally, we look into the online search results for each password hash to better understand the accessibility of cracked password hashes on the internet.

## Materials:
* [rockyyou.txt](https://www.kaggle.com/datasets/wjburns/common-password-list-rockyoutxt) (Password List File)
* Class Kali VM

===
## Working Notes/Documentation:
> Note: For this activity, my test sample password will be `secret1` (which is a common password included in the rockyou.txt password list file)

### Creating an MD5 Password Hash
In order to create an MD5 Password Hash on my Class Kali VM, I used the following command below:

```bash
# Generates MD5 hash of the provided password string
echo -n 'secret1' | md5sum

```

![{76753B43-071F-49CF-BE6B-04588C5A0E6F}](https://github.com/user-attachments/assets/ba98f85d-b2fe-43fb-9615-122bb475b14b)

As shown above, the following MD5 Password Hash was generated for the `secret1` password:
`e52d98c459819a11775936d8dfbb7929`

### MD5 Password Hash Online Search
* Based on a brief internet search, I was able to locate the reverse MD5 Hash for my activity password
* To find this result, I ran a browser search using the keywords: `<MD5-Password-Hash-Here> hash`

![{7296ED05-E3B6-45B4-81E7-1D1A7AE12460}](https://github.com/user-attachments/assets/78915d56-bdb8-4f6c-ad0a-4f2c7eac4acd)



### Creating a SHA256 Password Hash
In order to create an MD5 Password Hash on my Class Kali VM, I used the following command below:

```bash
# Generates SHA256 hash of the provided password string
echo -n 'secret1' | sha256sum

```

![{25A32052-71C9-414E-8E60-DB8986A4291B}](https://github.com/user-attachments/assets/562c2e64-e621-4ea2-8e2a-f3df6b538fe2)

As shown above, the following SHA256 Password Hash was generated for the `secret1` password:
`5b11618c2e44027877d0cd0921ed166b9f176f50587fc91e7534dd2946db77d6`


### SHA256 Password Hash Online Search
* Running another brief search of my output password hash online, I was able to locate the reverse SHA256 hash
* To find this result, I ran a browser search using the keywords: `<SHA256-Password-Hash-Here> hash`

![{6A891203-DC4B-4BD9-B975-8388735FEB2E}](https://github.com/user-attachments/assets/c41251ea-9665-4329-875a-5b67258436c6)

===
## Deliverables:

### Deliverable 1: 

![{76753B43-071F-49CF-BE6B-04588C5A0E6F}](https://github.com/user-attachments/assets/ba98f85d-b2fe-43fb-9615-122bb475b14b)

![{25A32052-71C9-414E-8E60-DB8986A4291B}](https://github.com/user-attachments/assets/562c2e64-e621-4ea2-8e2a-f3df6b538fe2)

> Figures 1.1 + 1.2: Screenshots of my generated MD5 and SHA256 Password Hashes for the "secret1" rockyou.txt wordlist string

### Deliverable 2:

![{7296ED05-E3B6-45B4-81E7-1D1A7AE12460}](https://github.com/user-attachments/assets/78915d56-bdb8-4f6c-ad0a-4f2c7eac4acd)

![{6A891203-DC4B-4BD9-B975-8388735FEB2E}](https://github.com/user-attachments/assets/c41251ea-9665-4329-875a-5b67258436c6)

> Figures 2.1 + 2.2: Screenshots of my online reverse searches for my MD5 and SHA256 password hashes