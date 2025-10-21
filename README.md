![Starbucks Clone Deployment](https://github.com/user-attachments/assets/6b654f47-9537-4b88-9584-41c760fc49ac)

# Deploy Starbucks Clone Application AWS using DevSecOps Approach
https://app.eraser.io/workspace/59NJfCay26dUMl5YAlFl?origin=share

# **Install AWS CLI**
```
sudo apt install unzip -y
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```
 
# **Install Jenkins on Ubuntu:**

```
#!/bin/bash
sudo apt update -y
wget -O - https://packages.adoptium.net/artifactory/api/gpg/key/public | sudo tee /etc/apt/keyrings/adoptium.asc
echo "deb [signed-by=/etc/apt/keyrings/adoptium.asc] https://packages.adoptium.net/artifactory/deb $(awk -F= '/^VERSION_CODENAME/{print$2}' /etc/os-release) main" | sudo tee /etc/apt/sources.list.d/adoptium.list
sudo apt update -y
sudo apt install temurin-17-jdk -y
/usr/bin/java --version
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee /usr/share/keyrings/jenkins-keyring.asc > /dev/null
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/ | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt-get update -y
sudo apt-get install jenkins -y
sudo systemctl start jenkins
sudo systemctl status jenkins
```


# **Install Docker on Ubuntu:**
```
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
sudo usermod -aG docker ubuntu
sudo chmod 777 /var/run/docker.sock
newgrp docker
sudo systemctl status docker
```

# **Install Trivy on Ubuntu:**

Reference Doc: https://aquasecurity.github.io/trivy/v0.55/getting-started/installation/
```
sudo apt-get install wget apt-transport-https gnupg
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | gpg --dearmor | sudo tee /usr/share/keyrings/trivy.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb generic main" | sudo tee -a /etc/apt/sources.list.d/trivy.list
sudo apt-get update
sudo apt-get install trivy
```


# **Install Docker Scout:**
```
docker login       `Give Dockerhub credentials here`
```
```
curl -sSfL https://raw.githubusercontent.com/docker/scout-cli/main/install.sh | sh -s -- -b /usr/local/bin
```
# Deployment Stages:
<img width="966" alt="Screenshot 2024-09-15 at 7 20 49 AM" src="https://github.com/user-attachments/assets/ddb5e618-79ab-49b3-8f13-b5114824eec3">


# Jenkins Complete pipeline
```
pipeline {
    agent any
    tools {
        jdk 'jdk-17'
        nodejs 'node-16'
    }
    environment {
        SCANNER_HOME = tool 'sonar-scanner'
    }
    stages {
        stage ("clean workspace") {
            steps {
                cleanWs()
            }
        }
        stage ("Git checkout") {
            steps {
                git branch: 'main', url: 'https://github.com/TheGreek-god/DevsecOps-Starbucks.git'
            }
        }
        stage("Sonarqube Analysis ") {
            steps {
                withSonarQubeEnv('sonar-server') {
                    bat """ %SCANNER_HOME%\\bin\\sonar-scanner -Dsonar.projectName=starbucks -Dsonar.projectKey=starbucks """
                }
            }
        }
        stage("quality gate") {
            steps {
                script {
                    waitForQualityGate abortPipeline: false, credentialsId: 'Sonar-token' 
                }
            } 
        }
        stage("Install NPM Dependencies") {
            steps {
                bat "npm install"
            }
        }
        stage('OWASP FS SCAN') {
            steps {
                dependencyCheck additionalArguments: '--scan ./ --disableYarnAudit --disableNodeAudit', odcInstallation: 'DP-Check'
                dependencyCheckPublisher pattern: '**/dependency-check-report.xml'
            }
        }
        stage ("Trivy File Scan") {
            steps {
                bat "trivy fs . > trivy.txt"
            }
        }
        stage ("Build Docker Image") {
            steps {
                bat "docker build -t starbucks ."
            }
        }
        stage ("Tag & Push to DockerHub") {
            steps {
                script {
                    // Use docker directly without tool configuration
                    bat "docker login -u greekgod659 -p YOUR_DOCKERHUB_PASSWORD"
                    bat "docker tag starbucks greekgod659/starbucks:latest"
                    bat "docker push greekgod659/starbucks:latest"
                }
            }
        }
        stage('Docker Scout Image') {
            steps {
                script {
                    bat 'docker scout quickview greekgod659/starbucks:latest'
                    bat 'docker scout cves greekgod659/starbucks:latest'
                    bat 'docker scout recommendations greekgod659/starbucks:latest'
                }
            }
        }
        stage ("Deploy to Container") {
            steps {
                bat 'docker run -d --name starbucks -p 3000:3000 greekgod659/starbucks:latest'
            }
        }
    }
}
```








6. Step-by-Step Setup Commands
Step 1: Set Up Kubernetes Cluster
bash
# Install minikube (if not already installed)
choco install minikube

# Start cluster with port mappings that don't conflict
minikube start --driver=hyperv

# Verify cluster
kubectl get nodes
Step 2: Install Argo CD
bash
# Create argocd namespace
kubectl create namespace argocd

# Install Argo CD
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Wait for installation to complete
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=argocd-server -n argocd --timeout=300s

# Get Argo CD admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

# Access Argo CD UI (use port 8081 to avoid conflict with Jenkins)
kubectl port-forward svc/argocd-server -n argocd 8081:443
Access: https://localhost:8081
Username: admin
Password: [from command above]

Step 3: Set Up Monitoring Stack
bash
# Create monitoring namespace and deploy
kubectl apply -f monitoring/namespace.yaml
kubectl apply -f monitoring/prometheus-deployment.yaml
kubectl apply -f monitoring/prometheus-service.yaml
kubectl apply -f monitoring/grafana-deployment.yaml
kubectl apply -f monitoring/grafana-service.yaml

# Access monitoring tools
kubectl port-forward svc/prometheus -n monitoring 9091:9090
kubectl port-forward svc/grafana -n monitoring 3001:3000
Prometheus: http://localhost:9091
Grafana: http://localhost:3001 (admin/admin)

Step 4: Deploy Starbucks App via Argo CD
bash
# Apply the Argo CD application
kubectl apply -f k8s/argocd-app.yaml

# Check application status
kubectl get applications -n argocd

# Access your application
minikube service starbucks -n starbucks --url
7. Complete Workflow
Developer pushes code to GitHub

Jenkins automatically:

Runs security scans and tests

Builds Docker image

Pushes greekgod659/starbucks:latest to DockerHub

Deploys locally to Docker (port 3000)

Argo CD automatically:

Detects the new image in DockerHub

Deploys to Kubernetes cluster

Updates the running application

8. Access URLs
Service	URL	Port	Notes
Jenkins	http://your-vm-ip:8080	8080	Already running
SonarQube	http://your-vm-ip:9000	9000	Already running
Starbucks (Local)	http://localhost:3000	3000	Jenkins pipeline
Starbucks (K8s)	http://minikube-ip	80	Via Argo CD
Argo CD	https://localhost:8081	8081	New
Prometheus	http://localhost:9091	9091	New
Grafana	http://localhost:3001	3001	New
9. Verification Commands
bash
# Check all pods
kubectl get pods -A

# Check services
kubectl get svc -A

# Check Argo CD applications
kubectl get applications -n argocd

# Check logs
kubectl logs -f deployment/starbucks -n starbucks
This setup gives you a complete GitOps pipeline without changing your existing Jenkinsfile or disrupting your current services!