# Spotify Application Deployment on Amazon Linux (EC2)

Hands-on AWS task: deploy a Spotify-style homepage on an **Amazon Linux** EC2 instance using **Apache (httpd)**, served on a custom port, **81**.

## Overview

| Item | Value |
| --- | --- |
| Cloud provider | AWS (EC2) |
| Operating system | Amazon Linux |
| Instance name | AWS linux |
| Instance type | `t3.micro` |
| Region / AZ | US East (N. Virginia), `us-east-1c` |
| Web server | Apache HTTP Server (`httpd` 2.4.72) |
| Application folder | `/var/www/html/spotify` |
| Application file | `spotify.html` |
| Custom port | **81** |
| Access URL | `http://<EC2-Public-IP>:81/spotify/spotify.html` |

## Steps Performed

### Step 1: Launch the Amazon Linux EC2 instance

Launched one EC2 instance running Amazon Linux. In the EC2 console the instance shows the **Running** state with type `t3.micro`.

![EC2 instance running](images/01-ec2-instance-running.png)

> **Security group:** Because the app runs on port 81, add an inbound rule allowing **Custom TCP, port 81** (and SSH on port 22 for administration). Without it, the browser cannot reach the site.

### Step 2: Install the Apache web server

Connected to the instance over SSH, updated the packages, and installed Apache.

```bash
sudo yum update
sudo yum install httpd -y
```

The install completed with 13 packages, including `httpd`, `httpd-core`, `apr` and `mod_http2`.

![Installing httpd](images/02-install-httpd.png)

### Step 3: Navigate to the default web directory and create the `spotify` folder

The default Apache web directory is `/var/www/html`. Creating a folder there needs root permissions, so `mkdir` without `sudo` fails with *Permission denied*.

```bash
cd /var/www/html/
mkdir spotify          # Permission denied
sudo mkdir spotify     # works
```

### Step 4: Create `spotify.html`

Inside the folder, created the file with `sudo` (a plain `touch` is also denied).

```bash
cd spotify/
sudo touch spotify.html
ls
```

![Creating the spotify folder and spotify.html](images/03-create-folder-and-file.png)

### Step 5: Add the Spotify homepage code

Opened the file in vim and pasted the Spotify homepage HTML (generated with ChatGPT). The page is a single file with embedded CSS: a dark theme (`#121212` background), Spotify green (`#1DB954`) accents, a header with navigation, and a gradient hero section.

```bash
sudo vim spotify.html
```

![Spotify HTML code in vim](images/04-spotify-html-code.png)

After pasting, saved and exited vim (`Esc`, then `:wq`).

![spotify.html saved](images/05-spotify-html-saved.png)

### Step 6: Configure Apache to listen on port 81

Opened the main Apache configuration file and changed the `Listen` directive so Apache serves on port 81.

```bash
cd /etc
cd httpd/conf
sudo vim httpd.conf
```

In `httpd.conf`, set:

```apache
Listen 81
```

![httpd.conf with Listen 81](images/06-httpd-conf-listen-81.png)

Saved the file and returned to the shell.

![httpd.conf saved](images/07-httpd-conf-saved.png)

### Step 7: Start and restart the service

Started Apache and enabled it to run at boot.

```bash
sudo systemctl start httpd
sudo systemctl enable httpd
```

![Starting and enabling httpd](images/08-start-enable-httpd.png)

After the configuration change, restarted Apache and checked its status.

```bash
sudo systemctl restart httpd
sudo systemctl status httpd
```

The service shows `active (running)` and the log line `Server configured, listening on: port 81`, confirming the new port is in effect.

![httpd restarted and listening on port 81](images/09-restart-status-httpd.png)

### Step 8: Access the application in the browser

Opened the application using the instance's public IP on port 81:

```text
http://<EC2-Public-IP>:81/spotify/spotify.html
```

### Step 9: Output screenshot

The Spotify page loads successfully from the EC2 instance, showing the sidebar (Home, Trending, Artists, Playlists), the **Popular Artists** and **Made For You** sections, and the player bar.

![Spotify application running on EC2 port 81](images/10-spotify-in-browser.png)

## Commands Summary

```bash
# Install Apache
sudo yum update
sudo yum install httpd -y

# Create the application
cd /var/www/html/
sudo mkdir spotify
cd spotify
sudo touch spotify.html
sudo vim spotify.html          # paste the Spotify homepage code

# Change the port
sudo vim /etc/httpd/conf/httpd.conf    # set: Listen 81

# Start and verify the service
sudo systemctl start httpd
sudo systemctl enable httpd
sudo systemctl restart httpd
sudo systemctl status httpd
```

## Key Learnings

- Apache serves files from `/var/www/html` by default, and writing there needs `sudo`.
- The listening port is controlled by the `Listen` directive in `/etc/httpd/conf/httpd.conf`.
- Apache must be restarted after configuration changes.
- Any custom port must also be opened in the EC2 security group's inbound rules.