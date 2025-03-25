# SQLi Review

## Purpose:
In this lab, we set up a SQLi-Labs server environment on our Kali VM in order to test using SQL Injection commands. Additionally, we review methods for running Union SQL Injections to retrieve information (ex. Tables, usernames, and passwords) from the target database.

## Materials:
* Class Kali VM
* SQLi-Labs
* MySQL server
* [sqlmap](https://www.kali.org/tools/sqlmap/)

===
## Working Notes/Documentation:

### Note-Title-Goes-Here
(info here)

===
## Deliverables:

### Deliverable 1:
![image](https://github.com/user-attachments/assets/6253239b-d109-40b4-bd58-92fce3204b04)

Figure 1: Screenshot of me using an SQLi Query to retrieve the Login name and Password for an arbitrary user.

### Deliverable 2:
![image](https://github.com/user-attachments/assets/5612a9b9-3da5-4bfd-bad5-89e1469b1596)

![image](https://github.com/user-attachments/assets/4dc67f24-646f-4d02-86b7-556c26c06243)

Figures 2.1 + 2.2: Screenshots of SQL Inject Query resulting in an Error condition where the number of columns are exceeded. Here I used the “Union Operator” to determine that there are 3 columns in the current database table.

### Deliverable 3:
![image](https://github.com/user-attachments/assets/7aea71af-840f-447e-922e-ca2944b8a627)

Figure 3: Screenshot of me running an SQLi Union Select Query to display my own values for Login Name and Password.

### Deliverable 4:
![image](https://github.com/user-attachments/assets/148e7e06-9da7-4bab-9dfc-e4c8083151b3)

Figure 4: Screenshot of me running another SQLi Union Select Query to display the mysql user and database.

### Deliverable 5:
![image](https://github.com/user-attachments/assets/572594a4-801a-467b-9c30-368bd6a0d2fc)

Figure 5: Screenshot of a SQLi Union Query being used to dump all tables in the current database.

### Deliverable 6:
![image](https://github.com/user-attachments/assets/9af649ef-c2bb-4418-b198-6abb1ce2b264)

Figure 6: Screenshot of a SQLi Union Query being used to dump all usernames and passwords in the current mysql table.

### Deliverable 7:
![image](https://github.com/user-attachments/assets/3d0e2510-ae86-4dfc-aee4-0a2d902ff49d)

![image](https://github.com/user-attachments/assets/7426ba2d-11bb-420e-bf25-9246cf6a8be4)

Figures 7.1 + 7.2: Screenshot of sqlmap on my Class Kali VM being used to dump the contents of the user table in the security database of the target SQLi-Labs Server.