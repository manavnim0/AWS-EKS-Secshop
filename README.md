# 🚀 AWS EKS for SecShop

A comprehensive Terraform module for provisioning a secure and production-ready Amazon EKS (Elastic Kubernetes Service) cluster on AWS. This repository is designed with a **security-first** mindset, embedding best practices directly into the infrastructure-as-code.

The goal is to provide a reliable, repeatable, and hardened baseline for running containerized workloads for the `secshop` project.

---

## ✨ Key Features

This module is built to be secure and robust by default.

* **Secure Networking**:
    * Provisions a new VPC with public and private subnets across multiple availability zones.
    * EKS control plane with a **private endpoint** enabled to restrict access.
    * Worker nodes are placed in **private subnets** with no direct internet access.
    * Configured NAT Gateways for controlled outbound traffic.
    * Fine-grained Security Groups and Network ACLs.

* **Hardened IAM Integration**:
    * Uses **IAM Roles for Service Accounts (IRSA)** to provide granular, pod-level AWS permissions.
    * Dedicated IAM roles for the EKS control plane and worker nodes with least-privilege policies.

* **Encryption by Default**:
    * Enables KMS envelope encryption for Kubernetes secrets.
    * Enforces encryption for EBS volumes attached to worker nodes.

* **Robust Worker Node Configuration**:
    * Utilizes EKS Managed Node Groups for simplified management and patching.
    * Option to use custom, hardened AMIs for worker nodes.

* **Logging & Observability**:
    * Enables all EKS control plane logs (`api`, `audit`, `authenticator`, `controllerManager`, `scheduler`) for security monitoring and auditing.

---

## 🏗️ Architecture Overview

The Terraform code provisions the following high-level architecture:



1.  **VPC**: A dedicated VPC isolates the cluster's networking resources.
2.  **EKS Control Plane**: Managed by AWS, it runs in a private, AWS-managed VPC. Access is restricted via the private endpoint within our VPC.
3.  **Managed Node Groups**: EC2 instances are launched in private subnets, ensuring they are not directly exposed to the internet.
4.  **IAM & Security**: Granular IAM roles are used for all components, and all data is encrypted at rest.

---

## 🛠️ Prerequisites

Before you begin, ensure you have the following installed and configured:

* [Terraform](https://learn.hashicorp.com/tutorials/terraform/install-cli) (v1.3.0 or newer)
* [AWS CLI](https://aws.amazon.com/cli/) (v2 or newer)
* [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/)
* Configured AWS credentials

---

## ⚙️ Quick Start

1.  **Clone the repository:**
    ```sh
    git clone [https://github.com/your-org/AWS-EKS-for-secshop.git](https://github.com/your-org/AWS-EKS-for-secshop.git)
    cd AWS-EKS-for-secshop
    ```

2.  **Initialize Terraform:**
    ```sh
    terraform init
    ```

3.  **Review the plan:**
    ```sh
    terraform plan
    ```

4.  **Apply the configuration:**
    ```sh
    terraform apply
    ```

Once provisioning is complete, Terraform will output the command needed to configure `kubectl` to connect to your new cluster.

---

## 🔒 Security Philosophy

This module was created to enforce security from the ground up, not as an afterthought. Key decisions include:
* **No public access** to the control plane or worker nodes.
* **Least-privilege IAM roles** for all components.
* **Mandatory encryption** for all secrets and data volumes.
* **Full audit logging** to enable threat detection and incident response.