# Deploying 2048 Application on Amazon EKS using Fargate

## Project Description

This project demonstrates how to deploy a containerized 2048 game application on Amazon EKS using AWS Fargate. The application is exposed using Kubernetes Ingress and AWS Application Load Balancer (ALB).

The project also uses OIDC and IAM Roles for Service Accounts (IRSA) to securely allow the AWS Load Balancer Controller to access AWS resources.

---

# Technologies Used

- AWS EKS
- AWS Fargate
- Kubernetes
- AWS ALB Controller
- IAM
- OIDC
- Helm
- kubectl
- eksctl

---

# Architecture

```
User
   ↓
AWS Application Load Balancer (ALB)
   ↓
Kubernetes Ingress
   ↓
Kubernetes Service
   ↓
Pods running on AWS Fargate
```

---

# Step 1 - Create EKS Cluster

```
eksctl create cluster --name rah-eks-cluster --region us-east-1 --fargate
```

---

# Step 2 - Create Fargate Profile

```
eksctl create fargateprofile \
    --cluster rah-eks-cluster \
    --region us-east-1 \
    --name alb-sample-app \
    --namespace game-2048
```

This Fargate profile tells AWS to run all pods inside the `game-2048` namespace on AWS Fargate.

---

# Step 3 - Deploy the Application

```
kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.5.4/docs/examples/2048/2048_full.yaml
```

This deploys:
- Deployment
- Service
- Ingress

---

# Step 4 - Configure OIDC Provider

```
export cluster_name=rah-eks-cluster

oidc_id=$(aws eks describe-cluster \
--name $cluster_name \
--query "cluster.identity.oidc.issuer" \
--output text | cut -d '/' -f 5)
```

OIDC is used to securely connect Kubernetes Service Accounts with AWS IAM Roles.

---

# Step 5 - Download IAM Policy

```
curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.11.0/docs/install/iam_policy.json
```

This downloads the IAM permissions required for the AWS Load Balancer Controller.

---

# Step 6 - Create IAM Policy

```
aws iam create-policy \
    --policy-name AWSLoadBalancerControllerIAMPolicy \
    --policy-document file://iam_policy.json
```

This creates an IAM policy in AWS.

---

# Step 7 - Create IAM Service Account

```
eksctl create iamserviceaccount \
  --cluster=rah-eks-cluster \
  --namespace=kube-system \
  --name=aws-load-balancer-controller \
  --role-name AmazonEKSLoadBalancerControllerRole \
  --attach-policy-arn=arn:aws:iam::<YOUR-AWS-ACCOUNT-ID>:policy/AWSLoadBalancerControllerIAMPolicy \
  --approve
```


# Step 8 - Install AWS Load Balancer Controller

## Add Helm Repository

```
helm repo add eks https://aws.github.io/eks-charts
```

## Update Helm Repository

```
helm repo update eks
```

## Install Controller

```
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=rah-eks-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set region=us-east-1 \
  --set vpcId=<VPC-ID>
```

---

# Step 9 - Verify Deployment

```bash
kubectl get deployment -n kube-system aws-load-balancer-controller
```

```bash
kubectl get pods -A
```

---

# Key Concepts Learned

- Amazon EKS setup
- Kubernetes basics
- AWS Fargate integration
- Kubernetes Ingress
- AWS ALB Controller
- IAM Roles for Service Accounts (IRSA)
- OIDC Authentication
- Helm package management

---