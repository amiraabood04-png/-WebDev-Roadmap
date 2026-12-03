
# Technical Notes

## Biggest Docker Challenge

During this assignment, I faced a dependency synchronization
problem while building the Docker image.

The Docker build failed at the `npm ci` step because
`package-lock.json` was missing the required yaml@2.9.1
dependency.

I solved this by updating the lockfile using the Node.js
environment inside Docker, then rebuilding the image.

After the fix, the Docker image built successfully and
the container started on port 8080.

## Most Important Git/GitHub Lesson

The most important lesson I learned was understanding
the difference between git add, git commit, and git push.

- git add prepares changes for the next commit.
- git commit saves a snapshot of the changes locally.
- git push uploads commits to GitHub.

I also learned how to use meaningful commit messages
to document project progress professionally.


## Assignment #3 – VPS Deployment Experience

### Cloud Provider

The project was deployed using Amazon Web Services (AWS) EC2.

- Operating System: Ubuntu 24.04 LTS
- Instance Type: t3.micro
- Region: Europe (Stockholm)
- Deployment Method: Docker Compose

### Challenges and Solutions

**1. SSH Connection Problem**

Initially, EC2 Instance Connect failed because the security group allowed SSH connections only from my IP address.

I resolved the issue by configuring an additional SSH rule using the EC2 Instance Connect prefix list for the Stockholm region.

**2. Limited Server Memory**

The EC2 instance has approximately 1 GiB of RAM, which could cause issues when building a React application using Docker.

To address this, I configured a 2 GiB swap file before building the Docker image.

**3. Docker Installation**

Docker was not installed on the new Ubuntu server, although Git was already available.

I installed Docker Engine and Docker Compose, then verified that both were working correctly.

### Deployment Result

The React application was successfully built and deployed using Docker Compose.

The container was verified as running and healthy, and the website was accessible through the server's public IP address.

**Production URL:** http://16.170.245.143:8081

### Lessons Learned

This assignment helped me understand how to move a Dockerized application from a local development environment to a remote VPS, configure network security rules, troubleshoot server access issues, and verify a production deployment.