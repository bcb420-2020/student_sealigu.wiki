## Journal #1 - Week 1 Initial Setup

### Table of Contents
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
- Save the Dockerfile under the course folder on my own laptop. 
- ```{bash}
   mkdir BCB420_Docker
   cd BCB420_Docker
   # save Docker file under this folder
   docker build .
   # take some time to download the packages
   # name the image
   docker build -t sealigu/initial
  ```
5. Follow the documentation online to create the Docker image.
6. Create a Docker container.

### Conclusion 

### Notes & Reference 