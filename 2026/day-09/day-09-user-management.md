# Day 09 – Linux User & Group Management Challenge

## Objective

The goal of Day 09 was to practice Linux user and group management, assign users to groups, and configure shared directories using Linux permissions.

## Users Created

| Username | Home Directory |
|---|---|
| tokyo | `/home/tokyo` |
| berlin | `/home/berlin` |
| professor | `/home/professor` |
| nairobi | `/home/nairobi` |

## Groups Created

- `developers`
- `admins`
- `project-team`

## Group Assignments

| User | Groups |
|---|---|
| tokyo | developers, project-team |
| berlin | developers, admins |
| professor | admins |
| nairobi | project-team |

## Directories Created

### 1. `/opt/dev-project`

- **Group Owner:** developers
- **Permissions:** 2775 (rwxrwxr-x with setgid)
- **Purpose:** Shared development directory for tokyo and berlin.

### 2. `/opt/team-workspace`

- **Group Owner:** project-team
- **Permissions:** 2775 (rwxrwxr-x with setgid)
- **Purpose:** Shared workspace for nairobi and tokyo.

## Commands Used

### User Management
```bash
sudo useradd -m username
sudo passwd username
grep username /etc/passwd
ls -ld /home/username
```

### Group Management
```bash
sudo groupadd groupname
sudo usermod -aG groupname username
groups username
id username
grep groupname /etc/group
```

### Directory Management
```bash
sudo mkdir -p /opt/dev-project
sudo chgrp developers /opt/dev-project
sudo chmod 775 /opt/dev-project
sudo chmod 2775 /opt/dev-project
ls -ld /opt/dev-project
```

### File Creation Testing
```bash
sudo -u tokyo touch /opt/dev-project/tokyo-file.txt
sudo -u berlin touch /opt/dev-project/berlin-file.txt
sudo -u nairobi touch /opt/team-workspace/nairobi-file.txt
```

## What I Learned

- How to create Linux users and their home directories.
- How to create groups and assign users to supplementary groups.
- How Linux permissions control access to directories and files.
- How group ownership enables shared directory access.
- How the setgid bit helps maintain group ownership in shared directories.

## Conclusion

Day 09 helped me understand how Linux user management and group permissions work in practice.

I practiced creating users, managing group membership, configuring shared directories, and verifying permissions through hands-on testing.
