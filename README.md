# Sakshi-Devops
**1. Five DevOps Concepts**
1. Continuous Integration (CI)

CI is the practice of frequently integrating code changes into a shared repository, followed by automated builds and tests to ensure the changes do not break the system.

2. Continuous Delivery (CD)

CD ensures that software can be reliably released at any time. Every code change is automatically tested, packaged, and prepared for deployment.

3. Infrastructure as Code (IaC)

IaC is the practice of managing and provisioning computing resources using machine-readable files instead of manual processes.

4. Containerization

This involves packaging applications and their dependencies into containers to ensure consistency across development, testing, and production environments.

5. Version Control

Using tools like Git to track changes, collaborate on code, and maintain a history of modifications.



**2. Steps to Complete the Assignment**
A. Create the Dockerfile
I created a Dockerfile containing basic Linux commands using an Alpine base image.
B. Build the Docker Image
Commands used:
docker build -t basic-linux-ops .
C. Run the Docker Container
docker run basic-linux-ops
D. Initialize Git Repository
git init
git add .
git commit -m "Added Dockerfile and README"
E. Connect to GitHub Repository
git remote add origin https://github.com/yourusername/basic-linux-docker.git
git push -u origin main


**3. How This Assignment Helps Learn DevOps, Linux, Git, and Docker**
* DevOps — You learn core DevOps concepts like CI/CD, IaC, and containerization.
* Linux — Running Linux commands inside the Dockerfile helps understand system-level operations.
* Git — Pushing the project to GitHub teaches version control, commits, branches, and collaboration.
* Docker — You learn how Dockerfiles are written, how images are built, and how containers are run.
This assignment provides hands-on experience with real DevOps tools and workflows, helping build practical understanding.
