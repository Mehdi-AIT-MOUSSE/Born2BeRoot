# *This project has been created as part of the 42 curriculum by mait-mou.*

Born2beRoot

1. Description

Born2beRoot is a system administration project for the 42 School curriculum aimed at introducing students to the fundamentals of virtualization, Linux server setup, and security best practices. 

This project guides you through provisioning a secure Debian virtual machine using VirtualBox, partitioning disks with LVM encryption, and enforcing a robust password and sudo policy. As an extension, it explores service hardening using fail2ban as an additional security layer against brute-force attacks.

1.1 Goal: 
    To understand and implement proper Linux server administration, security policies, and system monitoring while adhering to strict operational guidelines.

1.2 Debian vs Rocky Linux: 
    Debian is independent, uses APT package manager, and has a 2-year release cycle—ideal for learning. Rocky Linux is RHEL-based, uses YUM/DNF, and focuses on enterprise environments with longer support cycles.

    Debian is simpler to configure, has broader documentation, and teaches fundamental Linux concepts better than Rocky's enterprise-focused approach.

1.3 AppArmor vs SELinux:
    AppArmor uses simple path-based security policies and is easy to configure, making it beginner-friendly. SELinux uses complex label-based contexts for granular control but has a steep learning curve.

1.4 UFW vs firewalld:
    UFW is a simple, command-line firewall tool that's easy to use and Debian-native. firewalld is more complex with advanced zone management and dynamic rule handling, designed for enterprise environments.

1.5 VirtualBox vs UTM:
    VirtualBox is cross-platform (Windows, macOS, Linux), widely used, and has excellent documentation. UTM is optimized for macOS with Apple Silicon but only works on macOS/Linux.


2. Instructions

2.1 Prerequisites
    VirtualBox installed on your host machine
    Debian 12 (latest stable) ISO
    Adequate disk space: 
        Mandatory part: 15+ GB
        With Bonus: 30+ GB recommended

2.2 Installation Steps
   1. Virtual Machine Creation
        Open VirtualBox and create a new VM
        Allocate resources:  
            CPU: 1-2 cores
            RAM: 2GB minimum
            Disk: 10GB+ for mandatory part, 30GB+ for bonus features
        Select Debian 12 as the operating system (no graphical interface)

    2. Disk Partitioning with LVM Encryption  (Manual Mode)
        Use **Manual partitioning** (not "Guided - use entire disk") to have full control over partition layout.
        Your final disk structure should match this layout:
            NAME                      MAJ:MIN    RM      SIZE   RO    TYPE    MOUNTPOINTS
            sda                         8:0       0     30.8G    0    disk    
            ├─sda1                      8:1       0      500M    0    part    /boot
            ├─sda2                      8:2       0        1K    0    part    
            └─sda5                      8:5       0     30.3G    0    part    
            └─sda5_crypt              254:0       0     30.3G    0    crypt   
                ├─LVMGroup-root       254:1       0       10G    0    lvm     /
                ├─LVMGroup-swap       254:2       0      2.3G    0    lvm     [SWAP]
                ├─LVMGroup-home       254:3       0        5G    0    lvm     /home
                ├─LVMGroup-var        254:4       0        3G    0    lvm     /var
                ├─LVMGroup-srv        254:5       0        3G    0    lvm     /srv
                ├─LVMGroup-tmp        254:6       0        3G    0    lvm     /tmp
                └─LVMGroup-var--log   254:7       0        4G    0    lvm     /var/log

    3. OS Configuration
        Install latest stable Debian (no testing/unstable versions)
        When prompted, select only essential packages (no X. org, Wayland, or desktop environment)

    4. User & Hostname Setup
        Set hostname to:  `mait-mou42`
        Create user: `mait-mou`
        Add user to groups: `user42` and `sudo`
        Do NOT allow root SSH login

    5. Security Configuration
    After installation, configure:
        **Password policy** (via `/etc/pam.d/common-password` and `/etc/login.defs`)
        - Expiry: 30 days
        - Min days before change: 2
        - Warning days:  7
        - Min length: 10 characters
        - Requirements: 1 uppercase, 1 lowercase, 1 digit, max 3 consecutive identical chars
        - No username in password
        - At least 7 different chars from previous password (except root)
        **Sudo policy** (via `/etc/sudoers.d/`)
        - Max 3 password attempts
        - Custom error message on failure
        - Log all commands (input/output) to `/var/log/sudo/`
        - Enable TTY mode
        - Restrict secure `$PATH`
        **AppArmor** (enable at startup)
            sudo systemctl enable apparmor
            sudo systemctl start apparmor
        **UFW Firewall** (enable at startup)
            sudo ufw enable
            sudo ufw allow 4242
            sudo ufw status verbose
        **SSH Configuration** (port 4242, no root login)
            Edit `/etc/ssh/sshd_config`:
            Change `Port` to `4242`
            Set `PermitRootLogin no`
            Restart SSH service

    6. Monitoring Script
        Create `monitoring.sh`
        Script must display every 10 minutes via `wall`:
            OS architecture & kernel version
            Physical & virtual CPU count
            RAM usage (available & percentage)
            Disk usage (available & percentage)
            CPU load percentage
            Last boot date/time
            LVM active status
            Active TCP connections
            Logged-in user count
            Server IPv4 address & MAC address
            Sudo command execution count    
        Schedule via cron (every 10 minutes at boot)

    7. Bonus 1: WordPress with Lighttpd, MariaDB, PHP
            7.1 Lighttpd
                **Lighttpd**: is a web server designed to be fast, secure, flexible, and standards-compliant. It is optimized for environments where speed is a top priority because it consumes less CPU and RAM than other servers.

                7.1.1 Installation of Lighttpd packages :
                    sudo apt install lighttpd
                
                7.1.2 We allow connections through port 80 :
                    sudo ufw allow 80

            7.2 WordPress
                **WordPress**: It is a content management system focused on the creation of any type of website.

                7.2.1  locate ourselves in the folder /var/www/
                    cd /var/www/
                
                7.2.2 download the latest version of WordPress
                    sudo wget https://wordpress.org/latest.zip
                
                7.2.3 Unzip the file you just downloaded with the command:
                    sudo unzip latest.zip
                
                7.2.4 We will rename the folder html and call it old_html and rename the wordpress folder and call it html :
                    sudo mv html/ html_old/
                    sudo mv wordpress/ html

                7.2.5 Finally we will set these permissions on the html folder:
                    sudo chmod -R 755 html
                
            7.3 MariaDB
                **MariaDB**: It is an open-source relational database that's a MySQL alternative, offering better performance and additional features while maintaining MySQL compatibility.

                7.3.1 install the packages with the command:
                    sudo apt install mariadb-server 
                        Switch to unix_socket autentication? → N 
                        Change the root password? → N
                        Remove anonymous users? → Y 
                        Disallow root login remotely? → Y 
                        Remove test database and access to it? → Y 
                        Reload privilege tables now? → Y

                7.3.2 Create database on Mariadb
                    1. access MariaDB with:
                         mariadb
                    2. Create a WordPress database:
                         CREATE DATABASE wp_database;
                    3. Create a user:
                         CREATE USER 'mait-mou'@'localhost' IDENTIFIED BY '12345';
                    4. Grant permissions:
                         GRANT ALL PRIVILEGES ON wp_database.* TO 'mait-mou'@'localhost';
                    5. Apply changes:
                         FLUSH PRIVILEGES;
                    6. Exit:
                         exit

            7.4 PHP
                **PHP**: It is a programming language. It is mainly used to develop dynamic web applications and interactive websites. PHP runs on the server side.

                7.4.1 allow web server to execute PHP code and connect to databases
                    sudo apt install php-cgi php-mysql

                        -php-cgi - PHP Common Gateway Interface module for running PHP scripts via web server
                        -php-mysql - PHP extension that enables PHP to communicate with MySQL/MariaDB databases
                
    8. Bonus 2: fail2ban Installation & Configuration
        **Fail2Ban**: is a security tool that monitors log files and automatically blocks IP addresses after detecting suspicious activity (like repeated failed login attempts). It uses firewall rules to temporarily ban offending IPs.

        8.1 Why Choose Fail2Ban?
            SSH Protection: Prevents brute-force attacks on SSH by blocking IPs with multiple failed login attempts
            Lightweight: Minimal resource usage, perfect for servers
            Automatic: Works without manual intervention
            Flexible: Easy to configure for different services
            Essential Security: Critical for protecting remote access

        8.2 Installation
            sudo apt update
            sudo apt install fail2ban
            sudo systemctl start fail2ban
            sudo systemctl enable fail2ban

        8.3 configure Fail2ban for ssh
            8.3.1 Edit the SSH jail configuration:
                sudo nano /etc/fail2ban/jail.local

            8.3.2 Add in jail.local:
                [DEFAULT]
                bantime  = 1h
                findtime = 10m
                maxretry = 3
                ignoreip = 127.0.0.1/8 ::1

                [sshd]
                enabled  = true
                backend  = systemd
                port     = 4242
                filter   = sshd

            8.3.3 Explanation:
                maxretry = 3 - Ban after 3 failed attempts
                findtime = 10m - Within 10 minutes
                bantime = 1h - Ban for 1 hour
            
            8.3.4 Apply Changes
                sudo systemctl restart fail2ban

3. Resources

    Debian Official Documentation: https://www.debian.org/doc/

    VirtualBox Manual: https://www.virtualbox.org/manual/

    AppArmor Wiki: https://gitlab.com/apparmor/apparmor/-/wikis/home

    UFW Documentation: https://help.ubuntu.com/community/UFW

    OpenSSH Manual: https://man.openbsd.org/ssh

    Cron Jobs Tutorial: https://www.geeksforgeeks.org/crontab-in-linux-with-examples/

    Fail2Ban Official Site: https://www.fail2ban.org/

    