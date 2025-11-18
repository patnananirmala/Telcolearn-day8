# TASK 1: CREATE GROUPS

```
sudo groupadd developers
sudo groupadd testers
sudo groupadd admins
```

# TASK 2: CREATE USERS AND ASSIGN GROUPS

```
sudo useradd -m -G developers alice
sudo useradd -m -G testers bob
sudo useradd -m -G admins charlie
```

# TASK 3: SET PASSWORDS

```
sudo passwd alice
sudo passwd bob
sudo passwd charlie
```

# TASK 4: CREATE PROJECT DIRECTORY

```
sudo mkdir /projectX
sudo chown root:developers /projectX
sudo chmod 770 /projectX
```

# TASK 5: VERIFY GROUP MEMBERSHIP

```
id alice
id bob
id charlie
```

# TASK 6: PASSWORD POLICIES

```
# Step 1: Set password aging for alice
sudo chage -M 60 -m 5 -W 10 alice

# Step 2: Force bob password expire
sudo passwd --expire bob

# Step 3: Set account expiration for charlie
sudo chage -E 2025-12-31 charlie

# Step 4: Lock and Unlock alice
sudo passwd -l alice
sudo passwd -u alice
```

# TASK 7: DISABLE LOGIN AFTER INACTIVITY

```
sudo chage -I 30 bob
```

# TASK 8: CONFIGURE SUDO PRIVILEGES

```
sudo visudo

# Add inside sudoers:
alice ALL=(ALL) /bin/systemctl restart ssh, /bin/systemctl status ssh
bob ALL=(ALL) /usr/sbin/ifconfig, /usr/sbin/ip
charlie ALL=(ALL) NOPASSWD: /bin/df
```

# TASK 9: TEST COMMANDS

```
sudo df
sudo systemctl restart ssh
sudo ip addr
```
