# PuTTY Login and Password Setup

## Step 1: Open PuTTY


- Launch PuTTY 
 

## Step 2: Enter Host Details

- Host Name:
  
  Copy(public-ip-address)
  
- Port: 22  

## Step 3: Attach Private Key


- Go to: Connection → SSH → Auth

  
- Select your `.ppk` file  

## Step 4: Connect


- Click **Open**

  
- Click **Yes** on security alert
  

## Step 5: Login

- Logged in as:  
  opc  

<img width="487" height="281" alt="image" src="https://github.com/user-attachments/assets/0c445ce0-d0a0-4716-bfb3-e563aa340837" />

---

## Step 6: Switch to Root User


```bash
sudo su -
````

---

## Step 7: Set Root Password

```bash
passwd root
```

* Type and retype password


* `opc` is the default user in Oracle Linux


* Password will not be visible while typing

<img width="497" height="291" alt="image" src="https://github.com/user-attachments/assets/212fd59c-e140-4525-bcb7-ce83018887d4" />

---

# Backup

## Backup of sshd_config File

```bash
cp -p /etc/ssh/sshd_config /etc/ssh/sshd_config_bkp
```

<img width="472" height="285" alt="image" src="https://github.com/user-attachments/assets/7da1b723-a280-4fa8-877d-7b725c4602f7" />

---

## Edit SSH Configuration

```bash
cd /etc/ssh
ls
ls -lrth
vi sshd_config
```

---

## Password Authentication


<img width="509" height="286" alt="image" src="https://github.com/user-attachments/assets/70921694-6ab5-4c38-9d6c-6f6c499eb254" />

---

# Inside vi Editor

* Add:

  ```
  allowusers root
  ```

* Press `Esc`

* Type:

  ```
  :wq
  ```

* Press Enter

<img width="494" height="291" alt="image" src="https://github.com/user-attachments/assets/d8c13397-b29d-4adc-857a-3fa46f2d19b3" />

---

## SSH Service Commands (systemctl)

```bash
systemctl start sshd
systemctl stop sshd
systemctl status sshd
```

<img width="494" height="289" alt="image" src="https://github.com/user-attachments/assets/87a68e9f-f31d-40b8-a8bb-db668d26dc90" />
```

---

