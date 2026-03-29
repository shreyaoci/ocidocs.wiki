# VCN & Subnet Creation in Oracle Cloud Infrastructure

## Login to OCI

* Open the Oracle Cloud Console  


* Sign in with your credentials



### Go to Networking

* Click on Navigation Menu (☰)
* Go to: Networking → Virtual Cloud Networks (VCN)

<img width="959" height="439" alt="image" src="https://github.com/user-attachments/assets/9fde9b69-cdaa-4548-aa03-240e31c32736" />





#### Create VCN



* Click Create VCN

<img width="956" height="422" alt="image" src="https://github.com/user-attachments/assets/ed4304f4-2759-4315-894b-f1d58efbb2fd" />




##### Enter VCN Details

<img width="952" height="403" alt="image" src="https://github.com/user-attachments/assets/220e395c-d91f-4dab-97cd-6850becf37c3" />




* Name: Enter a name for the VCN


* Compartment: Select networking_compartment 


* IPv4 CIDR Block: Enter a valid CIDR range (e.g., 10.0.0.0/16)


 Create


* Click Create VCN


# Create Subnet


<img width="942" height="427" alt="image" src="https://github.com/user-attachments/assets/4ceccf9e-aec6-48aa-a9fd-19b79dc605ed" />


 Open Your VCN


# Create Public Subnet


 Create Subnet


## Click Create Subnet


 Enter Details

<img width="959" height="394" alt="image" src="https://github.com/user-attachments/assets/d605e1ec-e578-4999-888f-1aa8d6952f85" />


Subnet Name: Enter a name for the public subnet

Compartment: networking_compartment 


Subnet Type: Public Subnet 


IPv4 CIDR Block: Enter a valid subnet range (e.g., 10.0.0.0/24)


 Configure Public Access 


Click Create Subnet



# Create Private Subnet


Create another Subnet


Click Create Subnet again


 Enter Details

<img width="926" height="413" alt="image" src="https://github.com/user-attachments/assets/7506596e-7414-4f44-8830-d2ef32f4745a" />





Subnet Name: Enter a name for the private subnet

Compartment: networking_compartment


Subnet Type: Private Subnet 


IPv4 CIDR Block: Enter a valid subnet range (e.g., 10.0.1.0/24)

 Configure Private Access


 Create


 Click Create Subnet


# Final Architecture



VCN: vcn


Subnets:

<img width="939" height="449" alt="image" src="https://github.com/user-attachments/assets/2c56c1b3-2b61-42eb-99c1-ef0e62bc214d" />





public_subnet  → Internet access


private-Subnet  → Secures internal use


