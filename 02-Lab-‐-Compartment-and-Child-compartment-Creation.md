# Compartment Creation in Oracle Cloud Infrastructure (OCI)


## Steps to Create a Compartment


### Login to OCI Console


Go to Oracle Cloud Console and sign in with your credentials.


Open Identity & Security


From the top-left menu (☰), click:


Identity & Security → Compartments


<img width="952" height="419" alt="image" src="https://github.com/user-attachments/assets/7c163eea-ed6f-4532-a542-d5ba616036b3" />




Click on “Create Compartment”


#### Enter Compartment Details

<img width="940" height="448" alt="image" src="https://github.com/user-attachments/assets/09c2c330-41d6-4bf4-aa4f-56ac575769d6" />



Name: Enter a unique name (e.g., test_compartment)


Description: Optional (e.g.,for practice and learning)


Parent Compartment: Select the compartment under which you want to create it (usually root compartment)


Click “Create Compartment”


 Compartment Created Successfully

##### Child Compartment Creation in Oracle Cloud (OCI)


 Open Compartments


Click on the Navigation Menu (☰)


Go to:

Identity & Security → Compartments


 Now scroll down to Child Compartment


<img width="938" height="448" alt="image" src="https://github.com/user-attachments/assets/8280ea65-91dc-407e-a332-cf7459e002ee" />


Click the “Create Compartment” button


Enter Details

Fill in the following:

Name: Enter the child compartment name (e.g., networking_compartment)


Description: Optional (e.g., for networking)


Parent Compartment:

Select the existing compartment (this makes it a child compartment)


<img width="952" height="430" alt="image" src="https://github.com/user-attachments/assets/25bdbca1-bf85-43ee-bf69-8f6199c73a05" />


Step 5: Create


Click Create Compartment

###### Again click Create Compartment


<img width="950" height="427" alt="image" src="https://github.com/user-attachments/assets/ea26d699-5605-4bd3-919e-440304564ab4" />




Fill details:


Name: compute_compartment


Description: to compute 


Parent Compartment: Select the same parent compartment


Click Create.

###### Two child compartments are created under the parent:

<img width="944" height="428" alt="image" src="https://github.com/user-attachments/assets/9a46620b-a016-4aae-b331-2cb5d96f6131" />



* Networking-Compartment → used for networking resources (VCN, Subnets)


* Compute-Compartment → used for compute resources (VM instances)
