# Oracle Cloud Infrastructure (OCI) - Boot Volume & Block Volume Management

## Project Overview

This project demonstrates how to manage storage resources in Oracle Cloud Infrastructure (OCI). It includes verifying the compute instance, checking the boot volume, and creating a new block volume with a backup policy.

---

## Step 1: Verify Compute Instance

Navigate to:

Compute → Instances

Verify that the instance is in the **Running** state.

**Why?**
A running compute instance confirms that the virtual machine is active and ready to use.

![image](https://github.com/user-attachments/assets/STEP1-LINK)

---

## Step 2: View Instance Details

Open the compute instance and verify the instance configuration.

**Why?**
This confirms the operating system, shape, and availability domain.

![image](https://github.com/user-attachments/assets/STEP2-LINK)

---

## Step 3: Verify Boot Volume

Navigate to:

Compute → Instances → Storage

Verify the attached Boot Volume.

**Why?**
The boot volume contains the operating system required to boot the instance.

![image](https://github.com/user-attachments/assets/STEP3-LINK)

---

## Step 4: Open Block Volume Service

Navigate to:

Storage → Block Volumes → Create Block Volume

**Why?**
Block Volumes provide additional persistent storage.

![image](https://github.com/user-attachments/assets/STEP4-LINK)

---

## Step 5: Configure Block Volume

Fill the required details:

- Name: test_bv
- Availability Domain: AD-3
- Size: 50 GB
- Performance: Balanced
- Backup Policy: Gold

**Why?**

- **AD-3:** The block volume must be in the same Availability Domain as the compute instance so it can be attached.
- **Balanced:** Provides a good balance between performance and cost.
- **Gold Backup Policy:** Automatically creates daily, weekly, and monthly backups.

![image](https://github.com/user-attachments/assets/STEP5-LINK)

---

## Step 6: Block Volume Created Successfully

Verify that the block volume status is **Available**.

**Why?**
This indicates that the volume is ready to be attached to a compute instance.

![image](https://github.com/user-attachments/assets/STEP6-LINK)