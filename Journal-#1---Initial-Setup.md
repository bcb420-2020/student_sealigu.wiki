## Journal #1 - Week 1 Initial Setup

### Table of Contents
- [Objective](#Objectives)
- [Progress](#Progress)
- [Conclusion](#Conclusion)
- [Notes & Reference](#Notes&Reference)

### Objectives
1. Setup the student wiki page.
2. Add wiki and student repo links to the course student wiki table.
3. Start a course journal.
4. Download and install Docker on the laptop.
5. Create a new image and container from BCB420 Dockerfile.

### Progress 
1. The docker desktop cannot be downloaded in Windows 10 Home version.
2. Upgrade my laptop to Windows 10 Education.
3. Then, can download Docker for Windows Desktop.
4. Following the code from [Dockerfile](https://github.com/bcb420-2020/General_Course_Info/blob/master/Dockerfile).
5. Follow the documentation online to create the Docker image.
- Save the Dockerfile under the course folder on my own laptop. 
- ```{bash}
   $ mkdir BCB420_Docker
   $ cd BCB420_Docker
   # save Docker file under this folder
   $ docker build .
   # take some time to download the packages
   $ docker images
   REPOSITORY                   TAG                 IMAGE ID            CREATED             SIZE
   ubuntu                       18.04               549b9b86cb8d        3 weeks ago         64.2MB
   bioconductor/release_core2   R3.6.0_Bioc3.9      e5eb471161f4        8 months ago        2.16GB
  ```
6. Create a Docker container.
```{bash}
# docker create [OPTIONS] IMAGE [COMMAND] [ARG...]
# create a new container
$ docker create --name nico_test -p 80:80 bioconductor/release_core2:R3.6.0_Bioc3.9
7b85ea9b6e8f7ac15ed0e41d3e4ff33ca5abcd6845d220dfe39ee28b76e5725b
$ docker ps -a
CONTAINER ID        IMAGE                                       COMMAND                  CREATED             STATUS                      PORTS               NAMES
7b85ea9b6e8f        bioconductor/release_core2:R3.6.0_Bioc3.9   "/init"                  9 seconds ago       Created                                         nico_test
c83941ff9096        e5eb471161f4                                "/bin/sh -c 'install…"   31 minutes ago      Exited (1) 10 minutes ago                       goofy_wing

```

### Conclusion 
1. Docker is a useful tool that can keep the working environment consistent.
2. Docker takes a pretty long time to create a new image.

### Notes & Reference 
1. https://docs.docker.com/engine/reference/commandline/create/
