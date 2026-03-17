# Installed oracle 26ai database and Created a database 'prod' using DBCA.
## environment used -
- OS = oracle linux 9 (64 bit)
- Database = Oracle AI Database 26ai
- Installation type = single instance
- storage = file system
## steps to install 26ai
### install oracle database prerequisites
<img width="683" height="212" alt="1" src="https://github.com/user-attachments/assets/baf872a1-1077-4867-8340-9659d2454ed6" />
<img width="696" height="276" alt="2" src="https://github.com/user-attachments/assets/67554b27-629c-4dc2-897a-91225c4d59f7" />

### creating usergroup and adding user
- already created by default
<img width="667" height="197" alt="3" src="https://github.com/user-attachments/assets/b92389d0-3b79-497b-b306-06b1fa9c58fc" />

### set oracle user password

<img width="690" height="117" alt="4" src="https://github.com/user-attachments/assets/77d47aa9-48a7-4d4f-8682-bc5841accb48" />

### configure SELinux

<img width="683" height="46" alt="6" src="https://github.com/user-attachments/assets/232e1d93-e052-4462-a6fe-2bb088f6d1b3" />

<img width="683" height="413" alt="5" src="https://github.com/user-attachments/assets/b7f2ed73-9d3e-45b6-b5de-3733398f5d07" />

### create oracle directory structure and give permissions

<img width="679" height="97" alt="7" src="https://github.com/user-attachments/assets/0dcb45ac-ff14-41dc-9663-9ca12a547a38" />

### install oracle 26ai software 

- unzip 26ai software at dbhome_1 loaction
<img width="720" height="89" alt="8" src="https://github.com/user-attachments/assets/8ba2f556-f04d-481e-9ad9-e47154762897" />

### execute ./runInstaller  from dbhome_1 location

<img width="664" height="73" alt="9" src="https://github.com/user-attachments/assets/f5167975-46fd-482f-ab93-354ac99f88dd" />

### follow the steps shown in images bellow to setup 26ai database-

<img width="806" height="616" alt="10" src="https://github.com/user-attachments/assets/43963326-cf6b-4d9b-a4e0-e7050e6fbbd6" />
<img width="816" height="618" alt="11" src="https://github.com/user-attachments/assets/737b2eec-3fd4-43d4-afbd-79a7019f8029" />
<img width="813" height="620" alt="12" src="https://github.com/user-attachments/assets/3c364661-a2c4-429c-b673-d95a387c8229" />
<img width="811" height="625" alt="13" src="https://github.com/user-attachments/assets/8990362e-0fef-4042-8701-9329952aa40c" />

- i have given root password to automatic run scripts / you can manually run scripts in later stages when promted.

<img width="813" height="606" alt="14" src="https://github.com/user-attachments/assets/dd29573b-1fce-439f-ba1e-a425ffb9d9d7" />
<img width="806" height="627" alt="15" src="https://github.com/user-attachments/assets/f7aeb3b1-2abf-4ce4-9cc2-daa3369d2d87" />
<img width="806" height="605" alt="16" src="https://github.com/user-attachments/assets/16700a89-0894-4707-97b1-78592ba83bfb" />
<img width="813" height="607" alt="17" src="https://github.com/user-attachments/assets/3fb5e055-63ba-4a86-91cd-b454df4f9489" />
<img width="816" height="617" alt="18" src="https://github.com/user-attachments/assets/804253de-7262-4598-87e0-ee9713faa7e2" />

### creating database prod using dbca and follow the steps as shown in images
<img width="662" height="43" alt="19" src="https://github.com/user-attachments/assets/ed3f2ec8-2528-4e5a-b332-062dbcb8c640" />
<img width="811" height="616" alt="20" src="https://github.com/user-attachments/assets/3746e534-4d93-42ea-8968-e52e3fbbef1a" />

<img width="818" height="625" alt="21" src="https://github.com/user-attachments/assets/2b437c6a-6935-4f4a-8e9c-8621ea313f81" />
<img width="812" height="619" alt="22" src="https://github.com/user-attachments/assets/937ef184-4ae4-4c6b-b753-fb9798ab85aa" />
<img width="810" height="614" alt="23" src="https://github.com/user-attachments/assets/e9f57048-ab3c-47bd-85a6-474a04816efe" />
<img width="814" height="620" alt="24" src="https://github.com/user-attachments/assets/c3234e94-0423-418f-b3c5-b20c587f5f1d" />
<img width="808" height="618" alt="25" src="https://github.com/user-attachments/assets/3934de54-5671-4b49-88d2-ca47e4273bbe" />
<img width="815" height="616" alt="26" src="https://github.com/user-attachments/assets/405f33e0-3902-4f1b-9dfb-f13206a6e5a5" />
<img width="820" height="617" alt="27" src="https://github.com/user-attachments/assets/88c2f018-937d-4008-aa62-040734ef7bb5" />
<img width="821" height="618" alt="28" src="https://github.com/user-attachments/assets/8d716252-47c7-4bad-ab50-18e752b86508" />
<img width="807" height="604" alt="29" src="https://github.com/user-attachments/assets/78cb5a18-5296-427e-a619-ad49c1f01f82" />
<img width="814" height="610" alt="30" src="https://github.com/user-attachments/assets/784b66e8-4b4f-431e-854f-028692c4b21b" />
<img width="814" height="605" alt="31" src="https://github.com/user-attachments/assets/5e31af6d-2127-4690-bc05-19149a572a01" />
<img width="789" height="628" alt="32" src="https://github.com/user-attachments/assets/f2545a75-cf7b-49f1-9098-1a813d026201" />
<img width="809" height="609" alt="33" src="https://github.com/user-attachments/assets/ca29231f-1391-4e4c-8bf0-e4c8f0ea13e7" />
<img width="812" height="617" alt="34" src="https://github.com/user-attachments/assets/d2daa9b9-9c18-420a-a25e-765e364b75c4" />

### post install checks-

<img width="647" height="416" alt="35" src="https://github.com/user-attachments/assets/f0dba4ac-31b7-46c6-ba5d-f366c270a7dd" />
<img width="664" height="138" alt="36" src="https://github.com/user-attachments/assets/f7ebb7bf-335b-47cb-9164-2d8ff7e66639" />
<img width="656" height="175" alt="37" src="https://github.com/user-attachments/assets/687ff081-2ae6-4abf-88ba-ded7abc9d281" />
<img width="644" height="145" alt="38" src="https://github.com/user-attachments/assets/6c2e4487-19f8-401d-b764-2eaea7c9c3ba" />
