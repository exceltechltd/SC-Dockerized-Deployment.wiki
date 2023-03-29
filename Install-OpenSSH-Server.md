* Use sudo/Root User
* Run all the command sequentially on your terminal

```
sudo su
apt update && apt upgrade -y
apt install openssh-server
ufw allow ssh
systemctl status ssh
init 6
```

[Next](https://github.com/exceltechltd/SC-Dockerized-Deployment/wiki/Login-to-your-Server-Using-PuTTY)