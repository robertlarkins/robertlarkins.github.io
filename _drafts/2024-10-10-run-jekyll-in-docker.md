---
layout: post
title: "Run Jekyll in Docker"
date: 2024-11-16
categories: ['jekyll']
tags: ['local', 'hosting', 'docker']
---

How to run Jekyll in docker.

use the following as a guide:
https://dev.to/cuongnp/setting-up-a-local-development-environment-for-jekyll-with-docker-d8k

Is it possible to modify the site files and have the hosted site update to show the changes? Especially when the site is hosted in a docker container?

This will be done with a bind mount: 
https://docs.docker.com/get-started/docker-concepts/running-containers/sharing-local-files/#volume-versus-bind-mounts

What type of image should be chosen?
Ideally we would get the docker image that provides the closest to what we need.
There are a couple of options under References, but lets see what happens if try this ourselves.


Github pages has a list of dependencies: https://pages.github.com/versions/
This pages also states:
> All dependencies are bundled within the GitHub Pages Ruby gem, or are available programmatically via pages.github.com/versions.json

References:
https://github.com/madduci/docker-github-pages
https://github.com/MrSeccubus/github-pages/blob/main/Dockerfile


# Dockerfile

A Dockerfile is a text document that contains instructions to build a docker image. The image will contain all the components needed to run the GitHub Pages site using Jekyll.

https://docs.docker.com/reference/dockerfile

A Linux image should be used as the base image, but which? Lets start with `debian` as it contains more dependencies out of the box.

The `debian` base image will not run GitHub Pages by itself. Additional packages need to be installed, these are:

| Package         | Purpose | Reference |
| :---            | :---    | :---      |
| `ruby`          |         | 
| `ruby-bundler`  | 

```dockerfile
FROM debian:latest
```

# docker-compose.yml


# Running

## Build an Image from Dockerfile

```
docker build -t <image> <path>
```
Run the following command to build a docker image, replacing <image> with an image name and <path> with the path to Dockerfile


## Create Container from Image

```bash
docker container run -it [yourImage] bash
```
will start the container with a bash shell in the running container. To see the installed packages, run:
```
apt list --installed
```

To install a package, run:
```
apt-get update # fetch the package list from Sources, so it knows what packages there are
apt install <package>
```

The following will map the docker port to the localhost port:
```
docker container run -it -p 127.0.0.1:4000:4000 jekyll-image bash
```

```
-p 127.0.0.1:4000:4000
```
Map port 4000 on the Docker host IP 127.0.0.1 to TCP port 4000 in the container.


In the running container's bash, enter:
```bash
bundle exec jekyll serve --host 0.0.0.0
```

The Jekyll site can then be viewed by going to 127.0.0.1:4000 from the host's browser.


Adding the `CMD` line (which needs to be reviewed), allows Jekyll to be hosted with the container.

Then run the container using:

```bash
docker container run -p 127.0.0.1:4000:4000 jekyll-image
```
to get it so it is hosted locally.

## Run exited container

```bash
docker start -i [container-name]
```

# Steps
Get docker to host everything without needing to allow editing.

```dockerfile
FROM debian:latest

# Update the package index and install necessary packages
RUN apt-get update && apt-get install -y \ 
    ruby \
    ruby-bundler \
    ruby-dev \
    nano \
    systemctl \
    nginx \ # Need for redirect request from docker container to outside
    build-essential \ 
 && rm -rf /var/lib/apt/lists/* 

# Set the working directory to /app
WORKDIR /app

# Display Ruby version and bundler version
RUN ruby --version && bundle --version && gem install bundler jekyll

# Command to run when the container starts
CMD ["irb"]
```

# .dockerignore




# Done

Use entrypoint or cmd or something to automatically run
```bash
bundle exec jekyll serve --host 0.0.0.0
```
when the container starts up

This is done as:
```dockerfile
CMD [ "bundle", "exec", "jekyll", "serve", "--force_polling", "-H", "0.0.0.0", "-p", "127.0.0.1:4000:4000" ]
```


# TODO

Is it possible to access the website on the container without needing ` --host 0.0.0.0`?

Run the container to serve jekyll without needing to copy
the code in. This way changes can be done locally and refreshing will display them.



What is `--force_polling`?

Sharing local files from host: https://docs.docker.com/get-started/docker-concepts/running-containers/sharing-local-files/


The following will create a container that hosts the jekyll site and allow the code to be changed locally

```bash
docker container run -it --mount type=bind,src=C:\\dev\\robertlarkins\\robertlarkins.github.io,target=/app -p 127.0.0.1:4000:4000 jekyll-image bash
```

```bash
bundle install
bundle exec jekyll serve --host 0.0.0.0 --force_polling
```
