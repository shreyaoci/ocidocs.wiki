# Oracle Cloud Infrastructure (OCI) - Block Volume Management

## 📌 Project Overview

This project demonstrates the creation and management of **Block Volumes** in Oracle Cloud Infrastructure (OCI). It covers navigating to the Block Storage service, creating a block volume, configuring performance and backup policies, and verifying successful creation.

---

## 🛠️ Services Used

- Oracle Cloud Infrastructure (OCI)
- Block Storage
- Block Volume
- Backup Policies

---

## Step 1: Open Storage Service

Navigate to:

```
Storage
```

Then select **Block Volumes**.

**Why?**

The Storage service in OCI provides persistent storage resources. Block Volumes are used to add extra storage to compute instances.

![Storage Service](PASTE_IMAGE_LINK_HERE)

---

## Step 2: View Block Volumes

The **Block Volumes** page displays all block volumes available in the selected compartment.

Click **Create Block Volume**.

**Why?**

This page helps manage existing block volumes and allows users to create new storage volumes.

![Block Volumes List](PASTE_IMAGE_LINK_HERE)

---

## Step 3: Configure Block Volume

Fill in the required details.

| Field | Value | Purpose |
|-------|-------|---------|
| Name | test_bv | Identifies the block volume |
| Compartment | compute_compartment | Organizes OCI resources |
| Availability Domain | AD-3 | Must match the compute instance's Availability Domain so the volume can be attached |
| Tags | Optional | Used for resource organization |

Click **Create Block Volume**.

**Why?**

A block volume must be created in the same Availability Domain as the compute instance to ensure successful attachment.

![Create Block Volume](PASTE_IMAGE_LINK_HERE)

---

## Step 4: Configure Volume Size and Performance

Keep the default settings:

- **Volume Size:** 50 GB
- **Performance:** Balanced

**Why?**

- **50 GB** provides additional storage capacity.
- **Balanced Performance** offers a good balance between cost and performance for general workloads.

![Volume Size and Performance](PASTE_IMAGE_LINK_HERE)

---

## Step 5: Configure Backup Policy

Select the **Gold Backup Policy**.

**Why?**

The Gold policy automatically creates:

- Daily incremental backups
- Weekly backups
- Monthly backups

This helps protect data and improves disaster recovery.

![Backup Policy](PASTE_IMAGE_LINK_HERE)

---

## Step 6: Verify Block Volume Creation

After the volume is created, verify the following:

- Status: **Available**
- Availability Domain: **AD-3**
- Auto-tuned Performance: Enabled/Default

**Why?**

The **Available** status confirms that the block volume has been created successfully and is ready to be attached to a compute instance.

![Block Volume Created](PASTE_IMAGE_LINK_HERE)

---

# Learning Outcomes

- Understood OCI Block Storage.
- Created a new Block Volume.
- Learned why the Availability Domain must match the compute instance.
- Configured storage performance.
- Applied the Gold Backup Policy.
- Verified successful block volume creation.

---

