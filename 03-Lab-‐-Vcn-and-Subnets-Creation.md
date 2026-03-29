# VCN & Subnet Creation in Oracle Cloud Infrastructure (OCI)


## Step 1: Login to OCI


- Open the Oracle Cloud Console  


- Sign in with your credentials  



## Step 2: Navigate to Networking


- Click Navigation Menu (☰) 

 
- Go to: Networking → Virtual Cloud Networks (VCN)  


![VCN Page](https://github.com/user-attachments/assets/9fde9b69-cdaa-4548-aa03-240e31c32736)

---

## Step 3: Create VCN


- Click **Create VCN**  


![Create VCN](https://github.com/user-attachments/assets/ed4304f4-2759-4315-894b-f1d58efbb2fd)

---

## Step 4: Enter VCN Details


![VCN Details](https://github.com/user-attachments/assets/220e395c-d91f-4dab-97cd-6850becf37c3)


- **Name**: Enter a name for the VCN  


- **Compartment**: Select networking compartment 

 
- **IPv4 CIDR Block**: Enter a valid CIDR range (e.g., 10.0.0.0/16)  


## Step 5: Create


- Click **Create VCN**  

---

# Subnet Creation

## Step 6: Open Your VCN


- Select the created VCN  


![Open VCN](https://github.com/user-attachments/assets/4ceccf9e-aec6-48aa-a9fd-19b79dc605ed)

---

## Step 7: Create Public Subnet


- Click **Create Subnet**  



### Enter Details


![Public Subnet](https://github.com/user-attachments/assets/d605e1ec-e578-4999-888f-1aa8d6952f85)



- **Subnet Name**: Enter a name for the public subnet  


- **Compartment**: Select networking compartment  


- **Subnet Type**: Public  


- **IPv4 CIDR Block**: Enter a valid subnet range (e.g., 10.0.0.0/24)  



### Configure Public Access


- Route Table: Use Internet Gateway  


- Public IP Assignment: Enabled  



- Click **Create Subnet**  


---

## Step 8: Create Private Subnet


- Click **Create Subnet** again  



### Enter Details



![Private Subnet](https://github.com/user-attachments/assets/7506596e-7414-4f44-8830-d2ef32f4745a)



- **Subnet Name**: Enter a name for the private subnet  


- **Compartment**: Select networking compartment  


- **Subnet Type**: Private  


- **IPv4 CIDR Block**: Enter a valid subnet range (e.g., 10.0.1.0/24)  


### Configure Private Access


- Route Table: Do not use Internet Gateway  


- Public IP Assignment: Disabled  



- Click **Create Subnet**  

---

## Final Architecture



![Final Architecture](https://github.com/user-attachments/assets/2c56c1b3-2b61-42eb-99c1-ef0e62bc214d)



- VCN → Contains multiple subnets  


- Public Subnet → Used for internet-facing resources  


- Private Subnet → Used for secure internal resources  