# DATABASE UPGRADE CONCEPT

## Need of Upgrade -
## Upgrading an Oracle Database is required for several important reasons:

### New Features

- Each new version (like 12c → 19c → 23ai→26ai) provides:

1- Performance improvements

2- Automatic indexing

3- Improved partitioning

4- Better JSON support

5- Enhanced security features

### Security Fixes

- Older versions stop receiving security patches after End of Support (EOS).

### Performance Improvements

- Optimizer improvements, better memory management, faster execution plans.

### Support & Compliance

- Oracle only provides:

1-Bug fixes

2-Critical Patch Updates (CPU)

3-Technical support 

for supported versions (like 19c LTS).

### Application Requirements

- Many applications require a minimum DB version.

## Difference between upgrade and migration-
 
- Upgrade = Same database, new version

- Migration = Same data, new environment


<img width="585" height="308" alt="difference upgrade and migration" src="https://github.com/user-attachments/assets/b140e952-d464-4990-b551-19ac9bc1a2c3" />

## Methods to Upgrade Oracle Database-
1-DBUA (Graphical Upgrade) - simple ,Automatic pre-checks. used for small databases.

2- using autoupgrade utility - can upgrade multiple databases at a time .


***



# DATABASE UPGRADE FROM 12C TO 19C USING autoupgrade.jar utitity.

### we are upgrading database ZOHO from 12c to 19c  for that install 19c software using ./runInstaller  at u01 location and install 12c software and databse with name ZOHO at u02 location in the same server.

## pre upgrade steps-

### before upgrade flashback mode should be on and FRA should have sufficient space .
### create user in 12c zoho database for post validation after upgrade 
<img width="755" height="137" alt="create user" src="https://github.com/user-attachments/assets/1c6e2bf4-eaf3-4d4d-a64b-c94736134322" />
<img width="759" height="128" alt="create session previalge" src="https://github.com/user-attachments/assets/98e1ba81-b7f0-43a1-9986-358f2580e293" />


### validate invalid objects using utlrp.sql

- NOTE -there should not be any invalid objects related to system , other invalid objects may be considerd.

<img width="771" height="235" alt="1 ident ivalid object" src="https://github.com/user-attachments/assets/514cedd5-63bc-4ce0-94e0-ed35ffa50c26" />
<img width="724" height="423" alt="1 object 0 error" src="https://github.com/user-attachments/assets/7b20a517-b63c-46f1-a4c3-0ed5524ef6f6" />

### checking invalid objects count

<img width="719" height="151" alt="2 checking invalid objects" src="https://github.com/user-attachments/assets/26a2bfc3-cfa5-4506-bda5-9cc9adcea603" />

### purge recycle bin

<img width="768" height="178" alt="3 purge recycle bin" src="https://github.com/user-attachments/assets/85e8ae7d-7ed6-4c0d-962e-b9431dd470d8" />

### check the file system of soucre database (12c)

<img width="750" height="144" alt="4 check file system of 12c" src="https://github.com/user-attachments/assets/0cbd8e78-b51b-46b7-a2d9-0875c81d5902" />

### identify OS verion ( it should be 7.7 or higher )

<img width="607" height="202" alt="4 checking os version" src="https://github.com/user-attachments/assets/353653b8-3364-4899-9005-5ff865f65c0e" />

### make directory where all the upgrade logs will be saved 

- i have made directory  /u02/migrate_to_19c 

<img width="463" height="52" alt="5 making dir for logs" src="https://github.com/user-attachments/assets/5d4e316e-8a0f-4d17-82de-7af4cc7dc409" />

### check the java version (it should be 1.8  to run java code properly)

<img width="666" height="97" alt="7 checking java version" src="https://github.com/user-attachments/assets/10464cb3-6aba-4f1b-8cdb-f733683b0b56" />

## upgrade steps

### identify the autoupgrade utility location ( it should be located at target database location  19c)

<img width="716" height="77" alt="6 find auto upgrade utility" src="https://github.com/user-attachments/assets/4d456b5a-4fa3-488f-af51-4a9dfd84bc98" />

### create configuration file using bellow command.
- specify location in starting of command where you want to save logs and config file or be inside the directory where you want logs and congfig file.

<img width="1317" height="61" alt="8 creating  configuration file" src="https://github.com/user-attachments/assets/1034a184-a5f4-43c9-8586-de7a0db7f793" />

### rename the config file according to your wish -

<img width="707" height="99" alt="9 rename config file accoding  to you" src="https://github.com/user-attachments/assets/ef092685-57a6-4756-939d-07a47019c031" />

### check db sid and host before editing the configuration file
- db sid = ZOHO

<img width="720" height="377" alt="9 1 check db sid" src="https://github.com/user-attachments/assets/f7f7792c-e140-4458-accd-2af60a7964d3" />
- host - localhost

<img width="727" height="85" alt="9 2 check hostname" src="https://github.com/user-attachments/assets/e672c9fe-34f0-4ffc-ace1-f18ad50abf45" />

### edit config file using vi editor -

<img width="705" height="48" alt="10 0 vi configfile" src="https://github.com/user-attachments/assets/60f09172-ca4f-4576-a9d4-b37ad79bd132" />

- Before editing config file- 
<img width="724" height="426" alt="10 before ediding config file" src="https://github.com/user-attachments/assets/bf873b3e-413a-4d1c-9e74-5f83b0946e5d" />

- after edit ( make entries only in non commented lines as of now)


<img width="703" height="427" alt="10 1 after editing config file" src="https://github.com/user-attachments/assets/d3a3f301-da65-42ba-a09b-abbbf87b7f4b" />

### auto upgrade phases -

- ANALYZE
<img width="1361" height="55" alt="11 running anlyze mode" src="https://github.com/user-attachments/assets/fb9f3005-6761-474f-ae82-dc72a6c4b67a" />


<img width="793" height="402" alt="11 1 list job analyze" src="https://github.com/user-attachments/assets/f4d1a1b9-e9e4-4283-9295-ffda1a0343db" />

<img width="880" height="112" alt="11 2 anlyze fishish" src="https://github.com/user-attachments/assets/755e21aa-b397-4368-ab8e-b97bfd75be70" />

- FIXUPS 
<img width="1355" height="38" alt="12 running fixups" src="https://github.com/user-attachments/assets/2f16ced9-0a4a-4dbf-8e1b-5e34633f5671" />
- monitering progress useing jsj command


<img width="933" height="497" alt="12 1 fixups jsj" src="https://github.com/user-attachments/assets/522a18ba-e8f4-457f-a20c-df4da5d7a9b7" />

- checking the status of fixups - using status -job 101(job id)


<img width="815" height="486" alt="12 2 fixups status -job 101" src="https://github.com/user-attachments/assets/68da4e21-1c76-4123-9a9d-e096356475ee" />


- fixup completed 

<img width="856" height="307" alt="12 5" src="https://github.com/user-attachments/assets/44117f9f-b3ec-465d-a6c2-e8036accc1a3" />

### check the time zone it should be 32 or 35 after upgrade-
- it is 26 after upgrade it should be 32
<img width="602" height="144" alt="13 checking time zone" src="https://github.com/user-attachments/assets/482f9529-716e-456c-889a-74c8dc594174" />

- DEPLOY ( actual upgrade start from this stage)

<img width="1347" height="162" alt="13 deploy command" src="https://github.com/user-attachments/assets/84d6e410-8b25-4d9a-a9d9-6d8f3b0493c9" />

- moniter the upgrade and  you can check logs also ( it has following stage 1- prechecks , 2- GRP , 3- prefixups ,4- Drain , 5- dbupgrade)


<img width="764" height="483" alt="14 1" src="https://github.com/user-attachments/assets/a930cde9-32fb-40b3-9091-6dc32d689658" />

<img width="814" height="246" alt="14 2 upgage %" src="https://github.com/user-attachments/assets/ea736551-bd74-4c5d-90fc-6279b02ec5ab" />

<img width="883" height="173" alt="14 3 upgrd 21%" src="https://github.com/user-attachments/assets/477157ad-6091-4fe1-9c29-2fd88fc8a035" />

 - db upgraded successfully
 
<img width="725" height="52" alt="15 1 upgrade complete" src="https://github.com/user-attachments/assets/4f5dbba1-cdac-4442-8bb3-ac262b68a9f3" />

 - checking from logs also db upgrade successfully

<img width="916" height="319" alt="15 upgrade succsessfull" src="https://github.com/user-attachments/assets/3343fc0b-7407-4d4e-81f6-50324b0c8052" />

## post upgrade steps

### verify the database ( cat /etc/oratab) 
<img width="525" height="89" alt="16 verify database" src="https://github.com/user-attachments/assets/efb4ee19-1484-429c-90b3-6d5a61f2eb84" />

- verify from spfile location wheather it has been changed to u01 from u02

<img width="726" height="126" alt="16 1 verify sp file" src="https://github.com/user-attachments/assets/1b735fe5-df8b-4874-8ccc-18b434edda4e" />
 
### validate invalid objects  run utlrp.sql

<img width="822" height="223" alt="17 post utlrp" src="https://github.com/user-attachments/assets/33db8097-fafa-4022-acbc-a996d5607b67" />

### gather statistics 

<img width="472" height="100" alt="17 2 gatther stats" src="https://github.com/user-attachments/assets/73994483-5620-4114-a8fc-197645711ca2" />

### verify timezone 

- its 32 fine , if it would have 26 then we have to manually update )

<img width="486" height="150" alt="17 4 timezone verify" src="https://github.com/user-attachments/assets/56a6102f-6ef2-4696-a32b-ffec669c1835" />

### check database version

<img width="940" height="218" alt="17 5 database version" src="https://github.com/user-attachments/assets/fb1ecad6-a8ae-4d06-9828-e62e339f23f6" />

### check compatibility

- its 12.0.0  update it to 19.0.0

<img width="917" height="346" alt="17 6 compatible" src="https://github.com/user-attachments/assets/c72821c3-8d0a-4013-8dea-6b99b2ce8d9d" />

### check the GRP and drop it -

<img width="945" height="240" alt="17 7 drop restore point" src="https://github.com/user-attachments/assets/4de92f08-ed1c-47b6-a8af-f9f136498ab1" />

### verify the database and check the banner weather it shows 19.0.0 or not 

<img width="809" height="233" alt="17 8 verify db name open mode" src="https://github.com/user-attachments/assets/3ecc1799-f86c-4435-b7c0-cca8738dadfd" />
### validate the user which you have created in 12c  weather it is there in 19c after upgrade
<img width="800" height="88" alt="17 9 user test" src="https://github.com/user-attachments/assets/b0a494c8-6380-4a90-aded-4ca87f3f52cf" />

## Database is successfully upgraded ( from 12c to 19c ) for ZOHO 


