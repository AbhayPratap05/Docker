# FROM tells Docker which existing Docker image to base your Docker image off of. Docker will try to get this image from Docker Hub if it is not already on your machine.
FROM ubuntu

LABEL maintainer="AbhayPratap"  

# Which user to use for any Dockerfile commands underneath it. By default, Docker will use the `root` user
USER root

#copies files from a directory provided to "docker build" to the container image.
COPY ./entrypoint.bash /

# RUN statements are commands that customize our image, install additional software or configure files needed by the application.
RUN apt -y update
RUN apt -y install curl bash
RUN chmod 755 /entrypoint.bash

# Set the default user for containers from this image to the power-less `nobody` user.
# This ensures that we can't break-out of the container and change imp files on our host.
USER nobody

# ENTRYPOINT tells Docker what command containers created from this image should run.
ENTRYPOINT [ "/entrypoint.bash" ]

#Refrences:
# https://docs.docker.com/reference/dockerfile/