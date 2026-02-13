### run dbca
### then follow the steps-
## select create database and click on next.
<img width="841" height="606" alt="datacre1" src="https://github.com/user-attachments/assets/4f07a63d-d779-4f81-9f94-cf851a9318a0" />

## click on advance configuration and click next.
<img width="830" height="604" alt="datacre2" src="https://github.com/user-attachments/assets/4ddc436c-bab3-47e3-8ec0-e382cf5a1424" />

## click on general purpose or transection processing , click next
<img width="811" height="599" alt="datacre3" src="https://github.com/user-attachments/assets/074a9c5b-87e4-4391-89d8-8b64f90d65a0" />

## give global database name , SID  ,click on container database and pdb name , give no of pdb's (give 1 suggested) and click next.
<img width="796" height="593" alt="datacre4" src="https://github.com/user-attachments/assets/58f03746-7394-48b9-941f-8fc6ab8db59e" />

## click as shown in image , give data file location in my case it is +DATA , then click next.
<img width="801" height="595" alt="datacre5" src="https://github.com/user-attachments/assets/aef8d3b7-eb57-41f4-b38b-c20e82e7c4c5" />

## specify the fast recovery area an enable archiving , click next
<img width="795" height="593" alt="datacre6" src="https://github.com/user-attachments/assets/4c004347-dd2d-43f2-8998-7b2fb1731359" />

## keep default listener , click next.
<img width="803" height="595" alt="datacre7" src="https://github.com/user-attachments/assets/da8f8ec2-0591-47ce-9838-80d9c87cd7c4" />

## click next (no need to config oracle database vault as of now)
<img width="806" height="595" alt="datacre8" src="https://github.com/user-attachments/assets/95296bdc-4671-40c9-b3d5-4e34f4e7fd8d" />

## keep memory configuration automatic & you may or may not add sample schemas , click next
<img width="809" height="613" alt="datacre9" src="https://github.com/user-attachments/assets/a416ee1c-6e2f-44ae-81b4-68f2fc0fca6b" />

## as of now don't configure OEM , just click next
<img width="794" height="593" alt="datacre10" src="https://github.com/user-attachments/assets/3f16004b-3eff-4afc-bbdf-56f21dc14cc0" />

## give password as shown in figure. click next.
<img width="810" height="605" alt="datacre11" src="https://github.com/user-attachments/assets/7768a290-e860-4fa4-9c2f-e848ed73287a" />

## select create database  and click next
<img width="798" height="603" alt="datacre12" src="https://github.com/user-attachments/assets/cb1cc299-4e3a-4e2f-912e-b4900ae15f7a" />

## click on finish
<img width="811" height="602" alt="datacre13" src="https://github.com/user-attachments/assets/e00c1081-45fd-432a-9644-f5ba51598a95" />

## now you can see your installation progess.
<img width="808" height="593" alt="datacre14" src="https://github.com/user-attachments/assets/6377d176-51fe-43f7-a78f-680a417af436" />

## After Creation verify multitenent
login:
sqlplus / as sysdba

 ## to check pdbs

SQL> show pdbs;

<img width="725" height="125" alt="show pdbs" src="https://github.com/user-attachments/assets/d0b08633-b09d-487c-a7ca-6d0405a609a4" />

## to check container name
 
SQL> show con_name;

<img width="726" height="112" alt="show container" src="https://github.com/user-attachments/assets/e82fe627-687f-4a6e-b12b-b1724159206d" />









