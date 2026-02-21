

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
-
- 






