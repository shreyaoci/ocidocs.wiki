# VCN & Subnet Creation in Oracle Cloud Infrastructure (OCI)

## Step 1: Login to OCI
- Open the Oracle Cloud Console  
- Sign in with your credentials  



## Step 2: Navigate to Networking
- Click Navigation Menu (☰)  
- Go to: Networking → Virtual Cloud Networks (VCN)  

![VCN Page](https://github.com/user-attachments/assets/9fde9b69-cdaa-4548-aa03-240e31c32736)



## Step 3: Select VCN Wizard

![VCN Wizard](https://github.com/user-attachments/assets/e74c2cdc-b22c-47f2-ac01-fc4d071839b5)

- Click **Start VCN Wizard**  

![Start VCN Wizard](https://github.com/user-attachments/assets/f6337fc9-90fc-4f45-937a-24d01d6f0d94)



## Step 4: Choose VCN Wizard Option

![VCN Wizard Option](https://github.com/user-attachments/assets/8427f1c0-0981-43ed-9518-5ce3c86e4890)

- Select **VCN with Internet Connectivity**  
- Click **Start Workflow**  



## Step 5: Enter VCN Details

![VCN Details](https://github.com/user-attachments/assets/5178d1c7-96ed-43df-93dd-90992854b23f)

- **VCN Name**: Enter a name for the VCN  
- **Compartment**: Select networking compartment  
- **VCN CIDR Block**: Enter a valid CIDR (e.g., 10.0.0.0/16)  



## Step 6: Subnet Configuration (Auto-generated)

- The VCN Wizard automatically creates the following resources:
  - Public subnet (with internet access)  
  - Private subnet (secure, no direct internet access)  

- Subnet names and CIDR ranges are assigned by the system  



## Step 7: Review Configuration
- Review all resources created:
  - VCN  
  - Subnets  
  - Internet Gateway  
  - Route Tables  



## Step 8: Create VCN

![Create VCN](https://github.com/user-attachments/assets/e18f00d5-f3ce-4fb3-996c-dadc72b8013e)

- Click **Create**  


## Result
- VCN created successfully  
- Public and private subnets created automatically  
- Internet Gateway and Route Tables configured  


## Final Architecture
- VCN with public and private subnets is created automatically  