# ORACLE 26ai installation on REDHAT 9, with zoho database using DBCA
## environment used -
- Os = REDHAT 9 (64bit)
- Database = oracle ai database 26ai
- installation type = single instance
- storage = filesystem
- os details 
<img width="720" height="368" alt="1" src="https://github.com/user-attachments/assets/ea056220-b026-456b-bac8-65b54a0a916e" />

## install oracle database prerequisites
- use command - curl -o oracle-ai-database-preinstall-26ai-1.0-1.el9.x86_64.rpm https://yum.oracle.com/repo/OracleLINUX/OL9/appstream/x86_64/getPackage/oracle-ai-database-preinstall-26ai-1.0-1.el9.x86_64.rpm

###  now run the following command shown in picture
<img width="666" height="239" alt="2" src="https://github.com/user-attachments/assets/54a14ee1-370e-4cfc-8ab8-ec25dbb3caa2" />
<img width="645" height="328" alt="3" src="https://github.com/user-attachments/assets/811e486a-55c0-486b-bf74-02e3ff54b09b" />

### create oracle directory structure-
<img width="670" height="102" alt="6" src="https://github.com/user-attachments/assets/1bf71fd7-fc98-4ee8-a7d7-2186f7f14452" />

### set oracle user password
- passwd oracle

### unzip 26ai software at oracle home location-

<img width="650" height="83" alt="7" src="https://github.com/user-attachments/assets/f572285a-50ef-4c10-80cd-6311eeef5dcd" />

### configure SELinux
<img width="642" height="47" alt="5" src="https://github.com/user-attachments/assets/b9103ce7-4ca4-432a-9015-6136470e9ce7" />

<img width="651" height="456" alt="4" src="https://github.com/user-attachments/assets/69d65085-8593-447a-86ce-a0201ee30694" />

- chown -R oracle:oinstall /u01
- chmod -R 755 /u01
### Restart os and login with oracle user

<img width="690" height="562" alt="8" src="https://github.com/user-attachments/assets/d8a51220-3d14-4b0a-9aaa-c3a09bf6a65c" />

### execute the ./runInstaller  from dbhome_1 location
<img width="672" height="98" alt="9" src="https://github.com/user-attachments/assets/bc984a39-477e-4761-82e2-474756993e5d" />

### follow the steps in the pdf bellow-
https://mega.nz/file/Xo4yTY7C#OrdwmBOnEnLn0T6s2S6BUo73Y1YoLf48-Nycgied_kM

### now run DBCA utility
<img width="645" height="31" alt="20" src="https://github.com/user-attachments/assets/ca4598b6-b46e-4128-90dd-8926e08e11dd" />

### follow the steps shown in pdf bellow to setup zoho database-
https://mega.nz/file/z9xCUBKY#_VUHY7eAQxBVILF8K6CwEzaKHuPe5Rq9Da0oaO4jaoQ

### post installation checks-

<img width="742" height="454" alt="36" src="https://github.com/user-attachments/assets/a6c77198-ae6b-488e-8550-e9f828417e56" />

<img width="772" height="259" alt="37" src="https://github.com/user-attachments/assets/06436531-1f49-4ece-9850-66ffd5993678" />
<img width="775" height="155" alt="38" src="https://github.com/user-attachments/assets/f559eb02-1af2-45f4-a28b-288be78ad727" />
