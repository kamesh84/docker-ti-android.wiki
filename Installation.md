# Docker for Hybrid Application

Created docker container for building hybrid mobile application

## Frameworks or tools
* Node 0.12.X
* Java 8
* Android build tools 25.0.X
* Android sdk API 20 and API 19

### Creating build
docker build -t hybrid/node-ti-app .

### Running the Docker
docker run -v /Users/admin/:/usr/src/app/ -i -t hybrid/node-ti-app /bin/bash