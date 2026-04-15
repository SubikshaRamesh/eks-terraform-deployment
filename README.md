# 🚀 AWS EKS Deployment using Terraform

## 📌 Project Overview

This project demonstrates how to provision AWS infrastructure using Terraform and deploy a Kubernetes cluster using Amazon EKS. It includes complete setup of networking, compute resources, and application deployment.

---

## 🛠️ Tech Stack

* **Terraform** – Infrastructure as Code
* **AWS Services** – EKS, EC2, VPC, IAM
* **Kubernetes** – Pod deployment using kubectl

---

## ⚙️ Architecture

* VPC with public and private subnets
* NAT Gateway for internet access
* EKS Cluster for Kubernetes
* EC2 instances as worker nodes
* IAM roles for secure access

---

## 🚀 Steps Performed

### 1. AWS Configuration

Configured AWS CLI using access keys:

```bash
aws configure
```

### 2. Infrastructure Setup (Terraform)

```bash
terraform init
terraform apply
```

This creates:

* VPC
* Subnets
* NAT Gateway
* EKS Cluster
* Node Group

---

### 3. Configure kubectl

```bash
aws eks --region ap-south-1 update-kubeconfig --name my-eks-cluster
```

---

### 4. Verify Cluster

```bash
kubectl get nodes
```

---

### 5. Deploy Application (Pod)

Create `pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
spec:
  containers:
  - name: nginx
    image: nginx
    ports:
    - containerPort: 80
```

Deploy:

```bash
kubectl apply -f pod.yaml
kubectl get pods
```

---

## 🧹 Cleanup (Important)

To avoid AWS charges:

```bash
terraform destroy
```

---

## 🎯 Outcome

* Successfully provisioned AWS infrastructure using Terraform
* Deployed and managed a Kubernetes cluster (EKS)
* Launched a containerized application using Kubernetes

---

## 💡 Key Learnings

* Infrastructure as Code using Terraform
* AWS networking (VPC, subnets, NAT)
* Kubernetes cluster setup with EKS
* IAM role-based access control
* Debugging real-world DevOps issues

---

## 📌 Author

**Subiksha R**
