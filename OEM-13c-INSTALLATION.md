# installation of OEM 13c on lab environment.
# Preparation steps
## linux 7.9 and 19c standalone database is configured
##  before installing make sure tmp has more than 15G space and /u01 has more than 100G space avilable.

## make oms home and agent home directories.
mkdir -p /u01/app/oracle/middleware

mkdir -p /u01/app/oracle/agent

## download oem 13c all 5 files from my oracle , place them alt /u01 location
### then give permission and change ownership
chmod -R 755 /u01

chown -R oracle:install /u01

# installation steps
execute bin file from /u01 

<img width="729" height="187" alt="install 1 oem" src="https://github.com/user-attachments/assets/93e8c227-69c6-4c18-81b4-649debb51f7e" />

## fallow the steps 
### NOTE - depend on system resources ram etc it will take time (in my case 6 gb ram 2 cpu of i3 4 gen took 12 hours approx consuming 35G )

<img width="748" height="203" alt="install 2 oem" src="https://github.com/user-attachments/assets/52ee0278-51cf-47f4-b825-5f0f2d57cf70" />


<img width="771" height="347" alt="install 3 oem" src="https://github.com/user-attachments/assets/504901cf-e36c-4f3a-be51-b8bccdf0e4a5" />


<img width="858" height="598" alt="install 4 oem" src="https://github.com/user-attachments/assets/d58f1d78-701e-488f-a6e6-66bfe72768e1" />

<img width="806" height="598" alt="install 5 oem" src="https://github.com/user-attachments/assets/dfd08e93-8725-424c-8962-bfd7697791c5" />


<img width="830" height="608" alt="install 6 oem" src="https://github.com/user-attachments/assets/e540515d-5814-4520-84cf-fa4efeca4b9f" />


<img width="826" height="600" alt="install 7 oem" src="https://github.com/user-attachments/assets/c75433ff-53cf-4ed7-a587-8b7b4a9d3c29" />


<img width="827" height="612" alt="install 8 oem" src="https://github.com/user-attachments/assets/fa235996-fc52-4505-ab1d-6555bbaf44f4" />


<img width="810" height="600" alt="install 9 oem" src="https://github.com/user-attachments/assets/b56e8909-6975-4bfd-9b43-c95862cec161" />

<img width="741" height="95" alt="install 10 oem" src="https://github.com/user-attachments/assets/54ea7ed8-fd6f-4755-810a-9b0a66afa684" />

<img width="827" height="581" alt="install 11 oem" src="https://github.com/user-attachments/assets/603bdb3b-81f1-4c0c-85f0-5781f2c6007c" />

<img width="847" height="584" alt="install 12 oem" src="https://github.com/user-attachments/assets/c11db929-2af9-4a21-9373-72686900f066" />

<img width="827" height="601" alt="install 13 oem" src="https://github.com/user-attachments/assets/fbf2ad94-c1e6-4909-8829-1b81386b79ea" />

<img width="813" height="621" alt="install 14 oem" src="https://github.com/user-attachments/assets/2380cd5f-9c7a-4c93-8ca8-5c207af34f63" />
<img width="838" height="693" alt="install 15 oem" src="https://github.com/user-attachments/assets/1cc37e18-8184-4699-be29-8f018523d176" />
<img width="814" height="598" alt="install 16 oem" src="https://github.com/user-attachments/assets/a5f7a491-b9e8-41b5-a765-674b059822b1" />
<img width="753" height="194" alt="install 17 oem" src="https://github.com/user-attachments/assets/7424439c-00bd-4416-8648-7588477cc896" />
<img width="821" height="614" alt="install 18 oem" src="https://github.com/user-attachments/assets/2327d288-9fb2-419e-b6b9-9b13aaecd653" />
<img width="837" height="599" alt="install 19 oem" src="https://github.com/user-attachments/assets/95c12fee-ac02-4ef1-b867-17c56fbcf011" />
<img width="824" height="601" alt="install 20 oem" src="https://github.com/user-attachments/assets/439f9435-87d8-4b48-87c5-7fae6351c32a" />
<img width="828" height="639" alt="install 21 oem" src="https://github.com/user-attachments/assets/b43ec8f7-2b69-4f68-b68c-2d28b81f71b6" />
<img width="812" height="604" alt="install 22 oem" src="https://github.com/user-attachments/assets/84ea012a-f237-46c7-8365-4d2814ba3ed8" />
<img width="857" height="567" alt="install 23 oem" src="https://github.com/user-attachments/assets/5b845fa3-18dd-4bd0-add9-f9061ac54d4c" />
<img width="823" height="576" alt="install 24 oem" src="https://github.com/user-attachments/assets/343100fa-874f-4e8a-9c65-8ee9dec899f5" />
<img width="1081" height="591" alt="install 25 oem" src="https://github.com/user-attachments/assets/3fd7ee3d-3b2f-4e4e-aa81-73b992aab6e7" />
<img width="830" height="620" alt="install 26 oem" src="https://github.com/user-attachments/assets/211659a9-af70-4a24-950f-814281cae029" />
<img width="1366" height="760" alt="install 27 oem" src="https://github.com/user-attachments/assets/454e7c70-88f8-4ec5-a4e1-9e0df55d15cb" />
<img width="1366" height="767" alt="install 28 oem" src="https://github.com/user-attachments/assets/dedfad9a-469c-4873-8c77-f8b6c8015522" />
