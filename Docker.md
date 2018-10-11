* **Installing a particular base image with node and other software :**
```
#FROM node:carbon
#FROM ubuntu:latest
#FROM ubuntu:14.04
FROM ubuntu:14.04
RUN  apt-get update \
  && apt-get install -y wget \
  && apt-get install -y curl \
  && rm -rf /var/lib/apt/lists/
    
# Install Node.js
RUN curl -sL https://deb.nodesource.com/setup_8.x | bash
RUN apt-get install --yes nodejs
RUN node -v
RUN npm -v

# add all files from current directory
ADD ./ /collaborate

# Create and define the working directory.
RUN mkdir /usr/src/app
WORKDIR /usr/src/app

# Install the application's dependencies.
COPY package.json ./
COPY package-lock.json ./
  
# Install Chrome
#RUN wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
#RUN dpkg -i google-chrome-stable_current_amd64.deb; apt-get -fy install
#RUN apt-get update
  
# execute bash commands
RUN cd /collaborate && \
npm init -y && \
npm install && \
npm audit fix

# Install Chromium-browser
RUN apt-get install -y chromium-browser; apt-get -fy install

# expose port 8000 by default
EXPOSE 8000

#COPY -r /usr/src/cache/node_modules/. /usr/src/app/node_modules/
# run this command on start by default
CMD cd /collaborate && \
#node server.js
exec npm start
```

* [How to install latest node inside a docker container](https://askubuntu.com/questions/720784/how-to-install-latest-node-inside-a-docker-container)

* [Finding Log Files Inside Docker Containers](http://affy.blogspot.com/2014/07/finding-log-files-inside-docker.html)
```
docker diff [container_id]
```

Lists changed files within the container using the image id or name.

Armed with this list you can confidently either look in /var/lib/docker or use the nsenter command to join the namespace of the container to read interesting files.

* [Install node_modules inside Docker container and synchronize them with host](https://stackoverflow.com/questions/51097652/install-node-modules-inside-docker-container-and-synchronize-them-with-host)

* [How to write excellent Dockerfiles](https://rock-it.pl/how-to-write-excellent-dockerfiles/)

* [Dockerizing a Node.js Web Application](https://semaphoreci.com/community/tutorials/dockerizing-a-node-js-web-application)

* [alpine](https://hub.docker.com/_/alpine/) : A minimal Docker image based on Alpine Linux with a complete package index and only 5 MB in size!

* [Installing Chrome inside of your Docker Container](https://discuss.circleci.com/t/installing-chrome-inside-of-your-docker-container/9067)
```
# Install Chrome
RUN wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
RUN dpkg -i google-chrome-stable_current_amd64.deb; apt-get -fy install
```

