# Docker commands I practiced

docker --version
docker images
docker run -itd --name <httpd-container-name-1> -p <1234>:80 httpd
docker ps -a
docker exec -it <httpd-container-name-1> /bin/bash
docker stop <5387e8f2e1b312b6c950668c164b78a293bcf1040276ce8b90d506d778b3f0b9>
docker rm <584c236aecbaaf5707f1a62a2d5dff8939b22155d01ca8009bbd235f855599ae>
docker rmi <image-id>
