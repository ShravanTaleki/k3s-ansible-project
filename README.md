# K3s Ansible Automated Deployment

## Project Overview
This project automates the deployment and scaling of containerized applications to a K3s (lightweight Kubernetes) cluster using Ansible playbooks. It demonstrates Infrastructure as Code (IaC) principles combined with container orchestration, eliminating manual deployment steps.

## Tools Used
- Ansible: Configuration management and automation tool
- K3s: Lightweight Kubernetes distribution (~45MB binary)
- Docker: Container runtime (bundled with K3s)
- kubectl: Kubernetes command-line interface
- WSL2: Windows Subsystem for Linux for running K3s on Windows

## Project Architecture
This project implements a complete CI/CD-like workflow where:
1. Ansible orchestrates the entire deployment process
2. K3s manages containerized workloads
3. Kubernetes manifests define application state
4. NodePort service exposes applications externally

## Prerequisites
- Windows 11 with WSL2 enabled
- Ubuntu 20.04+ (via WSL)
- 4GB RAM minimum
- Internet connection for downloading packages

## Installation Steps

### 1. Install WSL on Windows
Open PowerShell as Administrator and run:
    wsl --install

Restart your computer after installation.

### 2. Install K3s in WSL
Open Ubuntu terminal and run:
    curl -sfL https://get.k3s.io | sh -

### 3. Configure kubectl Access
Run these commands one by one:
    mkdir -p ~/.kube
    sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
    sudo chown $USER:$USER ~/.kube/config
    echo 'export KUBECONFIG=~/.kube/config' >> ~/.bashrc
    source ~/.bashrc

### 4. Install Ansible
    sudo apt update
    sudo apt install ansible -y

### 5. Verify Installation
    kubectl get nodes
    ansible --version

## Project Structure
    k3s-ansible-project/
    ├── ansible.cfg                 (Ansible configuration file)
    ├── deploy.yml                  (Main deployment playbook)
    ├── scale.yml                   (Scaling playbook)
    ├── README.md                   (Project documentation)
    ├── inventory/
    │   └── hosts.ini              (Ansible inventory)
    ├── roles/
    │   └── k3s-deploy/
    │       └── tasks/
    │           └── main.yml       (Deployment tasks)
    └── app-manifests/
        ├── nginx-deployment.yaml  (Kubernetes deployment)
        └── nginx-service.yaml     (Kubernetes service)

## Usage

### Deploy Application
Navigate to project directory and run:
    ansible-playbook deploy.yml

This will:
- Verify K3s cluster status
- Deploy NGINX deployment with 2 replicas
- Create NodePort service on port 30080
- Wait for pods to be ready
- Display deployment status

### Scale Application
To scale from 2 to 5 replicas:
    ansible-playbook scale.yml

### Verify Deployment
    kubectl get pods
    kubectl get services
    kubectl get deployments

### Access Application

METHOD 1: Get WSL IP Address from Windows Command Prompt
    wsl hostname -I

Example output: 172.18.224.5

METHOD 2: From Ubuntu Terminal
    hostname -I

Then open in browser: http://<WSL_IP>:30080

Example: http://172.18.224.5:30080

Expected Result: NGINX welcome page

IMPORTANT: You must use the WSL IP address, not localhost, because K3s runs inside WSL's network namespace, which is separate from Windows.

## Features Implemented

✅ Automated Deployment: Zero-manual kubectl commands required
✅ Dynamic Scaling: Scale pods from 2 to 5 replicas automatically
✅ Health Monitoring: Automated pod readiness checks
✅ Service Exposure: NodePort service for external access
✅ Idempotent Operations: Safe to run playbooks multiple times
✅ Status Reporting: Real-time deployment feedback

## How It Works

### Deployment Flow
1. Ansible reads deploy.yml playbook
2. Connects to localhost (WSL environment)
3. Checks K3s cluster health
4. Applies Kubernetes deployment manifest (creates 2 NGINX pods)
5. Applies service manifest (exposes pods on port 30080)
6. Monitors pod readiness using kubectl wait
7. Reports deployment status with pod details

### Scaling Flow
1. Ansible reads scale.yml playbook
2. Issues kubectl scale command to deployment
3. Scales replicas from 2 to 5
4. Waits for all pods to reach ready state
5. Displays updated pod list

## Key Kubernetes Concepts Demonstrated

- Deployments: Declarative pod management
- ReplicaSets: Ensuring desired number of pod replicas
- Services: Network abstraction for pod access
- NodePort: External service exposure mechanism
- Labels & Selectors: Pod identification and routing

## Ansible Concepts Demonstrated

- Playbooks: YAML-based automation scripts
- Roles: Organized task structure
- Inventory: Target host management
- Tasks: Individual automation steps
- Modules: Command and debug modules
- Register: Capturing command output
- Debug: Displaying execution results

## Troubleshooting

### Issue: kubectl command not found
Solution:
    export KUBECONFIG=~/.kube/config
    source ~/.bashrc

### Issue: Permission denied errors
Solution:
    sudo chown $USER:$USER ~/.kube/config

### Issue: Pods stuck in Pending state
Solution:
    kubectl describe pod <pod-name>
    sudo systemctl restart k3s

### Issue: Can't access application from Windows browser
Solution: Make sure you're using WSL IP address (not localhost).
Get WSL IP from Windows Command Prompt:
    wsl hostname -I

Then use: http://<WSL_IP>:30080

### Issue: Ansible playbook fails
Solution: Verify K3s is running:
    sudo systemctl status k3s
    kubectl get nodes

## Cleanup

### Remove deployed application
    kubectl delete -f app-manifests/nginx-deployment.yaml
    kubectl delete -f app-manifests/nginx-service.yaml

### Verify cleanup
    kubectl get pods
    kubectl get services

### Uninstall K3s (optional)
    /usr/local/bin/k3s-uninstall.sh

## Future Enhancements

- Add multi-node cluster support
- Implement Helm chart deployment
- Add monitoring with Prometheus/Grafana
- Implement rolling updates
- Add ingress controller configuration
- Integrate with CI/CD pipeline (Jenkins/GitHub Actions)

## Learning Outcomes

By completing this project, you will understand:
- Container orchestration with Kubernetes
- Infrastructure automation with Ansible
- Declarative vs imperative deployment
- Service networking and exposure
- Pod lifecycle management
- YAML-based configuration
- DevOps best practices
- WSL networking concepts

## References

- K3s Official Documentation: https://docs.k3s.io/
- Ansible Documentation: https://docs.ansible.com/
- Kubernetes Documentation: https://kubernetes.io/docs/
- WSL Documentation: https://docs.microsoft.com/en-us/windows/wsl/

## Author
Shravan Taleki

## License
This project is open source and available for educational purposes.

***

Note for Evaluators:

This project requires:
1. Windows 11 with WSL2 (Ubuntu)
2. K3s installed in WSL
3. Ansible installed in WSL

Quick Test Steps:
1. Clone this repository
2. Navigate to project directory: cd k3s-ansible-project
3. Run deployment: ansible-playbook deploy.yml
4. Get WSL IP: wsl hostname -I (from Windows CMD)
5. Open browser: http://<WSL_IP>:30080

The entire deployment is automated and takes less than 2 minutes to execute.
