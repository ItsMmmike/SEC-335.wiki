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
