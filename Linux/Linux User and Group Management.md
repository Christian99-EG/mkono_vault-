
1. **Understanding `/etc/passwd` and `/etc/shadow`**
    
    - Structure of `/etc/passwd` (username, UID, GID, home directory, shell).
    - Purpose of `/etc/shadow` (encrypted passwords, password policies
    - Difference between system accounts and human accounts.
    
2. **User Identification**
    
    - UID ranges:
        - `0` → superuser (root).
        - `1–999` → system/service accounts.
        - `1000+` → regular users.
    - Relationship between UID, GID, and user privileges.
3. **Groups and `/etc/group`**
    - Structure of the group file.
    - Primary group vs supplementary groups.
    - Group-based permission control.
        
4. **Login Shells and Security**
    - Interactive shells (`/bin/bash`, `/bin/sh`).
    - Restricted shells (`/usr/sbin/nologin`, `/bin/false`).
    - Why system daemons use non-login shells for security.
    
5. **User Management Commands**    
    - `useradd`, `usermod`, `userdel`.
    - `passwd` for password management.
    - `groups`, `id`, and `whoami` for checking identity.

6. **Permissions and Processes**    
    - How users relate to file ownership (UID/GID in `ls -l`).
    - How daemons run under dedicated service accounts (e.g., `mysql`, `postgres`).