## **GitLab Pipeline Repo URL**

### [https://gitlab.com/venkyy8/2nd-project](https://gitlab.com/venkyy8/2nd-project)
 


## **GitLab CI/CD for Chatbot-UI Deployment on AWS EKS**


> **Description**: This project uses GitLab CI/CD pipelines to automate building, testing, and deploying the `Chatbot-UI` application to AWS Elastic Kubernetes Service (EKS). The pipeline includes steps for installing dependencies, running tests, building the app, security scanning, Docker image creation, and finally, deploying to Kubernetes.

---

## **CI/CD Pipeline Overview**

The GitLab CI/CD pipeline is defined in the `.gitlab-ci.yml` file. The pipeline automates the following tasks:

### **Install Dependencies**

The first step installs necessary project dependencies using npm.

#### **Job: `install_dependencies`**

* **Image**: `node:18`
* **Stage**: `install`
* **Action**: Runs `npm install` to install all dependencies in the `Chatbot-UI` directory.

### **Run Tests**

Next, the pipeline runs tests using `npm test` to ensure code quality and correctness.

#### **Job: `test_project`**

* **Image**: `node:18`
* **Stage**: `test`
* **Action**: Runs tests in the `Chatbot-UI` directory using the `npm test` command.

### **Build the Project**

In this step, the project is built using `npm run build` to prepare it for deployment.

#### **Job: `build_project`**

* **Image**: `node:18`
* **Stage**: `build`
* **Action**: Builds the project using the `npm run build` command.

### **Security Scans**

We perform two types of security scans to ensure our codebase and Docker images are secure.

#### **OWASP Dependency Check**

* **Job: `owasp_fs_scan`**

  * **Image**: `owasp/dependency-check:latest`
  * **Stage**: `security`
  * **Action**: Runs the OWASP Dependency Check to identify vulnerabilities in project dependencies.
  * **Artifacts**: `dependency-check-report.xml`

#### **Trivy File System Scan**

* **Job: `trivy_fs_scan`**

  * **Image**: `alpine:3.18`
  * **Stage**: `security`
  * **Action**: Runs a security scan on the file system using **Trivy**.
  * **Artifacts**: `trivyfs.json`

### **Docker Build, Scan, and Push**

In this step, a Docker image is built for the application, scanned for vulnerabilities, and pushed to Docker Hub.

#### **Job: `docker_build_scan_push`**

* **Image**: `docker:20.10.16`

* **Services**: `docker:20.10.16-dind`

* **Stage**: `docker-release`

* **Action**:

  * Builds a Docker image.
  * Scans the image for vulnerabilities using **Trivy**.
  * Pushes the Docker image to Docker Hub.
  * Updates the Kubernetes YAML file with the new image tag.

* **Artifacts**:

  * `trivy-image.json`: Trivy image scan results.
  * `Chatbot-UI/k8s/chatbot-ui.yaml`: Updated Kubernetes manifest.

### **Deployment to Kubernetes**

This stage deploys the Dockerized application to **AWS EKS** using `kubectl`.

#### **Job: `deploy`**

* **Image**: `ubuntu:latest`
* **Stage**: `deploy`
* **Action**:

  * Installs required tools like `aws-cli`, `kubectl`, and `docker`.
  * Configures AWS credentials for EKS access.
  * Updates `kubeconfig` to access EKS.
  * Deploys the updated `chatbot-ui.yaml` file to the Kubernetes cluster.
  * Waits for pods to become ready and lists the Kubernetes resources (deployments, services, and pods).

![A](images/gitlab-terminal.png)

![A](images/gitlab-aws.png)

![A](images/gitlab-ui.png)

---

## **Environment Variables & Secrets**

The following GitLab secrets must be configured for the pipeline to work properly:

### **Docker Hub Credentials**

* **DOCKER_USER**: Docker Hub username.
* **DOCKER_PASSWORD**: Docker Hub password or access token.

### **AWS Credentials**

* **AWS_ACCESS_KEY_ID**: AWS access key ID with sufficient permissions for EKS access.
* **AWS_SECRET_ACCESS_KEY**: AWS secret access key corresponding to the access key ID.

To set up these secrets in GitLab, navigate to:

* **Settings** → **CI / CD** → **Variables** and add the secrets.

---


