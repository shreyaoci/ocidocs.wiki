# Compartment Creation in Oracle Cloud Infrastructure (OCI)


## Step 1: Login to OCI Console


- Go to Oracle Cloud Console  


- Sign in with your credentials  


## Step 2: Open Compartments


- Click Navigation Menu (☰) 

 
- Go to: Identity & Security → Compartments  



![Open Compartments](https://github.com/user-attachments/assets/7c163eea-ed6f-4532-a542-d5ba616036b3)



## Step 3: Create Compartment


- Click **Create Compartment**  


## Step 4: Enter Compartment Details


![Compartment Details](https://github.com/user-attachments/assets/09c2c330-41d6-4bf4-aa4f-56ac575769d6)



- **Name**: Enter a unique name  


- **Description**: Optional  


- **Parent Compartment**: Select the parent compartment (usually root)  



## Step 5: Create


- Click **Create Compartment**  


## Result


- Compartment created successfully  

---

# Child Compartment Creation in Oracle Cloud Infrastructure (OCI)


## Step 1: Open Compartments


- Click Navigation Menu (☰) 

 
- Go to: Identity & Security → Compartments  


![Child Compartment List](https://github.com/user-attachments/assets/8280ea65-91dc-407e-a332-cf7459e002ee)



## Step 2: Create Child Compartment (Networking)


- Click **Create Compartment**  


![Networking Compartment](https://github.com/user-attachments/assets/25bdbca1-bf85-43ee-bf69-8f6199c73a05)


- **Name**: Enter a name for networking compartment  


- **Description**: Optional  


- **Parent Compartment**: Select existing compartment  



- Click **Create Compartment**  


## Step 3: Create Child Compartment (Compute)


- Click **Create Compartment** again  


![Compute Compartment](https://github.com/user-attachments/assets/ea26d699-5605-4bd3-919e-440304564ab4)



- **Name**: Enter a name for compute compartment  


- **Description**: Optional  


- **Parent Compartment**: Select the same parent compartment  



- Click **Create Compartment**  



## Final Result


![Final Compartments](https://github.com/user-attachments/assets/9a46620b-a016-4aae-b331-2cb5d96f6131)

- Two child compartments are created under the parent:
  - Networking compartment → used for networking resources (VCN, subnets)  
  - Compute compartment → used for compute resources (instances)  