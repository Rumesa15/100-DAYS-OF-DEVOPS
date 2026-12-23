Day 01 – Linux User Management 🐧

Task:

To accommodate the backup agent tool’s specifications, the system admin team at Fusioncorp Industries requires the creation of a user with a non-interactive shell.

Requirement: Create a user named ammar on the stapp01 server with a non-interactive shell.

Implementation

Connected to the stapp01 server and created the user with a non-interactive shell.

1. Create User

sudo useradd -s /sbin/nologin ammar

2. Search User in /etc/passwd

grep ammar /etc/passwd

Output:

ammar:x:1001:1001::/home/ammar:/sbin/nologin

The grep command searches for a specific user entry in /etc/passwd, which stores Linux user account information. The output displays the username, UID, GID, home directory and login shell.

Key Learnings

* Linux user creation and management.
* Configuring non-interactive shells using /sbin/nologin.
* Viewing user account information in /etc/passwd.
* Searching for specific users using grep.
