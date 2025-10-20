# Task 2. Kubernetes
# Overview
This repository presents the complete solution for Task 2 of the Kaiburr Technical Assessment.
It extends the Java REST API developed in Task 1 by containerizing it and deploying it on a Kubernetes cluster, thereby transforming it into a secure, cloud-native application.

# Objective
The main goal of this task is to demonstrate a secure and dynamic execution environment where shell commands are executed within temporary, isolated Kubernetes pods that are programmatically created and managed by the application.

This project highlights enterprise-grade cloud-native design principles, emphasizing:
Security
Automated resource lifecycle management
Persistent stateful storage
Declarative, version-controlled infrastructure (GitOps-ready)

# Key Features
1. True Cloud-Native Execution Model
Instead of executing shell commands directly on the host system (which poses security risks), the application uses the Kubernetes Java Client to:
Dynamically create ephemeral Jobs
Execute commands inside temporary BusyBox containers
Securely retrieve and return command logs
Automatically delete Jobs and Pods after execution
Each command runs in complete isolation, ensuring maximum security and scalability.

2. Automated Resource Lifecycle Management
The application fully manages the lifecycle of Kubernetes Jobs:
Creates resources on demand
Fetches and returns results (logs)
Cleans up resources automatically after completion
This design ensures a clean cluster state, preventing resource leaks and adhering to DevOps operational best practices.

3. Persistent Data Storage
A MongoDB instance runs with a PersistentVolumeClaim (PVC) to guarantee that data persists across:
Pod restarts
Node failures
Application redeployments
This provides reliable and consistent data storage in cloud-native environments.

4. Declarative Infrastructure (GitOps Ready)
All Kubernetes resources are defined as YAML manifests inside the k8s/
 directory, including:
Namespace
Deployments
Services
Roles and ServiceAccounts
PersistentVolumeClaims
This enables reproducible deployments, version control, and GitOps-based automation.

5. Security by Design
The solution follows the Principle of Least Privilege:
Operates under a dedicated ServiceAccount
Applies RBAC (Role-Based Access Control) to restrict actions
Allows only Job creation, log reading, and Job deletion
Restricts all actions within the application’s namespace
This ensures tight security controls and operational isolation.
Demonstration – Kubernetes Execution Flow
Add your demonstration screenshots under the images/ folder and link them as shown below.

1. Successful Deployment
Command:
kubectl get all -n health-checks
Result Screenshot:

2. Create a Task via API
Command:
# Replace <NODE_PORT> with the exposed NodePort
curl -X PUT "http://localhost:<NODE_PORT>/api/health-checks" \
  -H "Content-Type: application/json" \
  -d '{ "name": "K8s Ping Test", "owner": "sriji", "command": "ping -c 4 google.com" }'

Result Screenshot:

3. Run and Verify the Task
Commands:
# Run the task (replace <NODE_PORT> and <ID>)
curl -X PUT "http://localhost:<NODE_PORT>/api/health-checks/<YOUR_ID_HERE>/run"

# Wait ~20 seconds, then retrieve results
curl "http://localhost:<NODE_PORT>/api/health-checks/<YOUR_ID_HERE>"


Result Screenshot:
Local Deployment Instructions
Follow these steps to deploy and test the Kubernetes-based application locally.

# Prerequisites
Java JDK 21
Apache Maven 3.9+
Docker Desktop (with Kubernetes enabled)

# Deployment Steps
Clone the Repository
git clone <your-repo-url>
cd it-ops-health-check-api

# Build the Application
mvn clean package
Build the Docker Image
docker build -t it-ops-health-check-api:v1 .
Update Deployment Manifest
Edit k8s/api-deployment.yaml to ensure:
image: it-ops-health-check-api:v1
imagePullPolicy: Never
Apply All Kubernetes Manifests
kubectl apply -f k8s/
Verify Deployment
kubectl get all -n health-checks

# Project Structure
it-ops-health-check-api/
├── Dockerfile
├── pom.xml
├── k8s/
│   ├── api-deployment.yaml
│   ├── api-service.yaml
│   ├── mongodb.yaml
│   ├── namespace.yaml
│   └── role.yaml
└── src/
    └── main/java/com/example/itopshealthcheck/
        ├── controller/
        ├── service/
        ├── repository/
        └── model/
