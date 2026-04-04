# PuTTY Login and Password Setup in OCI Instance

Open PuTTY → Enter Host Name: opc@<public-ip-address> → Port: 22 → Go to Connection → SSH → Auth → Select your .ppk file → Click Open → Click Yes → Login as opc  

<img width="487" height="281" alt="image" src="https://github.com/user-attachments/assets/0c445ce0-d0a0-4716-bfb3-e563aa340837" />

Switch to root user:
sudo su -

Set root password:
passwd root

Type and retype password (password will not be visible while typing)  

<img width="497" height="291" alt="image" src="https://github.com/user-attachments/assets/212fd59c-e140-4525-bcb7-ce83018887d4" />

Take backup of SSH configuration:
cp -p /etc/ssh/sshd_config /etc/ssh/sshd_config_bkp

<img width="472" height="285" alt="image" src="https://github.com/user-attachments/assets/7da1b723-a280-4fa8-877d-7b725c4602f7" />

Go to SSH directory and open config file:
cd /etc/ssh
ls
ls -lrth
vi sshd_config

In vi editor → Press i → Add:
AllowUsers root
Press Esc → Type :wq → Press Enter  

<img width="494" height="291" alt="image" src="https://github.com/user-attachments/assets/d8c13397-b29d-4adc-857a-3fa46f2d19b3" />

Manage SSH service:
systemctl start sshd
systemctl stop sshd
systemctl status sshd

<img width="494" height="289" alt="image" src="https://github.com/user-attachments/assets/87a68e9f-f31d-40b8-a8bb-db668d26dc90" />

