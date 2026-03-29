# Compute Instance Creation in Oracle Cloud Infrastructure

## Step 1: Login to OCI

- Open the Oracle Cloud Console

- Sign in



## Step 2: Navigate to Instances


- Go to Navigation Menu (☰)  


- Click: Compute → Instances  



<img width="956" height="440" alt="image" src="https://github.com/user-attachments/assets/7b40e51b-4588-427b-9850-ec4be85e26ee" />



## Step 3: Create Instance



<img width="934" height="390" alt="image" src="https://github.com/user-attachments/assets/38ba3f4c-40eb-4866-b862-ef3293d0f5f2" />




- Click Create Instance


## Step 4: Enter Basic Details


- **Name**: Enter a name for the compute instance  


- **Compartment**: Select the compute compartment  



## Step 5: Choose Image & Shape


- **Image (Operating System)**: Select an OS (e.g., Oracle Linux 8)  


- **Shape**: Select a suitable shape (e.g., AMD-based instance)  



## Step 6: Configure Networking


<img width="953" height="414" alt="image" src="https://github.com/user-attachments/assets/47d08cb7-cb35-48e6-8ca7-02948d25980d" />



- **VCN**: Select your created VCN  


- **Subnet**: Select public or private subnet

  
- **Public IP Assignment**:  

  - Enable (for public subnet)  

  - Disable (for private subnet)  


## Step 7: Add SSH Key


- Generate an SSH key pair using a key generation tool (e.g., PuTTYgen)  


- Click **Generate** in the tool  


- Copy the generated **public key**  

### In OCI:


- Select **Paste Public Keys** 

 
- Paste the copied public key  


- Save the **private key** securely (used for login)  



<img width="939" height="448" alt="image" src="https://github.com/user-attachments/assets/c3a33008-4929-4708-affb-5865be6c3847" />


<img width="949" height="394" alt="image" src="https://github.com/user-attachments/assets/50cdf44d-be89-4c14-a17f-4f6e526a5b17" />





## Step 8: Create Instance


- Click Create


## Step 9: Wait for Status


<img width="950" height="335" alt="image" src="https://github.com/user-attachments/assets/e684e0a4-c1e7-4ceb-a9c3-9a69abba8d5b" />



- Ensure the instance state is **Running**
