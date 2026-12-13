NETFLIX CLONE CI/CD - Jenkins + GitHub + Docker + Docker Hub on AWS EC2
========================================================================
Same pipeline as the CloudCart lab, deploying a Netflix-style
streaming UI (front-end clone for learning; not affiliated with
Netflix, Inc.). Flow: push to GitHub -> Jenkins Freestyle job ->
build Docker image -> test container -> push to Docker Hub ->
deploy container on EC2 port 8081. No Jenkinsfile needed.

FILES IN THIS ZIP
-----------------
index.html        Netflix-style UI: hero banner, Trending / Movies /
                  Top 10 rows, hover zoom, Play toast
Dockerfile        nginx:alpine, copies index.html, EXPOSE 80
ec2-setup.sh      one-time EC2 setup: Git, Docker, Java 21, Jenkins
jenkins-build.sh  CI/CD script for the Jenkins Execute shell step
README.txt        this guide

STEP 1 - LAUNCH EC2 (AWS CONSOLE GUI)
-------------------------------------
EC2 > Launch instance:
- Name: Netflix-Jenkins-Server
- AMI: Amazon Linux 2023
- Instance type: t3.medium (4 GiB RAM - Jenkins + Docker need it)
- Key pair: create/download .pem
- Security group inbound, source = My IP for all:
    SSH 22 | Jenkins 8080 | Website 8081
- Storage: 25 GiB gp3
- Launch, note the Public IPv4 address.
COST NOTE: t3.medium is NOT free-tier and charges hourly while
running. Stop or terminate it when you finish practising.
TIP: Already have the CloudCart Jenkins server? Reuse it - skip
Steps 1-3 and just add a second job (Step 7) with a different
container name/port if both sites must run together.

STEP 2 - INSTALL TOOLS ON EC2
-----------------------------
SSH from PowerShell (folder with the .pem):
  ssh -i jenkins-key.pem ec2-user@<EC2-Public-IP>
Then run the setup script (upload it first or paste its commands):
  bash ec2-setup.sh
Installs Git, Docker, Java 21, Jenkins; adds jenkins + ec2-user to
the docker group; starts services; prints the Jenkins initial
admin password.

STEP 3 - JENKINS FIRST-TIME SETUP (GUI)
---------------------------------------
http://<EC2-Public-IP>:8080 > paste initial admin password >
Install suggested plugins > create admin user > Start using Jenkins.

STEP 4 - GITHUB REPO
--------------------
Create a public repo named netflix-clone, then push:
  git init
  git add .
  git commit -m "Initial commit"
  git branch -M main
  git remote add origin https://github.com/YOUR-USERNAME/netflix-clone.git
  git push -u origin main

STEP 5 - DOCKER HUB
-------------------
hub.docker.com > Create repository: netflix-clone (Public).
Account settings > Personal access tokens > Read, Write, Delete.
Copy the token now - shown only once.

STEP 6 - JENKINS CREDENTIALS (GUI)
----------------------------------
Manage Jenkins > Credentials > System > Global credentials >
Add Credentials: Username with password, your Docker Hub username,
password = access TOKEN, ID = dockerhub-creds.
(Already created for CloudCart? Reuse it - skip this step.)

STEP 7 - JENKINS FREESTYLE JOB (GUI)
------------------------------------
New Item > Netflix-CICD-Pipeline > Freestyle project > OK.
Source Code Management: Git
- Repository URL: https://github.com/YOUR-USERNAME/netflix-clone.git
- Branch Specifier: */main
Build Environment: tick "Use secret text(s) or file(s)" >
Add > Username and password (separated):
- Credentials: dockerhub-creds
- Username Variable: DOCKERHUB_USER
- Password Variable: DOCKERHUB_PASS
Build Steps > Execute shell: paste all of jenkins-build.sh.
Save.

STEP 8 - RUN + VIEW
-------------------
Build Now > Console Output > expect Finished: SUCCESS.
Open http://<EC2-Public-IP>:8081 - Netflix clone is live.
Run the image anywhere:
  docker run -d -p 8081:80 YOUR-DOCKERHUB-USER/netflix-clone:latest

STEP 9 - AUTOMATE
-----------------
Job > Configure > Build Triggers > Poll SCM > H/2 * * * * > Save.
Every git push now deploys automatically within ~2 minutes.

TROUBLESHOOTING
---------------
- permission denied docker.sock: sudo usermod -aG docker jenkins,
  then sudo systemctl restart jenkins.
- denied: requested access...: wrong Docker Hub username/token or
  image name does not match your username.
- port 8081 allocated: another container (e.g. CloudCart) is using
  it - stop it, or change the deploy port in jenkins-build.sh.
- Site not opening: security group 8081 for your current IP?
  Container running? (docker ps)

CLEANUP
-------
Stop the EC2 instance after practising, or terminate it and delete
the key pair/security group to remove everything.
