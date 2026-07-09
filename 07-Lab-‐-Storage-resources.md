# Oracle Cloud Infrastructure (OCI) - Block Volume Creation and Management

## Step 1: Open Storage Service

Navigate to:

```
Storage
```

Then select **Block Volumes** under **Block Storage**.

**Why?**

The Storage service in OCI provides persistent storage resources. Block Volumes are used to add additional storage to compute instances independently of the operating system.

<img width="635" height="331" alt="Storage Service" src="https://github.com/user-attachments/assets/a87998ad-374c-4290-9b38-58875c406200" />

---

## Step 2: View Existing Block Volumes

The **Block Volumes** page displays all block volumes available in the selected compartment.

Ensure the correct compartment is selected and click **Create Block Volume**.

**Why?**

This page allows you to manage existing block volumes and create new storage volumes whenever additional storage is required.

<img width="635" height="296" alt="Block Volumes List" src="https://github.com/user-attachments/assets/b1b8d672-b0ee-47b9-9f02-7b68454fe3c2" />

---

## Step 3: Configure the Block Volume

Enter the required details before creating the volume.

| Field | Value | Purpose |
|-------|-------|---------|
| Name | test_bv | Provides a unique name for the block volume |
| Compartment | compute_compartment | Organizes OCI resources logically |
| Availability Domain | AD-3 | Must match the compute instance's Availability Domain so the volume can be attached |
| Tags | Optional | Used to organize and categorize resources |

Click **Create Block Volume**.

**Why?**

A Block Volume must be created in the same **Availability Domain (AD)** as the compute instance. Since the compute instance is located in **AD-3**, selecting **AD-3** ensures the block volume can be attached successfully.

<img width="634" height="287" alt="Create Block Volume" src="https://github.com/user-attachments/assets/1fd31f9c-81e7-44af-941b-0042c50067a1" />

---

## Step 4: Configure Volume Size and Performance

Keep the default settings.

- **Volume Size:** 50 GB
- **Performance:** Balanced
- **IOPS:** 3000
- **Throughput:** 24 MB/s

**Why?**

- **50 GB** provides sufficient additional storage.
- **Balanced Performance** offers an optimal balance between performance and cost.
- Default **IOPS** and **Throughput** are suitable for most general-purpose workloads.

<img width="640" height="278" alt="Volume Size and Performance" src="https://github.com/user-attachments/assets/6bed5772-576a-48a8-9b3f-970e4662f49b" />

---

## Step 5: Configure Backup Policy

Select the **Gold Backup Policy**.

**Why?**

The **Gold Backup Policy** automatically schedules:

- Daily Incremental Backups
- Weekly Incremental Backups
- Monthly Full Backups

This helps protect data from accidental deletion, hardware failures, and other unexpected events while improving disaster recovery.

<img width="637" height="280" alt="Gold Backup Policy" src="https://github.com/user-attachments/assets/ca320ebd-903b-433a-8ea2-25737e3e6e04" />

---

## Step 6: Verify Block Volume Creation

After the volume is created, verify the following:

- **Status:** Available
- **Availability Domain:** AD-3
- **Performance Profile:** Balanced
- **Volume Type:** Block Volume

**Why?**

The **Available** status confirms that the Block Volume has been created successfully and is ready to be attached to a compute instance whenever additional storage is needed.

<img width="640" height="304" alt="Block Volume Created Successfully" src="https://github.com/user-attachments/assets/02ed9416-807e-4bc0-9d70-fa3d8eef0a28" />

---
