# **Starbucks Application - Complete DevOps Pipeline**

 ## A comprehensive DevOps pipeline for deploying a Starbucks web applicationwith full security scanning, containerization, and automated deployment on Windows Environment. 

 
# **Install Jenkins on Windows:**

```
# Using Chocolatey package manager
choco install jenkins -y

# Or download from: https://www.jenkins.io/download/
# Run as Windows service
```


# **Install Docker on Windows:**
```
# Using Chocolatey
choco install docker-desktop -y

# Or download Docker Desktop from: https://www.docker.com/products/docker-desktop/
# Enable WSL 2 backend for better performance
```

# **Install Trivy on Windows:**

```
# Using Chocolatey
choco install trivy -y

# Or download binary from: https://github.com/aquasecurity/trivy/releases
# Add to PATH environment variable
```


# **Install Docker Scout:**
```
# Login to DockerHub
docker login

# Install Docker Scout
curl -sSfL https://raw.githubusercontent.com/docker/scout-cli/main/install.sh | sh -s -- -b /usr/local/bin

# Or using PowerShell
irm https://raw.githubusercontent.com/docker/scout-cli/main/install.ps1 | iex
```

# **Install Additional Tools:**
```
# Install Chocolatey (if not already installed)

Set-ExecutionPolicy Bypass -Scope Process -Force
[System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072
iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))

# Install Java JDK 17
choco install openjdk17 -y

# Install Node.js 16
choco install nodejs-lts --version=16.18.1 -y

# Install Git
choco install git -y

```

# **Jenkins Configuration**
## Required Plugins
- SonarQube Scanner

- OWASP Dependency Check

- Docker Pipeline

- Git

- Pipeline

# **Tools Configuration (Manage Jenkins → Tools)**
- JDK 17 - Java Development Kit

- Node.js 16 - JavaScript Runtime

- SonarQube Scanner - Code Quality Tool

- OWASP Dependency Check - Security Scanner


# **Jenkins Complete pipeline**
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
# **Important Notes**
# Prerequisites
- Ensure Docker Desktop is running before starting the pipeline

- Configure Jenkins tools with correct paths for Windows environment

- Use Jenkins credentials store for sensitive information

# **Pipeline Behavior**
- Pipeline automatically triggers on code changes

- All security scans must pass for successful deployment

- Application accessible at http://localhost:3000 after deployment