# Linux Commands Practice (OCI Instance)

---

## Step 1: Login to Instance
- Login as: `root`  
- Enter password when prompted  

<img src="https://github.com/user-attachments/assets/19a236c3-3314-4288-829a-91cd3f8999e6" />

---

## Step 2: Check Current Directory
```

pwd

```

---

## Step 3: Move to Root Directory
```

cd /

```

---

## Step 4: List Files
```

ls

```

---

## Step 5: Create Directory
```

mkdir test

```

---

## Step 6: Enter Directory
```

cd test

```

---

## Step 7: Create File
```

touch file.txt

```

---

## Step 8: Write Content using echo
```

echo "Hello OCI Linux" > file.txt

```

<img src="https://github.com/user-attachments/assets/e120398b-95fb-43a4-8b66-0fc3f6b12842" />

---

## Step 9: View File Content
```

cat file.txt

```

---

## Step 10: Edit File using vi Editor
```

vi file.txt

```

<img src="https://github.com/user-attachments/assets/e216b995-0188-4ef1-80f5-de2ada383e84" />

### Inside vi Editor
- Press `i` → enter INSERT mode  
- Type: `This is edited content`  
- Press `Esc`  
- Type `:wq`  
- Press Enter  

---

## Step 11: Verify Updated Content
```

cat file.txt

```

<img src="https://github.com/user-attachments/assets/9c009054-bbf9-44a1-a0a8-6b50f2dacf81" />

---

## Step 12: Copy File
```

cp file.txt file2.txt

```

---

## Step 13: Verify Files
```

ls

```

---

## Step 14: Check System Information
```

date
uname -a

```

---

## Step 15: Check IP Address
```

ip a

```

---

## Step 16: Disk and Memory Check
```

df -h
free -h

```

---

## Step 17: Process Check
```

ps aux

```

---

## Step 18: SSH Service Commands
```

systemctl status sshd
systemctl restart sshd
systemctl start sshd
systemctl stop sshd

```

<img src="https://github.com/user-attachments/assets/dcf057f4-4bff-4753-b228-8051c4480e26" />

---

## Step 19: Go Back and Delete Directory
```

cd ..
rm -r test

```

<img src="https://github.com/user-attachments/assets/ec18ab5e-dfbd-4f15-b1ff-b92a516f4bf5" />

---

## Step 20: Final Verification
```

ls

```

<img src="https://github.com/user-attachments/assets/ea716900-b297-4387-af15-e63693431bbd" />

---

## Summary
- Practiced file and directory management  
- Used `touch`, `echo`, `cat`, and `vi` editor  
- Edited and saved files using `:wq`  
- Managed SSH service using `systemctl`  
- Checked system, memory, and network details  
```

