# Day 08 – Cloud Server Setup: Docker, Nginx & Web Deployment

## Objective

The goal of Day 08 was to deploy a web server on a cloud instance, connect to it using SSH, install Docker and Nginx, configure web access, and collect server logs.

## Cloud Setup

- **Cloud Provider:** AWS EC2
- **Operating System:** Ubuntu
- **Web Server:** Nginx
- **Containerization:** Docker
- **Access Method:** SSH

## Commands Used

### System Update
```bash
sudo apt update
sudo apt upgrade -y
```

### Docker Installation & Verification
```bash
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker
sudo systemctl status docker
sudo docker --version
sudo docker run hello-world
```

### Nginx Installation & Verification
```bash
sudo apt install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx
curl http://localhost
```

### Docker Nginx
```bash
sudo docker run -d --name docker-nginx -p 8080:80 nginx
sudo docker ps
curl http://localhost:8080
```

### Nginx Logs
```bash
ls -lh /var/log/nginx/
sudo tail -n 50 /var/log/nginx/access.log
sudo tail -n 50 /var/log/nginx/error.log
cat nginx-logs.txt
```

### File Transfer
```powershell
scp -i .\your-key.pem ubuntu@YOUR_PUBLIC_IP:~/nginx-logs.txt .
```

## Challenges Faced

- **Pending Kernel Update:** During Docker installation, I received a notification that the installed kernel version was newer than the currently running kernel. I understood that a reboot would be required to load the updated kernel.

- **Docker Verification:** After installing Docker, I verified that the Docker service was running and tested the installation using `sudo docker run hello-world`. This helped me understand how Docker pulls an image and runs a container.

- **Nginx Setup and Verification:** I started and enabled Nginx using `systemctl` and verified that the web server was responding correctly by running `curl http://localhost`.

- **Log Extraction:** I explored the Nginx log directory `/var/log/nginx/` and identified the `access.log` and `error.log` files to understand how web server requests and errors are recorded.

- **Troubleshooting Approach:** I resolved the setup and verification steps by executing commands individually, checking service status, testing responses, and inspecting log files.

## What I Learned

- How to launch and access a cloud server using SSH.
- How to install, start, and manage services using systemd.
- How to install and run Docker containers.
- How to configure inbound network access using security groups.
- How to inspect Nginx access and error logs.
- How to transfer files between a cloud server and a local machine using SCP.

## Conclusion

Day 08 helped me move from practicing Linux commands locally to managing a server in the cloud.

I practiced remote access, service management, Docker, web server deployment, security group configuration, and log collection.

This was my first hands-on experience deploying and accessing a web server on a cloud instance.
