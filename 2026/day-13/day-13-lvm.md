# Day 13 – Linux Volume Management (LVM)

## Objective

Learn Linux Logical Volume Management (LVM) using an additional AWS EBS volume.

Practiced creating a Physical Volume, Volume Group, and Logical Volume, formatting and mounting storage, and extending logical volume capacity.

## Environment

- Cloud Provider: AWS
- Service: EC2
- Operating System: Ubuntu
- Additional EBS Volume: 2 GB
- Device: `/dev/nvme1n1`

## 1. Check Current Storage

```bash
lsblk
sudo pvs
sudo vgs
sudo lvs
df -h
```

Identified the additional 2 GB EBS volume for LVM practice.

## 2. Create Physical Volume

```bash
sudo pvcreate /dev/nvme1n1
sudo pvs
```

Successfully initialized `/dev/nvme1n1` as an LVM Physical Volume.

## 3. Create Volume Group

```bash
sudo vgcreate devops-vg /dev/nvme1n1
sudo vgs
```

Created a Volume Group named `devops-vg`.

## 4. Create Logical Volume

```bash
sudo lvcreate -L 500M -n app-data devops-vg
sudo lvs
```

Created a 500 MB Logical Volume named `app-data`.

## 5. Format and Mount

```bash
sudo mkfs.ext4 /dev/devops-vg/app-data
sudo mkdir -p /mnt/app-data
sudo mount /dev/devops-vg/app-data /mnt/app-data

df -h /mnt/app-data
```

Formatted the logical volume using ext4 and mounted it at `/mnt/app-data`.

Tested file creation:

```bash
sudo touch /mnt/app-data/test-file.txt
ls -l /mnt/app-data/
```

## 6. Extend Logical Volume

```bash
sudo lvextend -L +200M /dev/devops-vg/app-data
sudo resize2fs /dev/devops-vg/app-data

sudo lvs
df -h /mnt/app-data
```

Extended the logical volume from 500 MB to approximately 700 MB and resized the ext4 filesystem.

## 7. Final Verification

```bash
sudo pvs
sudo vgs
sudo lvs
lsblk
df -h
```

## What I Learned

1. LVM provides flexible storage management using Physical Volumes, Volume Groups, and Logical Volumes.
2. A Volume Group combines storage from Physical Volumes and provides space for Logical Volumes.
3. Logical Volumes can be extended, and the filesystem must also be resized to use the additional capacity.

## Conclusion

Completed hands-on practice of Linux LVM using an additional AWS EBS volume.

Learned how to initialize storage, create and manage logical volumes, mount filesystems, and extend storage capacity.

LVM is useful in DevOps environments for flexible storage management and server administration.
