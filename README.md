# Docker httpd and Jenkins Containers on AWS EC2

Hands-on Docker lab on AWS EC2: running httpd and Jenkins containers with port mapping and docker exec.

## Architecture
![Architecture](architecture.png)

## Flow
1. Launch an Ubuntu EC2 instance (30 GB storage, key pair, security group).
2. Connect from the terminal over SSH and switch to the root user with `sudo -i`.
3. Install Docker using the apt repository from the official documentation, then check with `docker --version` (version 29.9.2).
4. Check `docker images` and `docker ps -a` (both empty), then pull `httpd:latest` from Docker Hub.
5. Run the first container, `httpd_con_1`, with host port 1234 mapped to container port 80.
6. Open port 1234 in the security group and browse to `<EC2-PUBLIC-IP>:1234`. The page shows "It works!".
7. Run a second container from the same image, `httpd_con_2`, with host port 1235 and open that port too.
8. Log into the second container with `docker exec`, go to `htdocs`, install vim, edit `index.html`, and refresh the browser to see the new message.
9. Pull the Jenkins image and run `jenkins_con_1` with host port 1236 mapped to container port 8080.
10. Stop and remove containers and images with `docker stop`, `docker rm` and `docker rmi`.

## Containers
| Container | Image | Host port | Container port |
|-----------|-------|-----------|----------------|
| httpd_con_1 | httpd:latest | 1234 | 80 |
| httpd_con_2 | httpd:latest | 1235 | 80 |
| jenkins_con_1 | jenkins:2.32.1 | 1236 | 8080 |

One image can create any number of containers; each container needs its own host port.

## Commands
```bash
sudo -i
docker --version
docker images
docker ps -a

docker run -itd --name "httpd_con_1" -p "1234:80" httpd:latest
docker run -itd --name "httpd_con_2" -p "1235:80" httpd:latest

docker exec -it <container-id> /bin/bash
ls
cd htdocs
ls
apt-get update
apt install vim -y
vi index.html          # press i, change the text, press Esc, type :wq

exit
docker run -itd --name "jenkins_con_1" -p "1236:8080" jenkins:2.32.1
docker ps

docker stop <container-id>
docker rm <container-id>
docker rmi <image-id>
```

## How port mapping works
In `-p 1234:80`, **1234** is the host (EC2) port and **80** is the container port. Traffic that arrives at the server on port 1234 is forwarded to port 80 inside the container.

## Security group
Open only the ports used in this lab (22 for SSH, and 1234, 1235, 1236), and restrict them to my own IP instead of the whole internet.

## Screenshots
(Add: `docker ps -a` output, the "It works!" page, and the edited page.)

## Repository files
- `commands.md`: commands practiced
- `outputs/`: saved terminal outputs


## Next steps
- Build my own image with a Dockerfile and push it to Docker Hub
- Run the Jenkins container with a persistent volume
