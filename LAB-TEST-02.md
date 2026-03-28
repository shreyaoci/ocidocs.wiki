# VIRTUAL CLOUD NETWORK

In Oracle Cloud Infrastructure, a Virtual Cloud Network (VCN) is created inside a compartment to organize and manage cloud resources securely.


<img width="937" height="409" alt="image" src="https://github.com/user-attachments/assets/87844e2e-ab59-4337-9d7d-cd60df193ad2" />




## Steps to create VCN in Shreya_compartment1


### Login to OCI Console


*Open Oracle Cloud Infrastructure and sign in with your credentials.


 # SUBNETS


Subnets are subdivisions of a Virtual Cloud Network that help organize and secure resources within a network.

## TYPES:


1)PRIVATE SUBNETS

2)PUBLIC SUBNETS

### Steps to Create Subnets in VCN


1. Login to OCI


Open Oracle Cloud Infrastructure


Sign in to your account


2. Navigate to VCN


Click on ☰ Menu → Networking → Virtual Cloud Networks



<img width="936" height="389" alt="Screenshot 2026-03-24 005644" src="https://github.com/user-attachments/assets/1129c344-c11f-45ff-972c-535d758a5ffa" />





Select your VCN (created in Shreya_compartment1)


3. Go to Subnets Section


Inside the VCN page


Click on “Subnets”


4. Click “Create Subnet”


Press the Create Subnet button


5. Enter Subnet Details


#### For Public Subnet



<img width="946" height="382" alt="Screenshot 2026-03-24 010242" src="https://github.com/user-attachments/assets/dbeacba1-9dc0-438d-810c-984f55924eda" />


<img width="959" height="365" alt="Screenshot 2026-03-24 010313" src="https://github.com/user-attachments/assets/a6699af6-7104-4b97-a944-de1543eed11c" />



Name: public_subnet


Compartment: Shreya_compartment1


Subnet Type: Public 


CIDR Block: 10.0.0.0/24


##### For Private Subnet

<img width="938" height="467" alt="Screenshot 2026-03-24 010457" src="https://github.com/user-attachments/assets/23d03dc0-189f-4e45-889d-f1e177bad880" />


<img width="946" height="439" alt="Screenshot 2026-03-24 010658" src="https://github.com/user-attachments/assets/5aaaeebb-ef84-4f89-a5c9-e4470c94b856" />





Name:private_subnet


Compartment:Shreya_compartment1


Subnet Type: Private 


CIDR Block: 10.0.1.0/24


7. Create Subnet


Click Create Subnet

###### Final subnets are as:

<img width="911" height="375" alt="Screenshot 2026-03-24 010820" src="https://github.com/user-attachments/assets/6ec01ec9-c1b8-4e50-b341-520e91ac3c30" />





*Navigate to Networking


*Click on ☰ Menu


Go to: Networking → Virtual Cloud Networks

<img width="951" height="408" alt="Screenshot 2026-03-24 005526" src="https://github.com/user-attachments/assets/6617dc49-de4c-4ab3-844b-0fae676d96e6" />





Select Shreya_compartment1


On the left side, select Shreya_compartment1(the one we created earlier)

#### Click on create vcn;

<img width="945" height="445" alt="image" src="https://github.com/user-attachments/assets/38cb927d-4c70-4062-b181-6e250d3402e2" />





##### Enter vcn details

name: vcn1

Compartment:Shreya_compartment1

#### CIDR Block: 10.0.0.0/16


Press the Create VCN button