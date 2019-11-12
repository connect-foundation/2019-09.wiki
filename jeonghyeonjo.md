# 환경 구축
  - Ubuntu 16.04
  - Docker, Docker-compose
    - apt-get update<br>
apt-get remove docker docker-engine docker.io<br>
apt-get install docker.io<br>
curl -L "https://github.com/docker/compose/releases/download/1.24.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose<br>
chmod +x /usr/local/bin/docker-compose
  - Nginx
    - FROM nginx:lastet
  - Https
    - FROM node:lastest
