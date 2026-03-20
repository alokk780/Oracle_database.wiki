# prerequisite

### make sure internet connectivity
![preins1](https://github.com/user-attachments/assets/c2a9e6e5-445d-428d-b57b-8c89bbbd259c)
<img width="721" height="231" alt="asm pre2" src="https://github.com/user-attachments/assets/84873c1b-37e3-48ae-90f4-fbd19f154975" />
<img width="695" height="121" alt="asmpre3" src="https://github.com/user-attachments/assets/10e450b2-b677-43b3-a5bb-8e69d14e4b74" />
## add os group
<img width="409" height="74" alt="osgroupadd" src="https://github.com/user-attachments/assets/fdff0572-3f56-4d44-9671-bb63fbf7bf66" />

## add asmdba as secondary group to oracle user
<img width="606" height="39" alt="secondry group to oracle user" src="https://github.com/user-attachments/assets/aebcd5bd-61b8-42e6-a5ec-aacff9d9fda8" />

## create grid users

<img width="819" height="37" alt="add grid user" src="https://github.com/user-attachments/assets/fde5e27a-d6ad-48e0-b64a-e3f672c6c65a" />

## Change password for oracle and grid user.

<img width="664" height="240" alt="change password oracle and grid" src="https://github.com/user-attachments/assets/e123254a-ff31-4de6-b206-a5eacda21409" />

## Create the Directories for Oracle Database installation

<img width="652" height="79" alt="directories for oracle database inatall" src="https://github.com/user-attachments/assets/d0fbfde7-8248-44a0-b83b-a9997859d61e" />

## Create the Directories for Oracle Grid installation
<img width="660" height="85" alt="directory grid" src="https://github.com/user-attachments/assets/fd8fb1ff-f343-4096-90e6-c432b7ecdac3" />

# Configure Oracle ASM

<img width="677" height="271" alt="asm config" src="https://github.com/user-attachments/assets/22e77468-025f-4d81-b83e-c1bdf1ca5dc4" />

## Load / initiate Oracle ASM

<img width="564" height="117" alt="initatte oracelasm" src="https://github.com/user-attachments/assets/718a091d-2353-4770-8c5d-4ff44e4fc407" />

## shudown os (init 0)

### Add 30 GB HDD to virtual machine which we will use to create 2 partitions of 15GB ,15GB  each for our ASM disks.
 
### Open Virtual machine >>> Settings >>> Storage >>>Controller: SATA >>>Create new disk

<img width="817" height="433" alt="add1" src="https://github.com/user-attachments/assets/bdb8f802-4a0d-4a13-bfe4-ec1b7a495a9f" />

<img width="614" height="217" alt="add2" src="https://github.com/user-attachments/assets/be453ec2-6e1d-41b1-84cd-317dc08a8e82" />

<img width="801" height="382" alt="add3" src="https://github.com/user-attachments/assets/f83862c3-9298-449c-9480-da852a15c4c5" />

## Start virtual machine and login as root user to format the newly added disk

<img width="657" height="327" alt="fdisk -l" src="https://github.com/user-attachments/assets/0414a4c5-0b72-4078-9443-efb2d2f58011" />

<img width="744" height="365" alt="part1" src="https://github.com/user-attachments/assets/d9be067e-4880-48a0-9805-156142a30902" />
<img width="857" height="358" alt="part2" src="https://github.com/user-attachments/assets/f200e7f9-550d-4e0c-8ff1-a7b74e5ce92b" />

## Create separate ASM Disk for each partition

<img width="665" height="152" alt="asmdiskpartition" src="https://github.com/user-attachments/assets/c05cf332-1080-46d3-88e7-34b29bdc3b6d" />

## To check asm disks

<img width="652" height="164" alt="checkasmdisk" src="https://github.com/user-attachments/assets/ed3aa16f-4d1c-4bb4-a1b2-ab8ad9bb38b1" />

## Unzip grid sofware 
<img width="668" height="80" alt="UNZIP GRID" src="https://github.com/user-attachments/assets/61d4bccf-ffe9-4f42-8ef8-398973438019" />

### chown -R grid:oinstall /u01/app/grid
### login to grid user

## Run gridSetup.sh

<img width="528" height="42" alt="gridsh" src="https://github.com/user-attachments/assets/d2d94d17-204b-4f5f-82b7-b8d61fe47ef3" />

## install
<img width="903" height="605" alt="install 1" src="https://github.com/user-attachments/assets/db561f24-52d7-434d-9b54-a745b6f491d2" />

<img width="849" height="602" alt="install2" src="https://github.com/user-attachments/assets/8f683a28-b01c-49bb-8d23-7abf894eba62" />

<img width="837" height="599" alt="install3" src="https://github.com/user-attachments/assets/c13faecb-bc11-48d9-8610-b9acd58d1aca" />

<img width="852" height="602" alt="install4" src="https://github.com/user-attachments/assets/6faad76b-2e43-4963-bb72-f0e1d877e294" />
<img width="841" height="571" alt="install5" src="https://github.com/user-attachments/assets/01b7b4fc-0dff-4662-b981-3791dec21970" />
<img width="826" height="603" alt="install6" src="https://github.com/user-attachments/assets/53c433bf-904a-40a8-9569-9a945320ac7a" />
<img width="822" height="636" alt="install7" src="https://github.com/user-attachments/assets/8b5b403f-7ef4-4a32-9136-ce32ca5e05a8" />
<img width="848" height="606" alt="install8" src="https://github.com/user-attachments/assets/d2560542-dc7b-41b9-bc14-b05cc8f6bb0a" />

<img width="819" height="600" alt="install9" src="https://github.com/user-attachments/assets/76946b7b-02fd-4538-9af0-642741c74dde" />
<img width="806" height="600" alt="install10" src="https://github.com/user-attachments/assets/1ac6a5fd-46d9-45db-85ee-958b8de1f4ec" />

### configure disk group using asmca utility.

<img width="713" height="98" alt="1" src="https://github.com/user-attachments/assets/54cf6f20-eff6-45e0-a8d9-f63ebab221da" />









