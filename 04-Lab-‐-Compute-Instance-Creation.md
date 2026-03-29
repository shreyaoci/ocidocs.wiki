# Compute Instance Creation in Oracle Cloud Infrastructure


Step 1: Login to OCI


## Open the Oracle Cloud Console


Sign in


Step 2: Navigate to Instances


Go to Navigation Menu (☰)


Click: Compute → Instances

<img width="956" height="440" alt="image" src="https://github.com/user-attachments/assets/7b40e51b-4588-427b-9850-ec4be85e26ee" />



Step 3: Create Instance



<img width="934" height="390" alt="image" src="https://github.com/user-attachments/assets/38ba3f4c-40eb-4866-b862-ef3293d0f5f2" />




Click Create Instance


Step 4: Enter Basic Details


<img width="935" height="433" alt="image" src="https://github.com/user-attachments/assets/54df9e85-f068-4cf9-aa11-3205cfcf4dfe" />



Name: test_compute

Compartment: compute_compartment 


Step 5: Image & Shape Selection


Image (OS): Oracle Linux 8 


Shape: AMD-based (e.g., VM.Standard.E2.1.Micro)


Step 6: Configure Networking


<img width="953" height="414" alt="image" src="https://github.com/user-attachments/assets/47d08cb7-cb35-48e6-8ca7-02948d25980d" />



VCN:vcn


Subnet:pub_subnet


Step 7: Add SSH Key (PuTTY Method)


### Open PuTTYgen


Click Generate


Copy the Public Key


<img width="939" height="448" alt="image" src="https://github.com/user-attachments/assets/c3a33008-4929-4708-affb-5865be6c3847" />


#### In OCI:

Select: Paste Public Keys


Paste the copied key

<img width="949" height="394" alt="image" src="https://github.com/user-attachments/assets/50cdf44d-be89-4c14-a17f-4f6e526a5b17" />





Step 8: Create Instance


Click Create


Step 9: Wait for Status


<img width="950" height="335" alt="image" src="https://github.com/user-attachments/assets/e684e0a4-c1e7-4ceb-a9c3-9a69abba8d5b" />



Instance state → Running
