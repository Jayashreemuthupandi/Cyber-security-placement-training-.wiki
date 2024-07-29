********# DAY - 09********

********## What is John The Ripper ?********

John the Ripper is a free password cracking software tool. Originally developed for the Unix operating system, it can run on fifteen different platforms. It is among the most frequently used password testing and breaking programs as it combines a number of password crackers into one package, automatically detects password hash types, and includes a customizable cracker. It can be run against various encrypted password formats including several crypt password hash types most commonly found on various Unix versions, Kerberos AFS, and Windows NT/2000/XP/2003 LM hash. Additional modules have extended its ability to include MD4-based password hashes and passwords stored in LDAP, MySQL, and others.

STEP 1 : Use man command to see the manual of John The Ripper tool.
<img width="1470" alt="353134477-4d4b74aa-76b7-47c0-8a6e-d4750b5bd15b" src="https://github.com/user-attachments/assets/ce03c2ed-c555-4235-9cde-0d75e74e5c7c">
<img width="1470" alt="353134499-4e80429c-4b23-4427-bae7-3df60a8c11a4" src="https://github.com/user-attachments/assets/f1247916-bc48-4bc0-a6f9-06857c6adbe2">

STEP 2 : Create a zip file and give the password.
<img width="1470" alt="353134573-1b502a43-6eed-44fc-ab9a-1e2f5562c939" src="https://github.com/user-attachments/assets/6cce820e-280f-4f94-acd3-aee975a680fe">
<img width="1470" alt="353134598-c22d6222-ed4c-4193-83de-ccbb52047fa0" 
src="https://github.com/user-attachments/assets/6582641a-b11b-4f31-933a-3b7574c409c0">
<img width="1470" alt="353134931-8b1b49d9-4c6f-4798-8e65-9c967b267c09" src="https://github.com/user-attachments/assets/c2e57430-7083-4be5-accd-7a03a1367aef">

STEP 3 : John the Ripper requires the password hash to be in a specific format. To convert the ZIP file’s password hash into the appropriate format, use the zip2john utility that comes with John the Ripper. Open a terminal and navigate to the directory containing the ZIP file.

Run the following command: zip2john your_file.zip > zip.hash.

This command extracts the password hash from the ZIP file and saves it in a file named zip.hash.
<img width="1470" alt="353134958-68acfa68-78e8-4855-a5c9-d34387fce5ef" src="https://github.com/user-attachments/assets/35224216-b773-4d5d-8f5c-5020db2b09c4">
<img width="1470" alt="353138061-309fa368-99a2-4eca-8ce6-a1abaced0965" src="https://github.com/user-attachments/assets/a03e6289-5b99-4b77-9e8d-7c374aaf28bb">

STEP 4 : The password given for the zip file is cracked and is made visible to the user.
<img width="1470" alt="353134978-e6a0cab2-25f5-48b7-9f39-90d78bbd35b8" src="https://github.com/user-attachments/assets/41dc71b4-563e-48a5-905d-eb667c13ec16">
