# Oracle Cloud Infrastructure (OCI) - Boot Volume & Block Volume Management

## Project Overview

This project demonstrates how to manage storage resources in Oracle Cloud Infrastructure (OCI). It includes verifying the compute instance, checking the boot volume, and creating a new block volume with a backup policy.

---

# Step 1: Verify Compute Instance

Navigate to:

```
Compute → Instances
```

Verify that the instance is in the **Running** state.

**Why?**

A running compute instance confirms that the virtual machine is active and ready to use.

### Screenshot

![Running Instance](screenshots/01-instance-running.png)

---

# Step 2: View Instance Details

Open the compute instance.

Verify:

- Operating System
- Shape
- Availability Domain
- Region

**Why?**

These details confirm that the instance has been created successfully and show the configuration of the virtual machine.

### Screenshot

![Instance Details](screenshots/02-instance-details.png)

---

# Step 3: Verify Boot Volume

Navigate to:

```
Compute → Instances → Storage
```

Verify the attached boot volume.

**Why?**

The boot volume stores the operating system and is required to boot the compute instance.

### Screenshot

![Boot Volume](screenshots/03-boot-volume.png)

---

# Step 4: Open Block Volume Service

Navigate to:

```
Storage → Block Volumes
```

Click **Create Block Volume**.

**Why?**

A block volume provides additional storage that can be attached to a compute instance.

### Screenshot

![Block Volume Service](screenshots/04-storage-page.png)

---

# Step 5: Configure Block Volume

Enter:

| Field | Value | Purpose |
|-------|-------|---------|
| Name | test_bv | Unique volume name |
| Compartment | compute_compartment | Organizes OCI resources |
| Availability Domain | AD-3 | Must match the compute instance's Availability Domain |
| Size | 50 GB | Additional storage capacity |
| Performance | Balanced | Suitable for general workloads |

### Screenshot

![Create Block Volume](screenshots/05-create-volume.png)

---

# Step 6: Select Backup Policy

Choose:

**Gold Backup Policy**

**Why?**

The Gold policy automatically creates daily, weekly, and monthly backups, helping protect data from accidental loss.

### Screenshot

![Backup Policy](screenshots/06-backup-policy.png)

---

# Step 7: Block Volume Created Successfully

After clicking **Create Block Volume**, verify that the new volume status is **Available**.

**Why?**

An "Available" status means the block volume has been created successfully and is ready to be attached to a compute instance.

### Screenshot

![Block Volume Created](screenshots/07-volume-created.png)

---

# Useful Linux Commands

```bash
lsblk
df -h
sudo fdisk -l
mount
sudo blkid
cat /etc/os-release
uname -r
hostname
whoami
```

---

# Learning Outcomes

- Created an OCI Compute Instance.
- Verified the Boot Volume.
- Created a new Block Volume.
- Learned the importance of using the same Availability Domain.
- Configured the Gold Backup Policy.
- Practiced basic Linux storage commands.

---

# Repository Structure

```
OCI-Boot-Volume-Management/
│
├── README.md
│
└── screenshots/
    ├── 01-instance-running.png
    ├── 02-instance-details.png
    ├── 03-boot-volume.png
    ├── 04-storage-page.png
    ├── 05-create-volume.png
    ├── 06-backup-policy.png
    └── 07-volume-created.png
```

---

