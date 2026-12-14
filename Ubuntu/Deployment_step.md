# AWS Hands-On Task – Tinder Deployment on EC2 (Ubuntu + Nginx)

## Objective

Deploy the Tinder application on an Ubuntu EC2 instance using Nginx on a custom port.

| Part | Instance | Web Server | Application | Port |
|------|----------|------------|-------------|------|
| 2 | Ubuntu – N. Virginia (`us-east-1`) | Nginx | Tinder | **85** |

---

## Part 1: Launch EC2 Instance

1. Open the **AWS Console → EC2 → Launch instances**.
2. Launch an **Ubuntu** instance (`t3.micro`).
3. In the instance's **Security Group**, add inbound rules:
   - SSH – port `22`
   - Custom TCP – port `85` (Tinder)

![EC2 Instances Console](screenshots/09-ec2-instances-console.png)

---

## Part 2: Tinder Application Deployment (Ubuntu)

### Step 1: Install Nginx web server

First, update the package list:

```bash
sudo apt update
```

![apt update](screenshots/01-ubuntu-apt-update.png)

Then install Nginx:

```bash
sudo apt install nginx -y
```

![Install Nginx](screenshots/02-install-nginx.png)

Start and enable the Nginx service:

```bash
sudo systemctl start nginx
sudo systemctl enable nginx
```

![Start and enable Nginx](screenshots/03-start-enable-nginx.png)

### Step 2 & 3: Navigate to the default web directory and create the `tinder` folder

```bash
cd /var/www/html
sudo mkdir -p tinder
cd tinder
```

### Step 4: Create `tinder.html` inside the folder

```bash
sudo nano tinder.html
```

![Create tinder folder and open tinder.html](screenshots/04-create-tinder-folder.png)

### Step 5: Add the Tinder homepage code

Paste the Tinder homepage HTML (generated using ChatGPT) into `tinder.html`, then save and exit.

![tinder.html in nano](screenshots/05-tinder-html-nano.png)

### Step 6: Configure Nginx to run on port 85

Go to the Nginx sites-available directory and open the default config:

```bash
cd /etc/nginx/sites-available
ls
sudo nano default
```

![Nginx sites-available](screenshots/06-nginx-sites-available.png)

Update the `server` block:

```nginx
server {
    listen 85 default_server;
    listen [::]:85 default_server;

    root /var/www/html/tinder;
    index tinder.html;

    server_name _;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

![Nginx default config with port 85](screenshots/07-nginx-default-config.png)

Test the configuration:

```bash
sudo nginx -t
```

### Step 7: Restart the service

```bash
sudo systemctl restart nginx
```

### Step 8: Access the application in a browser

```
http://<EC2-Public-IP>:85
```

### Output – Tinder App

![Tinder App running on port 85](screenshots/08-tinder-output-port-85.png)

---

## Summary

| Task | Status |
|------|--------|
| Launch Ubuntu EC2 instance | ✅ |
| Deploy Tinder with Nginx on port 85 | ✅ |

## Key Learnings

- Installing and configuring **Nginx** on an EC2 instance.
- Running web applications on **custom ports** by editing the Nginx `listen` directive.
- Opening custom ports through **Security Group** inbound rules.