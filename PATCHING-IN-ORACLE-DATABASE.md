

# Concept of patching.
### Patch
- it is the solution of the issue or bug.

### What is Patching?
- Patching is the process of applying fixes, security updates, or enhancements to Oracle software without doing a full reinstallation. Oracle releases patches to address bugs, security vulnerabilities, and performance issues.

### Types of Oracle Patches:

- One-off Patch – fixes a single specific bug

- Patch Set Update (PSU) – bundled quarterly security + bug fixes (older model)

- Release Update (RU) – Oracle 12.2+ replacement for PSU; cumulative quarterly patches

- Release Update Revision (RUR) – subset of RU, security fixes only

- Critical Patch Update (CPU) – security-only quarterly patches

- Bundle Patch (BP) – platform-specific bundles (e.g., Windows, Exadata)

### OPatch
- OPatch is Oracle's command-line utility used to apply, roll back, and manage patches on Oracle software (Database, GI, etc.). It's written in Java and lives under $ORACLE_HOME/OPatch/.


<img width="721" height="315" alt="diapatch" src="https://github.com/user-attachments/assets/f54bf6e5-95cf-40b2-9dec-58462dc26028" />

### Before applying any patch, always:

- Check OPatch version is compatible with the patch
- Run conflict checks
- Take a backup
- Check README.html inside the patch zip

###  lsinventory

- lists the Oracle inventory — i.e., what's installed in the Oracle Home and what patches have been applied.

### OPatch version check before OPatch update using lsinventory

<img width="1334" height="517" alt="OPatch lsinventory" src="https://github.com/user-attachments/assets/5ef312be-4753-42db-8c8d-5fc7a380a613" />

### OPatch version using ./opatch version

<img width="1009" height="150" alt="Opatch version" src="https://github.com/user-attachments/assets/5a8aa732-4b10-46f5-9ac1-9d1b926c7399" />


***
# Patching Process

## Pre Patch activity-

- Download Patch 19.30RU /check README.html  file & download OPatch utility , then place it in server.
- Check backup (success)
- purge recycle bin
- check for invilid objects
- upgrade opatch utility
- preconfict check
- check system space

### unzip patch at /u01 location.

<img width="1239" height="62" alt="unzip patch" src="https://github.com/user-attachments/assets/e86bd087-4e8d-4649-b5b9-b2761615658d" />

### take old OPatch backup as bkp_OPatch ( OPatch location is $ORACLE_HOME )

<img width="995" height="56" alt="mvOPatch" src="https://github.com/user-attachments/assets/b7d9aec2-3925-4366-b945-4c8615144d2f" />

### upgrade OPatch utility by unziping it at OPatch loaction (you will find compatible OPatch from READEME.html)
<img width="1189" height="91" alt="unzip OPatch" src="https://github.com/user-attachments/assets/05d63799-c16d-44cc-9959-afe0ad037e90" />

### verify updated version of OPatch
<img width="1150" height="167" alt="OPatch version after update" src="https://github.com/user-attachments/assets/2f5e5dd5-2476-424b-b53c-dc043c9a3800" />

### checking invalid objects (0 in my case)
<img width="702" height="156" alt="invalid object" src="https://github.com/user-attachments/assets/52ec6a55-c85a-49cd-b81d-ff46424f8def" />

### preconfilct check

<img width="1300" height="353" alt="prerequist check 1" src="https://github.com/user-attachments/assets/550109df-ff9b-47a7-a90a-3dcf78a72038" />
<img width="1207" height="374" alt="prerequist check 2" src="https://github.com/user-attachments/assets/f8ad49f7-445c-4954-9618-93365032dbbb" />

### system space check

<img width="1159" height="422" alt="system space check" src="https://github.com/user-attachments/assets/5ac08d14-7025-4b08-b760-5ff6cdad1807" />

### change ownership of patch and OPatch from root root to oracle:oinstall

<img width="871" height="130" alt="patch ownership change" src="https://github.com/user-attachments/assets/454d4536-3803-4a06-a1aa-8d2289c8eaa7" />
<img width="829" height="200" alt="change ownership OPactch" src="https://github.com/user-attachments/assets/f8f4403f-5d38-4506-9116-b479586ec6a4" />

### identifing the databases running -

<img width="700" height="81" alt="databse check" src="https://github.com/user-attachments/assets/baa07378-e5b4-4ddc-ae06-4e7de1d5d791" />

### stop running database and listner.

<img width="490" height="59" alt="database stop" src="https://github.com/user-attachments/assets/6967b9a6-9ec9-41e5-844c-5f36cf4d7f68" />

<img width="1230" height="344" alt="stop listener" src="https://github.com/user-attachments/assets/d2cbb10c-f306-484f-91bc-bf1f13c06107" />

### Applying the patch-

<img width="962" height="246" alt="applying patch" src="https://github.com/user-attachments/assets/968cad95-27f7-4964-9ff1-e57787511cbd" />

- patch success

<img width="1340" height="381" alt="patch success" src="https://github.com/user-attachments/assets/961b8ca5-9271-46f6-9d5b-47a828960304" />

### start database & listener

<img width="693" height="76" alt="start db" src="https://github.com/user-attachments/assets/413ee7a0-8c80-495a-935a-10fbe0f92379" />


### run database verbose

<img width="699" height="170" alt="verbose" src="https://github.com/user-attachments/assets/4f0517ab-cafa-4725-aca2-fa85895a13e4" />

### run utlrp
<img width="718" height="207" alt="utlrp" src="https://github.com/user-attachments/assets/223dac84-adf2-48c5-bf5b-f46b053d3b8d" />

### verify invalid objects-
<img width="702" height="156" alt="invalid object" src="https://github.com/user-attachments/assets/2853cfa7-b67b-4988-8e4b-6ce5d61fd971" />

### verify the patch -

<img width="739" height="122" alt="verify patch" src="https://github.com/user-attachments/assets/92410caf-4fa8-4995-b05f-9a6d525f76ad" />

<img width="712" height="235" alt="verify version" src="https://github.com/user-attachments/assets/a2560af8-03de-48ca-9c40-e6b2a93c7a6e" />



***


## HOT STEPS  FOR DATABASE PATCHING-

<img width="816" height="396" alt="hot steps" src="https://github.com/user-attachments/assets/b8c5ba4f-3f70-41b6-ab9e-8401f0db863f" />
